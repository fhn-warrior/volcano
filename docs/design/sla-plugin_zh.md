# 服务等级协议（SLA）插件

## 简介

向 Volcano 提交作业时，用户可能希望设置特定约束，例如限制最长 Pending 时间，防止作业长期等不到资源。这些约束可以视作 Volcano 和用户约定的服务等级协议（SLA）。sla 插件用于接收并执行单个作业或整个集群的 SLA 配置。

## 解决方案

1. sla 插件提供 `sla-waiting-time` 参数以实现作业资源预留。`sla-waiting-time` 表示作业在 `Pending` 或 `inqueue` 状态下尚未获分配资源时允许等待的最长时间。超过 `sla-waiting-time` 后，`sla` 插件会立即将作业设为 `inqueue`，这一操作在 `enqueue` 动作中完成。随后，`sla` 插件会锁定为该作业的 Pod 预分配的空闲资源，这一步发生在 `allocate` 动作中，即使作业尚未 `Ready` 也会保留这些资源。通过这种方式，`sla` 插件实现了大型作业选举和资源预留，替代 v1.1.0 中的 `elect` 与 `reserve` 两个动作。

2. `sla-waiting-time` 参数既可以针对单个作业设置，也可以对集群内全部作业设置。
   1. 针对单个作业，用户可以按如下格式设置作业注解。

      ```yaml
      apiVersion: batch.volcano.sh/v1alpha1
      kind: Job
      metadata:
        annotations:
          sla-waiting-time: 1h2m3s
      ```

   2. 针对所有作业，可以设置 `sla-waiting-time` 字段。它属于 `sla` 插件参数，通过 `volcano-scheduler-configmap` 按以下格式配置。

      ```yaml
        actions: "enqueue, allocate, backfill"
        tiers:
        - plugins:
          - name: priority
          - name: gang
          - name: sla
            arguments:
              sla-waiting-time: 1h2m3s
      ```

3. `sla` 插件提供三个回调函数，分别为 `JobEnqueueableFn`、`JobPipelinedFn` 和 `JobOrderFn`。

   1. `JobEnqueueableFn` 返回 `Permit` 的条件是作业在 `Pending` 状态下等待的时间超过 `sla-waiting-time`。随后作业立即通过 `enqueue` 动作并进入 `inqueue` 状态，即使其他插件返回 `Reject` 或 `Abstain`，也不阻止作业进入 `inqueue`。

   2. `JobPipelinedFn` 返回 `Permit` 的条件是作业在 `inqueue` 状态下的等待时间超过 `sla-waiting-time`。此时作业立即进入 `Pipelined` 状态，其他插件即使返回 `Reject` 或 `Abstain` 也无法阻止作业进入 `Pipelined`。这样，即便作业尚未就绪，`allocate` 动作也会为其 Pod 预留资源。

   3. `JobOrderFn` 会调整作业在 `enqueue` 和 `allocate` 动作等待队列中的顺序。等待时间越接近 `sla-waiting-time`，作业在 `JobOrderFn` 中获得的分数就越高。该函数由 `sla` 插件提供。高分作业更可能排在优先队列前部，从而有机会使用更多空闲资源，更早进入 `inqueue` 状态并获得资源。

4. `sla` 插件的执行流程如下图。
  ![workflow](./images/sla_plugin_execution_flow_chart.svg)

## 功能交互

1. 当前只需 `sla-waiting-time` 一个参数，为简化调用，直接将其放入注解。以后若 `sla` 插件增加更多参数，可考虑采用与 `svc`、`ssh` 类似的 Job 插件调用方式。
