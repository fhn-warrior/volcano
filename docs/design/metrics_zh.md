## 调度器监控

## 简介
用户可以通过控制器日志和作业事件监控调度器。这些信息有助于调试，但难以持续观察 Volcano 的长期运行情况。用户还希望在统一视图中监控 Volcano，及时解决严重的性能问题，见 [#427](https://github.com/kubernetes-sigs/kube-batch/issues/427)。

本文说明计划为 Volcano 新增的性能监控指标。

## 指标
Volcano 需要暴露指标端点，提供 goroutine 数量、垃圾回收耗时、CPU 和内存用量等 Go 进程指标，以及插件或调度动作耗时等 Volcano 自定义指标。

所有指标都以 `volcano_` 为前缀。

### Volcano 执行耗时
这组指标跟踪 Volcano 调度循环中插件和动作的执行情况。

| **指标名称**                           | **指标类型** | **标签**                                                                                | **说明**                                                                |
|-------------------------------------------|-----------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| `e2e_scheduling_latency_milliseconds`     | Histogram（直方图）       | 无                                                                                      | 端到端调度时延，单位为毫秒（调度算法与绑定） |
| `e2e_job_scheduling_latency_milliseconds` | Histogram（直方图）       | 无                                                                                      | 作业端到端调度时延，单位为毫秒                              |
| `e2e_job_scheduling_duration`             | Gauge（仪表）           | `job_name`=&lt;job_name&gt;, `queue`=&lt;queue&gt;, `job_namespace`=&lt;job_namespace&gt; | 作业端到端调度耗时                                             |
| `e2e_job_scheduling_start_time`           | Gauge（仪表）           | `job_name`=&lt;job_name&gt;, `queue`=&lt;queue&gt;, `job_namespace`=&lt;job_namespace&gt; | 作业端到端调度开始时间                                           |
| `plugin_scheduling_latency_milliseconds`  | Histogram（直方图）       | `plugin`=&lt;plugin_name&gt;, `OnSession`=&lt;OnSession&gt;                               | 插件调度时延，单位为毫秒                                      |
| `action_scheduling_latency_milliseconds`  | Histogram（直方图）       | `action`=&lt;action_name&gt;                                                              | 调度动作时延，单位为毫秒                                      |
| `task_scheduling_latency_milliseconds`    | Histogram（直方图）       | 无                                                                                      | 任务调度时延，单位为毫秒                                        |


### Volcano 运行情况
这组指标描述 Volcano 的内部运行状态。

| **指标名称**                        | **指标类型** | **标签**                                                        | **说明**                               |
|----------------------------------------|-----------------|-------------------------------------------------------------------|-----------------------------------------------|
| `schedule_attempts_total`              | Counter（计数器）         | `result`=&lt;result&gt;                                           | 尝试调度 Pod 的次数       |
| `pod_preemption_victims`               | Gauge（仪表）           | 无                                                              | 选中作为抢占对象的任务数     |
| `total_preemption_attempts`            | Counter（计数器）         | 无                                                              | 集群内尝试抢占的总次数      |
| `unschedule_task_count`                | Gauge（仪表）           | `job_id`=&lt;job_id&gt;                                           | 调度失败的任务数        |
| `unschedule_job_counts`                | Gauge（仪表）           | 无                                                              | 无法调度的作业数     |
| `queue_allocated_milli_cpu`            | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列已分配的 CPU 数量             |
| `queue_allocated_memory_bytes`         | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列已分配的内存量                |
| `queue_allocated_scalar_resources`     | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;, `resource`=&lt;resource_name&gt; | 队列已分配的标量资源量       |
| `queue_request_milli_cpu`              | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列请求的 CPU 数量             |
| `queue_request_memory_bytes`           | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列请求的内存量                |
| `queue_request_scalar_resources`       | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;, `resource`=&lt;resource_name&gt; | 队列请求的标量资源量       |
| `queue_deserved_milli_cpu`             | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列应得的 CPU 数量              |
| `queue_deserved_memory_bytes`          | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列应得的内存量                 |
| `queue_deserved_scalar_resources`      | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;,                                  | 队列应得的标量资源量        |
| `queue_capacity_mill_cpu`              | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;,                                  | 队列的 CPU 容量              |
| `queue_capacity_memory_bytes`          | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;,                                  | 队列的内存容量                 |
| `queue_capacity_scalar_resources`      | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;, `resource`=&lt;resource_name&gt; | 队列的标量资源容量        |
| `queue_real_capacity_mill_cpu`         | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;,                                  | 队列的 CPU 实际容量         |
| `queue_real_capacity_memory_bytes`     | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;,                                  | 队列的内存实际容量            |
| `queue_real_capacity_scalar_resources` | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;, `resource`=&lt;resource_name&gt; | 队列的标量资源实际容量   |
| `queue_share`                          | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列份额                           |
| `queue_weight`                         | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列权重                          |
| `queue_overused`                       | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列是否超额使用资源                 |
| `queue_pod_group_inqueue_count`        | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列中处于 Inqueue 状态的 PodGroup 数量 |
| `queue_pod_group_pending_count`        | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列中处于 Pending 状态的 PodGroup 数量 |
| `queue_pod_group_running_count`        | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列中处于 Running 状态的 PodGroup 数量 |
| `queue_pod_group_unknown_count`        | Gauge（仪表）           | `queue_name`=&lt;queue_name&gt;                                   | 队列中处于 Unknown 状态的 PodGroup 数量 |
| `namespace_share`                      | Gauge（仪表）           | `namespace_name`=&lt;namespace_name&gt;                           | 命名空间应得的 CPU 数量          |
| `namespace_weight`                     | Gauge（仪表）           | `namespace_name`=&lt;namespace_name&gt;                           | 命名空间权重                      |
| `job_share`                            | Gauge（仪表）           | `job_id`=&lt;job_id&gt;, `job_ns`=&lt;job_ns&gt;                  | 作业份额                             |
| `job_retry_counts`                     | Counter（计数器）         | `job_id`=&lt;job_id&gt;                                           | 作业重试次数        |
| `job_completed_phase_count`            | Counter（计数器）         | `job_name`=&lt;job_name&gt; `queue_name`=&lt;queue_name&gt;       | 作业进入完成阶段的次数             |
| `job_failed_phase_count`               | Counter（计数器）         | `job_name`=&lt;job_name&gt; `queue_name`=&lt;queue_name&gt;       | 作业进入失败阶段的次数                |

### Volcano 存活检查
健康检查记录 Volcano 最近一次活动时间，并判断是否超时。
