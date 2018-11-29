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
5. 基于`master token`创建一个policy以及policy关联的token,先创建policy,在`10`服务器上,执行`consul acl policy create  -name "mypolicy" -description "my policy" -rules @agent-policy.hcl -http-addr=172.20.20.10:8500 -token="2664c70b-37d3-40db-9156-7ab896708c81"
`创建名为`mypolicy`的policy,注意`token`是两台server上配置的`master token`(tokens.master也就是这个作用,用于构建集群初始化ACL使用),成功后命令行会有输出policy的id/name等之类的信息.(这里的agent-policy.hcl是hcl格式的策略文件,在当前目录下,内容为`node_prefix "" {
   policy = "write"
}
service_prefix "" {
   policy = "read"
}
`)
6. policy创建成功之后再创建policy关联的token,要生成agent token,在`10`服务器上执行`consul acl token create -description "Agent Token" -policy-name "mypolicy" -http-addr=172.20.20.10:8500 -token="2664c70b-37d3-40db-9156-7ab896708c81"`,注意上面带上`mypolicy`的名字,成功之后会输出一个token的`SecretID`,我这里是`SecretID:     482f26dd-8274-f56c-4b39-629a9b76bc86`,这个ID就是agent的token,用于集群节点之间通讯用的授权.
7. 我们可以打开ui控制台访问`http://172.20.20.10:8500/ui/yeling/acls/tokens`,证实token及其关联的policy成功生成.
8. 接下来停掉两台server,将agent token更新到所有服务的配置中去,如下:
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
      "master": "2664c70b-37d3-40db-9156-7ab896708c81",
      "agent": "482f26dd-8274-f56c-4b39-629a9b76bc86",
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
      "master": "2664c70b-37d3-40db-9156-7ab896708c81",#随机生成的UUID,所有的server都保持一致
      "agent": "482f26dd-8274-f56c-4b39-629a9b76bc86",#刚刚生成的agent token
    }
  }
}
```
9. 重启两台服务,这次可以不用要求顺序,启动完成之后发现集群信息同步成功,并推举出新的leader,说明基于ACL控制的集群初始化成功.
10. 但是如果这个时候登录`10`或者`12`服务器上执行`consul members`命令发现什么都没有,那是因为ACL默认的策略是`deny`,对命令行或者API来说如果要请求是需要加上token来进行认证的,如果执行`consul members -token=482f26dd-8274-f56c-4b39-629a9b76bc86`发现正确输出集群服务信息.那可不可以不用每次都这么麻烦呢?当然可以!
11. 更新两台服务的server配置,增加`default` token,如下:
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
      "master": "2664c70b-37d3-40db-9156-7ab896708c81",
      "agent": "482f26dd-8274-f56c-4b39-629a9b76bc86",
      "default": "482f26dd-8274-f56c-4b39-629a9b76bc86",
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
      "master": "2664c70b-37d3-40db-9156-7ab896708c81",#随机生成的UUID,所有的server都保持一致
      "agent": "482f26dd-8274-f56c-4b39-629a9b76bc86",#刚刚生成的agent token
      "default": "482f26dd-8274-f56c-4b39-629a9b76bc86",#刚刚生成的agent token
    }
  }
}
```
12. 重新启动两台服务成功后,任一台服务器上执行`consul members`都会正确输入集群信息.
13. 最后加入一台client,与server的区别就是不需要设置server和master token,将server上的`default`和`agent`token复制过来即可,先看配置:
```json
{
  "datacenter": "yeling",
  "data_dir": "/tmp/consul",
  "node_name": "agent-two",
  "bind_addr": "172.20.20.11",
  "client_addr": "0.0.0.0",
  "enable_script_checks": true,
  "ui": true,
  "primary_datacenter": "yeling",
  "acl": {
    "enabled": true,
    "default_policy": "deny",
    "down_policy": "extend-cache",
    "tokens": {
      "default": "482f26dd-8274-f56c-4b39-629a9b76bc86",
      "agent": "482f26dd-8274-f56c-4b39-629a9b76bc86"
    }
  }
}

```
14. 启动client,`consul agent -config-dir=/etc/consul.d -join=172.20.20.10`加入集群成功.
15. 最后要注意一点,按照上面的配置如果使用consul命令行操作是不需要额外增加token的,因为有`default`的配置(参照官方的解释,很容易看懂),如果配置中没有default就需要额外的提供token参数或通过`-token`或通过环境变量`CONSUL_HTTP_TOKEN`,如果是API访问的话是需要增加token的参数,具体参照各个API的官方文档.

