# Volcano 调度器架构走读笔记

> 基线：volcano-sh/volcano `f54fa9cbe`（v1.12.0-alpha.2-21，2025-05-15）。依赖 `k8s.io/kubernetes v1.32.2`、`volcano.sh/apis v1.11.1-0.20250423093821-61bafe877200`。
> 文中路径相对仓库根，行号对应上面的 commit；`volcano.sh/apis` 不在本仓库里，它的行号取自 module cache 中同版本源码。
> 关注目录：`pkg/scheduler/`、`pkg/controllers/`、`pkg/webhooks/`、`cmd/`。
> 图示：当前环境没有 archify / insight-diagram 这两个 skill，所有结构图、时序图、调用链树都用 Mermaid 画，可在 IDE 或 GitHub 里直接渲染。

---

## 0. 先说结论

**架构一句话**：Volcano 把"批处理调度"拆成三个进程。`vc-webhook-manager` 在 API 入口做默认值和校验；`vc-controller-manager` 负责把 PodGroup / Queue / vcJob 这些对象的"账本"维护好；`vc-scheduler` 每秒拿一份集群快照，在一个 Session 里按 `enqueue → allocate → backfill`（可加 `reclaim / preempt`）的顺序跑插件回调，决定哪些 Pod 绑到哪些节点，再把结果写回 API server。PodGroup 是调度的最小单位（gang 语义），Queue 是资源配额和公平性的单位，两者靠 `PodGroup.Spec.Queue` 这一个字段串起来。

**1000 Pods/s 的三道坎**（均为源码推断的量级估算，第 3 节给了公式，需要实测校准）：

1. **一把独占锁 + 全量快照**。`SchedulerCache` 内嵌的是 `sync.Mutex`，`Snapshot()` 拿着它把整个集群深拷贝一遍（节点串行、job 并行），每个 Pod 的 `TaskInfo` 在一次快照里被克隆两次。快照期间所有 informer 事件排队等锁。
2. **每周期若干次 O(Pod 数) 的串行预备工作**。`NewPodLister` 对每个已分配 Pod 做一次 `v1.Pod.DeepCopy()`，`GenerateNodeMapAndSlice` 再把所有 Pod 的资源重算一遍，proportion / drf 等插件的 `OnSessionOpen` 各自再扫一遍任务表。这些都是单 goroutine，和 1 秒的调度周期比起来很可观。
3. **写 API server 的放大**。Bind 只能逐个 Pod 调接口；Pod 处于 Pending/Allocated 但 job 没凑齐时，`RecordJobStatusEvent` 会给每个这类 Pod 更新 `PodScheduled` 条件，fit error 的消息一变就触发一次 `UpdateStatus`。所有这些写入共享一个 QPS=2000 / Burst=2000 的客户端限速器。

**和 kube-scheduler 的核心差异**：kube-scheduler 是"每 Pod 一条流水线"（`ScheduleOne` 弹一个 Pod 跑一轮 Filter/Score，binding 甩到独立 goroutine），靠多 profile 和事件驱动把吞吐堆上去；Volcano 是"每周期一个 Session"（所有待调度 Pod 在同一份快照里按 queue → job → task 三层优先级统一分配），天然支持 gang、公平 share、跨队列回收，代价是调度周期是串行批处理，单 Pod 延迟和水平扩展能力都不如前者。

---

## 1. 整体组件架构

### 1.1 三个进程各管什么

| 进程 | 入口 | 核心职责 | 源码落点 |
|---|---|---|---|
| `vc-scheduler` | `cmd/scheduler/app/server.go:53` `func Run(opt *options.ServerOption) error` | 监听 Pod / Node / PodGroup / Queue，维护集群 cache；周期性开 Session 跑 action + plugin；Bind / Evict / 更新 PodGroup 与 Queue 状态 | `pkg/scheduler/` |
| `vc-controller-manager` | `cmd/controller-manager/app/server.go:134` `func startControllers(config *rest.Config, opt *options.ServerOption) func(ctx context.Context)` | 启动 6 个 controller：`pg-controller`、`queue-controller`、`job-controller`、`jobtemplate-controller`、`jobflow-controller`、`gc-controller` | `pkg/controllers/` |
| `vc-webhook-manager` | `cmd/webhook-manager/app/server.go:43` `func Run(config *options.Config) error` | 注册 8 条 admission 路径（jobs / podgroups / queues / pods 各一对 mutate + validate），挂到 `http.HandleFunc(service.Path, service.Handler)`，再把 CABundle 回填到 WebhookConfiguration | `pkg/webhooks/` |

三个进程都走 leader election（scheduler 在 `cmd/scheduler/app/server.go:128` `leaderelection.RunOrDie`，controller-manager 同样在 `Run` 里）。controller 这边的扩展方式很直接：各 controller 包在 `init()` 里调 `framework.RegisterController(&pgcontroller{})`（`pkg/controllers/podgroup/pg_controller.go:42`），统一实现 `pkg/controllers/framework/interface.go:49` 的 `Controller` 接口：

```go
type Controller interface {
	Name() string
	Initialize(opt *ControllerOption) error
	Run(stopCh <-chan struct{})
}
```

`startControllers` 用 `framework.ForeachController` 逐个 `Initialize` 再 `go c.Run(ctx.Done())`，`--controllers` 参数决定启停。

```mermaid
flowchart LR
  subgraph workload["工作负载"]
    VCJOB["vcJob<br/>batch.volcano.sh"]
    POD["普通 Pod / RS / STS<br/>schedulerName=volcano"]
  end
  subgraph apiserver["kube-apiserver"]
    CRD["CRD: PodGroup / Queue"]
  end
  subgraph cm["vc-controller-manager"]
    PGC["pg-controller"]
    QC["queue-controller"]
    JC["job-controller"]
    OTHER["jobtemplate / jobflow / gc"]
  end
  subgraph wh["vc-webhook-manager"]
    WHJ["jobs mutate+validate"]
    WHQ["queues mutate+validate"]
    WHPG["podgroups mutate+validate"]
    WHP["pods mutate+validate"]
  end
  subgraph sched["vc-scheduler"]
    CACHE["cache.SchedulerCache"]
    SESS["framework.Session"]
    ACT["actions<br/>enqueue / allocate / reclaim / preempt / backfill"]
    PLG["plugins<br/>gang / priority / proportion / drf / predicates / nodeorder"]
    IO["Binder / Evictor / StatusUpdater"]
  end
  VCJOB -->|create| apiserver
  POD -->|create| apiserver
  apiserver -->|admission review| wh
  wh -.->|patch 或拒绝| apiserver
  apiserver -->|watch Pod / PodGroup / Queue| cm
  PGC -->|create 默认 PodGroup<br/>patch Pod annotation| apiserver
  JC -->|create PodGroup<br/>create Pods| apiserver
  QC -->|QueueStatus.state| apiserver
  apiserver -->|watch| CACHE
  CACHE -->|Snapshot 每周期| SESS
  SESS --> ACT
  ACT --> PLG
  ACT --> IO
  IO -->|Bind / Delete / UpdateStatus| apiserver
```

### 1.2 PodGroup 与 Queue：两个 CRD 把生命周期串起来

CRD 类型定义在 `volcano.sh/apis/pkg/apis/scheduling/v1beta1/types.go`（模块版本 `v1.11.1-0.20250423093821-61bafe877200`）。和调度直接相关的字段如下：

| 对象 | 字段 | 作用 | 谁写 |
|---|---|---|---|
| `PodGroupSpec.MinMember`（:177） | 最少要凑齐几个 Pod 才允许一起起 | gang 插件用 `job.MinAvailable` 做校验 | 创建方（pg-controller / job-controller / 用户） |
| `PodGroupSpec.MinTaskMember`（:182） | 每个任务角色的最少副本数 | `gang.CheckTaskValid / CheckTaskReady` | job-controller 从 `task.MinAvailable` 汇总 |
| `PodGroupSpec.Queue`（:188） | 所属队列名，**唯一关联字段** | scheduler 侧转成 `JobInfo.Queue`（`pkg/scheduler/api/job_info.go:405`） | 创建方；空值由 cache 回落到 `defaultQueue`（`cache/event_handlers.go:711-713`） |
| `PodGroupSpec.PriorityClassName`（:197） | 整个组的优先级 | `cache.Snapshot()` 换算成 `JobInfo.Priority`（`cache/cache.go:1358-1363`） | 创建方 |
| `PodGroupSpec.MinResources`（:202） | 入队时要预留的最小资源 | proportion / capacity 的 `JobEnqueueable` 判断 | job-controller `calcPGMinResources`；pg-controller `CalTaskRequests` |
| `PodGroupStatus.Phase`（:208） | `Pending / Inqueue / Running / Completed / Unknown` | 见下面的状态机 | **只有 scheduler 写**（`framework/session.go:304` `jobStatus`） |
| `QueueSpec.Weight`（:354） | 按权重分配的份额 | proportion 的 `deserved` 水位填充 | 用户 / webhook 默认 1 |
| `QueueSpec.Reclaimable`（:360） | 本队列资源能否被别的队列回收 | reclaim action 的 `q.Reclaimable()`（`api/queue_info.go:74`） | webhook 默认 `true` |
| `QueueSpec.Guarantee`（:366）/ `Capability`（:357） | 保底资源 / 硬上限 | proportion 的 `realCapability`、`overused` 判定 | 用户 |
| `QueueSpec.Parent`（:376）/ `Deserved`（:380）/ `Priority`（:384） | 层级队列、应得资源、队列优先级 | capacity 插件（层级）、proportion 的 `QueueOrderFn` | 用户；`root` 队列的 `Deserved` 由 scheduler 每周期回写（`session.go:243-282`） |
| `QueueStatus.State`（:292） | `Open / Closing / Closed / Unknown` | 关闭队列时等存量 PodGroup 退出 | queue-controller 状态机 |
| `QueueStatus.Allocated`（:310） | 当前已分配资源 | 只读观察用 | **只有 scheduler 写**（`cache/cache.go:323` `UpdateQueueStatus`） |

