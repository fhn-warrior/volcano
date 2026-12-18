<a id="delay-pod-creation"></a>

# 延迟创建 Pod

@k82cn，2019 年 1 月 7 日

<a id="table-of-contents"></a>

## 目录

   * [延迟创建 Pod](#delay-pod-creation)
      * [目录](#table-of-contents)
      * [设计动机](#motivation)
      * [功能详解](#function-detail)
         * [状态](#state)
         * [动作](#action)
         * [准入 Webhook](#admission-webhook)
      * [功能交互](#feature-interaction)
         * [Queue](#queue)
         * [配额](#quota)
         * [Operator 与控制器](#operatorcontroller)
      * [其他](#others)
         * [兼容性](#compatibility)
      * [路线图](#roadmap)
      * [参考资料](#reference)

目录由 [gh-md-toc](https://github.com/ekalinin/github-markdown-toc) 生成

<a id="motivation"></a>

## 设计动机

批处理系统的资源和吞吐量有限，通常总有一些作业在等待调度。
与 Deployment、DaemonSet 等 Kubernetes 工作负载相比，批处理作业更适合推迟创建 Pod，
这样可以减轻 API Server 的压力，并通过减少待处理的 Pod 数量来加快调度。
本文介绍为延迟创建 Pod 而提出的几项改进。

<a id="function-detail"></a>

## 功能详解

<a id="state"></a>

### 状态

新增状态 `InQueue`，表示作业已经可以开始分配资源。
引入 `InQueue` 后，状态转移关系更新如下。

| 原状态          | 目标状态             | 原因  |
|---------------|----------------|---------|
| Pending       | InQueue        | 可以开始为作业分配资源时 |
| InQueue       | Pending        | 资源不再充足时 |
| InQueue       | Running        | 达到 `spec.minMember` 要求的 Pod 全部运行时 |

`InQueue` 介于 `Pending` 和 `Running` 之间，表示 Operator 或控制器可以开始
创建 Pod。发生无法调度等错误时，状态回退到 `Pending`，不保留在 `InQueue`，
以避免循环重试。

<a id="action"></a>

### 动作

目前 `kube-batch` 支持 `allocate`、`preempt` 等多种调度动作，但它们都
以等待调度的 Pod 为基础。为支持 `InQueue` 状态，将引入新的 `enqueue` 动作。

默认情况下，`enqueue` 动作按先来先服务（FCFS）的策略处理 `PodGroup`。`enqueue` 依创建时间遍历所有 PodGroup，
满足以下条件时，将 PodGroup 的阶段更新为 `InQueue`。

* 空闲资源足以满足 `spec.minResources` 的要求，该要求来自 `PodGroup`。
* 剩余配额足以满足 `spec.minResources` 的要求，该要求来自 `PodGroup`。

由于 `kube-batch` 以 `PodGroup` 的 `spec.minResources` 为依据做决策，Operator 或控制器创建的 `Pod` 所请求的资源可能超过
`spec.minResources`。为此将增强 `preempt` 动作，通过驱逐超额使用资源的 `PodGroup` 来释放
资源。

<a id="admission-webhook"></a>

### 准入 Webhook

为了保障 `spec.minResources` 的事务性，将引入新的 `MutatingAdmissionWebhook`，命名为 `PodGroupMinResources`。
该组件 `PodGroupMinResources` 确保以下条件成立。

* 同一命名空间内所有 PodGroup 的 `spec.minResources` 总和不超过 `Quota`。
* 已由 `spec.minResources` 预留的资源不能再被其他工作负载使用。

通常可以让 `Quota` 总量大于集群可用资源，因为受调度算法影响，例如节点过滤条件，
一些 Pod 可能始终无法调度。

<a id="feature-interaction"></a>

## 功能交互

### Queue

各 `Queue` 之间按算法共享资源，默认使用 proportion。若资源碎片导致
资源无法充分利用，可通过 `backfill` 动作补位。如果某个 `Queue` 使用的资源超过
其应得份额，可通过 `reclaim` 动作重新平衡。当前若驱逐 Pod 会破坏
`spec.minMember` 约束，就不能驱逐该 Pod。后续将增强作业级驱逐能力。

<a id="quota"></a>

### 配额

为延迟创建 Pod，`kube-batch` 和 `PodGroupMinResources` 都会监听 `ResourceQuota`，据此判断哪些
`PodGroup` 应优先入队。其他控制器同时创建 Pod 等竞态条件可能使该决策失效。
此时，`PodGroupMinResources` 会拒绝创建 `PodGroup`，并保留 `InQueue`
状态，直至 `kube-batch` 将其改回 `Pending`。为避免竞态，建议由 `kube-batch`
管理 `Pod` 数量以及 CPU、内存等资源，替代 `Quota` 的相应管理职责。

<a id="operatorcontroller"></a>

### Operator 与控制器

Operator 或控制器应遵循以上协议与调度器协作。必要时，后续会新增一个
名为 `PodGroupController` 的组件来强制执行该协议。

<a id="others"></a>

## 其他

<a id="compatibility"></a>

### 兼容性

这项功能新增了一个状态和一个动作。在配置中禁用新增的 `enqueue` 动作后，
原有行为保持不变。

<a id="roadmap"></a>

## 路线图

* `InQueue` 阶段和 `enqueue` 动作（v0.5 及以上）
* 准入控制器（v0.6 及以上）

<a id="reference"></a>

## 参考资料

* [协同调度](https://github.com/kubernetes/enhancements/pull/639)
* [延迟创建 Pod](https://github.com/kubernetes-sigs/kube-batch/issues/539)
* [PodGroup 状态](https://github.com/kubernetes-sigs/kube-batch/blob/master/doc/design/podgroup-status.md)
* [在 PodGroup 中支持 'spec.TotalResources'](https://github.com/kubernetes-sigs/kube-batch/issues/401)
* [动态准入控制](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#write-an-admission-webhook-server)
* [支持限制单个队列中的 PodGroup 数量](https://github.com/kubernetes-sigs/kube-batch/issues/452)
