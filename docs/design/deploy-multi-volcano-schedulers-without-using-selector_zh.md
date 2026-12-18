# 不使用选择器部署多个 Volcano 调度器的简便方法

## 背景

在一些高吞吐场景中，单个调度器无法满足需求。除优化单个调度器的性能外，还可以部署多个 Volcano 调度器来提升整体调度吞吐量。

## 简介
此前需要用标签把集群节点划分为多个分区，每个 Volcano 调度器负责一个分区。提交 Pod 时还需在 spec 中指定 schedulerName。这种方式在大规模集群中尤其不便。本文介绍另一种多调度器部署方案，以减少对工作负载和节点的改动。
使用 StatefulSet 部署 Volcano 调度器，根据哈希算法自动为 Job 和 Node 分配负责的调度器。 

![多调度器部署示意图](images/multi-volcano-schedulers-without-using-selector.png) 

## 部署步骤

### 1. 准备 Volcano 调度器的 YAML 文件，可以参考以下示例。
```
kind: StatefulSet
apiVersion: apps/v1
metadata:
  name: volcano-scheduler
  namespace: volcano-system
  labels:
    app: volcano-scheduler
spec:
  replicas: 3
  selector:
    matchLabels:
      app: volcano-scheduler
  serviceName: "volcano-scheduler"
  template:
    metadata:
      labels:
        app: volcano-scheduler
    spec:
      serviceAccount: volcano-scheduler
      containers:
        - name: volcano-scheduler
          image: volcanosh/vc-scheduler:ae78900d21dce8522eb04b6817aac66c9abd01e2
          args:
            - --logtostderr
            - --scheduler-conf=/volcano.scheduler/volcano-scheduler.conf
            - -v=3
            - 2>&1
          imagePullPolicy: "IfNotPresent"
          env:
            - name: MULTI_SCHEDULER_ENABLE
              value: "true"
            - name: SCHEDULER_NUM
              value: "3"
            - name: SCHEDULER_POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          volumeMounts:
            - name: scheduler-config
              mountPath: /volcano.scheduler
      volumes:
        - name: scheduler-config
          configMap:
            name: volcano-scheduler-configmap
apiVersion: v1
kind: Service
metadata:
  name: volcano-scheduler
  labels:
    app: volcano-scheduler
spec:
  ports:
  - port: 80
    name: volcano-scheduler
  clusterIP: None
  selector:
    app: volcano-scheduler
```            

说明
1. 环境变量 MULTI_SCHEDULER_ENABLE 用于启用或禁用多调度器模式。
2. SCHEDULER_NUM 指定计划启动的 Volcano 调度器数量。

### 2. 部署 StatefulSet
```
kubectl apply -f <volcano-statefulset.yaml>
```

