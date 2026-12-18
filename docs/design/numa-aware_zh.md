# NUMA 感知插件

## 背景

节点运行大量 CPU 密集型 Pod 时，工作负载可能在不同核心间迁移，具体取决于 Pod 是否被限流以及 CPU 调度时有哪些核心可用。很多工作负载对迁移不敏感，无需干预。对于性能高度依赖 CPU 缓存亲和性和调度时延的负载，kubelet 支持使用不同的 CPU 管理策略来决定节点内的放置偏好。

CPU Manager 和 Topology Manager 都是 kubelet 组件，但存在以下限制。
  
  - 调度器不了解拓扑，可能将 Pod 调度到某节点后又被该节点的 Topology Manager 拒绝。TensorFlow 作业无法接受这种情况，因为任何一个 worker 或 ps 在节点上失败都会导致整个作业失败。
  - 两个管理器只在节点级工作，不能在整个集群中选出 NUMA 拓扑最匹配的节点。

## 设计动机

希望通过让调度器感知 NUMA 拓扑来解决这些限制，实现以下目标。
    
   - 避免将 Pod 调度到 NUMA 拓扑不匹配的节点。 
   - 为 Pod 选择 NUMA 拓扑最优的节点。
## 目标
 - 支持 CPU 资源的拓扑调度。
 - 支持 Pod 级拓扑策略。

## 非目标
 - 支持 GPU 等其他资源的拓扑调度。
 

## 设计方案

### 节点 NUMA 信息

kubelet 没有向外部提供 CPU 拓扑信息的接口，因此需要自行向 Volcano 调度器上报。<br> 为此新增一种 CRD。
它由以下四部分组成，分别是 kubelet 配置的拓扑策略、CPU 拓扑信息、可分配 CPU 集合和预留 CPU 资源。

````
1. the topology policy on kubelet config
2. the cpu topology information
3. the cpu allocatable sets
4. the reserved cpu resource
````
详细定义参见 [numatopo_types](https://github.com/volcano-sh/apis/blob/master/pkg/apis/nodeinfo/v1alpha1/numatopo_types.go)。


### Pod 调度流程

![](./images/numa-aware-process.png) 


### Pod 级拓扑
在 Volcano Job 中，可为特定任务设置不同的拓扑策略。
```
task:
  - replicas: 1
    name: "test-1"
    topologyPolicy: single-numa-node
    ...
  - replicas: 1
    name: "test-2"
    topologyPolicy: best-effort
    ...
```
可用策略与 [Topology Manager](https://kubernetes.io/docs/tasks/administer-cluster/topology-manager/) 相同。
```
  1. single-numa-node
  2. best-effort
  3. restricted
  4. none
```

### 预选函数

对于指定了拓扑策略的 Pod，需要筛选出与之匹配的节点。

| 策略 | 处理方式 |
| :----   | :---- |
| 无   | 1. 不执行过滤 |
| best-effort | 1. 筛选拓扑策略为 best-effort 的节点|
| restricted | 1. 筛选拓扑策略为 restricted 的节点。<br> 2. 筛选 CPU 拓扑满足 restricted 策略下 CPU 请求的节点。 | 
| single-numa-node | 1. 筛选拓扑策略为 single-numa-node 的节点。<br> 2. 筛选 CPU 拓扑满足 single-numa-node 策略下 CPU 请求的节点。 |

### 优先级函数

无论采用哪种拓扑策略，都希望将 Pod 调度到最优节点。<br>
因此，对所有通过过滤的节点打分，选出最优节点。
```
calculation formula:
     score = weight * (100 - 100 * numaNodeNum / maxNumaNodeNum)
     Arguments: 
         weight: the weight of the NUMA Aware Plugin, default is 1
         numaNodeNum: the member of required NUMA node in the calculated node for meeting the request resources
         maxNumaNodeNum: the maximum NUMA node number in all filtered nodes
```

以下示例中，三个节点都能满足 Pod 的 CPU 拓扑要求。Node-A 只需使用 1 个 NUMA 节点，Node-B 需要 2 个，Node-C 需要 4 个。以 4 为最大 NUMA 节点数计算，三者得分依次为 750、500 和 0，因此选择 Node-A。

```
There are three nodes to meet the cpu topology of the pod:

the numa node layout:
   1. Node-A : need one numa node (0)
   2. Node-B : need two numa node (0, 1)
   3. Node-C : need four numa node (0, 1, 2, 3)

calculate the score 
   maxNumaNodeNum = 4
   1. Node-A : 10 * (100 - 100 * 1 / 4) = 750
   2. Node-B : 10 * (100 - 100 * 2 / 4) = 500
   3. Node-C : 10 * (100 - 100 * 4 / 4) = 0
so the best node is Node-A.

``` 

详细用法参见 [NUMA 感知使用指南](../user-guide/how_to_use_numa_aware.md)。
## 不足之处

kubelet 按 Pod 的创建时间顺序处理 Pod，而 Volcano 综合多个插件的结果决定调度顺序，创建时间只是其中一个因素。因此即使采用相同的分配算法，kubelet 与调度器也可能给出不同的 NUMA 资源分配结果。




 

