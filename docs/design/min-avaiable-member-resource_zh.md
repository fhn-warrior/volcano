<a id="min-available-members-and-min-resource"></a>

# 最小可用成员数与最小资源量

- [最小可用成员数与最小资源量](#min-available-members-and-min-resource)
  - [1. 作业的 MinAvailable 为零](#1-jobs-minavailable-is-zero)
    - [1.1 任务的 MinAvailable 为空](#11-tasks-minavailable-is-null)
    - [1.2. 任务的 MinAvailable 非空](#12-tasks-minavailable-is-not-null)
  - [2. 作业的 MinAvailable 不为零](#2-jobs-minavailable-is-not-zero)
    - [2.1 任务的 MinAvailable 为空](#21-tasks-minavailable-is-null)
    - [2.2 任务的 MinAvailable 非空](#22-tasks-minavailable-is-not-null)

作业和任务均可设置最小成员数。

如果任务的 min-available 为空，Webhook 会将其补为任务副本数。

此后，若作业的 min-available 为空，Webhook 会将其补为各任务 min-available 之和。

相关问题见 [PR #1459 后 PodGroup 最小资源量的计算问题 #2921](https://github.com/volcano-sh/volcano/issues/2921)，修复见 [修正 PodGroup 最小资源量的计算 #3057](https://github.com/volcano-sh/volcano/pull/3057)。

在以下 YAML 示例中，排序时 master 的优先级更高。

```yaml
spec:
  minAvailable: 2
  queue: default
  schedulerName: volcano
  tasks:
    - replicas: 2
      name: "master"
      template:
        spec:
          containers:
            - image: nginx
              name: nginx
              resources:
                requests:
                  cpu: "50m"
    - replicas: 2
      minAvailable: 1
      name: "work"
      template:
        spec:
          containers:
            - image: nginx
              name: nginx
              resources:
                requests:
                  cpu: "100m"
```

|job.minAvailable|master.minAvailable|work.minAvailable|当前值（minMember/CPU）|期望值|说明|计算式|
|---|---|---|--------|------|----------------|-----|
| 0 | - | 1 | 3/200m |3/200m|2*master+worker| jobMinAvailable == sum(taskMinAvailable) |
| 0 | 1 | 1 | 2/100m |2/150m|master+worker | jobMinAvailable == sum(taskMinAvailable)|
| 3 | - | 1 | 3/200m |3/200m|2*master+worker| jobMinAvailable == sum(taskMinAvailable)|
| 3 | 1 | - | 3/200m |3/250m|master+2*worker| jobMinAvailable == sum(taskMinAvailable)|
| 3 | 1 | 1 | 3/200m |3/200m|master+worker+master | jobMinAvailable > sum(taskMinAvailable)|
| 2 | 1 | 1 | 2/100m |2/150m|master+worker |jobMinAvailable = sum(taskMinAvailable)|
| 2 | - | 1 | 2/100m |2/100m|2*master |jobMinAvailable < sum(taskMinAvailable)|
| 2 | 1 | - | 2/100m |2/100m|2*master |jobMinAvailable < sum(taskMinAvailable)|

<a id="1-jobs-minavailable-is-zero"></a>

## 1. 作业的 MinAvailable 为零

<a id="11-tasks-minavailable-is-null"></a>

### 1.1 任务的 MinAvailable 为空

Webhook 通过 mutateSpec 将任务的 MinAvailable 补为 Replicas。

- [x] jobMinAvailable 等于各任务 Replicas 之和（由 patchDefaultMinAvailable 完成）。
- [x] minResource 等于前 jobMinAvailable 个实例的资源量之和。

此时 job.MinAvailable == sum(task.Replicas)。

<a id="12-tasks-minavailable-is-not-null"></a>

### 1.2. 任务的 MinAvailable 非空

job.MinAvailable == sum(task.MinAvailable) <= sum(task.Replicas)

- [x] jobMinAvailable 等于各任务 MinAvailable 之和（由 patchDefaultMinAvailable 完成）。
- [ ] minResource 应按各任务的 MinAvailable 取实例并汇总前 jobMinAvailable 个实例的资源量，不能按各任务的 Replicas 取值。

<a id="2-jobs-minavailable-is-not-zero"></a>

## 2. 作业的 MinAvailable 不为零

<a id="21-tasks-minavailable-is-null"></a>

### 2.1 任务的 MinAvailable 为空

此时 job.MinAvailable ≤ sum(task.Replicas)。

- [x] minResource 等于按优先级排序后前 jobMinAvailable 个实例的资源量之和。

<a id="22-tasks-minavailable-is-not-null"></a>

### 2.2 任务的 MinAvailable 非空

job.MinAvailable >= sum(task.MinAvailable)

- [ ] minResource 先汇总各任务达到 task.MinAvailable 所需的资源，再按优先级补足剩余 leftNumber 个实例的资源。leftNumber = job.MinAvailable − total(task.MinAvailable)。

job.MinAvailable < sum(task.MinAvailable)

- [ ] minResource 等于前 job.MinAvailable 个任务实例的资源总量。这与 CheckTaskReady、CheckTaskValid、CheckTaskPipelined 的现有逻辑一致。当 job.MinAvailable < taskMinAvailableTotal 时，相应角色检查直接判定作业已就绪、有效或满足流水线条件。
