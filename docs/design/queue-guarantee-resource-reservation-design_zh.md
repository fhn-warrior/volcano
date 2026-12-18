# Volcano 队列资源预留

@[qiankunli](https://github.com/qiankunli)，2021 年 10 月 11 日

## 设计动机

在我们的 Kubernetes 集群中，Volcano 用于调度训练作业（TFJob、PyTorchJob、VCJob）。集群由广告、推荐、语音合成等多个团队使用，每个队列代表一个团队。
为充分利用资源，我们一般不设置 `queue.capability`。但这可能让一个队列耗尽所有资源，其他队列的新作业无法执行。
因此希望为队列预留一些资源，让该队列中的新作业能立即提交运行。

正如 [Issue 1101](https://github.com/volcano-sh/volcano/issues/1101) 中所述，Volcano 应支持
为指定队列预留资源。具体需求如下。
* 支持为指定队列预留指定资源。
* 仅考虑非抢占式预留。
* 支持动态启用或禁用指定队列的资源预留，无需重启 Volcano。
* 既支持指定固定资源量，也支持按百分比指定预留量。

@[Thor-wl](https://github.com/Thor-wl) 已提供一份[队列资源预留设计文档](https://github.com/volcano-sh/volcano/blob/master/docs/design/queue-resource-reservation-design.md)。
本次没有实现上述全部功能，已支持的功能如下。

* 支持为指定队列预留指定资源。
* 仅考虑非抢占式预留。
* 支持动态启用或禁用指定队列的资源预留，无需重启 Volcano。
* 支持按固定数量预留资源。

## 注意事项
### 资源请求
* 任何维度的预留量都不能超过集群中相应资源的总量。
* 若队列设置了 `capability`，则每一维的预留资源量都不能超过对应的上限。

### 安全性
* 恶意申请大量预留资源可能阻塞其他队列的作业。

## 设计方案
### API
```
apiVersion: scheduling.volcano.sh/v1beta1
kind: Queue
metadata:
  name: q1
spec:
  reclaimable: true
  weight: 1
  guarantee:             // reservation key word
    resource:            // specified reserving resource
      cpu: 2c
      memory: 4G
```

`guarantee.resource` 列出预留资源的类型和数量。

## 实现方式

要支持资源保障机制，需要考虑以下两种场景。
1. 在调度时支持 `spec.guarantee`。
2. 新建 `spec.guarantee` 非空的队列，或调大已有队列的 `spec.guarantee`。

### 在调度时支持 `spec.guarantee`。

假设集群有三个队列和 30 张 GPU。

|队列与属性|保障 GPU 数量|GPU 容量上限|GPU 实际容量上限|
|---|---|---|---|
|queue1|5|nil|30|
|queue2|nil|nil|25|
|queue3|nil|10|10|


```go
// /volcano/pkg/scheduler/plugins/proportion/proportion.go
type queueAttr struct {
	queueID api.QueueID
	name    string
	
	deserved  *api.Resource
	allocated *api.Resource
	request   *api.Resource
	// inqueue represents the resource request of the inqueue job
	inqueue    *api.Resource
	capability *api.Resource
	realCapability *api.Resource
	guarantee      *api.Resource
}
```

每轮调度时，proportion 插件都会计算队列的 `queueAttr.deserved`，表示队列可以使用的资源量。考虑新任务时， 
若 `queueAttr.deserved` 大于 `queueAttr.allocated`，就可以调度新任务。
1. `queueAttr.deserved` 必须大于 `queueAttr.guarantee`。
2. 若 `queueAttr.guarantee` 非空（例如 queue1），即使 queue1 没有作业在运行，这 5 张 GPU 也只能由 queue1 使用。用 `queueAttr.realCapability` 表示队列实际可用资源的上限。 
   1. 若 `queueAttr.capability` 为空（例如 queue2），则 `realCapability = total resources - sum(other-queue.guarantee)`。
   2. 若 `queueAttr.capability` 非空（例如 queue3），则 `realCapability = min(capability,total resources - sum(other-queue.guarantee))`。
3. 在各处将 `queueAttr.capability` 替换为 `queueAttr.realCapability`。

这样处理后，队列可用的资源量介于 `queueAttr.guarantee` 与 `queueAttr.realCapability` 之间。

### 新建 `spec.guarantee` 非空的队列

假设集群有三个队列和 30 张 GPU。queue1、queue2、queue3 中有大量任务，已耗尽全部 30 张 GPU。

|队列与属性|权重|应得 GPU 数量|保障 GPU 数量|GPU 容量上限|GPU 实际容量上限|
|---|---|---|---|---|---|
|queue1|1|10|5|nil|30|
|queue2|1|10|nil|nil|25|
|queue3|1|10|nil|10|10|

此时创建 queue4，并向它提交一个请求 2 张 GPU 的新作业。

|队列与属性|权重|应得 GPU 数量|保障 GPU 数量|GPU 容量上限|GPU 实际容量上限|
|---|---|---|---|---|---|
|queue1|1|6|5|nil|20|
|queue2|1|6|nil|nil|15|
|queue3|1|6|nil|10|10|
|queue4|2|12|10|nil|25|

1. 由于集群没有空闲 GPU，overcommit 插件会拒绝 queue4 的新作业。因此需要修改逻辑。只要 `job.request < queue4.guarantee` 成立，无论是否有空闲 GPU，都允许作业进入 `Inqueue` 状态。
2. 应该启用 reclaim 动作，使 Volcano 能够从超额占用资源的队列中回收任务占用的资源。

## 用法
为队列配置 guarantee
```yaml
apiVersion: scheduling.volcano.sh/v1beta1
kind: Queue
metadata:
  name: q1
spec:
  reclaimable: true
  weight: 1
  guarantee:             // reservation key word
    resource:            // specified reserving resource
      cpu: 2c
      memory: 4G
```
在调度器中启用 reclaim 动作。
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-scheduler-configmap
  namespace: volcano-system
data:
  volcano-scheduler.conf: |
    actions: "enqueue,allocate,reclaim,backfill"
    tiers:
    - plugins:
      - name: priority
      - name: gang
      - name: conformance
    - plugins:
      - name: overcommit
      - name: drf
      - name: predicates
      - name: proportion
      - name: nodeorder
      - name: binpack
```




