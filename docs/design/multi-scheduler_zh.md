# 多调度器协作

## 背景
集群中可能存在多个调度器，分别负责不同的工作负载。例如，由默认调度器处理系统守护进程，Volcano 调度器处理业务负载。
多个调度器并行工作时，容易出现资源冲突。

## 设计动机

- 将 Pod 划分到不同的资源组，为每个资源组指定调度器。
- 避免多个调度器并行工作时发生资源冲突。
## 设计方案

要划分集群资源，用户需要为集群节点设置污点和标签，并为 Pod 配置对应的 tolerations 和 nodeSelector。这需要手工修改大量 YAML 文件。 
为减少用户操作，Volcano 自动完成 Pod 侧的配置，在 Volcano 准入组件中新增一个 MutatingAdmissionWebhook 来实现这一功能。

### 新增 ConfigMap（volcano-admission-configmap）

ConfigMap 定义若干资源组，每个资源组包含以下内容。
- Pod 的识别信息。Volcano 支持以下两个字段。
  - 命名空间字段
  - 注解字段
- 需要由 Volcano 补充的 Pod 配置。下列字段都是可选的，用户可以根据应用场景设置。
  - 容忍度（Tolerations） 
  - 亲和性（Affinity）
  - 节点选择器（NodeSelector）
  - 调度器名称（SchedulerName）

如果未配置 object 字段，会填入如下默认值。
````
- resourceGroup: XXX                   
  object:
    key: annotation                             # set the field and the value to be matched
    value:
    - "volcano.sh/resource-group: XXX"          # XXX is the value in resourceGroup field
````

例如
````
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-admission-configmap
  namespace: volcano-system
data:
  volcano-admission.conf: |
    resourceGroups:
    - resourceGroup: management                    # set the resource group name
      object:
        key: namespace                             # set the field and the value to be matched
        value:
        - mng-ns-1
      schedulerName: default-scheduler             # set the scheduler for patching
      tolerations:                                 # set the tolerations for patching
      - effect: NoSchedule
        key: taint
        operator: Exists
      labels:
        volcano.sh/nodetype: management           # set the nodeSelector for patching
    - resourceGroup: cpu
      object:
        key: annotation
        value:
        - "volcano.sh/resource-group: cpu"
      schedulerName: volcano
      labels:
        volcano.sh/nodetype: cpu
    - resourceGroup: gpu                          # if the object is unsetted, default is:  the key is annotation,
      schedulerName: volcano                      # the annotation key is fixed and is "volcano.sh/resource-group", The corresponding value is the resourceGroup field
      labels:
        volcano.sh/nodetype: gpu
    - resourceGroup: fixed                        # if the object is unsetted, default is:  the key is annotation,
      schedulerName: volcano                      # the annotation key is fixed and is "volcano.sh/resource-group", The corresponding value is the resourceGroup field
      object:
        key: annotation
        value:
        - "volcano.sh/resource-group-job-role: master"
      # set the affinity for patching, the format is a json string.
      affinity: "{\"nodeAffinity\":{\"requiredDuringSchedulingIgnoredDuringExecution\":{\"nodeSelectorTerms\":[{\"matchExpressions\":[{\"key\":\"volcano.sh/nodetype\",\"operator\":\"In\",\"values\":[\"fixed\"]}]}]}}}"
````

### Pod 的变更流程 
![](./images/pod-webhook-mutate.png)

若 Pod 同时命中多个资源组，Volcano 会按顺序匹配资源组。


## 用法
### 场景一 
默认调度器负责系统守护进程，Volcano 调度器负责业务负载。
集群配置如下。

|节点| 标签 | 污点|
|----|-----|-----|
|node1| volcano.sh/nodetype: management| management-taint:NoSchedule|
|node2| 无| 无|

|Pod | 类型 | 命名空间|
|----|----|----|
|deployment-A|deployment| mng-ns-1| 
|volcano-job-B|Volcano Job | default|

1. 编辑 volcano-admission-configmap 
````
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-admission-configmap
  namespace: volcano-system
