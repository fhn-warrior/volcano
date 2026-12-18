# 网络拓扑感知调度

作者 William Wang、Peng Gu、Kevin Wang、Klaus Ma、Xuzheng Chang

# 设计动机

大语言模型训练中的模型并行需要交换大量数据，对网络吞吐量要求很高，网络往往成为瓶颈。数据中心可能同时使用 IB、RoCE、NVSwitch 等网络，每种网络都可能包含多层交换机，各层的吞吐量和时延不同。用户希望把工作负载放在吞吐量最高、时延最低的性能域中，加快训练时的数据交换。

## 场景一

1. 训练作业每个 Pod 使用 8 张 GPU，共约 3,000（或 5,000）个 Pod。  
   例如 MPI、PyTorch 等。  
2. 1 块 BF3、8 块 CX7、8 张 H100。

![network topology usecase1](images/network-topology-aware/network-topology-usecase1.png)

3. 调度时优先把全部 Pod 放在同一个一级拓扑域中。若节点不足，再尝试把它们放在同一个二级拓扑域中。  
4. 此场景还需要 Gang 调度，保证所有 Pod 都能开始工作。 

## 场景二

1. 大模型训练作业每个 Pod 使用 16 张 NPU，每个作业包含 3,000 个 Pod。

![network topology usecase2](images/network-topology-aware/network-topology-usecase2.png)

2. 网络有 VPC、RoCE 和 HCCS 三个控制平面。  
3. 需要对作业内的 Pod 分组。同组 Pod 执行张量并行，对组内网络带宽的要求更高。  
![network topology usecase3](images/network-topology-aware/network-topology-usecase3.png)

4. 同组 Pod 需要调度到 HCCS 拓扑域中。  
5. 优先将整组 Pod 放在同一个 HCCS 拓扑域。节点不足时依次尝试 RoCE 拓扑域和 VPC 拓扑域。  
6. 此场景要求支持 Gang 调度，以确保所有 Pod 都能开展工作。

# 设计范围

本次涵盖的功能

* 支持定义和管理 Clos 网络拓扑。  
* 支持 Volcano Job 的网络拓扑感知调度。  
* 支持 Spine-Leaf（脊叶）网络。

# 功能详解

### 网络拓扑管理

方案一，使用标签描述网络拓扑。上游已有相关提案。  
缺点 
* 根据拓扑信息构造树较为复杂。  

方案二，使用 CRD 描述网络拓扑。Volcano 中的 NetworkTopology 供调度插件使用。

- 标签 → NetworkTopology   
- REST API（NV、HW）→ NetworkTopology
- 系统文件 → NetworkTopology

优点 
  * 更便于调试。  
  * 工程师无需自行构造拓扑树。   
  * 调度器使用的拓扑与工程师看到的拓扑一致。

* 调度器以外的组件也能使用该自定义资源。

#### 网络拓扑定义

`HyperNode` 是由一组节点或子性能域构成的性能域。同一 HyperNode 内的网络带宽和时延一致。这个 CRD 用于描述 Kubernetes 集群的网络拓扑。

`Tier` 用于区分性能域，同一层级的带宽和时延相同。层级数值越小，带宽越高。例如，计算网络和存储网络可以属于不同层级。计算网络内部也可能有多级脊交换机和叶交换机，每一级都可表示为一个层级。

```go
type HyperNode struct {
  metav1.TypeMeta `json:”,inline”`
  metav1.ObjectMeta `json:”metadata, omitempty”`

  Spec HyperNodeSpec `json:”spec”`
  Status HyperNodeStatus `json:”status”`
}

type HyperNodeSpec struct {
  tier string	`json:"tier,omitempty"`
  members []MemberSpec	`json:"members,omitempty"`
}

type MemberSpec struct {
  name string	`json:"name,omitempty"`
  type string	`json:"type,omitempty"`
}

type HyperNodeStatus struct {
  ……
}

```

下面给出两个示例。

示例一  
下图是一棵脊叶拓扑树，三级交换机连接了 8 个节点。
![network topology example1](images/network-topology-aware/network-topology-example1.png)

