# 资源比较

## 设计动机
回顾 proportion 插件和 preempt 动作的缺陷报告时，我发现多数问题的根源
都与现有资源比较函数 `Less`、`LessEqual` 和 `LessEqualStrict` 有关。深入分析后，
我进一步梳理了各个使用场景以及这些场景与现有函数不匹配的地方。问题
主要集中在以下方面。
* 对缺失维度考虑不足。比较两个资源列表时，如果二者的资源维度
  不完全相同，缺失维度的默认值可能应为**零**或**无穷大**。例如，
  `L = {cpu:1c, memory:1G}`，`R = {cpu:2c, memory:2G, gpu:2}`。显然，`L` 缺少 `gpu` 维度。当缺失维度的默认值
  为 `zero` 时，相当于 `L = {cpu:1c, memory:1G, gpu:0}`。这时可以说 `L < R`，因为
  `L` 的每一维都小于 `R` 的相应维度。但默认值为 `infinity` 时，`L` 可视为 `{cpu:1c,
  memory:1G, gpu:max}`。这时很难说 `L < R`，因为 `gpu` 在 `L` 中的值大于 `R` 中的值。但仍可认为 `L`
  在部分维度上小于 `R`。现有比较函数都将缺失维度的默认值
  设为 `zero`。
* 资源比较函数覆盖不全。现有函数无法覆盖所有场景，
  容易让后续开发者误用。例如，判断节点空闲资源能否满足
  任务请求时，需要的语义是**只要有一个维度的资源量不足，节点就不能满足
  该任务的请求**。因此应写成 `if node.idle.LessPartly(task.request) {break}`。

为修复这些问题并方便后续开发者理解，我整理了各类资源比较场景，
并在下文给出完善已有函数的方案。

## 推荐函数
| 名称 | 说明 | 示例 | 原函数 | 使用该函数的插件或动作 | 等价变换 |
| :----:| :----: | :----: | :----: | :----: | :----: |
| l.Less(r *api.Resource, defaultValue string) | `l` 的所有维度均小于 `r` 的对应维度 | L{cpu:1c, memory:2G} < R{cpu:2c, memory:4G} | Less(rr *Resource) | proportion | * |
| l.LessEqual(r *api.Resource, defaultValue string) | `l` 的所有维度均小于或等于 `r` 的对应维度 | L{cpu:1c, memory:2G} <= R{cpu:1c, memory:4G} | LessEqual(rr *Resource)/LessEqualStrict(rr *Resource) | allocate/preempt/reclaim/overcommit/proportion/reservation/topology | * |
| l.LessPartly(r *api.Resource, defaultValue string) | `l` 至少有一个维度小于 `r` 的对应维度 | L{cpu:4c, memory:2G} < \| R{cpu:2c, memory:4G} | * | topology | * |
| l.LessEqualPartly(r *api.Resource, defaultValue string) | `l` 至少有一个维度小于或等于 `r` 的对应维度 | L{cpu:4c, memory:2G} <= \| R{cpu:2c, memory:2G} | * | * | * |
| l.Equal(r *api.Resource, defaultValue string) | `l` 的所有维度均等于 `r` 的对应维度，且 `r` 的所有维度也均等于 `l` 的对应维度 | L{cpu:1c, memory:2G} = R{cpu:1c, memory:2G} | * | * | * |
| l.Greater(r *api.Resource, defaultValue string) | `l` 的所有维度均大于 `r` 的对应维度 | L{cpu:2c, memory:4G} > R{cpu:1c, memory:2G} | * | * | !l.LessEqualPartly(r *api.Resource, defaultValue string) |
| l.GreaterEqual(r *api.Resource, defaultValue string) | `l` 的所有维度均大于或等于 `r` 的对应维度 | L{cpu:2c, memory:4G} >= R{cpu:2c, memory:2G} | * | * | !l.LessPartly(r *api.Resource, defaultValue string) |
| l.GreaterPartly(r *api.Resource, defaultValue string) | `l` 至少有一个维度大于 `r` 的对应维度 | L{cpu:4c, memory:2G} > \| R{cpu:2c, memory:4G} | * | * | !l.LessEqual(r *api.Resource, defaultValue string) |
| l.GreaterEqualPartly(r *api.Resource, defaultValue string) | `l` 至少有一个维度大于或等于 `r` 的对应维度 | L{cpu:2c, memory:2G} >= \| R{cpu:2c, memory:4G} | * | * | !l.Less(r *api.Resource, defaultValue string) |

## 补充说明
* ` <| `、` <=| `、` >| `、` >=| ` 是本文自定义的数学符号。
* 部分函数的适用场景有所重叠，但在具体应用中分别使用仍有意义。
* 有些函数目前还没有插件使用，建议预先定义，方便后续使用。
* 参数 `defaultValue` 指定 L 或 R 中缺失维度采用的值，只能取 `zero` 或 `infinity`。

## 示例
* L = {cpu: 1c, memory:1G}, R = {cpu: 2c, memory:2G, gpu:2}

|  | L | R |
| :----: | :----: | :----: |
| defaultValue = zero | {cpu: 1c, memory:1G, gpu:0} | {cpu: 2c, memory:2G, gpu:2} |
| defaultValue = infinity | {cpu: 1c, memory:1G, gpu:max} | {cpu: 2c, memory:2G, gpu:2} |

|  | Less | LessEqual | LessPartly | LessEqualPartly | 
| :----: | :----: | :----: | :----: | :----: |
| defaultValue = zero | true | true | true | true |
| defaultValue = infinity | false | false | true | true |

* L = {cpu: 1c, memory:1G, gpu: 1}, R = {cpu: 2c, memory:2G}

|  | L | R |
| :----: | :----: | :----: |
| defaultValue = zero | {cpu: 1c, memory:1G, gpu:1} | {cpu: 2c, memory:2G, gpu:0} |
| defaultValue = infinity | {cpu: 1c, memory:1G, gpu:1} | {cpu: 2c, memory:2G, gpu:max} |

|  | Less | LessEqual | LessPartly | LessEqualPartly | 
| :----: | :----: | :----: | :----: | :----: |
| defaultValue = zero | false | false | true | true |
| defaultValue = infinity | true | true | true | true |

* L = {cpu: 1c, memory:1G}, R = {gpu: 2}

|  | L | R |
| :----: | :----: | :----: |
| defaultValue = zero | {cpu: 1c, memory:1G, gpu:0} | {cpu: 0c, memory:0G, gpu:2} |
| defaultValue = infinity | {cpu: 1c, memory:1G, gpu:max} | {cpu: max c, memory: max G, gpu:2} |

|  | Less | LessEqual | LessPartly | LessEqualPartly | 
| :----: | :----: | :----: | :----: | :----: |
| defaultValue = zero | false | false | true | true |
| defaultValue = infinity | false | false | true | true |
