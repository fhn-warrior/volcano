# PodGroup 状况

## 背景

目前 PodGroup 只有 `Unschedulable` 与 `Scheduled` 两种状况。未入队的作业没有经过调度，但事件的原因显示为 `Unschedulable`，PodGroup 状况的原因则为 `NotEnoughResources`。两者都没有反映真实原因 `job is not enqueued`（作业尚未入队）。

## 设计动机

为区分无法入队与其他不可调度原因，建议做以下修改。

## 设计方案

1. 为 PodGroup 事件增加 `Uninqueueable` 原因。

```go
 // PodGroupUnInqueueable is Uninqueueable event type
 PodGroupUnInqueueable PodGroupConditionType = "Uninqueueable"
```

2. 为 PodGroup 状况增加 `NotInqueueable` 原因。

```go
 // NotInqueueableReason if probed if job is rejected to enqueue
 NotInqueueableReason string = "NotInqueueable"
```
