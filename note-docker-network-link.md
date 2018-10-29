* 默认的情况下`-p`端口映射会把container的Port绑到宿主机上的所有ip的该端口号上。 (译者：如果你的宿主机有多个IP， 每个IP的那个端口都会被绑到container的那个port上) 
```shell
$ sudo docker run -d -p 5001:5000 training/webapp python app.py
```
上面容器中的5000端口会被映射到宿主机上的所有ip地址的5001端口下.

* 我们可以通过指定接口, 例如下面的例子，容器端口5000就只绑定到了`127.0.0.1`这个接口的5001端口上
```shell
$ sudo docker run -d -p 127.0.0.1:5001:5000 training/webapp python app.py
```

* 映射网络端口不是吧container彼此连接起来的唯一方法,Docker的linking系统允许你把多个 container连接起来， 让他们彼此交互信息,Docker的linking系统依赖于container的名字.Links运行container之间发现彼此并且彼此间安全的通讯。使用 --link可以创建一个link. 让我们创建一个运行数据库的container。
```shell
$ sudo docker run -d --name db training/postgres
```
现在让我们创建一个叫做 web的container， 并且把他和 db container连接到一起。
```shell
 sudo docker run -d -P --name web --link db:db training/webapp python app.py
```
这个命令会吧 db 和 web 连接到一起 --link 的用法：
```shell
--link name:alias
```
这里 name 是我们要连接的container的名字， alias 是一link的别名. 下面我们会看到如何使用这个 别名.
下面让我们用 docker ps 看看被连接到一起的container们。
```shell
$ docker ps
CONTAINER ID  IMAGE                     COMMAND               CREATED             STATUS             PORTS                    NAMES
349169744e49  training/postgres:latest  su postgres -c '/usr  About a minute ago  Up About a minute  5432/tcp                 db
aed84ee21bde  training/webapp:latest    python app.py         16 hours ago        Up 2 minutes       0.0.0.0:49154->5000/tcp  db/web,web
```
这里我们可以看到我们创建的两个分别叫 db 和 web 的container, 注意 web container 在name列里还显示了另外一个名字db/web。 这个名字告诉我们 web container 被连接到了 db container， 并且建立了一种父子关系。
<br/>
_**linking到底有什么用呢？**_我们已经看到了link在两个container间创建了一个 父子 关系. 父container 这个例子里的 db 可以得到他的子container web上的信息. Docker是通过在 两个container建立了一个安全通道来实现的, 这样container就不用对外暴露端口了. 你可能已经注意到了 我们在启动 db container的时候没有使用 -p 或者 -P。 因为我们已经吧两个container通过 link连接起来了， 所以没必要通过端口暴露数据库的服务了.
<br/>
Docker通过`环境变量`和`更新/etc/host文件`两种方法吧子container里的信息暴露给父container.
<br/>
我们先看下docker设定的环境变量。 在 web containre里， 让我们运行 env 命令 列出所有的环境变量。
```shell
root@aed84ee21bde:/opt/webapp# env
HOSTNAME=aed84ee21bde
. . .
DB_NAME=/web/db
DB_PORT=tcp://172.17.0.5:5432
DB_PORT_5000_TCP=tcp://172.17.0.5:5432
DB_PORT_5000_TCP_PROTO=tcp
DB_PORT_5000_TCP_PORT=5432
DB_PORT_5000_TCP_ADDR=172.17.0.5
```
我们可以看到Docker创建了一些列的对于我们使用db很有用的环境变量。 每一个变量都以 DB 开头， 这个 DB 就是上面的那个别名。（译者： 为啥用别名这里就清楚了, image 不用知道其他container的名字， 只用在run的时候把名字映射为自己了解的就可以了) 如果我们起的别名是 db1 那么环境变量的名字的前缀就是 DB1_. 你可以使用这些环境 变量来配置你的应用程序来连接 dbcontainer 里的数据库。 连接是安全的、私有的 仅限于 web 和 db 之间。
<br/>
除了环境变量之外Docker会把父container的IP添加到子container的/etc/hosts里。我们 看下一下 web container里的hosts文件：
```shell
root@aed84ee21bde:/opt/webapp# cat /etc/hosts
172.17.0.7  aed84ee21bde
. . .
172.17.0.5  db
```
一个父container可以连接多个子container。 例如， 我们可以把多个web服务的container连接 到一个数据库container上.
<br/>
用户自定义的bridge网络上是无法使用link的.

----

[参考](https://www.oschina.net/translate/dockerlinks)


