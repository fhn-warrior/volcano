# 重调度

@[Thor-wl](https://github.com/Thor-wl)，2021 年 12 月 25 日

## 设计动机
如 [Issue 1777](https://github.com/volcano-sh/volcano/issues/1777) 所述，以下原因使**重调度** 
十分重要。
* 调度策略不合理以及作业生命周期动态变化，导致资源利用率不均衡。
* 节点状态发生变化，例如增删节点、污点或亲和性配置发生变化。

为重新平衡集群各节点的资源利用率，希望实现以下目标。
* 根据真实资源利用率重调度 Pod，减少对资源请求量的依赖。
* 支持自定义重调度策略。

## 设计方案
### 工作流程
1. 使用过滤器链筛选可能被驱逐的资源，例如按队列
和标签过滤。
2. 依次执行重调度策略，筛出需要驱逐的资源。
3. 驱逐与这些资源关联的 Pod。
4. 周期性地执行上述流程。

### 资源过滤器
* 队列过滤器

  `Queue filtering` 根据指定的队列筛选资源。后续重调度流程只处理筛选结果。

* 标签过滤器

  `Label Filter` 按指定标签筛选 Pod。后续重调度流程只处理筛选结果。

### 重调度策略
* 仅离线负载（OfflineOnly）

    `OfflineOnly`（简称 `OLO`）仅选择带有
`preemptable: true` 注解的离线负载，并只对它们进行重调度。

* 低优先级优先（LowPriorityFirst）

    `LowPriorityFirst`（简称 `LPF`）按优先级对工作负载排序，优先重调度 
优先级低的 Pod。

* 短运行时间优先（ShortLifeTimeFirst）

  `ShortLifeTimeFirst`（简称 `SLTF`）按运行时长对工作负载排序，运行时间最短的 Pod 
最先被重调度。该策略能减少对长时间运行任务的干扰。

* 大请求优先（BigObjectFirst）

    `BigObjectFirst`（简称 `BOF`）选出请求**主导资源**最多的工作负载，
优先重调度这些负载。这有助于提高系统吞吐量，避免小型工作负载长期等不到资源。

* 多副本优先（MoreReplicasFirst）
  
    `MoreReplicasFirst`（简称 `MRF`）按副本数量排序，副本最多的工作负载
最先被重调度。该策略适合 `gang scheduling`，因为它会考虑 Volcano 作业中 `minAvailable` 
所要求的最小可用成员数。

* 其他
    实现[策略配置与调度策略](https://github.com/kubernetes-sigs/descheduler#policy-and-strategies)中列出的方案， 
这些方案来自 [Descheduler](https://github.com/kubernetes-sigs/descheduler)。

### 指标
重调度策略做决策时都会参考 `Prometheus` 提供的指标。Volcano 会 
查看节点的实际资源利用率和 Pod 分布，避免只按资源请求量判断。基础采集项包括 `CPU` 和 
`Memroy`，还可扩展至 `GPU` 等其他资源。

## 实现方案（Beta）
```yaml
## Configuration Option 
actions: "enqueue, allocate, backfill, shuffle"  ## add 'shuffle' at the end of the actions
tiers:
  - plugins:
      - name: priority
      - name: gang
      - name: conformance
      - name: rescheduling       ## rescheduling plugin
        arguments:
          interval: 5m           ## optional, the strategies will be called in this duration periodically. 5 minutes by default.
          metricsPeriod: 5m      ## optional, the metrics will be used during this plugin. 5 minutes by default.
          strategies:            ## required, strategies working in order
            - name: offlineOnly
            - name: lowPriorityFirst
            - name: lowNodeUtilization
              params:
                thresholds:
                  "cpu" : 20
                  "memory": 20
                  "pods": 20
                targetThresholds:
                  "cpu" : 50
                  "memory": 50
                  "pods": 50
          queueSelector:         ## optional, select workloads in specified queues as potential evictees. All queues by default.
            - default
            - test-queue
          labelSelector:         ## optional, select workloads with specified labels as potential evictees. All labels by default.
            business: offline
            team: test
  - plugins:
      - name: overcommit
      - name: drf
      - name: predicates
      - name: proportion
      - name: nodeorder
      - name: binpack
```

实现概要
* 加载并解析用户的重调度配置。
* 根据 `Prometheus` 采集的指标更新缓存。
* 新增 shuffle 动作，实现上述工作流程。
* 新增 rescheduling 插件，实现上述策略。

计划在 v1.6 中实现以下功能。
* 支持解析配置。
* 实现 shuffle 动作以支持重调度流程。
* 实现 rescheduling 插件的基本框架。
* 实现 [LowNodeUtilization](https://github.com/kubernetes-sigs/descheduler#lownodeutilization) 策略。
* 根据 `Prometheus` 提供的指标执行重调度。

后续计划实现以下功能。
* 上文列出的其他策略。
* 资源过滤器

<a id="todo"></a>

## 待办事项
* 确保重调度的 Pod 不会再次分配到原节点或其他不合适的节点。

## 参考资料
* [kubernetes-sigs/descheduler](https://github.com/kubernetes-sigs/descheduler)
* [prometheus/prometheus](https://github.com/prometheus/prometheus)
