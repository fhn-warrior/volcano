# Queue

[@k82cn](http://github.com/k82cn); April 17, 2019

## 设计动机

`Queue` 最早作为 [kube-batch](http://github.com/kubernetes-sigs/kube-batch) 的内部功能引入，当时所有作业都提交到名为 `default` 的同一个队列。随着越来越多的用户希望通过队列共享资源，本提案介绍实现共享所需的队列核心功能。

## 功能规格

队列是集群级资源，因此来自不同命名空间的用户可以在同一个 `Queue` 中共享资源。下面定义队列的 API。

### API

```go
type Queue struct {
    metav1.TypeMeta `json:",inline"`

    metav1.ObjectMeta `json:"metadata,omitempty" protobuf:"bytes,1,opt,name=metadata"`

    // Specification of the desired behavior of a queue
    // +optional
    Spec QueueSpec `json:"spec,omitempty" protobuf:"bytes,2,opt,name=spec"`

    // Current status of Queue
    // +optional
    Status QueueStatus `json:"status,omitempty" protobuf:"bytes,3,opt,name=status"`
}

type QueueSpec struct {
    // The weight of queue to share the resources with each other.
    Weight int32 `json:"weight,omitempty" protobuf:"bytes,1,opt,name=weight"`
}

type QueueStatus struct {
    // The number of job in Unknown status
    Unknown int32 `json:"running,omitempty" protobuf:"bytes,1,opt,name=running"`
    // The number of job in Running status
    Running int32 `json:"running,omitempty" protobuf:"bytes,2,opt,name=running"`
    // The number of job in Pending status
    Pending int32 `json:"pending,omitempty" protobuf:"bytes,3,opt,name=pending"`
    // The number of job in Completed status
    Completed int32 `json:"completed,omitempty" protobuf:"bytes,4,opt,name=completed"`
    // The number of job in Failed status
    Failed int32 `json:"failed,omitempty" protobuf:"bytes,5,opt,name=failed"`
    // The number of job in Aborted status
    Aborted int32 `json:"aborted,omitempty" protobuf:"bytes,6,opt,name=aborted"`
}
```

### 队列控制器（QueueController）

`QueueController` 负责管理队列的生命周期。

1. 监听 `PodGroup` 和 `Job` 以更新状态。
2. 如果删除了 `Queue`，还会删除队列中所有相关的 `PodGroup` 和 `Job`。

### 准入控制器

创建 `PodGroup` 或 `Job` 时，准入控制器会检查所指定的队列。

1. 若队列不存在，则拒绝创建。
2. 若队列正在释放，也会拒绝创建。

### 功能交互

#### 自定义 Job 与 PodGroup

如果 `PodGroup` 由自定义控制器创建，`QueueController` 会将这些 `PodGroup` 计入 `Unknown` 状态，因为 `PodGroup` 只描述调度规约，不包含自定义作业的状态。

#### 命令行

为方便运维人员使用，命令行增加以下三个子命令。

__create__ 创建

`create` 命令用于创建带权重的队列。例如，以下命令创建名为 `myqueue`、权重为 10 的队列。

```shell
$ vcctl queue create --name myqueue --weight 10
```

__view__ 查看

`view` 命令用于展示队列的详细信息，例如创建时间。以下命令展示队列 `myqueue` 的详情。

```shell
$ vcctl queue view myqueue
```

__list__ 列表

`list` 命令列出当前用户可用的全部队列。

```shell
$ vcctl queue list
Name      Weight  Total  Pending  Running ...
myqueue   10      10     5        5
```

#### 调度器

* Proportion 插件

  Proportion 插件让多个 `Queue` 按权重共享资源。队列的应得资源量为 `(weight/total-weight) * total-resource`。按本方案，分配时不会超过该队列的应得资源量。

* Reclaim 回收动作

  `reclaim` 动作遍历所有队列，根据 `ReclaimableFn` 的返回值从其他队列回收资源，时间复杂度为 `O(n^2)`。在 `ReclaimableFn` 中，`proportion` 和 `gang` 共同生效。前者 `proportion` 确保被回收队列在回收后不会低于应得份额，后者 `gang` 保证当作业的 `minAvailable` > 1 时不回收该作业。

* Backfill 回填动作

  `allocate` 动作为各队列分配资源时，可能出现[问题 kube-batch#492](<https://github.com/kubernetes-sigs/kube-batch/issues/492>) 中描述的闲置现象。受 `proportion` 插件限制，两个队列各有一个待调度作业，但各自的应得资源均不足以运行本队列的作业。此时 `backfill` 动作会暂时忽略队列的应得份额，尽可能利用空闲资源。不过这可能阻塞随后到达的小作业，计划在另一个项目中通过为每个队列预留资源来解决。
