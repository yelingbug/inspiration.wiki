_基于Connect代理的配置有两种方式,一种是内建在Service的配置当中,另外一种是独立于Service之外单独配置,针对配置中容易混淆的选项重点注释._

> **内建在Service配置当中**
```json
"service": {
    ...
    "connect": {
      "proxy": {
        "config": {
          "bind_address": "0.0.0.0",#启用inbound流量到当前service的代理绑定的本地地址,缺省和agent的地址是一样的.
          "bind_port": 20000,#启用代理绑定的端口
          "local_service_address": "127.0.0.1:1234",#代理代表的本地服务地址和端口,缺省是127.0.0.1,端口如果不提供,默认使用service级的port选项.
          "local_connect_timeout_ms": 1000,
          "handshake_timeout_ms": 10000,
          "upstreams": [
          {
            "destination_type": "service",#类型可以是service或者prepared query
            "destination_name": "redis",#指向的上游服务
            "datacenter": "dc1",#默认本地数据中心,可以配置
            "local_bind_address": "127.0.0.1",#启用当前service的outbound流量到上游服务的代理绑定的本地地址,缺省127.0.0.1
            "local_bind_port": 1234,#启用当前service的outbound流量到上游服务的代理绑定的本地端口
            "config": {
              "connect_timeout_ms": 1000
            }
          }
        ]
        },
        "upstreams": [...]#已经被Deprecated,用上面的upstreams代替
      }
    }
  }
}
```

> 独立于Service之外单独配置

```json
{
  "name": "redis-proxy",
  "kind": "connect-proxy",
  "proxy": {
    "destination_service_name": "redis",
    "destination_service_id": "redis1",
    "local_service_address": "127.0.0.1",#同上面内建的bind-address
    "local_service_port": 9090,#同上面内建的bind-port
    "config": {},
    "upstreams": [#和内建的upstreams是一致的
      "destination_type": "service",
      "destination_name": "redis",
      "datacenter": "dc1",
      "local_bind_address": "127.0.0.1",
      "local_bind_port": 1234,
      "config": {}
    ]
  },
  "port": 8181#不用于内建的情况,这里要明确指定一个端口,以便其他的connect能发现这个代理的端口
}
```