```yaml
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: s0
spec:
  tier: 1
  members:
  - name: node0
    name: node1
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: s1
spec:
   tier: 1
   members:
    name: node2
    name: node3
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: s2
spec:
   tier: 1
   members:
    name: node4
    name: node5
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: s3
spec:
   tier: 1
   members:
    name: node6
    name: node7
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: s4
spec:
   tier: 2
   members:
    name: s0
    name: s1
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: s5
spec:
   tier: 2
   members:
    name: s2
    name: s3
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: s6
spec:
   tier: 3
   members:
    name: s4
    name: s5

```

示例二  
一个 Kubernetes 集群中有 roce-network0 和 roce-network1 两个 RoCE 网络。每个 RoCE 网络包含两个 NVLink 网络，每个 NVLink 网络连接 4 台主机。对应的自定义资源如下。
![network topology example2](images/network-topology-aware/network-topology-example2.png)

```yaml
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: roce-network0
spec:
tier: 2
  members:
  - name: nvlink-network0
    type: HyperNode
  - name: nvlink-network1
    type: HyperNode
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: roce-network1
spec:
  tier: 2
  members:
  - name: nvlink-network2
    type: HyperNode
  - name: nvlink-network3
    type: HyperNode
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: nvlink_network-0
spec:
  tier: 1
  members:
  - name: node1
    type: Node
    name: node2
    type: Node
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: nvlink_network-1
spec:
  tier: 1
  members:
  - name: node3
    type: Node
    name: node4
    type: Node
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: nvlink_network-2
spec:
  tier: 1
  members:
  - name: node5
    type: Node
    name: node6
    type: Node
---
version: topology.volcano.sh/v1alpha1
kind: HyperNode
name: nvlink_network-3
spec:
  tier: 1
  members:
  - name: node7
    type: Node
    name: node8
    type: Node
```

#### 网络拓扑的生成与更新

* **网络拓扑发现与探测工具**通过分析标签、系统文件或硬件厂商的 API 生成网络拓扑自定义资源。社区将提供根据标签生成自定义资源的工具。  
![network topology generation](images/network-topology-aware/nework-topology-generation.png)    

### 作业管理

HyperJob 是管理一组同构 Volcano Job 的 API，可与 HyperNode、SuperPod 配合，优化大模型训练。部分训练需要多个 VCJob 协同完成。发生异常时，用户可以单独重启一个 VCJob，其他作业继续运行。这种隔离有助于提高训练效率和可用性。每个 VCJob 需要独占一个 HyperNode。多个 VCJob 共同组成完整的训练作业，调度时需要同时满足 Gang 条件和拓扑约束，才能达到大模型训练的性能要求。

```go
type HyperJob struct {  
	metav1.TypeMeta `json:",inline"\`

	// +optional  
	metav1.ObjectMeta `json:"metadata,omitempty" protobuf:"bytes,1,opt,name=metadata"\`

	// Specification of the desired behavior of the volcano Hyperjob, including the minAvailable  
	// +optional  
	Spec HyperJobSpec `json:"spec,omitempty" protobuf:"bytes,2,opt,name=spec"\`

	// Current status of the volcano HyperJob  
	// +optional  
	Status HyperJobStatus `json:"status,omitempty" protobuf:"bytes,3,opt,name=status"\`  
}

type HyperJobSpec struct {  
	// The minimal available Job to run for this HyperJob  
	// Defaults to the summary of jobs' replicas  
	// +optional  
	MinAvailable int32 `json:"minAvailable,omitempty" protobuf:"bytes,2,opt,name=minAvailable"\`

    // NetworkTopology defines the NetworkTopology config, this field works in conjunction with network topology feature and hyperNode CRD.
    // +optional
    NetworkTopology *NetworkTopologySpec `json:"networkTopology,omitempty"

    Jobs []JobSepc `json:"jobs,omitempty" protobuf:"bytes,4,opt,name=jobs"\`
  
    ...  
}
```

##### Volcano Job 示例

