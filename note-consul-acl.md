_**除官网之外,最新版本的ACL配置资料比较少,依据官网的配置描述结合个人的配置经验完整的介绍一下.**_

_**以新的集群构建为例,新的集群包含两个server(ip是172.20.20.10和172.20.20.12)和一个client(ip是172.20.20.11)组成,.**_

1. 初始化两台server创建集群配置如下,不包含ACL,client暂时不管:

```json
{
  "datacenter": "yeling",
  "server": true,
  "bootstrap_expect": 2,
  "data_dir": "/tmp/consul",
  "node_name": "agent-one",
  "bind_addr": "172.20.20.10",
  "client_addr": "0.0.0.0",
  "enable_script_checks": true,
  "ui": true
}
```
```json
{
  "datacenter": "yeling",
  "server": true,
  "bootstrap_expect": 2,
  "data_dir": "/tmp/consul",
  "node_name": "agent-three",
  "bind_addr": "172.20.20.12",
  "client_addr": "0.0.0.0",
  "enable_script_checks": true,
  "ui": true
}
```
2. 按照顺序分别启动两台serve,先`172.20.20.10`再`172.20.20.12`,并在`172.20.20.10`机器上执行`consul join 172.20.20.12`初始化集群leader,从启动日志看集群初始化成功,并且`172.20.20.10`被推举为leader.
3. 停掉两台server,更新两台server配置如下:
```json
{
  "datacenter": "yeling",
  "server": true,
  "bootstrap_expect": 2,
  "data_dir": "/tmp/consul",
  "node_name": "agent-one",
  "bind_addr": "172.20.20.10",
  "client_addr": "0.0.0.0",
  "enable_script_checks": true,
  "ui": true,
  "primary_datacenter": "yeling",
  "acl": {
    "enabled": true,
    "default_policy": "deny",
    "down_policy": "extend-cache",
    "tokens": {
      "master": "2664c70b-37d3-40db-9156-7ab896708c81"
    }
  }
}
```
```json
{
  "datacenter": "yeling",
  "server": true,
  "bootstrap_expect": 2,
  "data_dir": "/tmp/consul",
  "node_name": "agent-three",
  "bind_addr": "172.20.20.12",
  "client_addr": "0.0.0.0",
  "enable_script_checks": true,
  "ui": true,
  "primary_datacenter": "yeling",#打开ACL的数据中心
  "acl": {
    "enabled": true,#打开ACL
    "default_policy": "deny",#默认策略是全部关闭
    "down_policy": "extend-cache",
    "tokens": {
      "master": "2664c70b-37d3-40db-9156-7ab896708c81"#随机生成的UUID,所有的server都保持一致
    }
  }
}
```
4. 重新按照上面的顺序分别启动两台server,先`10`再`12`,启动成功后集群的leader不会发生变化,仍然是`10`为leader,但从输出日志上发现会不断的打印`Node info update blocked by ACLs`和`Coordinate update blocked by ACLs`,说明ACL打开之后,信息同步因为缺省`deny`策略导致的关闭,节点之间无法同步信息.

