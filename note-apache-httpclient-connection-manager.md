`HttpClient`可以使用单一连接`BasicHttpClientConnectionManager`,也可以使用连接池管理`PoolingHttpClientConnectionManager`.

`BasicHttpClientConnectionManager`只持有一个连接,单线程中使用,单连接对相同路由可以复用,可以设置过期时间,连接释放时候直接关闭连接.

`PoolingHttpClientConnectionManager`可以持有多个连接,支持总连接数和每个路由的连接数配置;默认情况下HTTP/1.1版本打开keepalive属性,支持连接复用,这种情况下释放连接不会真正的关闭底层通道,而是放入连接池;反之,比如HTTP/1.0没有明确打开keepalive属性,释放连接时会关闭真正的底层通道.(_在缺省实现中通过`ConnectionHolder`对象的`reusable`属性来控制,利用`markReusable`/`markNonReusable`_)

`HttpClient.close()`是对其关联的所有资源比如`BasicHttpClientConnectionManager`/`PoolingHttpClientConnectionManager`的释放.

对请求应答相关的:
- `HttpEntity`:持有应答内容,如果利用`EntityUtils.consume(entity)`返回全部的内容,是会关闭其获取内容持有的流,而关闭流是不会关闭其连接;当然,也可以通过`HttpEntity.getContent()`拿到流去处理并关闭.
- `HttpResponse`:这个对象在完成时也需要被释放,但是这个对象释放的同时会关闭底层连接通道,因为其实现会持有一个`ConnectionHolder`对象实例,通过其方法`releaseConnection(reusable=false)`来真正的关闭连接.


流式的API处理.