<a id="vcctl-command-line-enhancement"></a>

# `vcctl` 命令行增强

@jiangkaihua，2019 年 12 月 16 日

[@googs1025](https://github.com/googs1025)，2024 年 7 月 14 日

<a id="catalog"></a>

## 目录
- [`vcctl` 命令行增强](#vcctl-command-line-enhancement)
  - [目录](#catalog)
  - [`vcctl` 的功能](#functions-of-vcctl)
    - [命令 `vcctl job`](#command-vcctl-job)
    - [命令 `vcctl queue`](#command-vcctl-queue)
    - [命令 `vcctl jobflow`](#command-vcctl-jobflow)
    - [命令 `vcctl jobtemplate`](#command-vcctl-jobtemplate)
    - [命令 `vcctl pod`](#command-vcctl-pod)
  - [`vcctl` 与 Slurm 命令行对比](#vcctl-vs-slurm-command-line)
  - [Volcano 命令行的新格式](#new-format-of-volcano-command-line)
    - [普通用户](#for-common-user)
      - [使用 `vsub` 通过文件提交作业](#vsub-submit-via-file)
    - [管理员](#for-administrator)
  - [参考资料](#reference)

<a id="functions-of-vcctl"></a>

## `vcctl` 的功能
`vcctl` 是 [Volcano](https://github.com/volcano-sh/volcano) 的命令行工具。主要功能如下。

<a id="command-vcctl-job"></a>

### 命令 `vcctl job`
| 命令格式 | 用法 |
| - | - |
| `vcctl job delete -N <job_name> -n <namespace>` | 删除作业 |
| `vcctl job list -S <scheduler> -n <namespace> -q <queue_name>` | 列出作业信息 |
| `vcctl job resume -N <job_name> -n <namespace>` | 恢复作业 |
| `vcctl job run -f <yaml_file> -i <image> -L <resource_limit> -m <min_available> -N <job_name> -n <namespace> -r <replicas> -R <resource_requeset> -S <scheduler>` | 根据命令行参数运行作业 |
| `vcctl job suspend -N <job_name> -n <namespace>` | 暂停作业 |
| `vcctl job view -N <job_name> -n <namespace>` | 显示作业信息 |

<a id="command-vcctl-queue"></a>

### 命令 `vcctl queue`
| 命令格式 | 用法 |
| - | - |
| `vcctl queue create -n <queue_name> -w <weight>` | 创建队列 |
| `vcctl queue delete -n <queue_name>` | 删除队列 |
| `vcctl queue get -n <queue_name>` | 查询队列 |
| `vcctl queue list ` | 列出所有队列 |
| `vcctl queue operate -a <open/close/update> -n <queue_name> -w <weight>` | 操作队列 |

<a id="command-vcctl-jobflow"></a>

### 命令 `vcctl jobflow`
| 命令格式 | 用法 |
| - | - |
| `vcctl jobflow create -f <jobflow yaml file>` | 通过 YAML 文件创建 JobFlow |
| `vcctl jobflow delete -f <jobflow yaml file>` | 通过 YAML 文件删除 JobFlow |
| `vcctl jobflow get -N <jobflow_name> -n <namespace>` | 查询 JobFlow |
| `vcctl jobflow list ` | 列出所有 JobFlow |
| `vcctl jobflow describe -N <jobflow_name> -n <namespace>` | 查看 JobFlow 详情 |

<a id="command-vcctl-jobtemplate"></a>

### 命令 `vcctl jobtemplate`
| 命令格式 | 用法 |
| - | - |
| `vcctl jobtemplate create -f <jobtemplate yaml file>` | 通过 YAML 文件创建 JobTemplate |
| `vcctl jobtemplate delete -f <jobtemplate yaml file>` | 通过 YAML 文件删除 JobTemplate |
| `vcctl jobtemplate get -N <jobtemplate_name> -n <namespace>` | 查询 JobTemplate |
| `vcctl jobtemplate list ` | 列出所有 JobTemplate |
| `vcctl jobtemplate describe -N <jobtemplate_name> -n <namespace>` | 查看 JobTemplate 详情 |

<a id="command-vcctl-pod"></a>

### 命令 `vcctl pod`
| 命令格式 | 用法 |
| - | - |
| `vcctl pod list -q=<queue_name> -j=<vcjob_name>` | 列出指定队列中指定作业的全部 Pod |


<a id="vcctl-vs-slurm-command-line"></a>

## `vcctl` 与 Slurm 命令行对比
下表列出功能相近的 Slurm 命令。

| `vcctl` 功能 | 对应的 Slurm 命令行 |
| - | - |
| `vcctl job run -f <yaml_file>` | `sbatch <job_file>` |
| `vcctl job run -N <job_name>` | `srun -J <job_name> ` |
| `vcctl job delete -N <job_name> -n <namespace>` | `scancel <job_id> / -n <job_name> -u <user>` |
| `vcctl job suspend -N <job_name> -n <namespace>` | `scontrol suspend <job_id>` |
| `vcctl job resume -N <job_name> -n <namespace>` | `scontrol resume <job_id>` |
| `vcctl job view -N <job_name> -n <namespace>` | `scontrol show job <job_id>` |
| `vcctl job list --all-namespaces` | `scontrol show job` |
| `vcctl job list -n <namespace>` | `squeue -u <user>` |
| `vcctl queue create -n <queue_name> -w <weight>` | `scontrol create PartitionName=<partition_name>` |
| `vcctl queue delete -n <queue_name>` | `scontrol delete PartitionName=<partition_name>` |
| `vcctl queue get -n <queue_name>` | `squeue -p <partition_name> & scontrol show partition <partition_name>` |
| `vcctl queue list ` | `squeue -a & scontrol show partition` |
| `vcctl queue operate -a <open/close/update> -n <queue_name> -w <weight>` | 无对应命令 |

<a id="new-format-of-volcano-command-line"></a>

## Volcano 命令行的新格式
<a id="for-common-user"></a>

### 普通用户
| 旧格式 | 新格式 |
| - | - |
| `vcctl job run -N <job_name>` | `vsub -j/--job-name <job_file>` |
| `vcctl job delete -N <job_name> -n <namespace>` | `vcancel -n <job_name> -N <namespace>` |
| `vcctl job suspend -N <job_name> -n <namespace>` | `vsuspend -n <job_name> -N <namespace>` |
| `vcctl job resume -N <job_name> -n <namespace>` | `vresume -n <job_name> -N <namespace>` |
| `vcctl job view -N <job_name> -n <namespace>` | `vjobs -n <job_name> -N <namespace>` |
| `vcctl job list -S <scheduler> -n <namespace>` | `vjobs -S <scheduler> -N <namespace>` |
| `vcctl queue get -n <queue_name>` | `vqueues -n <queue_name>` |
| `vcctl queue list ` | `vqueues` |

<a id="vsub-submit-via-file"></a>

#### 使用 `vsub` 通过文件提交作业
命令 `vsub` 也可以通过 `.sh` 文件提交批处理作业，例如下列命令。
```shell
[user@host]$ vsub test.sh
Submitted batch job test
```
作业文件 test.sh 的格式如下。
```shell
#!/bin/bash`

#VSUB jobName test
#VSUB namespace volcano-system
#VSUB queue default
#VSUB schedulerName volcano
#VSUB image busybox
#VSUB replicas 10
#VSUB minAvailable 4
...

echo test.sh start on $(date)
sleep 100
echo test.sh end on $(date)
```


<a id="for-administrator"></a>

### 管理员
| 旧格式 | 新格式 |
| - | - |
| `vcctl queue create -n <queue_name> -w <weight>` | `vadmin qcreate -n <queue_name> -w <weight>` |
| `vcctl queue delete -n <queue_name>`| `vadmin qcancel -n <queue_name>` |
| `vcctl queue operate -a open -n <queue_name>`| `vadmin qopen -n <queue_name>` |
| `vcctl queue operate -a close -n <queue_name>`| `vadmin qclose -n <queue_name>` |
| `vcctl queue operate -a update -n <queue_name> -w <weight>`| `vadmin qupdate -n <queue_name> -w <weight>` |


operate -a <open/close/update> -n <queue_name> -w <weight>
<a id="reference"></a>

## 参考资料
- [Slurm 文档](https://slurm.schedmd.com/)
- [IBM Platform LSF 命令参考](https://www.ibm.com/support/knowledgecenter/en/SSETD4_9.1.2/lsf_kc_cmd_ref.html)
- [Slurm作业调度系统使用指南](http://hmli.ustc.edu.cn/doc/userguide/slurm-userguide.pdf)
- [SLURM使用基础教程](https://www.hpccube.com/wiki/index.php/SLURM%E4%BD%BF%E7%94%A8%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B)
- [北京大学国际数学中心微型工作站-SLURM 使用参考](http://bicmr.pku.edu.cn/~wenzw/pages/index.html)
