## 背景

Volcano 调度器处理需要 GPU、CPU、内存等不同资源的作业。在特定场景下，可以指定一种主资源（如深度学习中的 GPU），按预设比例为其保留配套的辅助资源。该插件在预选阶段运行，确保需要辅助资源的作业调度后，节点的空闲资源仍能满足约定比例。

## 默认调度场景

假设节点有 74 核 CPU、8 张 GPU 和 128G 内存。尚未提交作业时，节点可分配资源 NodeAllocatable 等于空闲资源 NodeIdle。

节点 | 可分配资源（NodeAllocatable） | 空闲资源（NodeIdle）
---|---|---
nodeC0-0 | cpu 74, memory 128G, nvidia.com/gpu 8 | cpu 74, memory 128G, nvidia.com/gpu 8 |

随后提交两个作业，各请求 8 核 CPU 和 8G 内存。调度到该节点后，资源状况如下。

作业 | Pod | 请求资源 | 节点 | NodeAllocatable | NodeIdle
---|---|---|---|---|---
default/single-1000-0 | single-1000-0 | cpu 8, memory 8G, nvidia.com/gpu 0 | nodeC0-0 | cpu 74, memory 128G, nvidia.com/gpu 8 | cpu 66, memory 120G, nvidia.com/gpu 8 |
default/single-1000-1 | single-1000-1 | cpu 8, memory 8G, nvidia.com/gpu 0 | nodeC0-0 | cpu 66, memory 120G, nvidia.com/gpu 8 | cpu 58, memory 112G, nvidia.com/gpu 8 |

若将 GPU 作为主资源，每张 GPU 需配套 8 核 CPU，剩余 58 核 CPU 不足以配齐 8 张 GPU。比例约束插件旨在解决这个问题。

## 启用比例约束插件

![](./images/proportional-diagram.png)

首先，在 volcano-scheduler.conf 中设置资源配比。

```yaml
actions: "enqueue, allocate, backfill"
tiers:
- plugins:
  - name: predicates
    arguments:
      predicate.ProportionalEnable: true
      predicate.resources: nvidia.com/gpu,nvidia.com/v100-sxm2-16gb
      predicate.resources.nvidia.com/gpu.cpu: 8
      predicate.resources.nvidia.com/gpu.memory: 8
      predicate.resources.nvidia.com/v100-sxm2-16gb.cpu: 16
      predicate.resources.nvidia.com/v100-sxm2-16gb.memory: 16
```

配置 GPU∶CPU∶内存 = 1∶8∶8，采用与上文相同的测试场景。

节点 | 可分配资源（NodeAllocatable） | 空闲资源（NodeIdle）
---|---|---
nodeC0-0 | cpu 74, memory 128G, nvidia.com/gpu 8 | cpu 74, memory 128G, nvidia.com/gpu 8 |

作业 | Pod | 请求资源 | 节点 | NodeAllocatable | NodeIdle
---|---|---|---|---|---
default/single-1000-0 | single-1000-0 | cpu 8, memory 8G, nvidia.com/gpu 0 | nodeC0-0 | cpu 74, memory 128G, nvidia.com/gpu 8 | cpu 66, memory 120G, nvidia.com/gpu 8 |
default/single-1000-1 | single-1000-1 | cpu 8, memory 8G, nvidia.com/gpu 0 | - | - | - |

调度 single-1000-0 后，空闲资源为 8 张 GPU、66 核 CPU、120G 内存。预选阶段，插件按以下条件检查调度 single-1000-1 后的资源余量。`(node.Idel.CPU - task.Resreq.CPU < node.Idel.GPU * cpuRatio ||
node.Idel.Memory - task.Resreq.Memory < node.Idel.GPU * memoryRatio)`。调度后将剩余 8 张 GPU、58 核 CPU 和 112G 内存，无法满足 1∶8∶8 的配比。因此 nodeC0-0 从 predicateNodes 中移除，NodeIdle 仍为 8 张 GPU、66 核 CPU 和 120G 内存。 



