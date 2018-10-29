_**Mina的源码结构层次清晰，基于对象的职责分工边界清楚，注释较少，有一些特别的地方的理解在http://172.16.0.100/yelin.g/2y/tree/master/doc/uml/Apache Mina.vpp中．**_

* **类图关系**

>>>

asdfasf

>>>

---

* **DefaultIoFuture#checkDeadLock检查死锁的实现**

>>>

asdfasf

>>>

---

* **AbstractIoSession中readyReadFutures和waitingReadFutures的区别**

>>>

asdfasf

>>>

---

* **Selector.selectNow和Selector.wakeup之间的影响**

>>>

从API说明来看,selectNow属于非阻塞调用,返回自从上一次调用select方法之后可用事件,会清除所有先前调用Selector.wakeup的效果.

Selector.wakeup是用来唤醒Selector.select/Selector.select(timeout)引起的阻塞,如果有select阻塞,wakeup调用会引起其立即返回;如果没有select调用,wakeup调用会导致下一次调用select的立即返回.

另外,两次成功的select操作之间调用多次和调用一次效果是一样的.

>>>

---

* **Selector#select()实现**

>>>

看到NIO多路复用select方法调用时，禁不住对底层如何通过事件驱动来达到多路复用产生了兴趣，深入进去观摩了一下JDK的源码，这里JDK的版本是7，并且是windows版本。

从
```java
Selector.open()
```
这里开始，基于OS加载不同操作系统的实现
```java
public static Selector open() throws IOException {
        return SelectorProvider.provider().openSelector();
}
```
windows下是`WindowsSelectorImpl`实现，实现的构造函数做了几件事情：
```java
WindowsSelectorImpl(SelectorProvider var1) throws IOException {
  super(var1);
  this.wakeupSourceFd = ((SelChImpl)this.wakeupPipe.source()).getFDVal();
  SinkChannelImpl var2 = (SinkChannelImpl)this.wakeupPipe.sink();
  var2.sc.socket().setTcpNoDelay(true);
  this.wakeupSinkFd = var2.getFDVal();
  this.pollWrapper.addWakeupSocket(this.wakeupSourceFd, 0);
}
```
这段代码中初始化了两个套接字描述符，两个描述符都来自于wakeupSourceFd这个变量，它是一个管道，我们再看看这个管道是怎么实现，继续追溯下去，发现管道的实现来自代码`PipeImpl`，看看这个类的构造函数：
```java
PipeImpl(SelectorProvider var1) throws IOException {
  try {
    AccessController.doPrivileged(new PipeImpl.Initializer(var1));
  } catch (PrivilegedActionException var3) {
    throw (IOException)var3.getCause();
  }
}
```
以及`Initializer`这个类中的`run`方法:
```java
public Void run() throws IOException {
            ServerSocketChannel var1 = null;
            SocketChannel var2 = null;
            SocketChannel var3 = null;

            try {
                InetAddress var4 = InetAddress.getByName("127.0.0.1");

                assert var4.isLoopbackAddress();

                var1 = ServerSocketChannel.open();//初始化一个服务端套接字
                var1.socket().bind(new InetSocketAddress(var4, 0));//绑定在本地地址
                InetSocketAddress var20 = new InetSocketAddress(var4, var1.socket().getLocalPort());
                var2 = SocketChannel.open(var20);//初始化一个客户端套接字，并连接上面这个服务；这个方法其实就是SocketChannel.open()和SocketChannel.connect(var20)的替代.
                ByteBuffer var6 = ByteBuffer.allocate(8);
                long var7 = PipeImpl.rnd.nextLong();//随机生成一个长整型数值发送给服务端
                var6.putLong(var7).flip();
                var2.write(var6);

                while(true) {
                    var3 = var1.accept();//接收客户端的请求
                    var6.clear();
                    var3.read(var6);
                    var6.rewind();
                    if(var6.getLong() == var7) {//成功拿到数据，客户端与服务端握手成功
                        PipeImpl.this.source = new SourceChannelImpl(this.sp, var2);//基于客户端的连接构造管道的读
                        PipeImpl.this.sink = new SinkChannelImpl(this.sp, var3);//基于服务端收到的连接构造管道的写
                        return null;//退出，并且关闭服务端套接字(finally块释放)，此刻客户端和服务端有一个TCP/IP会话分别由var2和var3保持，这个建立的连接在Selector.wakeup()方法中使用，参照后面wakeup代码实现。
                    }

                    var3.close();
                }
            } catch (IOException var18) {
                try {
                    if(var2 != null) {
                        var2.close();
                    }

                    if(var3 != null) {
                        var3.close();
                    }
                } catch (IOException var17) {
                    ;
                }

                IOException var5 = new IOException("Unable to establish loopback connection");
                var5.initCause(var18);
                throw var5;
            } finally {
                try {
                    if(var1 != null) {
                        var1.close();
                    }
                } catch (IOException var16) {
                    ;
                }

            }
        }
```
理解这段代码之后，你会发现其主要目的就是模拟一个客服端和一个服务端，然后在客户端和服务端建立一个连接之后缓存在进程中，形成一个管道，参照上面的代码注释。