data:
  volcano-admission.conf: |
    resourceGroups:
    - resourceGroup: management                    # set the resource group name
      object:
        key: namespace                             # set the field and the value to be matched
        value:
        - mng-ns-1
      schedulerName: default-scheduler             # set the scheduler for patching
      tolerations:                                 # set the tolerations for patching
      - effect: NoSchedule
        key: management-taint
        operator: Exists
      labels:
        volcano.sh/nodetype: management           # set the nodeSelector for patching
````

2. 提交 deployment-A 和 volcano-job-B

3. 查看 Deployment 的 Pod 
 
````
deployment-A:
....
nodeSelector:
  volcano.sh/nodetype: management
...
schedulerName: default-scheduler
...
tolerations:
  - effect: NoSchedule
    key: management-taint
    operator: Exists
    
volcano-job-B:
....
  <none>
....
````
4. 检查 Pod 的调度结果。deployment-A 的 Pod 调度到 node1，volcano-job-B 的 Pod 调度到 node2。

````
The pod in deployment-A is scheduled to node1.
the pod in volcano-job-B is scheduled to node2.
````

### 场景二 

集群配置如下。

|节点|标签|
|----|-----|
|node1| volcano.sh/nodetype: cpu|
|node2| volcano.sh/nodetype: gpu|

|Volcano Job | 注解|
|----|----|
|job-A|volcano.sh/resource-group: cpu| 
|job-B|volcano.sh/resource-group: gpu|

1. 编辑 volcano-admission-configmap
````
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-admission-configmap
  namespace: volcano-system
data:
  volcano-admission.conf: |
    resourceGroups:
    - resourceGroup: cpu
      object:
        key: annotation
        value:
        - "volcano.sh/resource-group: cpu"
      schedulerName: volcano
      labels:
        volcano.sh/nodetype: cpu
    - resourceGroup: gpu                          
      schedulerName: volcano                 
      labels:
        volcano.sh/nodetype: gpu
````
2. 提交 job-A 和 job-B

3. 检查 Pod 信息 

````
job-A:
....
nodeSelector:
   volcano.sh/nodetype: cpu
...
schedulerName: volcano
....

job-B:
....
nodeSelector:
   volcano.sh/nodetype: gpu
...
schedulerName: volcano
....
 ````
4. 检查 Pod 的调度结果。job-A 的 Pod 调度到 node1，job-B 的 Pod 调度到 node2。

````
The pod in job-A is scheduled to node1.
The pod in job-B job is scheduled to node2.
````

### 场景三 

集群配置如下。

|节点|标签|
|----|-----|
|node1| volcano.sh/nodetype: fixed|
|node2| 无| 无|

|Volcano Job | 注解|
|----|----|
|job-A|volcano.sh/resource-group-job-role: master| 
|job-B|无|

1. 编辑 volcano-admission-configmap
````
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-admission-configmap
  namespace: volcano-system
data:
  volcano-admission.conf: |
    resourceGroups:
    - resourceGroup: fixed                        # if the object is unsetted, default is:  the key is annotation,
      schedulerName: volcano                      # the annotation key is fixed and is "volcano.sh/resource-group", The corresponding value is the resourceGroup field
      object:
        key: annotation
        value:
        - "volcano.sh/resource-group-job-role: master"
      # set the affinity for patching, the format is a json string.
      affinity: "{\"nodeAffinity\":{\"requiredDuringSchedulingIgnoredDuringExecution\":{\"nodeSelectorTerms\":[{\"matchExpressions\":[{\"key\":\"volcano.sh/nodetype",\"operator\":\"In\",\"values\":[\"fixed\"]}]}]}}}"
````
2. 提交 job-A 和 job-B

3. 检查 Pod 信息 

````
job-A:
....
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: volcano.sh/nodetype
          operator: In
          values:
          - fixed
...
schedulerName: volcano
....

job-B:
....
...
schedulerName: volcano
....
 ````
4. 检查 Pod 的调度结果。job-A 的 Pod 调度到 node1，job-B 的 Pod 可以调度到 node1 或 node2。

````
The pod in job-A is scheduled to node1.
The pod in job-B job is scheduled to node1/node2.
````

<a id="note"></a>

## 注意事项

启用这一功能可能修改 Pod 信息，并影响资源利用率。
- 划分集群资源可能降低资源利用率。
- 该功能会在 Pod 中补充 tolerations 和 nodeSelector 等信息。

