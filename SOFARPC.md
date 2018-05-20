SOFATracer 集成在 SOFARPC 后输出链路数据的格式，默认为 `json` 数据格式，具体的字段含义解释如下：

## RPC 客户端 摘要日志（ rpc-client-digest.log）

* 日志打印时间
* TraceId
* SpanId
* Span 类型
* 当前 appName
* 服务接口信息
* 方法名
* 当前线程名
* 返回码
* 透传的 baggage 数据 (kv 格式)

样例：

```
{"timestamp":"2018-05-18 07:02:18.854","tracerId":"0a419e541526598138854103056868","spanId":"0","span.kind":"client","local.app":"client","service":"app.service:2.0","method":"method","current.thread.name":"main","result.code":"00","baggage":""}
```


## RPC  服务端 摘要日志（ rpc-server-digest.log）

* 日志打印时间
* TraceId
* SpanId
* Span 类型
* 当前 appName
* 服务接口信息
* 方法名
* 当前线程名
* 返回码
* 透传的 baggage 数据 (kv 格式)

样例：

```
{"timestamp":"2018-05-18 07:02:18.854","tracerId":"0a419e541526598138854103056868","spanId":"0","span.kind":"client","local.app":"client","service":"app.service:2.0","method":"method","current.thread.name":"main","result.code":"00","baggage":""}
```


## RPC 客户端 统计日志（ rpc-client-stat.log）

* 日志打印时间
* 日志关键key
* 方法信息
* 客户端 appName
* 服务接口信息
* 调用次数
* 总耗时
* 调用结果

样例：

```
{"time":"2018-05-18 07:02:19.717","stat.key":{"method":"method","local.app":"client","service":"app.service:1.0"},"count":10,"total.cost.milliseconds":17,"success":"Y"}
```



## RPC  服务端 统计日志（ rpc-server-stat.log）

* 日志打印时间
* 日志关键key
* 方法信息
* 客户端 appName
* 服务接口信息
* 调用次数
* 总耗时
* 调用结果

样例：

```
{"time":"2018-05-18 07:02:19.717","stat.key":{"method":"method","local.app":"client","service":"app.service:1.0"},"count":10,"total.cost.milliseconds":17,"success":"Y"}
```
