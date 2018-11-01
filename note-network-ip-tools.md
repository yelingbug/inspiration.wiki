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
> 2. src:看看这个[解释](https://serverfault.com/questions/451601/ip-route-show-src-field):
> > - When adding a route to a multihomed host, you might want to have control over the source IP address your host is sending from when starting communications using this route. This is what src is for.A short example: you have a host with two interfaces and the IP addresses 192.168.1.123/24 and 10.45.22.12/24. You are adding a route to 78.22.45.0/24 via 10.45.22.1 and want to make sure you are not sending to 78.22.45.0/24 using the 192.168.1.123 address (maybe because the network 78.22.45.0/24 has no route back to 192.168.1.0/24 or because you do not want your traffic to take this route for one reason or the other):`ip route add 78.22.45.0/24 via 10.45.22.1 src 10.45.22.12` Note that the src you are giving would only affect the traffic originating at your very host. If a foreign packet is being routed, it obviously would already have a source IP address so it would be passed on unaltered (unless you are using NAT of course, but this is an entirely different matter). Also, this setting might be overridden by a process specifically choosing to bind to a specific address instead of using the defaults when initiating connections (rather rare).
> 3. metric: [参考](https://en.wikipedia.org/wiki/Metrics_(networking)),关注这段话:
> > - Metrics are used to determine whether one route should be chosen over another. The routing table stores possible routes, while link-state or topological databases may store all other information as well. For example, Routing Information Protocol uses hopcount (number of hops) to determine the best possible route. The route will go in the direction of the gateway with the lowest metric. The direction with the lowest metric can be a default gateway.


