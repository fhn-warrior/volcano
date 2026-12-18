# 任务拓扑插件

## 简介

在 TensorFlow、Spark 等数据处理作业中，任务之间需要传输大量数据，传输时延可能占作业总执行时间的很大一部分。任务拓扑插件根据作业内部的数据传输拓扑调整调度策略，减少跨节点传输的数据量，降低传输时延占比并提高资源利用率。

## 工作原理

- task-topology 插件根据作业注解中的任务亲和性构建作业拓扑，再创建若干桶（bucket）存放任务。具有亲和性的任务尽量放入同一桶，具有反亲和性的任务尽量放入不同桶。最后，将桶映射到节点，尽量减少跨节点的数据传输。

- 以下示例说明 task-topology 插件的工作方式。

- 假设一个 TensorFlow 作业包含 6 个任务，分别为 `ps0, ps1, worker0, worker1, worker2, worker3`。为简化示例，每个任务只需 1 核 CPU。亲和性配置为 `"affinity": "ps,worker"` 和 `"anti-affinity": "ps"`。

  - 在 `OnSessionOpen` 阶段，task-topology 插件依据亲和性生成桶。
    - 按 `taskAffinityOrder` 对任务排序。反亲和性排在亲和性之前，因为反亲和性会产生更多桶。
    - 假设任务顺序为 `ps0, ps1, worker0, worker1, worker2, worker3`。

  - 生成桶
    1. 处理 ps0 时还没有桶，因此创建桶 1。
    2. 处理 ps1 时已有一个桶，但因反亲和性要求，需要创建桶 2。
    3. worker0 与两个桶都有亲和性，选择桶 1。
    4. worker1 与两个桶也都有亲和性，为平衡资源选择桶 2。
    5. worker2 选择桶 1。
    6. worker3 选择桶 2。
    7. 得到以下分桶结果。
        | 桶 | 任务 |
        | - | - |
        | 桶 1 | ps0, worker0, worker2 |
        | 桶 2 | ps1, worker1, worker3 |

- 生成桶后，task-topology 插件提供 `taskOrderFn`，供 `allocate` 动作创建 `priorityQueue` 以决定分配顺序。在本例中，任务顺序为 `ps0, worker0, worker2, ps1, worker1, worker3`。

- 假设集群中有 3 个可用节点。
    | 节点 | 资源 |
    | - | - |
    | node1 | 2 核 CPU |
    | node2 | 1 核 CPU |
    | node3 | 4 核 CPU |

- task-topology 插件还提供 `nodeOrderFn` 来计算各节点的优先级得分。分数会映射到 [0, 10]，为简化说明，下文只使用桶得分。
  - 为 ps0 选点
    | 节点 | 节点上可容纳的桶内任务 | 得分 |
    | - | - | - |
    | node1 | ps0 worker0 | 2 |
    | node2 | ps0 | 1 |
    | node3 | ps0 worker0 worker2 | 3 |

    因此，ps0 将绑定到 node3。
    | node1 | node2 | node3 |
    | - | - | - |
    | | | ps0 |

  - 为 worker0 选点
    | 节点 | 已有任务 | 节点上可容纳的桶内任务 | 得分 |
    | - | - | - | - |
    | node1 | | worker0 worker2 | 2 |
    | node2 | | worker0 | 1 |
    | node3 | ps0 | worker0 worker2 | 3 |

    接下来，worker0 会跟随 ps0 绑定到 node3。

  - worker2 也一样。
    因此，ps0 将绑定到 node3。
    | node1 | node2 | node3 |
    | - | - | - |
    | | | ps0, worker0, worker2 |

  - 下一个任务是 ps1。
    | 节点 | 已有任务 | 节点上可容纳的桶内任务 | 得分 |
    | - | - | - | - |
    | node1 | | ps1 worker1 | 2 |
    | node2 | | ps1 | 1 |
    | node3 | ps0, worker0, worker2 | ps1 | 0（反亲和性） |

    因此，ps1 将绑定到 node1。

    | node1 | node2 | node3 |
    | - | - | - |
    | ps1 | | ps0, worker0, worker2 |

  - worker1 也将绑定到 node1。
    | node1 | node2 | node3 |
    | - | - | - |
    | ps1, worker1 | | ps0, worker0, worker2 |

  - 为 worker3 选点时，node2 和 node3 得分相同，最终选择会受到 `binpack` 或 `leastRequestPriority` 等其他插件的影响。

## 后续改进

1. 目前 task-topology 插件使用注解接收参数，便于通过各种 Operator 与上层应用协作，但缺少正式的配置入口。后续可以将其做成与 `svc`、`ssh` 类似的 Job 插件，仍然允许按作业单独配置。
2. 目前插件只根据任务类型和亲和性构建拓扑。更细致的拓扑可能需要用完整矩阵描述数据量。若扩展 task-topology 插件，需要增加相应接口。
3. 目前 task-topology 插件没有与 Volcano 的其他参数交互，例如 `minAvailable`。必要时应增加相关支持。
