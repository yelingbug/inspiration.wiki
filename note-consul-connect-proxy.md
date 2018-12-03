_基于Connect代理的配置有两种方式,一种是内建在Service的配置当中,另外一种是独立于Service之外单独配置._

> 内建在Service配置当中
```json
"service": {
    ...
    "connect": {
      "proxy": {
        "config": {
          "bind_address": "0.0.0.0",
          "bind_port": 20000,
          "tcp_check_address": "192.168.0.1",
          "disable_tcp_check": false,
          "local_service_address": "127.0.0.1:1234",
          "local_connect_timeout_ms": 1000,
          "handshake_timeout_ms": 10000,
          "upstreams": [...]
        },
        "upstreams": [
          {
            "destination_type": "service",
            "destination_name": "redis",
            "datacenter": "dc1",
            "local_bind_address": "127.0.0.1",
            "local_bind_port": 1234,
            "config": {
              "connect_timeout_ms": 1000
            }
          }
        ]
      }
    }
  }
}
```