PodGroup phase 的推进全在 scheduler 里，这点容易走偏。`pg-controller` 现在只干一件事：给 `schedulerName=volcano` 的普通 Pod（开启 `WorkLoadSupport` 特性门时还包括 RS / STS）建一个默认 PodGroup，然后给 Pod 打上 `scheduling.k8s.io/group-name` 注解（`pkg/controllers/podgroup/pg_controller_handler.go:274` `createNormalPodPGIfNotExist`，名字由 `helpers.GeneratePodgroupName` 生成）。它不监听 PodGroup 自身的事件，也不改 phase。

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Pending : pg-controller / job-controller / 用户创建
  Pending --> Inqueue : enqueue action<br/>JobEnqueueable 投票通过<br/>（enqueue.go:95-97）
  Pending --> Inqueue : 未配置 enqueue 时<br/>allocate 直接改写<br/>（allocate.go:83-92）
  Inqueue --> Running : allocated 数 ≥ MinMember<br/>（session.go:329-330）
  Running --> Completed : 已分配的全部 Succeeded/Failed<br/>（session.go:332-333）
  Running --> Unknown : 有 Running 任务但本周期判定 Unschedulable<br/>（session.go:318-319）
  Running --> Pending : 任务数掉到 MinMember 以下
  Completed --> [*]
  Inqueue --> [*] : vcJob 结束时 job-controller 删 PodGroup
```

Queue 这边简单得多。`queue-controller` 监听 Queue 和 PodGroup 事件，用户通过 `volcano.sh/command` 注解下发 `open/close` 命令，状态机在 `pkg/controllers/queue/state/open.go:28` `func (os *openState) Execute(action v1alpha1.Action) error`：`Open` 收到 `Close` 时若队列里还有 PodGroup 就先进 `Closing`，等 PodGroup 清空再变 `Closed`；父队列关闭会把子队列标成 `Closed` 并打上 `volcano.sh/closed-by-parent` 注解。`syncQueue`（`queue_controller_action.go:48`）按 PodGroup phase 统计各类数量，但这些数字只喂给了 metrics，`status` 里只落 `state`。

把一个 vcJob 从提交到跑起来的完整链路画出来：

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant API as kube-apiserver
  participant WH as vc-webhook-manager
  participant JC as job-controller
  participant S as vc-scheduler
  participant QC as queue-controller

  U->>API: 创建 vcJob（spec.queue / minAvailable / tasks）
  API->>WH: jobs/mutate + jobs/validate
  WH-->>API: 补默认 queue=default、maxRetry=3 等<br/>校验队列存在、Open、非 root、叶子队列
  API-->>JC: Job Add 事件
  JC->>API: createOrUpdatePodGroup（名 = job名-jobUID）<br/>initiateJob（actions.go:232）
  API-->>S: PodGroup 事件进 SchedulerCache
  S->>S: enqueue：proportion/overcommit 投票 JobEnqueueable<br/>phase 改为 Inqueue（enqueue.go:95-97）
  S->>API: CloseSession 回写 PodGroup status
  API-->>JC: syncJob 看到 phase != Pending（actions.go:353）<br/>开始 createJobPod × N
  API-->>S: Pod 事件 → Pending 任务进入下一周期
  S->>S: allocate：JobValid（gang）→ 逐 task predicate / score<br/>JobReady 后 Statement.Commit
  S->>API: Pods().Bind() × N
  S->>API: CloseSession 回写 PodGroup phase=Running
  API-->>QC: PodGroup phase 变化 → 重新统计、同步父子队列状态
```

普通 Pod 的路径短一截：Pod 先被创建，`pg-controller` 看到 Add 事件后补建 PodGroup 并 patch 注解，之后和上面第 5 步起一样。

### 1.3 scheduler 内部模块

```mermaid
flowchart TD
  CMD["cmd/scheduler/app/server.go<br/>Run()"] --> SCH["pkg/scheduler/scheduler.go<br/>Scheduler.Run / runOnce"]
  SCH -->|每 schedulePeriod| FW["framework.OpenSession<br/>framework/framework.go:30"]
  FW -->|cache.Snapshot| CACHE["pkg/scheduler/cache<br/>SchedulerCache（informer + 一把 Mutex）"]
  CACHE --> SNAP["api.ClusterInfo<br/>Jobs / Nodes / Queues 快照"]
  SNAP --> SESS["framework.Session<br/>session.go / session_plugins.go / statement.go"]
  SESS --> ACT["actions<br/>enqueue / allocate / reclaim / preempt / backfill"]
  ACT -->|AddXxxFn 注册的闭包| PLG["plugins<br/>gang / priority / proportion / drf / predicates / nodeorder ..."]
  ACT -->|Statement| CACHE
  CACHE -->|BindFlowChannel → processBindTask（20ms）| IO["Binder / Evictor / StatusUpdater"]
  IO --> API["kube-apiserver"]
  SESS -->|CloseSession：jobUpdater ×16<br/>updateQueueStatus| IO
```

几个目录的分工：`cache/` 负责"真实世界是什么样"（informer、锁、快照、和 API server 的读写），`framework/` 定义 Session、插件注册表、Statement 事务和二十多个回调类型，`actions/` 是调度策略的执行顺序，`plugins/` 是每个扩展点的具体算法，`api/` 是 cache 和 session 共用的内部数据结构（`JobInfo / TaskInfo / NodeInfo / QueueInfo / Resource`）。`conf/` 里的 `SchedulerConfiguration`（`conf/scheduler_conf.go:23`）对应 configmap 的 YAML 结构。

---

## 2. 单次调度周期：`runOnce`

### 2.1 从 `Run` 到 `runOnce`

```go
// pkg/scheduler/scheduler.go
func (pc *Scheduler) Run(stopCh <-chan struct{}) {            // :84
	pc.loadSchedulerConf()                                     // 读 --scheduler-conf 指向的文件，解析 actions / tiers
	go pc.watchSchedulerConf(stopCh)                           // fsnotify 热加载
	pc.cache.SetMetricsConf(pc.metricsConf)
	pc.cache.Run(stopCh)                                       // 启动 informer、node worker、bind 消费者
	go wait.Until(pc.runOnce, pc.schedulePeriod, stopCh)       // :91 默认 --schedule-period=1s
	if options.ServerOpts.EnableCacheDumper {
		pc.dumper.ListenForSignal(stopCh)                      // SIGUSR1/2 导出 cache 快照
	}
	go runSchedulerSocket()
}

func (pc *Scheduler) runOnce() {                              // :100
	pc.mutex.Lock()                                            // 拷贝一份配置，避免热更新时读到半截
	actions, plugins, configurations := pc.actions, pc.plugins, pc.configurations
	pc.mutex.Unlock()

	conf.EnabledActionMap = make(map[string]bool)              // 给 allocate 判断"有没有配 enqueue"
	for _, action := range actions {
		conf.EnabledActionMap[action.Name()] = true
	}

	ssn := framework.OpenSession(pc.cache, plugins, configurations)   // :117
	defer func() {
		framework.CloseSession(ssn)                               // :119
		metrics.UpdateE2eDuration(metrics.Duration(scheduleStartTime))
	}()

	for _, action := range actions {                           // :123 严格按配置顺序，串行
		actionStartTime := time.Now()
		action.Execute(ssn)
		metrics.UpdateActionDuration(action.Name(), metrics.Duration(actionStartTime))
	}
}
```

`wait.Until` 的语义是"跑完一次，再等 `schedulePeriod`"，所以一个周期实际占时 = 本轮所有 action 的耗时 + 1s。周期越长，新 Pod 进 cache 到被调度的延迟越大，这是后面所有吞吐讨论的前提。

默认配置在 `pkg/scheduler/util.go:34` `DefaultSchedulerConf`：

```yaml
actions: "enqueue, allocate, backfill"
tiers:
- plugins: [priority, gang, conformance]
- plugins: [overcommit, drf, predicates, proportion, nodeorder]
```

`installer/volcano-development.yaml:4566-4579` 的 configmap 多了 `binpack`，并且给 `gang` 和 `drf` 加了 `enablePreemptable: false`。两份默认配置都**没有** `reclaim` 和 `preempt`，要用跨队列回收或队列内抢占，必须自己把 actions 改成社区推荐的 `"allocate, reclaim, allocate, preempt, allocate, backfill"`。

### 2.2 Session 创建：快照是怎么建出来的

`framework.OpenSession`（`framework/framework.go:30`）分四步：`openSession(cache)` 建骨架并拿快照，`GenerateNodeMapAndSlice` 建 k8s 风格的节点视图，`NewPodLister` 建 Pod 索引，再按 tier 顺序实例化插件并逐个 `OnSessionOpen`。

```mermaid
sequenceDiagram
  participant R as runOnce
  participant F as framework.OpenSession
  participant C as cache.Snapshot
  participant S as Session
  participant P as 各插件 OnSessionOpen

  R->>F: OpenSession(cache, tiers, configurations)
  F->>C: cache.Snapshot()
  Note over C: sc.Mutex.Lock() 独占锁<br/>节点逐个 Clone（串行）<br/>每个 job 一个 goroutine 并行 Clone<br/>wg.Wait() 后 Unlock
  C-->>F: *api.ClusterInfo
  F->>S: openSession：Jobs/Nodes/Queues 直接引用快照<br/>每个 job 的 PodGroup.Status 再 DeepCopy 一次<br/>累加 TotalResource
  F->>F: GenerateNodeMapAndSlice（每个节点 k8sframework.NewNodeInfo）
  F->>F: NewPodLister（每个已分配 Pod DeepCopy）
  loop tier 1 → tier 2，插件按配置顺序
    F->>P: plugin.OnSessionOpen(ssn) → ssn.AddXxxFn(...) 注册闭包
  end
  F-->>R: *Session
```

`cache.Snapshot()`（`cache/cache.go:1312-1405`）在锁内做了这些事，顺序很重要：

| 步骤 | 代码 | 并发性 | 复制内容 |
|---|---|---|---|
| 建 map | :1317-1327 | — | `NodeList` 用 `copy`，其余空 map |
| NUMA 刷新 | :1328-1330 | 串行 | 每个节点 `RefreshNumaSchedulerInfoByCrd()`，内部有 `DeepCopy` |
| CSI 节点状态 | :1332-1334 | 串行 | `value.Clone()`，小 map |
| 节点克隆 | :1336-1346 | **串行** | 只克隆 `Ready()` 的节点；`NodeInfo.Clone()` = `NewNodeInfo`（3 个 Resource + 2 个 GPU 设备对象）+ 对每个 task 再 `AddTask`（内部 `task.Clone()`） |
| 队列克隆 | :1348-1350 | 串行 | `QueueInfo.Clone()`，`*scheduling.Queue` 指针共享 |
| job 克隆 | :1355-1399 | **每 job 一个 goroutine** | 先回写 `value.Priority`（**这是对 cache 本体的写操作**），再 `JobInfo.Clone()`：`PodGroup.DeepCopy()` + 每个 task `Clone()` + 重建 `TaskStatusIndex`；map 写入用一把 `cloneJobLock` |
| namespace 配额 | :1376-1379 | 串行 | `QuotaStatus` map 直接共享 |

