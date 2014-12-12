wechat4j的配置文件是wechat4j.properties。需要放置在项目src目录下。在wechat4j.jar中的META-INF下有一个wechat4j.sample.properties示例文件，你可以直接复制到项目src目录下，改名即可使用。

wechat4j.properties配置文件的内容如下：
```java
wechat.url=url
wechat.token=token
wechat.encodingaeskey=encodingaeskey
wechat.appid=appid
wechat.appsecret=secret
```

##wechat.url
微信公众平台上你的服务器服务地址。
##wechat.token
此配置项配置你在微信公众平台上的token，你可以登录微信公众平台，在开发模式下看到。
##wechat.encodingaeskey
此项配置是消息秘钥，如果打开消息安全模式，则微信公众平台管理界面中会给你生成一个秘钥，配置这个秘钥即可。**如果是明文模式，此项必须为空**
##wechat.appid
此项配置是你的appid，你可以登录微信公众平台，在开发模式下看到。
##wechat.appsecret
此项配置是你的app secret信息，你可以登录微信公众平台，在开发模式下看到。

