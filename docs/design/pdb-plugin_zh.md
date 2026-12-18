# Pod 干扰预算（PDB）插件

## 简介

向 Volcano 提交作业时，用户可能希望限制同一时间被中断的 Pod 副本数量。这类限制通常由用户创建的 [PDB 资源](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)定义。PDB 插件用于在 Volcano 调度过程中遵守用户设置的 PDB 约束。

## 用法
1. 首先，确认 Kubernetes 版本至少为 1.21，并已创建 PDB 资源。
2. 随后，可以启用 `PDB Plugin`，在 `volcano-scheduler-configmap` 中按如下格式配置。

      ```yaml
        actions: "reclaim, preempt, shuffle"
        tiers:
        - plugins:
          - name: pdb
      ```
*PDB 插件可用于 reclaim、preempt 和 shuffle 中的任一动作。*

## 解决方案
插件分别注册 `ReclaimableFn`、`PreemptableFn` 和 `VictimTasksFn`，供 `Reclaim`、`Preempt` 与 `Shuffle` 动作使用，以排除会违反 PDB 约束的候选任务。

`pdb` 插件的过滤流程如下图。

![workflow](./images/pdb-workflow.png)

*`DisruptedPods` 记录已由 API Server 的 eviction 子资源处理器处理驱逐、但尚未被 PodDisruptionBudget 控制器观察到的 Pod。*

### 缓存机制
PDB 插件首先注册 `informerFactory.Policy().V1().PodDisruptionBudgets()`，注册位置在 `newSchedulerCache()` 函数中。

然后在类型定义中增加 `v1.PodDisruptionBudgetLister` 变量，并使用 `informerFactory.Policy().V1().PodDisruptionBudgets().Lister()` 对其进行初始化。初始化发生在 `New()` 函数中。

最后，插件通过该 `Lister` 从 Informer 缓存列出 PDB。
## 功能交互

1. 当前只需 `sla-waiting-time` 一个参数，为简化调用，直接将其放入注解。以后若 `sla` 插件增加更多参数，可考虑采用与 `svc`、`ssh` 类似的 Job 插件调用方式。

