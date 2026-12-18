# 部署多个 Volcano 调度器

## 简介

有时需要将集群划成多个分区，用于不同用途。

![multi-scheduler](images/multi-volcano-schedulers.png)

### 优点
- 各分区可以相互隔离。
- 每个分区具备完整的调度能力。
- 允许用户独占部分节点。
- 可以把系统服务调度到指定节点。

### 用法

#### 配置调度器
为每个调度器命名，并添加 `selector` 以筛选节点。

`selector`（标签查询）支持使用英文冒号，例如 --node-selector key1:value1,key2:value2。

```diff
# Scheduler deployment
...
     spec:
       containers:
         - args:
             - --logtostderr
             - --scheduler-conf=/volcano.scheduler/volcano-scheduler.conf
+            - --scheduler-name=gpu
+            - --node-selector=zone:gpu
             - -v=3
             - 2>&1
```

#### 配置控制器

控制器需要指定多个 `scheduler-name`。

```diff
# Controller deployment
...
     spec:
       containers:
         - args:
             - --logtostderr
+            - --scheduler-name=volcano
+            - --scheduler-name=gpu
             - -v=4
             - 2>&1
```

#### 配置 Job

```diff
 apiVersion: batch.volcano.sh/v1alpha1
 kind: Job
 metadata:
   name: run-gpu
 spec:
   minAvailable: 3
+  schedulerName: gpu   # need to specify scheduler name
 tasks:
 - replicas: 3
   name: worker
   template:
     metadata:
       name: worker
     spec:
       containers:
       - image: tensorflow/tensorflow:latest-gpu
         name: tensorflow
         resources:
           requests:
             cpu: 1
             memory: 10Gi
             nvidia.com/gpu: 2
```

#### 配置 Deployment

用户也可以修改 Deployment 中的 `schedulerName`，让 vc-scheduler 调度系统服务。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      schedulerName: volcano
      containers:
        - name: nginx
          image: nginx
```
