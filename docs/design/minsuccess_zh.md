# 最小成功任务数（MinSuccess）

## 设计动机

有时作业需要部署 Nginx、Redis 等服务型任务，这些任务会一直处于 `Running`
状态。如何判断这类作业已经完成？仅靠 `minAvailable` 无法解决，因为
`minAvailable` 只在**作业等待调度**和**所有任务都已完成或失败**时起作用。它无法在
**作业运行期间**改变作业状态并回收这些服务型任务。

![](images/min-success-1.png)

## 设计方案
为此引入 `minSuccess` 字段，用于指定需要有多少个任务成功，
才能将作业状态改为 `Completed` 并回收其余仍在运行的 Pod。

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: test-job
spec:
  minAvailable: 6
  minSuccess: 5
  schedulerName: volcano
  queue: default
  plugins:
    svc: []
  tasks:
    - replicas: 5
      name: "task"
      template:
        metadata:
          name: task
        spec:
          containers:
            - image: ubuntu
              imagePullPolicy: IfNotPresent
              name: task
              resources:
                requests:
                  cpu: "1"
          restartPolicy: OnFailure
    - replicas: 1
      name: "redis"
      template:
        metadata:
          name: redis
        spec:
          containers:
            - image: redis
              imagePullPolicy: IfNotPresent
              name: redis
          restartPolicy: OnFailure
```

![](images/min-success-2.png)

从上图可以看到，完成 5 个任务后，控制器就会将作业标记为 `Completed`，并回收 Redis Pod。