再回到之前`WindowsSelectorImpl`的构造函数代码：
```java
WindowsSelectorImpl(SelectorProvider var1) throws IOException {
  super(var1);
  this.wakeupSourceFd = ((SelChImpl)this.wakeupPipe.source()).getFDVal();
  SinkChannelImpl var2 = (SinkChannelImpl)this.wakeupPipe.sink();
  var2.sc.socket().setTcpNoDelay(true);
  this.wakeupSinkFd = var2.getFDVal();
  this.pollWrapper.addWakeupSocket(this.wakeupSourceFd, 0);
}
```

初始化管道的读写端之后，将读端描述符加入到`pollWrapper`(`PollArrayWrapper`对象)中，在`PollArrayWrapper`这个对象中维护了一个类数组变量`pollArray`而这个变量是`Selector`事件驱动的枢纽，我们来看看：
```java
this.pollWrapper.addWakeupSocket(this.wakeupSourceFd, 0);
```
将读端描述符加入到`pollWrapper`中时，标识这个描述符对`POLLIN`事件感兴趣(`PollArrayWrapper`中有对各个事件的定义，来自于底层驱动层的定义)，即当写端有数据写入时，读端描述符就会处于就绪状态，会被唤醒。

到这里，仅仅是初始化了一个通道，并加入到一个队列，真正的服务层或者客户端实现一般是通过`ServerSocketChannel`/`SocketChannel`#register(selector, SelectionKey...)来注册感兴趣的事件到`Selector`中，我们继续，注册方法追踪仍然在`WindowsSelectorImpl`实现中：
```java
protected final SelectionKey register(AbstractSelectableChannel var1, int var2, Object var3) {
        if(!(var1 instanceof SelChImpl)) {
            throw new IllegalSelectorException();
        } else {
            SelectionKeyImpl var4 = new SelectionKeyImpl((SelChImpl)var1, this);
            var4.attach(var3);
            Set var5 = this.publicKeys;
            synchronized(this.publicKeys) {
                this.implRegister(var4);
            }

            var4.interestOps(var2);
            return var4;
        }
    }
```
中的`implRegister`方法：
```java
protected void implRegister(SelectionKeyImpl var1) {
        Object var2 = this.closeLock;
        synchronized(this.closeLock) {
            if(this.pollWrapper == null) {
                throw new ClosedSelectorException();
            } else {
                this.growIfNeeded();
                this.channelArray[this.totalChannels] = var1;
                var1.setIndex(this.totalChannels);
                this.fdMap.put(var1);
                this.keys.add(var1);
                this.pollWrapper.addEntry(this.totalChannels, var1);//这里将某个通道描述符(对应的`SelectionKey`)加入到`pollWrapper`对象中
                ++this.totalChannels;
            }
        }
    }
```

进入正题，看看`Selector#select()`的实现：
```java
protected int doSelect(long var1) throws IOException {
        if(this.channelArray == null) {
            throw new ClosedSelectorException();
        } else {
            this.timeout = var1;
            this.processDeregisterQueue();
            if(this.interruptTriggered) {
                this.resetWakeupSocket();
                return 0;
            } else {
                this.adjustThreadsCount();
                this.finishLock.reset();
                this.startLock.startThreads();

                try {
                    this.begin();

                    try {
                        this.subSelector.poll();
                    } catch (IOException var7) {
                        this.finishLock.setException(var7);
                    }

                    if(this.threads.size() > 0) {
                        this.finishLock.waitForHelperThreads();
                    }
                } finally {
                    this.end();
                }

                this.finishLock.checkForException();
                this.processDeregisterQueue();
                int var3 = this.updateSelectedKeys();
                this.resetWakeupSocket();
                return var3;
            }
        }
    }
```
上面的这段代码中重点关注`this.subSelector.poll();`调用，追踪下去发现调用底层
```java
private int poll(int var1) throws IOException {
            return this.poll0(WindowsSelectorImpl.this.pollWrapper.pollArrayAddress + (long)(this.pollArrayIndex * PollArrayWrapper.SIZE_POLLFD), Math.min(1024, WindowsSelectorImpl.this.totalChannels - (var1 + 1) * 1024), this.readFds, this.writeFds, this.exceptFds, WindowsSelectorImpl.this.timeout);
        }
```
把`pollWrapper`中`pollArray`的地址`pollArrayAddress`传给：
```java
private native int poll0(long var1, int var3, int[] var4, int[] var5, int[] var6, long var7);
```
方法，再接下来就涉及到底层的C实现，参考网上的部分资料，实际上就是调用系统内核中的`select`方法(网上可以找到`WindowsSelectorImpl.c`的源代码)，借用网上的总结：