要点：`TaskInfo.Clone()`（`api/job_info.go:273-298`）只复制 `Resreq / InitResreq / NumaInfo / LastTransaction`，`Pod` 字段是**指针共享**（:282）。所以快照里的 TaskInfo 和 cache 里的 TaskInfo 指向同一个 `*v1.Pod`。Session 里 `ssn.Allocate` 直接写 `task.Pod.Spec.NodeName = hostname`（`session.go:486`），`SetPodResourceDecision` 直接改 `ti.Pod.ObjectMeta`（`job_info.go:264`），cache 一侧的 informer handler 读的也是同一个对象。今天没出事是因为这些写入的最终值和 apiserver 回传的一致，但从内存模型看这是一个潜在的数据竞争，第 3 节会再提。

`openSession`（`session.go:112-184`）拿到快照后，`Jobs / Nodes / Queues` 直接引用快照里的 map，不复制；但对每个 job 又做了一次 `*job.PodGroup.Status.DeepCopy()`（:166）存进 `podGroupStatus`，供 CloseSession 时比较状态是否变化。

### 2.3 默认配置下的注册与回调顺序

插件实例每个周期都是新的：`plugin := pb(plugin.Arguments)` 后立刻 `plugin.OnSessionOpen(ssn)`（`framework.go:42-46`）。`OnSessionOpen` 的全部工作就是把闭包塞进 Session 的各种 `map[string]XxxFn`。默认配置下谁注册了什么：

| 插件 | 注册的回调 | 位置 | 备注 |
|---|---|---|---|
| priority | `TaskOrderFn`（Pod priority 降序）、`JobOrderFn`（job priority 降序）、`PreemptableFn`、`JobStarvingFn` | `plugins/priority/priority.go:45-120` | |
| gang | `JobValidFn`、`ReclaimableFn` + `PreemptableFn`（同一个闭包）、`JobOrderFn`（未 Ready 的排前面）、`JobReadyFn`、`JobPipelinedFn`、`JobStarvingFn` | `plugins/gang/gang.go:51-160` | installer 里 `enablePreemptable: false`，即 gang 的 minAvailable 保护**只对 reclaim 生效** |
| conformance | `PreemptableFn` + `ReclaimableFn`（排除 `system-node-critical / system-cluster-critical` 和 `kube-system`） | `plugins/conformance/conformance.go:64-65` | |
| overcommit | `JobEnqueueableFn`、`JobEnqueuedFn` | `plugins/overcommit/overcommit.go:112,134` | `defaultOverCommitFactor = 1.2` |
| drf | `JobOrderFn`（DRF share 升序）、`PreemptableFn`（installer 关闭）、`QueueOrderFn` + `ReclaimableFn`（仅 `enableHierarchy` 时）、`EventHandler` | `plugins/drf/drf.go:245,260,318,339,342` | |
| predicates | `PrePredicateFn`、`PredicateFn`、`EventHandler`（分配/释放时同步 `PodLister` 与 `NodeMap`） | `plugins/predicates/predicates.go:216,335,390` | `OnSessionOpen` 每周期重新实例化 8 个 k8s filter 插件（:300-330） |
| proportion | `QueueOrderFn`（队列 priority 降序 → share 升序）、`ReclaimableFn`、`OverusedFn`、`AllocatableFn`、`PreemptiveFn`、`JobEnqueueableFn`、`EventHandler` | `plugins/proportion/proportion.go:245-391` | `OnSessionOpen` 先算每个队列的 `deserved`（:176-243） |
| nodeorder | `NodeOrderFn`、`BatchNodeOrderFn` | `plugins/nodeorder/nodeorder.go:286,336` | |

所有 `EnabledXxx` 开关默认都是 `true`（`plugins/defaults.go:24-43`）。回调的组合规则（`session_plugins.go`）决定了多个插件怎么"投票"：

| 组合规则 | 适用回调 | 语义 |
|---|---|---|
| 第一个非 0 说话的算 | `JobOrderFn`、`QueueOrderFn`、`TaskCompareFns`、`QueueOrderFn` 默认按创建时间、`JobOrderFn` 默认按创建时间 | tier 内按配置顺序，tier 间也按顺序，先给出非 0 结果的赢 |
| 全部通过才通过，第一个错误即返回 | `PredicateFn`、`JobReadyFn`、`Allocatable`、`Preemptive`、`ReservedNodes` | 典型的 AND |
| 求和 | `NodeOrderFn`、`BatchNodeOrderFn`、`NodeOrderMapFn`、`NodeOrderReduceFn` | 各插件打分相加 |
| 第一个失败的算 | `JobValidFn` | 任一插件拒绝就拒绝 |
| 投票（Permit=1 / Abstain=0 / Reject=-1） | `JobPipelinedFn`、`JobEnqueueableFn` | 同一 tier 内 Reject 一票否决，有 Permit 就不再看下一 tier |
| 第一个注册的 tier 决定 | `JobStarvingFn`、`TargetJob` | 后面的 tier 不再问 |
| 多数/并集 | `Overused`（任一 true 即 true）、`VictimTasks`（并集） | |
| 逐 tier 取交集 | `Reclaimable`、`Preemptable` | 同一 tier 内各插件结果取交集；任一插件给出空集则整体为空；第一个有结果的 tier 生效 |

三个 action 内部的回调触发顺序如下（默认 `enqueue, allocate, backfill`）：

| action | 执行顺序（`→` 表示调用） | 关键判定 |
|---|---|---|
| `enqueue`（`actions/enqueue/enqueue.go:44-104`） | 遍历 jobs → 建队列 PQ（`QueueOrderFn`）→ 建待入队 job PQ（`JobOrderFn`）→ `JobEnqueueable(job)` → `JobEnqueued(job)` → `Phase = Inqueue` | `JobEnqueueable` 由 overcommit（按 1.2 倍放大后的空闲资源，能否容纳已入队 job 的 minResources 总和再加本 job）和 proportion（`minResources + allocated + inqueue − elastic ≤ realCapability`）投票 |
| `allocate`（`actions/allocate/allocate.go:55-343`） | `pickUpQueuesAndJobs`：`JobValid`（gang 校验 `ValidTaskNum ≥ MinMember`）→ 队列 PQ / job PQ → `allocateResources`：弹队列 → `Overused(queue)` → 弹 job → 建待调度 task PQ（跳过 BestEffort 和 scheduling gated）→ `allocateResourcesForTasks`：`Allocatable(queue, task)` → `TaskHasFitErrors` 短路 → `PrePredicateFn` → `PredicateNodes`（16 并行，内部先比 `FutureIdle` 再调 `PredicateForAllocateAction`）→ 两档候选（idle 优先，其次 futureIdle）→ `PrioritizeNodes`（16 并行）→ `BestNodeFn` 或 `SelectBestNode` → `stmt.Allocate` 或 `stmt.Pipeline` → 回调 `EventHandler.AllocateFunc` → `JobReady(job)` → `stmt.Commit()`，否则若 `!JobPipelined(job)` 则 `stmt.Discard()` | 快照里 Pending 的 PG 若没配 enqueue，这里直接改成 Inqueue（:83-92） |
| `backfill`（`actions/backfill/backfill.go:52-189`） | 只挑 `BestEffort` 任务（`pickUpPendingTasks` 里会先把 Pipelined 的 BestEffort 任务 `UnPipeline`）→ `PrePredicateFn` → `PredicateNodes` → `PrioritizeNodes` → `ssn.Allocate`（Session 级，立即 `dispatch`） | 不走 Statement，不检查队列配额 |

```mermaid
sequenceDiagram
  participant SCH as Scheduler.runOnce
  participant SSN as Session
  participant PLG as 插件闭包
  participant ST as Statement
  participant C as SchedulerCache

  SCH->>SSN: OpenSession（Snapshot + OnSessionOpen）
  SCH->>SSN: enqueue.Execute
  SSN->>PLG: QueueOrderFn / JobOrderFn / JobEnqueueable / JobEnqueued
  SCH->>SSN: allocate.Execute
  loop 按 queue → job → task 三层优先级
    SSN->>PLG: Overused(queue) → Allocatable(queue, task)
    SSN->>PLG: PrePredicateFn → PredicateFn（predicates）
    SSN->>PLG: BatchNodeOrderFn / NodeOrderMapFn / NodeOrderReduceFn
    SSN->>ST: stmt.Allocate(task, node)
    ST->>C: GetPodVolumes / AllocateVolumes（VolumeBinder 自带锁）
    ST->>PLG: EventHandler.AllocateFunc（proportion/drf 更新 share）
    SSN->>PLG: JobReady(job)
  end
  SSN->>ST: Commit() → cache.AddBindTask（加锁）→ BindFlowChannel
  SSN->>ST: 或 Discard() 回滚
  SCH->>SSN: backfill.Execute（BestEffort 任务，ssn.Allocate 直接 dispatch）
  SCH->>SSN: CloseSession
```

### 2.4 CloseSession：状态怎么回写

`CloseSession`（`framework.go:54`）先按 `ssn.plugins` 这个 map 的随机顺序调 `OnSessionClose`——gang 在这里给每个 job 打 `Unschedulable` 或 `Scheduled` 条件（`gang.go:162-226`）——然后 `closeSession`（`session.go:284`）做三件事：

1. `jobUpdater.UpdateAll()`：`workqueue.ParallelizeUntil(ctx, 16, len(jobs), ...)`，每个 worker 调 `jobStatus(ssn, job)` 算新 phase，和 `podGroupStatus` 里存的旧状态比对，变了才 `cache.UpdateJobStatus`（`job_updater.go:107-118`）。
2. `cache.UpdateJobStatus`（`cache.go:1505`）：先 `UpdatePodGroup`（一次 `Update` API），再 `RecordJobStatusEvent`，后者对这个 job 所有 `Allocated / Pending / Pipelined` 的任务用 16 个 worker 调 `taskUnschedulable`，条件或 `nominatedNodeName` 变了才 `UpdatePodStatus`。
3. `updateQueueStatus(ssn)`（`session.go:187`）：遍历所有 job 的 `TaskStatusIndex` 累加每个队列的 allocated（含父队列逐级累加），和当前值 `DeepEqual` 不同才 `UpdateQueueStatus`（一次 `ApplyStatus`）；`root` 队列额外走一次 `Update`（写 `Spec.Deserved / Guarantee`）和一次 `ApplyStatus`。

