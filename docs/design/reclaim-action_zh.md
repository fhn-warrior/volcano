# 资源回收

## 简介

kube-batch 包含 allocate、preempt、reclaim 和 backfill 四个动作，并通过 conformance、drf、gang、nodeorder 等插件确定调度决策所遵循的策略。

## Reclaim 回收动作

Reclaim 是 kube-batch 调度器的一种动作。创建新队列后，
如果该队列收到新作业，但集群中资源耗尽或余量不足，同时
原有队列的应得份额已经发生变化，就会用到 Reclaim。

新建队列后，系统按各队列的权重比例重新划分资源。
假设已有两个队列，它们占用了集群全部资源。在创建第三个队列后，
因为第三个队列也应获得资源，原先两个队列的应得份额都会减少。
在第三个队列收到新作业或任务之前，旧队列中的作业和任务不会被驱逐。新任务到来后，
需要从原先两个队列回收资源给第三个队列，即驱逐部分任务或作业，
让第三个队列可以创建新作业。

Reclaim 的基本做法是驱逐其他队列的任务，让当前队列能够充分利用其应得份额
来创建任务。

Reclaim 动作会调用多个插件函数，包括以下几类。

1.  TaskOrderFn（Priority 插件）
2.  JobOrderFn（Priority、DRF、Gang 插件）
3.  NodeOrderFn（NodeOrder 插件）
4.  PredicateFn（Predicates 插件）
5.  ReclaimableFn（Conformance、Gang、Proportion 插件）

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

### 5. ReclaimableFn
检查任务是否可以驱逐，返回可驱逐的候选任务集合，以便在新队列中创建任务。
#### Conformance 插件
conformance 插件检查任务是否为关键任务，或者是否运行在 kube-system 命名空间中，以便在选择被抢占的任务时排除它们。
#### Gang
该插件检查驱逐某个任务是否影响 kube-batch 的 Gang 调度。具体来说，需要判断驱逐后
该作业仍在运行的任务数是否会低于 Gang 调度要求的 minAvailable。
#### Proportion 插件
它检查驱逐某个任务后，该任务所属队列的已分配资源是否会低于其应得份额。原文称，若是，就将该任务
加入可驱逐的候选集合，以便回收资源。
