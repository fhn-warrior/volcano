# Pod 调度就绪控制
## 设计动机

Pod Scheduling Readiness 在 Kubernetes v1.27 中处于 Beta 阶段。用户希望 Volcano 也能识别这一机制。通过设置或移除 Pod 的 `.spec.schedulingGates`，用户可以控制 Pod 何时进入调度候选范围。该字段列出调度门控项，通常由外部控制器移除。`kube-scheduler` 只在门控项全部移除后才调度该 Pod，此时 `.spec.schedulingGates` 为空数组。对于 Deployment、StatefulSet 等使用 `PodTemplate` 的 Kubernetes 资源，如果清空模板的 `.spec.schedulingGates` 字段，依据模板创建的 Pod 也会解除门控。 

此功能常用于实现更高效的配额管理器。Kubernetes 原生 ResourceQuota 会拒绝超额的 Pod。若只使用 ResourceQuota 实现配额管理，用户就需要不断轮询 API Server，直到资源足够。调度门控允许先创建暂时无法调度的 Pod，等到移除门控项时再通知 kube-scheduler 可以为其分配节点，从而省去轮询。


## 功能详解
为支持 Pod 调度就绪控制，主要修改 `scheduler/actions`。除了 Enqueue，Allocate、Preempt、Backfill 等动作均跳过仍有门控项的 Pod 所对应的任务，避免将这些 Pod 绑定到节点。




## 与其他功能的交互
1. **调度动作**　包含受门控 Pod 的作业先由 Enqueue 入队，进入 Inqueue 阶段。后续 allocate、preempt 等动作会跳过受门控的任务，因此作业可能达不到 Gang 调度要求。
2. **插件**　受门控的 Pod 尚不能分配资源。如果它们占用入队预算，可能让其他可调度作业无法入队。因此需要修改 proportion、capacity 和 overcommit 插件。由于这类 Pod 不会实际分配资源，只需从入队资源中扣除对应的请求量。
3.  **事件与状况**　如下所示，使用 kubectl 列出 Pod 时会看到 `SchedulingGated` 状态，它来自 Pod 状况的 Reason。为与 Kubernetes 保持一致，每轮调度后更新 Pod 状况时应跳过受门控的任务，保留 Kubernetes 创建的原始状况。
4. **控制器**　Deployment 等原生 Kubernetes 资源支持在模板级删除调度门控。修改 Deployment 的 Pod 模板并移除门控项后，其 Pod 会被删除并按无门控的新模板重建。当前 VCJob 控制器无法检测 PodTemplate 变更，因此不支持该行为。实际很少需要从模板中移除门控，通常在 Pod 级操作。门控项也经常由 Webhook 添加，而非写在 Job 模板中，详见 Kubernetes KEP。因此本设计选择不对齐这项模板行为。

## 局限性
1. **VCJob 不支持从模板移除调度门控**　如上所述，在 VCJob 中移除调度门控字段不会解除已有 Pod 的门控。这与原生 Kubernetes 资源的行为不同。 

2. **受门控 PodGroup 的提示信息不准确**　当门控导致作业无法满足 Gang 要求时，插件将状况设为 Unschedulable，原因是 `NotEnoughResources`。更准确的提示应指出存在调度门控。Deployment 等 Kubernetes 资源因为门控而等待时不会产生事件，而 VCJob 每轮都会产生 Gang 调度失败事件，可能增加性能开销。
   
## 参考资料
1. Kubernetes Pod 调度就绪文档 https://kubernetes.io/docs/concepts/scheduling-eviction/pod-scheduling-readiness/
2. Pod 调度就绪增强提案（KEP） https://github.com/kubernetes/enhancements/blob/master/keps/sig-scheduling/3521-pod-scheduling-readiness/README.md
3. Kubernetes Pod 调度就绪博客 https://kubernetes.io/blog/2022/12/26/pod-scheduling-readiness-alpha/
