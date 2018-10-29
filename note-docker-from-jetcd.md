_引子:Java应用访问etcd服务的时候要用到官方的jetcd库,在单元测试中集成v0.0.3-snapshots版本提供的jetcd-launcher-maven-plugin插件用于在用例中测试和etcd服务交互的功能,在`mvn test`时报错:**提示检查`docker pull gcr.io/etcd-development/etcd:v3.3`是否能访问,大概能猜测docker访问不了gcr.io即谷歌提供的镜像仓库**_

- 前提:我有google的账户(gmail),并且在chrome上始终处于登录状态.本地通过shadowsocks/polipo结合买的vps服务是可以翻墙的.:)

- 分析错误信息`Error response from daemon: Get https://gcr.io/v2/....`,提示连接超时,猜测连不上,也很正常,google国内是访问不了.

- 尝试打开`https://gcr.io`,会提示一行简短的字符串,忘了截图意思是没有授权,打开`https://gcr.io/v2`会跳转到`https://cloud.google.com/container-registry/`,如果你是第一次,会提示你免费使用,按照提示点击一步一步的去验证用户信息,中间还会让你输入信用卡信息去验证你是否是robot,一切OK进入到`Container Registry`控制台能看到很多镜像,说明`gcr.io`是一个镜像仓库.(实际上`Container Registry`只是google提供服务的一部分,验证信息之后你就可以使用google提供的其他云服务,包含很多数据库,大数据,计算等...)

- 从浏览器中`https://gcr.io/etcd-development/etcd`进去是可以看到v3.3的镜像版本,那说明`docker pull gcr.io/etc-development/etcd:v3.3`这个镜像是存在的,连不上说明网络有问题.

- 在上面的过程中猜测是不是要不要安装google的cloud sdk,所以按照提示一步一步的安装了sdk,这个sdk的官方说明:
> Google Cloud SDK 是一套工具，您可以使用这套工具来管理托管在 Google Cloud Platform 上的资源和应用。其中包括 gcloud、gsutil 和 bq 命令行工具.您可以随同 Cloud SDK 一起下载 gcloud 命令行工具；要查看 gcloud 的全面指南，请参阅 gcloud 概览。此外，gcloud 参考记录了所有 gcloud CLI 功能。

- 中间涉及到了sdk中提供的[`gcloud`命令的代理设置](https://cloud.google.com/sdk/docs/proxy-settings),分析了一下google的仓库镜像是否要鉴权访问,看到了[基于google私有仓库的pull/push](https://cloud.google.com/container-registry/docs/pushing-and-pulling)的准备步骤,搞定之后尝试`docker pull gcr.io/etc-development/etcd:v3.3`仍然是失败的.

- 一套`gcloud sdk`安装下来之后,才理解`gcr.io`是google提供的镜像仓库的区域地址,你可以自己在`gcr.io`上创建自己的镜像仓库,控制权限让其他人或者组织访问,生成鉴权信息等,和`docker`官方的hub是相同的.

- 既然`pull`镜像仍然是失败的,考虑到`gcr.io`是私有仓库,是否要通过`docker login gcr.io`先进行登录,利用[`gcloud`提供的鉴权信息登录](https://cloud.google.com/container-registry/docs/advanced-authentication#access_token)(access token是访问你仓库的token):`gcloud auth print-access-token | docker login -u oauth2accesstoken --password-stdin https://gcr.io/etcd-development/etcd`,登录成功,继续尝试`docker pull gcr.io/etc-development/etcd:v3.3`继续失败.

- 是不是我想多了?`docker pull gcr.io/etc-development/etcd:v3.3`失败是不是就是访问不了`gcr.io`地址的原因,查找`docker`代理,开始找到的是[`docker client`代理](https://docs.docker.com/network/proxy/),配置`~/.docker/config.json`,无效.

- 因为`docker client`是向指定的`Docker daemon`发起请求,执行相应的容器管理操作,也就说,最终的连接仍然是由`docker daemon`发起的,需要配置`docker daemon`的代理,参照[`docker daemon`的代理配置](https://docs.docker.com/config/daemon/systemd/#httphttps-proxy)搞定了代理,执行`docker pull gcr.io/etc-development/etcd:v3.3`成功!

- 总结:`gcloud`的配置仅仅针对google的云服务使用管理,和docker本身拉取没有一毛钱关系,因为`etcd`团队也是利用了google的镜像仓库,并且授权`gcr.io/etc-development/etcd:v3.3`给所有人访问,所以和鉴权也没有半毛钱关系.

- 写下这个过程是因为解决问题的坚持和过程会带来最终解决问题之后带来的成就感!