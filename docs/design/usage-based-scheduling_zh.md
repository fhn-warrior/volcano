# 基于实际使用率的调度
@william-wang，2022 年 2 月 16 日

## 设计动机
当时调度 Pod 主要依据资源请求量和节点可分配资源，没有考虑节点的实际用量。这会造成计算节点间的资源利用率不均衡。实际利用率很高但资源分配率较低的节点仍可能接收新 Pod。用户希望各节点的实际资源利用率更加均衡。

## 设计范围
### 本次设计范围
* 支持按节点实际资源使用率调度。
* 过滤使用率超过用户设置阈值的节点。
* 按节点使用率确定优先级，将 Pod 调度到使用率较低的节点。

### 不在本次设计范围内
* 本项目暂不考虑资源超卖。
* 节点 GPU 使用率不在本次设计范围内。

## 设计方案 

### 调度器缓存
调度器缓存在独立的 goroutine 中访问 Prometheus、Elasticsearch 等指标源，收集和聚合节点使用率指标。基于使用率的调度插件以及重调度等其他插件使用缓存中的节点数据。结构体定义如下。 
```
type NodeUsage struct {
    MetricsTime time.Time
    cpuUsageAvg map[string]float64
    memUsageAvg map[string]float64
}

type NodeInfo struct {
    …
    ResourceUsage NodeUsage
}
```

### 基于使用率的调度插件

* PredictFn() 过滤使用率超过用户设定阈值的节点。
* NodeOrder() 按节点实时使用率确定节点优先级。
* Preemptable() 允许使用率较低节点上的 Pod 抢占使用率较高节点上的 Pod。

### 调度器配置
```
actions: "enqueue, allocate, backfill"  
tiers:
  - plugins:
      - name: priority
      - name: gang
      - name: conformance
      - name: usage  # usage based scheduling plugin
        enablePredicate: false  # If the value is false, new pod scheduling is not disabled when the node load reaches the threshold. If the value is true or left blank, new pod scheduling is disabled.
        arguments:
          usage.weight: 5
          cpu.weight: 1
          memory.weight: 1
          thresholds:
            cpu: 80    # The actual CPU load of a node reaches 80%, and the node cannot schedule new pods.
            mem: 70    # The actual Memory load of a node reaches 70%, and the node cannot schedule new pods.
  - plugins:
      - name: overcommit
      - name: drf
      - name: predicates
      - name: proportion
      - name: nodeorder
      - name: binpack
metrics:                               # metrics server related configuration
  type: prometheus                     # Optional, The metrics source type, prometheus by default, support "prometheus", "prometheus_adapt" and "elasticsearch"
  address: http://192.168.0.10:9090    # Mandatory, The metrics source address
  interval: 30s                        # Optional, The scheduler pull metrics from Prometheus with this interval, 30s by default
  tls:                                 # Optional, The tls configuration
    insecureSkipVerify: "false"        # Optional, Skip the certificate verification, false by default
  elasticsearch:                       # Optional, The elasticsearch configuration
    index: "custom-index-name"         # Optional, The elasticsearch index name, "metricbeat-*" by default
    username: ""                       # Optional, The elasticsearch username
    password: ""                       # Optional, The elasticsearch password
    hostnameFieldName: "host.hostname" # Optional, The elasticsearch hostname field name, "host.hostname" by default
  ```

### 如何进行节点预选
插件允许用户配置 5 分钟内的 CPU 和内存平均使用率阈值。
使用率超过 `CpuUsageAvg.5m` 或 `MemUsageAvg.5m` 的节点将被过滤。未配置阈值时，节点直接进入优先级评分阶段。
5 分钟平均使用率是典型取值。将来可按需增加其他时间窗口的阈值。配置键格式为 `CpuUsageAvg.<period>`，例如 `CpuUsageAvg.1h`。 

### 如何确定节点优先级
判断应优先把 Pod 分配到哪个节点时，需要综合考虑几个因素。首先是节点在一段时间内（例如 5 分钟）的平均使用率。使用率最低的节点在这一项上得分最高。 

第二个因素是节点使用率在一段时间内的波动曲线。
假设两个节点的平均使用率接近，一个波动较大，另一个波动较小（如下表中的 `node1`）。此时 `node1` 比 `node2` 更有可能获得高分，有助于降低高峰时段节点过载的风险。

第三个因素是资源维度。以下表为例，如果等待调度的 Pod 对计算能力敏感，将其调度到内存用量占比较高的 `node2` 更合适。可以考虑用 DRF 计算 Pod 和各节点的 CPU、内存、GPU 份额，再选择最佳匹配。

最后，需要用模型按权重平衡各因素，计算节点最终得分。Alpha 版本仅考虑 CPU 使用率。

| 考虑因素                   | node1           | node2            |
| ----                      | ----            | ---              |
| 使用率                     | CPU 80%         | CPU 78%          |
| 使用率波动曲线   | 5               | 40               |
| 资源维度        | CPU 80%，内存 20%| CPU 20%，内存 80% |
| ...                       |   ...           |    ...           |
|                           |                 |                  |

### 不同监控系统的配置与使用
Volcano 可从 Prometheus、Custom Metrics API 和 Elasticsearch 获取使用率监控数据。其中 Custom Metrics API 对应的配置类型为 "prometheus_adapt"。

