## 设计动机

Volcano 支持统一调度微服务和批处理工作负载，兼容 Kubernetes 默认调度算法，并为两类工作负载提供丰富的调度策略。它适合在混部场景下统一调度不同类型的作业，提高资源利用率。

## 架构

Volcano Agent 支持云原生在线与离线工作负载混部。它以 DaemonSet 的形式运行在 Kubernetes 集群中，通过隔离 CPU、内存和网络资源并抑制资源争用，在提高集群资源利用率的同时保障在线业务的服务质量（QoS）。

![architecture](images/architecture.jpg)

### QoS 模型

|              QoS 等级              |                 典型场景                  |
| :---------------------------: | :------------------------------------------------------: |
|     LC（时延关键型）      | 要求独占 CPU 的时延关键型核心在线业务 |
| HLS（高度时延敏感型） |       对时延极为敏感的在线业务       |
|     LS（时延敏感型）     |      对时延敏感的准在线业务      |
|        BE（尽力而为型）        |    可容忍驱逐的离线 AI 或大数据作业    |

可以通过不同的 QoS 等级标识工作负载的优先级。为了与 Kubernetes 保持一致，这里不再单独定义 `priorityClass`。

### 功能

- 统一调度微服务、批处理作业等各类工作负载。
- 为在线和离线工作负载提供基于 QoS 的资源模型。
- CPU 突发允许容器短时超出 CPU 限额，避免在关键时刻受到限流。
- 动态资源超卖根据节点的实时 CPU 和内存利用率，动态计算可供离线作业使用的超卖资源量。
- 网络带宽隔离支持对整机的入方向带宽限速，保障在线业务的网络使用。

## 快速入门

### 准备工作

