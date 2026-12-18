# 改进普通 Pod 对应的 PodGroup 所有者引用生成方式

## 背景
Volcano 调度器支持单独的 Pod、Deployment、CronJob、StatefulSet 等常规工作负载，也支持其他基于 CRD 的工作流。Volcano 控制器为这些普通 Pod 创建 PodGroup。对于独立 Pod，控制器将 PodGroup 的 `ownerReferences` 指向该 Pod。其他情况下，控制器沿用 Pod 的 `ownerReferences`。 

问题 [2143](https://github.com/volcano-sh/volcano/issues/2143) 描述了 Deployment 更新时的情况。每次更新都会新建 ReplicaSet，Volcano 控制器也会为它新建 PodGroup。多次更新后，一个 Deployment 就会留下多个 `Inqueue` 状态的 PodGroup。例如，同一个 Deployment 对应四个 PodGroup，其中三个处于 `Inqueue` 状态，一个处于 `Running` 状态，它们都会占用 `overcommit` 插件计算的资源预算。这显然不合理。

<table>
	<tr>
	    <th>Deployment</th>
	    <th>ReplicaSet</th>
	    <th>PodGroup</th>  
	</tr>
	<tr>
	    <td rowspan="4">deploy-with-volcano</td>
	    <td>deploy-with-volcano-7bd985746b</td>
	    <td>podgroup-4f5210d9-3cba-4a59-b61c-1b243f464708</td>
	</tr>
	<tr>
	    <td>deploy-with-volcano-7f95dd7984</td>
	    <td>podgroup-17fec14a-232c-4e1c-942e-e4d1289fc60b</td>
	</tr>
	<tr>
	    <td>deploy-with-volcano-fd9dd69b6</td>
	    <td>podgroup-5edaeb31-f16e-49c4-ac81-4aa331ea8f19</td>
	</tr>
	<tr>
	    <td>deploy-with-volcano-995f85c44</td>
	    <td>podgroup-0296521d-9dad-4d68-8abf-2d4b32f3bfbc</td>
	</tr>
</table>

先回顾 Volcano 控制器创建 PodGroup 的过程。

![set pg ownerreference original-process](./images/original-process.png) 

## 解决方案
Job、SparkApplication 等工作负载直接控制 Pod，可以将 Pod 的 `ownerReferences` 作为 PodGroup 的 `ownerReferences`。另一些工作负载通过中间资源控制 Pod，例如 Deployment 通过 ReplicaSet 控制 Pod，Workflow 也可通过其他资源控制 Pod。

Volcano 控制器将引入一个 ConfigMap，保存由 apiVersion、kind 和 adjust-level 组成的规则数组。apiVersion 和 kind 共同确定 GVK。adjust-level 是用于工作流场景的整数。 

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-controller-configmap
  namespace: volcano-system
data:
  volcano-controller.conf: |
    podgroup-level-rules:
    - apiversion: apps/v1                    
      kind: deployment
      adjust-level: 0
    - apiversion: batch/v1                    
      kind: job
      adjust-level: 0
    - apiversion: argoproj.io/v1alpha1                   
      kind: workflow
      adjust-level: -1
```

一个工作流包含多个 Job 或 Application，每个 Job 或 Application 又包含多个 Pod。此时 PodGroup 应对应 Job 或 Application 这一层。可以配置工作流的 GVK 和 `adjust-level: -1`，其中 -1 表示取该 GVK 的下一层作为 PodGroup 的所有者。


需要创建 PodGroup 时，控制器检查 Pod 的 `ownerReferences` 中的 apiVersion 和 kind 是否命中 ConfigMap 中的规则。若命中，就将该 `ownerReferences` 用作 PodGroup 的 `ownerReferences`。否则，通过 `dynamicClient` 递归检查上级资源的 `ownerReferences`，直至命中规则或找到最上层的 `ownerReferences`。
 
![set pg ownerreference workflow](./images/workflow.png) 

### DiscoveryClient 与 DynamicClient
从 `ownerReferences` 可以获取或构造 GVK，并取得所有者资源的名称。 
DiscoveryClient 用于发现 Kubernetes 资源，可将 GVK 映射为 GVR。有了 GVR 和所有者资源名称，就能通过 DynamicClient 读取所有者资源的 `ownerReferences`。

### RBAC


## 使用场景
ConfigMap 配置
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-controller-configmap
  namespace: volcano-system
data:
  volcano-controller.conf: |
    podgroupLevel:
    - apiversion: apps/v1                    
      kind: deployment
      adjust-level: 0
    - apiversion: argoproj.io/v1alpha1                   
      kind: workflow
      adjust-level: -1
```
### 1. 带有 scheduling.k8s.io/group-name 注解的独立 Pod
Pod 已有 scheduling.k8s.io/group-name 注解，控制器不会再为它创建 PodGroup。

### 2. 没有 scheduling.k8s.io/group-name 注解的独立 Pod
Pod 没有所有者引用，控制器将创建 PodGroup 并把所有者引用指向该 Pod。

### 3. 在 Argo 工作流中使用 Kubernetes Job
以如下 Argo 工作流为例。 
```
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: k8s-jobs-
spec:
  entrypoint: pi-tmpl
  templates:
  - name: pi-tmpl
    resource:                  
      action: create           
      successCondition: status.succeeded > 0
      failureCondition: status.failed > 3
      manifest: |              
        apiVersion: batch/v1
        kind: Job
        metadata:
          generateName: pi-job-
        spec:
          template:
            metadata:
              name: pi
            spec:
              containers:
              - name: pi
                image: perl
                command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
              restartPolicy: Never
          backoffLimit: 4
```
Workflow 创建 Job，Pod 的所有者引用指向 Job。由于 ConfigMap 中没有匹配 Workflow 或 Job 的规则，控制器最终会创建一个 PodGroup，并沿用 Pod 对 Job 的所有者引用。

### 4. Deployment 工作负载
Pod 的所有者引用指向 ReplicaSet，后者的所有者引用指向 Deployment。控制器逐级查找，发现 ReplicaSet 引用的 Deployment 命中 ConfigMap 规则，于是将这个 Deployment 设为 PodGroup 的所有者。