---

## 3. cache 与 framework：同步、锁和深拷贝

### 3.1 锁模型：一把独占 `Mutex`

`SchedulerCache` 把 `sync.Mutex` 直接嵌进结构体（`cache/cache.go:101`），`Jobs / Nodes / Queues / PriorityClasses / CSINodesStatus / NamespaceCollection` 全在这一把锁下面。没有读写锁，没有分片。

| 持锁方 | 代码 | 锁内做什么 | 触发频率 |
|---|---|---|---|
| Pod informer handler | `event_handlers.go:375-447` `AddPod / UpdatePod / DeletePod` | `UpdatePod` 走 `deletePod(oldPod)` + `addPod(newPod)`：构造 **3 次** `NewTaskInfo`（`allocatedPodInCache` 1 次、`deletePod` 1 次、`addPod` 1 次），`addPod` 里还会查 PVC / PV / StorageClass lister 算 CSI 卷数（:93-154） | 每个 Pod 事件一次；一个 Pod 的生命周期通常有 5 次以上 Update |
| Node 同步 worker | `cache.go:1197` `processSyncNode` → `event_handlers.go:591` `SyncNode` → `:492` `AddOrUpdateNode` | `SetNode` 先 `Clone()` 整台节点做干跑（`node_info.go:319`），再重算资源 | `--node-worker-threads=20` 个 worker 消费 `nodeQueue`；node handler 本身只是 `nodeQueue.Add`，不抢锁 |
| PodGroup / Queue handler | `event_handlers.go:741-899` | `scheme.Convert` 在锁外；`UpdateXxx` 先比 `ResourceVersion` 跳过无变化事件（:779、:863）；锁内只做 map 读写 | 每个对象事件一次 |
| `Snapshot` | `cache.go:1313` | 2.2 节那张表的全过程 | 每周期一次 |
| `Evict` | `cache.go:859` | 改状态、`node.UpdateTask`、`scheme.Convert` PodGroup、发 event；真正的 `UpdateStatus + Delete` API 在 goroutine 里（:895） | 每次驱逐一次 |
| `AddBindTask` | `cache.go:1217` | 改状态为 `Binding`、`node.AddTask`、**然后持锁往 `BindFlowChannel` 发送**（:1256） | 每个绑定一次，和 Snapshot 互斥 |
| `processCleanupJob` / `parseErrTaskKey` / `UpdateSchedulerNumaInfo` / `setMetricsData` / `String` | `cache.go:1081-1112, 1126-1149, 997, 1573, 1408` | 短临界区 | 低频 |

`BindFlowChannel` 容量 5000（`cache.go:459`），消费者 `processBindTask` 每 20ms 跑一次（`cache.go:821`）。正常运行时 buffer 不会满，但一旦 apiserver 变慢、绑定积压超过 5000，`AddBindTask` 会在**持锁**状态下阻塞在 channel 发送上，把 informer handler 和下一轮 Snapshot 全部卡住。这是一个明确的背压传导路径。

```mermaid
flowchart LR
  subgraph writers["抢同一把 Mutex 的各方"]
    direction TB
    EV["Pod informer handler<br/>每事件 1-3 次 NewTaskInfo"]
    PG["PodGroup / Queue handler"]
    SNAP["Snapshot<br/>每周期一次，持锁做全量克隆"]
    EVICT["Evict"]
    BIND["AddBindTask<br/>锁内发送 BindFlowChannel"]
    NODE["AddOrUpdateNode<br/>SetNode 干跑克隆"]
  end
  EV --> M{{"SchedulerCache.Mutex"}}
  PG --> M
  SNAP --> M
  EVICT --> M
  BIND --> M
  NODE --> M
  M -.->|"持锁时间 = 快照耗时"| BLOCK["所有 informer 事件排队<br/>cache 滞后于 apiserver"]
```

### 3.2 深拷贝路径盘点

| 路径 | 频率 | 复制内容 | 真实开销 |
|---|---|---|---|
| `NodeInfo.Clone()`（`node_info.go:194-222`） | Snapshot 每节点一次；`SetNode` 每次节点更新一次 | `NewNodeInfo`：3 个 Resource + gpushare / vgpu 两个设备对象；每个 task `AddTask` → 又一次 `task.Clone()`；`NumaInfo` / `ResourceUsage` / `NumaSchedulerInfo` 各 `DeepCopy`；`CloneImageSummary` 复制镜像表 | O(节点上的 task 数)，**串行** |
| `JobInfo.Clone()`（`job_info.go:651-688`） | Snapshot 每 job 一次 | `PodGroup.Clone()` 是真正的 `DeepCopy`（`pod_group_info.go:40-45`，含 annotation / label map）；每个 task `Clone()`；重建 `TaskStatusIndex` | O(task 数)，每 job 一个 goroutine |
| `TaskInfo.Clone()`（`job_info.go:273-298`） | Snapshot 时每个 task **两次**（节点一份、job 一份）；preempt / reclaim 收集受害者时每个一次（`preempt.go:266-268`、`reclaim.go:169`）；`NodeInfo.AddTask` 每次一次 | 2 个 `Resource.Clone()`（各含一个 map 分配，`resource_info.go:136-151`）+ `NumaInfo` + `LastTransaction`；**Pod 指针共享** | 约 0.3-0.5 µs/次 |
| `PodGroup.Status.DeepCopy()` | `openSession` 每 job 一次（`session.go:166`） | 条件列表、计数 | 串行，小对象 |
| `task.Pod.DeepCopy()` | `NewPodLister` 每个已分配 Pod 一次（`framework/util.go:83`，经 `copyTaskPod` :123-127） | 完整 `v1.Pod`：容器列表、资源 map、注解、状态 | **约 3-8 µs/个，串行，O(已分配 Pod 数)** |
| `k8sframework.NewNodeInfo(node.Pods()...)` | `GenerateNodeMapAndSlice` 每节点一次（`framework/util.go:225-235`） | k8s `NodeInfo` 不复制 Pod，但逐 Pod 重算 `RequestedResources` 等聚合值 | O(Pod 数)，串行 |
| `node.DeepCopy()` | `SyncNode` 每次节点事件一次（`event_handlers.go:611`） | 整个 Node 对象（镜像列表往往不小） | 锁外 |
| `PodGroup.DeepCopy()` | `dumper`、`RecordJobStatusEvent` 等 | — | 低频 |

把这些放到一个时间轴上看，一个周期里"还没开始调度就已经花掉"的串行工作：

| 阶段 | 是否持 cache 锁 | 复杂度 | 量级估算（Pod DeepCopy 按 5 µs，其余按 0.3-1.5 µs/任务） |
|---|---|---|---|
| Snapshot 节点克隆 | 是 | O(总 task 数) | 20k Pod ≈ 20-40 ms；100k Pod ≈ 100-200 ms |
| Snapshot job 克隆 | 是 | O(task 数 / 并行度)，但 goroutine 创建有开销 | 20k ≈ 10-20 ms |
| `podGroupStatus` DeepCopy | 否 | O(job 数) | 几 ms |
| `NewPodLister` | 否 | O(已分配 Pod 数) × Pod DeepCopy | **20k ≈ 100 ms；100k ≈ 500 ms** |
| `GenerateNodeMapAndSlice` | 否 | O(Pod 数) | 20k ≈ 30 ms |
| proportion / drf / predicates 的 `OnSessionOpen` | 否 | 各 O(task 数) | 每个插件 5-20 ms |

这些数字是用源码结构推出来的量级，不是实测；但方向很明确：**周期固定成本和集群 Pod 总数成正比，而不是和本周期待调度的 Pod 数成正比**。一个大部分 Pod 都在稳态运行的 10 万 Pod 集群，每秒也要为这 10 万 Pod 付一遍克隆税。

### 3.3 1000 Pods/s 下的瓶颈量化

先定义场景：稳态每秒完成 1000 个 Pod 的调度，集群总 Pod 数记为 T，节点数记为 N。

**事件侧**。一个 Pod 从创建到 Running，scheduler cache 至少经历 Add、若干次 Update（`PodScheduled` 条件、绑定后 `nodeName`、kubelet 上报）、Delete。保守按 5 个事件算，1000 Pods/s 对应约 5000 个 Pod 事件/s，每个 `UpdatePod` 在锁内构造 3 次 `NewTaskInfo`（约 1-2 µs/次）加 map 操作。锁占用大约 5000 × 10-20 µs ≈ **50-100 ms/s**，单看不高。问题在于它和 Snapshot 共享同一把锁：Snapshot 持锁 100-200 ms 期间，informer 的单个分发 goroutine 被卡住，之后要追着处理积压的事件，cache 相对 apiserver 的滞后在 0.1-0.3 s 这个量级上抖动。

**快照侧**。如 3.2 节，每周期 200-800 ms 的固定成本（取决于 T），全部落在 `runOnce` 的关键路径上。周期实际耗时 = 固定成本 + action 耗时 + 1s 等待。

**绑定侧**。`DefaultBinder.Bind`（`cache.go:190-211`）逐 Pod 调 `Pods().Bind()`，k8s 没有批量绑定接口。默认 `BATCH_BIND_NUM` 未设置 → `batchNum = 1`，`processBindTask` 每收到 1 个任务就起一个 goroutine 去绑定，并发度只受客户端限速约束。`--kube-api-qps` / `--kube-api-burst` 默认 2000 / 2000（`cmd/scheduler/app/options/options.go:40-41`），而且 binder、StatusUpdater、Evictor、informer 共用同一个 `kubeClient`，也就是**同一个令牌桶**；只有 PodGroup / Queue 的写入走独立的 `vcClient`，有自己的配额。1000 Pods/s 的绑定本身吃掉一半配额，再叠加下面这些写入。

**回写侧**。scheduler 每个 Pod 至少写 1 次 Bind；此外还有：

