# Volcano 调度器架构与源码走读

**作业申请 3 个 worker，至少 2 个就能启动。为什么 PodGroup 已经是 Inqueue，却可能连 1 个 Pod 都没绑定？** 入队时，调度器检查的是[组的最低资源预算](../../pkg/scheduler/actions/enqueue/enqueue.go#L95)。分配时，每个 worker 要[单独找到能容纳它的节点](../../pkg/scheduler/actions/allocate/allocate.go#L345)。第二个找不到，且等待释放的资源也凑不齐时，[第一个的试占会撤回](../../pkg/scheduler/actions/allocate/allocate.go#L336)。凑齐后调度器才[按操作逐条提交](../../pkg/scheduler/framework/statement.go#L420)，API Server 仍然[逐 Pod 接收 Bind 请求](../../pkg/scheduler/cache/cache.go#L190)。

> **版本与方法**　以本地 [Volcano 代码版本 f54fa9cbe](https://github.com/volcano-sh/volcano/tree/f54fa9cbeb4f02467cac94f7061b49cea6f93a64)（2025-05-15）和 go.mod 锁定的 [Kubernetes **v1.32.2**](../../go.mod#L44)、[Volcano APIs **61bafe877200**](../../go.mod#L50) 为准。默认路径取仓库 Helm 的 [volcano-scheduler.conf](../../installer/helm/chart/volcano/config/volcano-scheduler.conf#L1)，内置常量另列。示例为源码推演，未在集群压测。下文用 PG 指 PodGroup。调度器中的 Job 指 [`api.JobInfo`](../../pkg/scheduler/api/job_info.go#L333)，提交给控制器的自定义资源称为 Volcano Job。
>
> [图文阅读版 · 点击正文查看对应源码](volcano-architecture/source-reader.html)
>
> **读图方式**　新增图中行号相对于 `pkg/scheduler/`，正文链接定位到当前版本的实际 Go 文件。`→` 表示下一步，跨进程的写入和事件回调单独标出。文中的数字算例都是给定输入下的推演。测试用例与观测建议另列。
>
> **按问题跳读**　[Job 还没有 Pod](#handoff) · [任务怎么进快照](#inputs) · [份额和优先级](#fairness) · [选点和打分](#fit) · [成组提交和撤回](#gang) · [绑定失败](#binding) · [状态与事件](#feedback) · [三副本推演](#example) · [抢占与回收](#victims) · [测试入口](#checks)
>
> **完整目录**　[组件](#components) · [对象生命周期](#lifecycle) · [runOnce](#session) · [Action 与 Plugin](#callbacks) · [案例](#example) · [原生框架对照](#comparison) · [性能与排障](#performance) · [来源](#sources)

## 先跟一个 worker 走一遍

| 在哪里停下来 | 接下来追哪个变量 | 哪件事仍未发生 |
|---|---|---|
| [控制器创建 PG](../../pkg/controllers/job/job_controller_actions.go#L742) | `Spec.MinMember`、`Spec.MinTaskMember` 和 `Spec.MinResources` 分别表示总数、角色数、最低资源。 | [还要等 PG 阶段允许创建 Pod](../../pkg/controllers/job/job_controller_actions.go#L346)。 |
| [`enqueue.Execute`](../../pkg/scheduler/actions/enqueue/enqueue.go#L95) | `job.PodGroup.Status.Phase` 在本轮改为 Inqueue。 | [可能还没有 Task](../../pkg/scheduler/plugins/gang/gang.go#L61)，也没有为这个组选择节点。 |
| [`allocateResourcesForTasks`](../../pkg/scheduler/actions/allocate/allocate.go#L187) | 看 `task.UID`、`task.TaskRole`、`node.Idle` 与 [`node.FutureIdle()`](../../pkg/scheduler/api/node_info.go#L96)。 | [选中节点后还要试放和成组检查](../../pkg/scheduler/actions/allocate/allocate.go#L295)。 |
| [`Statement.Allocate`](../../pkg/scheduler/framework/statement.go#L267) | 看 `TaskStatusIndex[Allocated]`、`node.Used` 和 [`operations`](../../pkg/scheduler/framework/statement.go#L316)。 | [此处仍可 Discard](../../pkg/scheduler/framework/statement.go#L394)。 |
| [`AddBindTask`](../../pkg/scheduler/cache/cache.go#L1217) | 长驻缓存中的 Task 变为 Binding，[任务进入通道](../../pkg/scheduler/cache/cache.go#L1256)。 | [卷绑定和 Pod Bind 都可能失败](../../pkg/scheduler/cache/cache.go#L1292)。 |
| [`DefaultBinder.Bind`](../../pkg/scheduler/cache/cache.go#L190) | 请求带 Pod UID 和目标 Node，返回值按 UID 记录失败。[成功项发 Scheduled 事件](../../pkg/scheduler/cache/cache.go#L927)。 | [有节点的 Pending Pod 只算 Bound](../../pkg/scheduler/api/helpers.go#L43)，还要另看 Pod 的 Ready 条件。 |

[交互时序图 · 成组提交后有一个 Bind 失败](volcano-architecture/bind-recovery.html) · [原有架构图集](../../docs/archify/index.html)

**使用建议与依据**

- 训练作业可以用[组门槛](../../pkg/scheduler/plugins/gang/gang.go#L137)减少成员不足时的资源占用。由于[每个 Pod 分别提交 Bind](../../pkg/scheduler/cache/cache.go#L190)，需要同时开始计算的应用仍应有成员会合或失败重试机制。
- 对独立 Pod，比较原生 [ScheduleOne](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L65) 与 Volcano [每轮共享一次快照](../../pkg/scheduler/scheduler.go#L117)时，需要同时度量快照成本和新到任务等下一轮的时长。[周期驱动](../../pkg/scheduler/scheduler.go#L84)与[快照构造](../../pkg/scheduler/framework/session.go#L161)使这段等待受当轮耗时影响。
- 以**每秒成功绑定的不同 Pod 数**衡量吞吐，以**从提交到第 k 个成员可用的时间**衡量成组体验。分别观察 [Inqueue](../../pkg/scheduler/actions/enqueue/enqueue.go#L97)、[JobReady](../../pkg/scheduler/plugins/gang/gang.go#L137)、[PG Running](../../pkg/scheduler/framework/session.go#L329) 和 [Bind 成功](../../pkg/scheduler/cache/cache.go#L927)，避免混为一个成功时点。

<a id="components"></a>

## 1. 三个进程如何协作

![Volcano 组件与 API Server 之间的读写关系](volcano-architecture/components.png)

[可编辑架构图与时序图](volcano-architecture/volcano-architecture.drawio) · [交互式 runOnce 时序图](volcano-architecture/run-once.html)

三者通过 Kubernetes API Server 上的对象协作。[Webhook 接收准入请求](../../pkg/webhooks/router/server.go#L39)。[Job 控制器](../../pkg/controllers/job/job_controller.go#L187)和[调度器](../../pkg/scheduler/cache/cache.go#L639)分别用自己的 Informer 观察对象。两者通过[写回 PG](../../pkg/scheduler/cache/cache.go#L307)和[接收 PG 更新](../../pkg/controllers/job/job_controller_handler.go#L440)衔接。调度进程在[创建缓存时装配 Binder](../../pkg/scheduler/cache/cache.go#L610)，再[启动绑定消费者](../../pkg/scheduler/cache/cache.go#L821)。对应安装清单中的镜像分别在 [webhook](../../installer/volcano-development.yaml#L155)、[controllers](../../installer/volcano-development.yaml#L4528)、[scheduler](../../installer/volcano-development.yaml#L4719)。

追踪容量、份额和绑定，可以从三个问题切入。

- **作业能否入队？** 看 [`enqueue`](../../pkg/scheduler/actions/enqueue/enqueue.go#L95) 调用的 [`overcommit`](../../pkg/scheduler/plugins/overcommit/overcommit.go#L112) 和 [`proportion`](../../pkg/scheduler/plugins/proportion/proportion.go#L327)。前者看整个集群，后者看目标队列。
- **下一份资源给谁？** 先看 [proportion](../../pkg/scheduler/plugins/proportion/proportion.go#L245) 对队列排序，再看 [priority](../../pkg/scheduler/plugins/priority/priority.go#L66)、[gang](../../pkg/scheduler/plugins/gang/gang.go#L111)、[drf](../../pkg/scheduler/plugins/drf/drf.go#L321) 对作业排序。
- **何时开始占用资源？** [`Statement.Allocate`](../../pkg/scheduler/framework/statement.go#L250) 先改变本轮视图，通过成组检查后，[`AddBindTask`](../../pkg/scheduler/cache/cache.go#L1217) 再把占用写入长驻缓存。两次记账都早于 API Server 确认绑定。

| 进程 | 从 cmd 进入 pkg | 负责的决定与对外写入 |
|---|---|---|
| **vc-webhook-manager** | [cmd/webhook-manager/main.go](../../cmd/webhook-manager/main.go#L34) 匿名导入准入包。[`func main()`](../../cmd/webhook-manager/main.go#L46) 调用 [`app.Run`](../../cmd/webhook-manager/main.go#L71)。 [cmd/webhook-manager/app/server.go](../../cmd/webhook-manager/app/server.go#L43) 的 `func Run(config *options.Config) error` 枚举 `router.AdmissionService`、挂载路径、配置 CA 并启动 HTTPS 服务。 | 解码 AdmissionReview，返回默认值补丁、允许或拒绝。Job 创建时可补 queue、schedulerName、minAvailable，校验任务与队列。它不选择节点。 |
| **vc-controller-manager** | [cmd/controller-manager/main.go](../../cmd/controller-manager/main.go#L36) 导入 job、podgroup、queue、garbagecollector、jobflow、jobtemplate。[`func main()`](../../cmd/controller-manager/main.go#L48) 调用 [`app.Run`](../../cmd/controller-manager/main.go#L91)。 [cmd/controller-manager/app/server.go](../../cmd/controller-manager/app/server.go#L134) 的 `func startControllers(config *rest.Config, opt *options.ServerOption) func(ctx context.Context)` 遍历注册表，对启用的控制器执行 `Initialize`，再 `go c.Run(ctx.Done())`。 | `jobcontroller` 把 Volcano Job 展开为 PodGroup 和 Pod，维护作业状态。`pgcontroller` 为匹配条件的普通 Pod 补组。`queuecontroller` 维护队列开关、层级与统计。 |
| **vc-scheduler** | [cmd/scheduler/main.go](../../cmd/scheduler/main.go#L38) 导入 actions 和 plugins。[`func main()`](../../cmd/scheduler/main.go#L47) 调用 [`app.Run`](../../cmd/scheduler/main.go#L83)。 [cmd/scheduler/app/server.go](../../cmd/scheduler/app/server.go#L53) 的 `func Run(opt *options.ServerOption) error` 可加载自定义插件，构造 `Scheduler`，按选主配置启动调度循环。 | `SchedulerCache` 汇聚集群事件。`Session` 供多个 Action 共用，Plugin 决定入队、排序、过滤、打分及成组条件。调度器提交 [Pod 绑定](../../pkg/scheduler/cache/cache.go#L194)、更新 [PG](../../pkg/scheduler/cache/cache.go#L307) 和 [Queue 资源用量](../../pkg/scheduler/cache/cache.go#L332)。 |

### 从 API 请求到控制器事件

[`func RegisterAdmission(service *AdmissionService) error`](../../pkg/webhooks/router/admission.go#L35) 封装 [`func Serve(w io.Writer, r *http.Request, admit AdmitFunc)`](../../pkg/webhooks/router/server.go#L39)。[`AdmissionService`](../../pkg/webhooks/router/interface.go#L42) 是进程内路由。**实际拦截哪些请求由集群里的 WebhookConfiguration 决定。** 例如 [开发安装清单](../../installer/volcano-development.yaml#L5247) 配置了 jobs 与 queues 的 mutate/validate，以及 podgroups 的 validate。代码中还有 Pod 准入与 PodGroup mutate 路由，不能据此推定部署已开启这些路由。

| 请求 | 核心实现及判断 |
|---|---|
| Job 创建 | [pkg/webhooks/admission/jobs/mutate/mutate_job.go](../../pkg/webhooks/admission/jobs/mutate/mutate_job.go#L84) 的 `func Jobs(ar admissionv1.AdmissionReview) *admissionv1.AdmissionResponse` 生成 JSON Patch。队列为空时补 `default`，未指定调度器时取配置名。`minAvailable == 0` 时按各任务的最小值或副本数求和。 |
| Job 校验 | [pkg/webhooks/admission/jobs/validate/admit_job.go](../../pkg/webhooks/admission/jobs/validate/admit_job.go#L85) 的 `func AdmitJobs(ar admissionv1.AdmissionReview) *admissionv1.AdmissionResponse` 区分创建与更新。创建时 [检查队列](../../pkg/webhooks/admission/jobs/validate/admit_job.go#L225)，非 Open 会失败。 |
| PodGroup 创建 | [pkg/webhooks/admission/podgroups/validate/validate_podgroup.go](../../pkg/webhooks/admission/podgroups/validate/validate_podgroup.go#L95) 的 `func checkQueueState(queueName string) error` 对非空队列检查存在且 Open。空值直接返回。清单中 [CRD 默认队列](../../installer/volcano-development.yaml#L4858) 为 `default`。若另启 [PodGroup mutate](../../pkg/webhooks/admission/podgroups/mutate/mutate_podgroup.go#L104)，默认队列还可被命名空间注解覆盖。 |
| Queue 创建、变更、删除 | [pkg/webhooks/admission/queues/mutate/mutate_queue.go](../../pkg/webhooks/admission/queues/mutate/mutate_queue.go#L102) 的 `func createQueuePatch(queue *schedulingv1beta1.Queue) ([]byte, error)` 补 reclaimable、weight 等。[pkg/webhooks/admission/queues/validate/validate_queue.go](../../pkg/webhooks/admission/queues/validate/validate_queue.go#L68) 的 `func AdmitQueues(ar admissionv1.AdmissionReview) *admissionv1.AdmissionResponse` 按操作校验，删除时保护 default、root 和仍有子队列的父队列。 |

控制器侧使用 [`func RegisterController(ctrl Controller) error`](../../pkg/controllers/framework/factory.go#L35) 和 [`Controller` 接口](../../pkg/controllers/framework/interface.go#L49)。跟踪事件时可分别从 [jobcontroller.Run](../../pkg/controllers/job/job_controller.go#L272)、[pgcontroller.Run](../../pkg/controllers/podgroup/pg_controller.go#L119)、[queuecontroller.Run](../../pkg/controllers/queue/queue_controller.go#L175) 进入。它们都接收 `stopCh <-chan struct{}`，各自处理工作队列。资源写入成功与其他进程观察到该写入之间存在时间差。

<a id="lifecycle"></a>

## 2. PodGroup 与 Queue 从创建到释放

**PodGroup 是一次成组决策的边界，Queue 是跨作业长期存在的资源分配边界。** 一个队列可以承载多个命名空间的组。一个组通过 `spec.queue` 指向一个队列。一个 Pod 通过同命名空间的组名找到组。

| API 对象 | 调度器中的表示 | 关联键与职责 |
|---|---|---|
| [Queue](../../installer/volcano-development.yaml#L4926)，集群级 | [`api.QueueInfo`](../../pkg/scheduler/api/queue_info.go#L30) | [`QueueID(queue.Name)`](../../pkg/scheduler/api/queue_info.go#L48)。描述权重、优先级、上限、保障和开关状态。 |
| [PodGroup](../../installer/volcano-development.yaml#L4763)，命名空间级 | [`api.JobInfo`](../../pkg/scheduler/api/job_info.go#L333) 持有 [`api.PodGroup`](../../pkg/scheduler/api/pod_group_info.go#L33) | `namespace/PodGroup.name`。[`SetPodGroup`](../../pkg/scheduler/api/job_info.go#L401) 把 `spec.minMember` 映射成 `MinAvailable`，装载角色门槛、队列等。此处的 JobID 与 Volcano Job 的 metadata.uid 含义不同。 |
| Pod | [`api.TaskInfo`](../../pkg/scheduler/api/job_info.go#L107) | [`func getJobID(pod *v1.Pod) JobID`](../../pkg/scheduler/api/job_info.go#L147) 拼接 namespace 和 `scheduling.k8s.io/group-name` 注解。缺失时返回空键，已占用节点的 Pod 仍可能参与节点记账。 |

### 2.1 先有组还是先有 Pod

**Volcano Job 路径**（`batch.volcano.sh/v1alpha1`）通常跨越至少两轮调度。

1. [`func (cc *jobcontroller) syncJob(jobInfo *apis.JobInfo, updateStatus state.UpdateStatusFn) error`](../../pkg/controllers/job/job_controller_actions.go#L290) 调用 `initiateJob` 或 `initOnJobUpdate`，两者都走 [`func (cc *jobcontroller) createOrUpdatePodGroup(job *batch.Job) error`](../../pkg/controllers/job/job_controller_actions.go#L724)。新组名为 `<job.name>-<job.uid>`，OwnerReference 指回 Job。查旧组时还会按 Job 名回退。
2. 控制器填充 `MinMember / MinTaskMember / MinResources / Queue / PriorityClassName`。[`func (cc *jobcontroller) calcPGMinResources(job *batch.Job) *v1.ResourceList`](../../pkg/controllers/job/job_controller_actions.go#L833) 在 Job 门槛小于各任务最小数之和时取优先级排序后的前 k 个请求，否则 [先满足各任务最小数，再按优先级补足](../../pkg/controllers/job/job_controller_util.go#L341)。因此入队预算通常只覆盖能启动作业的那部分副本。
3. [`syncJob` 的创建条件](../../pkg/controllers/job/job_controller_actions.go#L346) 是存在 PG 且 phase 非空、非 Pending。第一轮调度可以在 **零个 Task** 的情况下把 PG 推进到 Inqueue，关会话时写回。控制器 [`func (cc *jobcontroller) updatePodGroup(oldObj, newObj interface{})`](../../pkg/controllers/job/job_controller_handler.go#L440) 看到 phase 变化后，按 owner 找到 Job 并重新入工作队列。
4. 再次同步时，[`createJobPod`](../../pkg/controllers/job/job_controller_util.go#L46) 设置调度器和组名等注解，[`Pods(...).Create`](../../pkg/controllers/job/job_controller_actions.go#L464) 提交各 Pod。调度器收到 Pod 事件后，后续快照才有真实 Task 可以放置。若事件分批到达，gang 注册的 `JobValid` 检查可能还要等几轮。

**普通 Pod 路径**从 [`func (pg *pgcontroller) processNextReq() bool`](../../pkg/controllers/podgroup/pg_controller.go#L147) 进入。调度器名匹配且没有现成组注解时，[`func (pg *pgcontroller) createNormalPodPGIfNotExist(pod *v1.Pod) error`](../../pkg/controllers/podgroup/pg_controller_handler.go#L274) 用 `GeneratePodgroupName` 构造组名。默认 minMember 为 1，启用继承时可读取上层注解，Pod 的队列注解优先。创建或找到组后，用 [`updatePodAnnotations`](../../pkg/controllers/podgroup/pg_controller_handler.go#L163) 补组名。已有显式组名的 Pod 要能关联到真实 PG。若组与 Pod 都已在快照内，[入队](../../pkg/scheduler/actions/enqueue/enqueue.go#L95)和[分配](../../pkg/scheduler/actions/allocate/allocate.go#L83)可以在同一轮完成。

<a id="handoff"></a>

#### 谁触发第二次 syncJob

| 触发点 | 调用链与停下来的条件 |
|---|---|
| Job 创建前 | [`Jobs`](../../pkg/webhooks/admission/jobs/mutate/mutate_job.go#L84) → [`createPatch`](../../pkg/webhooks/admission/jobs/mutate/mutate_job.go#L114) → [`mutateSpec`](../../pkg/webhooks/admission/jobs/mutate/mutate_job.go#L185) → [`patchDefaultMinAvailable`](../../pkg/webhooks/admission/jobs/mutate/mutate_job.go#L168)。Job 最小数为 0 时求和，角色没写最小数时按 replicas 算。随后 [`validateJobCreate`](../../pkg/webhooks/admission/jobs/validate/admit_job.go#L119) 检查[角色最小数是否超过副本数](../../pkg/webhooks/admission/jobs/validate/admit_job.go#L168)、[总门槛是否超过总副本数](../../pkg/webhooks/admission/jobs/validate/admit_job.go#L203)和[目标 Queue](../../pkg/webhooks/admission/jobs/validate/admit_job.go#L225)。 |
| 控制器收到 Job | [`func (cc *jobcontroller) addJob(obj interface{})`](../../pkg/controllers/job/job_controller_handler.go#L52) 以 `OutOfSyncEvent` 入队。[`func (cc *jobcontroller) processNextReq(count uint32) bool`](../../pkg/controllers/job/job_controller.go#L335) 取请求、查控制器自己的缓存、按 [Job phase 构造 State](../../pkg/controllers/job/state/factory.go#L85)，再按 [`applyPolicies`](../../pkg/controllers/job/job_controller_util.go#L170) 决定动作。有延迟时[先返回](../../pkg/controllers/job/job_controller.go#L374)。 |
| Pending 的常规同步 | [`func (ps *pendingState) Execute(action Action) error`](../../pkg/controllers/job/state/pending.go#L29) 在[默认分支调用 SyncJob](../../pkg/controllers/job/state/pending.go#L58)。[初始化时的赋值](../../pkg/controllers/job/job_controller.go#L265) 把它接到 `cc.syncJob`。首次路径经过 [`initiateJob`](../../pkg/controllers/job/job_controller_actions.go#L232) 的状态初始化、插件、PVC，再建 PG。更新路径经 [`initOnJobUpdate`](../../pkg/controllers/job/job_controller_actions.go#L263) 再同步 PG。 |
| 调度器写回 PG | [`enqueue` 改内存](../../pkg/scheduler/actions/enqueue/enqueue.go#L95) → [`jobUpdater.updateJob` 比较阶段](../../pkg/scheduler/framework/job_updater.go#L107) → [`UpdateJobStatus`](../../pkg/scheduler/cache/cache.go#L1505) → [`PodGroups.Update`](../../pkg/scheduler/cache/cache.go#L307)。控制器通过 [`updatePodGroup`](../../pkg/controllers/job/job_controller_handler.go#L453) 找到 owner，**只有 phase 变化**才在这个回调里[重新入队](../../pkg/controllers/job/job_controller_handler.go#L467)。 |
| 控制器再次处理 Job | [`syncTask` 为真](../../pkg/controllers/job/job_controller_actions.go#L346) 后，[按任务名和副本序号补缺失的 Pod](../../pkg/controllers/job/job_controller_actions.go#L404)。[`createJobPod`](../../pkg/controllers/job/job_controller_util.go#L46) 在模板缺省时填 schedulerName，写入[角色与组名](../../pkg/controllers/job/job_controller_util.go#L112)。配置了 `DependsOn` 的角色还要[等上游满足条件](../../pkg/controllers/job/job_controller_actions.go#L446)，之后才调用 [`Pods.Create`](../../pkg/controllers/job/job_controller_actions.go#L464)。 |

**组的最低请求和单个 Pod 的请求分别从哪来？** [`func (p TasksPriority) CalcFirstCountResources(count int32) v1.ResourceList`](../../pkg/controllers/job/job_controller_util.go#L324) 和 [`func (p TasksPriority) CalcPGMinResources(jobMinAvailable int32) v1.ResourceList`](../../pkg/controllers/job/job_controller_util.go#L341) 决定各角色取几个副本。[`func CalTaskRequests(pod *v1.Pod, validReplica int32) v1.ResourceList`](../../pkg/controllers/util/util.go#L24) 再将 [`PodUsageFunc` 的结果](../../pkg/controllers/util/util.go#L13) 按选中的副本数累加。普通 Pod 建组直接拿[当前 Pod 与 minMember](../../pkg/controllers/podgroup/pg_controller_handler.go#L284) 做同一计算。等真实 Pod 到达，调度器还会[重新计算单个 Task 的请求](../../pkg/scheduler/api/job_info.go#L175)。

**角色门槛有一个容易漏掉的条件。** 假设 master 最少 1 个、worker 最少 2 个。Job 最小数为 2 时，`2 < 1 + 2`，控制器[按优先级取前两个副本](../../pkg/controllers/job/job_controller_actions.go#L860)，调度器也跳过[角色有效性](../../pkg/scheduler/api/job_info.go#L913)、[角色就绪](../../pkg/scheduler/api/job_info.go#L945)和[角色 Pipeline 检查](../../pkg/scheduler/api/job_info.go#L960)。若 Job 最小数改为 3，三处都逐角色检查。仅配了角色最小数，无法保证每轮都强制保留 master。

### 2.2 PodGroup 阶段怎样算出来

`enqueue` 在会话中先改 phase。收尾时 [`func jobStatus(ssn *Session, jobInfo *api.JobInfo) scheduling.PodGroupStatus`](../../pkg/scheduler/framework/session.go#L304) 再按下表从上到下判定。计数依据见 [pkg/scheduler/api/helpers.go](../../pkg/scheduler/api/helpers.go#L74)。令 **A** 为 Bound、Binding、Running、Allocated 的数量之和，**C** 为 Succeeded 与 Failed 之和，**k** 为 `spec.minMember`。

| 判定顺序 | 写出的 phase | 含义与边界 |
|---|---|---|
| 有 Running Task 且存在本次 Session UID 对应的 Unschedulable=True | [Unknown](../../pkg/scheduler/framework/session.go#L318) | 有部分运行成员，当前组仍不可调度。Job 控制器将该阶段变化转为 [`JobUnknownEvent`](../../pkg/controllers/job/job_controller_handler.go#L472)。 |
| A + C ≥ k 且 A = 0 | [Completed](../../pkg/scheduler/framework/session.go#L332) | 实现先设 Running，若计入的全是终态再覆盖为 Completed。失败成员也计入 C，仍 Pending 的成员不在分母里。不能据此断言整个 Job 成功。 |
| A + C ≥ k 且 A > 0 | [Running](../../pkg/scheduler/framework/session.go#L329) | Binding 已计入 A。`status.running` 只数实际处于 Running 的 Task，因此 phase 为 Running 时计数可以是 0。 |
| A + C < k，现有 phase 为 Inqueue | [Inqueue](../../pkg/scheduler/framework/session.go#L335) | 保持入队，可能在等控制器创建 Pod、等成员到齐或等节点可用。 |
| 其余情况 | [Pending](../../pkg/scheduler/framework/session.go#L335) | 包括未通过入队的空 phase，也包括组失去成员后重新等待的情形。 |

[每次会话都重新计算阶段](../../pkg/scheduler/framework/job_updater.go#L111)，`Unknown` 和 `Running` 都可能被后续观察修正。终止与删除也分开处理。[Job 控制器清理路径](../../pkg/controllers/job/job_controller_actions.go#L219) 可以显式删除 PG，普通组还带有 [owner 引用](../../pkg/controllers/podgroup/pg_controller_handler.go#L295)。调度器收到 [`deletePodGroup`](../../pkg/scheduler/cache/event_handlers.go#L726) 后解除 PG，放入延迟清理队列。[`processCleanupJob`](../../pkg/scheduler/cache/cache.go#L1081) 在 [`JobTerminated`](../../pkg/scheduler/api/helpers.go#L122) 成立（PG 已移除且任务清空）并确认 PgUID 匹配后才删缓存，避免旧事件误删同名新组。

### 2.3 Queue 的开关和用量由谁维护

| 阶段 | 代码位置与行为 |
|---|---|
| 初始化 | 构造 `SchedulerCache` 时，[`func newDefaultAndRootQueue(vcClient vcclient.Interface, defaultQueue string)`](../../pkg/scheduler/cache/cache.go#L495) 尝试创建 root 和指定默认队列。已有对象可保留。两者初始 weight 都是 1，reclaimable 分别为 false 和 true。非 root 且未填 parent 的队列由 [`updateQueueParent`](../../pkg/controllers/queue/queue_controller_action.go#L287) 补到 root 下。 |
| 同步和关闭 | [`queuecontroller`](../../pkg/controllers/queue/queue_controller.go#L57) 按 [`spec.queue` 维护 PG 集合](../../pkg/controllers/queue/queue_controller_handler.go#L76)。[openState.Execute](../../pkg/controllers/queue/state/open.go#L28) 处理关闭时，若组集合为空则直接 Closed，否则进入 Closing。[closingState.Execute](../../pkg/controllers/queue/state/closing.go#L28) 在集合清空时转 Closed，重开可回 Open。层级队列还要经过 [父子队列检查](../../pkg/controllers/queue/queue_controller_action.go#L176)。关闭取决于是否仍有 PG 引用该队列，不能只看正在运行的 Pod 数。 |
| 初始状态与重开 | [`func NewState(queue *v1beta1.Queue) State`](../../pkg/controllers/queue/state/factory.go#L46) 依据 `status.state` 选处理器，空值按 Open 处理。[`closedState.Execute`](../../pkg/controllers/queue/state/closed.go#L28) 收到打开请求时恢复 Open。[`unknownState.Execute`](../../pkg/controllers/queue/state/unknown.go#L28) 也接受打开与关闭请求，关闭时同样根据 PG 集合选择 Closing 或 Closed。 |
| 分配 | [proportion 入队](../../pkg/scheduler/plugins/proportion/proportion.go#L327)检查队列 Open 和容量，[普通分配](../../pkg/scheduler/plugins/proportion/proportion.go#L314)检查 Open 和应得量。[默认 Action 列表](../../installer/helm/chart/volcano/config/volcano-scheduler.conf#L1)不含主动驱逐。另见 [MinResources 为 nil 的短路](../../pkg/scheduler/actions/enqueue/enqueue.go#L95) 和 [backfill](../../pkg/scheduler/actions/backfill/backfill.go#L52)。 |
| 写回 | [`func (c *queuecontroller) syncQueue(queue *schedulingv1beta1.Queue, updateStateFn state.UpdateQueueStatusFn) error`](../../pkg/controllers/queue/queue_controller_action.go#L48) 汇总 PG 各阶段计数供 metrics 使用，仅在状态变化时用 [`WithState`](../../pkg/controllers/queue/queue_controller_action.go#L103) 写状态。[`func updateQueueStatus(ssn *Session)`](../../pkg/scheduler/framework/session.go#L187) 由调度器汇总 属于 A 的任务的 `Resreq`，向上累计到父队列，发生变化才写 `status.allocated`。 |
| 回收与删除 | Pod 进入[终态](../../pkg/scheduler/api/helpers.go#L54)并完成同步后，不再计入[队列汇总](../../pkg/scheduler/framework/session.go#L194)。队列可继续服务其他作业。删除队列独立于关闭，[`func validateQueueDeleting(queueName string) error`](../../pkg/webhooks/admission/queues/validate/validate_queue.go#L214) 检查受保护队列和子队列。若队列消失，引用它的 Job 会在[快照阶段被跳过](../../pkg/scheduler/cache/cache.go#L1390)。 |

[`updateRootQueueResources`](../../pkg/scheduler/framework/session.go#L243) 还会比较 root 的 `spec.deserved`、`spec.guarantee.resource` 及 `status.allocated`，分别按需调用 Update 和 ApplyStatus。root 的来源是 `ssn.TotalResource` 与 `ssn.TotalGuarantee`。默认 proportion 在插件内另算 [`pp.totalGuarantee`](../../pkg/scheduler/plugins/proportion/proportion.go#L83)，不要把该局部值直接当作 Session 字段。

<a id="session"></a>

## 3. 一轮 runOnce 如何取得集群视图

![Volcano Job 从建组到逐 Pod 绑定的跨轮时序](volcano-architecture/run-once.png)

上图把控制器创建 Pod 前后的两轮快照分开。要看一轮内的调用，打开 [runOnce 交互时序图](volcano-architecture/run-once.html)

### 3.1 启动时建立长驻缓存

[`func NewScheduler(config *rest.Config, opt *options.ServerOption) (*Scheduler, error)`](../../pkg/scheduler/scheduler.go#L59) 创建文件监听器（配置了路径时）和 `schedcache.Cache`。其具体实现是 [`SchedulerCache`](../../pkg/scheduler/cache/cache.go#L100)，内部维护 Jobs、Nodes、Queues、PriorityClasses、NamespaceCollection、CSI 状态及绑定和重试队列。

- **先装配，再等待同步。** [`func (sc *SchedulerCache) addEventHandler()`](../../pkg/scheduler/cache/cache.go#L639) 注册 Kubernetes、Volcano 两组 Informer。工厂默认 resync 为 0，初始化 List 之后靠 Watch 接收变化，断线可重新列举。 [`func (sc *SchedulerCache) Run(stopCh <-chan struct{})`](../../pkg/scheduler/cache/cache.go#L807) 启动工厂并调用 `WaitForCacheSync`，再启动 Node worker、错误任务同步、Job 清理、绑定消费和指标采集。等待 Informer 同步并不保证所有异步 Node 工作项已处理完。
- **事件可以乱序。** [`func (sc *SchedulerCache) addTask(pi *schedulingapi.TaskInfo) error`](../../pkg/scheduler/cache/event_handlers.go#L211) 将已放置且未终止的任务加入 Node，带组键时再加入 Job。PG 先到也能通过 [`func (sc *SchedulerCache) setPodGroup(ss *schedulingapi.PodGroup) error`](../../pkg/scheduler/cache/event_handlers.go#L702) 创建空 Job，再用 [`func (ji *JobInfo) SetPodGroup(pg *PodGroup)`](../../pkg/scheduler/api/job_info.go#L401) 补齐约束。队列名仍为空时，缓存使用 `sc.defaultQueue`。Queue 经 [`AddQueueV1beta1`](../../pkg/scheduler/cache/event_handlers.go#L830) 转换后按名称存储。
- **节点占用和任务归属分开判断。** [Pod 事件过滤](../../pkg/scheduler/cache/cache.go#L708) 对不归本调度器处理的未绑定 Pod 直接跳过。其他调度器已放到本实例负责节点上的 Pod 仍需记账，否则会高估可用资源。[`getOrCreateJob`](../../pkg/scheduler/cache/event_handlers.go#L61) 遇到空组键不创建 Job。

<a id="inputs"></a>

#### 从事件到索引，四类对象怎样关联

![Pod、PodGroup、Node 事件如何汇入缓存，以及 Job 和 Node 的快照条件](volcano-architecture/cache-join.svg)

| 事件 | 函数与键 | 找不到对象时会怎样 |
|---|---|---|
| [Pod](../../pkg/scheduler/cache/cache.go#L708) | [`func (sc *SchedulerCache) AddPod(obj interface{})`](../../pkg/scheduler/cache/event_handlers.go#L375) → [`addPod`](../../pkg/scheduler/cache/event_handlers.go#L247) → [`NewTaskInfo`](../../pkg/scheduler/cache/event_handlers.go#L236) → [`addTask`](../../pkg/scheduler/cache/event_handlers.go#L211)。[TaskID 取 Pod UID](../../pkg/scheduler/api/job_info.go#L188)，JobID 取[命名空间和组注解](../../pkg/scheduler/api/job_info.go#L147)。 | [Node 未到就先建占位对象](../../pkg/scheduler/cache/event_handlers.go#L212)。有组键就[查找或创建 JobInfo](../../pkg/scheduler/cache/event_handlers.go#L61)，随后 [`AddTaskInfo` 维护 Tasks、状态索引和资源量](../../pkg/scheduler/api/job_info.go#L594)。 |
| [PodGroup](../../pkg/scheduler/cache/cache.go#L760) | [`AddPodGroupV1beta1`](../../pkg/scheduler/cache/event_handlers.go#L741) 转为内部类型，[`setPodGroup`](../../pkg/scheduler/cache/event_handlers.go#L702) 用 `namespace/name` 找同一条 Job，调用 [`SetPodGroup`](../../pkg/scheduler/api/job_info.go#L401) 和 [`ParseMinMemberInfo`](../../pkg/scheduler/api/job_info.go#L519)。 | 可先有零 Task 的 Job。反过来，只有 Task 而没有 PG 时，[快照跳过整条 Job](../../pkg/scheduler/cache/cache.go#L1381)。 |
| [Queue](../../pkg/scheduler/cache/cache.go#L789) | [`AddQueueV1beta1`](../../pkg/scheduler/cache/event_handlers.go#L830) → [`addQueue`](../../pkg/scheduler/cache/event_handlers.go#L901)。[`NewQueueInfo` 用队列名生成 QueueID](../../pkg/scheduler/api/queue_info.go#L48)，与 Job 的 `Queue` 对应。 | [Queue 缺失](../../pkg/scheduler/cache/cache.go#L1390)时 Job 进不了快照。Queue 存在但 Closed 时[仍会复制](../../pkg/scheduler/cache/cache.go#L1348)，再由[插件检查状态](../../pkg/scheduler/plugins/proportion/proportion.go#L333)。 |
| [Node](../../pkg/scheduler/cache/cache.go#L680) | [`AddNode`](../../pkg/scheduler/cache/event_handlers.go#L547) 先把节点名放进 `nodeQueue`。后台 [`processSyncNode`](../../pkg/scheduler/cache/cache.go#L1197) → [`func (sc *SchedulerCache) SyncNode(nodeName string) error`](../../pkg/scheduler/cache/event_handlers.go#L591) 从 Lister 取节点、补 CSI 信息并更新缓存。 | NotFound 走 [`RemoveNode`](../../pkg/scheduler/cache/event_handlers.go#L594)，其他同步错误[限速重试](../../pkg/scheduler/cache/cache.go#L1211)。[快照只复制 Ready 节点](../../pkg/scheduler/cache/cache.go#L1336)。 |

**单个请求怎么算？** [`func GetPodResourceRequest(pod *v1.Pod) *Resource`](../../pkg/scheduler/api/pod_info.go#L59) 以[常规容器请求之和加 overhead](../../pkg/scheduler/api/pod_info.go#L162)为起点。可重启的 init 容器也计入常驻需求，普通 init 阶段还需加上此前可重启的 init 容器。最终逐维取常驻需求与各 init 阶段峰值的最大值，再加一个 Pod 计数。[`Resource` 内部用毫核表示 CPU、字节表示内存](../../pkg/scheduler/api/resource_info.go#L71)，下文算例统一折算为核。

例如，应用请求 2 核，先有 1 核常驻 init，再有 3 核普通 init，不计 overhead。常驻阶段需 3 核，初始化峰值需 4 核，所以[用于过滤的是 4 核](../../pkg/scheduler/api/pod_info.go#L64)。[构造 Task 时](../../pkg/scheduler/api/job_info.go#L175) `Resreq` 与 `InitResreq` 初始指向同一份请求，[缓存补充 CSI 计数](../../pkg/scheduler/cache/event_handlers.go#L80)后还会[重算 BestEffort](../../pkg/scheduler/cache/event_handlers.go#L242)。[`IsEmpty` 忽略 pods 维度](../../pkg/scheduler/api/resource_info.go#L200)，所以 Pod 数量限制由[节点过滤阶段](../../pkg/scheduler/plugins/predicates/predicates.go#L405)另行判断。

### 3.2 谁驱动下一轮

[`func (pc *Scheduler) Run(stopCh <-chan struct{})`](../../pkg/scheduler/scheduler.go#L84) 加载配置、启动配置监听、启动 Cache，最后运行 `go wait.Until(pc.runOnce, pc.schedulePeriod, stopCh)`。[默认周期](../../cmd/scheduler/app/options/options.go#L34) 为 1 秒。[apimachinery 的 Until](https://github.com/kubernetes/apimachinery/blob/v0.32.2/pkg/util/wait/backoff.go#L149) 在上一次调用结束后才开始计时。因此同一循环内各轮串行，首轮无需先等一个周期。若某轮耗时 600 ms，下一轮大约在该轮开始后 1.6 s 启动。

```text
pkg/scheduler/scheduler.go   func (pc *Scheduler) runOnce()
├─ 105–109  pc.mutex 下取 actions、plugins、configurations 的切片值，立即解锁
├─ 112–115  从本轮 Action 名重建 conf.EnabledActionMap
├─ 117      framework.OpenSession(pc.cache, plugins, configurations)
│  ├─ openSession(cache) → cache.Snapshot() → 保存旧 PG 状态、构造 NodeList、汇总资源
│  ├─ 装入 Tiers 和 Configurations → GenerateNodeMapAndSlice → NewPodLister
│  └─ 逐层逐插件查 builder → 构造实例 → OnSessionOpen 注册回调
├─ 123–127  对同一个 *Session 依次调用 action.Execute(ssn)，每个 Action 单独计时
│  └─ enqueue → allocate → backfill       绑定任务可以在循环中途送入后台
└─ 118–121  defer 调用 CloseSession → UpdateE2eDuration
   ├─ 遍历插件实例 map，执行 OnSessionClose
   └─ closeSession → jobUpdater.UpdateAll → updateQueueStatus → 释放本轮引用
```

`pc.mutex` 保护的是调度配置，不会覆盖整轮计算。真正构造快照时持有另一把锁 `sc.Mutex`。两处锁的持有时间和阻塞对象应分别分析。入口为 `func (pc *Scheduler) runOnce()`，见 [pkg/scheduler/scheduler.go#L100](../../pkg/scheduler/scheduler.go#L100)。

调用树按 [`Scheduler.runOnce`](../../pkg/scheduler/scheduler.go#L100)、[`framework.OpenSession`](../../pkg/scheduler/framework/framework.go#L30)、[`openSession` 取快照](../../pkg/scheduler/framework/session.go#L161)、[Helm 顺序](../../installer/helm/chart/volcano/config/volcano-scheduler.conf#L1)、[插件关闭](../../pkg/scheduler/framework/framework.go#L54)和[Job、Queue 写回](../../pkg/scheduler/framework/session.go#L284)展开。每轮先重建 [`EnabledActionMap`](../../pkg/scheduler/scheduler.go#L112)，所以 [`allocate` 遇到 Pending 的处理](../../pkg/scheduler/actions/allocate/allocate.go#L83)取决于本轮是否配置了 enqueue，即使二者的顺序被调换也一样。

### 3.3 Snapshot 持锁期间做了什么

[`func openSession(cache cache.Cache) *Session`](../../pkg/scheduler/framework/session.go#L112) 先生成 UID、取得客户端、事件记录器、共享 Informer 工厂，初始化资源计数、回调表与状态表。第 161 行调用 [`func (sc *SchedulerCache) Snapshot() *schedulingapi.ClusterInfo`](../../pkg/scheduler/cache/cache.go#L1313)。结果类型为 [pkg/scheduler/api/cluster_info.go 中的 ClusterInfo](../../pkg/scheduler/api/cluster_info.go#L24)。

| 对应行 | 操作 | 对本轮的影响 |
|---|---|---|
| [1314–1334](../../pkg/scheduler/cache/cache.go#L1314) | 获取 `sc.Mutex` 并 defer 解锁，分配各索引、复制 NodeList 名称序列、刷新每个节点的 NUMA 调度信息、克隆 CSI 状态。 | 读的是进程内缓存，不会每轮从 API Server 全量 List。刷新操作发生在缓存对象上。 |
| [1336–1350](../../pkg/scheduler/cache/cache.go#L1336) | 只克隆 `Ready()` 节点。可回收节点的第二个索引指向同一个节点副本。复制所有 Queue。 | 节点名列表与可调度 Nodes 集合区分开来。这里并未过滤 Closed 队列。 |
| [1352–1380](../../pkg/scheduler/cache/cache.go#L1352) | 定义 cloneJob 闭包，按 NamespaceCollection 生成 NamespaceInfo。 | 闭包实际在下一步启动。它先设置 Job 默认优先级，再按 PG 的 PriorityClassName 覆盖。 |
| [1381–1404](../../pkg/scheduler/cache/cache.go#L1381) | 跳过缺 PG 或找不到 Queue 的 Job。每个合格 Job 启一个 goroutine 克隆，用 `cloneJobLock` 保护目标 Jobs map，`wg.Wait()` 后返回。 | 外层缓存锁一直持有到所有克隆完成。内部并行减少部分复制耗时，仍会阻塞需要同一把锁的事件和 `AddBindTask`。 |

**快照的隔离边界。** 这里混合了重建、深拷贝和共享指针。把整个快照当作任意可写的深拷贝，会误判插件修改对象的影响范围。

| 类型 | 复制行为 |
|---|---|
| [`func (ni *NodeInfo) Clone() *NodeInfo`](../../pkg/scheduler/api/node_info.go#L194) | 传入原 `*v1.Node` 构造新节点，通过 [`AddTask`](../../pkg/scheduler/api/node_info.go#L396) 重建任务与占用，另拷 NUMA、资源用量和镜像摘要等。 |
| [`func (ji *JobInfo) Clone() *JobInfo`](../../pkg/scheduler/api/job_info.go#L651) | [深拷 PG](../../pkg/scheduler/api/pod_group_info.go#L40)，复制角色门槛，逐个 `AddTaskInfo(task.Clone())`，重建状态索引和资源总数。一个已分配任务可能同时在 Job 和 Node 两条路径上被复制。 |
| [`func (ti *TaskInfo) Clone() *TaskInfo`](../../pkg/scheduler/api/job_info.go#L273) | 克隆资源请求、NUMA 数据和事务上下文，仍共享 `Pod`、`PodVolumes` 等指针。 |
| [`func (q *QueueInfo) Clone() *QueueInfo`](../../pkg/scheduler/api/queue_info.go#L62) | 复制包装结构，`Queue: q.Queue` 保留原指针。会话内更新 Queue 对象时要留意共享字段。 |

### 3.4 解锁后，Session 还要补齐两套视图

1. [`openSession` 的后半段](../../pkg/scheduler/framework/session.go#L161) 接收快照各 map，单独深拷 PG 旧状态到 `podGroupStatus` 供收尾比较。通过 [`GetNodeList`](../../pkg/scheduler/util/scheduler_helper.go#L167) 按原名称顺序取仍存在的节点，累加 `Allocatable` 得到 `TotalResource`，不是剩余 Idle。
2. [`func OpenSession(cache cache.Cache, tiers []conf.Tier, configurations []conf.Configuration) *Session`](../../pkg/scheduler/framework/framework.go#L30) 赋值 Tiers 和 Configurations。[`func GenerateNodeMapAndSlice(nodes map[string]*api.NodeInfo) map[string]*k8sframework.NodeInfo`](../../pkg/scheduler/framework/util.go#L225) 用节点上的 Pod、Node 和镜像摘要构造 Kubernetes 框架可用的 NodeInfo。[`func NewPodLister(ssn *Session) *PodLister`](../../pkg/scheduler/framework/util.go#L65) 为已分配任务建立 Pod 和亲和性索引。这两步发生在快照锁外、插件打开之前。
3. [`Session`](../../pkg/scheduler/framework/session.go#L48) 持有两种节点表示及各扩展点。[Action 试放](../../pkg/scheduler/framework/statement.go#L267)改变本轮的 Task、Node 和 Job，[事件回调](../../pkg/scheduler/plugins/predicates/predicates.go#L216)同步过滤视图。后一个 Task 能看到前一个 Task 已经试占的资源，外部新事件通常要到下一次 Snapshot 才进入这套索引。

<a id="callbacks"></a>

## 4. 哪些 Action 和 Plugin 真正执行

### 4.1 先区分三种默认值

| 来源 | Action 顺序 | Tier 1 → Tier 2 |
|---|---|---|
| [Helm 默认文件](../../installer/helm/chart/volcano/config/volcano-scheduler.conf#L1) 与 [开发清单](../../installer/volcano-development.yaml#L4567) | enqueue → allocate → backfill | priority → gang → conformance ｜ overcommit → drf → predicates → proportion → nodeorder → **binpack**。gang、drf 均设 `enablePreemptable: false`。 |
| [Go 内置 DefaultSchedulerConf](../../pkg/scheduler/util.go#L34) | enqueue → allocate → backfill | 相同前八个插件，无 binpack，未显式关闭 gang 和 drf 的 Preemptable。 |
| 命令行未传 `--scheduler-conf`，或读取到空白文件 | [再次解析配置](../../pkg/scheduler/scheduler.go#L146)和[跳过空动作名](../../pkg/scheduler/util.go#L79)可能把动作列表覆盖为空 | 不能仅凭 `DefaultSchedulerConf` 判断生效配置。应查看启动日志与挂载文件。 |

[`func (pc *Scheduler) loadSchedulerConf()`](../../pkg/scheduler/scheduler.go#L130) 在 `once.Do` 内先解析内置常量，随后即使路径为空也会再次解析 `config`。按 [yaml.v2 空输入处理](https://github.com/go-yaml/yaml/blob/v2.4.0/decode.go#L146) 和 [Unmarshal](https://github.com/go-yaml/yaml/blob/v2.4.0/yaml.go#L148)，空串可成功解为零值。[`UnmarshalSchedulerConf`](../../pkg/scheduler/util.go#L49) 对空动作名只记日志并跳过，于是空切片可以覆盖前值。这是静态分支推演。文件读失败或解析返回 error 则保留前值。Helm [渲染配置](../../installer/helm/chart/volcano/templates/scheduler.yaml#L18) 并 [显式传入路径](../../installer/helm/chart/volcano/templates/scheduler.yaml#L181)，正常安装走第一行。配置文件 Write/Create 事件会触发 [重新加载](../../pkg/scheduler/scheduler.go#L183)，已开始的一轮沿用原切片。

### 4.2 注册、选择、实例化与调用是四件事

1. **进程注册。** [pkg/scheduler/actions/factory.go](../../pkg/scheduler/actions/factory.go#L29) 的 `func init()` 依次注册 reclaim、allocate、backfill、preempt、enqueue、shuffle 的 Action 实例。[pkg/scheduler/plugins/factory.go](../../pkg/scheduler/plugins/factory.go#L45) 的 `func init()` 注册插件构造器。只列与 Helm 默认相关的注册先后，为 drf → gang → predicates → priority → nodeorder → conformance → binpack → overcommit → proportion。两个注册表按名字取值，不靠注册次序调度。
2. **读配置选择。** [pkg/scheduler/util.go](../../pkg/scheduler/util.go#L49) 的 `func UnmarshalSchedulerConf(confStr string) ([]framework.Action, []conf.Tier, []conf.Configuration, map[string]string, error)` 为各插件调用 [`ApplyPluginConfDefaults`](../../pkg/scheduler/plugins/defaults.go#L24)，补齐未设的回调开关，拒绝同层开启层级 DRF 和 proportion 的冲突。随后按逗号拆分 Action，按顺序 `GetAction`，未知名记录错误后跳过。
3. **每轮打开插件。** [`OpenSession`](../../pkg/scheduler/framework/framework.go#L37) 按 Tier 和插件数组顺序查 `GetPluginBuilder`。每命中一个就调用 `pb(plugin.Arguments)`，把实例放进 `ssn.plugins[name]`，随即执行它的 `OnSessionOpen`。不存在的 builder 记错后跳过。这里每轮新建 Plugin，Action 则来自已注册的实例。
4. **按需调用。** [`Action` 与 `Plugin` 接口](../../pkg/scheduler/framework/interface.go#L20) 将阶段和策略分开。`runOnce` 只循环调用 `Execute(ssn *Session)`，没有逐轮调用 `Initialize/UnInitialize`。Plugin 在 Open 中挂回调，Action 访问 Session 的具体扩展点时才触发。Close 顺序另见 4.6。

注册表的精确入口在 [pkg/scheduler/framework/plugins.go](../../pkg/scheduler/framework/plugins.go#L38)，分别见 [Action](../../pkg/scheduler/framework/plugins.go#L105) 与 [PluginBuilder](../../pkg/scheduler/framework/plugins.go#L38)。

```go
func RegisterAction(act Action)
func GetAction(name string) (Action, bool)
func RegisterPluginBuilder(name string, pc PluginBuilder)
func GetPluginBuilder(name string) (PluginBuilder, bool)
```

### 4.3 默认插件回调表

按 **OnSessionOpen** 实际顺序排列。每行链接直达对应结构体的方法，方法签名形式为 `func (gp *gangPlugin) OnSessionOpen(ssn *framework.Session)`。每行的扩展点按插件内部注册顺序列出，省略 `Add` 前缀。标 ¹ 的项供抢占、回收等其他路径使用，默认三段 Action 不调用它们。

| Tier | 插件与 Go 实现 | 挂载的扩展点 | 本轮作用 |
|---|---|---|---|
| 1 | [priorityPlugin](../../pkg/scheduler/plugins/priority/priority.go#L44) | TaskOrder、JobOrder、Preemptable¹、JobStarving¹ | 任务和作业都按高优先级在前比较。 |
| 1 | [gangPlugin](../../pkg/scheduler/plugins/gang/gang.go#L51) | JobValid、Reclaimable¹、Preemptable¹、JobOrder、JobReady、JobPipelined、JobStarving¹ | 校验成员、优先让未就绪组凑齐门槛，决定是否提交。收尾时写条件。 |
| 1 | [conformancePlugin](../../pkg/scheduler/plugins/conformance/conformance.go#L45) | Preemptable¹、Reclaimable¹ | 候选受害者中排除关键优先级与 kube-system Pod。默认不会逐节点参与 Filter。 |
| 2 | [overcommitPlugin](../../pkg/scheduler/plugins/overcommit/overcommit.go#L74) | JobEnqueueable、JobEnqueued | 集群级入队预算，入队成功后累计最低资源。 |
| 2 | [drfPlugin](../../pkg/scheduler/plugins/drf/drf.go#L181) | Preemptable¹、JobOrder、分配及撤销事件 | 维护作业的主导资源份额，份额小的优先。QueueOrder、Reclaimable 另需启用 hierarchy，默认未开。 |
| 2 | [predicatesPlugin](../../pkg/scheduler/plugins/predicates/predicates.go#L208) | 分配及撤销事件、PrePredicate、Predicate | 维护与 Kubernetes 兼容的节点和 Pod 视图，执行预处理和节点约束检查。 |
| 2 | [proportionPlugin](../../pkg/scheduler/plugins/proportion/proportion.go#L78) | QueueOrder、Reclaimable¹、Overused、Allocatable、Preemptive¹、JobEnqueueable、分配及撤销事件 | 计算各队列应得资源、容量和份额，约束入队及逐 Task 分配。 |
| 2 | [nodeOrderPlugin](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L159) | NodeOrder、BatchNodeOrder | 逐节点计算资源、Node 亲和等分数，再在候选集上计算 Pod 亲和、容忍和拓扑分布等分数。 |
| 2 | [binpackPlugin](../../pkg/scheduler/plugins/binpack/binpack.go#L164) | NodeOrder（权重非零时） | Helm 默认会叠加装箱分。与 nodeorder 的 least requested 等项共同影响总分。 |

**如何读一行回调。** [`func (ssn *Session) AddJobReadyFn(name string, vf api.ValidateFn)`](../../pkg/scheduler/framework/session_plugins.go#L64) 只把函数写入以插件名为键的表。[`func (ssn *Session) JobReady(obj interface{}) bool`](../../pkg/scheduler/framework/session_plugins.go#L318) 才按配置顺序找启用且注册的函数，遇到 false 即返回。关闭某个开关影响对应调用，插件仍可能被创建并注册其他回调。

沿 [pkg/scheduler/framework/session_plugins.go](../../pkg/scheduler/framework/session_plugins.go#L399) 可以从 Action 的调用处跳到分发函数。下列签名按常见的执行路径排列。遇到否决、唯一候选节点或成组条件已满足时，会跳过其中一些调用。

```go
func (ssn *Session) JobEnqueueable(obj interface{}) bool
func (ssn *Session) JobEnqueued(obj interface{})
func (ssn *Session) JobValid(obj interface{}) *api.ValidateResult
func (ssn *Session) Overused(queue *api.QueueInfo) bool
func (ssn *Session) Allocatable(queue *api.QueueInfo, candidate *api.TaskInfo) bool
func (ssn *Session) PrePredicateFn(task *api.TaskInfo) error
func (ssn *Session) PredicateFn(task *api.TaskInfo, node *api.NodeInfo) error
func (ssn *Session) NodeOrderMapFn(task *api.TaskInfo, node *api.NodeInfo) (map[string]float64, float64, error)
func (ssn *Session) NodeOrderReduceFn(task *api.TaskInfo, pluginNodeScoreMap map[string]k8sframework.NodeScoreList) (map[string]float64, error)
func (ssn *Session) BatchNodeOrderFn(task *api.TaskInfo, nodes []*api.NodeInfo) (map[string]float64, error)
func (ssn *Session) BestNodeFn(task *api.TaskInfo, nodeScores map[float64][]*api.NodeInfo) *api.NodeInfo
func (ssn *Session) JobReady(obj interface{}) bool
func (ssn *Session) JobPipelined(obj interface{}) bool
```

#### 同一个 Tier 内，多个回调怎样合并

[`OpenSession`](../../pkg/scheduler/framework/framework.go#L37) 按列表顺序执行 `OnSessionOpen`，把函数注册给 [`Session`](../../pkg/scheduler/framework/session.go#L145)。要判断一个插件能否左右结果，继续看调用方怎样消费返回值。比如以下四种规则会产生不同的短路行为。

| Action 在哪里问 | Session 如何合并 | 默认策略的落点 |
|---|---|---|
| [`enqueue` 选择作业](../../pkg/scheduler/actions/enqueue/enqueue.go#L70) | [`JobOrderFn`](../../pkg/scheduler/framework/session_plugins.go#L525) 取首个非零结果。全为零再比创建时间和 UID。 | [priority](../../pkg/scheduler/plugins/priority/priority.go#L66) 已分出高低时，[gang](../../pkg/scheduler/plugins/gang/gang.go#L111) 和 [drf](../../pkg/scheduler/plugins/drf/drf.go#L321) 没机会改变这次比较。 |
| [`enqueue` 查询入队资格](../../pkg/scheduler/actions/enqueue/enqueue.go#L95) | [`JobEnqueueable`](../../pkg/scheduler/framework/session_plugins.go#L417) 负票立刻返回 false，正票要等本层结束。所有层都没有正负票时返回 true。 | [overcommit](../../pkg/scheduler/plugins/overcommit/overcommit.go#L112) 的 Permit 仍可能被同层的 [proportion](../../pkg/scheduler/plugins/proportion/proportion.go#L327) 否决。 |
| [`allocate` 挑 Job](../../pkg/scheduler/actions/allocate/allocate.go#L95) 和 [决定提交](../../pkg/scheduler/actions/allocate/allocate.go#L336) | [`JobValid`](../../pkg/scheduler/framework/session_plugins.go#L399) 遇到第一个不通过的结果就返回，这个循环直接查注册表。[`JobReady`](../../pkg/scheduler/framework/session_plugins.go#L318) 只查已启用的回调，任一 false 就拒绝。 | gang 注册的[有效成员检查](../../pkg/scheduler/plugins/gang/gang.go#L52)允许计入 Pending，而[提交检查](../../pkg/scheduler/plugins/gang/gang.go#L137)要求就绪。 |
| [多个节点参与评分](../../pkg/scheduler/actions/allocate/allocate.go#L279) | [`NodeOrderMapFn`](../../pkg/scheduler/framework/session_plugins.go#L760) 对每个节点累加 NodeOrder 分数，另收集 NodeMap 结果。最终[按节点合并各路得分](../../pkg/scheduler/util/scheduler_helper.go#L109)。 | [nodeorder](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L218) 和 [binpack](../../pkg/scheduler/plugins/binpack/binpack.go#L186) 都可以贡献分数，排在后面的插件仍会运行。 |

### 4.4 enqueue 怎样决定让哪个作业入队

[`func (enqueue *Action) Execute(ssn *framework.Session)`](../../pkg/scheduler/actions/enqueue/enqueue.go#L44) 每轮重建 Queue 堆和各队列的 Job 堆。只把 [`IsPending()`](../../pkg/scheduler/api/job_info.go#L1045) 命中的 Job 放入待入队集合。弹出一个 Queue，取该队列一个 Job，处理完把 Queue 放回。堆比较器按需调用，单个元素可能无需比较，相同元素也可能多次比较。

| 扩展点 | 默认比较或投票次序 |
|---|---|
| [`QueueOrderFn(l, r interface{}) bool`](../../pkg/scheduler/framework/session_plugins.go#L574) | [proportion](../../pkg/scheduler/plugins/proportion/proportion.go#L245) 先比 Queue 的 `spec.priority`，高者在前。相同优先级取 share 较小者，仍相同则先创建者优先，再按 UID。 |
| [`JobOrderFn(l, r interface{}) bool`](../../pkg/scheduler/framework/session_plugins.go#L525) | [priority](../../pkg/scheduler/plugins/priority/priority.go#L66) 高者 → [gang](../../pkg/scheduler/plugins/gang/gang.go#L111) 优先 `!IsReady()` 的组 → [drf](../../pkg/scheduler/plugins/drf/drf.go#L321) 主导份额小者 → 创建时间 → UID。首个非零比较结果决定先后。 |
| [`JobEnqueueable(obj interface{}) bool`](../../pkg/scheduler/framework/session_plugins.go#L417) | 默认 Tier 1 没有投票函数。Tier 2 的 overcommit 先投票，若未否决再到 proportion。任一负票立刻拒绝，正票要等同层其余插件，层内有正票且无否决才跳过下一层。全部弃权默认通过。 |
| [`JobEnqueued(obj interface{})`](../../pkg/scheduler/framework/session_plugins.go#L448) | 通过后执行 overcommit 的记账回调，再在会话内改 phase 为 Inqueue。proportion 已在自己的投票成功分支记账。两类回调均受 `EnabledJobEnqueued` 控制。 |

**两个预算如何相互制约**

- [overcommit](../../pkg/scheduler/plugins/overcommit/overcommit.go#L85) 以 Ready 节点总 Allocatable × [默认 1.2](../../pkg/scheduler/plugins/overcommit/overcommit.go#L37) 减去 Used 得到集群入队预算，比较已入队需求加新组最低需求。已入队和部分 Running 组的占用会考虑已分配资源及 scheduling gates。系数只影响入队，不能让实际节点多出 CPU。
- [proportion](../../pkg/scheduler/plugins/proportion/proportion.go#L120) 先计算有效容量，按维度用总资源扣除总保障后的剩余量加本队列保障，再受显式 capability 限制。[入队投票](../../pkg/scheduler/plugins/proportion/proportion.go#L327) 要求队列 Open，并在请求维度满足 `minReq + allocated + inqueue − elastic ≤ realCapability`。若过不了，PG 保留等待状态。
- [分配阶段用的 deserved](../../pkg/scheduler/plugins/proportion/proportion.go#L176) 是本轮计算值。插件按权重迭代分摊剩余资源，受 realCapability 和 request 限制，同时考虑 guarantee 下限，再把未用完的部分继续分摊。[Queue share](../../pkg/scheduler/plugins/proportion/proportion.go#L400) 取各资源维度 allocated 相对 deserved 的最大份额。[DRF](../../pkg/scheduler/plugins/drf/drf.go#L496) 对 Job 使用的分母则是集群资源。两个层级分别回答队列间和队列内的公平问题。
- **短路条件**见 [enqueue.go 第 95 行](../../pkg/scheduler/actions/enqueue/enqueue.go#L95)。当 `PG.Spec.MinResources == nil` 时直接调用 `JobEnqueued`，跳过整组入队投票。非 nil 的空资源表仍走投票。Webhook、入队、实际分配是三处独立判断。

<a id="fairness"></a>

#### 为什么已经允许入队，还会在队列这一关停下

[`proportionPlugin.OnSessionOpen`](../../pkg/scheduler/plugins/proportion/proportion.go#L78) 在 `enqueue` 前就算好了队列的 `deserved`。本轮中 [`AllocateFunc / DeallocateFunc`](../../pkg/scheduler/plugins/proportion/proportion.go#L368) 更新 `allocated` 和 `share`。所以要分别检查下面三项。

| 决策 | 判断依据 | 不满足时停在哪一层 |
|---|---|---|
| 集群能再接收一组吗 | [`idleResource = TotalResource × factor − ΣUsed`](../../pkg/scheduler/plugins/overcommit/overcommit.go#L85)。[新组最低请求加全局在队预算](../../pkg/scheduler/plugins/overcommit/overcommit.go#L112)不能超过它。 | [overcommit 投否决票并记录 `resource in cluster is overused`](../../pkg/scheduler/plugins/overcommit/overcommit.go#L124)。 |
| 这组能进指定队列吗 | [`realCapability`](../../pkg/scheduler/plugins/proportion/proportion.go#L108) 用集群总量扣除总保障，取非负部分，再加本队列保障，最后受 capability 限制。比较时减去的 [`elastic`](../../pkg/scheduler/api/job_info.go#L576) 是每个 Job 已分配量超出其最低资源的部分，[按队列累加](../../pkg/scheduler/plugins/proportion/proportion.go#L159)。 | [非 Open 直接拒绝](../../pkg/scheduler/plugins/proportion/proportion.go#L333)。额度不够则记录 [`queue resource quota insufficient`](../../pkg/scheduler/plugins/proportion/proportion.go#L353)。 |
| 已入队的一项任务能否再拿资源 | [`Overused`](../../pkg/scheduler/plugins/proportion/proportion.go#L287) 用整个队列比较。通过后，[`Allocatable`](../../pkg/scheduler/plugins/proportion/proportion.go#L301) 检查 Open，并在[本次请求为正的维度](../../pkg/scheduler/api/resource_info.go#L435)比较 `allocated + Resreq` 和 `deserved`。 | 前者为真，[本次弹出的队列不再放回](../../pkg/scheduler/actions/allocate/allocate.go#L133)。后者为假，[只跳过当前 Task](../../pkg/scheduler/actions/allocate/allocate.go#L193)，此时还没有节点过滤错误。 |

**一笔预算何时进入下一次判断？** 开会话时，两个插件都对 Inqueue 组计入扣除 [gated 请求](../../pkg/scheduler/api/job_info.go#L553)后的最低需求。对 Running 组，只有存在最低请求且[已分配成员数](../../pkg/scheduler/plugins/util/util.go#L79)达到 minMember，才按[最低请求尚未覆盖的部分](../../pkg/scheduler/plugins/util/util.go#L90)计算。见 [overcommit 初始化](../../pkg/scheduler/plugins/overcommit/overcommit.go#L93) 和 [proportion 初始化](../../pkg/scheduler/plugins/proportion/proportion.go#L145)。审查**新组**时，先用完整最低请求比较。通过后，proportion 在[投票内部](../../pkg/scheduler/plugins/proportion/proportion.go#L357)增加队列预算，overcommit 在[成功通知](../../pkg/scheduler/plugins/overcommit/overcommit.go#L134)增加全局预算，记账时才分别扣减 gated 请求。

**算例一 · 入队成功，分配失败。** 只考虑 CPU，设集群预算足够，队列 Open、有效容量 8 核、应得量 4 核、已用 3 核，已有排队预算和弹性量都为 0。新组只需一个 2 核 Task。代入[入队式](../../pkg/scheduler/plugins/proportion/proportion.go#L353)得到 `2 + 3 ≤ 8`，允许入队。[队列整体](../../pkg/scheduler/plugins/proportion/proportion.go#L291)尚未耗尽，但[单任务检查](../../pkg/scheduler/plugins/proportion/proportion.go#L304)得到 `3 + 2 > 4`，不会进入 Predicate。可对照[只开入队检查和只开分配检查的两组测试](../../pkg/scheduler/plugins/proportion/proportion_test.go#L393)。

**算例二 · 选出谁以后，顺序怎样变化。** 下图把 [`proportion` 的分摊循环](../../pkg/scheduler/plugins/proportion/proportion.go#L176)分解成两次迭代。图中的已用量已经包含在各自需求中。

![12 核按权重分配，A 需求封顶后把余量分给 B，按占用份额决定顺序](volcano-architecture/queue-share.svg)

1. **Queue 层。** 第一轮按权重分到 4 和 8，A 的需求上限为 2，余下 2 继续给 B。循环依次执行[按权重增加、以容量和需求为上限、最后取与 guarantee 的较大值](../../pkg/scheduler/plugins/proportion/proportion.go#L206)，[需求已满足或应得量不变的队列退出后续分摊](../../pkg/scheduler/plugins/proportion/proportion.go#L218)。最终 A、B 各得 2 和 10 核。[同优先级时](../../pkg/scheduler/plugins/proportion/proportion.go#L245)，B 的 share 为 20%，小于 A 的 50%。B 若成功再占 4 核，其 [share 更新](../../pkg/scheduler/plugins/proportion/proportion.go#L368)为 60%，[队列放回堆](../../pkg/scheduler/actions/allocate/allocate.go#L179)后 A 优先。
2. **Job 层。** 只在[刚弹出的 Queue 的 Job 堆](../../pkg/scheduler/actions/allocate/allocate.go#L142)里比较。优先级来自[快照设置的默认值或 PG PriorityClass](../../pkg/scheduler/cache/cache.go#L1355)。[priority](../../pkg/scheduler/plugins/priority/priority.go#L66) 和 [gang](../../pkg/scheduler/plugins/gang/gang.go#L111) 都打平才比 [DRF](../../pkg/scheduler/plugins/drf/drf.go#L321)。假设集群为 12 核、48 GiB，J1 已用 3 核、4 GiB，J2 已用 1 核、16 GiB。[主导份额取各维度占集群总量的最大值](../../pkg/scheduler/plugins/drf/drf.go#L496)，分别是 25% 和约 33.3%，所以 J1 在前。
3. **Task 层。** [`NewTaskInfo`](../../pkg/scheduler/api/job_info.go#L188) 默认优先级为 1，然后取 Pod 的 `spec.priority`，最后允许[可解析的 `volcano.sh/task-priority`](../../pkg/scheduler/api/job_info.go#L210) 覆盖。[priority 回调](../../pkg/scheduler/plugins/priority/priority.go#L44) 同分时，[`TaskOrderFn`](../../pkg/scheduler/framework/session_plugins.go#L637) 落到 [`func CompareTask(lv, rv *api.TaskInfo) bool`](../../pkg/controllers/job/helpers/helpers.go#L51)。从[Pod 名最后一段](../../pkg/controllers/job/helpers/helpers.go#L41)取序号，可解析且不同时按小者在前，否则再比创建时间与 UID。

<a id="fit"></a>

### 4.5 allocate 如何选节点并决定提交

[`func (alloc *Action) Execute(ssn *framework.Session)`](../../pkg/scheduler/actions/allocate/allocate.go#L55) 先 `pickUpQueuesAndJobs`，再 `allocateResources`。把下面的调用链与 [`func (alloc *Action) allocateResourcesForTasks(tasks *util.PriorityQueue, job *api.JobInfo, jobs *util.PriorityQueue, queue *api.QueueInfo, allNodes []*api.NodeInfo)`](../../pkg/scheduler/actions/allocate/allocate.go#L187) 对照，可看到一个 Statement 的实际范围。

```text
pickUpQueuesAndJobs
  ├─ 仍 Pending 且启用了 enqueue → 跳过。未启用 enqueue 时可直接转 Inqueue
  └─ JobValid → gang 检查总人数及每个角色的有效成员 → 建 Queue / Job 堆
allocateResources
  ├─ 按 QueueOrderFn 弹出 → Overused → JobOrderFn 对应的 Job 堆
  └─ 取 Pending，跳过 SchGated 和 Resreq.IsEmpty() → 按 TaskOrderFn 建 Task 堆
allocateResourcesForTasks                       每次进入创建一个 Statement
  ├─ Allocatable → TaskHasFitErrors → PrePredicateFn
  ├─ 尝试满足条件的 nominated node，失败再走 NodeList
  ├─ PredicateNodes → alloc.predicate → PredicateForAllocateAction → PredicateFn
  ├─ Idle 优先，其次 FutureIdle → 单节点直取 / 多节点打分
  ├─ stmt.Allocate 或 stmt.Pipeline → 各插件事件 → JobReady
  └─ 达标时若有剩余任务，将 Job 放回堆。本次结束时判断 Commit / 保留 / Discard
```

对照调用树查看 [`pickUpQueuesAndJobs`](../../pkg/scheduler/actions/allocate/allocate.go#L79) → [`allocateResources`](../../pkg/scheduler/actions/allocate/allocate.go#L119) → [单次试分配](../../pkg/scheduler/actions/allocate/allocate.go#L187) → [选择提交或撤回](../../pkg/scheduler/actions/allocate/allocate.go#L330)。三层堆由 [`util.PriorityQueue`](../../pkg/scheduler/util/priority_queue.go#L36) 包装，最终用 [`Less`](../../pkg/scheduler/util/priority_queue.go#L71) 回调 Session 比较器。

**第一关，谁能继续尝试。** [`JobValid`](../../pkg/scheduler/framework/session_plugins.go#L399) 返回首个不通过的 ValidateResult。gang 在此检查已有和潜在成员是否足够。[`Overused`](../../pkg/scheduler/plugins/proportion/proportion.go#L287) 判断整个队列的 deserved 是否已被已分配量覆盖。[`Allocatable`](../../pkg/scheduler/plugins/proportion/proportion.go#L314) 还检查队列 Open，并对候选请求维度比较 `allocated + candidate.Resreq ≤ deserved`。队列放回堆后用新份额重新比较。[`TaskOrderFn`](../../pkg/scheduler/framework/session_plugins.go#L637) 按任务 priority 降序，同分交给 `helpers.CompareTask`。

**第二关，哪些节点可以放。** [`PrePredicateFn`](../../pkg/scheduler/framework/session_plugins.go#L669) 对当前 Task 做预处理，包括端口、Pod 亲和和拓扑分布。失败会记入 `NodesFitErrors` 并结束本次 Task 循环。若有提名节点且当前 Idle 足够，先单独尝试该节点。否则从 [`predicateHelper.PredicateNodes`](../../pkg/scheduler/util/predicate_helper.go#L24) 并行找候选。每个节点先由 [`alloc.predicate`](../../pkg/scheduler/actions/allocate/allocate.go#L345) 检查 `InitResreq ≤ FutureIdle()`，再经 [`PredicateForAllocateAction`](../../pkg/scheduler/framework/session.go#L377) 和 [`PredicateFn`](../../pkg/scheduler/framework/session_plugins.go#L649) 进入 predicates。

[predicates 的默认开关](../../pkg/scheduler/plugins/predicates/predicates.go#L148) 和 [节点过滤代码](../../pkg/scheduler/plugins/predicates/predicates.go#L390) 对应的检查先后是节点视图与 Pod 数上限、不可调度标记、节点亲和、污点容忍、端口、Pod 亲和、CSI 卷数量、卷区域、拓扑分布。失败、跳过标志或缓存命中会缩短路径。一个节点都没通过时记录失败原因，再用 `NeedContinueAllocating()` 决定是否尝试剩余任务。

#### 一次失败影响一个节点、一个角色还是整个 Job

![从任务配额到节点候选，分别标明跳过任务、结束循环和继续选择的条件](volcano-architecture/placement.svg)

| 分支 | 代码实际做了什么 | 能从结果中读出什么 |
|---|---|---|
| 进不了堆 | [`pickUpQueuesAndJobs`](../../pkg/scheduler/actions/allocate/allocate.go#L79) 跳过仍待入队的组和无效 Job。[`allocateResources`](../../pkg/scheduler/actions/allocate/allocate.go#L149) 只给非 gated、请求非空的 Pending Task 建堆。 | [`SchGated`](../../pkg/scheduler/api/job_info.go#L241) 受 PodSchedulingReadiness 特性开关控制。[`ValidTaskNum`](../../pkg/scheduler/api/job_info.go#L1018) 仍会计入 Pending，故 JobValid 通过也可能没有可取的 Task。 |
| 预处理出错 | [`PrePredicateFn`](../../pkg/scheduler/framework/session_plugins.go#L669) 运行 [端口、可重启 init、亲和与拓扑预检查](../../pkg/scheduler/plugins/predicates/predicates.go#L335)。[Skip](../../pkg/scheduler/plugins/predicates/predicates.go#L605) 记录本任务可跳过的插件，其他失败经 [`break`](../../pkg/scheduler/actions/allocate/allocate.go#L208) 结束本次 Task 循环。 | 同一个错误可能被写给所有节点。此时[尚未逐节点检查](../../pkg/scheduler/actions/allocate/allocate.go#L218)，应回查 Pod 级输入。 |
| 提名节点成立 | 只有节点仍在快照且 `InitResreq ≤ Idle` 才[单独试提名节点](../../pkg/scheduler/actions/allocate/allocate.go#L223)。该次过滤无结果才[回到全量候选列表](../../pkg/scheduler/actions/allocate/allocate.go#L230)。 | 提名节点仍要通过谓词。通过后只有一个候选，[不再和全表一起打分](../../pkg/scheduler/actions/allocate/allocate.go#L277)。 |
| 个别节点不适配 | [`func (ph *predicateHelper) PredicateNodes(task *api.TaskInfo, nodes []*api.NodeInfo, fn api.PredicateFn, enableErrorCache bool) ([]*api.NodeInfo, *api.FitErrors)`](../../pkg/scheduler/util/predicate_helper.go#L24) 从轮转偏移开始并行检查，[记录节点失败原因](../../pkg/scheduler/util/predicate_helper.go#L80)。 | [可行节点计数超过目标才触发取消](../../pkg/scheduler/util/predicate_helper.go#L91)。保留的是本次收集的候选，打分最优只针对这些节点。 |
| 所有候选失败 | [`NodesFitErrors[task.UID]`](../../pkg/scheduler/actions/allocate/allocate.go#L234) 记录整次失败。[`func (ji *JobInfo) NeedContinueAllocating() bool`](../../pkg/scheduler/api/job_info.go#L850) 决定是否尝试其他角色。 | 全员必需时立即停。放宽角色约束时用已就绪数加未失败角色的 Pending 数估算。否则检查[失败角色已有的人数是否达到各自下限](../../pkg/scheduler/api/job_info.go#L873)。停下后仍要走[最终提交判断](../../pkg/scheduler/actions/allocate/allocate.go#L336)。 |

**同角色跳过有两层。** [`TaskHasFitErrors`](../../pkg/scheduler/api/job_info.go#L826) 从 Job 的失败记录取角色集合，[命中就跳过整个 Task](../../pkg/scheduler/actions/allocate/allocate.go#L201)。进入节点搜索后，[`predicateHelper`](../../pkg/scheduler/util/predicate_helper.go#L47) 还会按 `JobID/TaskRole → nodeName` 复用单节点错误。[无角色时关闭复用](../../pkg/scheduler/util/predicate_helper.go#L31)。Action 的 [`enablePredicateErrorCache`](../../pkg/scheduler/actions/allocate/allocate.go#L50) 只传给[后者](../../pkg/scheduler/actions/allocate/allocate.go#L231)，关掉它仍会遇到前者。[Job 克隆](../../pkg/scheduler/api/job_info.go#L651)时重建空的 `NodesFitErrors`，下一轮可以重试。

**第三关，多节点才打分。** [`func (ni *NodeInfo) FutureIdle() *Resource`](../../pkg/scheduler/api/node_info.go#L96) 按 `Idle + Releasing − Pipelined` 计算。通过过滤的节点按当前可用和未来可用分两组，先在当前组选择。有一台直接选中。多台才进入 [`PrioritizeNodes`](../../pkg/scheduler/util/scheduler_helper.go#L69)，下面是函数体内的真实执行顺序。

1. 并行 [`NodeOrderMapFn`](../../pkg/scheduler/framework/session_plugins.go#L760)，每个节点先 nodeorder 后 binpack。[默认 nodeorder](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L121) 逐节点考虑镜像本地性、较低请求量、资源均衡和节点亲和，most requested 权重为 0。
2. 汇合后调用 [`NodeOrderReduceFn`](../../pkg/scheduler/framework/session_plugins.go#L788)。默认列表未注册单独的 NodeMap/NodeReduce 函数，此步不额外贡献分数。
3. [`BatchNodeOrderFn`](../../pkg/scheduler/framework/session_plugins.go#L732) 调用 [nodeorder 的批量打分](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L301)，依次处理 Pod 亲和、污点容忍和拓扑分布。这里的 batch 指一个 Task 的多个候选节点。
4. 三路结果按节点相加，调用 `BestNodeFn`。默认没有提供者，[调用处回退到](../../pkg/scheduler/actions/allocate/allocate.go#L282) [`SelectBestNode`](../../pkg/scheduler/util/scheduler_helper.go#L149)，最高分并列时随机选取。节点之间完成顺序不固定。

#### 把某个节点的得分拆开

[`func PrioritizeNodes(task *api.TaskInfo, nodes []*api.NodeInfo, batchFn api.BatchNodeOrderFn, mapFn api.NodeOrderMapFn, reduceFn api.NodeOrderReduceFn) map[float64][]*api.NodeInfo`](../../pkg/scheduler/util/scheduler_helper.go#L69) 的参数先列 batch，执行时却是 [map → reduce → batch](../../pkg/scheduler/util/scheduler_helper.go#L96)。正常返回时按[分数分桶](../../pkg/scheduler/util/scheduler_helper.go#L109)，每个桶可以装多台节点。

| 分数来源 | Helm 未另配权重时实际算什么 |
|---|---|
| [nodeorder 逐节点分](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L218) | [默认权重](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L121)为镜像本地性 1、least requested 1、most requested 0、资源均衡 1、节点亲和 2。 |
| [binpack 逐节点分](../../pkg/scheduler/plugins/binpack/binpack.go#L206) | [默认 CPU 和内存权重均为 1](../../pkg/scheduler/plugins/binpack/binpack.go#L112)，其他资源需[显式列入](../../pkg/scheduler/plugins/binpack/binpack.go#L132)。只计算有请求且配置了权重的维度。对正常容量，[单项得分](../../pkg/scheduler/plugins/binpack/binpack.go#L249)与 `(used + requested) / capacity` 成正比，再取加权平均并乘插件权重与 [`MaxNodeScore = 100`](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/interface.go#L255)。 |
| [nodeorder 批量分](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L301) | [权重](../../pkg/scheduler/plugins/nodeorder/nodeorder.go#L121)为 Pod 亲和 2、污点容忍 3、拓扑分布 2。插件在同一组候选上分别计算，最后对每台节点求和。 |

**算例。** 假设同一候选组中两台节点各有 8 核，已用 2 核与 4 核，Task 只请求 2 核。[binpack](../../pkg/scheduler/plugins/binpack/binpack.go#L213) 分别贡献 50 和 75。若第一台其余加权项合计比第二台多 30 分，[相加后](../../pkg/scheduler/util/scheduler_helper.go#L109)第一台仍高 5 分。若第二台仅满足未来资源，而第一台当前就能放，则[候选分组](../../pkg/scheduler/actions/allocate/allocate.go#L254)已经决定先选第一台，根本不会比较这两个分数。

<a id="gang"></a>

**第四关，成组条件何时成立。** `Statement` 是一次取出某 Job 后的试分配记录。它可以只包含达到门槛所需的那批 Task，后续副本可以走新的 Statement。[`func (s *Statement) Allocate(task *api.TaskInfo, nodeInfo *api.NodeInfo) (err error)`](../../pkg/scheduler/framework/statement.go#L250) 先查卷并预分配，变更 Job 的任务索引为 Allocated，更新节点和插件，成功后追加 operation。只满足未来资源时走 [`func (s *Statement) Pipeline(task *api.TaskInfo, hostname string, evictionOccurred bool) error`](../../pkg/scheduler/framework/statement.go#L145)。[事件处理器](../../pkg/scheduler/framework/session.go#L636)按[加入切片的顺序调用](../../pkg/scheduler/framework/statement.go#L302)，即 [drf](../../pkg/scheduler/plugins/drf/drf.go#L342) → [predicates](../../pkg/scheduler/plugins/predicates/predicates.go#L216) → [proportion](../../pkg/scheduler/plugins/proportion/proportion.go#L368)。撤销时也按此顺序调 DeallocateFunc，逆序的是 operation 列表。

| gang 判断 | 总量条件 | 角色条件 |
|---|---|---|
| [JobValid](../../pkg/scheduler/plugins/gang/gang.go#L51) | [ValidTaskNum](../../pkg/scheduler/api/job_info.go#L1018) 计入 A、Succeeded、Pipelined、Pending，总数 ≥ k | [`CheckTaskValid()`](../../pkg/scheduler/api/job_info.go#L913) |
| [JobReady](../../pkg/scheduler/plugins/gang/gang.go#L137) | [IsReady](../../pkg/scheduler/api/job_info.go#L1032) 要求 `ReadyTaskNum + PendingBestEffortTaskNum ≥ k`，其中 [ReadyTaskNum](../../pkg/scheduler/api/job_info.go#L789) 为 A 加 Succeeded | [`CheckTaskReady()`](../../pkg/scheduler/api/job_info.go#L945) |
| [JobPipelined](../../pkg/scheduler/plugins/gang/gang.go#L145) | [IsPipelined](../../pkg/scheduler/api/job_info.go#L1036) 在上述 Ready 总量上再加 Pipelined | [`CheckTaskPipelined()`](../../pkg/scheduler/api/job_info.go#L960) |

[角色检查](../../pkg/scheduler/api/job_info.go#L913) 在 `MinAvailable < TaskMinAvailableTotal` 时直接通过，否则按角色逐项比较。Pending 的零请求任务对 Ready 有特殊处理。`JobReady` 与第 2 节的 PG phase 使用不同条件，不能相互代替。

[最终分支](../../pkg/scheduler/actions/allocate/allocate.go#L330) 有三种结果。

- **Ready** → [`func (s *Statement) Commit()`](../../pkg/scheduler/framework/statement.go#L420) 顺序应用操作。Allocate 经 [`s.allocate`](../../pkg/scheduler/framework/statement.go#L336) 送入缓存绑定流。若某个任务提交失败，仅尝试撤销该任务，已经入队的任务不会整体撤回。
- **未 Ready，JobPipelined 通过** → 此处既不 Commit 也不 Discard，本轮账本保留试占。后续路径仍可能继续处理这些任务。即使通过 Commit 遇到 Pipeline，[`s.pipeline`](../../pkg/scheduler/framework/statement.go#L206) 在此版本也是空实现，不能把 Pipelined 当作已持久化的节点预留。
- **两者均未通过** → [`func (s *Statement) Discard()`](../../pkg/scheduler/framework/statement.go#L394) 逆序执行 unallocate 或 UnPipeline，保留上次事务上下文供诊断，恢复任务、节点、卷假设及插件账本。

#### 从选中节点到提交，哪些对象已经变了

![JobReady、JobPipelined 两次判断产生提交、暂留、撤销三个出口](volcano-architecture/gang-exits.svg)

[`Statement`](../../pkg/scheduler/framework/statement.go#L47) 持有一组 `operation` 和指向同一个 Session 的指针。Job 第一次[从堆中取出](../../pkg/scheduler/actions/allocate/allocate.go#L148)时构造 Task 堆，每次[进入分配循环](../../pkg/scheduler/actions/allocate/allocate.go#L187)都创建新的 Statement。达到门槛且还有 Task 时，[先将 Job 放回堆，再提交当前操作](../../pkg/scheduler/actions/allocate/allocate.go#L330)。第 3 个副本可以在同一轮用另一个 Statement 继续竞争。

| 观察位置 | `Allocate` 正常试放 | `Pipeline` 等待资源 | 撤销时 |
|---|---|---|---|
| Job 的任务索引 | [`func (ji *JobInfo) UpdateTaskStatus(task *TaskInfo, status TaskStatus) error`](../../pkg/scheduler/api/job_info.go#L605) 先删旧索引再加新索引。Allocated 增加 [`ji.Allocated`](../../pkg/scheduler/api/job_info.go#L594)。 | [标为 Pipelined](../../pkg/scheduler/framework/statement.go#L145)，不属于 [`AllocatedStatus`](../../pkg/scheduler/api/helpers.go#L74)。 | [`unallocate`](../../pkg/scheduler/framework/statement.go#L358) 或 [`UnPipeline`](../../pkg/scheduler/framework/statement.go#L209) 把 Task 改回 Pending。 |
| [`api.NodeInfo`](../../pkg/scheduler/api/node_info.go#L48) | [`func (ni *NodeInfo) AddTask(task *TaskInfo) error`](../../pkg/scheduler/api/node_info.go#L396) 保存 Task 副本。普通试放扣 Idle、加 Used。 | [只增加 Pipelined 资源量](../../pkg/scheduler/api/node_info.go#L412)。处于 Releasing 的原成员仍占 Used，释放预期计入 [FutureIdle](../../pkg/scheduler/api/node_info.go#L96)。 | [`func (ni *NodeInfo) RemoveTask(ti *TaskInfo) error`](../../pkg/scheduler/api/node_info.go#L451) 查保存在节点上的副本，用其原状态决定退还 Idle 还是扣减 Pipelined。 |
| 分配事件 | [顺序调用 AllocateFunc](../../pkg/scheduler/framework/statement.go#L302)，[DRF 更新 Job 份额](../../pkg/scheduler/plugins/drf/drf.go#L342)，[predicates 更新 PodLister 和 NodeMap](../../pkg/scheduler/plugins/predicates/predicates.go#L216)，[proportion 更新队列占用](../../pkg/scheduler/plugins/proportion/proportion.go#L368)。 | [同样发 AllocateFunc](../../pkg/scheduler/framework/statement.go#L179)，所以插件计算的份额可以先变化，尽管 [Queue 状态汇总](../../pkg/scheduler/framework/session.go#L194)不计 Pipelined。 | [按注册顺序调用 DeallocateFunc](../../pkg/scheduler/framework/statement.go#L381)。[`PodLister.UpdateTask`](../../pkg/scheduler/framework/util.go#L147) 维护的是过滤用索引，不能当作 API 返回。 |
| 操作与外部请求 | [找卷和假设卷](../../pkg/scheduler/framework/statement.go#L254)发生在追加操作之前，[无累计错误才追加](../../pkg/scheduler/framework/statement.go#L316)。 | [记录目标节点及是否发生驱逐](../../pkg/scheduler/framework/statement.go#L161)。即使 Commit 遍历到它，[`pipeline` 函数体也为空](../../pkg/scheduler/framework/statement.go#L206)。 | 试放出错由 Action [单项撤销](../../pkg/scheduler/actions/allocate/allocate.go#L297)。成组不达标由 [`Discard`](../../pkg/scheduler/framework/statement.go#L394) 对已记录操作逆序处理。 |

**为什么回滚时先改 Job 的状态，仍不会把节点上的 Pipelined 当成普通分配退回？** [`NodeInfo.AddTask`](../../pkg/scheduler/api/node_info.go#L410) 保存的是克隆体，[`RemoveTask`](../../pkg/scheduler/api/node_info.go#L454) 用 Pod 键取回旧副本再分支。这也解释了为什么调试时需要分别看 Job 和 Node 中的 Task。

**示例 · 等资源和已分配的差别。** 假设该组只剩两个普通 Task，最低人数为 2，角色门槛也允许。一个已试放，另一个需要 2 核，节点当前 Idle 为 1 核、Releasing 为 1 核、Pipelined 为 0。[FutureIdle](../../pkg/scheduler/api/node_info.go#L96) 有 2 核，第二个可以[进入 Pipeline](../../pkg/scheduler/actions/allocate/allocate.go#L313)。此时 [Ready 数为 1，而加上等待成员为 2](../../pkg/scheduler/api/job_info.go#L1032)，所以[两种操作都暂留在本轮，当前 Statement 没提交](../../pkg/scheduler/actions/allocate/allocate.go#L336)。若改为没有 Releasing 且其他节点也放不下，两个判断都失败，先前的试放会撤回。

**读内存时需区分三个 NodeName。** [`TaskInfo.Clone`](../../pkg/scheduler/api/job_info.go#L273) 共享 Pod 指针。[`Statement.Allocate`](../../pkg/scheduler/framework/statement.go#L267) 在试放时就写了 `task.Pod.Spec.NodeName`，还会写 [`task.NodeName`](../../pkg/scheduler/framework/statement.go#L285)。[`unallocate` 末尾](../../pkg/scheduler/framework/statement.go#L388)清的是后者，[predicates 的撤销回调](../../pkg/scheduler/plugins/predicates/predicates.go#L250)又会更新 [PodLister 自己的副本](../../pkg/scheduler/framework/util.go#L123)。这些本地字段都不能证明 API Server 接受了 [`Pods.Bind`](../../pkg/scheduler/cache/cache.go#L194)。

### 4.6 backfill 如何处理 BestEffort 任务

**backfill 是另一条分配入口。** [`func (backfill *Action) Execute(ssn *framework.Session)`](../../pkg/scheduler/actions/backfill/backfill.go#L52) 使用 [`pickUpPendingTasks`](../../pkg/scheduler/actions/backfill/backfill.go#L108) 跳过 Pending 组、无效 Job 和缺队列的 Job。它挑选未被调度门控阻塞的 Pending BestEffort 任务，也会先撤销已 Pipeline 的 BestEffort 任务再重试。沿用队列、作业、任务排序，走预过滤、节点过滤和必要的打分。它没有复用普通 allocate 的 `Overused/Allocatable` 检查，也不走那段 Statement 提交流程。

这里的 `BestEffort` 是 [TaskInfo 根据请求计算的标志](../../pkg/scheduler/api/job_info.go#L175)，不是简单比较 Pod 的 QoS 字符串。[`func (ssn *Session) Allocate(task *api.TaskInfo, nodeInfo *api.NodeInfo) (err error)`](../../pkg/scheduler/framework/session.go#L470) 更新本轮分配，若 JobReady 则对该 Job 的 Allocated 任务逐个 [`dispatch`](../../pkg/scheduler/framework/session.go#L543)，否则撤销本次卷假设。两条分配入口最终都到达 `AddBindTask`。

#### 为什么有的 Pending 任务也能帮同组达到门槛

[`PendingBestEffortTaskNum`](../../pkg/scheduler/api/job_info.go#L805) 只判断 Pending 和 BestEffort，[角色计数](../../pkg/scheduler/api/job_info.go#L901)用 `InitResreq.IsEmpty()`。例如，1 个普通 Task 已试放、1 个 BestEffort Task 仍 Pending，门槛为 2 且角色要求已满足，[`JobReady`](../../pkg/scheduler/plugins/gang/gang.go#L137) 就可能为真。普通成员可以[先提交](../../pkg/scheduler/actions/allocate/allocate.go#L336)，BestEffort 成员仍要等 backfill [过滤和分配](../../pkg/scheduler/actions/backfill/backfill.go#L76)。该计数本身没排除 gated 成员，而 [backfill 挑选 Pending 时会跳过 gated 成员](../../pkg/scheduler/actions/backfill/backfill.go#L128)。

| 同一个动作 | 普通 allocate | backfill |
|---|---|---|
| 如何选下一项 | 每次处理一个 Job 的一次尝试，[Queue 重新入堆](../../pkg/scheduler/actions/allocate/allocate.go#L179)。 | [`func (backfill *Action) pickUpPendingTasks(ssn *framework.Session) []*api.TaskInfo`](../../pkg/scheduler/actions/backfill/backfill.go#L108) 先[逐层弹空堆](../../pkg/scheduler/actions/backfill/backfill.go#L171)，返回扁平切片，执行中不会按刚变化的份额重新建堆。 |
| 哪一步检查失败 | [预处理失败就跳出本次循环](../../pkg/scheduler/actions/allocate/allocate.go#L208)，没有可行节点时[按角色决定是否继续](../../pkg/scheduler/actions/allocate/allocate.go#L234)。 | [预处理失败或没有候选都继续下一个 Task](../../pkg/scheduler/actions/backfill/backfill.go#L67)，过滤入口直接使用 [`ssn.PredicateForAllocateAction`](../../pkg/scheduler/actions/backfill/backfill.go#L58)。 |
| 哪些 Task 进入绑定 | 达标后[只处理本 Statement 记录的操作](../../pkg/scheduler/framework/statement.go#L420)。 | [`ssn.Allocate` 达标时遍历该 Job 当前所有 Allocated](../../pkg/scheduler/framework/session.go#L528)。若仍未达标，该分支只撤销本次卷假设，没有调用 `Statement.Discard`。 |

<a id="binding"></a>

### 4.7 绑定失败后，Task 怎么回到下一轮

[后台消费](../../pkg/scheduler/cache/cache.go#L821)与[分批启动的协程](../../pkg/scheduler/cache/cache.go#L1292)可以和[后续 Action、CloseSession](../../pkg/scheduler/scheduler.go#L117) 甚至下一轮重叠。

| 位置 | 同步边界与错误处理 |
|---|---|
| [`func (sc *SchedulerCache) AddBindTask(taskInfo *schedulingapi.TaskInfo) error`](../../pkg/scheduler/cache/cache.go#L1217) | 同步持缓存锁，重新定位 Job、Task、Node，修改缓存 Task 为 Binding，更新节点占用后写入 `BindFlowChannel`。这能让后续快照看到占用。节点添加失败尝试恢复原状态，必要时重新同步。 |
| [`func (sc *SchedulerCache) processBindTask()`](../../pkg/scheduler/cache/cache.go#L1261) | [后台循环](../../pkg/scheduler/cache/cache.go#L821) 以 20 ms 间隔尝试排空通道，满一批就交给 BindTask，通道排空时剩余部分也提交。[缓冲容量 5000，BATCH_BIND_NUM 默认 1](../../pkg/scheduler/cache/cache.go#L458)。这个参数是每批任务数。 |
| [`func (sc *SchedulerCache) BindTask()`](../../pkg/scheduler/cache/cache.go#L1288) | 复制批次，启动 goroutine。批内逐个 BindVolumes，失败则 RevertVolumes 和 resyncTask，成功者再进入 `sc.Bind`。 |
| [`func (db *DefaultBinder) Bind(kubeClient kubernetes.Interface, tasks []*schedulingapi.TaskInfo) map[schedulingapi.TaskID]string`](../../pkg/scheduler/cache/cache.go#L190) | 循环调用 `Pods(namespace).Bind`，按 TaskID 返回失败信息。[`sc.Bind`](../../pkg/scheduler/cache/cache.go#L918) 对成功项发 Scheduled 事件，失败项更新不可调度信息、撤销卷假设并 [重新同步](../../pkg/scheduler/cache/cache.go#L1151)。 |

[打开可交互的绑定与重同步时序图](volcano-architecture/bind-recovery.html) · [对照调度轮与绑定的时间关系](../../docs/archify/timing.html)

[`Commit`](../../pkg/scheduler/framework/statement.go#L420) 在调度主循环里执行，[`processBindTask` 和 `processResyncTask`](../../pkg/scheduler/cache/cache.go#L816) 是独立的消费者。下面按同一 Pod UID 跟踪，分叉点是任务是否已经进入 `BindFlowChannel`。

```text
Statement.allocate                              statement.go:336
 ├─ AddBindTask                                 cache.go:1217
 │   ├─ 找不到 Job / Task / Node → 返回错误
 │   ├─ 缓存改 Binding → Node.AddTask 再查 Idle
 │   └─ 入通道成功 ────────────────────────────┐
 └─ Session 中 Task 改 Binding                  │
                                               ▼
processBindTask → BindTask 复制批次并启动 goroutine       cache.go:1261
 ├─ BindVolumes 失败 → RevertVolumes → resyncTask
 └─ 只把卷成功的任务交给 SchedulerCache.Bind             cache.go:918
     └─ DefaultBinder.Bind → 每个 Pod 各发一次 Bind      cache.go:190
         ├─ 成功 → Scheduled 事件
         └─ 失败 → taskUnschedulable → RevertVolumes → resyncTask
                                                        ↓
errTasks → processResyncTask → syncTask → GET Pod        event_handlers.go:257
 ├─ 查到 → NewTaskInfo → updateTask → deleteTask + addTask
 ├─ NotFound → 删除缓存中的旧 Task
 └─ 其他读取错误 → 限速后再同步
```

| 失败发生在哪里 | 谁负责处理 | 下一轮能看到什么 |
|---|---|---|
| 卷选取或假设 | [`defaultVolumeBinder.GetPodVolumes`](../../pkg/scheduler/cache/cache.go#L364) 取 PVC 并在目标节点查匹配，[`AllocateVolumes`](../../pkg/scheduler/cache/cache.go#L345) 调用 `AssumePodVolumes`。普通分配会[汇总错误](../../pkg/scheduler/framework/statement.go#L316)，由 [`UnAllocate`](../../pkg/scheduler/actions/allocate/allocate.go#L297) 尝试撤销。 | 这次失败的操作没有加入 `operations`。[`RevertVolumes`](../../pkg/scheduler/cache/cache.go#L354) 在有假设卷信息时撤回假设。 |
| 从 Session 转入长驻缓存 | [`AddBindTask`](../../pkg/scheduler/cache/cache.go#L1217) 持锁重查对象，[Binding 分支再次比较 Idle](../../pkg/scheduler/api/node_info.go#L421)。若节点添加失败，[尝试恢复原状态，恢复失败才 resync](../../pkg/scheduler/cache/cache.go#L1244)。 | 本次没有进通道。[`Commit`](../../pkg/scheduler/framework/statement.go#L432) 只补偿这一项，之前已提交的其他任务独立继续。 |
| 后台绑定卷 | [`BindVolumes`](../../pkg/scheduler/cache/cache.go#L390) 在 `VolumeReady` 为真时直接成功，否则调用 `BindPodVolumes`。失败项[撤销卷假设后进入错误队列](../../pkg/scheduler/cache/cache.go#L1295)。 | 该任务不会出现在送往 Pod Binder 的 [`successfulTasks`](../../pkg/scheduler/cache/cache.go#L1299) 中。 |
| Pod Bind 请求 | [`DefaultBinder.Bind`](../../pkg/scheduler/cache/cache.go#L190) 以 UID 为键收集错误。[`SchedulerCache.Bind`](../../pkg/scheduler/cache/cache.go#L927) 分别发成功事件，或尝试标记 SchedulerError、撤销卷假设并同步失败项。 | 仅凭返回错误不能推断 Pod 仍未绑定。重同步以 [GET 当前对象](../../pkg/scheduler/cache/event_handlers.go#L257)为准，同批成功项没有整体解绑步骤。 |

**为什么要主动 GET？** [`func (sc *SchedulerCache) updatePod(oldPod, newPod *v1.Pod) error`](../../pkg/scheduler/cache/event_handlers.go#L307) 对缓存已处于 [AllocatedStatus](../../pkg/scheduler/api/helpers.go#L74)、而新 Pod 的 `spec.nodeName` 仍为空的更新直接返回。这样可以避免旧事件覆盖 Binding，但一次失败也不能靠这类更新自行恢复。[`resyncTask`](../../pkg/scheduler/cache/cache.go#L1114) 以 `namespace/组名/PodUID` 限速入队，[`processResyncTask`](../../pkg/scheduler/cache/cache.go#L1151) 先从缓存取旧任务。键已失效就 Forget，仍有效则调用 [`func (sc *SchedulerCache) syncTask(oldTask *schedulingapi.TaskInfo) error`](../../pkg/scheduler/cache/event_handlers.go#L257)，按命名空间和 **Pod 名** 读 API。

**读回后怎样重新分配？** [`updateTask`](../../pkg/scheduler/cache/event_handlers.go#L285) 先[移除旧 Job 和 Node 占用](../../pkg/scheduler/cache/event_handlers.go#L324)，再[加入重建的 Task](../../pkg/scheduler/cache/event_handlers.go#L211)。例子中的 Pod 若仍为 Pending、无删除时间且无节点，就[重新归入 Pending](../../pkg/scheduler/api/helpers.go#L43)，等待[下一次快照](../../pkg/scheduler/cache/cache.go#L1381)和[下一轮建堆](../../pkg/scheduler/actions/allocate/allocate.go#L149)。若 Pending 已有节点就归 Bound，Running 则归 Running。错误队列重试的是同步过程，没有直接重放旧节点上的 Bind。

<a id="feedback"></a>

### 4.8 反查 PodGroup 阶段、条件和 Pod 事件

**收尾按会话所见写状态。** [`func CloseSession(ssn *Session)`](../../pkg/scheduler/framework/framework.go#L54) 先遍历 `ssn.plugins` 这个 Go map，**插件关闭顺序没有保证**。[gang.OnSessionClose](../../pkg/scheduler/plugins/gang/gang.go#L162) 跳过零任务组，按 `job.IsReady()` 写 Scheduled 或 Unschedulable 条件，TransitionID 使用本次 UID。这里没有再调用带角色判断的 `ssn.JobReady`。

随后 [`func closeSession(ssn *Session)`](../../pkg/scheduler/framework/session.go#L284) 先执行 [`func (ju *jobUpdater) UpdateAll()`](../../pkg/scheduler/framework/job_updater.go#L63)，以 16 路并行计算每个 jobStatus，并将其与开会话时的 PG 状态比较。只有需要写回时才经 [`UpdateJobStatus`](../../pkg/scheduler/cache/cache.go#L1505) 调用 [`PodGroups(...).Update`](../../pkg/scheduler/cache/cache.go#L300)。即使 PG 无变化，仍可能走事件记录逻辑。等待 Job 更新完成后，汇总队列资源并以 [`Queues().ApplyStatus`](../../pkg/scheduler/cache/cache.go#L323) 更新变化的用量，最后清理本轮引用。收尾不会等待所有 Bind 响应。

| 看到的现象 | 回到哪段代码 | 如何解释 |
|---|---|---|
| PG 条件是 Scheduled，仍有成员没落点 | [`gangPlugin.OnSessionClose`](../../pkg/scheduler/plugins/gang/gang.go#L162) → [`IsReady`](../../pkg/scheduler/api/job_info.go#L1032)，对照 [`JobReady`](../../pkg/scheduler/plugins/gang/gang.go#L137) 与 [`jobStatus`](../../pkg/scheduler/framework/session.go#L304)。 | 条件只看组的总就绪数。普通提交还查角色。phase 又按任务状态计数。三处判定不能互推。 |
| 同一轮两个位置的 `x/y tasks in gang unschedulable` 数字不同 | [gang 写条件](../../pkg/scheduler/plugins/gang/gang.go#L170) 与 [缓存写 PG 事件](../../pkg/scheduler/cache/cache.go#L1451)。 | 分母都是总 Task 数。条件的分子用门槛减去可调度成员数，含撤销前已经试放过的成员。事件的分子直接取 Pending 数。 |
| Pod 仍 Pending，却提示 `can possibly be assigned` | [`Discard`](../../pkg/scheduler/framework/statement.go#L394) → [`GenerateLastTxContext`](../../pkg/scheduler/api/job_info.go#L229) → [`func (ji *JobInfo) TaskSchedulingReason(tid TaskID) (reason, msg, nominatedNodeName string)`](../../pkg/scheduler/api/job_info.go#L752)。 | 优先取上次事务。原为 Allocated 的 Task 可以得到 Schedulable 原因，但写出的 [PodScheduled 仍为 False](../../pkg/scheduler/cache/cache.go#L1025)。原为 Pipelined 且发生过驱逐时才[返回新的提名节点](../../pkg/scheduler/api/job_info.go#L770)。 |
| PG 汇总只显示一个成员的原始错误 | [`func (ji *JobInfo) FitError() string`](../../pkg/scheduler/api/job_info.go#L706) 先按状态与原因汇总，再找 [`JobFitErrors` 或首个有节点错误的 Task](../../pkg/scheduler/api/job_info.go#L735)。 | 排查时还要按 UID 查看 [`NodesFitErrors`](../../pkg/scheduler/api/job_info.go#L776)。汇总中出现的那一个成员不能代表所有失败。 |
| 本轮没产生新的 PG 写请求或 Pod 事件 | [`isPodGroupConditionsUpdated`](../../pkg/scheduler/framework/job_updater.go#L67) 比较时忽略 TransitionID 和 LastTransitionTime 的单独变化。[`updateJob`](../../pkg/scheduler/framework/job_updater.go#L107) 仍调用缓存更新入口。 | [成功或无需更新 PG 时继续记录状态](../../pkg/scheduler/cache/cache.go#L1505)。[跳过 gated Task](../../pkg/scheduler/cache/cache.go#L1487)，其他 Task 在[条件或非空提名节点有变化](../../pkg/scheduler/cache/cache.go#L1039)时才发 FailedScheduling 并调用 [`Pods.UpdateStatus`](../../pkg/scheduler/cache/cache.go#L295)。 |

<a id="example"></a>

## 5. 源码推演 · 3 个副本中至少 2 个才能启动

设命名空间 `ml` 中有 Volcano Job `train`，仅一个 worker 角色，replicas=3，Job 与该角色 minAvailable 均为 2，每个 Pod 请求 2 CPU。队列 `research` 为 Open，入队配额和应得量均足够。暂不考虑其他资源、已有成员、抢占和卷约束。假设集群有 3 台各 4 CPU 的 Ready 节点，当前共用掉 8 CPU，剩余分别为 **2、1、1**。

![每格代表一核，比较空闲分布为 2、1、1 和 2、2、1 时的试放与提交](volcano-architecture/fragments.svg)

| 时点 | 关键变量与分支 | 可观察结果 |
|---|---|---|
| 提交 | [创建 PG](../../pkg/controllers/job/job_controller_actions.go#L753)，`minMember=2`、`minTaskMember[worker]=2`。按[角色数累加](../../pkg/controllers/job/job_controller_util.go#L341)，最低请求为 4 核。 | [控制器先等 PG](../../pkg/controllers/job/job_controller_actions.go#L346)，此时可能没有 Pod。 |
| 会话 A | [全局入队预算](../../pkg/scheduler/plugins/overcommit/overcommit.go#L85)为 `12 × 1.2 − 8 = 6.4` 核，假设没有其他在队预算，[队列也放行](../../pkg/scheduler/plugins/proportion/proportion.go#L353)。 | [PG 改为 Inqueue](../../pkg/scheduler/actions/enqueue/enqueue.go#L95)。[角色有效性检查](../../pkg/scheduler/plugins/gang/gang.go#L61)发现 worker 为 0，分配阶段跳过。 |
| 控制器再同步 | [PG phase 变化](../../pkg/controllers/job/job_controller_handler.go#L467)重新触发 Job 同步，控制器[创建缺失的 3 个 Pod](../../pkg/controllers/job/job_controller_actions.go#L404)。 | 等 [Pod 事件进入缓存](../../pkg/scheduler/cache/event_handlers.go#L375)后，假设下一次快照已看到三个 Pending。 |
| 会话 B | 第一项试放后各节点还剩 **0、1、1** 核。[资源过滤](../../pkg/scheduler/actions/allocate/allocate.go#L345)拒绝第二项。[worker 已试放数 1 小于角色下限 2](../../pkg/scheduler/api/job_info.go#L873)，停止尝试第三项。 | 总数和角色都不够，[Discard](../../pkg/scheduler/actions/allocate/allocate.go#L336) 将空闲恢复为 **2、1、1**。本次提交 **0 个 Task**。 |
| 会话 C | 其他任务释放 1 核，节点变为 **2、2、1**。第二项试放后 [JobReady 为真](../../pkg/scheduler/plugins/gang/gang.go#L137)，[剩余 Task 让 Job 回堆，当前 Statement 先 Commit](../../pkg/scheduler/actions/allocate/allocate.go#L330)。 | 假设[缓存复核通过](../../pkg/scheduler/api/node_info.go#L421)，**2 个 Task** 进入绑定流。第三项再竞争，暂时放不下也不会撤回前两个。 |
| 绑定与反馈 | 假设第一个 Bind 成功、第二个失败。[失败项单独 resync](../../pkg/scheduler/cache/cache.go#L927)，[PG 阶段按本轮所见计算](../../pkg/scheduler/framework/session.go#L318)。 | 可能先看到 PG Running、`status.running=0`。应按 UID 确认 [Bind 结果](../../pkg/scheduler/cache/cache.go#L190)和[读回的 Pod 状态](../../pkg/scheduler/api/helpers.go#L35)。 |

**在会话 B 对照两条报错。** 这时撤销后的三个成员都在 Pending 里，但第一个保留了 Allocated 上下文。因此 [gang 条件](../../pkg/scheduler/plugins/gang/gang.go#L170)的分子是 `2 − 1 = 1`，可显示 `1/3 tasks in gang unschedulable`。若 PG 为 Inqueue，[PG 事件](../../pkg/scheduler/cache/cache.go#L1451)取 Pending 数作分子，可显示 `3/3`。分母都为 3。前者表示距离门槛还差一个，后者反映撤回后有三个仍在等。

### 5.1 用仓库测试对照角色约束

[`TestAllocate` 的测试驱动](../../pkg/scheduler/actions/allocate/allocate_test.go#L225) 只执行 allocate，使用已经 Inqueue 的 PG 和测试指定的插件，验证的是调度器提交的绑定结果。两组输入都有 2 个 master 和 2 个 worker，每个 Pod 需 1 核并受对应的节点标签约束。

| 测试输入 | 总门槛及角色下限 | 节点容量 | 断言与原因 |
|---|---|---|---|
| [允许继续其他角色](../../pkg/scheduler/actions/allocate/allocate_test.go#L98) | 总数 2，master 1、worker 1 | master 节点和 worker 节点各 1 核 | [p0 → n1、p2 → n2](../../pkg/scheduler/actions/allocate/allocate_test.go#L116)。第一个 master 放上后，第二个 master 即使失败，已满足该角色下限，[仍可尝试 worker](../../pkg/scheduler/api/job_info.go#L873)。 |
| [缺必需角色](../../pkg/scheduler/actions/allocate/allocate_test.go#L123) | 总数 2，master 2、worker 0 | master 节点 1 核，worker 节点 2 核 | [0 个绑定](../../pkg/scheduler/actions/allocate/allocate_test.go#L141)。即使 worker 节点更大，也凑不出第二个 master，[角色检查不通过](../../pkg/scheduler/api/job_info.go#L945)。 |

<a id="victims"></a>

### 5.2 如果允许驱逐，preempt 和 reclaim 分别做什么

**先看实际 Action 列表。** [Helm 默认](../../installer/helm/chart/volcano/config/volcano-scheduler.conf#L1) 没有这两个 Action。下文分析在这一版本中另行启用它们时的逻辑。要复现受害者选择，还必须核对 Tier 和各插件开关。[插件注册](../../pkg/scheduler/framework/plugins.go#L38)本身不会发起驱逐。

![同队列跨 Job、同 Job、跨队列三种驱逐路径的提交边界](volcano-architecture/victims.svg)

| 关键问题 | 同队列抢占 · [`func (pmpt *Action) Execute(ssn *framework.Session)`](../../pkg/scheduler/actions/preempt/preempt.go#L53) | 跨队列回收 · [`func (ra *Action) Execute(ssn *framework.Session)`](../../pkg/scheduler/actions/reclaim/reclaim.go#L40) |
|---|---|---|
| 谁可以申请 | [跳过 Pending 组、无效组和缺队列的组](../../pkg/scheduler/actions/preempt/preempt.go#L65)，[JobStarving 时收集非 gated 的 Pending Task](../../pkg/scheduler/actions/preempt/preempt.go#L84)。[PreemptNever 拒绝发起](../../pkg/scheduler/actions/preempt/preempt.go#L338)。 | [前置筛选](../../pkg/scheduler/actions/reclaim/reclaim.go#L53)类似，还检查[申请队列是否 Overused](../../pkg/scheduler/actions/reclaim/reclaim.go#L96)、[PreemptNever 和 Preemptive](../../pkg/scheduler/actions/reclaim/reclaim.go#L117)。proportion 的 [Preemptive 回调](../../pkg/scheduler/plugins/proportion/proportion.go#L321)检查该 Task 能否落在本队列 deserved 内。 |
| 从哪些节点找 | [`preempt`](../../pkg/scheduler/actions/preempt/preempt.go#L225) 经 [PrePredicate、剔除已知不可解节点](../../pkg/scheduler/actions/preempt/preempt.go#L239)、PredicateNodes、PrioritizeNodes 和 SortNodes，逐个尝试。 | [遍历过滤后的节点列表](../../pkg/scheduler/actions/reclaim/reclaim.go#L140)并调用 `PredicateForPreemptAction`，此处没有 preempt 的节点排序步骤。 |
| 哪些 Pod 可成为候选 | 第一段只看[同 Queue 不同 Job](../../pkg/scheduler/actions/preempt/preempt.go#L132)，第二段只看[同 Job](../../pkg/scheduler/actions/preempt/preempt.go#L192)。须为 [Bound 或 Running](../../pkg/scheduler/api/helpers.go#L64) 且允许被抢占。BestEffort 申请者不能抢非 BestEffort。 | 只看[其他 Queue 下、允许被抢占的 Running 任务](../../pkg/scheduler/actions/reclaim/reclaim.go#L151)，还要检查对方 [`func (q *QueueInfo) Reclaimable() bool`](../../pkg/scheduler/api/queue_info.go#L74)。 |
| 何时真的驱逐 | [`Statement.Evict`](../../pkg/scheduler/framework/statement.go#L60) 先记 Releasing 和操作。跨 Job 按[`JobPipelined` 决定 Commit 或 Discard](../../pkg/scheduler/actions/preempt/preempt.go#L157)。同 Job 段[对每个请求创建 Statement 并调用 Commit](../../pkg/scheduler/actions/preempt/preempt.go#L189)，没有这次组判断。 | [`ssn.Evict`](../../pkg/scheduler/actions/reclaim/reclaim.go#L195) 调用 [`func (ssn *Session) Evict(reclaimee *api.TaskInfo, reason string) error`](../../pkg/scheduler/framework/session.go#L566)，先交给缓存。后面未能 Pipeline 时，这里没有 Statement 可以整批撤销。 |
| 新任务何时占用 | 每轮尝试驱逐后检查 [`Allocatable` 与 `FutureIdle`](../../pkg/scheduler/actions/preempt/preempt.go#L294)，够用就[尝试 Pipeline](../../pkg/scheduler/actions/preempt/preempt.go#L318)。 | 以[成功调用 Evict 的资源总和](../../pkg/scheduler/actions/reclaim/reclaim.go#L191)与完整请求比较，满足后才[尝试 `Session.Pipeline`](../../pkg/scheduler/actions/reclaim/reclaim.go#L210)。两条路径都没有直接向新 Pod 发 Bind。 |

核心方法 [`func (pmpt *Action) preempt(ssn *framework.Session, stmt *framework.Statement, preemptor *api.TaskInfo, filter func(*api.TaskInfo) bool, predicateHelper util.PredicateHelper) (bool, error)`](../../pkg/scheduler/actions/preempt/preempt.go#L225) 由两段抢占共用。调用方传入不同的 [filter](../../pkg/scheduler/actions/preempt/preempt.go#L132) 和 [Statement](../../pkg/scheduler/actions/preempt/preempt.go#L191)，决定可选对象和提交粒度。

**三个影响驱逐结果的分支**

1. **为什么分配失败的节点还能参与抢占？** [`func (ssn *Session) PredicateForAllocateAction(task *api.TaskInfo, node *api.NodeInfo) error`](../../pkg/scheduler/framework/session.go#L377) 拒绝普通 Unschedulable。[`PredicateForPreemptAction`](../../pkg/scheduler/framework/session.go#L399) 对包含状态码的 FitError 放过单纯的 Unschedulable，仍拒绝不可解、Error、Skip 或 Wait。[`GetUnschedulableAndUnresolvableNodesForTask`](../../pkg/scheduler/framework/session.go#L348) 返回的是剔除已知不可解节点后的候选。
2. **哪些插件拥有筛选权？** [`JobStarving`](../../pkg/scheduler/framework/session_plugins.go#L372) 要求首个有回调的 Tier 内全部通过。若沿用 [Helm 的 Tier](../../installer/helm/chart/volcano/config/volcano-scheduler.conf#L2)和[默认开关](../../pkg/scheduler/plugins/defaults.go#L24)，[priority](../../pkg/scheduler/plugins/priority/priority.go#L116) 看未满足的总副本数，[gang](../../pkg/scheduler/plugins/gang/gang.go#L154) 看 [Ready 与等待数之和是否小于最小数](../../pkg/scheduler/api/job_info.go#L1040)。[`Preemptable`](../../pkg/scheduler/framework/session_plugins.go#L208) 与 [`Reclaimable`](../../pkg/scheduler/framework/session_plugins.go#L159) 在同层对参与者返回的候选按 UID 求交，层末非 nil 就返回。空候选可结束本层并继续下一层。因而**不能把所有 Tier 的过滤器直接相与**。例如，[priority 抢占规则](../../pkg/scheduler/plugins/priority/priority.go#L86) 比较 Job 或 Task 优先级，[conformance](../../pkg/scheduler/plugins/conformance/conformance.go#L45) 排除系统关键 Pod。Helm 对 gang 和 drf 关闭了 Preemptable，不能假定[gang 的受害者人数保护](../../pkg/scheduler/plugins/gang/gang.go#L83)一定参与抢占，Reclaimable 则有独立开关。
3. **为什么通过受害者检查仍可能无法 Pipeline？** [`func ValidateVictims(preemptor *api.TaskInfo, node *api.NodeInfo, victims []*api.TaskInfo) error`](../../pkg/scheduler/util/scheduler_helper.go#L178) 比较 `FutureIdle + Σvictim.Resreq`，再由 [`BuildVictimsPriorityQueue`](../../pkg/scheduler/framework/session_plugins.go#L813) 排序。假设请求 4 核，FutureIdle 已有 2 核，唯一受害者有 2 核。预检成立，但 [reclaim 后续只比较 reclaimed](../../pkg/scheduler/actions/reclaim/reclaim.go#L210)，`2 < 4`，即使已发起驱逐也不会在这里 Pipeline。这是代码分支推演，未在集群驱逐 Pod。

**追到 API 写点。** preempt 在 [`Statement.Commit`](../../pkg/scheduler/framework/statement.go#L425) 中调用 [`s.evict`](../../pkg/scheduler/framework/statement.go#L99)，reclaim 调用 [`Session.Evict`](../../pkg/scheduler/framework/session.go#L566)。两条路径汇合于 [`func (sc *SchedulerCache) Evict(taskInfo *schedulingapi.TaskInfo, reason string) error`](../../pkg/scheduler/cache/cache.go#L859)。缓存更新为 Releasing 后[异步调用 Evictor](../../pkg/scheduler/cache/cache.go#L893)。默认 [`func (de *defaultEvictor) Evict(p *v1.Pod, reason string) error`](../../pkg/scheduler/cache/cache.go#L227) 设置 PodReady=False，条件无变化时提前返回。若需要更新且 `UpdateStatus` 成功，随后调用 `Pods.Delete`。异步调用返回时资源尚未必可用，后续例如 [Pod 删除事件](../../pkg/scheduler/cache/event_handlers.go#L420) 会沿 [deleteTask](../../pkg/scheduler/cache/event_handlers.go#L324) 去掉[节点占用](../../pkg/scheduler/api/node_info.go#L461)。

<a id="comparison"></a>

## 6. 与 Kubernetes 原生 Scheduling Framework 对照

对照范围固定为 Kubernetes **v1.32.2** 的 [默认插件配置](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/apis/config/v1/default_plugins.go#L34)。下文比较这两个版本的默认行为，不能外推至带第三方协同调度插件或其他版本的集群。

[`func (sched *Scheduler) Run(ctx context.Context)`](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/scheduler.go#L464) 用间隔 0 驱动 [`func (sched *Scheduler) ScheduleOne(ctx context.Context)`](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L65)。一个实例的主循环同步完成单 Pod 调度决策，成功后把绑定周期交给 goroutine。下一次决策可以与前面 Pod 的绑定交叠。

```text
PriorityQueue.Pop → NextPod → 为这个 Pod 创建 CycleState
  schedulingCycle
    schedulePod → UpdateSnapshot → PreFilter → Filter
      ├─ 没有可行节点 → 在可处理的 FitError 路径调用 PostFilter，进入失败处理
      ├─ 仅一台 → 直接选中
      └─ 多台 → PreScore → Score → 可选 NormalizeScore → 加权选主机
    assume → Reserve → Permit
  goroutine 中的 bindingCycle
    WaitOnPermit → PreBind → Bind → PostBind
    绑定失败时执行 Unreserve、ForgetPod，并走失败处理
```

| 维度 | Volcano 默认 Session / Plugin | kube-scheduler v1.32.2 |
|---|---|---|
| 决策对象 | 一轮处理多个队列、作业和任务。Session 管本轮全局视图，Statement 管本次试放。见[Session](../../pkg/scheduler/framework/framework.go#L30) 和 [Statement](../../pkg/scheduler/framework/statement.go#L47)。 | 单次 ScheduleOne 取一个 QueuedPodInfo。框架和插件按 profile 构造并跨周期复用，CycleState 跟随该 Pod 的调度和绑定。 |
| QueueSort | Queue → Job → Task 三层堆，proportion、priority、gang、drf 在不同层比较。Queue 是跨作业资源策略。见[Queue、Job 堆](../../pkg/scheduler/actions/allocate/allocate.go#L106)和 [Task 堆](../../pkg/scheduler/actions/allocate/allocate.go#L148)。 | [PriorityQueue](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/backend/queue/scheduling_queue.go#L147) 管理 activeQ、退避队列和不可调度集合。[QueueSort](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/runtime/framework.go#L687) 只启用一个比较器。默认 [PrioritySort.Less](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/plugins/queuesort/priority_sort.go#L44) 先看 Pod 优先级，同分按入队时间。 |
| 快照 | 每轮在锁下重建作业、队列、节点及任务视图，多个决策共用。见[Snapshot](../../pkg/scheduler/cache/cache.go#L1313)。 | 每次 [schedulePod](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L411) 先调用 [cacheImpl.UpdateSnapshot](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/backend/cache/cache.go#L186)，持锁按 NodeInfo.Generation 增量刷新已有快照。节点增删或相关索引变化时仍可能重建列表。 |
| Filter | 队列额度与组有效性先筛，再走预处理、FutureIdle 及 predicates。兼容层复用一部分原生过滤插件。见[资源谓词](../../pkg/scheduler/actions/allocate/allocate.go#L345)和[节点约束](../../pkg/scheduler/plugins/predicates/predicates.go#L390)。 | PreFilter 准备状态，[并行遍历节点](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L591) 运行 Filter，包括 NodeResourcesFit 等。没有合适节点时可走 PostFilter。 |
| Score | 当前空闲优先于未来空闲，层内叠加 NodeOrder、Reduce、Batch 分数。见[候选分层与选点](../../pkg/scheduler/actions/allocate/allocate.go#L251)。 | [frameworkImpl.RunScorePlugins](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/runtime/framework.go#L1112) 并行逐节点评分，按插件可选归一化，再按 profile 权重合并。两边都可能直接采用唯一候选节点。 |
| 预留与成组 | 在 Session 内试放多名成员，未达门槛且无法 Pipeline 时逆序撤销。`minMember` 可以小于副本数。见[成组条件](../../pkg/scheduler/plugins/gang/gang.go#L137)和[提交分支](../../pkg/scheduler/actions/allocate/allocate.go#L336)。 | [assume](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L946) 把当前 Pod 的占用放入缓存，随后 Reserve 与 [Permit](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/interface.go#L660) 可拒绝或等待。外部插件可在这里协调多 Pod，但要自行维护组成员、超时、唤醒与撤销语义。默认配置不提供 Volcano 的 PG/Queue 门槛。 |
| Bind | Commit 或 dispatch 更新长驻缓存并投递异步通道，DefaultBinder 批内逐 Pod 请求。见[投递](../../pkg/scheduler/cache/cache.go#L1256)和[逐个 Bind](../../pkg/scheduler/cache/cache.go#L190)。 | [bindingCycle](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L266) 经 WaitOnPermit、PreBind，再由 [RunBindPlugins](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/runtime/framework.go#L1286) 按次序寻找处理者，Skip 才继续。默认 [DefaultBinder](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/plugins/defaultbinder/default_binder.go#L51) 为单个 Pod 发 Bind 请求。 |
| 失败重试 | 本轮 fit errors、事件和 PG 条件解释失败，下一轮重新建快照。Bind 失败还会单独 resync。见[调度原因](../../pkg/scheduler/api/job_info.go#L752)和[重同步](../../pkg/scheduler/cache/event_handlers.go#L257)。 | Reserve/Permit 或绑定失败相应执行回滚。失败 Pod 由 [失败处理](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L1023) 和调度队列管理，受退避与相关事件唤醒影响。 |

**用同一个碎片案例比较。** 第 5 节会话 B 中，若让三个带相同资源请求的普通 Pod 分别由原生默认调度器处理，首个 Pod 可以独立拿到 2 CPU，其他 Pod 等待。若训练必须至少两名成员才能做有用工作，首个 Pod 就可能长期占用资源等待同伴。Volcano 在这个例子里撤回首个试占，把该节点留给本轮其他作业。代价是下轮可能重复同一组的选点，资源碎片不消失时，等待时间并无上界保证。

**原生扩展点的精确签名**见 [Kubernetes pkg/scheduler/framework/interface.go](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/interface.go#L464)。这里摘取接口方法，省略各接口嵌入的公共 Plugin 方法。

```go
// QueueSortPlugin
Less(*QueuedPodInfo, *QueuedPodInfo) bool
// FilterPlugin
Filter(ctx context.Context, state *CycleState, pod *v1.Pod, nodeInfo *NodeInfo) *Status
// ScorePlugin
Score(ctx context.Context, state *CycleState, p *v1.Pod, nodeName string) (int64, *Status)
// PermitPlugin
Permit(ctx context.Context, state *CycleState, p *v1.Pod, nodeName string) (*Status, time.Duration)
// BindPlugin
Bind(ctx context.Context, state *CycleState, p *v1.Pod, nodeName string) *Status
```

可从 [`func (sched *Scheduler) schedulePod(ctx context.Context, fwk framework.Framework, state *framework.CycleState, pod *v1.Pod) (result ScheduleResult, err error)`](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L411) 向下走读。Volcano 的 `NodeMap` 与 `PodLister` 提供兼容视图，但具体哪些过滤器、评分项运行以及在何时运行，仍由 Volcano 的插件代码决定。

<a id="performance"></a>

## 7. 吞吐扩展性与验证方法

### 7.1 先估算每轮的成本

将[一轮耗时](../../pkg/scheduler/scheduler.go#L100)近似拆为 `T轮 ≈ T快照 + T视图和插件打开 + ΣT动作 + T关闭`。设轮间等待时间为 P，饱和稳态下可以用 `每轮平均进入绑定流的任务数 / (平均 T轮 + P)` 估计**提交速率**。长期成功吞吐还受卷绑定、API Server、失败比例和控制器供给限制。这个式子不能预测某个集群的实际每秒成功数。

举例，P=1 s，若一轮用 0.6 s，目标为 1,000 个成功 Pod/s，则在无重试、无积压变化的理想条件下，平均每轮至少要送入 1,600 个有效任务，后台也要能持续完成每秒 1,000 次成功绑定。该算例只用来反推必要条件。

| 规模放大时 | Volcano 在哪里花时间 | 原生框架的对照及先看什么 |
|---|---|---|
| 节点与常驻 Pod 增加，待调度量小 | 即便本轮只有少量 Task，也要遍历节点、重建 Node 中的任务和 Job 索引。Job 克隆要等待最慢分支，之后还有 NodeMap 和 PodLister。见[克隆等待](../../pkg/scheduler/cache/cache.go#L1396)和[兼容视图](../../pkg/scheduler/framework/framework.go#L34)。 | 原生按变化节点刷新快照，变化稀疏时可少做复制。先看 Snapshot 持锁时间、分配字节、GC 和事件处理延迟。 |
| 大量 Job 同时到达 | 每轮可摊薄一次快照开销。但克隆 goroutine 数随合格 Job 数增长，多个堆和插件也要重新建账。主调度循环中多个 Action 串行。见[Job 克隆](../../pkg/scheduler/cache/cache.go#L1381)、[插件构造](../../pkg/scheduler/framework/framework.go#L37)和[执行循环](../../pkg/scheduler/scheduler.go#L123)。 | 原生每 Pod 都有调度周期成本，也可让多个绑定周期并发。比较每轮提交量、单 Pod 选点延迟、排队 P99 和每组达标时延。 |
| 约束变强，集群碎片增多 | 更多节点要经过过滤，多个已试放成员可能随一次 Discard 撤回，下轮再次计算。同角色错误复用能减轻部分重复过滤。见[节点搜索](../../pkg/scheduler/util/predicate_helper.go#L56)、[角色跳过](../../pkg/scheduler/api/job_info.go#L826)和[逆序撤销](../../pkg/scheduler/framework/statement.go#L394)。 | 两边都能并行过滤并提前停止。只看被打分的节点数会漏掉已检查但被淘汰的节点。记录检查节点数、可行比例、每成功成员的尝试次数。 |
| 卷、网络或 API Server 变慢 | `BindFlowChannel` 有界。消费端可并发启动多批，通道长度不含已在途的批次。若通道满，持锁发送还会阻塞缓存写入。见[通道容量](../../pkg/scheduler/cache/cache.go#L458)、[持锁投递](../../pkg/scheduler/cache/cache.go#L1217)和[批次协程](../../pkg/scheduler/cache/cache.go#L1288)。 | 原生异步 bindingCycle 也会积压。要同时测在途量、绑定请求延迟、限流、卷耗时及失败重试。单纯增加批大小可能增加批内排队。 |

**10 倍规模下的验证建议。** 若常驻对象放大 10 倍、变化率很低，先检查 `Snapshot` 锁内复制与锁外索引重建。若主要放大的是短任务到达率，则先分辨控制器创建 Pod、选点和绑定哪一段开始积压。若只增加大组的最小成员数，优先看反复试放后撤回的成本。瓶颈随负载而变，无法仅凭架构判定固定吞吐倍数。

### 7.2 调参先看作用范围

| 参数或代码常量 | 本版本取值和作用 |
|---|---|
| 客户端 QPS / Burst | [scheduler](../../cmd/scheduler/app/options/options.go#L40) 为 2000 / 2000，[controller-manager](../../cmd/controller-manager/app/options/options.go#L34) 和 [webhook-manager](../../cmd/webhook-manager/app/options/options.go#L30) 各为 50 / 100。[`func BuildConfig(opt ClientOptions) (*rest.Config, error)`](../../pkg/kube/config.go#L33) 设到客户端配置。它们是客户端限流参数，无法换算成集群的成功 Pod/s。 |
| `--schedule-period` | [默认 1 s](../../cmd/scheduler/app/options/options.go#L34)。调短可降低跨轮空等，也会提高空转时重建快照的频率。 |
| `--node-worker-threads` | [默认 20](../../cmd/scheduler/app/options/options.go#L48)，作用于 [缓存节点同步](../../pkg/scheduler/cache/cache.go#L811)。[过滤](../../pkg/scheduler/util/predicate_helper.go#L101)、[评分 map](../../pkg/scheduler/util/scheduler_helper.go#L96) 和 [Job 收尾](../../pkg/scheduler/framework/job_updater.go#L33) 的 ParallelizeUntil 并行度各为 16，不能通过此参数一起调整。 |
| 可行节点目标 | [`func CalculateNumOfFeasibleNodesToFind(numAllNodes int32) (numNodes int32)`](../../pkg/scheduler/util/scheduler_helper.go#L47) 按[默认参数](../../cmd/scheduler/app/options/options.go#L44)和[基准比例](../../pkg/scheduler/util/scheduler_helper.go#L38)计算，小集群全看，大集群按 N 取 `max(5, 50 − floor(N/125))` 百分比且至少 100 个可行节点。N=1000 时目标 420。若符合约束的节点不足，可能要检查全部节点。 |
| Predicate 缓存 | [Action 的错误缓存](../../pkg/scheduler/actions/allocate/allocate.go#L38) 默认开启，[以 Job/TaskRole 为键](../../pkg/scheduler/util/predicate_helper.go#L109)，无角色时禁用。另有 [`TaskHasFitErrors`](../../pkg/scheduler/api/job_info.go#L826) 按失败角色跳过。与 [predicates 插件自身默认关闭的 cacheEnable](../../pkg/scheduler/plugins/predicates/predicates.go#L156) 是不同机制。 |
| 多副本 | [选主启动路径](../../cmd/scheduler/app/server.go#L88) 在启用选主时由 leader 执行调度。开发清单 [显式关闭选主](../../installer/volcano-development.yaml#L4725)。另有 [`MULTI_SCHEDULER_ENABLE`](../../pkg/scheduler/cache/util.go#L99) 开启的一致性哈希路径，按 [Pod、Node、PG 的责任判断](../../pkg/scheduler/cache/util.go#L36) 分配对象。直接加副本不能推导出线性加速，需要验证组归属、节点占用可见性和跨实例队列公平性。 |

### 7.3 沿写路径核对指标

一个新建 Volcano Job，若 n 个 Pod 全部一次绑定成功，主路径包含[创建 PG](../../pkg/controllers/job/job_controller_actions.go#L762)、[写回入队结果](../../pkg/scheduler/cache/cache.go#L307)、[创建 n 个 Pod](../../pkg/controllers/job/job_controller_actions.go#L461)和[逐个发出 n 次 Bind](../../pkg/scheduler/cache/cache.go#L190)，另有按变化写回的 [PG](../../pkg/scheduler/framework/job_updater.go#L111) 和 [Queue 状态](../../pkg/scheduler/framework/session.go#L228)等。还应分别统计 [Job 状态](../../pkg/controllers/job/job_controller_actions.go#L550)、[事件](../../pkg/scheduler/cache/cache.go#L1451)、[卷绑定](../../pkg/scheduler/cache/cache.go#L390)和[失败重同步](../../pkg/scheduler/cache/event_handlers.go#L257)。这里统计 API 操作，不能直接折算为 etcd 事务量。

| 想核对的现象 | 观测点 | 解读限制 |
|---|---|---|
| 哪一轮慢 | [`volcano_e2e_scheduling_latency_milliseconds`](../../pkg/scheduler/metrics/metrics.go#L38) 和 [`volcano_action_scheduling_latency_milliseconds`](../../pkg/scheduler/metrics/metrics.go#L92) | 前者在 [runOnce 的 defer](../../pkg/scheduler/scheduler.go#L118) 中记录，包含关会话，不含周期间隔，也不保证等完后台绑定。扣除 Action 总时长仍包含视图构造、打开和关闭，不能直接称为 Snapshot 时长。 |
| 哪个插件慢 | [`volcano_plugin_scheduling_latency_milliseconds`](../../pkg/scheduler/metrics/metrics.go#L83) | [计时点](../../pkg/scheduler/framework/framework.go#L44) 围绕 OnSessionOpen/Close。Predicate、Score 的回调耗时在 Action 内，要用 CPU profile 或调用跟踪再拆。 |
| 作业何时达标 | [`volcano_e2e_job_scheduling_latency_milliseconds`](../../pkg/scheduler/metrics/metrics.go#L47) | [试放成功](../../pkg/scheduler/actions/allocate/allocate.go#L305) 与 [Pipeline 成功](../../pkg/scheduler/actions/allocate/allocate.go#L324) 就可能记录，早于 Commit。不能据此计算成组启动成功率。 |
| Pod 何时真正绑定 | [`volcano_task_scheduling_latency_milliseconds`](../../pkg/scheduler/metrics/metrics.go#L101) | [Statement.allocate](../../pkg/scheduler/framework/statement.go#L353) 或 [Session.dispatch](../../pkg/scheduler/framework/session.go#L561) 会记录，[DefaultBinder 成功](../../pkg/scheduler/cache/cache.go#L206) 又会记录。用同一窗口内不同 Pod UID 的首次成功 Bind 或首次观察到 nodeName 的时间核算，并标明采用哪一种。 |

**可复现的对照设计。** 固定节点规格和数量、资源请求、Pod 约束、调度器 CPU/内存、API 限流和镜像预热条件。记录配置与每轮开始时间。用同样的到达序列分别投放独立 Pod、3 取 2 的成组作业和碎片场景。对照时用外部观察器给两组 Pod 标同一个逻辑作业 ID，不把 Volcano 专属 PG 准入强加给原生组。独立统计稳定窗口内的成功 UID/s、创建到绑定的 P50/P99、每个逻辑组第 k 个 Ready 的时延及超时组比例。若要区分控制器成本，再分别从 Job 创建和首个 Pod 创建两个时点起算，保留未达标组，避免只统计幸运样本。

**现场排查顺序**（以有读取权限的集群为例）

```bash
kubectl -n volcano-system get configmap volcano-scheduler-configmap -o yaml
kubectl get queues.scheduling.volcano.sh research -o yaml
kubectl -n ml get podgroups.scheduling.volcano.sh -o yaml
kubectl -n ml get pods -o custom-columns='POD:.metadata.name,SCHEDULER:.spec.schedulerName,GROUP:.metadata.annotations.scheduling\.k8s\.io/group-name,NODE:.spec.nodeName,PHASE:.status.phase'
kubectl -n ml get events --sort-by=.metadata.creationTimestamp
```

1. **没有 PG**，查 [Job 准入](../../pkg/webhooks/admission/jobs/validate/admit_job.go#L225)、[建组](../../pkg/controllers/job/job_controller_actions.go#L724)和[普通 Pod 控制器](../../pkg/controllers/podgroup/pg_controller_handler.go#L274)。
2. **PG 长期 Pending**，先看[生效配置](../../pkg/scheduler/scheduler.go#L130)、[组引用的队列是否进快照](../../pkg/scheduler/cache/cache.go#L1390)，再看[集群预算](../../pkg/scheduler/plugins/overcommit/overcommit.go#L112)和[队列容量](../../pkg/scheduler/plugins/proportion/proportion.go#L327)。
3. **PG 为 Inqueue**，无 Pod 时查 [Job 控制器](../../pkg/controllers/job/job_controller_actions.go#L346)。已有 Pod 时查[角色人数](../../pkg/scheduler/plugins/gang/gang.go#L61)、[调度门控](../../pkg/scheduler/actions/allocate/allocate.go#L151)、[队列应得量](../../pkg/scheduler/plugins/proportion/proportion.go#L301)、[节点过滤](../../pkg/scheduler/actions/allocate/allocate.go#L345)和[成组条件](../../pkg/scheduler/plugins/gang/gang.go#L137)。
4. **PG 为 Running 但未到齐**，按 Pod UID 查 [nodeName](../../pkg/scheduler/api/helpers.go#L43) 和 [Scheduled 事件](../../pkg/scheduler/cache/cache.go#L927)。未绑定查[卷与绑定失败](../../pkg/scheduler/cache/cache.go#L1292)，有节点但未 Ready 再查启动、镜像和应用会合。

<a id="checks"></a>

### 7.4 用现有单测复查关键判断

下表按代码问题选取用例。测试中的插件组合、模拟缓存和预期绑定映射只覆盖各自设置的输入，不能据此判断真实集群内所有 Pod 是否 Ready。

| 想验证的判断 | 建议先打开的输入与断言 |
|---|---|
| 入队与分配能否独立被拒绝 | [`TestEnqueue`](../../pkg/scheduler/actions/enqueue/enqueue_test.go#L22)、[`TestOvercommitPlugin`](../../pkg/scheduler/plugins/overcommit/overcommit_test.go#L18)、[`TestEnqueueAndAllocable` 的三组开关](../../pkg/scheduler/plugins/proportion/proportion_test.go#L325)及[预期绑定数](../../pkg/scheduler/plugins/proportion/proportion_test.go#L367)。 |
| 角色数不足与份额变化 | [`TestAllocate`](../../pkg/scheduler/actions/allocate/allocate_test.go#L98)、[`TestFareShareAllocate`](../../pkg/scheduler/actions/allocate/allocate_test.go#L305) 和 [proportion 的 `TestAllocate`](../../pkg/scheduler/plugins/proportion/proportion_test.go#L446)。 |
| BestEffort 是否进入补调列表 | [`TestPickUpPendingTasks` 的输入](../../pkg/scheduler/actions/backfill/backfill_test.go#L56)和[预期顺序](../../pkg/scheduler/actions/backfill/backfill_test.go#L102)。 |
| 绑定复核和状态解释 | 缓存中 [资源足够](../../pkg/scheduler/cache/cache_test.go#L134)与[资源不足时的回滚断言](../../pkg/scheduler/cache/cache_test.go#L163)、[`TestSchedulerCache_UpdatePod`](../../pkg/scheduler/cache/event_handlers_test.go#L97)、[`TestTaskSchedulingReason` 的状态和报错](../../pkg/scheduler/api/job_info_test.go#L205)。 |
| 可选 Action 是否选择受害者 | [`TestPreempt` 的优先级场景](../../pkg/scheduler/actions/preempt/preempt_test.go#L137)和[`TestReclaim` 的过量占用场景](../../pkg/scheduler/actions/reclaim/reclaim_test.go#L40)。 |

在仓库根目录用符合 [go.mod](../../go.mod#L3) 的 Go 工具链执行。若环境默认交叉编译，单次运行时将 GOOS、GOARCH 设为主机对应值。下面的筛选表达式也会匹配 proportion 和 allocate 两个包中的同名 `TestAllocate`。

```bash
go test -mod=readonly -count=1 -p 3 \
  -run '^(TestAllocate|TestFareShareAllocate|TestEnqueueAndAllocable|TestEnqueue|TestPickUpPendingTasks|TestPreempt|TestReclaim|TestTaskSchedulingReason|TestSchedulerCache_Bind_NodeWith(Sufficient|Insufficient)Resources|TestSchedulerCache_UpdatePod|TestOvercommitPlugin)$' \
  ./pkg/scheduler/actions/{allocate,enqueue,backfill,preempt,reclaim} \
  ./pkg/scheduler/{plugins/proportion,plugins/overcommit,cache,api}
```

本次用 Go 1.24.9、`GOOS=darwin GOARCH=arm64 CGO_ENABLED=0` 复查，9 个包的 13 个顶层测试通过。上面的三副本碎片算例、两次独立 Bind 的结果和跨队列回收的数字例子仍是源码推演。

<a id="sources"></a>

## 8. 调研来源与复查入口

文中的源码位置按 [Volcano f54fa9cbe](https://github.com/volcano-sh/volcano/tree/f54fa9cbeb4f02467cac94f7061b49cea6f93a64) 标注。依赖版本见 [go.mod](../../go.mod#L44)。

**依赖源码**　[Volcano APIs 的 Queue 与 PodGroup 类型](https://github.com/volcano-sh/apis/blob/61bafe877200/pkg/apis/scheduling/v1beta1/types.go#L155) · [分组和队列注解](https://github.com/volcano-sh/apis/blob/61bafe877200/pkg/apis/scheduling/v1beta1/labels.go#L32) · [Kubernetes v1.32.2 调度主流程](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/schedule_one.go#L65) · [框架实现](https://github.com/kubernetes/kubernetes/blob/v1.32.2/pkg/scheduler/framework/runtime/framework.go#L267)。本地相对链接按文首提交标注行号，切换版本后请用函数名复查。
