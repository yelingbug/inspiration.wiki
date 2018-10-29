* **SSL及其证书相关的基本概念**

>>>

> **SSL**：（Secure Socket Layer，安全套接字层），为Netscape所研发，用以保障在Internet上数据传输之安全，利用数据加密(Encryption)技术，可确保数据在网络上之传输过程中不会被截取。当前版本为3.0。它已被广泛地用于Web浏览器与服务器之间的身份认证和加密数据传输。
SSL协议位于TCP/IP协议与各种应用层协议之间，为数据通讯提供安全支持。SSL协议可分为两层： SSL记录协议（SSL Record Protocol）：它建立在可靠的传输协议（如TCP）之上，为高层协议提供数据封装、压缩、加密等基本功能的支持。 SSL握手协议（SSL Handshake Protocol）：它建立在SSL记录协议之上，用于在实际的数据传输开始前，通讯双方进行身份认证、协商加密算法、交换加密密钥等。

---

> **TLS**：(Transport Layer Security，传输层安全协议)，用于两个应用程序之间提供保密性和数据完整性。
TLS 1.0是IETF（Internet Engineering Task Force，Internet工程任务组）制定的一种新的协议，它建立在SSL 3.0协议规范之上，是SSL 3.0的后续版本，可以理解为SSL 3.1，它是写入了 RFC 的。该协议由两层组成： TLS 记录协议（TLS Record）和 TLS 握手协议（TLS Handshake）。较低的层为 TLS 记录协议，位于某个可靠的传输协议（例如 TCP）上面。

---

> **PKI**: 就是 Public Key Infrastructure 的缩写，翻译过来就是公开密钥基础设施。它是利用公开密钥技术所构建的，解决网络安全问题的，普遍适用的一种基础设施;是一种遵循既定标准的密钥管理平台,它能够为所有网络应用提供加密和数字签名等密码服务及所必需的密钥和证书管理体系。PKI既不是一个协议，也不是一个软件，它是一个标准，在这个标准之下发展出的为了实现安全基础服务目的的技术统称为PKI。可以说CA(认证中心)是PKI的核心，而数字证书是PKI的最基本元素，还有如apache等服务器、浏览器等客户端、银行等应用，都是pki的组件。

---

> **X.509标准**: "SSL证书"这个词是一个相对较大的概念，整个PKI体系中有很多SSL证书格式标准。PKI的标准规定了PKI的设计、实施和运营，规定了PKI各种角色的"游戏规则"，提供数据语法和语义的共同约定。x.509是PKI中最重要的标准，它定义了公钥证书的基本结构，可以说PKI是在X.509标准基础上发展起来的.

---

> **编码格式**:

> * **PEM**: Privacy Enhanced Mail,打开看文本格式,以"-----BEGIN..."开头, "-----END..."结尾,内容是BASE64编码.查看PEM格式证书的信息:`openssl x509 -in certificate.pem -text -noout`,Apache和*NIX服务器偏向于使用这种编码格式.
> * **DER**: Distinguished Encoding Rules,打开看是二进制格式,不可读.查看DER格式证书的信息:`openssl x509 -in certificate.der -inform der -text -noout`,Java和Windows服务器偏向于使用这种编码格式.

---

> 相关的文件扩展名

> * **CRT** - CRT应该是certificate的三个字母,其实还是证书的意思,常见于*NIX系统,有可能是PEM编码,也有可能是DER编码,大多数应该是PEM编码,相信你已经知道怎么辨别.

> * **CER** - 还是certificate,还是证书,常见于Windows系统,同样的,可能是PEM编码,也可能是DER编码,大多数应该是DER编码.

> * **KEY** - 通常用来存放一个公钥或者私钥,并非X.509证书,编码同样的,可能是PEM,也可能是DER.查看KEY的办法:`openssl rsa -in mykey.key -text -noout`,如果是DER格式的话,同理应该这样了:`openssl rsa -in mykey.key -text -noout -inform der`

> * **CSR** - Certificate Signing Request,即证书签名请求,这个并不是证书,而是向权威证书颁发机构获得签名证书的申请,其核心内容是一个公钥(当然还附带了一些别的信息),在生成这个申请的时候,同时也会生成一个私钥,私钥要自己保管好.做过iOS APP的朋友都应该知道是怎么向苹果申请开发者证书的吧.查看的办法:`openssl req -noout -text -in my.csr` (如果是DER格式的话照旧加上-inform der,这里不写了).

> * **PFX/P12** - predecessor of PKCS#12,对*nix服务器来说,一般CRT和KEY是分开存放在不同文件中的,但Windows的IIS则将它们存在一个PFX文件中,(因此这个文件包含了证书及私钥)这样会不会不安全？应该不会,PFX通常会有一个"提取密码",你想把里面的东西读取出来的话,它就要求你提供提取密码,PFX使用的时DER编码,如何把PFX转换为PEM编码？`openssl pkcs12 -in for-iis.pfx -out for-iis.pem -nodes`,这个时候会提示你输入提取代码. for-iis.pem就是可读的文本.生成pfx的命令类似这样:`openssl pkcs12 -export -in certificate.crt -inkey privateKey.key -out certificate.pfx -certfile CACert.crt`,其中CACert.crt是CA(权威证书颁发机构)的根证书,有的话也通过-certfile参数一起带进去.这么看来,PFX其实是个证书密钥库.

> * **JKS** - 即Java Key Storage,这是Java的专利,跟OpenSSL关系不大,利用Java的一个叫"keytool"的工具,可以将PFX转为JKS,当然了,keytool也能直接生成JKS,不过在此就不

---

> 证书编码的转换

> * **PEM转为DER**: `openssl x509 -in cert.crt -outform der -out cert.der`

> * **DER转为PEM**: `openssl x509 -in cert.crt -inform der -outform pem -out cert.pem`

> * (提示:要转换KEY文件也类似,只不过把x509换成rsa,要转CSR的话,把x509换成req...)

>>>

---

* **OpenSSL和Keytool**

>>>