```yaml
apiVersion: topology.volcano.sh/v1alpha1
kind: Job  
metadata:  
  name: pytorch-job  
spec:  
  minAvailable: 1  
  schedulerName: volcano  
  // describes the network topology scheduling requirement of jobs  
  // example: hard, with highest-tier-allowed: 1, means for each job-foo, scheduler needs to find a tier1 to run all the job-foo pods.   
  networkTopology:  
  - mode: hard 
    highestTierAllowed: 1
  plugins:  
    pytorch: ["--master=master","--worker=worker","--port=23456"] # Pytorch plugin register  
  tasks:  
    - replicas: 1  
      name: master  
      policies:  
        - event: TaskCompleted  
          action: CompleteJob  
      template:  
        spec:  
          containers:  
            - image: gcr.io/kubeflow-ci/pytorch-dist-sendrecv-test:1.0  
              imagePullPolicy: IfNotPresent  
              name: master  
          restartPolicy: OnFailure  
    - replicas: 2  
      name: worker  
      template:  
        spec:  
          containers:  
            - image: gcr.io/kubeflow-ci/pytorch-dist-sendrecv-test:1.0  
              imagePullPolicy: IfNotPresent  
              name: worker  
              workingDir: /home  
          restartPolicy: OnFailure
```

##### HyperJob 示例

```yaml
apiVersion: topology.volcano.sh/v1alpha1 
kind: HyperJob  
metadata:  
    name: multi-volcano-job  
spec:  
    networkTopology: 
    - mode: hard** // we don’t really need to explicitly indicate the soft requirements, we can make it as a default algorithm behavior. And we need to describe the default behavior in the field comment  
      highestTierAllowed: 2**  
    replicatedJobs:  
    - replicas: 40  
      name: volcano-job  
      template:  
           // describes the network topology scheduling requirement of jobs  
           // example: hard, with highest-tier-allowed: 1, means for each job-foo, scheduler needs to find a tier1 to run all the job-foo pods.   
        networkTopology:
        - mode: hard
          highestTierAllowed: 1
         schedulerName: volcano  
         tasks:  
         - replicas: 32  
           name: “worker”  
           template:  
              spec:  
                  containers:  
                  - name: worker  
                    image: alpine  
                    command: [“/bin/sh”, “-c”, “sleep 3600”]  
                    imagePullPolicy: IfNotPresent  
                    resources:  
                       requests:  
                          gpu: 8  
                       limits:  
                          gpu: 8
```

## 实现方式

### 概览

第一阶段，暂不支持 HyperJob  
![network topology implementation 01](images/network-topology-aware/network-topology-implementation-01.png)

第二阶段，支持 HyperJob  
![network topology implementation 02](images/network-topology-aware/network-topology-implementation-02.png)  
一种直接的做法是按层级构建节点集合，作为 Volcano 调度器的输入。调度器按层级数值从小到大依次遍历。当前层一旦满足 HyperJob 或 Job 的资源需求，就停止向上查找，因此为同一个 HyperJob 选出的节点组应处在同一层。  
在硬拓扑约束的打分阶段，将 nodeOrder 和 hyperNodeOrder 的分数相加，得到 HyperNode 的最终得分，选择得分最高的 HyperNode。候选 HyperNode 跨越的层级越少、已部署的同作业 Pod 越多，评分越高。
.
例如  
```shell
tier0: [][] *node{ {node0,node1}, {node2,node3},{node4,node5}, {node6,node7} }  
tier1: [][] *node{ {node0,node1,node2,node3}, {node4,node5,node6,node7} }  
tier2: [][] *node{ {node0,node1,node2,node3, node4,node5,node6,node7} }
```

### API

HyperNode 示例

