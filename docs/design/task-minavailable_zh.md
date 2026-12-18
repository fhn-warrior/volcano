# 支持在任务级设置 MinAvailable

@[shinytang6](https://github.com/shinytang6)，2020 年 11 月 19 日

## 设计动机
如 [Issue 988](https://github.com/volcano-sh/volcano/issues/988) 所述，Volcano 应支持在任务级设置 minAvailable。

## 设计方案

#### 为任务支持 minAvailable。

介绍具体实现前，先说明 `MinAvailable` 字段的用途。
当前 `MinAvailable` 字段只支持作业级设置。
1. 在 Gang 调度中，`MinAvailable` 决定 VCJob 是否具备调度资格。当有效任务数量之和 ≥ job.minAvailable 时，认为该作业有效、可以调度。
2. `MinAvailable` 决定 VCJob 的最终状态。例如，作业结束时，若成功任务数 ≥ job.minAvailable，就将作业状态设为 `Completed`，否则设为 `Failed`。

为了在任务级支持 minAvailable，建议进行以下修改。
1. 在任务级定义 `minAvailable` 字段，通过 Webhook 校验并设置默认值。

    新增字段如下。
    ```
    // TaskSpec specifies the task specification of Job.
    type TaskSpec struct {
        ...
        
        // The minimal available pods to run for this Task
        // Defaults to the task replicas
        // +optional
        MinAvailable *int32 `json:"minAvailable,omitempty" protobuf:"bytes,2,opt,name=minAvailable"`
    }
    ```

2. 调度器根据 `PodGroup` 调度，不直接感知 Job，因此需要为 `PodGroup` 新增字段，记录不同任务各自的 minMember。

   新增字段如下。
   ```
   // PodGroupSpec represents the template of a pod group.
   type PodGroupSpec struct {
        ...
       
        // MinTaskMember defines the minimal number of pods to run each task in the pod group;
        // if there's not enough resources to start each task, the scheduler
        // will not start anyone.
        MinTaskMember map[string]int32
   }
   ```
3. 在现有 Gang 调度逻辑之前增加判断。当前只要有效任务总数 ≥ job.minAvailable，就认为作业有效。新增逻辑要求，若任务设置了 `minAvailable`，该任务的有效 Pod 数还必须满足有效 Pod 数 ≥ job.task.minAvailable，才能判定整个作业有效。
4. 修改作业状态判断。当前若成功 Pod 总数 ≥ job.minAvailable，就认为作业状态为 `Completed`。为支持任务级判断，可能需要在 `JobStatus` 中新增字段记录各任务下 Pod 的状态，因为当前 `JobStatus` 只记录不同状态的 Pod 数量，无法区分各 Pod 所属的任务。

    新增字段如下。
    
    ```
    // TaskState contains details for the current state of the task.
    type TaskState struct {
        // The phase of Task.
        // +optional
        Phase map[v1.PodPhase]int32 `json:"phase,omitempty" protobuf:"bytes,11,opt,name=phase"`
    } 
   
    // JobStatus represents the current status of a Job.
    type JobStatus struct {
        ...
        
        // The status of pods for each task
        // +optional
        TaskStatusCount map[string]TaskState `json:"taskStatusCount,omitempty" protobuf:"bytes,21,opt,name=taskStatusCount"`
    }
    ```
