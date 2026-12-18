# 调度原因

[@eggiter](https://github.com/eggiter); Aug 13, 2021
[@tgaddair](https://github.com/tgaddair); Dec 12, 2022
[@ouyangshengjia](https://github.com/ouyangshengjia); Mar 20, 2025

<a id="table-of-contents"></a>

## 目录

* [目录](#table-of-contents)
* [问题](#problem)
* [解决方案](#solution)

<a id="problem"></a>

## 问题

- 当前 `pod.status.conditions["PodScheduled"]` 与 `podgroup.status.conditions["Unschedulable"]` 中的 reason 和 message **没有提供足够信息**，例如 `x/x tasks in gang unschedulable: pod group is not ready, x Pending, x minAvailable`。
- 用户希望知道哪个任务阻碍了本轮调度，以及具体原因。
- @tgaddair 指出，[Karpenter](https://github.com/aws/karpenter) 等集群自动扩缩容系统会明确检查 Pod 的 `Unschedulable` 原因来触发扩容（见[此处](https://github.com/aws/karpenter-core/blob/fedb036e598fb51cda28bd5ae150743df009312f/pkg/utils/pod/scheduling.go#L25)）。因此，`Reason` 字段需要与默认调度器的行为保持一致。

<a id="solution"></a>

## 解决方案

- 为 PodScheduled 类型的 PodCondition 增加一种调度原因。
  + `Schedulable` 表示调度器当前可以为该 Pod 找到可用节点，但尚未绑定。

- 示例
  + 3 个节点，分别为 node1、node2、node3。
  + PodGroup 中有 6 个任务（`minAvailable = 6`）。
    + 其中 3 个任务（Task1 至 Task3）可调度，另外 3 个（Task4 至 Task6）不可调度，导致整个作业无法调度。
  
- 当前提示
  +  | 任务 | 原因 | 消息 |
     |-----------|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     | PodGroup  | NotEnoughResources | Gang 中有 6/6 个任务无法调度。PodGroup 尚未就绪，6 个任务处于 Pending，minAvailable 为 6。                                                                                                              |
     | Task1 至 Task3 | Unschedulable      | Gang 中有 6/6 个任务无法调度。PodGroup 尚未就绪，6 个任务处于 Pending，minAvailable 为 6。                                                                                                              |
     | Task4 至 Task6 | Unschedulable      | 所有节点均不可用。1 个节点未通过 InterPodAffinity 插件预选，不符合 Pod 亲和性或反亲和性规则，其中 Pod 亲和性规则未匹配。另有 2 个节点资源不足。 |

- 改进后的提示
  + | 任务 | 原因 | 消息 |
    |-----------|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | PodGroup  | NotEnoughResources | Gang 中有 **3/6** 个任务无法调度。PodGroup 尚未就绪，6 个任务处于 Pending，minAvailable 为 6。**等待中的任务有 3 个 Unschedulable、3 个 Schedulable。**                                                             |
    | Task1     | **Schedulable**    | **满足 minAvailable 后，Pod ns1/task-1 可能分配到 node1。**                                                                                                            |
    | Task2     | **Schedulable**    | **满足 minAvailable 后，Pod ns1/task-2 可能分配到 node2。**                                                                                                            |
    | Task3     | **Schedulable**    | **满足 minAvailable 后，Pod ns1/task-3 可能分配到 node3。**                                                                                                            |
    | Task4     | Unschedulable      | 所有节点均不可用。1 个节点未通过 InterPodAffinity 插件预选，不符合 Pod 亲和性或反亲和性规则，其中 Pod 亲和性规则未匹配。另有 2 个节点资源不足。 |
    | Task5 至 Task6 | Unschedulable      | Gang 中有 **3/6** 个任务无法调度。PodGroup 尚未就绪，6 个任务处于 Pending，minAvailable 为 6。**等待中的任务有 3 个 Unschedulable、3 个 Schedulable。**                                                             |

    - 注意，Task5 至 Task6 被标为 `Unschedulable`，可能只是因为这两个任务在 `TaskOrderFn` 的排序结果中位于 Task4 之后。

- 改进后的信息可以帮助我们迅速确定哪个任务阻碍了整轮调度及其原因，还可查看各类 Pending 原因对应的任务数量分布。
