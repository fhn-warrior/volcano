# JobFlow

## 简介

处理作业间的依赖时，往往需要多个 VCJob 协同运行，以往需要手工编排或借助其他作业编排平台。我们提出一种新的 VCJob 编排方式 JobFlow。通过 JobTemplate 和 JobFlow 两个概念，用户可以声明并自动运行多个批处理作业，使用串行、并行、if-then-else、switch-case、循环等控制结构编排任务。

JobFlow 帮助用户将 AI、大数据和高性能计算（HPC）工作负载迁移到云原生环境。现有的一些工作流引擎没有针对批处理作业设计。这些作业通常有复杂的运行依赖，可能持续几天甚至几周。用户可以将作业声明为 JobTemplate 并反复使用。JobFlow 按复杂的控制逻辑编排并自动启动作业，从而缩短复杂作业的执行时间、提高资源利用率。JobFlow 专门面向 VCJob，了解其内部细节。用户可以查看作业的运行状态、起止时间、接下来要执行的作业以及 Pod 失败比例等信息。

## 设计范围

### 适用范围
- 定义 JobFlow 的 API。
- 定义 JobFlow 的行为。
- 规定多个作业的启动顺序。
- 定义启动后续作业所要求的依赖完成状态。
- 基于有向无环图（DAG）按依赖关系启动作业。

### 不在本次设计范围内
- 支持其他类型的作业。
- 实现 VCJob 级别的 Gang 调度。

## 使用场景

- 有些作业必须等前置作业完成或进入指定状态后才能运行，否则无法计算出正确结果。
- 作业之间还可能需要多种依赖形式，例如条件依赖、循环依赖和探针等。

![jobflow-1.png](../images/jobflow-1.png)

## 设计方案

![jobflow-2.png](../images/jobflow-2.png)

图中蓝色表示 Kubernetes 自带的组件，橙色表示 Volcano 已有的定义，红色表示 JobFlow 新增的定义。

**通过 JobFlow 提交作业的完整流程**

1. 通过准入检查后，kubectl 在 kube-apiserver 中创建 JobTemplate 和 JobFlow 对象（Volcano 自定义资源）。

2.  JobFlowController 根据 JobFlow 配置，以 JobTemplate 为模板，按流程中的依赖规则创建相应的 VCJob。

3.  VCJob 创建后，VCJobController 根据作业配置创建相应的 Pod 和 PodGroup。

4.  Pod 和 PodGroup 创建后，vc-scheduler 从 kube-apiserver 获取 Pod、PodGroup 和节点信息。

5. vc-scheduler 根据配置的调度策略为每个 Pod 选择合适的节点。

6. Pod 分配到节点后，kubelet 从 kube-apiserver 获取 Pod 配置并启动对应容器。

**更新 JobFlow**

本设计暂不支持更新 JobFlow，Webhook 将拦截更新操作。

**删除 JobFlow**

JobFlow 尚未完成时，Webhook 会拦截删除请求。完成后删除 JobFlow 会一并删除由它创建的所有 VCJob。

### 控制器

![jobflow-3.png](../images/jobflow-3.png)

### Webhook

创建 JobFlow 时，Webhook 检查依赖路径中是否重复引用同名模板，以及依赖关系是否成环。下例中 A → B → A → C 重复引用了 A，B → C → D → B 则构成了环。

创建 JobTemplate 时，按 VCJob 的参数规则检查。作业的 minAvailable、maxRetry 和各任务副本数均不得为负。任务列表不能为空，任务名称必须唯一，每个任务的 minAvailable 不得大于该任务的副本数。下方保留原始校验示例。

```
Create a JobFlow check
1、There cannot be a template with the same name in a JobFlow dependency
  Such as: A->B->A->C A appears twice
2、Closed loops cannot occur in JobFlow
  E.g：A -> B  ->  C
          ^     /
          |    /
          < - D

Create a JobTemplte check (following the vcjob parameter specification)
E.g: job minAvailable must be greater than or equal to zero
   job maxRetry must be greater than or equal to zero
   tasks cannot be empty, and cannot have tasks with the same name
   The number of task replicas cannot be less than zero
   task minAvailable cannot be greater than task replicas...
```

### JobFlow

#### 简介

JobFlow 定义一组作业的运行流程，各字段描述作业的编排方式。

JobFlow 的资源简称为 jf，可通过 kubectl get jf 查看。

