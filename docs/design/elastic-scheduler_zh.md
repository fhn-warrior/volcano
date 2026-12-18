## 简介

此功能允许 Volcano 根据 `[min,max]` 配置调度工作负载，提高资源利用率并缩短训练作业的执行时间。

例如，一个 Kubernetes 集群有 10 张 GPU，希望使用 Volcano 在 queue1 和 queue2 两个队列中调度训练作业（TFJob、PyTorchJob 或 VCJob）。

||权重|  是否可回收| 应得 GPU 数量|
|---|---|---|---|
|queue1|  1|   false|    5|
|queue2|  1|   false|    5|

![](images/elastic-scheduler-job1-1.png)

假设 queue1 中运行着 job1-1。将 pod6 至 pod10 设为弹性 Pod，资源紧张时允许抢占它们。弹性 Pod 的优先级最低，具体而言，**这些 Pod 最后创建、最先被抢占**。
1. 只有存在空闲资源时才能创建弹性 Pod。
2. 如果资源不足以运行 minAvailable 要求的 Pod，就会抢占弹性 Pod。

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: job1-1
spec:
  minAvailable: 5     #min
  queue: queue1
  tasks:
    - replicas: 10    #max
      name: job1-1
      template:
        metadata:
          name: job1-1
        spec:
          containers:
            - image: train_script
              name: xx
              resources:
                limits:
                  cpu: 1
                  nvidia.com/gpu: 1
```

弹性调度遵循以下原则。
1. 若同时提交 job1-1 和 job1-2，优先创建 `job1.minAvailable` 和 `job2.minAvailable` 所要求的 Pod。仍有余量时再创建 `job1/job2.elastic` 对应的弹性 Pod。
   ![](images/elastic-scheduler-job1-1-2.png)
2. 若先提交 job1-1，再向 queue1 提交 job1-2，就会抢占 job1-1 的弹性 Pod。
   ![](images/elastic-scheduler-job1-2.png)
3. 若先提交 job1-1，再向 queue2 提交 job2-1，也会抢占 job1-1 的弹性 Pod。
   ![](images/elastic-scheduler-job2-1.png)

## 设计方案

1. Enqueue 入队动作
- 调整作业入队逻辑。由于可以随时抢占弹性 Pod，队列可将弹性资源视作空闲资源，因此需要修改 `jobEnqueueableFns`，涉及 `overcommit` 和 `proportion` 两个插件。若计入全部弹性资源后仍不足以满足新作业的 minRequest，新作业仍应处于 Pending 状态。
  ![](images/elastic-scheduler-job1-3.png)

2. Allocate 分配动作（已实现）
- 控制器或 Operator 在开始时创建所有 Pod。调度器优先调度满足 minAvailable 所需的 Pod，有空闲资源后再调度弹性 Pod。

3. 队列内的 Preempt 抢占动作
- 同一队列中存在资源不足的作业时，抢占弹性 Pod（已实现）。
- 若全部弹性资源也无法满足该作业的 minRequest，则不必抢占。

4. 集群范围内的 Reclaim 回收动作
- 若队列超额使用资源，无论其 `reclaimable` 字段为 true 还是 false，均回收该队列的弹性资源。
