# easycall 协议说明

### easycall 字节约定

* c 一个字节
* w 两个字节
* dw 四个字节
* ddw 八个字节
* s 为buffer
* 字节顺序为网络序

### easycall 具体协议如下

#### cStx+cFormat+dwHeadLen+dwBodyLen+sHeadData+sBodyData+cEtx

* cStx magic number 固定为0x2，为包的起始位置
* cFormat 为head 跟 body 序列化格式 0 为msgpack 1为json,这里可以扩展为其他序列化格式，比如protobuf
* dwHeadLen head buffer 长度,内容为相应序列化格式对应的buffer,最大长度64K
* dwBodyLen body buffer 长度,内容为相应序列化格式对应的buffer,最大长度2M
* sHeadData head 序列化后的buffer
* sBodyData body 序列化后的buffer
* cEtx magic number 固定为0x3，为包的结束位置

### head 字段说明
##### 字段名 类型 说明
* Service string 服务名，调用端必须字段，服务端可选
* Method string 方法名，调用端必须字段，服务端可选
* RouteKey string 路由key，负载均衡用,当采用hash算法时用到，可选字段
* RequestIp string 请求ip，内网请求为请求机器ip,外网请求为外网ip,可选字段
* TraceId string 请求跟踪id,全局唯一，可选字段
* Seq uint64 异步调用时,用于找到会话id，服务端需要原样返回请求头里面这个字段，调用端是可选字段
* Ret int 错误码 服务端必填字段，0 为正常返回，非0,请求出错，设置的错误码，调用端不用填
* Msg string 错误信息  一般服务端出错需要填充这个字段，调用端不用填充，ret 非0时需要设置Msg，可选字段
* Uid uint64 用户id 可选字段
* Token string 用户登录token 可选字段
```
头部字段可以随意添加，建议请求的一些公用字段放到头部，比如登录验证的 Uid,Token
```