JobFlow 旨在让 Volcano 中的 VCJob 按依赖关系运行。系统会根据作业间的依赖关系下发 VCJob。

#### 关键字段

##### 顶层属性

JobFlow 的顶层属性定义了 apiVersion、kind、metadata 和 spec。

| 属性    | 类型                    | 是否必填 | 默认值              | 说明                                                  |
| ------------ | ----------------------- | -------- | -------------------------- | ------------------------------------------------------------ |
| `apiVersion` | `string`                | 是        | `flow.volcano.sh/v1alpha1` | 标识对象所用模式版本的字符串。本文中核心类型使用 `flow.volcano.sh/v1alpha1`。 |
| `kind`       | `string`                | 是        | `JobFlow`                  | 必须为 `JobFlow`                                            |
| `metadata`   | [`Metadata`](#Metadata) | 是        |                            | JobFlow 资源的基本信息。                          |
| `spec`       | [`Spec`](#spec)         | 是        |                            | JobFlow 资源的属性规约。             |
| `status`       | [`Status`](#Status)         | 是        |                            | JobFlow 资源的状态定义。             |

<a id="Metadata"></a>

##### 元数据（Metadata）

Metadata 提供 JobFlow 的基本信息。

| 属性     | 类型                | 是否必填 | 默认值 | 说明                                                  |
| ------------- | ------------------- | -------- | ------------- | ------------------------------------------------------------ |
| `name`        | `string`            | 是        |               | 对象的名称。`name` 需符合表下列出的限制。 |
| `namespace`        | `string`            | 是        |               | 对象的命名空间。`namespace` 需符合表下列出的限制。 |
| `labels`      | `map[string]string` | 否        |               | 为组件添加任意标签的一组字符串键值对。标签应遵循 [Kubernetes 规范](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)。 |
| `annotations` | `map[string]string` | 否        |               | 为对象添加任意说明文字的一组字符串键值对。注解应遵循 [Kubernetes 规范](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/#syntax-and-character-set)。 |

<a id="Spec"></a>

<a id="spec"></a>

##### 规约（Spec）

云原生服务规约定义服务元数据、版本列表、服务能力和插件。

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `flows`           | [`Flow array`](#Flow) | 是        |               | 描述 VCJob 之间的依赖关系。 |
| `jobRetainPolicy` | `string`                             | 是        | retain | JobFlow 成功后保留生成的作业。选择删除策略时则删除这些作业。 |

<a id="Flow"></a>

##### 流程（Flow）

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `name`       | `string` | 是        |               | JobTemplate 名称 |
| `dependsOn` | [`DependsOn`](#DependsOn)                             | 是        |               | JobTemplate 的依赖关系 |
| `patch` | [`Patch`](#Patch)                             | 否        |               | 对 JobTemplate 应用补丁 |

<a id="DependsOn"></a>

##### 依赖条件（DependsOn）

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `targets` | `string array` | 是        |               | 当前 JobTemplate 依赖的所有 JobTemplate 名称 |
| `probe` | [`Probe`](#Probe)                   | 否       |               | 探针类型的依赖 |
| `strategy` | `string` | 是        | all | 是否要求所有依赖均得到满足 |

<a id="Patch"></a>

##### 补丁（Patch）

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `spec` | `spec` | 是        |               | 修改 JobTemplate 的 spec 内容 |

<a id="Probe"></a>

##### 探针（Probe）

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `httpGetList` | [`HttpGet array`](#HttpGet) | 否       |               | HttpGet 类型的依赖 |
| `tcpSocketList` | [`TcpSocket array`](#TcpSocket) | 否       |               | TcpSocket 类型的依赖 |
| `taskStatusList` | [`TaskStatus array`](#TaskStatus) | 否       |  | TaskStatus 类型的依赖 |

<a id="HttpGet"></a>

##### HttpGet

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `TaskName` | `string` | 是        |               | VCJob 中的任务名称 |
| `Path` | [`Probe`](#Probe)                   | 是      |               | HTTP GET 请求路径 |
| `Port` | `int` | 是        |  | HTTP GET 请求端口              |
| `httpHeader` | `HTTPHeader` | 否      |  | HTTP GET 请求头 |

<a id="TcpSocket"></a>

##### TcpSocket

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `TaskName` | `string` | 是        |               | VCJob 中的任务名称 |
| `Port` | `int` | 是        |  | TCP 套接字端口     |

<a id="TaskStatus"></a>

##### 任务状态（TaskStatus）

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `TaskName` | `string` | 是        |               | VCJob 中的任务名称 |
| `Phase` | `string`              | 是      |               | 任务所处阶段 |

<a id="Status"></a>

##### 状态

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `pendingJobs` | `string array` | 否       |               | 处于 Pending 状态的 VCJob |
| `runningJobs` | `string array` | 否       |               | 处于 Running 状态的 VCJob |
| `failedJobs` | `string array` | 否       |               | 处于 Failed 状态的 VCJob |
| `completedJobs` | `string array` | 否       |               | 处于 Completed 或 Completing 状态的 VCJob |
| `terminatedJobs` | `string array` | 否       |               | 处于 Terminated 或 Terminating 状态的 VCJob |
| `unKnowJobs` | `string array` | 否       |               | 处于 Pending 状态的 VCJob |
| `jobStatusList` | [`JobStatus array`](#JobStatus) | 否       |               | 拆分出的所有 VCJob 的状态信息 |
| `conditions` | [`map[string]Condition`](#Condition) | 否       |               | 记录所有 VCJob 的当前状态、创建时间、完成时间等信息。这里额外引入 Waiting 状态，表示该 VCJob 所需的依赖条件尚未满足。 |
| `state` | [`State`](#State) | 否       |               | JobFlow 的状态 |

<a id="JobStatus"></a>

##### 作业状态（JobStatus）

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `name` | `string` | 否       |               | VCJob 名称 |
| `state` | `string` | 否       |               | VCJob 的状态 |
| `startTimestamp` | `Time` | 否       |               | VCJob 的开始时间 |
| `endTimestamp` | `Time` | 否       |               | VCJob 的结束时间 |
| `restartCount` | `int32` | 否       |               | VCJob 的重启次数 |
| `runningHistories` | [`JobRunningHistory array`](#JobRunningHistory) | 否       |               | VCJob 各种状态的历史记录 |

<a id="Condition"></a>

##### 条件

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `phase` | `string` | 否       |               | VCJob 所处阶段 |
| `createTime` | `Time` | 否       |               | VCJob 创建时间 |
| `runningDuration` | `Duration` | 否       |               | VCJob 运行时长 |
| `taskStatusCount` | `map[string]TaskState` | 否       |               | 不同状态下的任务数量 |

<a id="State"></a>

##### 状态

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `phase` | `string` | 否     |               | Succeed 表示所有 VCJob 均已完成。<br/>Terminating 表示正在删除 JobFlow。<br/>Failed 表示流程中有 VCJob 失败，后续 VCJob 无法继续下发。<br/>Running 表示流程中存在运行中的 VCJob。<br/>Pending 表示 JobFlow 下的 VCJob 均不符合以上情况，流程正在等待。 |

<a id="JobRunningHistory"></a>

##### 作业运行历史（JobRunningHistory）

| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `startTimestamp` | `Time` | 否     |               | VCJob 某个状态的开始时间 |
| `endTimestamp` | `Time` | 否     |               | VCJob 某个状态的结束时间 |
| `state` | `string` | 否     |               | VCJob 状态 |

**JobFlow 状态变更的影响范围**

当前 JobFlow 的状态变化不会影响其他资源。

**JobFlow 支持为引用的 JobTemplate 应用补丁。下面是一个示例。**

```
apiVersion: flow.volcano.sh/v1alpha1
kind: JobFlow
metadata:
  name: test
  namespace: default
spec:
  jobRetainPolicy: delete  
  flows:
  - name: a
    patch: 
      spec:
        tasks:
        - name: "default-nginx"
          template:
            spec:
              containers:
              - name: nginx
                command:
                  - sh
                  - -c
                  - sleep 10s
```

以下是 JobFlow 示例。

[JobFlow 示例文件](../../../example/jobflow/JobFlow.yaml)

### JobTemplate

#### 简介

* JobTemplate 是 VCJob 的模板。创建后，vc-controller 不会像处理 VCJob 一样直接运行它，模板会等待 JobFlow 引用。
* 一个 JobFlow 可以引用多个 JobTemplate。
* 一个 JobTemplate 可以被多个 JobFlow 引用。
* JobTemplate 与 VCJob 可以相互转换。
* JobTemplate 的资源简称为 jt，可通过 kubectl get jt 查看。
* Job 控制器不会直接下发 JobTemplate。JobFlow 可以通过引用 JobTemplate 的名称来创建和下发 VCJob，这是模板与 VCJob 的区别。
* JobFlow 支持在引用 JobTemplate 时修改模板内容。

#### JobTemplate 的操作及影响

**创建 JobTemplate**

创建供 JobFlow 使用的 JobTemplate。

**更新 JobTemplate**

更新 JobTemplate 不会影响已根据该模板创建的 VCJob，也不会影响已成功执行的 JobFlow。尚未执行的流程可能受影响。例如，尚未运行到该模板对应阶段的 JobFlow 将使用更新后的模板。

**删除 JobTemplate**

当尚未完成的 JobFlow 引用了某个 JobTemplate 时，Webhook 会拦截该模板的删除请求。

#### 关键字段

##### 顶层属性

JobTemplate 的顶层属性定义了 apiVersion、kind、metadata 和 spec。

| 属性    | 类型                    | 是否必填 | 默认值              | 说明                                                  |
| ------------ | ----------------------- | -------- | -------------------------- | ------------------------------------------------------------ |
| `apiVersion` | `string`                | 是        | `flow.volcano.sh/v1alpha1` | 标识对象所用模式版本的字符串。本文中核心类型使用 `flow.volcano.sh/v1alpha1`。 |
| `kind`       | `string`                | 是        | `JobTemplate`           | 必须为 `JobTemplate`                                     |
| `metadata`   | [`Metadata`](#JobTemplateMetadata) | 是        |                            | JobTemplate 资源的基本信息。              |
| `spec`       | [`Spec`](#JobTemplateSpec) | 是        |                            | JobTemplate 资源的属性规约。 |
| `status`       | [`Status`](#-JobTemplateStatus) | 是        |                            | JobTemplate 资源的状态定义。 |

<a id="JobTemplateMetadata"></a>

##### 元数据（Metadata）

Metadata 提供 JobTemplate 的基本信息。

| 属性     | 类型                | 是否必填 | 默认值 | 说明                                                  |
| ------------- | ------------------- | -------- | ------------- | ------------------------------------------------------------ |
| `name`        | `string`            | 是        |               | 对象的名称。`name` 需符合表下列出的限制。 |
| `namespace`        | `string`            | 是        |               | 对象的命名空间。`namespace` 需符合表下列出的限制。 |
| `labels`      | `map[string]string` | 否        |               | 为组件添加任意标签的一组字符串键值对。标签应遵循 [Kubernetes 规范](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)。 |
| `annotations` | `map[string]string` | 否        |               | 为对象添加任意说明文字的一组字符串键值对。注解应遵循 [Kubernetes 规范](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/#syntax-and-character-set)。 |

<a id="JobTemplateSpec"></a>

##### 模板规约（JobTemplateSpec）

JobTemplate 的 spec 直接沿用 VCJob 的 spec。

<a id="JobTemplateStatus"></a>

<a id="-JobTemplateStatus"></a>

##### 模板状态（JobTemplateStatus）
| 属性         | 类型                                 | 是否必填 | 默认值 | 说明                                                  |
| ----------------- | ------------------------------------ | -------- | ------------- | ------------------------------------------------------------ |
| `jobDependsOnList` | `string array` | 是        |               | 以该 JobTemplate 为模板创建的 VCJob。 |

可以查看 [JobTemplate 示例文件](../../../example/jobflow/JobTemplate.yaml)。

## JobFlow 任务调度

![jobflowAnimation](../images/jobflow.gif)

## 演示视频

https://www.bilibili.com/video/BV1c44y1Y7FX

## 用法

- 创建需要使用的 JobTemplate。
- 创建 JobFlow。在流程字段中填写用于创建 VCJob 的相应 JobTemplate。
- jobRetainPolicy 字段表示 JobFlow 成功后是否删除其创建的 VCJob。可选值为 delete 和 retain，默认为 retain。

## JobFlow 功能

### 已经实现的功能

* 创建 JobFlow 和 JobTemplate CRD。
* 支持按顺序启动 VCJob。
* 支持 VCJob 在满足其他 VCJob 的依赖条件后启动。
* 支持 VCJob 和 JobTemplate 相互转换。
* 支持查看 JobFlow 的运行状态。

### 尚未实现的功能

* JobFlow 支持在引用 JobTemplate 时修改模板内容。
* `if` 语句。
* `switch` 语句。
* `for` 语句。
* 支持 JobFlow 中的作业失败重试。
* 与 volcano-scheduler 集成。
* 支持 JobFlow 级调度插件。
