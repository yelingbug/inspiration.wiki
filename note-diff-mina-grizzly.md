* **代码设计/可读性/性能对比**

>>>

Ｍｉｎａ的核心实现位于ｍｉｎａ－ｃｏｒｅ子项目中，其包和类的命名直观容易理解，对象设计的粒度边界非常规范，类的职责封装高度内聚，对象与对象耦合度较低，整体结构清晰完整，设计相当优雅，源代码可读性很高，作为范本毫不为过，比喻上相当于一个成熟稳重的绅士．
性能评测(参考网上的些许资料)相对Ｇｒｉｚｚｌｙ和Ｎｅｔｔｙ来说稍逊一筹．

---

Ｇｒｉｚｚｌｙ的核心实现放置在modules.grizzly子项目中，也是以Ｍａｖｅｎ管理的方式对外发布，对比Ｍｉｎａ其实现自由奔放许多，类的层次结构乍看起来比较散漫，整体结构难以有条理的呈现出来，像是自由派画家的抽象代表作，代码可读性比较差，渐入佳境的门槛比较高．
性能评测(参考网上的些许资料)在几个著名的基于ＮＩＯ实现的服务框架中表现最稳定，其ＴＰＳ和Ｎｅｔｔｙ不相上下，每秒方差小[^1]，是最稳定的一个．

>>>

---

* **类(图)设计**

>>>

[Ｍｉｎａ类图及设计](http://172.16.0.100/yelin.g/2y/tree/master/doc/uml/Apache Mina.vpp)[^2]

---

[Ｇｉｚｚｌｙ类图及设计](http://172.16.0.100/yelin.g/2y/tree/master/doc/uml/Grizzly.vpp)

>>>

---

* **客户端连接应用**

>>>


---

Ｇｒｉｚｚｌｙ的客户端以官方例子来解读：

```java
public class GIOPClient {

    @SuppressWarnings("unchecked")
    public static void main(String[] args) throws Exception {
        Connection connection = null;

        final FutureImpl<GIOPMessage> resultMessageFuture = SafeFutureImpl.create();

        FilterChainBuilder filterChainBuilder = FilterChainBuilder.stateless();
        // 以ＴＣＰ服务来说，这个Ｆｉｌｔｅｒ基本上是固定，至于原因参照类图设计中的详细描述．
        filterChainBuilder.add(new TransportFilter());
        filterChainBuilder.add(new GIOPFilter());
        filterChainBuilder.add(new CustomClientFilter(resultMessageFuture));

        // Ｇｒｉｚｚｌｙ中TCPNIOTransport是非常重要的一个类，包含了绑定(bind，用于服务端)和连接(connect，用于客户端)的实现，以及
        // 核心处理器和线程组资源的配置和启动，基于同步和异步的事件驱动处理(ＡＣＣＥＰＴ／ＣＯＮＮＥＣＴ／ＲＥＡＤ／ＷＲＩＴＥ等)，无论
        // 是客户端还是服务端都要启动Ｔｒａｎｓｐｏｒｔ实例，因为这里关乎FilterChain的链式处理．
        final TCPNIOTransport transport =
                TCPNIOTransportBuilder.newInstance().build();
        transport.setProcessor(filterChainBuilder.build());

        try {
            // start transport
            transport.start();//启动Ｔｒａｎｓｐｏｒｔ，和服务端的区别在于服务端的实现要先绑定，而客户端连接不需要绑定．

            // 以下实现就是建立连接，并且基于Future模型的异步处理
            Future<Connection> future = transport.connect(GIOPServer.HOST,
                    GIOPServer.PORT);

            connection = future.get(10, TimeUnit.SECONDS);

            // Initialize sample GIOP message
            byte[] testMessage = "GIOP test".getBytes(Charsets.ASCII_CHARSET);
            GIOPMessage sentMessage = new GIOPMessage((byte) 1, (byte) 2,
                    (byte) 0x0F, (byte) 0, testMessage);

            connection.write(sentMessage);

　　　　　　　// 这里也是利用Future模型的方式来获取服务端传递过来的数据，利用CustomClientFilter为
            // 中介，在CustomClientFilter里处理服务端传递过来的消息并设置Future，通知外层获取数据．
            // 上面这个方式是利用DefaultFilterChain集成定制的Filter来获取服务端数据，这种情况下数据
            // 的读取由Ｇｒｉｚｚｌｙ的核心逻辑负责并最后交给Ｆｉｌｔｅｒ的handleRead由开发层决定数据
            // 如何处理，而另外一种方式是读取操作由开发层自己负责，这种情况下直接调用connection.read方法．
            final GIOPMessage rcvMessage = resultMessageFuture.get(10, TimeUnit.SECONDS);

            // Check if echo returned message equal to original one
            if (sentMessage.equals(rcvMessage)) {
                System.out.println("DONE!");
            } else {
                System.out.println("Messages are not equal!");
            }

        } finally {
            if (connection != null) {
                connection.closeSilently();
            }

            transport.shutdownNow();
        }
    }

    public static final class CustomClientFilter extends BaseFilter {
        private final FutureImpl<GIOPMessage> resultFuture;

        public CustomClientFilter(FutureImpl<GIOPMessage> resultFuture) {
            this.resultFuture = resultFuture;
}

        @Override
        public NextAction handleRead(FilterChainContext ctx) throws IOException {
            final GIOPMessage message = ctx.getMessage();
            resultFuture.result(message);

            return ctx.getStopAction();
        }
    }
```

>>>

---

* **对象缓存和附加存储**

>>>

---

在Ｇｒｉｚｚｌｙ中对象缓存是基于线程本地副本的，通过类，缓存容量创建CachedTypeIndex作为缓存的索引去存取对象，中间利用ObjectCache作为媒介，将对象缓存在ObjectCacheElement数组中，并且在对象被take时释放，见图：
![选区_018](/uploads/a865a1ef0a4e0d476424bba5cf4a897a/选区_018.png)
![选区_021](/uploads/c566030f1205ff6c810d9d08527ef205/选区_021.png)

附加存储一般是在会话或者特定的对象中保存当前会话或者特定上下文场景下的属性集合，以Attribute作为属性的载体，通过继承实现AttributeStorage接口来是使对象拥有存储的功能和职责，而AttributeStorage通过持有AttributeHolder，AttributeHolder再利用AttributeBuilder/IndexAttributeAccessor/UnsafeAttributeAccessor对Attribute进行缓存和存取，见图：

![选区_017](/uploads/9e6ab2a08990240a794a132a16257fcb/选区_017.png)

---

Ｎｅｔｔｙ中的属性存储是放置在AttributeMap中，缺省持有４个头节点的Attribute链，每个Attribute是一个具有ｉｄ和ｎａｍｅ的Constant实现，通过attr(AttributeKey)方法查找或者创建Attribute，并且利用ConstantPool来缓存AttributeKey，实现机制如图：

![选区_022](/uploads/231d9544212ad380c8d85315d82cac4f/选区_022.png)

>>>

---

[^1]: 方差的定义：设一组数据x1,x2,x3……xn中，各组数据与它们的平均数x的差的平方分别是(x1-x)^2 ，(x2-x)^2 ……(xn-x)^2 ，那么我们用他们的平均数s^2 = $`\frac{(x1-x)^2+(x2-x)^2+...+(xn-x)^2}{n}`$ 来衡量这组数据的波动大小，并把它叫做这组数据的方差，方差越小波动越小，越稳定。(其中x为该组数据的平均值)。
[^2]: .vpp是用Visual Paradigm来制作的．