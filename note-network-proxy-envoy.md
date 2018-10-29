##### 服务发现的几种方式

1. 静态配置.
2. 动态发现,包括Strick DNS,Logical DNS,Original Desitination, Endpoint discovery service (EDS), Service discovery service (v1 SDS)

这里解释一下自己对**`Original Desitination`**的理解,官方文档的描述是下游连接通过iptables REDIRECT或者 TPROXY target或者其他的代理协议重定向到Envoy代理,在这种情况下路由到原始目标集群的请求根据重定向的元数据被forward到上游主机,不需要明确的上游主机配置或者上游主机的服务发现.

我的理解,原始请求通过iptables REDIRECT/TPROXY target/代理协议重定向到Envoy时候,头中携带了原始目标集群的地址信息(元数据),假设A1,A2...,而Envoy可能已经在这些请求到来之前已经和A1,A2...之间建立了连接,Envoy会把这些通过iptables REDIRECT/TPROXY target/代理协议过来的请求直接使用Envoy和A1,A2...之间的连接池,将连接forward到这些上游主机,参照官方文档(其中斜体部分):

>This is a special purpose load balancer that can only be used with an original destination cluster. Upstream host is selected based on the downstream connection metadata, i.e., _**connections are opened to the same address as the destination address of the incoming connection was before the connection was redirected to Envoy**_(也就是说在这些通过iptables等过来的请求到来之前,连接到这些请求中包含的原始目标服务地址的通道已经被envoy创建了并缓存在池中,所以这些请求过来直接合并使用这些连接即可). New destinations are added to the cluster by the load balancer on-demand, and the cluster periodically cleans out unused hosts from the cluster. No other load balancing policy can be used with original destination clusters.

EDS实际上指用gRpc服务或者REST-JSON API实现的一组用于返回Endpoint给Envoy的服务,官方提供一系列标准的API,可以用于Listener/Router...等发现.[参考](https://github.com/envoyproxy/data-plane-api/blob/master/XDS_PROTOCOL.md)

---

##### 关于Original Destination的配置研究

Original Destination的目的是处理来自`iptables REDIRECT/TPROXY target/代理协议`的请求.
1.在`Listener`层配置有一个选项`use_original_dst`,如果设置为true,listener不干涉这个请求,但是这个选项已经被deprecated了,使用`original_dst listener filter`来代替.
2,`original_dst listener filter`这个过滤器位于`Listener`层,要和`Listener`层的`transparent`选项配合使用,即`transparent=true`,过滤器读取`SO_ORIGINAL_DST`选项([选项的作用参考这里](http://www.kbase101.com/question/25728.html))并保存原始的目标地址端口,在`Envoy`的进程中会看到将保存的目标地址作为连接的本地地址,而不是Listener侦听的地址.
3,当然还需要配合`Original Desitination`负载均衡策略一起使用.

---

##### HTTP header sanitizing

出于安全的考虑,envoy会对进入的http请求头进行消毒,依赖是内部请求还是外部请求对请求头进行处理.是否内外请求由xff(x-forward-for)决定.

```go
if use_remote_address = true && skip_xff_append = false:
  Envoy will only append to XFF
else
  http connection manager filter operates in a transparent mode where it does not modify XFF
```

选项设置建议:
> In general, use_remote_address should be set to true when Envoy is deployed as an edge node (aka a front proxy), whereas it may need to be set to false when Envoy is used as an internal service node in a mesh deployment.

envoy缺省规则决定可信任的客户端地址:
1. 如果use_remote_address=false,xff包含至少一个IP地址,可信任的客户端地址是xff中最后一个IP地址
2. 否则,可信任客户端地址是连接到envoy的直接下游节点源IP地址.

另外,还有envoy之前存在代理服务器节点的情况,可信任客户端地址决定请求是来自外部还是内部等等,参照[官方解释](https://www.envoyproxy.io/docs/envoy/latest/configuration/http_conn_man/headers#config-http-conn-man-headers-x-forwarded-for).