# Volcano CPU 精细化调控

@ProgramerGu，2020 年 9 月 15 日

# 设计动机
在 Kubernetes 调度基础上，为多种规格的 Pod 提供无需人工干预的精细化 CPU 绑核调度，满足用户对高性能实例和 CPU 绑核的需求，目标是在 1 分钟内上线 500 台虚拟机。在此基础上尽量均衡集群负载，提高 CPU 和内存资源利用率，并向社区提供精细化 CPU 绑核调度能力。
# 功能详解
## 数据结构
节点
```
apiVersion: v1
kind: Node
metadata:
  name:
  annotations:
    "cpu-map":'{"socket1": ["1", "2"],"socket2": ["11", "12"]}'
  labels:
status:
  allocatable:
    cpu: "40"
    memory: 171301360Ki
  capacity:
    cpu: "48"
    memory: 196569584Ki
    ...
```
Pod
```
apiVersion: v1
kind: Pod
metadata:
  annotations:
    cpu-set: one-socket
	"cpu-map":'{"socket1": ["1"],"socket2": ["11"]}'
	//"cpu-map":'{"socket1": ["1","2"]}'
  labels:
  name:
  namespace:
spec:
    resources:
      limits:
      requests:
        cpu: "2"
```
##  调度器扩展器（scheduler-extender）
- 声明实现调度器扩展接口
	- 建立节点缓存，构建 CPU 映射表
	- managedResources 检查 Pod 注解是否声明了 CPU 集合。
- 实现过滤接口 Filter
	- 依次串行调用，将本次过滤结果传给下一个扩展器。
	- 远程过滤接口返回结果。
- 优先级接口（初期可以暂不考虑）
	- 并行统计优先级
	- 合并优先级结果
	- 调用优先级接口并返回结果
- 绑定阶段
	- 更新 Pod，将选中的 CPU 设备写入 Pod 注解，例如 "CPU map" 对应的值为 '{"Socket1": ["1", "2"]}'。 
	- 调用 bind 函数并写入 suggesthost。
##  CPU 集合（cpuset）
- 插件根据 Pod 注解中的 CPU 设备映射为 Pod 绑核。
- KubeVirt 根据 Pod 注解中的 CPU 设备映射绑核。
