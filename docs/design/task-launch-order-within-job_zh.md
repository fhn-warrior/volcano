# 作业内任务启动顺序

@[hwdef](https://github.com/hwdef)、@[Thor-wl](https://github.com/Thor-wl)，2021 年 7 月 19 日

## 简介

此功能允许用户自定义任务启动顺序。

## 设计范围

### 适用范围

* 需要此功能的原因
* 定义 API

### 不在本次设计范围内

* 作业启动顺序
* 多个作业之间的任务启动顺序
* 任务启动依赖所要求的完成状态

## 使用场景

* 以 MPI 作业为例，需要先启动 worker Pod，再运行 master Pod。否则 master 无法建立 SSH 隧道并会失败，造成不必要的资源浪费。因此必须等 MPI worker Pod 进入 Running 状态后才能启动 master Pod。类似地，TensorFlow 作业要求先启动 TF master Pod，再启动 TF worker Pod。

## 场景对比

| 示例   | 任务数量 | 任务依赖 | 并发执行 | 现有方案   | 现有方案的缺点 |
| ---------- | -------- | ------------ | -------- | -------------------------------------------------- | -------------------------- |
| MPI        | 2        | 线性依赖 | 是    | 1. 为任务增加初始化容器。<br/>2. 在初始化容器中使用用户编写的检查脚本。 | 1. 增加用户的使用成本。<br />2. 等待期间仍占用资源。 |
| MATLAB     | 2        | 线性依赖 | 是    | 1. 为任务增加初始化容器。<br/>2. 在初始化容器中使用用户编写的检查脚本。 |1. 增加用户的使用成本。<br />2. 等待期间仍占用资源。|
| TensorFlow | n>=2   | 线性依赖 | 是    | 1. 为任务增加初始化容器。<br/>2. 在初始化容器中使用用户编写的检查脚本。 |1. 增加用户的使用成本。<br />2. 等待期间仍占用资源。|

## 需求

根据上述场景，可以将依赖关系抽象为以下要素。

* 任务依赖。原文描述为“Task-A 依赖 task-B，即必须先启动 A，再启动 B”。**译注**　这句话的依赖方向与后文 dependsOn 的定义相反，按后文定义应先启动 B。
* 触发策略。本例中可能只需一种策略，即等待依赖任务进入 Running 状态。

为了方便用户，需要为包含大量任务的复杂作业提供统一的编排方式，减少用户通过初始化容器或其他工作流工具自行处理依赖的负担。为此，VCJob 需要具备以下能力。

## 设计方案

### 字段

增加 `vcjob.spec.task.dependsOn` 字段，用于指定当前任务所依赖的任务名称。

### API
VCJob 示例
```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: lm-mpi-job
spec:
  ......
  tasks:
    - replicas: 2
      name: mpiworker
      template:
      ......
    - replicas: 1
      name: mpimaster
      dependsOn: 
        name: mpiworker
      template:
      ......
```

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: example-job
spec:
  ......
  tasks:
    - replicas: 2
      name: task1
      template:
      ......
    - replicas: 1
      name: task2
      template:
      ......
    - replicas: 2
      name: task3
      dependsOn: 
        name: task1, task2
        iteration: any
      template:
      ......
```

### 用法
* 创建一个至少包含两个任务的作业。在 `vcjob.spec.task.dependsOn` 字段填写当前任务所依赖的任务名。
* 如果存在多个前置任务，需要填写 `iteration` 字段，可选值为 `any` 或 `all`。`any` 表示任一前置任务进入 Running 状态后即可运行当前任务。`all` 表示全部前置任务进入 Running 状态后才能运行当前任务。
* 查询任务状态，确认实际启动顺序是否正确。

### 实现步骤
* 在 VCJob 中新增字段。
* 为该字段添加准入校验。

### 注意事项
* 处理与 Gang 调度的冲突。按本文方案，使用该功能时需要禁用 gang 插件。
