# 作业内的任务优先级

## 简介

当工作负载以作业或任务的形式提交给 kube-batch 时，
kube-batch 会对这些作业或任务进行优先级排序，优先处理
高优先级的对象。本文介绍同一作业内各任务如何排序。

## 实现方式

kube-batch 根据以下信息决定任务优先级。

1. TaskSpec（即 YAML 中的 PodSpec）指定的任务优先级。
2. 任务创建时间。
3. 任务 UID。

![taskordering](./images/task_order.png)

若 kube-batch 加载了 priority 插件，就根据
TaskSpec 中指定的任务优先级排序。
否则，比较任务的 creationTime。创建时间越早，
优先级越高。如果 creationTime 也相同，
则比较 UID 决定顺序。
