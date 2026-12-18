# 抢占机制

## 简介

调度器包含 `allocate`、`preempt`、`reclaim`、`backfill` 四种调度动作，同时借助
`conformance`、`drf`、`gang`、`nodeorder` 等插件工作。这些插件
定义调度器做出调度决策时所遵循的策略。

## Preempt 抢占动作

如简介所述，preempt 是 kube-batch 调度器的动作之一。
高优先级任务到来时，如果集群没有空闲资源满足请求，
就需要驱逐部分已有任务，为新任务释放运行所需的资源。

preempt 动作用到多个插件函数，包括以下几类。

1.  TaskOrderFn（Priority 插件）
2.  JobOrderFn（Priority、DRF、Gang 插件）
3.  NodeOrderFn（NodeOrder 插件）
4.  PredicateFn（Predicates 插件）
5.  PreemptableFn（Conformance、Gang、DRF 插件）

### 1. TaskOrderFn
#### 优先级
比较 PodSpec 中设置的 taskPriority，返回两个任务的优先级比较结果。

### 2. JobOrderFn
#### 优先级
比较 Spec 中通过 PriorityClass 设置的 jobPriority，返回两个作业的优先级比较结果。

#### DRF
份额越低，作业优先级越高。

#### Gang
尚未就绪的作业优先级较高。这里的未就绪是指处于 Bound、Binding、Running、Allocated、Succeeded 或 Pipelined 状态的任务总数尚未达到 minAvailable。

### 3. NodeOrderFn
#### NodeOrder 插件
NodeOrderFn 依次应用一组优先级规则，计算特定任务在指定节点上的得分。

### 4. PredicateFn
#### Predicates 插件
PredicateFn 执行一组预选检查，判断能否将任务绑定到指定节点。

### 5. PreemptableFn
判断任务能否被抢占，返回可供抢占的任务集合，以便部署新任务。
#### Conformance 插件
conformance 插件检查任务是否为关键任务，或者是否运行在 kube-system 命名空间中，以便在选择被抢占的任务时排除它们。
#### Gang
该插件检查驱逐某个任务是否影响 kube-batch 的 Gang 调度。具体来说，需要判断驱逐后
该作业仍在运行的任务数是否会低于 Gang 调度要求的 minAvailable。
#### DRF
只有在重新计算双方的资源分配后，抢占方份额仍低于被抢占方份额时，才允许抢占其他任务。
