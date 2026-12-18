# Volcano Job 扩缩容

@hzxuzhonghu，2020 年 4 月 24 日

## 设计动机

当时 Volcano 尚不支持更新 Job，运行中不允许修改 `Job.Spec`。
但许多用户希望弹性运行机器学习训练作业。例如，ModelArts 希望根据集群空闲容量动态调整 Job 副本数，
尽可能提高 GPU 利用率。

建议第一步先支持动态扩缩容，后续再实现更智能的弹性策略。

## 设计方案

在介绍设计前，先回顾 Job 现有的初始化过程。

<a id="Job-Initialization"></a>

### Job 初始化

创建 Volcano Job 时，Job 控制器按以下步骤运行和管理它的全部任务。

1. 所有插件执行 OnJobAdd 回调，创建 Service、保存主机列表的 ConfigMap 等资源。

2. 为作业创建 PVC。

3. 为作业创建 PodGroup。

4. 执行插件的 OnPodAdd 回调，设置 Pod 环境变量、挂载 hostfile 等。

5. 调用 kube-apiserver 创建与副本数相等的 Pod。

上述步骤都在 `syncJob` 中执行。外部事件会触发该函数，这里的触发事件是新建 Job。

### Volcano Job 的扩容与缩容

扩缩容需要协调 Job 拥有的资源，例如 PVC、PodGroup、Service 和保存 HostFile 的 ConfigMap，
所以流程与 [Job 初始化](#Job-Initialization)相似。

区别如下。

1. 对于 Job 插件的回调，只有 `svc` 插件需要更新记录 Job 任务信息的 ConfigMap。

2. 扩容时创建 Pod。

3. 缩容时删除 Pod。

然而，初始化逻辑仅在作业尚未启动时运行。
因此需要判断本轮同步是否由扩缩容事件触发。

建议新增 `JobUpdatedEvent` 事件，表示作业已更新（这里只关注扩缩容）。
相应地新增 `UpdateJobAction` 动作，用于调用 `UpdateJob` 函数。整体工作流程如下。
![workflow](images/Job-scale-up-down.PNG)

运行时扩缩容时，Volcano 应将当前状态通知原有 Pod，包括全部 Pod 的主机信息。
该工作由插件完成。为了与初始化阶段区分，引入新的 `OnJobUpdate` 回调。
它负责协调作业相关的全部配置。目前 `svc` 插件应更新包含全部主机信息的 ConfigMap。

**注意**

1. 需要感知训练 worker 变化的用户应监听 `/etc/volcano`，从中获取最新的主机文件。

2. 环境变量 `VC_{task name}_HOSTS` 和 `VC_{task name}_NUM` 无法在已有 Pod 中动态修改，请避免依赖它们获取最新状态。

```
type PluginInterface interface {
	// The unique name of Plugin.
	Name() string

	// for all pod when createJobPod
	OnPodCreate(pod *v1.Pod, job *vcbatch.Job) error

	// do once when syncJob
	OnJobAdd(job *vcbatch.Job) error

	// do once when killJob
	OnJobDelete(job *vcbatch.Job) error

	OnJobUpdate(job *vcbatch.Job) error
}
```

`UpdateJob` 与现有的 `SyncJob` 非常相似，工作流程如下。

1. 所有插件执行 OnJobUpdate 回调，更新环境变量、Service 和包含主机列表的 ConfigMap。

2. 必要时为作业创建 PVC。

3. 必要时更新作业对应的 PodGroup。

4. 执行插件的 OnPodAdd 回调，设置 Pod 环境变量、挂载 hostfile 等。

5. 调用 kube-apiserver 创建或删除 Pod，使其数量与作业副本数一致。


**注意**　缩容时按序号从大到小删除 Pod。但 Kubernetes 采用最终一致性模型，无法严格保证实际删除顺序。



### 准入 Webhook

应阻止在运行期间对 Job spec 做非法修改。本提案仅允许更新 `replicas` 和 `minAvailable`，禁止改动其他 spec 字段。
若副本总数小于 `minAvailable`，也不允许更新。

`minAvailable` 必须大于 0，因为作业状态的维护依赖该值。
