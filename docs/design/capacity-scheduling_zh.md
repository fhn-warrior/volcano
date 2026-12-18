# 容量调度设计

@william-wang  @Monokaix  @Frank Gu

## 设计动机

Volcano 的 proportion 插件通过权重为多个队列提供容量调度与公平调度，同时支持队列的最小资源量（保障资源）和最大资源量（容量）。异构集群包含多种资源，例如不同型号的 GPU 和网络接口，用户需要对队列间的资源共享和抢占进行细粒度控制。例如，ORG1 与 ORG2 共享 A100 的比例应为 1∶3，而共享 V100 的比例应为 1∶1。用户希望按资源类型用具体数量配置各队列的 `deserved resource`，而仅用 `weight` 只能表示集群资源的统一占比。 

## 适用范围

- 允许用户为每个队列指定 `deserved resource`，用于队列间的资源回收。
- 允许用户在 ` deserved resource ` 中配置多个维度的资源。
- 支持队列内的弹性资源管理。

## 不在本次设计范围内

- 层级式弹性资源管理。

## 提案

建议将容量调度从 proportion 插件中拆出，在 capacity 插件中支持最小容量、最大容量和应得容量，满足多租户的弹性资源管理与资源抢占需求。

capacity 插件使用队列的以下三个字段。
`Capability` 表示各类资源的配额上限。队列中任何一类资源的总量在任何情况下都不能超过该上限。 
`Guarantee` 表示各类资源的保障下限。即使队列中没有作业，也会保留这些资源，不借给其他队列。
`Deserved` 表示各类资源的应得配额。这些资源可以借给其他队列，也可以收回。

## 用户故事

### 场景一

管理员可以为队列设置最大容量，队列内作业使用的资源总量不能超过该容量。

### 场景二

管理员可以为两个队列分别配置应得容量。一个队列可将应得资源借给另一个队列中的作业。

### 场景三

管理员可以为两个队列配置保障资源和应得资源，并收回应得资源。不同资源类型可以设置不同的保障量和应得量。例如，Org1 和 Org2 分别使用 Queue1 和 Queue2。Queue1 保障 10 张 A100 和 10 张 V100，应得 20 张 A100 和 50 张 V100。Queue2 保障 10 张 A100 和 10 张 V100，应得 80 张 A100 和 50 张 V100。 

<div align="center"><img width="582" height="393" src="images/capacity-scheduling/queue-deserved.png" /></div>

在图示场景中，Queue2 空闲时，Queue1 可以使用集群的全部资源。

<div align="center"><img width="612" height="303" src="images/capacity-scheduling/queue1-use-all.png" /></div>

有作业提交到 Queue2 时，Queue2 可以收回自己的应得资源。

<div align="center"><img width="612" height="481" src="images/capacity-scheduling/queue2-reclaim.png" /></div>

### 场景四

Org2 可以从 Org1 收回应得资源，但需保留 Org1 的保障资源。

<div align="center"><img width="586" height="399" src="images/capacity-scheduling/queue-guarantee.png" /></div>

Queue2 空闲时，Queue1 最多可使用其容量上限，即 60 张 A100。

<div align="center"><img width="630" height="303" src="images/capacity-scheduling/queue1-capability.png" /></div>

有作业提交到 Queue2 时，Queue2 可以向 Queue1 回收资源。由于要保留 Queue1 保障的 20 张 A100，最多只能回收 40 张。

<div align="center"><img width="615" height="456" src="images/capacity-scheduling/queue2-reclaim-exclude-guarantee.png" /></div>

## 设计细节

### API 设计

在队列 spec 中新增 `Deserved` 字段，表示当前队列的应得资源。

```go
type QueueSpec struct {
    Capability v1.ResourceList
    // Reclaimable indicate whether the queue can be reclaimed by other queue
    Reclaimable *bool
    // Guarantee indicate configuration about resource reservation
    Guarantee Guarantee `json:"guarantee,omitempty" protobuf:"bytes,4,opt,name=guarantee"`
    // Deserved is the deserved resource.
    Deserved v1.ResourceList
}
```

### 主要流程

需要新增以下关键函数。

- 调整调度动作
  - **Reclaim** 新增 `ssn.Preemptive` 函数，检查队列能否通过抢占其他队列的资源执行回收。

- 新增 capacity 插件

  - **AddAllocatableFn** 检查队列已分配的资源总量加上任务请求后是否仍在上限内，即 Queue.Allocated + task.Request ≤ Queue.capability。
  - **AddReclaimableFn** 从 Queue.Allocated > Queue.Deserved 的队列中选择被抢占的任务。当 Queue.Allocated = Queue.Guarantee 时，停止选择。

  - **AddPreemptiveFn** 判断队列是否可以通过抢占其他队列的资源来回收资源。当 Queue.Allocated ≥ Queue.Deserved 时，不应回收。
  - **AddQueueOrderFn** 计算队列份额并据此排序，份额为 Queue.Allocated / Queue.Deserved。
  - **AddJobEnqueueableFn** 判断作业能否入队。

### 说明

capacity 插件根据用户配置的 `deserved resource ` 执行抢占和回收。proportion 插件基于队列权重提供公平调度。二者适用于不同场景，不支持同时启用。
