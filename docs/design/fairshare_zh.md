# 命名空间之间的公平共享

[@lminzhw](http://github.com/lminzhw); May 8, 2019

## 设计动机

`Queue` 是 [kube-batch](http://github.com/kubernetes-sigs/kube-batch) 为用户之间共享资源引入的概念。

但调度时，同一 `Queue` 中的用户没有区别。例如，某个 `Queue` 只拥有少量资源，UserA 有 10 个 Pod，UserB 有 1000 个 Pod。此时 UserA 的 Pod 绑定到节点的机会更少。

因此，需要更细粒度的策略来平衡同一个 `Queue` 中不同用户的资源使用。

考虑到 Kubernetes 的多用户模型，我们通过命名空间区分用户。每个命名空间都有自己的权重，用来控制资源用量。

## 功能规格

权重具有以下特征。
> 1. 在 `Queue` 层级生效
> 2. 类型为 `integer`（整数），默认为 1
> 3. 记录在命名空间的 `quota` 中
> 4. 数值越高，均衡后获得的资源越多

### 权重存储位置

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  namespace: default
spec:
  hard:
    limits.memory: 2Gi
    volcano.sh/namespace.weight: 1  <- this field represent the weight of this namespace
```

若同一命名空间中的多个 `ResourceQuota` 都设置了权重，则取其中的最大值作为命名空间权重。

权重必须为正数。无效值按默认值 1 处理。

### 调度框架

在 SchedulerCache 中增加两个字段。

```go
type NamespaceInfo struct {
    Weight int
}

type SchedulerCache struct {
    ...
    quotaInformer    infov1.ResourceQuotaInformer
    ...
    NamespaceInfo  map[string]*kbapi.NamespaceInfo
    ...
}
```

调度器监听 `ResourceQuota` 的生命周期，通过 `quotaInformer` 将最新信息写入 `NamespaceInfo`。

在 `openSession` 函数中，将 `NamespaceInfo` 通过 `cache.Snapshot` 传入 `Session`。为此，在 `Session` 和 `ClusterInfo` 结构体中增加字段。

```go
type Session struct {
    ...
    NamespaceInfo  map[string]*kbapi.NamespaceInfo
    ...
}
type ClusterInfo struct {
    ...
    NamespaceInfo  map[string]*kbapi.NamespaceInfo
    ...
}
```

### Allocate 分配动作

#### 调度循环

`allocate` 动作逐个调度 `Queue` 中的作业。

每轮调度开始时，从 `Queue` 选取优先级最高的作业。持续调度它的任务，直到作业就绪（达到 minMember），再进入下一轮。

作业优先级由插件注册的 `JobOrder` 函数决定，例如 Gang 按作业就绪情况排序，Priority 按优先级排序，DRF 按份额排序。

#### JobOrder

命名空间权重 `should not`（不应）通过 JobOrder 函数实现，因为调度一个作业会改变其他作业的优先级。

> e.g.
>
> 例如，ns1 中有 job1、job2，ns2 中有 job3、job4。初始顺序是 job1 → job2 → job3 → job4。
>
> 调度 job1 后，正确顺序应变为 job3 → job4 → job2。但在现有优先队列中，没有机会更新 job2 的优先级。

#### 命名空间排序

为支持命名空间权重，引入名为 `NamespaceOrder` 的排序函数，挂载在 `Session` 中。

```go
type Session struct {
    ...
    NamespaceOrderFns map[string]api.CompareFn
    ...
}
```

allocate 的调度循环需要按如下方式调整。

每轮先调用 `NamespaceOrderFn` 选出优先级最高的命名空间，再在其中使用 `JobOrderFn` 选出优先级最高的作业。

调度作业后，将命名空间和作业重新压入优先队列，刷新优先级。新分配的资源可能让该命名空间的优先级下降，同一命名空间中的其他作业也会推迟调度。

每轮都优先向优先级最高（资源用量较低）的命名空间分配资源，可逐步实现均衡。

### DRF 插件

DRF 插件利用抢占和作业排序平衡各作业的资源占用。插件中的 `share` 表示资源使用份额，`share` 越高，作业当前占用的资源越多。

#### 比较命名空间

要将命名空间权重引入 DRF，首先需要定义如何比较带权重的命名空间。

设命名空间 n1 和 n2 的权重分别为 w1 和 w2，计算各自的资源 `share`，记为 u1 和 u2。若 u1 / w1 < u2 / w2，就认为 n1 的加权资源用量小于 n2。

`e.g.` 原文示例给出 ns1 权重 w1=2、使用 6 核 CPU，ns2 权重 w2=1、使用 2 核 CPU，并以 6 / 3 < 3 / 1 说明 ns1 的加权用量较低。**译注**　算式与给定参数不一致。按给定参数计算，6 / 2 > 2 / 1。

#### 命名空间排序

按上述策略注册 `NamespaceOrder` 函数。

#### 抢占

> 当前 `preempt` 动作处于禁用状态，这部分留待后续实现。

目前 `preemption` 函数中的策略只比较作业之间的资源份额。

引入命名空间权重后，应先比较抢占双方所在的命名空间。资源用量较低的命名空间中的作业可以抢占其他作业。命名空间资源用量相同时，再比较作业份额。

### 功能交互

#### Preempt 抢占动作

Preempt 通过一组策略选择被抢占的任务，并最终驱逐它们。

插件注册一组名为 `Preemptable` 的函数来选择候选任务。例如，Gang 保护作业的就绪条件，Conformance 保护特殊 Pod，DRF 平衡作业份额。

各插件分别选出候选任务，取交集得到最终集合。因此，DRF 的选择不会违反其他插件的约束。

### 局限

1. 抢占可能终止一些正在运行的 Pod。

### 示例

- 集群共有 __16 核 CPU__，队列和命名空间均使用默认权重。

    | 队列 | 命名空间 | 请求量 | 队列分配量 | 命名空间分配量 |
    | ----- | --------- | --------- | -------------- | ------------------ |
    | q1    | ns1       | 5 核 CPU     | 8 核 CPU          | 4 核 CPU              |
    |       | ns2       | 10 核 CPU    |                | 4 核 CPU              |
    | q2    | ns3       | 10 核 CPU    | 8 核 CPU          | 6 核 CPU              |
    |       | ns4       | 2 核 CPU     |                | 2 核 CPU              |

- 集群共有 __16 核 CPU__。q1 和 q2 的权重分别为 1 和 3。ns1、ns2、ns3、ns4 的权重依次为 3、1、2、6。

    | 队列 | 命名空间 | 请求量 | 队列分配量 | 命名空间分配量 |
    | ----- | --------- | --------- | -------------- | ------------------ |
    | q1 w1 | ns1 w3    | 5 核 CPU     | 4 核 CPU          | 3 核 CPU              |
    |       | ns2 w1    | 10 核 CPU    |                | 1 核 CPU              |
    | q2 w3 | ns3 w2    | 10 核 CPU    | 12 核 CPU         | 10 核 CPU             |
    |       | ns4 w6    | 2 核 CPU     |                | 2 核 CPU              |

- 集群共有 __16 核 CPU__。q1 和 q2 的权重分别为 1 和 3，ns1 和 ns2 的权重分别为 2 和 6。

    | 队列 | 命名空间 | 请求量 | 队列分配量 | 命名空间分配量 |
    | ----- | --------- | --------- | -------------- | ------------------ |
    | q1 w1 | ns1 w2    |           | 4 核 CPU          |                    |
    | q2 w3 | ns1 w2    | 5 核 CPU     | 12 核 CPU         | 3 核 CPU              |
    |       | ns2 w6    | 20 核 CPU    |                | 9 核 CPU              |