```go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

// +genclient
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
// +kubebuilder:object:root=true
// +genclient:nonNamespaced
// +kubebuilder:resource:path=hypernodes,shortName=hn,scope=Cluster
// +kubebuilder:subresource:status
// +kubebuilder:printcolumn:name="Tier",type=string,JSONPath=`.spec.tier`
// +kubebuilder:printcolumn:name="NodeCount",type=integer,JSONPath=`.status.nodeCount`
// +kubebuilder:printcolumn:name="Age",type=date,JSONPath=`.metadata.creationTimestamp`

// HyperNode represents a collection of nodes sharing similar network topology or performance characteristics.
type HyperNode struct {
   metav1.TypeMeta   `json:",inline"`
   metav1.ObjectMeta `json:"metadata,omitempty"`

   // Spec defines the desired configuration of the HyperNode.
   // +optional
   Spec HyperNodeSpec `json:"spec"`

   // Status provides the current state of the HyperNode.
   // +optional
   Status HyperNodeStatus `json:"status,omitempty"`
}

// MemberType represents the member type, valid values are "Node" and "HyperNode".
// +kubebuilder:validation:Enum=Node;HyperNode
type MemberType string

const (
   // MemberTypeNode means the member type is a node.
   MemberTypeNode MemberType = "Node"
   // MemberTypeHyperNode means the member type is a hyperNode.
   MemberTypeHyperNode MemberType = "HyperNode"
)

// HyperNodeSpec defines the desired state of a HyperNode.
type HyperNodeSpec struct {
   // Tier categorizes the performance level of the HyperNode.
   // +required
   Tier string `json:"tier,omitempty"`

   // Members defines a list of node groups or individual nodes included in the HyperNode.
   // +optional
   Members []MemberSpec `json:"members,omitempty"`
}

// MemberSpec represents a specific node or a hyperNodes in the hyperNode.
type MemberSpec struct {
   // Type specifies the member type.
   // +required
   Type MemberType `json:"type,omitempty"`

   // Selector defines the selection rules for this member.
   // +optional
   Selector MemberSelector `json:"selector,omitempty"`
}

// MemberSelector defines the criteria for selecting nodes.
//
// Example for Exact match:
//
//	members:
//	- selector:
//	    exactMatch:
//	      name: "node1"
//
// Example for Regex match:
//
//	members:
//	- selector:
//	    regexMatch:
//	      pattern: "^node-[0-9]+$"
//
// +kubebuilder:validation:XValidation:rule="self.exactMatch != null || self.regexMatch != null",message="Either ExactMatch or RegexMatch must be specified"
// +kubebuilder:validation:XValidation:rule="!(self.exactMatch != null && self.regexMatch != null)",message="ExactMatch and RegexMatch cannot be specified together"
type MemberSelector struct {
   // ExactMatch defines the exact match criteria (required when Type is "Exact").
   // +optional
   ExactMatch *ExactMatch `json:"exactMatch,omitempty"`

   // RegexMatch defines the regex match criteria (required when Type is "Regex").
   // +optional
   RegexMatch *RegexMatch `json:"regexMatch,omitempty"`
}

// ExactMatch represents the criteria for exact name matching.
type ExactMatch struct {
   // Name specifies the exact name of the node or hyperNode to match.
   // +optional
   Name string `json:"name"`
}

// RegexMatch represents the criteria for regex-based matching.
type RegexMatch struct {
   // Pattern defines the regex pattern to match node or hyperNode names.
   // +optional
   Pattern string `json:"pattern"`
}

// HyperNodeStatus represents the observed state of a HyperNode.
type HyperNodeStatus struct {
   // Conditions provide details about the current state of the HyperNode.
   Conditions []metav1.Condition `json:"conditions,omitempty"`

   // NodeCount is the total number of nodes currently in the HyperNode.
   // +kubebuilder:validation:Minimum=0
   NodeCount int64 `json:"nodeCount,omitempty"`
}

// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
// +kubebuilder:object:root=true

// HyperNodeList contains a list of HyperNode resources.
type HyperNodeList struct {
   metav1.TypeMeta `json:",inline"`
   metav1.ListMeta `json:"metadata,omitempty"`

   // Items is the list of HyperNodes.
   Items []HyperNode `json:"items"`
}

```

VCJob 示例