先按[安装指南](https://github.com/volcano-sh/volcano?tab=readme-ov-file#quick-start-guide)安装 Volcano，再用 kubectl 安装 Volcano Agent。该方式同时适用于 x86_64 与 arm64 架构。 

```shell
kubectl apply -f https://raw.githubusercontent.com/volcano-sh/volcano/master/installer/volcano-agent-development.yaml
```

检查 Volcano 各组件（包括 Agent）是否正常运行。

```shell
$ kubectl get po -n volcano-system
NAME                                   READY   STATUS      RESTARTS   AGE
volcano-admission-76bd985b56-fnpjg     1/1     Running     0          3d
volcano-admission-init-wmxc7           0/1     Completed   0          3d
volcano-agent-q85jn                    1/1     Running     0          3d
volcano-controllers-7655bb499f-gpg9l   1/1     Running     0          3d
volcano-scheduler-6bf4759c45-c666z     1/1     Running     0          3d
```

为节点添加 volcano.sh/oversubscription=true 和 volcano.sh/colocation=true 标签，启用节点级混部。

```
$ kubectl label node $node volcano.sh/oversubscription=true # replace $node with real node name in your kubernetes cluster.

$ kubectl label node $node volcano.sh/colocation=true # replace $node with real node name in your kubernetes cluster.
```

### CPU 突发使用教程

本例演示如何使用 CPU 突发及其带来的收益。

#### 通过 Pod 注解启用 CPU 突发

创建一个运行 Nginx 的 Deployment，通过 ClusterIP 类型的 Service 提供服务。Pod 上的 `volcano.sh/enable-quota-burst: "true"` 注解表示

该 Pod 已启用 CPU 突发。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
      annotations: 
        volcano.sh/enable-quota-burst: "true" # pod enabled cpu burst 
    spec:
      containers:
      - name: container-1
        image: nginx:latest
        resources:
          limits:
            cpu: "2"
          requests:
            cpu: "1"
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
  namespace: default
  labels:
    app: nginx
spec:
  selector:
    app: nginx
  ports:
    - name: http
      targetPort: 80
      port: 80
      protocol: TCP
  type: ClusterIP
```

#### 执行压测

使用 `wrk` 对 Nginx 应用施压。

```shell
wrk -H "Accept-Encoding: deflate, gzip" -t 2 -c 8 -d 120  --latency --timeout 2s http://$(kubectl get svc nginx -o jsonpath='{.spec.clusterIP}')
```

#### 检查 CPU 突发情况

查看 Pod 中容器的 CPU 限流状态。可以看到 `nr_bursts` 和 `burst_time` 都不为 0，而 `nr_throttled` 和 `throttled_time` 较小，说明 Pod 使用了突发 CPU 配额。

```shell
$ cat /sys/fs/cgroup/cpu/kubepods/burstable/podd2988e14-83bc-4d3d-931a-59f8a3174396/cpu.stat # replace nginx pod uid in your kubernetes cluster.
nr_periods 1210
nr_throttled 9
throttled_time 193613865
nr_bursts 448
burst_time 6543701690
```

若将 Pod 注解设为 `volcano.sh/enable-quota-burst=false` 以禁用 CPU 突发，再次压测后，`nr_throttled` 和 `throttled_time` 的值会比较大，说明 Pod 的 CPU 受到严格限流。此时 `nr_bursts` 和 `burst_time` 都为 0，说明没有发生 CPU 突发。

```shell
$ cat /sys/fs/cgroup/cpu/kubepods/burstable/podeeb542c6-b667-4da4-9ac9-86ced4e93fbb/cpu.stat #replace nginx pod uid in your kubernetes cluster.
nr_periods 1210
nr_throttled 488
throttled_time 10125826283
nr_bursts 0
burst_time 0
```

#### 使用限制

CPU 突发依赖 Linux 内核能力。宿主机需要使用 5.14 或更高版本的上游 Linux 内核，或使用支持该能力的发行版，例如 openEuler 22.03 SP2 及更高版本。

### 动态资源超卖使用教程

本例演示节点上的资源超卖能力，以及节点承压时的抑制和驱逐机制。示例节点配备 8 核 CPU 和 16 GB 内存。

#### 查看节点的超卖资源

以节点可分配资源减去实际用量，得到计算超卖额度的空闲资源。可超卖的 CPU 和内存分别表示为 `kubernetes.io/batch-cpu` 和 `kubernetes.io/batch-memory`，作为扩展资源上报到 node.Allocatable。在线业务使用常规资源，离线作业使用超卖资源，从而提高 Pod 部署密度和资源利用率。 

```shell
$ kubectl describe node $node # replace $node with real node name in your kubernetes cluster.
Allocatable:
  cpu:                         8
  ephemeral-storage:           33042054704
  hugepages-1Gi:               0
  hugepages-2Mi:               0
  kubernetes.io/batch-cpu:     7937 # oversubscription resource cpu, unit is milli cpu
  kubernetes.io/batch-memory:  14327175770 # oversubscription resource memory, utit is byte
  memory:                      15754924Ki
  pods:                        110
```

#### 部署在线业务和离线作业

通过注解 `volcano.sh/qos-level: "LC" or`、`volcano.sh/qos-level: "HLS"` 或 `volcano.sh/qos-level: "LS"` 标识在线业务。通过 `volcano.sh/qos-level: "BE"` 标识离线作业。离线作业只能使用超卖资源（kubernetes.io/batch-cpu 和 kubernetes.io/batch-memory）。本例为在线业务使用带 stress 工具的镜像，模拟业务压力上升。若无法拉取该镜像，可替换为其他包含 stress 的镜像。

```yaml
# online workload
apiVersion: apps/v1
kind: Deployment
metadata:
  name: online-demo
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: online-demo
  template:
    metadata:
      labels:
        app: online-demo
      annotations:
        volcano.sh/qos-level: "HLS" # identify online workloads
    spec:
      containers:
      - name: container-1
        image: polinux/stress
        imagePullPolicy: IfNotPresent
        command: ["stress", "--cpu", "7"] # perform cpu stress 
        resources:
          requests:
            cpu: 2
---
# offline workload
apiVersion: apps/v1
kind: Deployment
metadata:
  name: offline-demo
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: offline-demo
  template:
    metadata:
      labels:
        app: offline-demo
      annotations: 
        volcano.sh/qos-level: "BE" # identify offline workloads
    spec:
      containers:
      - name: container-1
        image: nginx:latest
        resources:
          requests:
            kubernetes.io/batch-cpu: 4000 # 4 core cpu
            kubernetes.io/batch-memory: 10737418240 # 10Gi memory
```

确认在线业务和离线作业都已运行。

```shell
$ kubectl get po
NAME                          READY   STATUS    RESTARTS   AGE
offline-demo-f59758bb-vlbp7   1/1     Running   0          6s
online-demo-9f9bbdb58-fljzs   1/1     Running   0          6s
```

#### 节点承压时的驱逐行为

Volcano Agent 与宿主机操作系统共同保障在线业务的 QoS。Agent 实时监测节点资源利用率，超过阈值就驱逐离线作业。CPU 默认阈值为 80%。对在线业务施加 7 核 CPU 的负载后，查看事件可以发现，离线作业约在 1 分钟后被驱逐。

```shell
$ kubectl get event | grep Evicted
69s         Warning   Evicted                   pod/offline-demo-785cff7f58-gwqwc    Evict offline pod due to cpu resource pressure
```

还可以看到，节点承压时可超卖的资源减少了。

```shell
$ kubectl describe node $node # replace $node with real node name in your kubernetes cluster.
Allocatable:
  cpu:                         8
  ephemeral-storage:           33042054704
  hugepages-1Gi:               0
  hugepages-2Mi:               0
  kubernetes.io/batch-cpu:     978 # oversubscription resource of cpu reduced.
  kubernetes.io/batch-memory:  14310391443
  memory:                      15754924Ki
  pods:                        110
```

发生驱逐时，Volcano Agent 还会给当前节点添加驱逐污点，防止新工作负载持续调入并加重压力。可以看到，新建的离线 Pod 受该污点影响，处于 Pending 状态。

```shell
$ kubectl get po
NAME                          READY   STATUS    RESTARTS   AGE
offline-demo-f59758bb-kwb54   0/1     Pending   0          58s
online-demo-9f9bbdb58-54fnx   1/1     Running   0          2m1s

$ kubectl describe po offline-demo-f59758bb-kwb54
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  69s   default-scheduler  0/1 nodes are available: 1 node(s) had taint {volcano.sh/offline-job-evicting: }, that the pod didn't tolerate.
```

停止在线业务以释放压力后，驱逐污点会被移除，Pod 可以正常调度。

#### 使用限制

Volcano Agent 为在线和离线工作负载定义了 QoS 资源模型，通过节点承压时驱逐离线作业，在应用层保障在线业务的 QoS。操作系统层面的 CPU 和内存隔离及抑制由宿主机内核保障。本文所述 Agent 仅适配 openEuler 22.03 SP2 及以上版本，请确认操作系统类型和版本。

### 网络带宽隔离使用教程

在线业务需要更多带宽时，离线作业可用的带宽会受到限制。网络带宽隔离有三个水位参数。

|             水位参数             |                         说明                          | 默认值 |
| :-------------------------------: | :----------------------------------------------------------: | :-----------: |
| `onlineBandwidthWatermarkPercent` | 在线带宽水位占节点基准带宽的百分比。<br/>onlineBandwidthWatermark = 节点基准带宽 × `onlineBandwidthWatermarkPercent` / 100 |      80       |
|   `offlineHighBandwidthPercent`   | 离线高水位占节点基准带宽的百分比。<br/>offlineHighBandwidth = 节点基准带宽 × `offlineHighBandwidthPercent` / 100<br/>当在线业务的带宽使用比例低于 `onlineBandwidthWatermarkPercent` 时，该值是离线作业的带宽上限。例如，节点带宽为 100 Mbps，`onlineBandwidthWatermarkPercent` = 80，`offlineHighBandwidthPercent` = 40。当在线业务使用的带宽小于 100 Mbps × 0.8 = 80 Mbps 时，离线作业最多可用 100 Mbps × 0.4 = 40 Mbps。 |      40       |
|   `offlineLowBandwidthPercent`    | 离线低水位占节点基准带宽的百分比。<br/>offlineLowBandwidth = 节点基准带宽 × `offlineLowBandwidthPercent` / 100<br/>当在线业务的带宽使用比例高于 `onlineBandwidthWatermarkPercent` 时，该值是离线作业的带宽上限。例如，节点带宽为 100 Mbps，`onlineBandwidthWatermarkPercent` = 80，`offlineLowBandwidthPercent` = 10。当在线业务使用的带宽大于 100 Mbps × 0.8 = 80 Mbps 时，离线作业最多可用 100 Mbps × 0.1 = 10 Mbps。 |      10       |

下图展示同一节点上在线业务与离线作业争用带宽时双方实际可用的带宽。

![network](./images/network.png)

#### 设置网络带宽 

本例演示在线业务如何限制离线作业的整机带宽。使用 `iperf` 工具模拟在线和离线工作负载的入方向网络流量。

为所有节点添加 `volcano.sh/network-bandwidth-rate` 注解，指定网络带宽速率。示例使用 1000 Mbps，请按实际环境修改，并将 `$node` 替换为实际节点名。

```shell
$ kubectl annotate node $node_name volcano.sh/network-bandwidth-rate=1000
```

#### 运行在线业务和离线作业

按如下容器命令运行在线 Deployment。将 `$node_ip` 替换为 Pod 可访问的某个节点 IP，并确认容器镜像中已安装 iperf。还需在 `$node_ip` 上执行 `iperf -s` 启动 iperf 服务，保证 Pod 能访问该服务。 

```shell
- command
  - /bin/sh
  - c
  - iperf -c $node_ip -i 1 -t 30 -f mb; echo finished...; sleep 1000000 
```

添加以下注解以标识在线业务。

```yaml
  annotations: 
    volcano.sh/qos-level: "HLS" # identify online workloads
```

运行离线 Deployment，在 Pod 模板中指定以下注解，

```yaml
  annotations: 
    volcano.sh/qos-level: "BE" # identify offline workloads
```

并按在线 Deployment 的方式指定容器命令。

```shell
- command
  - /bin/sh
  - c 
  - iperf -c $node_ip -i 1 -t 30 -f mb; echo finished...; sleep 1000000 
```

#### 查看日志

分别查看在线和离线 Pod 的日志。

在线 Pod 日志

```shell
Connecting to host 192.168.2.30, port 5201
[  5] local 192.168.2.115 port 58492 connected to 192.168.2.30 port 5201
[ ID] Interval           Transfer     Bandwidth         
[  5]   0.00-1.00   sec   118 MBytes  990 Mbits/sec 
[  5]   1.00-2.00   sec   106 MBytes  889 Mbits/sec 
[  5]   2.00-3.00   sec   107 MBytes  897 Mbits/sec 
[  5]   3.00-4.00   sec   107 MBytes  903 Mbits/sec 
[  5]   4.00-5.00   sec   107 MBytes  899 Mbits/sec
[  5]   5.00-6.00   sec   107 MBytes  902 Mbits/sec
[  5]   6.00-7.00   sec   705 MBytes  884 Mbits/sec
...
```

离线 Pod 日志

```shell
Connecting to host 192.168.2.30, port 5201
[  5] local 192.168.2.115 port 44362 connected to 192.168.2.30 port 5201
[ ID] Interval           Transfer     Bandwidth         
[  5]   0.00-1.00   sec   8 MBytes  70 Mbits/sec 
[  5]   1.00-2.00   sec   12 MBytes  102 Mbits/sec 
[  5]   2.00-3.00   sec   11 MBytes  98 Mbits/sec 
[  5]   3.00-4.00   sec   11 MBytes  99 Mbits/sec 
[  5]   4.00-5.00   sec   11 MBytes  99 Mbits/sec
[  5]   5.00-6.00   sec   11 MBytes  97 Mbits/sec
[  5]   6.00-7.00   sec   11 MBytes  98 Mbits/sec
...
```

可以看到，当在线 Pod 的带宽占比超过节点的 `onlineBandwidthWatermarkPercent` 时，离线 Pod 可以使用约 10% 的节点带宽。

## 高级设置

### 功能开关

混部功能在节点上有统一开关。节点带有 volcano.sh/oversubscription=true 或 volcano.sh/colocation=true 标签即表示启用混部。移除这两个标签可关闭全部混部功能。各项混部功能仅在节点带有相应标签时生效。

- 若只需要在线与离线混部，无需资源超卖，只需设置节点标签 volcano.sh/colocation="true"。
- 若同时需要混部和资源超卖，应设置节点标签 volcano.sh/oversubscription=true。

默认情况下，名为 `volcano-agent-configuration` 的 ConfigMap 位于 `volcano-system` 命名空间，保存 Volcano Agent 的全部配置。

CPU 突发、动态资源超卖和网络带宽隔离都有独立开关。修改该命名空间中的 ConfigMap `volcano-agent-configuration` 即可分别启用或禁用这些功能。

enable 字段为 true 时启用 CPU 突发，为 false 时禁用。

```json
"cpuBurstConfig":{
   "enable": true 
}
```

enable 字段为 true 时启用动态资源超卖，为 false 时禁用。

```json
"overSubscriptionConfig":{
   "enable": true,
}
```

enable 字段为 true 时启用网络带宽隔离，为 false 时禁用。

```json
"networkQosConfig":{
   "enable": true,
}
```

### CPU 突发

Pod 启用 CPU 突发后，容器最多可获得与其 CPU 限额相等的额外突发配额。若大量 Pod 同时使用突发 CPU，就会发生 CPU 争用，影响 CFS 调度。可以通过 Pod 注解 `volcano.sh/quota-burst-time` 自定义突发额度。例如，容器的 CPU 限额为 4 核时，Volcano Agent 将容器 cgroup 的 `cpu.cfs_quota_us` 设为 400000（CFS 基本周期为 100000，4 核即 4 × 100000 = 400000）。这意味着容器短时最多可额外使用 4 核。若设置 volcano.sh/quota-burst-time=200000，短时最多只能额外使用 2 核。

```yaml
annotations: 
  volcano.sh/quota-burst-time: "200000"
```

### 动态资源超卖

默认仅根据 Pod 的资源用量计算超卖资源和判断是否驱逐离线作业。若还需考虑节点系统自身的资源用量，请设置 Volcano Agent 的 `--include-system-usage=true` 参数。

为了避免节点压力过大，Volcano Agent 通过超卖比例决定空闲资源中有多少可以超卖。可通过 `--oversubscription-ratio` 参数调整，默认值为 60，即超卖 60% 的空闲资源。设置 `--oversubscription-ratio=100` 则可超卖全部空闲资源。

节点承压时，Volcano Agent 会驱逐离线作业。在 ConfigMap volcano-agent-configuration 中可配置驱逐阈值。`"evictingCPUHighWatermark":80` 表示节点 CPU 利用率持续一段时间超过 80% 时触发驱逐，驱逐期间该节点不接收新的 Pod。`"evictingCPULowWatermark":30` 表示当 CPU 利用率低于 30% 时恢复调度。`evictingMemoryHighWatermark` 和 `evictingMemoryLowWatermark` 分别表示内存的驱逐高水位和恢复低水位。

```json
"evictingConfig":{
  "evictingCPUHighWatermark": 80,
  "evictingMemoryHighWatermark": 60,
  "evictingCPULowWatermark": 30,
  "evictingMemoryLowWatermark": 30
}
```

### 网络带宽隔离

修改 ConfigMap `volcano-agent-configuration` 可调整在线与离线带宽水位。`qosCheckInterval` 表示 Volcano Agent 监测带宽水位的时间间隔，请谨慎修改。

```json
 "networkQosConfig":{  
   "enable": true,  
   "onlineBandwidthWatermarkPercent": 80,  
   "offlineHighBandwidthPercent":40,  
   "offlineLowBandwidthPercent": 10,
   "qosCheckInterval": 10000000
 }
```
