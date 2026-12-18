# 自定义插件

## 背景

目前官方提供了 `binpack`、`drf`、`gang` 等插件，但部分用户希望自行实现
插件。支持动态加载插件可以让调度器更灵活地适配
不同业务场景。

## 如何构建插件

### 1. 构建支持加载插件的调度器

#### A. `alpine`

如果使用 `alpine` 作为 Docker 基础镜像，应使用 `musl-gcc` 构建调度器。

```bash
# install musl
wget http://musl.libc.org/releases/musl-1.2.1.tar.gz
tar -xf musl-1.2.1.tar.gz && cd musl-1.2.1
./configure
make && sudo make install

# build scheduler
make images CC=/usr/local/musl/bin/musl-gcc SUPPORT_PLUGINS=yes
```

如果使用 `ubuntu` 作为 Docker 基础镜像

```bash
make images SUPPORT_PLUGINS=yes
```

### 2. 编写代码

```go
// magic.go

package main // note!!! package must be named main

import (
	"volcano.sh/volcano/pkg/scheduler/framework"
)

const PluginName = "magic"

type magicPlugin struct {}

func (mp *magicPlugin) Name() string {
    return PluginName
}

func New(arguments framework.Arguments) framework.Plugin {  // `New` is PluginBuilder
	return &magicPlugin{}
}

func (mp *magicPlugin) OnSessionOpen(ssn *framework.Session) {}

func (mp *magicPlugin) OnSessionClose(ssn *framework.Session) {}
```

### 3. 将插件编译为 .so 文件

#### A. 使用 musl-libc 构建插件

默认的 `vc-scheduler` 基础镜像是 `alpine`，其中只包含 `musl-libc`，因此应使用 `musl-gcc`
构建插件。

```bash
docker run -v `pwd`:/work golang:1.14-alpine sh -c "cd /work && apk add musl-dev gcc && go build -buildmode=plugin magic.go"
```

也可在本地构建插件。

```bash
# install musl
wget http://musl.libc.org/releases/musl-1.2.1.tar.gz
tar -xf musl-1.2.1.tar.gz && cd musl-1.2.1
./configure
make && sudo make install

# build plugin
CC=/usr/local/musl/bin/musl-gcc CGO_ENABLED=1 go build -o plugins/magic.so -buildmode=plugin magic.go
```

#### B. 使用 gnu-libc 构建插件

若使用 `ubuntu` 作为基础镜像，可以用 `gnu-libc` 构建插件。由于多数 Linux 系统自带 `gnu-libc`，
可以直接在本地构建插件。

```bash
# default CC is gcc
CGO_ENABLED=1 go build -o plugins/magic.so -buildmode=plugin magic.go
```

### 4. 将插件加入容器

可以自行构建 Docker 镜像，

```dockerfile
#Dockerfile
FROM volcanosh/vc-scheduler:latest

COPY plugins plugins
```

```
docker build -t volcanosh/vc-scheduler:magic-plugins .
```



也可以通过 `pvc` 挂载这些插件。

### 4. 配置 Deployment
```yaml
...
    containers:
    - name: volcano-scheduler
      image: volcanosh/vc-scheduler:magic-plugins
      args:
       - --logtostderr
       - --scheduler-conf=/volcano.scheduler/volcano-scheduler.conf
       - --enable-healthz=true
       - --enable-metrics=true
       - -v=3
       - --plugins-dir=plugins  # specify plugins dir path
       - 2>&1
```

### 5. 更新 volcano-scheduler-configmap

将自定义插件名加入 ConfigMap。

```
kubectl edit cm volcano-scheduler-configmap -n volcano-system
```



```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: volcano-scheduler-configmap
  namespace: volcano-system
data:
  volcano-scheduler.conf: |
    actions: "enqueue, allocate, backfill"
    tiers:
    - plugins:
      - name: priority
      - name: gang
      - name: conformance
      - name: magic       # activate your custom plugin
    - plugins:
      - name: drf
      - name: predicates
      - name: proportion
      - name: nodeorder
      - name: binpack
```

## 注意事项

1. 修改 Volcano 源码后，应重新构建插件。
2. 插件的包名必须为 **main**。