```go
type JobSpec struct {
	...
	
	// New added field.
	// NetworkTopology defines the NetworkTopology config, this field works in conjunction with network topology feature and hyperNode CRD.
    // +optional
    NetworkTopology *NetworkTopologySpec `json:"networkTopology,omitempty" protobuf:"bytes,13,opt,name=networkTopology"`
}

// NetworkTopologyMode represents the networkTopology mode, valid values are "hard" and "soft".
// +kubebuilder:validation:Enum=hard;soft
type NetworkTopologyMode string

const (
    // HardNetworkTopologyMode represents a strict network topology constraint that jobs must adhere to.
    HardNetworkTopologyMode NetworkTopologyMode = "hard"

    // SoftNetworkTopologyMode represents a flexible network topology constraint that allows jobs
    // to cross network boundaries under certain conditions.
    SoftNetworkTopologyMode NetworkTopologyMode = "soft"
)

type NetworkTopologySpec struct {
    // Mode specifies the mode of the network topology constrain.
    // +kubebuilder:default=hard
    // +optional
    Mode NetworkTopologyMode `json:"mode,omitempty" protobuf:"bytes,1,opt,name=mode"`

    // HighestTierAllowed specifies the highest tier that a job allowed to cross when scheduling.
    // +kubebuilder:default=1
    // +optional
    HighestTierAllowed *int `json:"highestTierAllowed,omitempty" protobuf:"bytes,2,opt,name=highestTierAllowed"`
}
```

为 Job、HyperJob 和 HyperNode 自动生成代码。  
参照 [Volcano API 与 CRD 仓库 volcano-sh/apis](https://github.com/volcano-sh/apis)，添加 CRD，生成代码并提交到该仓库。

### 调度器

**配置**

- 允许用户在 Job 中配置网络拓扑策略。  

- 允许用户在调度器 ConfigMap 中启用或禁用网络拓扑感知插件。

**调度动作** allocate

第一阶段
按照队列 → Job → Task 的顺序分配资源。

第二阶段
按照队列 → HyperJob → Job → Task 的顺序分配资源。

**插件** NetworkTopology

- AddJobGroupReadyFn 检查 HyperJob 是否满足 minAvailable（第二阶段）。  

- AddHyperNodeOrderFn 为 HyperNode 打分，在硬约束下生效。层级越近，得分越高。

- AddNodeOrderFn 为节点打分，在软约束下生效。

### Webhook

为 HyperNode 增加准入校验，检查以下两项。

- `ExactMatch` 和 `RegexMatch` 是 `HyperNode.Spec.Members.Selector` 的两个互斥字段，必须且只能指定其中一个。

- `Pattern` 在 `HyperNode.Spec.Members.Selector.RegexMatch` 中必须是符合 Go 语法的有效正则表达式。

### 控制器

第一阶段  

- 无需开发控制器逻辑。用户需要按集群网络拓扑创建 HyperNode 自定义资源。

第二阶段  

- 支持 HyperJob，在创建 HyperJob 时创建相应的 Job。

- 支持更新 HyperNode 的 status，包括节点数量、状况等。

### 工作量与计划

第一阶段  
Volcano Job 的 Webhook 和 API 预计需要 0.25 人月。    
控制器预计需要 0.5 人月。   
调度器预计需要 0.75 人月。

第二阶段  
HyperJob API 预计需要 0.25 人月。  
控制器预计需要 0.5 人月。  
调度器预计需要 0.25 人月。

## 功能交互

### 性能

节点和交换机数量很大时，从 HyperNode 自定义资源构建节点组列表可能增加时间复杂度，需要进行性能优化。

### 图形界面与命令行

topology-generator 是一个根据标签生成拓扑自定义资源的新工具或控制器。还需要提供工具直观展示各层交换机和节点。

# 参考资料

会议记录  
[https://docs.google.com/document/d/10r\_8iAayFMAnZXl5ImanKCpoNMlwz8pZ25nS2rQ7uyc/edit?tab=t.0](https://docs.google.com/document/d/10r_8iAayFMAnZXl5ImanKCpoNMlwz8pZ25nS2rQ7uyc/edit?tab=t.0) 