| 写操作 | 触发条件 | 频率 |
|---|---|---|
| `UpdatePodGroup`（`Update`） | job 的 phase / Running / Succeeded / Failed 计数或 conditions 变化 | 每个 job 每周期至多 1 次；job 在凑 gang 的那几个周期里每周期都会变 |
| `UpdatePodStatus`（`UpdateStatus`） | `taskUnschedulable`（`cache.go:1022-1067`）对 `Allocated / Pending / Pipelined` 任务，`PodScheduled` 条件的 reason / message 或 `nominatedNodeName` 变化 | **Pending 任务的 message 是 `FitErrors.Error()`，节点数、原因计数一变就触发；Allocated 但 job 未 Ready 的任务 message 含节点名，换节点就触发**。一个 1000 Pod 的 gang job 等资源时，可能每周期产生上千次 `UpdateStatus` |
| `UpdateQueueStatus`（`ApplyStatus`）+ root 队列 `Update` | allocated 变化 | 每个有变化的队列每周期 1 次 |
| Evict：`UpdateStatus` + `Delete` + Event | reclaim / preempt | 每个受害者 2 次写 |
| Event | 每次绑定、驱逐、PodGroup 事件 | 走独立的 `eventClient`，但也是 API 写 |

把这些加在一起，稳态下 scheduler 对 apiserver 的写 QPS 大致是 `N(bind) + N(状态抖动的 Pod) + jobs + queues`，1000 Pods/s 时在 **1000-3000 次/s** 这个区间，和 2000 的限速器撞线是大概率事件。作为对照，Godel 那篇分析里的结论是 1000 Pods/s 约 2100 次/s ETCD 写入、客户端 QPS 开到 10000；Volcano 的差异在于多了一大块 PodStatus 回写。

### 3.4 现有的优化点与可改进项

源码里已经有不少针对性的优化，值得先列清楚，再谈还能做什么：

| 已有优化 | 位置 | 效果 |
|---|---|---|
| node / CSI 事件只入 `nodeQueue`，由 20 个 worker 异步同步 | `event_handlers.go:547-589`、`cache.go:811-813` | 心跳类高频事件不在 informer goroutine 里抢锁 |
| PodGroup / Queue 更新先比 `ResourceVersion` | `event_handlers.go:779, 863` | 跳过 status 回流造成的无变化事件 |
| 已分配 Pod 带 `nodeName` 为空的更新直接忽略 | `event_handlers.go:294-312` | 避免绑定后被旧事件冲掉 |
| Predicate 16 并行 + 自适应节点数（`50 − N/125`，下限 5% / 100 个）+ 按任务组的错误缓存 + 轮转起点 | `util/predicate_helper.go:24-107`、`util/scheduler_helper.go:47-66` | 和 kube-scheduler 同一套思路 |
| `PrioritizeNodes` 16 并行 | `scheduler_helper.go:96` | |
| job 克隆并行 | `cache.go:1396-1399` | 节点克隆仍是串行 |
| CloseSession 回写 16 并行，且只在状态变化时写 | `job_updater.go:63-65`、`cache.go:1482` | 减少 API 写 |
| Evict 的 API 调用丢到 goroutine | `cache.go:895` | 不持锁做网络 IO |
| `TaskInfo.Clone` 共享 Pod 指针、`QueueInfo.Clone` 共享 Queue 指针 | `job_info.go:282`、`queue_info.go:69` | 避开了最贵的 DeepCopy，代价是共享可变状态 |
| 多 scheduler 分片（`MULTI_SCHEDULER_ENABLE` + 一致性哈希） | `cache/util.go:36-58, 99-119` | 按 job 哈希分片，水平扩展的现成入口 |
| `predicate.CacheEnable`、`--minimum-feasible-nodes` 等参数 | `benchmark/sh/custom_scheduler_config.yaml` | 官方 benchmark 配置只保留 `predicates` 插件，把 gang / proportion 全摘了 |

在这个基础上，按收益和风险排一下可改进的方向：

1. **`Snapshot` 改成增量**。给 `JobInfo / NodeInfo` 加 generation，每周期只克隆自上次快照后变过的对象，kube-scheduler 的 `UpdateSnapshot`（k8s `pkg/scheduler/backend/cache/cache.go:185-260`）就是这个思路。这是收益最大的一项，但 Session 侧"共享 Pod 指针并直接写入"的习惯必须一起改，否则增量快照会读到被上一周期改过的对象。
2. **把 Pod 状态更新事件挡在锁外**。`updatePod` 里先比较和调度相关的字段（容器资源、注解、优先级、`nodeName`、phase），没变就直接返回，别构造 3 次 `NewTaskInfo`；CSI 卷计数的结果也可以按 Pod spec 哈希缓存。
3. **`NewPodLister` 改成按需拷贝**。`GetPod` 已经有"缓存里没有就现拷"的回退逻辑（`framework/util.go:131-143`），说明预先全量拷贝不是必需的。
4. **`AddBindTask` 把 channel 发送挪到解锁之后**。先把任务收集到局部切片，`Unlock` 后再发送，切断背压传导。
5. **限制 PodStatus 回写**。对 Pending 任务的 `UpdateStatus` 做节流（例如只在 reason 变化时写，message 变化不写），或者按周期合并；对一个 job 内大量同质 Pod 只更新有代表性的几个。
6. **客户端限速拆分**。绑定、状态更新、informer 各用独立的 `rest.Config` 限速器，或者直接把 QPS 提到和 Godel 同一量级；同时评估 `BATCH_BIND_NUM` 调大对 apiserver 突发压力的影响。
7. **插件共享一遍扫描**。proportion / drf / capacity 各自遍历全部任务算 allocated / request，可以在快照阶段算一次挂到 `JobInfo` 上（`JobInfo.Allocated` 其实已经有了）。
8. **`Snapshot` 里的 `Priority` 回写挪出锁**，顺手把这把 `Mutex` 换成 `RWMutex`，让 `Snapshot` 走 `RLock`。前提是第 1 条里的共享指针问题已经解决。

---

## 4. 队列资源不足时：Reclaim 与 Preempt 的调用链

### 4.1 先看判定条件

六个 Session 回调决定了"谁可以被回收、谁可以去抢"：

| 回调 | 注册者 | 判定逻辑 | 用在哪 |
|---|---|---|---|
| `JobStarving(job)` | priority：`ReadyTaskNum + WaitingTaskNum < len(Tasks)`（`priority.go:116-120`）；gang：`WaitingTaskNum + ReadyTaskNum < MinAvailable`（`gang.go:154-159`） | 这个 job 还缺资源。两者在同一 tier，必须都返回 true | reclaim / preempt 挑选发起者 |
| `Overused(queue)` | proportion：`deserved ≤ allocated`（`proportion.go:287-299`） | 队列已经超过应得份额，不再给它分配 | allocate / reclaim 弹出队列后的第一道检查 |
| `Allocatable(queue, task)` | proportion：队列 `Open` 且 `allocated + task ≤ deserved`（:314-320）；capacity：沿父链逐级检查 `realCapability`（`capacity.go:164-179, 741-757`） | 这个任务放进队列会不会超额 | allocate 每个任务、preempt 的终止条件 |
| `Preemptive(queue, task)` | proportion：和 `Allocatable` 同一判定（:321-325）；capacity：`allocated + task` 在任务所用维度上不超过 `deserved`（:141-162） | **发起回收的队列自己必须还没超额**，否则没资格去抢别人的 | reclaim 的准入检查 |
| `Reclaimable(reclaimer, reclaimees)` | gang（保护受害者 job 的 `ReadyTaskNum > MinAvailable`）→ proportion（受害者所在队列 `allocated > deserved`）→ capacity（ additionally 保证不跌破 `guarantee`）→ drf（层级模式）→ conformance（排除关键 Pod） | 这些候选里哪些真的可以回收 | reclaim 选受害者，逐 tier 取交集 |
| `Preemptable(preemptor, preemptees)` | priority（受害者 job / task 优先级更低）→ gang（installer 关闭）→ drf（installer 关闭）→ conformance | 队列内抢占的受害者筛选 | preempt 选受害者 |

### 4.2 gang 插件在这里的角色

gang 注册的 `preemptableFn`（`gang.go:83-105`）同时挂到 `Reclaimable` 和 `Preemptable` 上。它用 `jobOccupiedMap` 记录每个受害者 job 还剩多少"可牺牲"的 Ready 任务：初始值是 `job.ReadyTaskNum()`，每选中一个受害者就减一，一旦 `≤ MinAvailable` 就不再从这个 job 里挑。这就是 gang 语义在抢占场景里的落点——**回收或抢占不允许把一个正在跑的 job 打到 minAvailable 以下**。

另外两处和 gang 相关：`JobStarvingFn` 让 reclaim / preempt 只为"还没凑齐"的 job 发起；`JobPipelinedFn` 决定 preempt 的事务能不能提交（见 4.4）。注意 installer 的默认配置把 gang 的 `enablePreemptable` 关掉了，所以在默认部署里，队列内 preempt **不会**保护受害 job 的 minAvailable，只有 reclaim 会。

### 4.3 Reclaim：跨队列回收

配置了 `reclaim` action 后的调用链（`actions/reclaim/reclaim.go`）：

```mermaid
flowchart TD
  A["reclaim.Execute(ssn)<br/>reclaim.go:40"] --> B["遍历 jobs<br/>跳过 Pending、JobValid 不通过<br/>JobStarving(job) 的 job 进 preemptorsMap<br/>其 Pending 任务进 preemptorTasks<br/>:53-85"]
  B --> C{"queues.Pop()<br/>QueueOrderFn"}
  C --> D{"Overused(queue)?<br/>:97"}
  D -->|是| C
  D -->|否| E["jobs.Pop() → tasks.Pop()<br/>JobOrderFn / TaskOrderFn<br/>再查一次 JobStarving<br/>:107-114"]
  E --> F{"PreemptionPolicy==Never?<br/>:117"}
  F -->|是| C
  F -->|否| G{"Preemptive(queue, task)<br/>proportion / capacity<br/>:128"}
  G -->|不通过| C
  G -->|通过| H["PrePredicateFn(task)<br/>:133"]
  H --> I["GetUnschedulableAndUnresolvableNodesForTask<br/>:140"]
  I --> J{"逐节点<br/>PredicateForPreemptAction(task, n)<br/>:144"}
  J -->|不通过| J
  J -->|通过| K["收集 reclaimees：n.Tasks 中 Running、Preemptable<br/>且 job.Queue != 发起者队列<br/>且受害者队列 Reclaimable()<br/>每个 task.Clone()<br/>:151-171"]
  K --> L["victims = ssn.Reclaimable(task, reclaimees)<br/>gang → proportion → capacity 取交集<br/>:178"]
  L --> M["util.ValidateVictims(task, n, victims)<br/>FutureIdle + Σvictim ≥ InitResreq<br/>:180"]
  M -->|不满足| J
  M -->|满足| N["BuildVictimsPriorityQueue(victims, task)<br/>VictimQueueOrderFn / JobOrderFn<br/>:185"]
  N --> O["逐个 ssn.Evict(reclaimee, 'reclaim')<br/>直到 reclaimed ≥ InitResreq<br/>:191-205"]
  O --> P["ssn.Pipeline(task, n.Name)<br/>:211"]
  P --> C
```

