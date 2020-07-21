## 网关特性
* 网关实现微服务请求分发，统一接入，负载均衡，协议转换，熔断，频率限制，鉴权，性能监控等
* 网关高性能每秒QPS达到50000以上
* 网关提供http 协议可以供其他语言调用

## Gateway 网关支持的协议
* 1.easycall 原生协议,gateway 负责把请求转发到相应的服务
* 2.http 协议，通过调用路径 http://网关ip:port/service/method,post请求的body json 数据
* 3.http 协议，提取http 头部字段,填充到easycall head 头部，post请求的body json 数据

## 第二种方法请求例子
```
curl http://127.0.0.1:8080/profile/GetProfile -d'{"name":"starjiang"}'
请求profile 微服务的GetProfile方法，请求body 为{"name":"starjiang"}
返回：
{"email":"starjiang@gmail.com","name":"starjiang"}
```

## 第三种方法例子
```
curl --location --request POST 'http://127.0.0.1:8080' \
--header 'X-Easycall-Service: profile' \
--header 'X-Easycall-Method: GetProfile' \
--header 'X-Easycall-Token: xxxxxxxxxxxxxxxxxxxxxxxx' \
--header 'X-Easycall-Uid: 100000' \
--header 'Content-Type: application/json' \
--data-raw '[{"name":"jiangyouxing"}]'
```
## http 头字段具体说明：
* X-Easycall-Service 服务名头部字段
* X-Easycall-Method 方法名头部字段
* X-Easycall-Uid 用户id,非必须
* X-Easycall-Token 用户token,非必须

## 错误码
```
当超时或者上层服务Ret字段返回小于2000错误码，或者服务本身错误，会返回 500错误，并设置http头X-Easycll-Ret，里面有详细的系统错误码
当参数错误，或者上层服务Ret字段返回大于2000错误码，会返回400 错误，并设置http头X-Easycall-Ret,里面有详细的错误码
```

## gateway 安装部署说明
```
example 目录下
go build gateway.go
执行./gateway --logToStderr

http 端口默认为8080
原生协议 端口默认为8088
```

## gateway 扩展说明
```
gateway 目前只实现http协议转换，请求的代理分发，需要自己实现登录校验，频率限制，ACL,熔断等

```