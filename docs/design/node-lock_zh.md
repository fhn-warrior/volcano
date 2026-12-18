# 节点锁

## 简介

`Node Lock` 机制确保每个节点上同一时间只有一个 Pod 请求某种第三方资源。为此，在 `schedule.allocate` 阶段锁定目标节点上的对应资源，待 `devicePlugin.Allocate` 成功分配所有相关资源后再解锁。

## 背景

我们计划让 Volcano 支持 GPU、NPU 等第三方资源共享。通常由以 DaemonSet 部署的 `device plugin` 注册和分配这些资源。Pod 请求第三方资源时，kubelet 向设备插件发送 `AllocateRequest`，其中包含所请求的设备 UUID，却没有发起请求的 Pod 或容器信息。因此设备插件无法确定请求来自哪个 Pod，也就无法获取该 Pod 的注解。
使用 `Node Lock` 后，同一时间只有一个 Pod 在该节点上请求这项资源。设备插件因此可以读取调度器写入 pod.annotations 的附加信息，执行更精细的操作。如下图所示。

![img](./images/node-lock.jpg)

## 实现方式

通过修改节点注解实现节点锁。每种设备单独使用自己的锁，注解中记录持有锁的 Pod 和时间戳。移除注解即释放锁。示例如下。

### PODA 在 node_A 上锁定 GPU 和 NPU 资源

node_A.annotations["gpu"]="2022-10-28T03:10:22Z_PODA"
node_A.annotations["npu"]="2022-10-28T03:10:22Z_PODA"

### PODA 释放 node_A 上的 NPU 锁

node_A.annotations["gpu"]="2022-10-28T03:10:22Z_PODA"

### PODA 释放 node_A 上的 GPU 锁

删除 gpushare 和 npushare 两个注解。
