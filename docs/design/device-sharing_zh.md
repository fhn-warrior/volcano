# Volcano 中的设备共享

## 简介

我们为 GPU、NPU、FPGA 等可共享设备实现通用接口 Devices，并用该接口重新实现现有的 GPU 共享机制，以便简化设备共享的实现并理清代码结构。若要让 vc-scheduler 支持另一种设备的共享，只需实现 Devices 中的方法，将相关逻辑放在 pkg/scheduler/api/devices 下。 

## 背景

我们计划让 Volcano 支持共享 GPU、NPU 等第三方资源。起初尝试沿用 predicate.gpushare 的实现，很快发现相关逻辑分散在 device_info.go、node_info.go、pod_info.go 和整个 predicate 目录。照此方式扩展需要深入修改 vc-scheduler API，最终各类设备的共享逻辑会充斥调度器 API，增加维护难度。

## 实现方式

### Devices 接口设计

Devices 接口的设计如下。

```
type Devices interface {
	//following two functions used in node_info
	//AddResource is to add the corresponding device resource of this 'pod' into current scheduler cache
	AddResource(pod *v1.Pod)
	//SubResoure is to substract the corresponding device resource of this 'pod' from current scheduler cache
	SubResource(pod *v1.Pod)

	//following four functions used in predicate
	//HasDeviceRequest checks if the 'pod' request this device
	HasDeviceRequest(pod *v1.Pod) bool
	//FiltreNode checks if the 'pod' fit in current node
	// The first return value represents the filtering result, and the value range is "0, 1, 2, 3"
	// 0: Success
	// Success means that plugin ran correctly and found pod schedulable.

	// 1: Error
	// Error is used for internal plugin errors, unexpected input, etc.

	// 2: Unschedulable
	// Unschedulable is used when a plugin finds a pod unschedulable. The scheduler might attempt to
	// preempt other pods to get this pod scheduled. Use UnschedulableAndUnresolvable to make the
	// scheduler skip preemption.
	// The accompanying status message should explain why the pod is unschedulable.

	// 3: UnschedulableAndUnresolvable
	// UnschedulableAndUnresolvable is used when a plugin finds a pod unschedulable and
	// preemption would not change anything. Plugins should return Unschedulable if it is possible
	// that the pod can get scheduled with preemption.
	// The accompanying status message should explain why the pod is unschedulable.
	FilterNode(pod *v1.Pod) (int, string, error)
	
	//Allocate action in predicate
	Allocate(kubeClient kubernetes.Interface, pod *v1.Pod) error
	//Release action in predicate
	Release(kubeClient kubernetes.Interface, pod *v1.Pod) error

	//used for debug and monitor
	GetStatus() string
}
```

前两个方法供 node_info 更新集群状态。接下来的四个方法由 predicate 调用，在这里完成实际分配和释放。最后一个方法用于监控和调试。

### 抽取独立的 gpushare 包，使用 Devices 接口重新实现相关方法

分两步进行。先新建 pkg/scheduler/api/devices/nvidia/gpushare 包并实现 Devices 方法，再将 scheduler.api 和 predicate 插件中与 gpushare 相关的逻辑移入该包。该包包含 device.go（实现 SharedDevicePool 接口）、share.go（为 device.go 提供私有方法）以及 type.go（存放常量和类型定义）。

方法与文件的对应关系如下表。

| 原文件 | 新包中的对应文件 |
| ------------- | ------------- |
| pkg/scheduler/api/node_info.go | pkg/scheduler/api/devices/nvidia/gpushare/device_info.go, pkg/scheduler/api/devices/nvidia/gpushare/share.go |
| pkg/scheduler/api/device_info.go | pkg/scheduler/api/devices/nvidia/gpushare/device_info.go, pkg/scheduler/api/devices/nvidia/gpushare/share.go |
| pkg/scheduler/api/pod_info.go | pkg/scheduler/api/devices/nvidia/gpushare/share.go |
| pkg/scheduler/plugins/predicates/predicates.go | pkg/scheduler/api/devices/nvidia/gpushare/device_info.go |
| pkg/scheduler/plugins/predicates/gpu.go | pkg/scheduler/api/devices/nvidia/gpushare/share.go |

## 如何新增设备共享策略

### 1. 在 /pkg/scheduler/api/devices/设备名/策略名 下创建包

例如，实现 NPU 共享策略时，建议在 /pkg/scheduler/api/device/ascend/npushare 中创建包。

在 /pkg/scheduler/api/devices/设备名/策略名/type.go 中定义设备名。

```
const (
    DeviceName = "xxx"
)
```

### 2. 在 /pkg/scheduler/api/shared_device_pool.go 中注册设备

按如下方式在 shared_device_pool.go 中注册设备名。

```
var RegisteredDevices = []string{
	gpushare.DeviceName,
	vgpu.DeviceName,
	"your new package name".DeviceName,  // add your device name here
}
```

### 3. 在新包中实现 shared_device_pool 接口的方法

为避免循环导入，不能在这里引用 scheduler.api 的结构体或方法。若*确实需要*其中的某项数据，应修改 SharedDevicePool 接口，通过接口传递。
下表列出 SharedDevicePool 接口定义的方法及其作用。

| 接口 | 调用方文件 | 作用 |
| ------------- | ------------ | ------------- |
| AddResource(pod *v1.Pod) | pkg/scheduler/api/node_info.go | 将该 Pod 及其资源加入调度器缓存 |
| SubResource(pod *v1.Pod) | pkg/scheduler/api/node_info.go | 从调度器缓存中删除该 Pod 并扣减其资源 |
| HasDeviceRequest(pod *v1.Pod) bool | pkg/scheduler/plugins/predicates/predicate.go | 检查 Pod 是否请求使用该设备的一部分 |
| FilterNode(pod *v1.Pod)| pkg/scheduler/plugins/predicates/predicate.go | 检查当前节点能否满足该 Pod 的设备份额请求 |
| Allocate(kubeClient kubernetes.Interface, pod *v1.Pod) error | pkg/scheduler/plugins/predicates/predicate.go | 从当前节点向 Pod 分配相应的设备份额 |
| Release(kubeClient kubernetes.Interface, pod *v1.Pod) error | pkg/scheduler/plugins/predicates/predicate.go | 释放分配给该 Pod 的设备份额 |
| GetStatus() string | 无 | 用于调试和监控 | 

### 4. 在 /pkg/scheduler/api/node_info.go 中增加初始化代码

这是修改 scheduler.api 的*唯一*位置。需要在初始化节点结构体时注册策略。

```

// setNodeOthersResource initialize sharable devices
func (ni *NodeInfo) setNodeOthersResource(node *v1.Node) {
    ni.Others[gpushare.DeviceName] = gpushare.NewGPUDevices(ni.Name, node)
    ni.Others[vgpu.DeviceName] = vgpu.NewGPUDevices(ni.Name, node)
    ni.Others["your new package name".DeviceName] = your device sharing package initialization method // add your device sharing package initialization method here
}

```

### 5. 在 /pkg/scheduler/plugins/predicate/predicates.go 中检查策略是否启用

这是修改 predicates.go 的*唯一*位置。调度器在这里检查调度配置是否启用了该策略。

predicates.go 示例

```
...
// Checks whether predicate.GPUSharingEnable is provided or not, if given, modifies the value in predicateEnable struct.
args.GetBool(&gpushare.GpuSharingEnable, GPUSharingPredicate)
args.GetBool(&gpushare.GpuNumberEnable, GPUNumberPredicate)
args.GetBool(&vgpu.VGPUEnable, VGPUEnable)
args.GetBool("your policy enable variable","your policy enable parameter")
...
```
