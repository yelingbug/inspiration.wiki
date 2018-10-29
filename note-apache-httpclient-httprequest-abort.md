基于HttpClient 4.5.6的伪代码实现:
```
HttpClient httpClient = ...
HttpGet httpGet = ...

//Thread 1...
httpClient.execute(httpGet)

//Thread 2
httpGet.abort()
```
如果get操作执行在I/O操作上等发生阻塞情况时,调用abort()方法可以及时中断操作,抛出类似Socket/IO等例外,比如:
```
java.net.SocketException: Socket closed
	at java.net.SocketInputStream.socketRead0(Native Method)
	at java.net.SocketInputStream.socketRead(SocketInputStream.java:116)
	at java.net.SocketInputStream.read(SocketInputStream.java:171)
	at java.net.SocketInputStream.read(SocketInputStream.java:141)
	at org.apache.http.impl.io.SessionInputBufferImpl.streamRead(SessionInputBufferImpl.java:137)
	at org.apache.http.impl.io.SessionInputBufferImpl.fillBuffer(SessionInputBufferImpl.java:153)
	at org.apache.http.impl.io.SessionInputBufferImpl.readLine(SessionInputBufferImpl.java:282)
	at org.apache.http.impl.conn.DefaultHttpResponseParser.parseHead(DefaultHttpResponseParser.java:138)
	at org.apache.http.impl.conn.DefaultHttpResponseParser.parseHead(DefaultHttpResponseParser.java:56)
	at org.apache.http.impl.io.AbstractMessageParser.parse(AbstractMessageParser.java:259)
	at org.apache.http.impl.DefaultBHttpClientConnection.receiveResponseHeader(DefaultBHttpClientConnection.java:163)
	at org.apache.http.impl.conn.CPoolProxy.receiveResponseHeader(CPoolProxy.java:165)
	at org.apache.http.protocol.HttpRequestExecutor.doReceiveResponse(HttpRequestExecutor.java:273)
	at org.apache.http.protocol.HttpRequestExecutor.execute(HttpRequestExecutor.java:125)
	at org.apache.http.impl.execchain.MainClientExec.execute(MainClientExec.java:272)
	at org.apache.http.impl.execchain.ProtocolExec.execute(ProtocolExec.java:185)
	at org.apache.http.impl.execchain.RetryExec.execute(RetryExec.java:89)
	at org.apache.http.impl.execchain.RedirectExec.execute(RedirectExec.java:111)
	at org.apache.http.impl.client.InternalHttpClient.doExecute(InternalHttpClient.java:185)
	at org.apache.http.impl.client.CloseableHttpClient.execute(CloseableHttpClient.java:72)
	at org.apache.http.impl.client.CloseableHttpClient.execute(CloseableHttpClient.java:221)
	at org.apache.http.impl.client.CloseableHttpClient.execute(CloseableHttpClient.java:165)
	at org.apache.http.impl.client.CloseableHttpClient.execute(CloseableHttpClient.java:140)
	at com.g.httpclient.Main$Runner.run(Main.java:78)
	at java.lang.Thread.run(Thread.java:748)
```

分析上面的错误栈,跟踪代码到`MailClientExec`的218行:
```java
final ConnectionHolder connHolder = new ConnectionHolder(this.log, this.connManager, managedConn)//managedConn是和服务端的网络连接封装;
        try {
            if (execAware != null) {
                execAware.setCancellable(connHolder);
            }
...
```
上面的`managedConn`是和服务端的网络连接的封装,被wrap在`ConnectionHolder`这个对象中,而`execAware`值实际上就是`HttpGet`实例,扩展了`HttpExecutionAware`接口:
```java
public interface HttpExecutionAware {

    boolean isAborted();

    /**
     * Sets {@link Cancellable} for the ongoing operation.
     */
    void setCancellable(Cancellable cancellable);

}
```
因此`HttpGet`实例中缓存了`ConnectionHolder`实例,`ConnectionHolder`代码的`cancel`方法:
```java
...
@Override
    public boolean cancel() {
        final boolean alreadyReleased = this.released.get();
        log.debug("Cancelling request execution");
        abortConnection();
        return !alreadyReleased;
    }
...
```
当调用`HttpGet.abort()`方法时,贴出这个方法的实现:
```java
    @Override
    public void abort() {
        if (this.aborted.compareAndSet(false, true)) {
            final Cancellable cancellable = this.cancellableRef.getAndSet(null);
            if (cancellable != null) {
                cancellable.cancel();
            }
        }
    }
```
发现调用了`cancellable.cancel()`即`ConnectionHolder.cancel()`方法,在`ConnectionHolder.cancel()`方法中,将拥有的底层网络连接直接关闭(文章开始的Thread 2线程中),造成了在Thread 1中执行线程读取数据的时候报错:`Socket closed`.