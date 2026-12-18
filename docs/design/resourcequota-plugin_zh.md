# ResourceQuota 配额插件

## 设计动机

如 [Issue 1014](https://github.com/volcano-sh/volcano/issues/1014) 所述，Kubernetes ResourceQuota 不足时，PodGroup 不应入队。

## 设计方案

为此引入 `minQuotas` 字段，定义运行该 PodGroup 所需的最小任务资源配额，并新增 resourcequota 插件，根据 Kubernetes ResourceQuota 判断 PodGroup 能否入队。

1. 在命名空间集合中增加 `RQStatus` 映射，缓存命名空间中的全部 ResourceQuota。

``` golang
RQStatus map[string]v1.ResourceQuotaStatus
```

2. Job 控制器计算 minQuotas，并将结果回填到 PodGroup。

3. 添加 resourceQuota 插件并注册 `AddJobEnqueueableFn` 函数。该插件检查等待中的 PodGroup，仅当命名空间内的 Kubernetes ResourceQuota 余量充足时才允许入队。插件还会考虑本轮已获准入队的 PodGroup，避免单轮放入过多组而超出命名空间配额。
