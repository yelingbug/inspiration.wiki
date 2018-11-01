##### `ip addr`输出部分字段的解释:
> 1. _qdisc_:全称queuing discipline,排队规则,控制网络设备接口数据包出对入队的规则,默认fifo,不同的操作系统网络设备可能会有pfifo_fast,fq_code1
> 2. _qlen_:transimission queue length,传输队列长度,默认1000 packets.
> 3. scope: [这里](http://linux-ip.net/html/tools-ip-address.html#tb-tools-ip-addr-scope)有段注释如下,127.0.0.0属于本机IP范围,不能路由到任何其他设备,所以是scope是host,一般来说其他地址是公共接口,scope是global,另外还有个link的scope,意思是在这个网络设备上是有效的.
> > * Scope is normally determined by the ip utility without explicit use on the command line. For example, an IP address in the 127.0.0.0/8 range falls in the range of localhost IPs, so should not be routed out any device. This explains the presence of the host scope for addresses bound to interface lo. Usually, addresses on other interfaces are public interfaces, which means that their scope will be global. We will revisit scope again when we discuss routing with ip route, and there we will also encounter the link scope.

---

##### `ip route`输出部分字段的解释:
> 1. proto:看看`man ip(8)`的解释就比较明白了:
> > * redirect - the route was installed due to an ICMP redirect.
> > * kernel - the route was installed by the kernel during autoconfiguration.
> > * boot - the route was installed during the bootup sequence.If a routing daemon starts, it will purge all of them.
> > * static - the route was installed by the administrator to override dynamic routing. Routing daemon will                  respect them and, probably, even advertise them to its peers.
> > * ra - the route was installed by Router Discovery protocol.
