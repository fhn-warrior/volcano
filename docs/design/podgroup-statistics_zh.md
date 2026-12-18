# PodGroup 统计

## 背景

每当 PodGroup 状态变化时，控制器都会在队列状态中更新各状态的 PodGroup 数量。 
每轮调度会话结束时，Volcano 调度器也更新队列状态中的 allocated 字段， 
记录已分配的资源量。两个组件都通过 `UpdateStatus` API 更新队列状态，可能产生
写入冲突。控制器遇到冲突时，会调用 `AddRateLimited` 将 PodGroup 重新放回工作队列， 
导致内存持续积压。详见 Issue #3597 https://github.com/volcano-sh/volcano/issues/3597 。

## 改进方案
各状态下的 PodGroup 数量目前只供 vcctl 展示，无需持久化到队列状态中。 
当用户通过 `vcctl queue get -n [name]` 或 `vcctl list` 查看队列及各状态的 PodGroup 数量时， 
vcctl 应在客户端计算并展示统计结果。还可以把各状态下的 PodGroup 数量作为指标导出。  

## 实现方式
- 在队列控制器的 `syncQueue` 中，不再将各状态下的 PodGroup 数量持久化到队列状态， 
改为记录并直接导出指标。参见 https://github.com/volcano-sh/volcano/blob/c9be5c4c934597d99a0a80c9b26a3e919bbf8877/pkg/controllers/queue/queue_controller_action.go#L41-L61 。 
下列位置也不应再使用 `UpdateStatus`，见 https://github.com/volcano-sh/volcano/blob/c9be5c4c934597d99a0a80c9b26a3e919bbf8877/pkg/controllers/queue/queue_controller_action.go#L84-L87 。 
`UpdateStatus` 接口会在 API Server 校验 resourceVersion，可能引发并发更新冲突。 
这里只需更新队列状态，因此应使用 `ApplyStatus` 避免上述冲突。 
注意，控制器尚无通过 PATCH 修改队列状态的权限，应在 ClusterRole 中为 queue/status 增加 patch 权限。
- `vcctl get -n [name]` 和 `vcctl list` 原来直接读取队列状态中各状态对应的 PodGroup 数量。 
现在需要先查询队列所属的 PodGroup，在 `vcctl` 端按状态统计数量，再展示结果。 
- 名为 `queue_pod_group_[state]_count` 的指标原本由调度器中的 proportion 或 capacity 插件记录， 
现改由控制器记录。涉及以下指标。
     - `queue_pod_group_inqueue_count` 队列中处于 Inqueue 状态的 PodGroup 数量
     - `queue_pod_group_pending_count` 队列中处于 Pending 状态的 PodGroup 数量
     - `queue_pod_group_running_count` 队列中处于 Running 状态的 PodGroup 数量
     - `queue_pod_group_unknown_count` 队列中处于 Unknown 状态的 PodGroup 数量
     - 新增指标 `queue_pod_group_completed_count`，记录队列中处于 Completed 状态的 PodGroup 数量。

## 注意事项
- 各状态的 PodGroup 统计字段仍保留在队列状态中，但 vc-controller 不再更新这些字段。 
**若自定义插件依赖队列状态中的这些字段，需要先修改插件逻辑， 
再将 Volcano 升级到新版本**。修改时可以参考相应实现，具体代码 
位于 pkg/cli/queue/get.go。`PodGroupStatistics` 记录各状态的 PodGroup 数量，与 
先前的队列状态字段对应。需要先检查全部 PodGroup，筛选出属于该队列的组，再做统计。 
*使用 Kubernetes v1.30 或更高版本时，可以启用 `CustomResourceFieldSelectors` 特性门控，在 kube-apiserver 中直接筛选 
属于目标队列的 PodGroup，无需查询全部 PodGroup。*
```go
pgList, err := queueClient.SchedulingV1beta1().PodGroups("").List(ctx, metav1.ListOptions{})
if err != nil {
    ...
}

pgStats := &PodGroupStatistics{}
for _, pg := range pgList.Items {
    if pg.Spec.Queue == queue.Name {
        pgStats.StatPodGroupCountsForQueue(&pg)
    }
}
```
- vc-controller 中的队列控制器仍保留 PodGroup 缓存。判断队列能否关闭时仍需使用这些缓存数据， 
也需要据此统计各状态下的 PodGroup 数量并导出指标。
- `queue_pod_group_inqueue_count`、`queue_pod_group_pending_count`、`queue_pod_group_running_count` 和 `queue_pod_group_unknown_count` 这四项指标 
原来属于调度器，现移至 vc-controller。若仍要查询这些指标， 
可将 vc-controller 添加为采集目标，无需修改 PromQL。