**建议使用 Custom Metrics API 模式，由 Prometheus Adapter 提供监控指标。**

#### 自定义指标 API（Custom Metrics API）
确保集群正确安装了 Prometheus Adapter，且自定义指标 API 可用。
设置自定义指标信息。需添加以下规则，详情见[指标发现与展示配置](https://github.com/kubernetes-sigs/prometheus-adapter/blob/master/docs/config.md#metrics-discovery-and-presentation-configuration)。
```
rules:
    - seriesQuery: '{__name__=~"node_cpu_seconds_total"}'
      resources:
        overrides:
          instance:
            resource: node
      name:
        matches: "node_cpu_seconds_total"
        as: "node_cpu_usage_avg"
      metricsQuery: avg_over_time((1 - avg (irate(<<.Series>>{mode="idle"}[5m])) by (instance))[10m:30s])
    - seriesQuery: '{__name__=~"node_memory_MemTotal_bytes"}'
      resources:
        overrides:
          instance:
            resource: node
      name:
        matches: "node_memory_MemTotal_bytes"
        as: "node_memory_usage_avg"
      metricsQuery: avg_over_time(((1-node_memory_MemAvailable_bytes/<<.Series>>))[10m:30s])
```
调度器配置示例
```
actions: "enqueue, allocate, backfill"  
tiers:
  - plugins:
      - name: priority
      - name: gang
      - name: conformance
      - name: usage  # usage based scheduling plugin
        enablePredicate: false  # If the value is false, new pod scheduling is not disabled when the node load reaches the threshold. If the value is true or left blank, new pod scheduling is disabled.
        arguments:
          usage.weight: 5
          cpu.weight: 1
          memory.weight: 1
          thresholds:
            cpu: 80    # The actual CPU load of a node reaches 80%, and the node cannot schedule new pods.
            mem: 70    # The actual Memory load of a node reaches 70%, and the node cannot schedule new pods.
  - plugins:
      - name: overcommit
      - name: drf
      - name: predicates
      - name: proportion
      - name: nodeorder
      - name: binpack
metrics:                               # metrics server related configuration
  type: prometheus_adaptor               # Optional, The metrics source type, prometheus by default, support "prometheus", "prometheus_adaptor" and "elasticsearch"
  interval: 30s                        # Optional, The scheduler pull metrics from Prometheus with this interval, 30s by default
  ```

#### Prometheus
调度器配置示例
```
actions: "enqueue, allocate, backfill"  
tiers:
  - plugins:
      - name: priority
      - name: gang
      - name: conformance
      - name: usage  # usage based scheduling plugin
        enablePredicate: false  # If the value is false, new pod scheduling is not disabled when the node load reaches the threshold. If the value is true or left blank, new pod scheduling is disabled.
        arguments:
          usage.weight: 5
          cpu.weight: 1
          memory.weight: 1
          thresholds:
            cpu: 80    # The actual CPU load of a node reaches 80%, and the node cannot schedule new pods.
            mem: 70    # The actual Memory load of a node reaches 70%, and the node cannot schedule new pods.
  - plugins:
      - name: overcommit
      - name: drf
      - name: predicates
      - name: proportion
      - name: nodeorder
      - name: binpack
metrics:                               # metrics server related configuration
  type: prometheus                     # Optional, The metrics source type, prometheus by default, support "prometheus", "prometheus_adaptor" and "elasticsearch"
  address: http://192.168.0.10:9090    # Mandatory, The metrics source address
  interval: 30s                        # Optional, The scheduler pull metrics from Prometheus with this interval, 30s by default
  ```

### Elasticsearch
调度器配置
```
actions: "enqueue, allocate, backfill"  
tiers:
  - plugins:
      - name: priority
      - name: gang
      - name: conformance
      - name: usage  # usage based scheduling plugin
        enablePredicate: false  # If the value is false, new pod scheduling is not disabled when the node load reaches the threshold. If the value is true or left blank, new pod scheduling is disabled.
        arguments:
          usage.weight: 5
          cpu.weight: 1
          memory.weight: 1
          thresholds:
            cpu: 80    # The actual CPU load of a node reaches 80%, and the node cannot schedule new pods.
            mem: 70    # The actual Memory load of a node reaches 70%, and the node cannot schedule new pods.
  - plugins:
      - name: overcommit
      - name: drf
      - name: predicates
      - name: proportion
      - name: nodeorder
      - name: binpack
metrics:                               # metrics server related configuration
  type: elasticsearch                  # Optional, The metrics source type, prometheus by default, support "prometheus", "prometheus_adaptor" and "elasticsearch"
  address: http://192.168.0.10:9090    # Mandatory, The metrics source address
  interval: 30s                        # Optional, The scheduler pull metrics from Prometheus with this interval, 30s by default
  tls:                                 # Optional, The tls configuration
    insecureSkipVerify: "false"        # Optional, Skip the certificate verification, false by default
  elasticsearch:                       # Optional, The elasticsearch configuration
    index: "custom-index-name"         # Optional, The elasticsearch index name, "metricbeat-*" by default
    username: ""                       # Optional, The elasticsearch username
    password: ""                       # Optional, The elasticsearch password
    hostnameFieldName: "host.hostname" # Optional, The elasticsearch hostname field name, "host.hostname" by default
  ```
