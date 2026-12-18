# NVIDIA GPU MPS 与 MIG 动态切分插件

## 特别致谢

感谢 @sailorvii 的帮助，这项功能得以实现。

## 简介

NVIDIA GPU 内置的共享方式包括时间片、MPS 和 MIG。时间片共享会产生上下文切换开销，因此选择 MPS 和 MIG。MIG 支持多种实例规格，用户可以按规格申请 MIG 设备。但现有实现需要在用户提交需求之前预先划定固定规格，限制了 MIG 的使用。我们希望开发自动切分插件，在用户提出需求时再创建实例。
调度策略将支持节点级装箱（binpack）和分散（spread）。参照 binpack 插件，同时考虑 CPU、内存、GPU 显存以及其他用户自定义资源。
Volcano 从 v1.9 起已为 NVIDIA 设备提供 [vGPU 功能](https://github.com/Project-HAMi/volcano-vgpu-device-plugin)。其实现基于 [hami-core](https://github.com/Project-HAMi/HAMi-core)，这个库通过拦截 CUDA 调用实现 GPU 动态共享，兼顾服务质量和资源隔离。鉴于 MIG 也广泛使用，希望在 volcano-vgpu 中同时支持 MIG 和 hami-core，为动态 MIG 与 hami-core 提供统一 API。

## 设计目标

- 联合调度 CPU、内存和 GPU。
- 使用 HAMi-core 与 MIG 动态切分 GPU。
- 根据 GPU 显存、CPU 和内存使用情况，支持节点级装箱与分散调度。
- 为不同虚拟化技术提供统一的 vGPU 资源池。
- 任务可以选择使用 MIG、HAMi-core 或同时使用两者。

### 配置映射
- volcano-device-configMap
该 ConfigMap 定义插件配置，包括 resourceName、MIG 切分布局以及节点级配置。

```yaml
apiVersion: v1
data:
  volcano-device-share.conf: |
    nvidia:
      resourceCountName: volcano.sh/vgpu-number
      resourceMemoryName: volcano.sh/vgpu-memory
      resourceCoreName: volcano.sh/vgpu-cores
      knownMigGeometries:
      - models: [ "A30" ]
        allowedGeometries:
          - group: group1 
            geometries: 
            - name: 1g.6gb
              memory: 6144
              count: 4
          - group: group2
            geometries:
            - name: 2g.12gb
              memory: 12288
              count: 2
          - group: group3
            geometries:
            - name: 4g.24gb
              memory: 24576
              count: 1
      - models: [ "A100-SXM4-40GB", "A100-40GB-PCIe", "A100-PCIE-40GB", "A100-SXM4-40GB" ]
        allowedGeometries:
          - group: group1
            geometries:
            - name: 1g.5gb
              memory: 5120
              count: 7
          - group: group2
            geometries:
            - name: 2g.10gb
              memory: 10240
              count: 3
            - name: 1g.5gb
              memory: 5120
              count: 1
          - group: group3
            geometries:
            - name: 3g.20gb
              memory: 20480
              count: 2
          - group: group4
            geometries:
            - name: 7g.40gb
              memory: 40960
              count: 1
      - models: [ "A100-SXM4-80GB", "A100-80GB-PCIe", "A100-PCIE-80GB"]
        allowedGeometries:
          - group: group1
            geometries:
            - name: 1g.10gb
              memory: 10240
              count: 7
          - group: group2
            geometries:
            - name: 2g.20gb
              memory: 20480
              count: 3
            - name: 1g.10gb
              memory: 10240
              count: 1
          - group: group3
            geometries:
            - name: 3g.40gb
              memory: 40960
              count: 2
          - group: group4
            geometries:
            - name: 7g.79gb
              memory: 80896
              count: 1
```

## 架构

<img src="./images/volcano-dynamic-mig-structure.png" width = "400" /> 

## 示例

动态 MIG 兼容 volcano-vgpu 任务，示例如下。 
只需设置 `volcano.sh/vgpu-number` 和 `volcano.sh/vgpu-memory`。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod1
spec:
  containers:
    - name: ubuntu-container1
      image: ubuntu:20.04
      command: ["bash", "-c", "sleep 86400"]
      resources:
        limits:
          volcano.sh/vgpu-number: 2 # requesting 2 vGPUs
          volcano.sh/vgpu-memory: 8000 # Each vGPU contains 8000m device memory （Optional,Integer
```

任务还可限定仅使用 `mig` 或 `hami-core`，方法是将 `annotations.volcano.sh/vgpu-mode` 设为对应值，如下例所示。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod1
  annotations:
    volcano.sh/vgpu-mode: "mig"
spec:
  containers:
    - name: ubuntu-container1
      image: ubuntu:20.04
      command: ["bash", "-c", "sleep 86400"]
      resources:
        limits:
          volcano.sh/vgpu-number: 2 # requesting 2 vGPUs
          volcano.sh/vgpu-memory: 8000 # Each vGPU contains 8000m device memory （Optional,Integer）
```

## 处理流程

使用动态 MIG 的 vGPU 任务按以下流程执行。

<img src="./images/volcano-dynamic-mig-procedure.png" width = "800" /> 

提交任务后，deviceshare 插件将遍历 ConfigMap `volcano-device-share` 中定义的模板，选取第一个可用且满足要求的模板。可以修改该 ConfigMap 并重启 vc-scheduler 来自定义模板。

假设集群有一台 A100-PCIE-40GB GPU 尚未使用的节点。提交上例中的 Pod（请求两份各 8 GB 的 GPU 资源）后，将按以下流程执行。

<img src="./images/dynamic-mig-example.png" width = "400" />

图中粗线表示本例实际经过的路径。

如图所示，处理完毕后将对这张 GPU 应用名为 'group2' 的切分布局，定义如下。

```yaml
group2:
  2g.10gb : 3
  1g.5gb : 1
```

总共切出 4 个 MIG 实例。vc-scheduler 将 2 个 '2g.10gb' 实例分配给任务，并将剩下的 1 个 '2g.10gb' 和 1 个 '1g.5gb' 放入空闲 MIG 实例池，留待后续使用。

最后使用两个 2g.10gb 实例启动容器。

