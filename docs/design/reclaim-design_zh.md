## Reclaim 动作的执行流程

启用 Reclaim 后，每次会话都会执行这一动作。下图说明会话中的工作流程。

1. 每个会话都会创建 **queues**、**queueMap**、**preemptorsMap** 和 **preemptorTasks** 等对象的本地副本。
2. 遍历全部作业。
    1. 若找不到作业所属的队列，则继续处理下一个作业。
    2. 找到后，将队列加入本地 **queueMap** 与 **queues**。
    3. 检查作业中处于 Pending 状态的任务。
        1. 如果没有等待调度的任务，继续处理下一个作业。
        2. 如果有等待调度的任务，更新本地对象。
3. 检查 **queues** 是否为空。
    1. 如果 **queues** 非空，执行下列操作。
        1. 从 **queues** 中弹出一个队列。
            1. 若队列已超额使用资源，继续处理下一个队列。
            2. 若未超额，则查找队列中有待调度任务的作业，选出发起回收的任务。
4.  遍历所有节点，为该任务运行 predicateFn。
    1. 若未满足预选条件，继续检查下一个节点。
    2. 若满足全部预选条件，则执行以下操作。
        1.  遍历该节点上其他队列的所有运行中任务，找出全部**可被回收的候选任务（reclaimees）**。
        2. 将发起回收的任务与 **reclaimees** 集合传给 conformance、gang 和 proportion 等插件注册的 ReclaimableFn。
5. ReclaimableFn 返回所有可驱逐的候选任务。
6. 若候选任务数为零，或发起方的资源需求大于全部候选任务的资源之和，则检查下一个节点。
7. 若可满足发起方的资源需求，就逐个驱逐候选任务，直至发起方任务可以进入 Pipelined 状态。
8. 反复执行，直到 **queues** 为空。

![Execution flow graph for Reclaim](./images/ReclaimDesign.png)



