<a id="queue-state-management"></a>

# 队列状态管理

[@sivanzcw](https://github.com/sivanzcw); Oct 17, 2019

<a id="table-of-contents"></a>

## 目录

- [队列状态管理](#queue-state-management)
  * [目录](#table-of-contents)
  * [设计动机](#motivation)
  * [功能详解](#function-detail)
    + [数据结构](#data-structure)
    + [队列状态](#queue-state)
    + [队列生命周期管理](#queue-lifecycle-management)
    + [刷新队列状态](#queue-status-refreshment)
    + [作业入队限制](#queue-placement-restriction)
    + [调度过程中的队列状态](#queue-state-on-the-scheduling-process)
    + [`vcctl` 中的队列状态](#queue-state-on--vcctl-)

<a id="motivation"></a>

## 设计动机

队列是集群中管理资源的对象，也是资源调度的基础，
与资源分配和任务调度密切相关。集群资源
按照队列的 `weight` 比例分配。队列配置为队列中的任务提供资源保障，
同时限定最多可以使用的资源量。一个用户或用户组
可对应一个或多个队列，具体由管理员指定。
各队列划分集群资源，取得相应的资源保障和使用配额，让队列下的用户
或用户组都有机会使用集群资源。同时，队列的资源限制
可以约束用户或用户组的使用量，防止单个用户提交大量任务而
压垮集群，保障调度的 `multi-tenancy` 能力。
提交任务时会将其放入特定队列，Pod 的调度会受到队列
优先级和资源状态的影响。队列的资源分配量与资源限制
可以动态调整。当集群中有空闲资源时，队列可以灵活地使用这些余量。
若某个队列很繁忙，而集群仍有空闲资源，该队列可以尝试突破
原先的资源限制，使用集群剩余资源。

可见，队列在资源调度中具有关键作用。
需要一套完整的保障机制，兼顾队列的稳定性
与灵活性。首先，不应随意删除队列。删除队列后，其中等待调度的任务
将无法正常调度，运行中任务占用的资源也无法正确
统计。但考虑到资源管理的灵活性，不能完全禁止删除队列。此外，
队列对资源管理具有决定性影响，管理员需要通过队列控制哪些用户或用户组
能够使用集群资源，这也要求队列提供相应的控制能力。

因此，队列需要具备 `State Management` 能力。增加队列状态配置，
根据当前状态决定队列允许哪些操作，从而管理队列生命周期
以及队列内任务的调度。

<a id="function-detail"></a>

## 功能详解

<a id="data-structure"></a>

### 数据结构

新增 `state` 字段，放在 `properties` 中，所属层级为 `spec`，对应的 CRD 是 `queues.scheduling.sigs.dev`。这里的 `state` 用于控制
队列的目标状态。

```go
spec:
  properties:
    ...

    state:
      type: string

    ...
```

新增 `state` 字段，放在 `properties` 中，所属层级为 `status`，对应的 CRD 是 `queues.scheduling.sigs.dev`。这里的 `state` 用于展示
队列的当前状态。

```go
status:
  properties:
    ...

    state:
      type: string

    ...
```
<a id="queue-state"></a>

### 队列状态

队列有以下几种有效状态。

* `Open` 表示队列可用，接受新提交的任务。
* `Closed` 表示队列不可用，系统会等待已有任务正常退出，
不会主动删除队列内的任务。该队列也不再接收
新任务。
* `Closing` 是 `Open` 和 `Closed` 之间的过渡状态。假设队列当前为 `Open`，
其中仍有运行中或等待调度的任务。此时如果将队列的目标状态改为
`Closed`，队列会先进入 `Closing`，待所有任务退出后再转为 `Closed`。
至此，队列关闭完成。

下表列出各状态对应的队列能力。

| 状态     | default | 能否直接设置 | 接收新任务 | 允许删除 | 允许调度 | 应得资源 |
| :-------: | :-----: | :--------: | :--------------: | :------------: |:---------------: | :----------------: |
| `Open`    | 是       | 是          | 是                | 否              | 是                | 正常             |
| `Closed`  | 否       | 是          | 否                | 是              | 是                | 正常             |
| `Closing` | 否       | 否          | 否                | 否              | 是                | 正常             |

* 创建队列时如果没有指定状态，默认使用 `Open`。
* 新建队列时，用户只能指定 `Open` 或 `Closed`。
* 只有处于 `Open` 状态的队列接收新任务。若目标队列
处于 `Closed` 或 `Closing` 状态，任务将被拒绝。
* 只有处于 `Closed` 状态的队列才允许删除。

<a id="queue-lifecycle-management"></a>

### 队列生命周期管理

队列生命周期管理需要保证以下三点。

* 创建队列时，如果用户未指定队列状态，就为其设置默认状态 `Open`。
若用户指定了队列状态，则该值必须有效，只能为 `Open`
或 `Closed`。
* 更新队列时，如果队列状态发生变化，指定的新状态必须有效。
* 删除队列时，仅允许删除处于 `Closed` 状态的队列。这里的 `status` 指队列实际状态中的 `state`，
需要将它与配置字段 `state` 所在的 `spec` 区分开。
* 不得删除 `default` 队列。

添加 `validatingwebhookconfiguration`，在创建、更新或删除队列时执行校验。

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: {{ .Release.Name }}-validate-queue
webhooks:
  - clientConfig:
      caBundle: ""
      service:
        name: {{ .Release.Name }}-admission-service
        namespace: {{ .Release.Namespace }}
        path: /queues
    failurePolicy: Fail
    name: validatequeue.volcano.sh
    namespaceSelector: {}
    rules:
      - apiGroups:
          - "scheduling.sigs.dev"
        apiVersions:
          - "v1alpha2"
        operations:
          - CREATE
          - UPDATE
        resources:
          - queues
```

增加实现函数 `AdmitQueues`。

```go
func AdmitQueues(ar v1beta1.AdmissionReview) *v1beta1.AdmissionResponse {
	...
	queue, err := DecodeQueue(ar.Request.Object, ar.Request.Resource)
	reviewResponse := v1beta1.AdmissionResponse{}
	validateQueue(queue, &reviewResponse)
	...
}
```

该函数完成以下校验。

* 创建或更新队列时，检查队列状态是否合法。
* 删除队列时，检查该队列是否允许删除。

需要另外一个 `webhook` 在创建队列时设置默认状态，因此增加 `mutatingwebhookconfiguration`
以及 `MutateQueues` 函数。

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: {{ .Release.Name }}-mutate-queue
webhooks:
  - clientConfig:
      caBundle: ""
      service:
        name: {{ .Release.Name }}-admission-service
        namespace: {{ .Release.Namespace }}
        path: /mutating-queues
    failurePolicy: Fail
    name: mutatequeue.volcano.sh
    namespaceSelector: {}
    rules:
      - apiGroups:
          - "scheduling.sigs.dev"
        apiVersions:
          - "v1alpha2"
        operations:
          - CREATE
        resources:
          - queues
```

```go
func MutateQueues(ar v1beta1.AdmissionReview) *v1beta1.AdmissionResponse {
	...
	queue, err := DecodeQueue(ar.Request.Object, ar.Request.Resource)
	reviewResponse := v1beta1.AdmissionResponse{}
	createPatch(queue)
	...
}
```

<a id="queue-status-refreshment"></a>

### 刷新队列状态

刷新队列状态时，需检查 `state` 字段（位于 `spec.properties` 中），并结合
队列中 PodGroup 的情况进行判断。

* 若 `state` 为空，则将队列状态设为 `Open`。
* 若 `state` 为 `Open`，则队列状态也设为 `Open`。
* 若 `state` 为 `Closed`，还需检查队列中是否存在 PodGroup。如果
存在 PodGroup，就将队列状态设为 `Closing`。若不存在 PodGroup，
则将队列状态设为 `Closed`。

<a id="queue-placement-restriction"></a>

### 作业入队限制

创建 Job 时，需要校验作业指定的队列状态。

* 作业没有指定队列名时，允许创建。
* 作业指定了队列名且队列状态为 `Open` 时，允许创建。
* 若队列状态不是 `Open`，则拒绝创建作业。

<a id="queue-state-on-the-scheduling-process"></a>

### 调度过程中的队列状态

按本设计，上述三种状态不会改变现有调度流程。因为处于
`Closed` 的队列没有 Pod，而 `Open` 或 `Closing` 队列中的 Pod 仍应正常调度。

<a id="queue-state-on--vcctl-"></a>

### `vcctl` 中的队列状态

需要为 `queue state management` 增加命令行支持，具体改动落在 `vcctl` 中。

* 创建队列时支持传入队列状态。
* 查询队列详情或队列列表时，展示队列状态。
* 提供队列更新功能，支持修改队列的 `weight` 或 `state`。
* 提供删除队列的功能。
* 增加队列操作接口，支持 `queue open`、`queue close` 和 `queue update`。