文字版调用树（带文件和行号）：

```text
reclaim.Action.Execute(ssn)                              actions/reclaim/reclaim.go:40
├── ssn.JobValid(job)                  → gang.validJobFn              gang.go:52-81
├── ssn.JobStarving(job)               → priority / gang               priority.go:116  gang.go:154
├── util.NewPriorityQueue(ssn.QueueOrderFn)                            reclaim.go:44
│     └── proportion.queueOrderFn（Spec.Priority 降序 → share 升序）   proportion.go:245-263
├── queues.Pop() → ssn.Overused(queue)                                 reclaim.go:96-100
│     └── proportion: deserved.LessEqual(allocated)                    proportion.go:287-299
├── ssn.Preemptive(queue, task)                                        reclaim.go:128
│     ├── proportion.queueAllocatable                                  proportion.go:301-325
│     └── capacity: !overused（含层级）                                 capacity.go:141-162
├── ssn.PrePredicateFn(task)                                           reclaim.go:133
├── for n in ssn.GetUnschedulableAndUnresolvableNodesForTask(task)     reclaim.go:140
│     ├── ssn.PredicateForPreemptAction(task, n)                       session.go:399
│     │     └── ssn.PredicateFn → predicates（8 个 k8s filter）        predicates.go:390
│     ├── for task in n.Tasks（Running && Preemptable && 跨队列 && q.Reclaimable()）
│     │     └── reclaimees = append(…, task.Clone())                   reclaim.go:151-171
│     ├── ssn.Reclaimable(task, reclaimees)                            session_plugins.go:159
│     │     ├── tier1 gang.preemptableFn（ReadyTaskNum > MinAvailable） gang.go:83-105
│     │     ├── tier1 conformance.evictableFn                          conformance.go:44-63
│     │     └── tier2 proportion.reclaimableFn（allocated > deserved） proportion.go:265-285
│     ├── util.ValidateVictims(task, n, victims)                       scheduler_helper.go:178
│     ├── ssn.BuildVictimsPriorityQueue(victims, task)                 session_plugins.go:813
│     │     └── 同 job 按 !TaskOrderFn，跨队列按 VictimQueueOrderFn     capacity.go:579（层级时）
│     ├── ssn.Evict(reclaimee, "reclaim")                              session.go:566
│     │     ├── cache.Evict → UpdateTaskStatus(Releasing) + node.UpdateTask
│     │     │     └── go Evictor.Evict(pod)  = UpdateStatus + Delete   cache.go:895-900  cache.go:227-257
│     │     ├── job.UpdateTaskStatus(reclaimee, Releasing)             session.go:574
│     │     └── EventHandler.DeallocateFunc（proportion 扣 allocated）  session.go:594-600
│     └── ssn.Pipeline(task, n.Name)                                   session.go:427
│           └── job.UpdateTaskStatus(Pipelined) + node.AddTask + AllocateFunc
└── queues.Push(queue)                                                 reclaim.go:226
```

几个值得注意的点：

- Reclaim 的对象**只跨队列**：`j.Queue != job.Queue` 这个条件（:163）把本队列的任务排除在外，本队列的事交给 preempt。
- 受害者所在队列必须 `Reclaimable()`，而 `root` 队列创建时就是 `Reclaimable: false`（`cache.go:495-547`），默认队列是 `true`。
- `ssn.Evict` 是 Session 级方法，**直接调 `cache.Evict` 删 Pod，没有 Statement，没有回滚**。如果这一轮后面 `Pipeline` 失败，被驱逐的 Pod 已经没了，只能在下一周期由 job controller 重建。这和 preempt 的事务化处理形成对比。
- 发起者被 `Pipeline` 到节点上（状态 `Pipelined`），等被驱逐的任务真正退出、节点资源释放后，下一周期的 allocate 会把它真正分配出去。

### 4.4 Preempt：队列内抢占

`actions/preempt/preempt.go` 分两轮：先做**同队列不同 job 之间**的抢占（:102-167），再做**同 job 内不同 task 之间**的抢占（:169-219）。每一轮都用 `Statement` 包起来。

```mermaid
flowchart TD
  A["preempt.Execute(ssn)<br/>preempt.go:53"] --> B["遍历 jobs：JobValid、JobStarving<br/>建 preemptorsMap / preemptorTasks / underRequest<br/>:65-98"]
  B --> C["第一轮：队列内 job 间<br/>for queue → preemptors.Pop()<br/>:102-112"]
  C --> D["stmt = NewStatement(ssn)<br/>:114"]
  D --> E["循环：JobStarving(preemptorJob) 且有待调度任务<br/>preemptor = tasks.Pop()<br/>:117-130"]
  E --> F["pmpt.preempt(ssn, stmt, preemptor, filter, ph)<br/>filter: 同队列 && 不同 job<br/>:132-150"]
  F --> G["ssn.JobPipelined(preemptorJob)?<br/>:157"]
  G -->|是| H["stmt.Commit()<br/>Evict → cache.Evict<br/>Allocate → cache.AddBindTask<br/>:158"]
  G -->|否| I["stmt.Discard()<br/>unevict / UnPipeline / unallocate<br/>continue 下一个 job<br/>:159-161"]
  H --> C
  I --> C
  C --> J["第二轮：同 job 内 task 间<br/>:169-219"]
  J --> K["stmt = NewStatement<br/>pmpt.preempt(… filter: 同 job) :191-208"]
  K --> L["stmt.Commit()<br/>:212"]
  L --> J

  subgraph preempt["pmpt.preempt（:225-336）"]
    direction TB
    P1["taskEligibleToPreempt<br/>PreemptionPolicy != Never"] --> P2["PrePredicateFn(preemptor)"]
    P2 --> P3["PredicateNodes(preemptor, allNodes,<br/>PredicateForPreemptAction, 错误缓存)<br/>16 并行"]
    P3 --> P4["PrioritizeNodes + SortNodes<br/>:248-250"]
    P4 --> P5["for node in selectedNodes"]
    P5 --> P6["preemptees = node.Tasks 中满足 filter 的 task.Clone()<br/>:263-270"]
    P6 --> P7["victims = ssn.Preemptable(preemptor, preemptees)<br/>priority → gang(默认关) → conformance<br/>:271"]
    P7 --> P8["ValidateVictims → BuildVictimsPriorityQueue<br/>:274-279"]
    P8 --> P9["逐个 stmt.Evict(preemptee, 'preempt')<br/>直到 Allocatable(queue) 且 InitResreq ≤ FutureIdle<br/>:283-306"]
    P9 --> P10["stmt.Pipeline(preemptor, node.Name, evictionOccurred)<br/>:319"]
  end

  F -.-> P1
```

`Statement` 的事务语义（`framework/statement.go`）：

| 操作 | `Statement.Xxx`（只改 Session 内状态，记录到 `operations`） | `Commit()`（:420，真正落到 cache 和 apiserver） | `Discard()`（:394，逆序回滚） |
|---|---|---|---|
| Evict | `Evict`（:60）：任务状态改 `Releasing`，`node.UpdateTask`，触发 `DeallocateFunc` | `evict`（:99）→ `cache.Evict`，失败则 `unevict` | `unevict`（:110）：状态改回 `Running`，触发 `AllocateFunc` |
| Pipeline | `Pipeline`（:145）：状态改 `Pipelined`，`node.AddTask`，触发 `AllocateFunc` | `pipeline` 是空函数（:206），什么都不做 | `UnPipeline`（:209）：状态改回 `Pending`，`node.RemoveTask` |
| Allocate | `Allocate`（:250）：**先调 `cache.GetPodVolumes / AllocateVolumes`**，状态改 `Allocated`，`node.AddTask` | `allocate`（:336）→ `cache.AddBindTask`（进绑定通道），状态改 `Binding` | `unallocate`（:358）：`RevertVolumes`，状态改回 `Pending` |

preempt 的关键在 `JobPipelined` 这一步（:157）：gang 的 `pipelinedFn` 要求 `CheckTaskPipelined() && IsPipelined()`，也就是 `WaitingTaskNum + ReadyTaskNum + PendingBestEffort ≥ MinAvailable`。抢占者 job 被逐个 task 尝试驱逐并 `Pipeline`，只有当它凑齐了 minAvailable，这一轮的驱逐才会 `Commit`；凑不齐就整体 `Discard`，受害者一个都不动。这正是gang 调度对抢占的要求：宁可不让抢，也不做半截。

### 4.5 两者对比

| 维度 | Reclaim | Preempt |
|---|---|---|
| 作用范围 | 跨队列：受害者必须在别的队列 | 队列内：第一轮同队列不同 job，第二轮同 job 不同 task |
| 发起条件 | 发起者队列未超额（`Preemptive`），发起 job `JobStarving`，队列未 `Overused` | 发起 job `JobStarving` |
| 受害者筛选 | `Reclaimable`：gang 保护 → proportion（受害者队列 `allocated > deserved`）→ capacity（不跌破 guarantee）→ conformance | `Preemptable`：priority（受害者 job/task 优先级更低）→ gang（installer 关闭）→ conformance |
| 事务性 | 无，`ssn.Evict` 立即生效 | `Statement`，`JobPipelined` 成立才 `Commit` |
| 终止条件 | 回收量 ≥ 发起者 `InitResreq` | 队列 `Allocatable` 且节点 `FutureIdle` 够用 |
| 结果状态 | 发起者 `Pipelined`，受害者 `Releasing` | 同上，但可回滚 |
| 默认是否启用 | 否（需在 actions 里加 `reclaim`） | 否（需在 actions 里加 `preempt`） |

### 4.6 默认配置下容易踩的坑

- `DefaultSchedulerConf` 和 installer 的 configmap 都没有 `reclaim / preempt`。开了之后，社区推荐的顺序是 `allocate, reclaim, allocate, preempt, allocate, backfill`，让每次回收或抢占后立刻再分配一轮。
- `gang.enablePreemptable: false`（installer）意味着队列内 preempt 不保护受害 job 的 minAvailable，只有 reclaim 保护。要根据业务决定是否打开。
- `priority` 插件的 `JobStarvingFn` 和 gang 的在同一个 tier，必须同时成立：既要有任务没分配完，又要 `WaitingTaskNum + ReadyTaskNum < MinAvailable`。一个 job 已经凑齐 minAvailable 但还有任务在排队时，不会发起抢占。
- reclaim 的驱逐没有回滚，驱逐量按 `InitResreq` 估算，实际释放要等 Pod 真正退出，中间至少隔一个周期。

