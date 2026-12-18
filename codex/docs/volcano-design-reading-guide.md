# Volcano 设计文档阅读顺序

**调研调度器方案，先读第 1–8 篇，再对照一次 `runOnce`。** 读完第一轮后，按调研问题选读其余专题。想系统通读时，可以直接沿 1–63 的编号读下去。

建议带着一个例子读完第一轮。一个训练 Job 有 3 个同规格 worker，每个申请 2 核 CPU，作业设置 `minAvailable: 2`，没有额外的角色约束。假设队列开放、作业获准入队，集群只能容纳其中两个 worker。**什么时候才会创建 Pod？哪两个成员可以先提交绑定？第三个在哪里等待？**

| 想回答的问题 | 建议顺序 | 配套图 |
| --- | --- | --- |
| 一个 Job 从提交到绑定经历了什么 | [1–8](#part-1) → [对照源码](#source) → [9–15](#part-2) | [跨进程时序](../../docs/archify/sequence.html) · [建组泳道](../../docs/archify/swimlane.html) |
| 如何比较调度吞吐和多实例方案 | [1–8](#part-1) → [对照源码](#source) → [54–58](#part-8) | [快照并行与锁](../../docs/archify/activity.html) · [跨轮绑定](../../docs/archify/timing.html) |
| 多租户如何公平共享、借用和回收资源 | [1–8](#part-1) → [9–12](#part-2) → [16–24](#part-3) → [25–30](#part-4) | [队列状态](../../docs/archify/queue-state.html) · [插件协作](../../docs/archify/communication.html) |
| 分布式训练、GPU 与拓扑怎样影响放置 | [1–8](#part-1) → [31–38](#part-5) → [39–47](#part-6) → [48–53](#part-7) | [运行时对象](../../docs/archify/object.html) · [分配决策](../../docs/archify/flowchart.html) |
| 如何接入新调度策略 | [1–8](#part-1) → [对照源码](#source) → [59–61](#part-9) | [框架类图](../../docs/archify/class.html) · [组件关系](../../docs/archify/component.html) |

**版本提醒**　这 63 篇包含早期 Kube-Batch 设计、后续提案和已废弃方案。以下源码位置按仓库版本 `f54fa9cbe` 标注。当前 [Helm 随附配置](../../installer/helm/chart/volcano/config/volcano-scheduler.conf#L1) 的 Action 顺序为 `enqueue → allocate → backfill`，未启用 `preempt` 和 `reclaim`。[Go 内置配置](../../pkg/scheduler/util.go#L34) 还少了 `binpack`。部署时要以调度器实际加载的配置为准。

<a id="part-1"></a>

## 1–8　先跟一个 Job 走完调度流程

先回答“谁创建 Pod、何时允许入队、几个成员能一起调度”。第 1 篇只看流程图和队列选择，读完第 8 篇再回来细看。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 1 | [调度执行流程](../../docs/design/execution-flow_zh.md) | 按 Queue → Job → Task → Node 找到每层选择的对象。先看文末配图。 |
| 2 | [Job API](../../docs/design/job-api_zh.md) | 首轮只读“多个 Pod 模板”“状况与阶段”“协同调度”。看懂 `tasks`、`replicas` 和 `minAvailable` 即可。 |
| 3 | [Queue](../../docs/design/queue/queue_zh.md) | 看作业怎样指定队列、不同命名空间的作业如何共享同一队列。 |
| 4 | [PodGroup 状态](../../docs/design/podgroup-status_zh.md) | 把一组 Pod 的阶段、条件与成员计数分开看。对照 Job 自己的生命周期。 |
| 5 | [延迟创建 Pod](../../docs/design/delay-pod-creation_zh.md) | 解释为什么可以先看到 PodGroup，稍后才看到 Pod。重点读“状态”“动作”“Operator 与控制器”。 |
| 6 | [任务级 MinAvailable](../../docs/design/task-minavailable_zh.md) | 用一个 master 和多个 worker 推演总人数达标时，必要角色是否也到齐了。 |
| 7 | [最小可用成员数与最小资源量](../../docs/design/min-avaiable-member-resource_zh.md) | 用主从角色的例子，按作业与任务两级门槛计算 `minResources`，注意区分已打勾的分支与待办项。 |
| 8 | [动态插件配置](../../docs/design/plugin-conf_zh.md) | 认出 `actions`、`tiers`、`plugins` 三个配置项。把示例与仓库实际使用的调度配置并排看。 |

<a id="source"></a>

### 第 8 篇后，沿一次真实调用走读

打开 [runOnce 调用序列图](../../docs/archify/run-once.html) 和 [调度器源码走读](volcano-architecture-notes.md)。先看两条跨进程的因果关系，再按表中顺序追一轮调度。

- **Job 已创建，Pod 还没有出现。** 在 [pkg/controllers/job/job_controller_actions.go](../../pkg/controllers/job/job_controller_actions.go#L290) 的 `func (cc *jobcontroller) syncJob(jobInfo *apis.JobInfo, updateStatus state.UpdateStatusFn) error` 中，找到[判断组阶段的代码](../../pkg/controllers/job/job_controller_actions.go#L353)。控制器等待组阶段非空且不为 `Pending`，才会继续同步任务。
- **作业已入队，成员还没有绑定。** 在 [pkg/scheduler/actions/enqueue/enqueue.go](../../pkg/scheduler/actions/enqueue/enqueue.go#L44) 的 `func (enqueue *Action) Execute(ssn *framework.Session)` 中，找到[写入 Inqueue 的条件](../../pkg/scheduler/actions/enqueue/enqueue.go#L95)。随后还要等任务进入缓存、通过节点过滤和成组判断。

| 关注点 | 源码位置 | 入口签名 |
| --- | --- | --- |
| 调度器读取配置，依次调用动作 | [pkg/scheduler/scheduler.go](../../pkg/scheduler/scheduler.go#L100) | `func (pc *Scheduler) runOnce()` |
| 创建会话，按 Tier 打开插件 | [pkg/scheduler/framework/framework.go](../../pkg/scheduler/framework/framework.go#L30) | `func OpenSession(cache cache.Cache, tiers []conf.Tier, configurations []conf.Configuration) *Session` |
| 查看缓存持锁和并行复制的范围 | [pkg/scheduler/cache/cache.go](../../pkg/scheduler/cache/cache.go#L1313) | `func (sc *SchedulerCache) Snapshot() *schedulingapi.ClusterInfo` |
| 找到成组检查的注册位置 | [pkg/scheduler/plugins/gang/gang.go](../../pkg/scheduler/plugins/gang/gang.go#L51) | `func (gp *gangPlugin) OnSessionOpen(ssn *framework.Session)` |
| 追踪分配动作和[提交分支](../../pkg/scheduler/actions/allocate/allocate.go#L336) | [pkg/scheduler/actions/allocate/allocate.go](../../pkg/scheduler/actions/allocate/allocate.go#L55) | `func (alloc *Action) Execute(ssn *framework.Session)` |
| 提交试分配记录 | [pkg/scheduler/framework/statement.go](../../pkg/scheduler/framework/statement.go#L420) | `func (s *Statement) Commit()` |
| 将单个分配项交给后台绑定 | [pkg/scheduler/cache/cache.go](../../pkg/scheduler/cache/cache.go#L1217) | `func (sc *SchedulerCache) AddBindTask(taskInfo *schedulingapi.TaskInfo) error` |
| 收尾时重新计算组阶段 | [pkg/scheduler/framework/session.go](../../pkg/scheduler/framework/session.go#L304) | `func jobStatus(ssn *Session, jobInfo *api.JobInfo) scheduling.PodGroupStatus` |

**回到开头的例子。** 控制器观察到组进入 `Inqueue` 后可以创建任务 Pod。假设没有其他约束，先通过选点的两个 worker 满足最小成员数时，调度器就能提交这两条记录。余下的 worker 仍为 `Pending`，作业会被放回堆中继续竞争资源。后台按 Pod 绑定，两个成员仍可能分别成功或失败。可用[对象图](../../docs/archify/object.html)和[绑定失败恢复图](../../docs/archify/dfd.html)检查自己的理解。

<a id="part-2"></a>

## 9–15　定位作业停在哪一步

先查队列状态和建组路径，再看调度门控、配额、条件与事件。最后核对聚合统计。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 9 | [队列状态管理](../../docs/design/queue/queue-state-management_zh.md) | 队列在 Open、Closing、Closed 之间怎样变化？关联的组何时允许队列关闭？ |
| 10 | [普通 Pod 的 PodGroup 所有者引用](../../docs/design/Enhance-Generate-PodGroup-OwnerReferences-for-Normal-Pod_zh.md) | 比较独立 Pod、Deployment 等工作负载的归属和清理路径。 |
| 11 | [Pod 调度就绪控制](../../docs/design/pod-scheduling-readiness_zh.md) | 检查 `schedulingGates` 是否仍存在。Pod 已创建时，它可能还没进入节点选择。 |
| 12 | [ResourceQuota 插件](../../docs/design/resourcequota-plugin_zh.md) | 命名空间配额不足时，提案为何希望提前阻止 PodGroup 入队？ |
| 13 | [PodGroup 状况与原因](../../docs/design/podgroup-condition-reason_zh.md) | 区分尚未入队和已尝试调度但未找到可用资源。 |
| 14 | [调度原因](../../docs/design/scheduling-reason_zh.md) | 精读 6 个任务中只有 3 个能找到节点的例子，辨认哪个任务卡住了整组。 |
| 15 | [PodGroup 统计](../../docs/design/podgroup-statistics_zh.md) | 对照队列用量、各阶段组数和指标，分析多个组件更新 Queue 状态时的写入冲突。 |

<a id="part-3"></a>

## 16–24　理解资源怎样在队列和作业间分配

带着两个团队共用 CPU、GPU 的例子读。先弄清比较单位，再分别看公平性、保障量和上限。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 16 | [资源比较](../../docs/design/resource-comparison_zh.md) | 用 CPU 充足、GPU 不足的反例，检查多维资源比较的边界条件。 |
| 17 | [主导资源公平性 DRF](../../docs/design/drf_zh.md) | 计算各作业占集群 CPU、内存、GPU 的份额，取最大值后比较。 |
| 18 | [命名空间间的公平共享](../../docs/design/fairshare_zh.md) | 同一队列中两个命名空间的负载差异很大时，权重如何起作用？留意译注中的算例。 |
| 19 | [队列优先级](../../docs/design/queue-priority_zh.md) | 显式优先级如何影响队列排序和资源回收？ |
| 20 | [层级主导资源公平性 HDRF](../../docs/design/hdrf_zh.md) | 把扁平的多资源比较推广到有父子关系的队列树。 |
| 21 | [队列资源预留方案](../../docs/design/queue-resource-reservation-design_zh.md) | 关注按固定数量或百分比预留的设想，以及怎样选择要锁定的节点。 |
| 22 | [队列资源保障方案](../../docs/design/queue-guarantee-resource-reservation-design_zh.md) | 对照上一篇，核对 `guarantee.resource` 按固定数量保障的范围和限制。 |
| 23 | [容量调度](../../docs/design/capacity-scheduling_zh.md) | 按资源类型比较 `deserved`、`guarantee` 与 `capability`。重点看两种 GPU 需要不同共享比例的例子。 |
| 24 | [capacity 插件中的层级队列](../../docs/design/hierarchical-queue-on-capacity-plugin_zh.md) | 沿父子队列检查额度约束、借入和借出。与第 20 篇的 HDRF 比较。 |

<a id="part-4"></a>

## 25–30　资源紧张时如何抢占、回收与重调度

先分清资源要从谁手里拿，再看哪些任务应被保护。这里的动作需要结合实际配置判断是否启用。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 25 | [Preempt 抢占](../../docs/design/preempt-action_zh.md) | 从同一队列内的高优先级任务出发，找抢占候选和过滤条件。 |
| 26 | [Reclaim 资源回收](../../docs/design/reclaim-action_zh.md) | 看新队列加入后，如何从超出应得份额的其他队列回收资源。 |
| 27 | [Reclaim 执行流程](../../docs/design/reclaim-design_zh.md) | 回到算法步骤，跟踪队列、待满足的任务、被选中的节点与驱逐对象。 |
| 28 | [Pod 干扰预算 PDB 插件](../../docs/design/pdb-plugin_zh.md) | 已有可驱逐候选时，预算还允许中断多少个副本？ |
| 29 | [SLA 插件](../../docs/design/sla-plugin_zh.md) | 等待时间超过上限后，提案如何通过入队、流水线和排序回调帮助长期等待的作业？ |
| 30 | [重调度](../../docs/design/rescheduling_zh.md) | 已运行的任务为什么还要重新布局？关注策略、过滤器以及避免无效迁移的限制。 |

<a id="part-5"></a>

## 31–38　理解训练作业的执行与编排

从一个 Job 内的任务顺序读到多个 Job 的依赖。做调度器内核调研时，这组可在需要理解控制器行为时再读。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 31 | [作业内任务优先级](../../docs/design/task-order_zh.md) | 同一作业的多个任务都可调度时，比较优先级、创建时间和 UID。 |
| 32 | [作业内任务启动顺序](../../docs/design/task-launch-order-within-job_zh.md) | 比较“优先选谁”和“谁必须先就绪”。用 MPI 示例核对 `dependsOn` 方向。 |
| 33 | [最小成功任务数 MinSuccess](../../docs/design/minsuccess_zh.md) | 存在常驻服务任务时，如何判断作业已完成？与启动时的 `minAvailable` 对照。 |
| 34 | [Job 扩缩容](../../docs/design/job-scale-up-down_zh.md) | 副本数变化会怎样影响组约束、现有 Pod 和新建 Pod？ |
| 35 | [弹性调度](../../docs/design/elastic-scheduler_zh.md) | 给出最小和最大规模后，资源增减如何影响作业能获得的副本数？ |
| 36 | [分布式框架插件](../../docs/design/distributed-framework-plugins_zh.md) | 看 MPI、PyTorch 等框架需要的角色、环境变量和通信信息怎样注入 Job。 |
| 37 | [JobFlow 与 JobTemplate](../../docs/design/jobflow/README_zh.md) | 画出多个 Job 的依赖关系，比较作业间依赖与第 32 篇的作业内依赖。 |
| 38 | [vcctl 命令行增强](../../docs/design/command-line-enhancement_zh.md) | 按 Job、Queue、JobFlow 回查管理入口，实际参数以当前二进制帮助为准。 |

<a id="part-6"></a>

## 39–47　从候选节点到具体放置

先缩小节点范围，再理解可行性和评分。随后按任务间、跨节点、节点内三个尺度读拓扑。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 39 | [节点优先级](../../docs/design/node-priority_zh.md) | 用早期 Kube-Batch 的示例理解，多个节点都可行时怎样比较得分。 |
| 40 | [节点选择器](../../docs/design/node-selector_zh.md) | 一个调度器负责集群中哪些节点？读完再看第 57 篇的多实例部署。 |
| 41 | [节点组](../../docs/design/node-group_zh.md) | 队列与一组节点之间的亲和性、反亲和性会怎样影响可选范围？ |
| 42 | [比例约束 proportional](../../docs/design/proportional_zh.md) | GPU 空闲时要为它配套保留多少 CPU 和内存？区别于按队列权重分配份额的 `proportion`。 |
| 43 | [任务拓扑插件](../../docs/design/task-topology-plugin_zh.md) | 用 PS 与 worker 的流量关系推演谁应该放得更近。 |
| 44 | [网络拓扑感知调度](../../docs/design/Network%20Topology%20Aware%20Scheduling_zh.md) | 先看训练场景和拓扑层级，再看怎样为一组任务选网络位置。 |
| 45 | [NUMA 感知](../../docs/design/numa-aware_zh.md) | 已选定机器后，CPU、内存和设备跨 NUMA 节点有什么代价？ |
| 46 | [CPU 精细化调控](../../docs/design/cpu-careful-regulation_zh.md) | 结合 CPU 集合和绑核方案，理解调度决策与实际资源分配的分工。 |
| 47 | [独占卷](../../docs/design/dedicated-volume_zh.md) | 同一个任务的多个副本为何需要独立存储？关注 `VolumeClaimTemplates` 的提案。 |

<a id="part-7"></a>

## 48–53　异构设备与在线离线混部

研究 GPU 共享时读前 3 篇。研究集群利用率和混部时读后 3 篇。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 48 | [设备共享](../../docs/design/device-sharing_zh.md) | 用 `Devices` 接口追踪一种新设备共享策略需要提供哪些能力。 |
| 49 | [节点锁](../../docs/design/node-lock_zh.md) | 调度器和设备插件之间如何关联一次设备申请与对应的 Pod？锁的粒度是什么？ |
| 50 | [GPU MPS 与 MIG 动态切分](../../docs/design/dynamic-mig_zh.md) | 比较共享与硬件切分，重点看实例规格、创建时机和资源碎片。 |
| 51 | [基于实际使用率的调度](../../docs/design/usage-based-scheduling_zh.md) | 比较资源请求量和实测负载，跟踪指标采集、缓存与调度策略之间的关系。 |
| 52 | [在线离线混部概览](../../docs/design/colocation/Overview_zh.md) | 先看架构和 QoS 模型，理清节点侧 Agent 的职责。部署教程按需阅读。 |
| 53 | [时分复用 TDM 插件](../../docs/design/tdm-plugin_zh.md) | 用 Kubernetes 与 YARN 按时段共用节点的例子，理解可用时间窗口。 |

<a id="part-8"></a>

## 54–58　研究吞吐和多调度器部署

做方案选型时，读完第 8 篇就可以跳到这里。先找单轮耗时和排队证据，再比较实例如何划分资源。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 54 | [调度器监控](../../docs/design/metrics_zh.md) | 把指标分为单轮耗时、Action 耗时、排队和运行情况。指标名需与当前实现核对。 |
| 55 | [动态配置](../../docs/design/dynamic-conf_zh.md) | 重点看如何在保留现场时调整 klog 日志级别。调度动作和插件配置见第 8 篇。 |
| 56 | [多调度器协作](../../docs/design/multi-scheduler_zh.md) | 不同调度器并存时，哪些 Pod 归谁处理？如何减少资源冲突？ |
| 57 | [部署多个 Volcano 调度器](../../docs/design/multi-volcano-schedulers_zh.md) | 看调度器名称、节点标签和 selector 怎样构成显式分区。 |
| 58 | [无选择器的多 Volcano 调度器部署](../../docs/design/deploy-multi-volcano-schedulers-without-using-selector_zh.md) | 比较 StatefulSet 加哈希分配与显式分区。评审时追问分片倾斜、扩缩容和跨分片大作业。 |

<a id="part-9"></a>

## 59–63　扩展机制、版本维护与历史方案

需要二次开发时，先确定扩展发生在进程内、HTTP 服务还是资源事件层。最后两篇作为维护和历史资料查阅。

| 顺序 | 中文设计文档 | 重点看什么 |
| --- | --- | --- |
| 59 | [自定义插件](../../docs/design/custom-plugin_zh.md) | 看 `.so` 的构建、加载和运行环境要求。 |
| 60 | [Volcano 框架扩展器](../../docs/design/extender_zh.md) | HTTP 扩展器能接管哪些调度决策？与进程内插件比较超时、故障和调用成本。 |
| 61 | [事件处理器框架](../../docs/design/event-handler-framework_zh.md) | 看替换资源管理器的提案，区分 SharedIndexInformer 事件与 Session 内插件回调。 |
| 62 | [适配 Kubernetes 升级的待办事项](../../docs/design/adapt-k8s-todo_zh.md) | 升级依赖时回查 API、客户端和调度相关的兼容工作。 |
| 63 | [目标作业资源预留（已废弃）](../../docs/design/job-resource-reservation-design_zh.md) | 原文明示 `Reservation` 插件已删除。仅作历史对照，队列级资源保障请读第 21、22 篇。 |
