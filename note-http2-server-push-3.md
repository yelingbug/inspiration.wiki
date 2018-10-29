- 由多路复用我们可以知道HTTP2中对于同一个域名的请求会使用一条tcp链接而用不同的stream ID来区分各自的请求。

- 当client使用stream 1请求index.html时，server正常处理index.html的请求，并可以得知index.html页面还将要会请求index.css和index.js。

- server使用stream 1发送PUSH_PROMISE frame给client告诉client我这边可以使用stream 2来推送index.js和stream 3来推送index.css资源。

- server使用stream 1正常的发送HEADERS frame和DATA frames将index.html的内容返回给client。

- client接收到PUSH_PROMISE frame得知stream 2和stream 3来接收推送资源。

- server拿到index.css和index.js便会发送HEADERS frame和DATA frames将资源发送给client。

- client拿到push的资源后会缓存起来当请求这个资源时会从直接从从缓存中读取。