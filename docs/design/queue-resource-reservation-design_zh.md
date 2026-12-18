# Volcano 队列资源预留

@[Thor-wl](https://github.com/Thor-wl)，2020 年 11 月 3 日

## 设计动机
正如 [Issue 1101](https://github.com/volcano-sh/volcano/issues/1101) 中所述，Volcano 应支持
为指定队列预留资源。具体需求如下。
* 支持为指定队列预留指定资源。
* 仅考虑非抢占式预留。 
* 支持动态启用或禁用指定队列的资源预留，无需重启 Volcano。
* 既支持指定固定资源量，也支持按百分比指定预留量。

## 注意事项
### 资源请求
* 每个维度的资源请求量都不能超过集群相应资源的总量。
* 若设置了 `capability`，则各维度的请求量不能超过对应上限。
* 预留量在各维度都不得小于请求量，也不应超出太多。需要设计算法， 
使预留量尽可能贴近需求。
* 支持按集群节点总资源的百分比提出请求。若同时指定了绝对预留量，
就需要确定采用哪一项配置。这项功能特别适合
各节点资源规格基本相同的集群。

### 预留算法
* 应谨慎执行资源预留，在调度性能和预留效果之间取得平衡。
* 不能选择已被目标作业锁定的节点。
* 不能选择已被其他队列锁定的节点。
* 在满足需求的前提下，尽量选择资源总量较小、数量较少的节点组合，避免 
调度性能大幅下降。


### 安全性
* 恶意申请大量预留资源可能阻塞其他队列的作业。

## 设计方案
### API
```
apiVersion: scheduling.volcano.sh/v1beta1
kind: Queue
metadata:
  name: q1
spec:
  reclaimable: true
  weight: 1
  guarantee:             // reservation key word
    policy: Best-Effort  // preemption reservation or non-preemption reservation
    percentage:          // locked nodes resource percentage in cluster
      dimensions: ["cpu", "memory, "gpu", "other-scalable-resource-type"...]  
      value: 0.2
    resource:            // specified reserving resource
      cpu: 2c
      memory: 4G

status:
  state: Open

  reservation:          // reservation status key word
    nodes: [n1, n2]     // locked nodes list
    resource:           // total idle resource in locked nodes
      cpu: 1C
      memory: 2G 
```
### 详细设计
#### 字段
##### 策略
可选字段，取值为 "Best-Effort" 或 "Guaranteed"，默认为 "Best-Effort"。设为 "Best-Effort" 时，调度器
预留资源时不会驱逐正在运行的工作负载。设为 "Guaranteed" 时则允许驱逐。
#### percentage
未指定 `resource` 时可使用该字段，合法范围为 [0, 1]。锁定的节点数按下式计算。 
```
math.Floor(clusterNodeNumber * percentage)
```
请注意，系统会随机锁定节点直到达到指定比例。若同时指定 `resource`，
则选择两种方案中预留资源量较大的结果。
#### guarantee.resource
未指定 `percentage` 时可使用该字段，列出预留资源的类型和数量。 
#### nodes
锁定的节点列表。
#### status.resource
已锁定节点的空闲资源总量。观察该字段可判断预留是否满足需求。

#### 算法

对各资源维度都能满足队列请求的所有节点组合进行排序。

以下因素会影响各组合的排序。

* 节点组合的资源总量

资源总量越小，优先级越高。权重为 0.4。

* 队列已使用的资源量

队列在这些节点上使用的资源越多，优先级越高。权重为 0.35。

* 节点组合的节点数量

组合包含的节点越少，优先级越高。权重为 0.15。

* 节点组合的空闲资源总量

节点上的空闲资源越多，优先级越高。权重为 0.1。

#### 完整公式 

##### 术语说明
* sum 表示组合中所有节点的资源总量。
* target 表示目标队列请求的资源量。  
* used 表示节点上已使用的资源总量。
* n 表示组合包含的节点数。
* idle 表示节点上的空闲资源总量。

* 希望 (sum − target) 尽可能小，避免浪费集群资源，因此这一项应具有最高权重。 
* 我们认为 used 会影响锁定节点的效率和稳定性。 
* 当前两项得分相近时，优先选择节点最少的组合。因为锁定的节点越少，
对集群的影响就越小。
* 空闲资源量的重要性最低。节点越空闲，锁定后的利用效率越高。
```
0.4*1/(sum-target)/[(sum-target)+used+n+idle] + 0.35*used/[(sum-target)+used+n+idle] + 0.15*1/n/[(sum-target)+used+n+idle] + 0.1*idle/[(sum-target)+used+n+idle]
```

##### 锁定策略
* 定期重新选择锁定节点

queueController 中的工作协程每隔 5 秒或 10 秒为队列寻找最合适的节点组合，
更新队列锁定的节点列表，并计算这些节点的空闲资源。


## 实现方式
### 控制器
在 queue_controller 中新增工作协程 reserveWorker，负责处理有预留需求的队列， 
包括查找和更新队列要锁定的节点信息，以及更新队列的预留状态。

![Workflow](./images/queue_reservation_lock_workfow.png)

###  插件
新增 node_reservation 插件以实现上述算法。

![Workflow](./images/queue_reservation_allocate_workflow.png)
