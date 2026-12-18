# 在 capacity 插件中支持层级队列

## 设计动机

在云原生 AI 任务调度中，公平性和资源利用率是用户最关心的两个问题。Volcano 社区已开发弹性队列管理插件 capacity，通过细粒度的资源借入、借出与队列管理提高资源利用率。实际使用中，队列往往像公司的团队组织一样具有层级。为更好地适配这种使用方式，进一步提高 AI 调度的资源利用率，需要在现有 capacity 插件上增加层级队列管理能力。

## 适用范围

- 扩展 capacity 插件的弹性队列管理能力，支持层级队列。

## 不在本次设计范围内

- 为其他插件扩展层级队列能力。

## 用户故事

### 场景一

作为管理员，我希望创建层级队列，高效管理队列之间的资源分配，包括父子队列之间的资源。各子队列的容量和保障资源之和应分别不超过父队列对应的额度。

### 场景二

作为用户，我希望只有叶队列可以直接调度 Job 或 PodGroup，以便在各层级有效管理资源和任务。 

### 场景三

子队列的资源状态变化时，应自底向上更新各级父队列的资源状态。

### 场景四

执行 reclaim 和 preempt 动作时，资源回收和抢占应考虑队列层级。先考虑与抢占方具有相同父队列的队列，再沿层级自底向上考察其他队列。

以下面的层级队列和作业为例。

<div align="center"><img width="582" height="393" src="images/hierarchical-queue-on-capacity-plugin.png" /></div>

作业 A 发起回收或抢占时，先考虑与其同属父队列 a 的作业 B，再考虑与其同属根队列 root 的作业 C。

## 设计细节

### Webhook

- 创建队列时，需对指定的父队列执行以下检查。
  - 父队列正在调度作业或 PodGroup 时，禁止在其下创建子队列。
  - 如果包含待创建队列在内的所有子队列的应得资源或保障资源之和超过父队列的对应额度，则禁止创建。
- 删除队列时先删除其子队列，再删除队列本身。
- 关闭队列时先关闭其子队列，再关闭队列本身。

### 根队列

- 根队列是所有队列共同的上级队列。
- 在调度器配置中启用 capacity 插件并打开 `EnabledHierarchy` 选项后，会自动创建 queueID 为 `root` 的根队列。每次调用 `OpenSession` 时，都会更新根队列的 `Deserved` 和 `Capability` 两个字段，依据是 `ssn.TotalResource`。
- 在 capacity 插件的 capacityPlugin 结构体中增加一个字段。
  - `rootQueue` 表示根队列，默认值为 `root`。
  
  ```go
  type capacityPlugin struct {
    totalResource  *api.Resource
    totalGuarantee *api.Resource
    rootQueue api.QueueID
    
    queueOpts map[api.QueueID]*queueAttr
    // Arguments given for the plugin
    pluginArguments framework.Arguments
  }
  ```

### 数据结构变更

- 在 capacity 插件的 queueAttr 结构体中增加两个字段。
  - `parents` 保存当前队列的全部上级队列，包括根队列。
  - `children` 保存当前队列的全部子队列。

  ```go
  type queueAttr struct {
  	queueID api.QueueID
  	name    string
  	share   float64
  	// parents represents the parents of the queue, including the root queue
  	parents []api.QueueID

  	deserved  *api.Resource
  	allocated *api.Resource
  	request   *api.Resource
  	// elastic represents the sum of job's elastic resource, job's elastic = job.allocated - job.minAvailable
  	elastic *api.Resource
  	// inqueue represents the resource request of the inqueue job
  	inqueue    *api.Resource
  	capability *api.Resource
  	// realCapability represents the resource limit of the queue, LessEqual capability
  	realCapability *api.Resource
  	guarantee      *api.Resource
  	// children represents the child queues of the queue
  	children map[api.QueueID]*queueAttr
  }
  ```

### 关键函数变更

- `OnSessionOpen` 检查各队列的所有子队列的 deserved 和 guarantee 之和分别不超过父队列对应的值，并检查任一子队列的 capability 不超过父队列的 capability。 
  - 若检查发现违反上述条件，需输出错误信息，并使当前会话的相关函数返回拒绝状态。 
  - 例如，`AddJobEnqueueableFn` 应直接返回 `util.Reject`，阻止作业入队。配置不符合上述条件时不应执行调度。用户需根据错误信息调整队列，直到恢复正常调度。
- `AddQueueOrderFn` 排序时优先考虑没有子队列的叶队列。比较两个叶队列时，从根队列开始，逐层比较其所在路径上的上级队列。
- `AddAllocatableFn` 确保只有叶队列可以调度作业或 PodGroup。
- `BuildVictimsPriorityQueue` 目前依赖 `TaskOrderFn` 和 `JobOrderFn` 对被抢占对象排序。将新增 `VictimTaskOrderFn` 和 `VictimJobOrderFn` 两个函数，专门用于层级队列中的候选对象排序。 
  
  ```go
  func (ssn *Session) BuildVictimsPriorityQueue(victims []*api.TaskInfo, preemptor *api.TaskInfo) *util.PriorityQueue {
      victimsQueue := util.NewPriorityQueue(func(l, r interface{}) bool {
          lv := l.(*api.TaskInfo)
          rv := r.(*api.TaskInfo)
          if lv.Job == rv.Job {
              return ssn.VictimTaskOrderFn(l, r, preemptor)
          }

          return ssn.VictimJobOrderFn(ssn.Jobs[lv.Job], ssn.Jobs[rv.Job], preemptor)
      })
      for _, victim := range victims {
          victimsQueue.Push(victim)
      }
      return victimsQueue
  }
  ```

  - `VictimTaskOrderFn` 优先选择与抢占方同属一个父队列的任务。必要时，再沿层级自底向上考虑其他任务。
  - `VictimJobOrderFn` 与 `VictimTaskOrderFn` 类似，优先选择与抢占方同属一个父队列的作业。必要时，再逐级向上考虑其他作业。

- `updateParentQueue` 在每次调用 `updateShare` 时更新父队列资源状态。该函数从下向上遍历队列层级，逐层更新父队列的资源信息。

**注意**　以上改动主要在 `EnabledHierarchy` 为 true 时生效。若 capacity 插件不需要层级队列管理，则保留这些函数原有的实现。

### vcctl 命令行

- 设计相关的 vcctl 命令，例如查询某队列的子队列或获取完整的队列层级结构。

### 限制

- 当前设计不支持将 Job 或 PodGroup 调度到非叶队列。只有叶队列可以直接调度 Job 或 PodGroup 并为其分配资源。
- 为避免引入手工运维操作，当前设计暂不处理层级队列管理涉及的队列迁移问题。
- 引入暂停调度状态后，需要优化该状态下的层级管理。例如，暂停父队列时一并暂停子队列，恢复父队列时也应支持自动恢复其子队列。
