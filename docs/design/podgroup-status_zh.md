# 增强 PodGroup 状态

@k82cn，2019 年 1 月 2 日

<a id="table-of-contents"></a>

## 目录

* [目录](#table-of-contents)
* [设计动机](#motivation)
* [功能详解](#function-detail)
* [功能交互](#feature-interaction)
   * [集群自动扩缩容](#cluster-autoscale)
   * [Operator 与控制器](#operatorscontrollers)
* [参考资料](#reference)

<a id="motivation"></a>

## 设计动机

在 [Coscheduling v1alph1](https://github.com/kubernetes/enhancements/pull/639) 的设计中，`PodGroup` 的状态
只包含相关 Pod 的各项计数，不足以支撑 `PodGroup` 的生命周期管理。本文将为 PodGroup 引入更多
状态信息，例如 `PodGroupPhase`，用于管理其生命周期。

<a id="function-detail"></a>

## 功能详解

为更完整地表示 PodGroup 的当前状态和阶段，引入以下类型。

```go
// PodGroupPhase is the phase of a pod group at the current time.
type PodGroupPhase string

// These are the valid phase of podGroups.
const (
    // PodPending means the pod group has been accepted by the system, but scheduler can not allocate
    // enough resources to it.
    PodGroupPending PodGroupPhase = "Pending"

    // PodRunning means `spec.minMember` pods of PodGroups has been in running phase.
    PodGroupRunning PodGroupPhase = "Running"

    // PodGroupUnknown means part of `spec.minMember` pods are running but the other part can not
    // be scheduled, e.g. not enough resource; scheduler will wait for related controller to recover it.
    PodGroupUnknown PodGroupPhase = "Unknown"
)

type PodGroupConditionType string

const (
    PodGroupUnschedulableType PodGroupConditionType = "Unschedulable"
)

// PodGroupCondition contains details for the current state of this pod group.
type PodGroupCondition struct {
    // Type is the type of the condition
    Type PodGroupConditionType `json:"type,omitempty" protobuf:"bytes,1,opt,name=type"`

    // Status is the status of the condition.
    Status v1.ConditionStatus `json:"status,omitempty" protobuf:"bytes,2,opt,name=status"`

    // The ID of condition transition.
    TransitionID string `json:"transitionID,omitempty" protobuf:"bytes,3,opt,name=transitionID"`

    // Last time the phase transitioned from another to current phase.
    // +optional
    LastTransitionTime metav1.Time `json:"lastTransitionTime,omitempty" protobuf:"bytes,4,opt,name=lastTransitionTime"`

    // Unique, one-word, CamelCase reason for the phase's last transition.
    // +optional
    Reason string `json:"reason,omitempty" protobuf:"bytes,5,opt,name=reason"`

    // Human-readable message indicating details about last transition.
    // +optional
    Message string `json:"message,omitempty" protobuf:"bytes,6,opt,name=message"`
}

const (
    // PodFailedReason is probed if pod of PodGroup failed
    PodFailedReason string = "PodFailed"

    // PodDeletedReason is probed if pod of PodGroup deleted
    PodDeletedReason string = "PodDeleted"

    // NotEnoughResourcesReason is probed if there're not enough resources to schedule pods
    NotEnoughResourcesReason string = "NotEnoughResources"

    // NotEnoughPodsReason is probed if there're not enough tasks compared to `spec.minMember`
    NotEnoughPodsReason string = "NotEnoughTasks"
)

// PodGroupStatus represents the current state of a pod group.
type PodGroupStatus struct {
    // Current phase of PodGroup.
    Phase PodGroupPhase `json:"phase,omitempty" protobuf:"bytes,1,opt,name=phase"`

    // The conditions of PodGroup.
    // +optional
    Conditions []PodGroupCondition `json:"conditions,omitempty" protobuf:"bytes,2,opt,name=conditions"`

    // The number of actively running pods.
    // +optional
    Running int32 `json:"running,omitempty" protobuf:"bytes,3,opt,name=running"`

    // The number of pods which reached phase Succeeded.
    // +optional
    Succeeded int32 `json:"succeeded,omitempty" protobuf:"bytes,4,opt,name=succeeded"`

    // The number of pods which reached phase Failed.
    // +optional
    Failed int32 `json:"failed,omitempty" protobuf:"bytes,5,opt,name=failed"`
}

```

根据 PodGroup 的生命周期，以下阶段和状态间的转换是合理的。相关原因
会写入 `Reason` 字段。

| 原状态    | 目标状态            | 原因  |
|---------|---------------|---------|
| Pending | Running       | 达到 `spec.minMember` 要求的 Pod 全部运行时 |
| Running | Unknown       | `spec.minMember` 所要求的部分 Pod 重启后无法重新调度时 |
| Unknown | Pending       | PodGroup 中的全部 Pod（`spec.minMember`）均被删除时 |

<a id="feature-interaction"></a>

## 功能交互

<a id="cluster-autoscale"></a>

### 集群自动扩缩容

[Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler) 是 Kubernetes 集群的自动扩缩容工具，
出现以下任一情况时，它会自动调整集群规模。

* 集群中存在因资源不足而无法运行的 Pod。
* 某些节点长期利用率偏低，且其 Pod 可以迁移到其他现有节点。

Cluster Autoscaler 扩容时，会使用调度器的预选逻辑判断新节点
能否接纳 Pod。当前协同调度尚未实现为预选逻辑，因此暂时无法与
Cluster Autoscaler 良好协作。后续将提出备选方案。

<a id="operatorscontrollers"></a>

### Operator 与控制器

`PodGroup` 的生命周期由 Operator 或控制器管理，调度器只为控制器探测并提供
相关状态。例如，若 MPI 作业对应的 `PodGroup` 进入 `Unknown` 状态，控制器需要重启 `PodGroup` 中的全部 Pod。

<a id="reference"></a>

## 参考资料

* [协同调度](https://github.com/kubernetes/enhancements/pull/639)
* [为 PodGroup.Status 增加阶段与状况](https://github.com/kubernetes-sigs/kube-batch/issues/521)
* [增加 Pod 状况，解决集群自动扩缩容的阻碍](https://github.com/kubernetes-sigs/kube-batch/issues/526)