---

## 5. Volcano Session/Plugin 模型 vs Kubernetes Scheduling Framework

k8s 这边以 `k8s.io/kubernetes v1.32.2` 为准。注意 1.32 把 framework 接口从 `k8s.io/kube-scheduler/framework` 挪回了主仓库的 `pkg/scheduler/framework`，Volcano 代码里 import 的也是这个路径。

### 5.1 概念对应关系

| kube-scheduler Scheduling Framework | Volcano | 差异 |
|---|---|---|
| 12 个扩展点接口：`QueueSort` / `PreFilter` / `Filter` / `PostFilter` / `PreScore` / `Score` / `Reserve` / `Permit` / `PreBind` / `Bind` / `PostBind` / `EnqueueExtensions`（k8s `pkg/scheduler/framework/interface.go:464-673`） | `Plugin` 接口只有 `OnSessionOpen / OnSessionClose`（`pkg/scheduler/framework/interface.go:35-41`），其余全是 `OnSessionOpen` 里注册的 20 多种回调 | k8s 的扩展点是框架预先定义的，Volcano 的扩展点是插件自己声明"我关心哪些阶段" |
| `QueueSort.Less`（k8s `pkg/scheduler/framework/plugins/queuesort/priority_sort.go:44`）：priority 降序，再按入队时间 | `QueueOrderFn` + `JobOrderFn` + `TaskOrderFn` 三层优先级（`session_plugins.go:525-646`） | k8s 只有一个 Pod 队列；Volcano 先排队列再排 job 再排 task，才能表达公平性和 gang |
| `PreFilter` → `Filter`（`RunFilterPlugins`，k8s `pkg/scheduler/framework/runtime/framework.go:872`） | `PrePredicateFn` → `PredicateFn`（`session_plugins.go:649-687`） | Volcano 的 predicates 插件内部复用了 k8s 的 8 个 filter 插件（`predicates.go:300-330`），但用的是自己的 `PodLister / NodeMap` |
| `PostFilter` → `DefaultPreemption.PostFilter`（k8s `pkg/scheduler/framework/plugins/defaultpreemption/default_preemption.go:93`）→ `Evaluator.Preempt`（k8s `pkg/scheduler/framework/preemption/preemption.go:231`）→ `DryRunPreemption / SelectCandidate / prepareCandidate` | `reclaim` / `preempt` 两个独立 action + `Reclaimable / Preemptable / JobPipelined` 回调 + `Statement` | k8s 是单 Pod 视角的 dry-run；Volcano 是 job 视角的事务，而且区分跨队列 / 队列内 |
| `Score`（`RunScorePlugins`，k8s `pkg/scheduler/framework/runtime/framework.go:1112`） | `NodeOrderFn / BatchNodeOrderFn / NodeOrderMapFn / NodeOrderReduceFn`，分数求和 | 结构对等，Volcano 多了批量打分接口 |
| `Reserve` → `assume`（k8s `pkg/scheduler/schedule_one.go:197, 208`） | `Statement.Allocate`（只改 Session 内状态） | 都是先假定后绑定；Volcano 还能在 `Discard` 时整体回滚 |
| `Permit`（`WaitOnPermit`，k8s `pkg/scheduler/schedule_one.go:231, 279`）：gang 的 `Wait` 语义 | `JobReady / JobPipelined`：凑齐才 `Commit` | k8s 的 gang 靠 Permit 插件（如 Coscheduling）在单个 Pod 的循环里等；Volcano 在 action 层天然按 job 决策 |
| `Bind`（`RunBindPlugins`，k8s `pkg/scheduler/schedule_one.go:978`） | `cache.AddBindTask` → `BindFlowChannel` → `DefaultBinder.Bind` | 都是逐 Pod 调 API |
| 状态码 `Success / Error / Unschedulable / UnschedulableAndUnresolvable / Wait / Skip / Pending`（k8s `pkg/scheduler/framework/interface.go:193`） | `api.Status` 同名常量（`api/types.go:136-159`），`FitError` + `StatusSets` | Volcano 直接复用了 k8s 的状态语义，`PredicateForAllocateAction / ForPreemptAction` 据此区分"能不能靠抢占解决" |

### 5.2 并发模型

```mermaid
flowchart LR
  subgraph k8s["kube-scheduler：每 Pod 一条流水线"]
    direction LR
    Q1["activeQ / backoffQ / unschedulableQ<br/>QueueSort 排序"] --> S1["ScheduleOne<br/>弹一个 Pod"]
    S1 --> C1["schedulingCycle<br/>PreFilter → Filter → Score → assume → Reserve → Permit"]
    C1 -->|"go func()"| B1["bindingCycle<br/>WaitOnPermit → PreBind → Bind → PostBind"]
    C1 -.->|"不等绑定完成，立刻处理下一个 Pod"| S1
  end
```

```mermaid
flowchart LR
  subgraph vc["Volcano：每周期一个 Session"]
    direction LR
    T1["wait.Until(runOnce, 1s)"] --> SN["Snapshot<br/>全量克隆集群"]
    SN --> SS["Session<br/>所有插件 OnSessionOpen"]
    SS --> A1["enqueue"] --> A2["allocate<br/>queue → job → task 三层循环<br/>单 goroutine"] --> A3["reclaim / preempt（可选）"] --> A4["backfill"]
    A4 --> CL["CloseSession<br/>回写 PodGroup / Queue 状态"]
    CL -.->|"等 1s 再开下一轮"| T1
    A2 -.->|"Statement.Commit"| CH["BindFlowChannel<br/>20ms 消费一次，goroutine 绑定"]
  end
```

kube-scheduler 的 `ScheduleOne`（k8s `pkg/scheduler/schedule_one.go:65`）每弹出一个 Pod，`schedulingCycle` 跑完就把 binding 丢进 goroutine（:120-127），然后立刻取下一个 Pod。Filter 和 Score 各用 `Parallelizer().Until` 开 16 路并行（k8s `schedule_one.go:658`、`apis/config/v1/defaults.go:107-108`），默认 `PercentageOfNodesToScore` 为 0（k8s `apis/config/types.go:217`，运行时自适应为 50% − N/125，下限 5%）。Cache 是 `RWMutex`（k8s `pkg/scheduler/backend/cache/cache.go:64`），`UpdateSnapshot` 只重新快照 `Generation` 大于上次快照的节点（:191-211）。队列有 `activeQ / backoffQ / unschedulablePods` 三段（k8s `pkg/scheduler/backend/queue/scheduling_queue.go:20-24`），退避 1s 到 10s（:77, 81）。所有这些都在为"单个 Pod 尽快完成一轮调度"服务。

Volcano 的 `runOnce` 则是一个大循环：先为整个集群做快照，然后在**单个 goroutine** 里按 `queue → job → task` 的顺序把所有待调度任务过一遍。并行只出现在 predicate 和 score 内部（各 16 路）、job 克隆和 CloseSession 回写上。action 之间是串行的，周期之间也是串行的。好处是任意一次分配决策都能看到所有 queue / job 的全局状态，gang、DRF、比例分配这类需要全局视角的算法可以直接写成插件；代价是调度周期时长随集群规模线性增长，周期内的 Pod 延迟下限就是一个周期。

### 5.3 批量调度能力

| 能力 | Volcano | kube-scheduler 原生 | 说明 |
|---|---|---|---|
| gang（minAvailable） | `gang` 插件 + `JobReady / JobPipelined`，action 层统一决策 | 需要第三方 Permit 插件（如 Coscheduling / Kueue），单 Pod 循环里靠 `Wait` 挂起 | Volcano 的实现更直接，`Statement` 可以一次性回滚整个 job 的所有分配 |
| 公平共享 | `proportion`（权重水位填充）/ `drf`（DRF share）/ `capacity`（层级队列） | 无，靠多 profile 或外部组件 | |
| 跨队列回收 / 队列内抢占 | `reclaim` / `preempt` action，受害者筛选区分队列内外 | `DefaultPreemption` 只有单层优先级，没有队列概念 | |
| 延迟创建 Pod | `PodGroup Inqueue` 后 job-controller 才建 Pod（`job_controller_actions.go:353`） | 无 | 避免大量 Pending Pod 堵在 apiserver 和调度队列里 |
| 任务拓扑 / NUMA / 设备共享 | `task-topology`、`numaaware`、`deviceshare` 等插件 | 部分由 in-tree 插件覆盖 | |
| 普通 Pod 调度 | 可以（pg-controller 自动建默认 PodGroup），但每个周期才处理一批，延迟以秒计 | 事件驱动，毫秒级 | 在线业务混部时 Volcano 的单 Pod 延迟是短板 |

### 5.4 吞吐扩展性

| 维度 | Volcano | kube-scheduler |
|---|---|---|
| 决策单位 | job（一个周期处理所有 job） | 单个 Pod |
| 周期固定成本 | O(集群 Pod 总数)，含全量克隆和多遍扫描（第 3 节） | O(Pod 数) 的增量快照，只克隆变化的节点 |
| 热路径并行度 | predicate / score 各 16；allocate 主循环串行 | Filter / Score 各 16；调度周期与绑定周期流水线化；多 profile 各自独立 |
| 状态一致性 | Session 内一份快照，周期内自洽；周期之间靠 apiserver 事件收敛 | `assume` 立即改 cache，下一个 Pod 立刻看到 | Volcano 一个周期内的决策基于同一份视图，更可预测；kube-scheduler 更"实时" |
| 扩展方式 | 插件按 tier 组合；多 scheduler 靠一致性哈希分片（`MULTI_SCHEDULER_ENABLE`） | 多 profile 共享进程；分片需要额外方案 | 两者都缺乏原生的按节点分片能力 |
| 客户端限速 | 2000 / 2000，单客户端共享 | 由 `--kube-api-qps / --kube-api-burst` 控制（本次未在源码中核到默认值，不列数字） | Godel 的做法是开到 10000 并拆分客户端 |
| 压测基线 | `benchmark/sh` 用 kwok + kind，配置只保留 `predicates` 插件 | `kep-2828` 等有 scheduler-perf 基准 | Volcano 官方 benchmark 没有覆盖 gang / proportion 全开的情况 |