先看一段[StackExchange](https://security.stackexchange.com)的解释:

> In short, they're both crypto key generation tools, but keytool has the additional feature of manipulating Java's preferred key storage file format, the KeyStore.

> Java strongly prefers to work with keys and certificates that are stored in a KeyStore (also called a TrustStore when it's only got certificates in it). It is possible, but not trivial, to get Java to work with straightforward PEM/CER/CRT/PKCS/etc files, so for all intents and purposes if you're coding crypto in Java you're going to use a KeyStore.

> Keytool is a tool that comes with Java that works with KeyStores - it can create KeyStores and manipulate keys and certificates inside them. It can also create keys and sign certificates. So it is both a key generation and a KeyStore-file-administration tool.

> OpenSSL works with standard formats (PEM/CER/CRT/PKCS/etc) but does not manipulate KeyStore files. It is possible to generate a key and/or certificate with OpenSSL, and then import that key/cert into a KeyStore using keytool, but you can't put the key/cert into the KeyStore directly using OpenSSL.

> (OpenSSL also has a wider array of functionality than keytool - performing symmetric encryption, acting as an SSL network client and server, handling more formats. It just doesn't happen to speak KeyStore.)

---

解释一下,`OpenSSL`和`Keytool`都是证书和密钥的工具,不过`Keytool`是Java用来操纵独有的存储格式,也就是`KeyStore`(一般是.jks格式文件保存).Java把密钥和证书都保存在`KeyStore`文件里(`TrustStore`也是,只是`TrustStore`仅保存证书),既能创建密钥和证书,也能签署证书.OpenSSL是SSL的一个实现库,但是不能操作`KeyStore`文件,主要和标准的文件格式(PEM/CER/CRT/PKCS/etc...)一起工作,但是能将证书和密钥通过Keytool导入到`KeyStore`中.

---

`Keytool`和`OpenSSL`生成的证书相互之间无法识别，`Keytool`生成的为`jks`文件，`OpenSSL`默认生成的为`PEM`格式文件。需要先转换成`pkcs12`格式，然后再使用对方的命令转换成需要的格式。



>>>

---


* **Java中keyStore与trustStore的概念及区别**

>>>

我们先看一段较官方的解释:

> trustStore and keyStore are used in context of setting up SSL connection in Java application between client and server. TrustStore and keyStore are very much similar in terms of construct and structure as both are managed by `keytool` command and represented by `KeyStore` programatically but they often confused Java programmer both beginners and intermediate alike. Only difference between trustStore and keyStore is what they store and there purpose. In SSL handshake purpose of <em>**trustStore is to verify credentials**</em> and <em>**purpose of keyStore is to provide credential**</em>. keyStore in Java stores private key and certificates corresponding to there public keys and require if you are SSL Server or SSL requires client authentication. TrustStore stores certificates from third party, your Java application communicate or certificates signed by CA(certificate authorities like Verisign, Thawte, Geotrust or GoDaddy) which can be used to identify third party. 

---

这里简单的翻译一下,trustStore和keyStore两者都是应用于Java网络应用程序中配置基于SSL的通讯连接,在结构上非常相似,也都是通过`keytool`命令来进行管理,在编程上都是通过`KeyStore`接口进行交互,容易混淆.区别在于两者的目的:在SSL握手协议中,`trustStore`的目的是客户端校验证书,用于客户端,`keyStore`的目的是服务端提供证书,用于服务端.如果是SSL服务器需要客户端鉴权,`keyStore`保存私钥和证书及其相应的公钥,`trustStore`保存的来自第三方的证书,这个证书可能是自签署或者被CA机构签署的证书.

---

再延伸一下,在基于SSL的Java应用程序中,`keyStore`和`trustStore`是通过`-Djavax.net.ssl.keyStore` and `-Djavax.net.ssl.trustStore`来配置的,分别用于构建`KeyManagers`和`TrustManagers`(SSLContext.init()),而`KeyManagers`和`TrustManagers`两者的区别也正是上面提到的`keyStore`和`trustStore`两者的区别:

> TrustManager: Determines whether the remote authentication credentials (and thus the connection) should be trusted.

> KeyManager: Determines which authentication credentials to send to the remote host.

参考解释:

> _The javax.net.ssl.keyStore and javax.net.ssl.trustStore parameters are the default parameters used to build KeyManagers and TrustManagers (respectively), then used to build an SSLContext which essentially contains the SSL/TLS settings to use when making an SSL/TLS connection via an SSLSocketFactory or an SSLEngine. These system properties are just where the default values come from, which is then used by SSLContext.getDefault(), itself used by SSLSocketFactory.getDefault() for example. (All of this can be customized via the API in a number of places, if you don't want to use the default values and that specific SSLContexts for a given purpose.)_

> _First and major difference between trustStore and keyStore is that trustStore is used by TrustManager and keyStore is used by KeyManager class in Java. KeyManager and TrustManager performs different job in Java, TrustManager determines whether remote connection should be trusted or not i.e. whether remote party is who it claims to and KeyManager decides which authentication credentials should be sent to the remote host for authentication during SSL handshake. if you are an SSL Server you will use private key during key exchange algorithm and send certificates corresponding to your public keys to client, this certificate is acquired from keyStore. On SSL client side, if its written in Java, it will use certificates stored in trustStore to verify identity of Server._


>>>

---

* **基于SSL的Java TCP/IP应用程序证书的生成和配置**

>>>

如果利用JSSE来构建基于SSL的TCP/IP应用程序,客户端和服务端都需要设置证书,证书可能是自签署证书,这个一般用于测试或者非生产应用;也可能是向根CA或者中间CA申请的具备信任资格的证书,用于生产应用,分别介绍这两种方式证书的具体实操方式.

* CA签发的证书.

> １.对一个组织或者个人开发者来说,首先需要向CA申请证书,申请证书需要向CA机构提交证书签名申请文件,生成证书签名申请(CSR):

>> 1. _**生成证书的密钥对**_:`keytool -genkey -keyalg RSA -keysize 1024 -dname “CN=www.yeling.net,OU=季叶林,O=季叶林,L=深圳市,ST=广东省,C=CN” -alias y.server -keypass 123456 -keystore y.server.jks -storepass 123456 -validity 365`.&nbsp;&nbsp;这里说明一下几个重要的地方,`CN=www.yeling.net`这里一定要换成你实际要部署的生产站点的域名，如果是在内网，就要用服务器的hostname，一定不可以用IP，否则，是无法建立SSL链接的。`OU=季叶林,O=季叶林`，这里可以替换成你自己的组织名称，或者公司名称。`-validity 365`这里声明证书有效期为1年。其他的参数参照`keytool`命令的官方说明文档.

>> 2. _**导出证书请求文件**_: `keytool -certreq -alias server -sigalg “SHA1withRSA” -file y.server.pem -keypass 123456 -keystore y.server.jks -storepass 123456`,生成一个`y.server.pem`就是给到CA机构的证书请求文件.

> ２.向CA机构申请签发设备证书,将上一步得到的`y.server.pem`证书发送给CA机构，CA机构会通过这个申请签发一张设备证书，最后我们会得到一个`.cer`的文件，比如`y.server.cer`。同时，我们要取得该CA公司的证书链，比如会有`CA_ROOT.cer`和`CA_CA.cer`，第一张为CA公司的根证书，第二张为CA公司的签名证书,因为CA也是存在根CA和中间CA,如果是中间CA,就会有这个中间CA的根证书(`CA_ROOT.cer`),及其这个中间CA的签名证书(`CA_CA.cer`).

> ３.将CA根证书导入服务器证书库:`keytool -import -alias CA_ROOT -keystore y.server.jks -trustcacerts -storepass 123456 -file CA_ROOT.cer`

> ４.将CA签名证书导入服务器证书库:`keytool -import -alias CA_CA -keystore y.server.jks -trustcacerts -storepass 123456 -file CA_CA.cer`

> ５.使用CA签发的证书导入我们自己生成的包含私钥的证书:`keytool -import -alias server -keystore y.server.jks -trustcacerts -storepass 123456 -file y.server.cer`

> ６.导出服务器证书:`keytool -export -alias server -storepass 123456 -file yeling.net.cer -keystore y.server.jks`

> ７.最终有两个文件：`y.server.jks`，是服务器证书库，存储了含有私钥的服务器证书，及其CA的证书链，这个就是主要的设备证书了,是放在服务器的SSL配置里面；还有一个是`yeling.net.cer`，这个是只包含服务器证书公钥的设备证书，是发放给用户，让用户放入自己的可信任库的。

---

> 如果是单向认证：

> 将上面服务端生成的`yeling.net.cer`导入到客户端自己的信任库里就结束了:`keytool -import -alias y.server -file yeling.net.cer -keystore y.client.jks(在启动Ｊａｖａ　ＳＳＬ客户端时候通过－Ｄjavax.net.ssl.trustStore的方式配置，也能将其导入到Ｊａｖａ默认的信任证书库$JAVA_HOME/jre/lib/security/cacerts，导入到默认库应该是不用增加这个参数，没有实践有待考证)`．

---

> 如果是双向认证：

> １.那就需要准备客户端证书:`keytool -genkey -v -alias client -keyalg RSA -storetype PKCS12 -keystore y.client.p12 -dname “CN=我是某个客户端,OU=www.yeling.net,L=Shenzhen,ST=Guangdong,C=cn” -storepass 123456 -keypass 123456 -validity 365`，得到一张p12的客户证书`y.client.p12`。

> ２.导出`.cer`格式的客户证书:`keytool -export -alias client -keystore y.client.p12 -storetype PKCS12 -storepass 123456 -rfc -file y.client.cer`得到`y.client.cer证书。

> ３.将客户端证书导入服务器的可信任证书库:`keytool -import -v -file y.client.cer -keystore y.servertrust.keystore -storepass 123456`，得到servertrust.keystore，这个是给服务器端用的。

> ４.将服务器证书导入客户端可信任证书库:`keytool -import -v -file yeling.net.cer -keystore y.clienttrust.keystore -storepass 123456`,得到`y.clienttrust.keystore`证书库，留着备用。同时，也可以同样的方法，把`CA_ROOT.cer`和`CA_CA.cer`导入。

---

> 以`TOMCAT`配置为例：

> １.把`y.server.jks`和`y.servertrust.keystore`文件放入一个目录假定为`ca`。

> ２.`TOMCAT`的server.xml文件，找到如下的内容
>> 
```xml
    <Connector port=”8443″ protocol=”HTTP/1.1″ SSLEnabled=”true”
               maxThreads=”150″ scheme=”https” secure=”true”
               clientAuth=”false” sslProtocol=”TLS” />
```
>> 修改为
```xml
    <Connector port=”8443″ protocol=”HTTP/1.1″ SSLEnabled=”true”
               maxThreads=”500″ scheme=”https” secure=”true”
               clientAuth=”true” sslProtocol=”TLS”
               keystoreFile=”ca/y.server.jks” keystorePass=”123456″
        truststoreFile=”ca/y.servertrust.keystore” truststorePass=”123456″/>
```

> ３.启动或者重启`TOMCAT`，在浏览器中导入`y.client.p12`的证书，然后，在地址栏输入`https://www.yeling.net:8443` ，就会弹出证书选择框，选择证书后，就可以使用SSL协议访问`TOMCAT`服务器了。

---

> 以Ｊａｖａ应用程序配置为例：

> 应用程序配置相对比较简单，只需要在生成的客户端程序中开始部分加入：

>>
```java
System.setProperty(“javax.net.ssl.keyStore”, “ca/y.client.p12″);
System.setProperty(“javax.net.ssl.keyStorePassword”, “123456″);
System.setProperty(“javax.net.ssl.keyStoreType”, “PKCS12″);
System.setProperty(“javax.net.ssl.trustStore”, “ca/y.clienttrust.keystore”);
System.setProperty(“javax.net.ssl.trustStorePassword”, “123456″);
System.setProperty(“javax.net.ssl.trustStoreType”, “JKS”);
```

> JVM会自动将证书提交给服务器验证，由于服务器证书也在我们的可信任库，也会自动信任服务器端的证书。

> 有一点要提醒的就是，客户端连接的时候，需要把连接的url修改为https的，如以JAX-WS的客户端为例：
>>
```java
URL url = new URL(“https://www.javastar.org:8443/WsPort.ws?wsdl”);
```

* 自签署证书

> 1.相对于ＣＡ签发的证书，自签署的就比较简单了．

> 2.生成密钥对：`keytool -genkeypair -alias icesslkey -keyalg RSA -validity 3650 -keystore icekeystore.jks`

> 3.验证生成的keystore文件：`keytool -list -v -keystore icekeystore.jks`

> 4.导出自签公钥证书：`keytool -export -alias icesslkey -keystore icekeystore.jks -rfc -file icecert.cer`

> 5.把生成的公钥证书icecert.cer导入到truststore中:`keytool -import -alias icesslkey -file icecert.cer  -keystore icetruststore.jks`

> 6.验证生成的truststore文件:`keytool -list -v -keystore icetruststore.jks`

> 7.ＴＯＭＣＡＴ和Ｊａｖａ应用程序的配置基本上和上面ＣＡ签发证书的配置类似．

>>>

---

* **OpenSSL生成CA根证书并使用这个根证书颁发服务端和客户端子证书**

>>>

1. 先确保系统中安装了OpenSSL.

2. 修改OpenSSL的配置.
  * 定位OpenSSL的配置文件openssl.cnf:`locate openssl.cnf`,如图，我这里的目录是`/etc/pki/tls/openssl.cnf`.
  ![ssl0](/uploads/77e7f1c007b8d4ea21fcceb0bf305111/ssl0.bmp)
  * 修改配置文件，修改其中的dir变量，重新设置SSL的工作目录：
  > ![ssl1](/uploads/8b53ef15617ed3ae2a106eeef11b4747/ssl1.png)
  * 由于配置文件中，dir变量下还有几个子文件夹需要用到，因此在自定义的文件夹下面也创建这几个文件夹或文件，它们是：
  ![ssl2](/uploads/7564180204bb3889da4f39753d239747/ssl2.png)[^1]
  * 生成证书之前，需要先生成一个随机数：`openssl rand -out private/.rand 1000`[^6]

3. 生成根证书.
  * 生成根证书私钥(pem文件).OpenSSL通常使用PEM（Privacy Enbanced Mail）格式来保存私钥，构建私钥的命令如下：`openssl genrsa -aes256 -out private/cakey.pem 1024`,如图:
  ![ssl3](/uploads/9f963fe3712e3a468e0309e38f9b9df4/ssl3.png)[^2]
  * 生成根证书签发申请文件(csr文件).使用上一步生成的私钥(pem文件)，生成证书请求文件(csr文件)：`openssl req -new -key private/cakey.pem -out private/ca.csr -subj "/C=CN/ST=myprovince/L=mycity/O=myorganization/OU=mygroup/CN=myname"`,如图:
  ![ssl4](/uploads/67f8d9d87b2b493b4b12f9b66f94e5eb/ssl4.png)[^3]
  * 自签发根证书(cer文件).csr文件生成以后，可以将其发送给CA认证机构进行签发，当然，这里我们使用OpenSSL对该证书进行自签发：`openssl x509 -req -days 365 -sha1 -extensions v3_ca -signkey private/cakey.pem -in private/ca.csr -out certs/ca.cer`,如图:
  ![ssl5](/uploads/5d168502239d90272e5843f040e8c036/ssl5.png)[^4]

4. 用根证书签发server端证书,和生成根证书的步骤类似，这里就不再介绍相同的参数了。
  * 生成服务端私钥: `openssl genrsa -aes256 -out private/server-key.pem 1024`
  * 生成证书请求文件: `openssl req -new -key private/server-key.pem -out private/server.csr -subj "/C=CN/ST=myprovince/L=mycity/O=myorganization/OU=mygroup/CN=myname"`
  * 使用根证书签发服务端证书: `openssl x509 -req -days 365 -sha1 -extensions v3_req -CA certs/ca.cer -CAkey private/cakey.pem -CAserial ca.srl -CAcreateserial -in private/server.csr -out certs/server.cer`[^5]

5. 用根证书签发client端证书,和签发server端的证书的过程类似，只是稍微改下参数而已。
  * 生成客户端私钥: `openssl genrsa -aes256 -out private/client-key.pem 1024`
  * 生成证书请求文件: `openssl req -new -key private/client-key.pem -out private/client.csr -subj "/C=CN/ST=myprovince/L=mycity/O=myorganization/OU=mygroup/CN=myname"`
  * 使用根证书签发客户端证书: `openssl x509 -req -days 365 -sha1 -extensions v3_req -CA certs/ca.cer -CAkey private/cakey.pem -CAserial ca.srl -in private/client.csr -out certs/client.cer`(需要注意的是，上方签发服务端证书时已经使用-CAcreateserial生成过ca.srl文件，因此这里不需要带上这个参数了。)
  * 至此，我们已经使用OpenSSL自签发了一个CA证书ca.cer，并用这个CA证书签发了server.cer和client.cer两个子证书了：![ssl8](/uploads/59599fd9817694afc7065e74c609ec11/ssl8.png)


>>>

---

* **SSL/TLS握手过程**

>>>

![ssl9](/uploads/e9d117ce43dae219304e39106cd18ad8/ssl9.jpg)

* **Client Hello**

> 握手第一步是客户端向服务端发送 Client Hello 消息，这个消息里包含了一个客户端生成的随机数 Random1、客户端支持的加密套件（Support Ciphers）和 SSL Version 等信息。通过 Wireshark 抓包，我们可以看到如下信息：

![ssl10](/uploads/bded3603e3871f614678bdf02f1864ae/ssl10.jpg)


* **Server Hello**

> 第二步是服务端向客户端发送 Server Hello 消息，这个消息会从 Client Hello 传过来的 Support Ciphers 里确定一份加密套件，这个套件决定了后续加密和生成摘要时具体使用哪些算法，另外还会生成一份随机数 Random2。注意，至此客户端和服务端都拥有了两个随机数（Random1+ Random2），这两个随机数会在后续生成对称秘钥时用到。

![ssl11](/uploads/13a8366ea0657c3d90b94fbee86e970c/ssl11.jpg)

* **Certificate**

> 这一步是服务端将自己的证书下发给客户端，让客户端验证自己的身份，客户端验证通过后取出证书中的公钥。

![ssl12](/uploads/fa29318b6412c0a1bd27e601e8044533/ssl12.jpg)

* **Server Key Exchange**

> 如果是DH算法，这里发送服务器使用的DH参数。RSA算法不需要这一步。

![ssl13](/uploads/66aca83cdfaea1f44dbd1be9731772a2/ssl13.jpg)

* **Certificate Request**

> Certificate Request 是服务端要求客户端上报证书，这一步是可选的，对于安全性要求高的场景会用到。

![ssl14](/uploads/c68cebdfa80160b7895e6a4b9cb8345b/ssl14.jpg)

* **Server Hello Done**

> Server Hello Done 通知客户端 Server Hello 过程结束。

![ssl15](/uploads/96573b7c5ee8d2e01b13544bf547f807/ssl15.jpg)

* **Certificate Verify**

> 客户端收到服务端传来的证书后，先从 CA 验证该证书的合法性，验证通过后取出证书中的服务端公钥，再生成一个随机数 Random3，再用服务端公钥非对称加密 Random3 生成 PreMaster Key。

* **Client Key Exchange**

> 上面客户端根据服务器传来的公钥生成了 PreMaster Key，Client Key Exchange 就是将这个 key 传给服务端，服务端再用自己的私钥解出这个 PreMaster Key 得到客户端生成的 Random3。至此，客户端和服务端都拥有 Random1 + Random2 + Random3，两边再根据同样的算法就可以生成一份秘钥，握手结束后的应用层数据都是使用这个秘钥进行对称加密。为什么要使用三个随机数呢？[^7]这是因为 SSL/TLS 握手过程的数据都是明文传输的，并且多个随机数种子来生成秘钥不容易被暴力破解出来。客户端将 PreMaster Key 传给服务端的过程如下图所示：

![ssl16](/uploads/089fdc834aad3e9d6433651159a64f2a/ssl16.jpg)

* **Change Cipher Spec(Client)**

> 这一步是客户端通知服务端后面再发送的消息都会使用前面协商出来的秘钥加密了，是一条事件消息。

![ssl17](/uploads/92601d58e0e10209fb1414d4cd8aeed8/ssl17.jpg)

* **Encrypted Handshake Message(Client)**

> 这一步对应的是 Client Finish 消息，客户端将前面的握手消息生成摘要再用协商好的秘钥加密，这是客户端发出的第一条加密消息。服务端接收后会用秘钥解密，能解出来说明前面协商出来的秘钥是一致的。

![ssl18](/uploads/0dd90ba385d834f0a0fc5f0f16fdb9cc/ssl18.jpg)

* **Change Cipher Spec(Server)**

> 这一步是服务端通知客户端后面再发送的消息都会使用加密，也是一条事件消息。

* **Encrypted Handshake Message(Server)**

> 这一步对应的是 Server Finish 消息，服务端也会将握手过程的消息生成摘要再用秘钥加密，这是服务端发出的第一条加密消息。客户端接收后会用秘钥解密，能解出来说明协商的秘钥是一致的。

![ssl19](/uploads/c31678fb7cdb7525f714b305eb8a7417/ssl19.jpg)

>>>

---

* **PreMaster/Master Secret(Key)计算**

>>>

上节提到了两个明文传输的随机数,客户端生成的随机数假定为`random_C`和服务端生成的随机数假定为`random_S`,与通过加密在服务器和客户端之间交换的`Pre-master`，三个参数作为密钥协商的基础,这里说明密钥协商的基本计算过程以及通信过程中的密钥使用。

**_密钥计算_**

![ssl20](/uploads/9900ce1000c9a31c7cbf58ef5448c515/ssl20.png)

1. 客户端采用 RSA 或 Diffie-Hellman 等加密算法生成 Pre-master;
2. Pre-master 结合 random client 和 random server 两个随机数通过 PseudoRandomFunction(PRF)计算得到 Master secret;
3. Master secret 结合 random client 和 random server 两个随机数通过迭代计算得到 Key material;

重点解释:
* PreMaster secret 前两个字节是 TLS 的版本号，这是一个比较重要的用来核对握手数据的版本号，因为在 Client Hello 阶段，客户端会发送一份加密套件列表和当前支持的 SSL/TLS 的版本号给服务端，而且是使用明文传送的，如果握手的数据包被破解之后，攻击者很有可能串改数据包，选择一个安全性较低的加密套件和版本给服务端，从而对数据进行破解。所以，服务端需要对密文中解密出来对的 PreMaster 版本号跟之前 Client Hello 阶段的版本号进行对比，如果版本号变低，则说明被串改，则立即停止发送任何消息。(copy)
* 不管是客户端还是服务器，都需要随机数，这样生成的密钥才不会每次都一样。由于 SSL 协议中证书是静态的，因此十分有必要引入一种随机因素来保证协商出来的密钥的随机性。
* 对于 RSA 密钥交换算法来说，pre-master-key 本身就是一个随机数，再加上 hello 消息中的随机，三个随机数通过一个密钥导出器最终导出一个对称密钥。
* pre master 的存在在于 SSL 协议不信任每个主机都能产生完全随机的随机数，如果随机数不随机，那么 pre master secret 就有可能被猜出来，那么仅适用 pre master secret 作为密钥就不合适了，因此必须引入新的随机因素，那么客户端和服务器加上 pre master secret 三个随机数一同生成的密钥就不容易被猜出了，一个伪随机可能完全不随机，可是三个伪随机就十分接近随机了，每增加一个自由度，随机性增加的可不是一。
* Master secret是有系列的hash值组成的，它将作为数据加解密相关的secret的Key Material。Master secret最终解析出来的数据如下：
![ssl21](/uploads/bcf704dcb1c3147e1c10bf2707aee49f/ssl21.png)
其中，write MAC key，就是session secret或者说是session key。Client write MAC key是客户端发数据的session secret，Server write MAC secret是服务端发送数据的session key。MAC(Message Authentication Code)，是一个数字签名，用来验证数据的完整性，可以检测到数据是否被串改。关于MAC的工作原理详见MAC。
* 在所有的握手阶段都完成之后，就可以开始传送应用数据了。应用数据在传输之前，首先要附加上MAC secret，然后再对这个数据包使用write encryption key进行加密。在服务端收到密文之后，使用Client write encryption key进行解密，客户端收到服务端的数据之后使用Server write encryption key进行解密，然后使用各自的write MAC key对数据的完整性包括是否被串改进行验证。

**_密钥使用_**
*  mac key、encryption key 和 IV 是一组加密元素，分别被客户端和服务器使用，但是这两组元素都被两边同时获取;
* 客户端使用 client 组元素加密数据，服务器使用 client 元素解密;服务器使用 server 元素加密，client 使用 server 元素解密;
* 双向通信的不同方向使用的密钥不同，破解通信至少需要破解两次;
* encryption key 用于对称加密数据;
* IV 作为很多加密算法的初始化向量使用，具体可以研究对称加密算法;
* Mac key 用于数据的完整性校验;

**_数据加密通信过程_**

* 对应用层数据进行分片成合适的 block;
* 为分片数据编号，防止重放攻击;
* 使用协商的压缩算法压缩数据;
* 计算 MAC 值和压缩数据组成传输数据;
* 使用 client encryption key 加密数据，发送给服务器 server;
* server 收到数据之后使用 client encrytion key 解密，校验数据，解压缩数据，重新组装。
* 注：MAC值的计算包括两个 Hash 值：client Mac key 和 Hash (编号、包类型、长度、压缩数据)。

>>>

---

* **MAC和HMAC**

>>>

ＴＬＳ的握手协议中使用ＨＭＡＣ算法来保证客服两端握手过程中传递的消息不被篡改，说到ＨＭＡＣ，那就不能不说ＭＡＣ，ＨＭＡＣ建立在ＨＭＡＣ的基础之上，两者有所区别，这里借用一段通俗易懂的描述并尝试翻译帮助理解(直接在原文下面附加翻译)．

> The idea behind MAC is I compute a cryptographic hash function, perhaps MD5 or SHA-1, over both the block of data that 

> _ＭＡＣ基于一个诸如ＭＤ５或者ＳＨＡ－１等哈希函数对要发送的数据及其共享的密钥进行哈希计算，然后将原始数据连同哈希计算后的数据一起传送给对方，对方_

> I want to send, and a secret key that we share. I then transmit the block of data and the hash to you. You append the same 

> _拿到数据再使用共享的密钥使用相同的哈希函数进行哈希计算，如果相同，证明数据没有被破坏，公式：ＭＡＣ＝Ｈ（ｋｅｙ｜｜ｍｅｓｓａｇｅ），这个公式里，_

> shared secret key to the block of data and compute the same hash function. If you get the same hash result as I transmitted, 

> _H代表哈希函数，｜｜代表连接，ｋｅｙ就是我们的共享密钥，ｍｅｓｓａｇｅ代表我们要发送的数据．_

> then the message was not corrupted, and it came from someone who knew the shared secret—presumably me. Mathematically we can write

> **MAC = H(key || message)**

> In this formula, H denotes our cryptographic hash function (MD5, SHA1, etc.); || denotes concatenation; key is our shared secret; and message is the block of data we want to send.

> What’s wrong with MAC? Well, it turns out a lot of people have spent a lot of time figuring out ways to change the data in a message but have it have the same resulting hash function. In particular, it turns out that if:

> _那么问题在什么地方呢？很多人花了很多时间想办法改变原始数据，希望得到相同的结果，想办法证明：**Ｈ（ｍｅｓｓａｇｅ１）＝＝Ｈ（ｍｅｓｓａｇｅ２），_

> H(message1) == H(message2)，Then this is also true: H(key || message1) == H(key || message2)

> By its very nature, a hash function has collisions such that multiple messages hash to the same value. The problem here is someone can modify the message without knowing the key, give it to you, and it appears to be from me.

> _自然**Ｈ（ｋｅｙ｜｜ｍｅｓｓａｇｅ１）＝＝Ｈ（ｋｅｙ｜｜ｍｅｓｓａｇｅ２）也就成立了，遗憾的时候这种可能性是存在的，这个就是哈希碰撞，也就是说，_

> _相同的哈希函数针对不同的数据有可能会得到相同的结果．_

> HMAC solves this problem by using the following construction:HMAC = H(key1 || H(key2 || message))

> _而HMAC解决了这个问题，即**ＨＭＡＣ＝Ｈ（ｋｅｙ１｜｜Ｈ（ｋｅｙ２｜｜ｍｅｓｓａｇｅ２））**_

> No known attack allows an attacker to modify the message and have the same HMAC value without knowing key1 and key2 values.

> _ＨＭＡＣ也是利用哈希函数，不过是通过两个不同的key来生成(通过两次hash两个不同的key来生成)，见公式，目前还没有发现有任何的方法来产生碰撞。_

>>>

---

* **SSLEngine开发**

>>>

**SSLEngine的开发来自一下两篇文章的摘录和整理：**

* _[SSLEngine API](https://docs.oracle.com/javase/7/docs/api/javax/net/ssl/SSLEngine.html)_
* _[JSSE Reference Guide](https://docs.oracle.com/javase/8/docs/technotes/guides/security/jsse/JSSERefGuide.html)_
* _[SSL NIO explanation on Orelly](http://www.onjava.com/pub/a/onjava/2004/11/03/ssl-nio.html)_

**SSLEngine的目的和SSLSocket的区别：**

> The SSLSocket class provides much of the same security functionality, but all of the inbound and outbound data is automatically transported using the underlying Socket, which by design uses a blocking model. While this is appropriate for many applications, this model does not provide the scalability required by large servers.

> The primary distinction of an SSLEngine is that it operates on inbound and outbound byte streams, independent of the transport mechanism. It is the responsibility of the SSLEngine user to arrange for reliable I/O transport to the peer. By separating the SSL/TLS abstraction from the I/O transport mechanism, the SSLEngine can be used for a wide variety of I/O types, such as non-blocking I/O (polling), selectable non-blocking I/O, Socket and the traditional Input/OutputStreams, local ByteBuffers or byte arrays, future asynchronous I/O models , and so on.

主要的意思就是SSLEngine的目的是独立于具体的传输机制的实现，将SSL/TLS抽象和I/O传输层剥离，仅操作inbound/outbound出入数据流，并负责SSL握手数据和应用程序数据的编解码，底层可以使用不同的I/O传输实现，比如非阻塞的polling实现，非阻塞的selectable实现，Socket或者传统的输入输出流，基于ByteBuffers或者字节数组等．相比较于SSLSocket，SSLSocket也提供了相同的安全功能，但是数据流是和底层的Socket绑定在一起，并且基于阻塞模式，在需要大型服务集群的弹性伸缩场景中，不太适合．

---

**SSLEngine的五个阶段(原文不复杂不翻译了)：**

1. Creation - The SSLEngine has been created and initialized, but has not yet been used. During this phase, an application may set any SSLEngine-specific settings (enabled cipher suites, whether the SSLEngine should handshake in client or server mode, and so on). Once handshaking has begun, though, any new settings (except client/server mode, see below) will be used for the next handshake.
2. Initial Handshake - The initial handshake is a procedure by which the two peers exchange communication parameters until an SSLSession is established. Application data can not be sent during this phase.
Application Data - Once the communication parameters have been established and the handshake is complete, application data may flow through the SSLEngine. Outbound application messages are encrypted and integrity protected, and inbound messages reverse the process.
3. Rehandshaking - Either side may request a renegotiation of the session at any time during the Application Data phase. New handshaking data can be intermixed among the application data. Before starting the rehandshake phase, the application may reset the SSL/TLS communication parameters such as the list of enabled ciphersuites and whether to use client authentication, but can not change between client/server modes. As before, once handshaking has begun, any new SSLEngine configuration settings will not be used until the next handshake.
4. Closure - When the connection is no longer needed, the application should close the SSLEngine and should send/receive any remaining messages to the peer before closing the underlying transport mechanism. Once an engine is closed, it is not reusable: a new SSLEngine must be created.

---

**创建SSLEngine的代码片段：**
```java
import javax.net.ssl.*;
import java.security.*;

// Create and initialize the SSLContext with key material
char[] passphrase = "passphrase".toCharArray();

// First initialize the key and trust material
KeyStore ksKeys = KeyStore.getInstance("JKS");
ksKeys.load(new FileInputStream("testKeys"), passphrase);
KeyStore ksTrust = KeyStore.getInstance("JKS");
ksTrust.load(new FileInputStream("testTrust"), passphrase);

// KeyManagers decide which key material to use
KeyManagerFactory kmf = KeyManagerFactory.getInstance("SunX509");
kmf.init(ksKeys, passphrase);

// TrustManagers decide whether to allow connections
TrustManagerFactory tmf = TrustManagerFactory.getInstance("SunX509");
tmf.init(ksTrust);

sslContext = SSLContext.getInstance("TLS");
sslContext.init(kmf.getKeyManagers(), tmf.getTrustManagers(), null);

// Create the engine
SSLEngine engine = sslContext.createSSLengine(hostname, port);

// Use as client
engine.setUseClientMode(true);
```
通过SSLContext创建SSLEngine，而SSLContext对象初始化的前提是要提供keyStore和trustStore．

```java
void doHandshake(SocketChannel socketChannel, SSLEngine engine,ByteBuffer myNetData, ByteBuffer peerNetData) throws Exception{
 // Create byte buffers to use for holding application data
 int appBufferSize = engine.getSession().getApplicationBufferSize();
 ByteBuffer myAppData = ByteBuffer.allocate(appBufferSize);
 ByteBuffer peerAppData = ByteBuffer.allocate(appBufferSize);
 // Begin handshake
 engine.beginHandshake();
 SSLEngineResult.HandshakeStatus hs = engine.getHandshakeStatus();
 // Process handshaking message
 while (hs != SSLEngineResult.HandshakeStatus.FINISHED &&
  hs != SSLEngineResult.HandshakeStatus.NOT_HANDSHAKING) {
  switch (hs) {
   case NEED_UNWRAP:
    // Receive handshaking data from peer
    if (socketChannel.read(peerNetData) < 0) {
     // Handle closed channel
    }
    // Process incoming handshaking data
    peerNetData.flip();
    SSLEngineResult res = engine.unwrap(peerNetData, peerAppData);
    peerNetData.compact();
    hs = res.getHandshakeStatus();
    // Check status
    switch (res.getStatus()) {
     case OK :
      // Handle OK status
      break;
     // Handle other status: BUFFER_UNDERFLOW, BUFFER_OVERFLOW, CLOSED
     ...
    }
    break;
   case NEED_WRAP :
    // Empty the local network packet buffer.
    myNetData.clear();
    // Generate handshaking data
    res = engine.wrap(myAppData, myNetData);
    hs = res.getHandshakeStatus();
    // Check status
    switch (res.getStatus()) {
     case OK :
      myNetData.flip();
      // Send the handshaking data to peer
      while (myNetData.hasRemaining()) {
       if (socketChannel.write(myNetData) < 0) {
        // Handle closed channel
       }
      }
      break;
     // Handle other status: BUFFER_OVERFLOW, BUFFER_UNDERFLOW, CLOSED
     ...
    }
    break;
   case NEED_TASK :
    // Handle blocking tasks
    break;
   // Handle other status: // FINISHED or NOT_HANDSHAKING
   ...
  }
 }
 // Processes after handshaking
 ...
}
```

---

**SSLEngine出入数据流的移动是通过最重要的`wrap()`和`unwrap()`两个方法进行的**

这两个方法的原型：
```java
public SSLEngineResult wrap(ByteBuffer src/*net data*/, ByteBuffer dst/*app data*/) throws SSLException;
public SSLEngineResult unwrap(ByteBuffer src/*net data*/, ByteBuffer dst/*app data*/) throws SSLException;
```

* _(摘录再官方的ＡＰＩ解释：)_

> Data moves through the engine by calling wrap() or unwrap() on outbound or inbound data, respectively. Depending on the state of the SSLEngine, a wrap() call may consume application data from the source buffer and may produce network data in the destination buffer. The outbound data may contain application and/or handshake data. A call to unwrap() will examine the source buffer and may advance the handshake if the data is handshaking information, or may place application data in the destination buffer if the data is application. The state of the underlying SSL/TLS algorithm will determine when data is consumed and produced.

> Calls to wrap() and unwrap() return an SSLEngineResult which indicates the status of the operation, and (optionally) how to interact with the engine to make progress.

> The SSLEngine produces/consumes complete SSL/TLS packets only, and does not store application data internally between calls to wrap()/unwrap(). Thus input and output ByteBuffers must be sized appropriately to hold the maximum record that can be produced. Calls to SSLSession.getPacketBufferSize() and SSLSession.getApplicationBufferSize() should be used to determine the appropriate buffer sizes. The size of the outbound application data buffer generally does not matter. If buffer conditions do not allow for the proper consumption/production of data, the application must determine (via SSLEngineResult) and correct the problem, and then try the call again.

> 上面一段的意思就是，依赖于SSLEngine运行中的状态，`wrap()`负责从应用程序层(源buffer)消费数据并生成网络层数据(目的buffer)，数据可能是应用程序数据或者握手协议数据；`unwrap()`对握手数据检查源buffer并推进完成握手，对应用程序数据将其放入到目的buffer，SSL/TLS的状态决定什么时候数据被消费或者生成．

* _(上面的解释可能比较晦涩，摘录在ORELLY的解释比较容易理解：)_

> SSLEngine.wrap() receives plaintext data from the application and encrypts it. It may also generate handshake data, if a handshake is in progress. The result, containing both encrypted application data and handshake data, is given back to the application in order to be sent to the peer. On the opposite direction, SSLEngine.unwrap() processes data read from the network, which may include handshake and encrypted application data. The handshake data is used to update the internal state of the SSLEngine and the application data is decrypted and passed to the application. As a result of this behavior, a typical application will have the following four buffers:

>> _**inNetData**_：Stores data received directly from the network. This consists of encrypted data and handshake information. This buffer is filled with data read from the socket and emptied by SSLEngine.unwrap().

>> _**inAppData**_：Stores decrypted data received from the peer. This buffer is filled by SSLEngine.unwrap() with decrypted application data and emptied by the application.

>> _**outAppData**_：Stores decrypted application data that is to be sent to the other peer. The application fills this buffer, which is then emptied by SSLEngine.wrap().

>> _**outNetData**_：Stores data that is to be sent to the network, including handshake and encrypted application data. This buffer is filled by SSLEngine.wrap() and emptied by writing it to the network.

> The buffers must be carefully managed, so that when wrap() and unwrap() are called, there is enough data to process and enough space to store the generated data. To help with this task, those methods return an instance of SSLEngineResult, containing information about the overall status of the engine and about the handshake status.

> The overall status information is used to notify the developer of the result of the last operation attempted by the engine. It can take the following values:

>> _**BUFFER_OVERFLOW**_：There is not enough space on the output buffer to write all of the data that would be generated by the method. The application should free some space on the out buffer.

>> _**BUFFER_UNDERFLOW**_：There is not enough data on the input buffer to perform the operation. The application should read more data from the network. As far as I understood, this result happens only in calls to unwrap(). The SSL/TLS protocol is packet-based and unwrap() can only operate on full packets. If the input buffer does not contain a full packet, unwrap() will return this result. In a call to wrap(), the SSLEngine is able to create a SSL/TLS packet with whatever data is available on the input buffer, so it should never complain about a buffer underflow.

>> _**CLOSED**_：The SSLEngine is CLOSED. This instance can no longer be used.

>> _**OK**_：The operation was performed successfully. Some data was either consumed or produced, or both.

> The handshake status is used to inform about any handshake that may be in progress. It can be one of the following:

>> _**FINISHED**_：The last operation terminated the handshake.

>> _**NEED_TASK**_：A lengthy task must be performed in order to continue the handshake. see **[Handling Lengthy Operations]**.

>> _**NEED_UNWRAP**_：unwrap() must be called to proceed with the handshake.

>> _**NEED_WRAP**_：wrap() must be called to proceed with the handshake.

>> _**NOT_HANDSHAKING**_：No handshake is in progress.

> **Handling Lengthy Operations**：Before giving an example of a handshake sequence, it is necessary to explain the NEED_TASK status. During handshake, the SSL/TLS protocol often needs to perform operations that block or that take a long time to complete. In most situations, this corresponds to the generation of session keys, but in more complex scenarios, it may involve asking for a password from the user or validating a certificate with a remote server. In non-blocking IO models, these operations cannot be performed in the same thread that is used to service IO requests, since it would block all other connections serviced by that thread. Therefore, the SSLEngine supports a mechanism to delegate these tasks to external threads. When such a lengthy task must be performed, the NEED_TASK status is returned. The developer must then call the method SSLEngine.getDelegatedTask() to obtain an instance of Runnable that encapsulates the task and then executes it in the most suitable way. Some of the more common possibilities are executing it synchronously in the IO thread, or asynchronously, either in a thread pool or in a new thread. The following code shows how to execute the tasks in a separate thread using the new java.util.concurrent package:
```java
Executor exec = 
  Executors.newSingleThreadExecutor();
if (res.getHandshakeStatus() == 
  SSLEngineResult.HandshakeStatus.NEED_TASK) {
  Runnable task;
  while ((task=engine.getDelegatedTask()) != null)
  {
    exec.execute(task);
  }
}
```

![sslEngineBuffers](/uploads/32a5f14878764eadb5902da33deb1583/sslEngineBuffers.gif)

---

**结合自上图来段unwrap()的处理代码解释其中的两个状态**

> For example, unwrap() will return a SSLEngineResult.Status.BUFFER_OVERFLOW result if the engine determines that there is not enough destination buffer space available. Applications should call SSLSession.getApplicationBufferSize() and compare that value with the space available in the destination buffer, enlarging the buffer if necessary. Similarly, if unwrap() were to return a SSLEngineResult.Status.BUFFER_UNDERFLOW, the application should call SSLSession.getPacketBufferSize() to ensure that the source buffer has enough room to hold a record (enlarging if necessary), and then obtain more inbound data.

```java
SSLEngineResult r = engine.unwrap(peerNetData, peerAppData);
   switch (r.getStatus()) {//unwrap()可能返回BUFFER_OVERFLOW/BUFFER_UNDERFLOW两种状态
   BUFFER_OVERFLOW://说明输出buffer(这里就是peerAppData)不够空间容纳数据，需要清理或者增加目的buffer的buffer(这里就是peerAppData)，然后重试
       // Could attempt to drain the dst buffer of any already obtained
       // data, but we'll just increase it to the size needed.
       int appSize = engine.getSession().getApplicationBufferSize();
       ByteBuffer b = ByteBuffer.allocate(appSize + peerAppData.position());
       peerAppData.flip();
       b.put(dst);
       peerAppData = b;
       // retry the operation.
       break;
   BUFFER_UNDERFLOW://说明输入buffer(这里就是peerNetData)不够数据,需要从网络peer获取更多数据，然后重试
       int netSize = engine.getSession().getPacketBufferSize();
       // Resize buffer if needed.
       if (netSize > peerAppData.capacity()) {
           ByteBuffer b = ByteBuffer.allocate(netSize);
           peerNetData.flip();
           b.put(peerNetData);
           peerNetData = b;
       }
       // Obtain more inbound network data for src,
       // then retry the operation.
       break;
   // other cases: CLOSED, OK.
   }
```

---

**SSL会话例子**

Now I'll describe part of a typical SSL client session. A client is responsible for initiating the handshake sequence by sending a hello message to the server. To do so, the SSLEngine must be put in client mode and the handshake initiated. This is done with the following code:
```java
sslEngine.setUseClientMode(true);
sslEngine.beginHandshake();
```
The server does the same, but initializing the engine to server mode:
```java
sslEngine.setUseClientMode(false);
sslEngine.beginHandshake();
```
The client then calls wrap() to generate the initial handshake message. The result of this call will typically be:
```
Status = OK HandshakeStatus = NEED_UNWRAP
bytesConsumed = 0 bytesProduced = 100
```
The operation was performed correctly, but now the engine is waiting for an unwrap() to proceed with the handshake. Also notice that a message of 100 bytes was produced, although no data was consumed. This is the engine generating the hello message. Suppose we try to call unwrap() without having read enough data. The result would be:
```
Status = BUFFER_UNDERFLOW HandshakeStatus = NEED_UNWRAP
bytesConsumed = 0 bytesProduced = 0
```
It consists in a complaint about a buffer underflow, which is how the engine asks for more data in the input buffer. After reading enough data from the network, the result of a call to unwrap() is the following:
```
Status = OK HandshakeStatus = NEED_TASK
bytesConsumed = 701 bytesProduced = 0
```
This time no data was produced, but the data read from the network was consumed. Before proceeding, the engine must perform some lengthy task (most likely, it needs to generate the session keys). The developer must execute all pending tasks, call wrap(), and then send the result to the other peer.

The handshake goes on for a few more messages until finishing with the following result:
```
Status = OK HandshakeStatus = FINISHED
bytesConsumed = 37 bytesProduced = 0
```
With the handshake finished, the SSLEngine is finally ready to process application data.

To close the connection the user must first inform the SSLEngine that there is no more application data to be sent and, therefore, the session should be terminated. This is done by calling SSLEngine.closeOutbound(). After this, a call to wrap() will generate a close message that must be sent to the other peer. A well-behaved program should wait for the answer to this message, but the SSL/TLS specification says that it is acceptable to close the socket after sending the initial close message. And, typically, this is the easiest solution. After being closed, an SSLEngine cannot be reused.


>>>

---

[^1]: **certs** - <em>存放已颁发的证书</em>;&nbsp;&nbsp;&nbsp;**newcerts** - <em>存放CA指令生成的新证书</em>;&nbsp;&nbsp;&nbsp;**private** - <em>存放私钥</em>;&nbsp;&nbsp;&nbsp;**crl** - <em>存放已吊销的整数</em>;&nbsp;&nbsp;&nbsp;**index.txt** - <em>OpenSSL定义的已签发证书的文本数据库文件，这个文件通常在初始化的时候是空的</em>;&nbsp;&nbsp;&nbsp;**serial** - <em>证书签发时使用的序列号参考文件，该文件的序列号是以16进制格式进行存放的，该文件必须提供并且包含一个有效的序列号</em>.
[^2]: 该命含义如下：&nbsp;&nbsp;&nbsp;**genrsa** - <em>使用RSA算法产生私钥</em>;&nbsp;&nbsp;&nbsp;**-aes256** - <em>使用256位密钥的AES算法对私钥进行加密</em>;&nbsp;&nbsp;&nbsp;**-out** - <em>输出文件的路径</em>;&nbsp;&nbsp;&nbsp;**1024** - <em>指定私钥长度</em>.
[^3]: 该命令含义如下：&nbsp;&nbsp;&nbsp;**req** - <em>执行证书签发命令</em>;&nbsp;&nbsp;&nbsp;**-new** - <em>新证书签发请求</em>;&nbsp;&nbsp;&nbsp;**-key** - <em>指定私钥路径</em>;&nbsp;&nbsp;&nbsp;**-out** - <em>输出的csr文件的路径</em>;&nbsp;&nbsp;&nbsp;**-subj** - <em>证书相关的用户信息(subject的缩写)</em>.
[^4]: 该命令的含义如下：&nbsp;&nbsp;&nbsp;**x509 - <em>生成x509格式证书</em>;&nbsp;&nbsp;&nbsp;**-req** - <em>输入csr文件</em>;&nbsp;&nbsp;&nbsp;**-days** - <em>证书的有效期（天）</em>;&nbsp;&nbsp;&nbsp;**-sha1** - <em>证书摘要采用sha1算法</em>;&nbsp;&nbsp;&nbsp;**-extensions** - <em>按照openssl.cnf文件中配置的v3_ca项添加扩展</em>;&nbsp;&nbsp;&nbsp;**-signkey** - <em>签发证书的私钥</em>;&nbsp;&nbsp;&nbsp;**-in** - <em>要输入的csr文件</em>;&nbsp;&nbsp;&nbsp;**-out** - <em>输出的cer证书文件</em>.
[^5]: 这里有必要解释一下这几个参数：&nbsp;&nbsp;&nbsp;**-CA** - <em>指定CA证书的路径</em>;&nbsp;&nbsp;&nbsp;**-CAkey** - <em>指定CA证书的私钥路径</em>;&nbsp;&nbsp;&nbsp;**-CAserial** - <em>指定证书序列号文件的路径</em>;&nbsp;&nbsp;&nbsp;**-CAcreateserial** - <em>表示创建证书序列号文件(即上方提到的serial文件)，创建的序列号文件默认名称为-CA，指定的证书名称后加上.srl后缀</em>.**注意**：<em>这里指定的-extensions的值为v3_req，在OpenSSL的配置中，v3_req配置的basicConstraints的值为CA:FALSE，如图：</em>![ssl6](/uploads/8751f6f8900d58ffbbeb06518eb3fd85/ssl6.png).<em>而前面生成根证书时，使用的-extensions值为v3_ca，v3_ca中指定的basicConstraints的值为CA:TRUE，表示该证书是颁发给CA机构的证书，如图：</em>![ssl7](/uploads/dd9f0d29e3cbe94a0be2c6b50096ca13/ssl7.png), <em>在x509指令中，有多重方式可以指定一个将要生成证书的序列号，可以使用set_serial选项来直接指定证书的序列号，也可以使用-CAserial选项来指定一个包含序列号的文件。所谓的序列号是一个包含一个十六进制正整数的文件，在默认情况下，该文件的名称为输入的证书名称加上.srl后缀，比如输入的证书文件为ca.cer，那么指令会试图从ca.srl文件中获取序列号，可以自己创建一个ca.srl文件，也可以通过-CAcreateserial选项来生成一个序列号文件。</em>
[^6]: 该命令含义如下：&nbsp;&nbsp;&nbsp;**rand** - <em>生成随机数</em>;&nbsp;&nbsp;&nbsp;**-out** - <em>指定输出文件</em>;&nbsp;&nbsp;&nbsp;**1000** - <em>指定随机数长度</em>.
[^7]: 至于为什么一定要用三个随机数?&nbsp;_不管是客户端还是服务器，都需要随机数，这样生成的密钥才不会每次都一样。由于SSL协议中证书是静态的，因此十分有必要引入一种随机因素来保证协商出来的密钥的随机性。对于RSA密钥交换算法来说，pre-master-key本身就是一个随机数，再加上hello消息中的随机，三个随机数通过一个密钥导出器最终导出一个对称密钥。pre master的存在在于SSL协议不信任每个主机都能产生完全随机的随机数，如果随机数不随机，那么pre master secret就有可能被猜出来，那么仅适用pre master secret作为密钥就不合适了，因此必须引入新的随机因素，那么客户端和服务器加上pre master secret三个随机数一同生成的密钥就不容易被猜出了，一个伪随机可能完全不随机，可是是三个伪随机就十分接近随机了，每增加一个自由度，随机性增加的可不是一。_