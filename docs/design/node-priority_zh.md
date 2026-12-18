## Kube-Batch 中的节点优先级

此功能允许 `kube-batch` 按节点优先级调度工作负载，优先选择高分节点。节点优先级由 `ImageLocality`、`Most/Least Requested Nodes` 等多项因素共同决定。
下图展示节点优先级函数的基本流程。

![Node Priority Flow](./images/Node-Priority.png)

在当时的 kube-batch 中，`Session` 每秒开启一次。队列中的工作负载经过 `Predicate` 选出适合调度的节点集合，再由 `Allocate` 将 Pod 分配到节点。必要时继续执行 `Preempt`。

可在现有的 `Allocate` 与 `Preempt` 流程中引入节点优先级。得到可运行工作负载的候选节点集合后，通过 `Prioritize` 函数执行以下操作。

 - 针对 `Predicate` 返回的所有候选节点，使用 goroutine 并行执行各优先级函数。
 - 根据 `Priority Rule` 对工作负载调度要求的满足程度为节点打分。
 - 等所有 `PriorityFn` 返回分数后，汇总各项分数，找出总分最高的节点。
 - 将上一步选出的节点交给 `AllocateFn`，把工作负载绑定到该节点。

Kubernetes 默认调度器已有多种 `PriorityFn`。后续计划根据各函数对批处理调度的重要程度，在 kube-batch 各版本中逐步实现。