> sys_select首先将第二三四个参数指向的fd_set拷贝到内核，然后对每个被SET的描述符调用进行poll，并记录在临时结果中（fdset），如果有事件发生，select会
> 将临时结果写到用户空间并返回；当轮询一遍后没有任何事件发生时，如果指定了超时时间，则select会睡眠到超时，睡眠结束后再进行一次轮询，并将临时结果写到用
> 户空间，然后返回。这里的select就是轮询pollArray中的FD，看有没有事件发生，如果有事件发生收集所有发生事件的FD，退出阻塞。
> 

解释到这里还没有发现上面构造的管道的作用，这个就是`Selector#wakeup`方法要使用到的：
```java
public Selector wakeup() {
        Object var1 = this.interruptLock;
        synchronized(this.interruptLock) {
            if(!this.interruptTriggered) {
                this.setWakeupSocket();
                this.interruptTriggered = true;
            }

            return this;
        }
    }
```

```java
private void setWakeupSocket() {
        this.setWakeupSocket0(this.wakeupSinkFd);
    }
```

```java
private native void setWakeupSocket0(int var1);
```
最后还是回到系统层面的调用，借用网上公布的源码：
```C
WindowsSelectorImpl.c  
----  
Java_sun_nio_ch_WindowsSelectorImpl_setWakeupSocket0(JNIEnv *env, jclass this,  
                                                jint scoutFd)  
{  
    /* Write one byte into the pipe */  
    send(scoutFd, (char*)&POLLIN, 1, 0);  
}  
```

这里完成了向最开始建立的pipe的sink端写入了一个字节，source文件描述符就会处于就绪状态，poll方法会返回，从而导致select方法返回。（自己建立一个socket链着自己另外一个socket就是为了干这事）

引用一些资料：
> [资料1](http://www.cnblogs.com/Anker/archive/2013/08/15/3261006.html)和[资料2](http://www.cnblogs.com/xuxm2007/archive/2011/08/15/2139809.html)

---

> select、poll、epoll_wait参数及实现对比

  > 1．  select的第一个参数nfds为fdset集合中最大描述符值加1，fdset是一个位数组，其大小限制为__FD_SETSIZE（1024），位数组的每一位代表其对应的描述符是否需要被检查。
select的第二三四个参数表示需要关注读、写、错误事件的文件描述符位数组，这些参数既是输入参数也是输出参数，可能会被内核修改用于标示哪些描述符上发生了关注的事件。所以每次调用select前都需要重新初始化fdset。
timeout参数为超时时间，该结构会被内核修改，其值为超时剩余的时间。
select对应于内核中的sys_select调用，sys_select首先将第二三四个参数指向的fd_set拷贝到内核，然后对每个被SET的描述符调用进行poll，并记录在临时结果中（fdset），如果有事件发生，select会将临时结果写到用户空间并返回；当轮询一遍后没有任何事件发生时，如果指定了超时时间，则select会睡眠到超时，睡眠结束后再进行一次轮询，并将临时结果写到用户空间，然后返回。
select返回后，需要逐一检查关注的描述符是否被SET（事件是否发生）。
 
  > 2．  poll与select不同，通过一个pollfd数组向内核传递需要关注的事件，故没有描述符个数的限制，pollfd中的events字段和revents分别用于标示关注的事件和发生的事件，故pollfd数组只需要被初始化一次。
poll的实现机制与select类似，其对应内核中的sys_poll，只不过poll向内核传递pollfd数组，然后对pollfd中的每个描述符进行poll，相比处理fdset来说，poll效率更高。
poll返回后，需要对pollfd中的每个元素检查其revents值，来得指事件是否发生。
 
  > 3．  epoll通过epoll_create创建一个用于epoll轮询的描述符，通过epoll_ctl添加/修改/删除事件，通过epoll_wait检查事件，epoll_wait的第二个参数用于存放结果。
epoll与select、poll不同，首先，其不用每次调用都向内核拷贝事件描述信息，在第一次调用后，事件信息就会与对应的epoll描述符关联起来。另外epoll不是通过轮询，而是通过在等待的描述符上注册回调函数，当事件发生时，回调函数负责把发生的事件存储在就绪事件链表中，最后写到用户空间。
epoll返回后，该参数指向的缓冲区中即为发生的事件，对缓冲区中每个元素进行处理即可，而不需要像poll、select那样进行轮询检查。



>>>

---