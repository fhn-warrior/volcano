## 简介

本功能让 Volcano 只在具有指定标签的节点上调度工作负载，缩小默认覆盖整个 Kubernetes 集群的调度范围。 

例如，一个 Kubernetes 集群有 10 个节点，每个节点 10 张 GPU。其中 5 个节点用于训练，5 个用于在线服务。希望由 Volcano 在训练节点上调度训练作业（TFJob、PyTorchJob、VCJob），由 default-scheduler 在服务节点上调度在线 Pod。 

![](./images/node-selector-1.png)

仅限制工作负载运行在训练节点上时，可以在 `Pod.Spec` 中设置 nodeSelector 或 nodeAffinity。但这样会影响 Volcano 队列的资源计算。Volcano 会认为可使用 10 个节点、共 100 张 GPU，而实际只能使用 5 个训练节点、共 50 张 GPU。 

假设有两个队列 queue1 和 queue2。

||权重|是否可回收|应得 GPU 数量|
|---|---|---|---|
|queue1|1|true|50|
|queue2|1|true|50|

若 queue1 已使用 45 张 GPU，此时向 queue2 提交一个需要 10 张 GPU 的训练作业，作业会因训练节点上 GPU 不足而等待。Volcano 认为 queue1 没有超额使用资源，因此不会从 queue1 的作业回收资源。   

所以需要告知 Volcano 调度器只负责训练节点。在这个范围下，queue1 通常应得 25 张 GPU，使用 45 张便属于超额占用。

![](./images/node-selector-2.png)

为此给 Volcano 调度器增加 nodeSelector 命令行参数。

## 用法

在下例中，Volcano 只负责带有 `nodeRole:training`、`nodeRole:dev` 或 `gpuModel: tesla` 标签的节点。标签名可自行选择。

```yaml
...
spec:
  serviceAccount: volcano-scheduler
  containers:
    - name: volcano-scheduler
      image: xx
      args:
        - --node-selector=nodeRole:training
        - --node-selector=nodeRole:dev
        - --node-selector=gpuModel:tesla
        - --logtostderr
        - --scheduler-conf=/volcano.scheduler/volcano-scheduler.conf
        - -v=5
        - 2>&1
...
```

## 设计方案

从命令行参数解析 nodeSelector，并将标签传入 `SchedulerCache.nodeSelectorLabel`。
```go
// pkg/scheduler/cache/cache.go
type SchedulerCache struct {
	// added field
    nodeSelectorLabels    map[string]string
}

```
在节点事件处理器中增加过滤逻辑。
```go
// pkg/scheduler/cache/cache.go
func newSchedulerCache(config *rest.Config, schedulerName string, defaultQueue string, nodeSelector []string) *SchedulerCache {
	...
    sc.nodeInformer.Informer().AddEventHandlerWithResyncPeriod(
        cache.FilteringResourceEventHandler{
            FilterFunc: func(obj interface{}) bool {
                node, ok := obj.(*v1.Node)
                if !ok {
                    klog.Errorf("Cannot convert to *v1.Node: %v", obj)
                    return false
                }
                if !responsibleForNode(node.Name, mySchedulerPodName, c) {
                    return false
                }
                // add code ==========================>
                // filter node by nodeSelector labels
                if len(sc.nodeSelectorLabels) == 0 {
                    return true
                }
                for labelName, labelValue := range node.Labels {
                    key := labelName + ":" + labelValue
                    if _, ok := sc.nodeSelectorLabels[key]; ok {
                        return true
                    }
                }
                klog.Infof("node %s ignore add/update/delete into schedulerCache", node.Name)
                return false
                // add code ==========================>
            },
            Handler: cache.ResourceEventHandlerFuncs{
                AddFunc:    sc.AddNode,
                UpdateFunc: sc.UpdateNode,
                DeleteFunc: sc.DeleteNode,
                },
            },
            0,
        )
    }
...
```
