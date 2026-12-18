# 时分复用（TDM）插件

## 简介

混部环境中，有些节点同时属于 Kubernetes 集群和 YARN 集群。两个集群可以通过时分复用的方式共享这些节点的资源。
例如，08:00 至 24:00 允许 Kubernetes 中的在线服务使用这些节点。00:00 至 08:00，Kubernetes 需要驱逐这些节点上的工作负载，把资源留给 YARN 集群。

## 解决方案

首先，为同时属于 Kubernetes 和 YARN 的节点添加 `volcano.sh/revocable-zone` 标签。我们将这类节点称为 `revocable node`（可回收节点）。对于 Kubernetes 
工作负载，给 Pod 或 PodGroup 添加 `volcano.sh/preemptable: "true"` 注解，用来区分哪些 Pod 可以调度到 `revocable node`。我们将这类 Pod 称为 `preemptable task`（可抢占任务）。
TDM 插件增强了 Volcano 的分时资源复用能力。在允许使用的时间段内，插件会尝试将 `preemptable task` 调度到 `revocable node`。时间段结束后，则会将 `preemptable task` 
从 `revocable node` 上驱逐。

![tdmsolution](./images/tdmsolution.png)

1. 为 Pod 或 PodGroup 添加 `volcano.sh/preemptable` 注解。对于 Volcano Job，若在作业级别设置该注解，Pod 和 PodGroup 会继承它。带有 `volcano.sh/preemptable: "true"` 注解的 Pod 可以调度到 `revocable node`。
否则，该 Pod 不能调度到 `revocable node`。
2. 为 Volcano 调度器添加 `tdm` 插件及对应配置。`tdm.revocable-zone` 是固定前缀，`rz1` 是可回收区域的名称，配置值为一个时间段。 

```
  tiers:
    - plugins:
      - name: tdm
        arguments:
          tdm.revocable-zone.rz1: 1:00-4:00
          tdm.evict.period: 1m

```
3. 给节点添加 `volcano.sh/revocable-zone: rz1` 标签。带有该标签的节点属于 `revocable node`。标签值对应的时间段规定 Kubernetes 可以在何时使用该节点运行 Pod。
4. 为调度框架添加 `VictimTasksFn`，返回本轮调度需要驱逐的全部任务。
5. TDM 插件
- PredicateFn 对 `non-preemptable task` 禁止使用 `revocable nodes`。对于 `preemptable task`，仅在允许使用的时段内可以使用 `revocable node`，其他时间也不能使用 `revocable node`。
- NodeOrderFn 对 `preemptable task` 在允许使用的时段内优先选择 `revocable nodes`。
- VictimTasksFn 允许插件根据 Job、PodGroup 等信息决定哪些任务或 Pod 应被驱逐。
- PreemptableFn 在有 `non-preemptable task` 等待时，选择合适的 `preemptable task`，将其从 `non-revocable nodes` 上驱逐。

## 功能交互

- Preempt 动作需要与 TDM 插件配合使用。若未配置 preempt 动作，TDM 插件注册的 PreemptableFn 不会被调用。