一句话总结两者的取舍：kube-scheduler 为"大量相互独立的 Pod、每个都要快"设计，把并行度放在 Pod 之间；Volcano 为"一批相互依赖的 Pod、要整体最优"设计，把并行度放在周期内部的局部步骤上。前者要往上堆吞吐，加 profile、加分片、调限速；后者要往上堆吞吐，先得把每周期的 O(T) 固定成本降下来，再谈并行。

---

## 6. 怎么度量与验证

上面的量化都是源码推断，落地前建议先用现成的观测手段校准：

| 手段 | 位置 | 看什么 |
|---|---|---|
| `--enable-pprof` | `cmd/scheduler/app/server.go:150-155` | `/debug/pprof/profile` 看 `Snapshot`、`NewPodLister`、`NewTaskInfo` 的 CPU 占比；`/debug/pprof/mutex` 看锁竞争（需 `runtime.SetMutexProfileFraction`） |
| `--enable-metrics` | `pkg/scheduler/metrics/metrics.go:86-145` | `action_scheduling_latency_milliseconds`、`plugin_scheduling_latency_milliseconds`、`e2e_scheduling_duration`、`unschedule_task_count`、`pod_preemption_victims` |
| SIGUSR1 / SIGUSR2 | `cache/dumper.go:103-107` | 导出 cache 快照和内存统计，确认 Jobs / Nodes / Tasks 规模 |
| `--schedule-period` | `options.go:121` | 周期放大到 5s、10s 对比吞吐，能直接看出固定成本的占比 |
| `benchmark/sh` | kwok + kind | 用 `custom_scheduler_config.yaml` 的极简配置跑一遍，再逐步加回 gang / proportion / drf，看每加一个插件的吞吐落差 |

---

## 附录 A：默认插件注册矩阵

| 回调 | priority | gang | conformance | overcommit | drf | predicates | proportion | nodeorder |
|---|---|---|---|---|---|---|---|---|
| `JobOrderFn` | ✓ | ✓ | | | ✓ | | | |
| `TaskOrderFn` | ✓ | | | | | | | |
| `QueueOrderFn` | | | | | ✓（层级） | | ✓ | |
| `JobValidFn` | | ✓ | | | | | | |
| `JobReadyFn` | | ✓ | | | | | | |
| `JobPipelinedFn` | | ✓ | | | | | | |
| `JobStarvingFn` | ✓ | ✓ | | | | | | |
| `JobEnqueueableFn` | | | | ✓ | | | ✓ | |
| `JobEnqueuedFn` | | | | ✓ | | | | |
| `PreemptableFn` | ✓ | ✓（installer 关） | ✓ | | ✓（installer 关） | | | |
| `ReclaimableFn` | | ✓ | ✓ | | ✓（层级） | | ✓ | |
| `PreemptiveFn` | | | | | | | ✓ | |
| `AllocatableFn` | | | | | | | ✓ | |
| `OverusedFn` | | | | | | | ✓ | |
| `PrePredicateFn` / `PredicateFn` | | | | | | ✓ | | |
| `NodeOrderFn` / `BatchNodeOrderFn` | | | | | | | | ✓ |
| `EventHandler` | | | | | ✓ | ✓ | ✓ | |

`capacity` 插件在默认配置里未启用，启用后接管 `Reclaimable / Preemptive / Allocatable / JobEnqueueable / QueueOrder / VictimQueueOrder`，并要求 `proportion` 与 `drf.enableHierarchy` 不能同时出现（`util.go:74-76`）。

## 附录 B：关键签名索引

```go
// 调度主循环
func (pc *Scheduler) Run(stopCh <-chan struct{})                                              // pkg/scheduler/scheduler.go:84
func (pc *Scheduler) runOnce()                                                                 // :100
func UnmarshalSchedulerConf(confStr string) ([]framework.Action, []conf.Tier, []conf.Configuration, map[string]string, error)  // pkg/scheduler/util.go:49

// Session
func OpenSession(cache cache.Cache, tiers []conf.Tier, configurations []conf.Configuration) *Session  // framework/framework.go:30
func CloseSession(ssn *Session)                                                                 // :54
func openSession(cache cache.Cache) *Session                                                    // framework/session.go:112
func closeSession(ssn *Session)                                                                 // :284
func jobStatus(ssn *Session, jobInfo *api.JobInfo) scheduling.PodGroupStatus                   // :304
func (ssn *Session) Allocate(task *api.TaskInfo, nodeInfo *api.NodeInfo) (err error)           // :470
func (ssn *Session) Pipeline(task *api.TaskInfo, hostname string) error                        // :427
func (ssn *Session) Evict(reclaimee *api.TaskInfo, reason string) error                        // :566
func (ssn *Session) Reclaimable(reclaimer *api.TaskInfo, reclaimees []*api.TaskInfo) []*api.TaskInfo   // framework/session_plugins.go:159
func (ssn *Session) Preemptable(preemptor *api.TaskInfo, preemptees []*api.TaskInfo) []*api.TaskInfo // :208
func (ssn *Session) JobStarving(obj interface{}) bool                                            // :372
func (ssn *Session) JobPipelined(obj interface{}) bool                                           // :340
func (ssn *Session) BuildVictimsPriorityQueue(victims []*api.TaskInfo, preemptor *api.TaskInfo) *util.PriorityQueue  // :813

// Statement
func (s *Statement) Evict(reclaimee *api.TaskInfo, reason string) error                         // framework/statement.go:60
func (s *Statement) Pipeline(task *api.TaskInfo, hostname string, evictionOccurred bool) error  // :145
func (s *Statement) Allocate(task *api.TaskInfo, nodeInfo *api.NodeInfo) (err error)            // :250
func (s *Statement) Discard()                                                                   // :394
func (s *Statement) Commit()                                                                    // :420

// Cache
func New(config *rest.Config, schedulerNames []string, defaultQueue string, nodeSelectors []string, nodeWorkers uint32, ignoredProvisioners []string) Cache  // cache/cache.go:95
func (sc *SchedulerCache) Run(stopCh <-chan struct{})                                           // :807
func (sc *SchedulerCache) Snapshot() *schedulingapi.ClusterInfo                                  // :1313
func (sc *SchedulerCache) Evict(taskInfo *schedulingapi.TaskInfo, reason string) error          // :859
func (sc *SchedulerCache) AddBindTask(taskInfo *schedulingapi.TaskInfo) error                   // :1217
func (sc *SchedulerCache) UpdateJobStatus(job *schedulingapi.JobInfo, updatePG bool) (*schedulingapi.JobInfo, error)  // :1505
func (db *DefaultBinder) Bind(kubeClient kubernetes.Interface, tasks []*schedulingapi.TaskInfo) map[schedulingapi.TaskID]string  // :190
func (sc *SchedulerCache) UpdatePod(oldObj, newObj interface{})                                 // cache/event_handlers.go:395
func (sc *SchedulerCache) setPodGroup(ss *schedulingapi.PodGroup) error                         // :702

// api
func (ti *TaskInfo) Clone() *TaskInfo                                                           // api/job_info.go:273
func (ji *JobInfo) Clone() *JobInfo                                                             // :651
func (ji *JobInfo) IsReady() bool                                                               // :1032
func (ji *JobInfo) IsPipelined() bool                                                           // :1036
func (ji *JobInfo) IsStarving() bool                                                            // :1040
func (ni *NodeInfo) Clone() *NodeInfo                                                           // api/node_info.go:194
func (ni *NodeInfo) AddTask(task *TaskInfo) error                                               // :396

// Actions
func (alloc *Action) Execute(ssn *framework.Session)                                           // actions/allocate/allocate.go:55
func (alloc *Action) allocateResourcesForTasks(tasks *util.PriorityQueue, job *api.JobInfo, jobs *util.PriorityQueue, queue *api.QueueInfo, allNodes []*api.NodeInfo)  // :187
func (ra *Action) Execute(ssn *framework.Session)                                               // actions/reclaim/reclaim.go:40
func (pmpt *Action) Execute(ssn *framework.Session)                                             // actions/preempt/preempt.go:53
func (pmpt *Action) preempt(ssn *framework.Session, stmt *framework.Statement, preemptor *api.TaskInfo, filter func(*api.TaskInfo) bool, predicateHelper util.PredicateHelper) (bool, error)  // :225

// Plugins
func (gp *gangPlugin) OnSessionOpen(ssn *framework.Session)                                    // plugins/gang/gang.go:51
func (pp *proportionPlugin) OnSessionOpen(ssn *framework.Session)                               // plugins/proportion/proportion.go:78
func (cp *capacityPlugin) checkQueueAllocatableHierarchically(ssn *framework.Session, queue *api.QueueInfo, candidate *api.TaskInfo) bool  // plugins/capacity/capacity.go:741

// Controllers / Webhooks
func (pg *pgcontroller) createNormalPodPGIfNotExist(pod *v1.Pod) error                          // pkg/controllers/podgroup/pg_controller_handler.go:274
func (c *queuecontroller) syncQueue(queue *schedulingv1beta1.Queue, updateStateFn state.UpdateQueueStatusFn) error  // pkg/controllers/queue/queue_controller_action.go:48
func (cc *jobcontroller) createOrUpdatePodGroup(job *batch.Job) error                           // pkg/controllers/job/job_controller_actions.go:724
func startControllers(config *rest.Config, opt *options.ServerOption) func(ctx context.Context)  // cmd/controller-manager/app/server.go:134
func RegisterAdmission(service *AdmissionService) error                                         // pkg/webhooks/router/admission.go:35
```

## 附录 C：参考

- 仓库内设计文档：`docs/design/execution-flow.md`、`docs/design/drf.md`、`docs/design/hdrf.md`、`docs/design/hierarchical-queue-on-capacity-plugin.md`、`docs/design/pod-group.md`
- 压测脚本：`benchmark/sh/`（kwok + kind），极简调度器配置 `benchmark/sh/custom_scheduler_config.yaml`
- kube-scheduler v1.32.2 对照源码（下列路径均在 k8s 仓库内）：`pkg/scheduler/schedule_one.go`、`pkg/scheduler/backend/cache/cache.go`、`pkg/scheduler/backend/queue/scheduling_queue.go`、`pkg/scheduler/framework/interface.go`、`pkg/scheduler/framework/preemption/preemption.go`
- Godel 调度器性能分析（内部文档）中的 ETCD 写入量与客户端 QPS 对比思路，第 3.3 节沿用了同样的估算方法
