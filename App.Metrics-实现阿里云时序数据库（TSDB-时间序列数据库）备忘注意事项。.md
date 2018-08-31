> 阿里云时序数据库完全兼容 `OpenTSDB` 的协议，而且 `Grafana` 对 `OpenTSDB` 支持。

# 概念

## `OpenTSDB` 数据模型

- metric：时序数据指标的名称，例如sys.cpu.user，stock.quote等。
- timestamp：秒级或毫秒级的Unix时间戳，代表该时间点的具体时间。
- tags：一个或多个标签，也就是描述主体的不同的维度。Tag由TagKey和TagValue组成，TagKey就是维度，TagValue就是该维度的值。
- value：该指标的值，目前只支持数值类型的值（阿里云TSDB还支持浮点、字符串）

# [`App.Mertics`][1] 实现注意事项

> [`App.Mertics`][1]借鉴并引用了[`App.Mertics`][1]对[`InfluxDB`][2]实现的原理，并在其上进行实现扩充。

## 主要类所负责的工作

### `Moon.Formatters.AliTSDB` 项目

> 主要对预聚合数据进行封装预处理

- `LineProtocolSyntax`：数据处理的一些方法
- `LineProtocolPoints`：封装数据的方法
- `LineProtocolPoint`：封装具体实现的方法
- `MetricSnapshotAliTSDBLineProtocolWriter`：待处理数据写入

### `Moon.Reporting.AliTSDB` 项目

- `DefaultLineProtocolClient`：具体写入数据库的类





[1]:https://github.com/AppMetrics/AppMetrics   "App.Mertics"
[2]:https://github.com/AppMetrics/InfluxDB     "InfluxDB"