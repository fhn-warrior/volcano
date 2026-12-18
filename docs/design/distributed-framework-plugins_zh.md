# 分布式框架插件

  - [设计动机](#motivation)
  - [目标](#goals)
  - [设计方案](#design)
    - [机器学习分布式模式简介](#introduction-of-ml-distributed-pattern)
    - [实现方式](#implementation)
      - [TensorFlow 插件](#tensorflow-plugin)
      - [其他框架](#other-framework)
      - [任务启动顺序](#task-launch-sequence)
      - [Webhook](#webhook)
<a id="motivation"></a>

## 设计动机

Volcano 广泛用于机器学习，但用户有时需要完成相当复杂的配置。

- 用户需要熟悉 Volcano Job 的插件，例如 `svc`、`env` 和 `ssh`。 
  - 例如，使用 Volcano 运行 MPI 作业时，需要清楚插件如何将所有工作节点的名称写入 `/etc/volcano/mpiworker.host` 这样的文件。
- 用户还得熟悉 Shell 语法，才能从插件生成的文件中构造集群配置参数。 
  - 例如，TensorFlow 作业的 `TF_CONFIG` 需要根据 `worker.host` 和 `ps.host` 两个文件生成。
- 用 Volcano 运行分布式机器学习作业还不够直观。用户必须为每项分布式训练任务仔细配置 `lifeCyclePolicy` 和 `restartPolicy`。 
  - 例如，在 MPI 作业中，所有 worker 就绪前，master 会不断失败并重启。因此用户应为 master 设置 `OnFailure` 重启策略和 `TaskCompleted-CompleteJob` 生命周期策略。

为分布式机器学习作业增加内置插件，让 Volcano 识别更多作业类型，可以降低用户配置机器学习工作负载的难度。

<a id="goals"></a>

## 目标

- 新增多种分布式框架插件，包括但不限于 TensorFlow、MPI、PyTorch 和 MXNet 插件。

  - 这些插件会修改 Pod spec，以适配指定框架的分布式运行模式。

- 简化机器学习分布式拓扑配置。

  - 使用初始化容器，确保各任务按拓扑顺序启动。

- 简化插件用法，用户只需在 Job spec 中增加几行配置。例如下例。
  ```yaml
  spec:
    plugins:
      tensorflow: []
  ```

<a id="design"></a>

## 设计方案

<a id="introduction-of-ml-distributed-pattern"></a>

### 机器学习分布式模式简介 

下表总结不同机器学习框架的分布式训练模式，包括节点拓扑、环境变量、所需文件及启动入口。

| 框架                         | 拓扑                                                     | 环境变量                                        | 文件                                           | 启动入口                                                   |
| --------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------ |
| TensorFlow                        | **参数服务器模式**由 Chief、Evaluator、Worker 和 PS 组成<br />**All-Reduce 模式**包含多个 Worker | `TF_CONFIG` 表示 TensorFlow 集群配置                         | 无                                           | `python TRAINING_SCRIPT.py (--arg1 ... train script args...)` |
| PyTorch（官方推荐） | 主节点与工作节点                                              | `PET_MASTER_ADDR` 主节点地址<br/>`PET_MASTER_PORT` 主节点端口<br />`PET_NNODES` 节点总数<br/>`PET_NPROC_PER_NODE` 每个节点的进程数<br/>`PET_NODE_RANK` 当前节点序号 | 无                                           | `python -m torch.distributed.run TRAINING_SCRIPT.py (--arg1 ... train script args...)` |
| PyTorch（自定义）                  | 主节点与工作节点                                              | `MASTER_ADDR` 主节点地址<br/>`MASTER_PORT` 主节点端口<br />`WORLD_SIZE` 节点总数<br/>`RANK` 当前节点序号 | 无                                           | `python TRAINING_SCRIPT.py (--arg1 ... train script args...)` |
| MXNet                             | 调度节点、工作节点与参数服务器                                      | `DMLC_PS_ROOT_URI` 调度节点地址<br />`DMLC_PS_ROOT_PORT` 调度节点端口<br/>`DMLC_NUM_SERVER` 参数服务器数量<br/>`DMLC_NUM_WORKER` 工作节点数量<br/>`DMLC_ROLE` 当前节点角色 | 无                                           | `python TRAINING_SCRIPT.py (--arg1 ... train script args...)` |
| MPI                               | 主节点与工作节点                                              | `OMPI_MCA_orte_default_hostfile` 默认主机文件路径<br /> | hostfile 包含各节点名称及可用槽位数 | **主节点** `mpirun --hostfile HOSTFILE (-H HOSTS)  python TRAINING_SCRIPT.py (--arg1 ... train script args...)`<br />**工作节点** `/usr/sbin/sshd -D` |

<a id="implementation"></a>

### 实现方式

了解不同框架的分布式模式后，就可以分别实现相应插件。

<a id="tensorflow-plugin"></a>

#### TensorFlow 插件

TensorFlow 插件的关键是为每个 Pod 正确设置 `TF_CONFIG` 环境变量。

首先需要知道 Volcano Job 中各任务的集群角色和对外暴露的端口。这些信息可以通过 Job spec 中的插件参数传递。

```yaml
spec:
  plugins:
    # set tensorflow plugin
    tensorflow: ["--port=5000", "--worker=worker", "--ps=ps"]
```

在 `tensorflowPlugin` 的实现中解析这些参数。

```go
// tensorflowPlugin is plugin for tensorflow framework
type tensorflowPlugin struct {
	tfArguments   []string
	Clientset     pluginsinterface.PluginClientset
	psName        string
	workerName    string
	chiefName     string
	evaluatorName string
	port          int
}
// parse all arguments
func (tp *tensorflowPlugin) addFlags() {
	flagSet := flag.NewFlagSet(tp.Name(), flag.ContinueOnError)
	flagSet.StringVar(&tp.psName, "ps", "ps", "name of ps role task")
	flagSet.StringVar(&tp.workerName, "worker", "worker", "name of ps role task")
	flagSet.StringVar(&tp.chiefName, "chief", "chief", "name of chief role task")
	flagSet.StringVar(&tp.evaluatorName, "evaluator", "evaluator", "name of evaluator role task")
	flagSet.IntVar(&tp.port, "port", 2222, "serviec port")
	if err := flagSet.Parse(sp.tfArguments); err != nil {
		klog.Errorf("plugin %s flagset parse failed, err: %v", tp.Name(), err)
	}
}
```

然后在 `OnPodCreate` 方法中修改 Pod spec。

```go
func (tp *tensorflowPlugin) OnPodCreate(pod *v1.Pod, job *batch.Job) error {
	// do not patch if job is not distributed
	if len(job.Spec.Tasks) == 1 && job.Spec.Tasks[0].Replicas == 1 {
		return nil
	}
	// generate tfconfig spec
	c, err := tp.generateTFConfig(pod, job)
	if err != nil {
		return err
	}
	raw, err := json.Marshal(c)
	if err != nil {
		return err
	}
	// add TF_CONFIG envrionment
	for i := range pod.Spec.Containers {
		pod.Spec.Containers[i].Env = append(pod.Spec.Containers[i].Env, v1.EnvVar{
			Name:  "TF_CONFIG",
			Value: string(raw),
		})
	}
	return nil
}
```

`TF_CONFIG` 的结构如下。

```go
type tfClusterSpec struct {
	Cluster clusterInfo `json:"cluster"`
	Task    taskInfo    `json:"task"`
}

type clusterInfo struct {
	PS        []string `json:"ps,omitempty"`
	Worker    []string `json:"worker,omitempty"`
	Chief     []string `json:"chief,omitempty"`
	Evaluator []string `json:"evaluator,omitempty"`
}

type taskInfo struct {
	Type  string `json:"type"`
	Index int    `json:"index"`
}
```

由此可以为作业中的每个 Pod 生成一份 `tfClusterSpec`，示例如下。
```go
// generateTFConfig generate tfClusterSpec by a given pod and job
func (tp *tensorflowPlugin) generateTFConfig(pod *v1.Pod, job *batch.Job) (tfClusterSpec, error) {
	// get task index by pod
	index, err := strconv.Atoi(helpers.GetPodIndexUnderTask(pod))
	if err != nil {
		return tfClusterSpec{}, err
	}
	// get task type by pod and job
	taskType := tp.getTaskType(pod, job)
	// get cluster info by job
	spec := tfClusterSpec{
		Cluster: tp.getClusterInfo(job),
		Task: taskInfo{
			Type:  taskType,
			Index: index,
		},
	}
	return spec, nil
}

// getClusterInfo return a clusterInfo by a given job
func (tp *tensorflowPlugin) getClusterInfo(job *batch.Job) clusterInfo {
	cluster := clusterInfo{}
	for _, ts := range job.Spec.Tasks {
		hosts := []string{}
		for i := 0; i < int(ts.Replicas); i++ {
			// generate domain name for each task replicas
			hosts = append(hosts, helpers.MakeDomainName(job.Name, ts, i))
		}
		// assign all hostnames to clusterInfo
		switch ts.Name {
		case tp.psName:
			cluster.PS = hosts
		case tp.workerName:
			cluster.Worker = hosts
		case tp.chiefName:
			cluster.Chief = hosts
		case tp.evaluatorName:
			cluster.Evaluator = hosts
		}
	}
	return cluster
}
```

#### PyTorch 插件

与 TensorFlow 插件类似，首先需要知道 Volcano Job 中各任务的集群角色和对外暴露的端口，这些信息可通过 Job spec 中的插件参数传入。

```yaml
spec:
  plugins:
    # set pytorch plugin
    pytorch: ["--master=master","--worker=worker","--port=23456"]
```

在 `pytorchPlugin` 的实现中解析这些参数。

```go
// pytorchPlugin is plugin for pytorch framework
type pytorchPlugin struct {
	pytorchArguments []string
	clientset        pluginsinterface.PluginClientset
	masterName       string
	workerName       string
	port             int
}
```

随后在 `OnPodCreate` 方法中，将 PyTorch 分布式训练所需的环境变量添加到容器中。
主要环境变量如下。
* `MASTER_ADDR` 主节点地址
* `MASTER_PORT` 主节点端口
* `WORLD_SIZE` 节点总数
* `RANK` 当前节点序号

<a id="other-framework"></a>

#### 其他框架

其他框架大多与 TensorFlow 相似。MPI 比较特殊，通常还需要 `hostfile`，例如下例。

```
jobname-worker-0.jobname slots=4
jobname-worker-1.jobname slots=4
jobname-worker-2.jobname slots=4
```

要生成 `hostfile`，需要创建一个 `configMap`，创建时机为 `OnJobAdd` 阶段。

```go
func (mp *mpiPlugin) OnJobAdd(job *batch.Job) error {
	// generate hostfile, and create a configmap
	data := map[string]string{"hostfile": mp.hostfile(job)}
	if err := helpers.CreateOrUpdateConfigMap(job, mp.Clientset.KubeClients, data, mp.cmName(job)); err != nil {
		return err
	}

	if job.Status.ControlledResources["plugin-"+mp.Name()] == mp.Name() {
		return nil
	}
	job.Status.ControlledResources["plugin-"+mp.Name()] = mp.Name()
	return nil
}
```

`configMap` 中的数据如下。

```yaml
data:
  hostfile: |-
    jobname-worker-0.jobname slots=4
    jobname-worker-1.jobname slots=4
    jobname-worker-2.jobname slots=4
```

> 工具函数 `CreateOrUpdateConfigMap` 会给 ConfigMap 的元数据添加所有者引用。删除 Job 时，对应的 ConfigMap 也会被删除。



在 `OnPodCreate` 阶段，将 `hostfile` 加入 Pod 的卷并挂载到指定路径，例如 `/etc/mpi/hostfile`。同时还应设置 `OMPI_MCA_orte_default_hostfile` 环境变量。

```go
func (mp *mpiPlugin) OnPodCreate(pod *v1.Pod, job *batch.Job) error {
	// generate hostfile volume and volumeMount
	volume := mp.hostfileVolume(job)
	mount := mp.hostfileVolumeMount(job)
	// add to pod and containers
	pod.Spec.Volumes = append(pod.Spec.Volumes, vm)
	for i := range pod.Spec.Containers {
		pod.Spec.Containers[i].VolumeMounts = append(pod.Spec.Containers[i].VolumeMounts, mount)
		pod.Spec.Containers[i].Env = append(pod.Spec.Containers[i].Env, v1.EnvVar{
		    Name: "OMPI_MCA_orte_default_hostfile",
		    Value: "/etc/mpi/hostfile",
		})
	}
	return nil
}
```

<a id="task-launch-sequence"></a>

#### 任务启动顺序

如*设计动机*一节所述，分布式机器学习训练经常需要配置任务级拓扑和启动顺序，但当时 Volcano 还没有任务级调度策略。
可以在插件中设置任务依赖， 

 - 例如通过 `InitContainer` 控制任务间的依赖关系。
 - 也欢迎提出其他方案。

##### 使用初始化容器

在 `OnPodCreate` 中可以向 Pod 添加 `InitContainers`。下面以 MPI 插件为例。

```go
func (mp *mpiPlugin) OnPodCreate(pod *v1.Pod, job *batch.Job) error {
	// ......
	// Other code
	// ......

	// Add an init container to wait for dependency tasks
	// Get dependency tasks by pod and job
	depTasks := mp.getDepTasks(pod, job)
	if len(depTasks) != 0 {
	    // Generate an init container and insert it into pod spec
		pod.Spec.InitContainers = append(pod.Spec.InitContainers, mlhelpers.CreateInitContainer(depTasks, job))
	}
	return nil
}
```

MPI 的 master 任务需要等待 worker 任务，因此只需为 master Pod 生成依赖任务列表。

```go
func (mp *mpiPlugin) getDepTasks(pod *v1.Pod, job *batch.Job) (tasks []batch.TaskSpec) {
	// get task name from pod
	taskName := mlhelpers.GetTaskName(pod, job)
	if taskName == mp.masterName {
	    // get task spec from job by a given task name
		if t, ok := mlhelpers.GetTaskSpec(mp.workerName, job); ok {
			tasks = append(tasks, t)
		}
	}
	return
}
```

下面提供一种 `InitContainer` 的实现。虽然有一定局限，但可以覆盖常见场景，也欢迎提出更好的方案。

初始化容器的逻辑很简单。它向每个任务 Pod 的域名发送 ICMP 消息，检查 Pod 是否存活。以下是 Shell 脚本示例。

```shell
SECONDS=0
while true
do
	ok=true
	for ip in ${IP_LIST}
	do
		ping -c 1 $ip >/dev/null
		if [ $? -ne 0 ]
		then
			ok=false
			break
		fi
	done
	if $ok
	then
		exit 0
	else
		if [ $SECONDS -gt ${WAIT_TIMEOUT} ]
		then
			exit 1
		fi
		sleep 5
	fi
done
```



##### 其他备选方案

引入[任务启动顺序设计](https://github.com/volcano-sh/volcano/blob/master/docs/design/task-launch-order-within-job.md)后，可以复用已有机制管理任务的启动顺序。

#### Webhook

上述分布式框架插件依赖 svc 等其他插件，因此需要新增逻辑确保依赖的插件存在。

Webhook 需要补充以下逻辑。

1. 检查是否配置了分布式框架插件。
2. 向 Job spec 中补入插件依赖。
