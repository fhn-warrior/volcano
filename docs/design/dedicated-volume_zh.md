---
title: 独占卷
authors:
  - "@hzxuzhonghu"
reviewers:
  - "@k82cn"
  - "@zrss"
approvers:
  - "@k82cn"
creation-date: 2019-11-21
last-updated: 2019-11-21
status: review
---

# 独占卷

## 概述

让 Volcano Job 中的每个 Pod 都能挂载独占卷。

## 设计动机

Volcano 从一开始就支持卷挂载，但存在一些限制。

1. 可以在 Job 级别指定卷，此时 Job 内所有 Pod 共享这些卷。

2. 也可以设置 `TaskSpec.PodTemplateSpec.Volumes` 指定卷，但同一个任务下的 Pod 依然共享这些卷。

在深度学习、大数据等高性能场景中，共享存储可能引发性能问题，
例如 I/O 受限或读写冲突。

为防止数据不一致，部分云厂商还禁止将同一个卷挂载到多个节点上。

为解决上述问题，Volcano 应允许 Pod 独占挂载卷。

## 目标

在 Job 的 TaskSpec 中增加名为 `VolumeClaimTemplates` 的结构，用于管理独占卷。

## 提案

### 实现细节

#### API 变更

将对 Volcano Job 的 TaskSpec 和 VolumeSpec 做以下调整。

```go
// TaskSpec specifies the task specification of Job
type TaskSpec struct {
    ...

	// The volumes mount on pods of the Task
    // Depends on the `VolumeSpec.GenerateName`, they can be dedicated or shared.
    // If `GenerateName` is specified and `VolumeClaimName` is not, the Job controller will generate a dedicated PVC for each pod.
	Volumes []VolumeSpec `json:"volumes,omitempty" protobuf:"bytes,3,opt,name=volumes"`
    ...
}
```

```go
// VolumeSpec defines the specification of Volume, e.g. PVC
type VolumeSpec struct {
	// Path within the container at which the volume should be mounted.  Must
	// not contain ':'.
	MountPath string `json:"mountPath" protobuf:"bytes,1,opt,name=mountPath"`

	// defined the PVC name
	VolumeClaimName string `json:"volumeClaimName,omitempty" protobuf:"bytes,2,opt,name=volumeClaimName"`

    // If `VolumeClaimName` is empty, then the job controller will generate a name with `{task_index}` suffixed for each task instance.
    // Note: it can be set for task scoped only.
	GenerateName string `json:"generateName,omitempty" protobuf:"bytes,4,opt,name=generateName"`

	// VolumeClaim defines the PVC used by the VolumeMount.
	VolumeClaim *v1.PersistentVolumeClaimSpec `json:"volumeClaim,omitempty" protobuf:"bytes,3,opt,name=volumeClaim"`
}
```

- 该字段默认为空，任务实例使用 `JobSpec.Volumes` 和 `TaskSpec.Template` 中定义的卷。

- 如果指定了 `Volumes`，任务中的所有 Pod 都会引用这些 PVC。
  如果 VolumeSpec 指定了 `GenerateName` 但未填写 `VolumeClaimName`，Job 控制器就会以任务实例序号为后缀生成 PVC 名称。
  否则，任务的所有 Pod 共享显式声明的 PVC。

- 若 PVC 不存在，Job 控制器会创建它们。


#### 实现方式

以下面的示例作业为例。

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: demo
spec:
  tasks:
  - name: task
    replicas: 2
    template:
      spec:
        containers:
        - name: ps
          image: ps-img
    volumes:
    - mountPath: /data
      generateName: train-pvc-
      volumeClaim:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 8Gi
```
Job 控制器根据 `TaskSpec.Volumes` 创建持久卷声明（PVC）。这里创建的 PVC 总数为 `TaskSpec.Replicas` × `len(TaskSpec.Volumes)`。

Job 控制器创建的两个 Pod 分别为 `demo-task-0` 和 `demo-task-1`。名称由作业名、任务名与 Pod 序号组成。
在这个例子中，控制器将创建两个 PVC，每个 Pod 各用一个。
生成 PVC 名称时也应使用 Pod 序号，格式为 `<TaskSpec.Volumes[i].GenerateName><task_index>`。
在上例中，Pod `demo-task-0` 对应的 PVC 为 `train-pvc-0`，Pod `demo-task-1` 对应的 PVC 为 `train-pvc-1`。

