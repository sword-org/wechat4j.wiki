#wechat4j配置文件解读
wechat4j的配置文件是wechat4j.properties。需要放置在项目src目录下。在wechat4j.jar中的META-INF下有一个wechat4j.sample.properties示例文件，你可以直接复制到项目src目录下，改名即可使用。
wechat4j.properties配置文件的内容如下：
```java
#you wechat token
wechat.token=token
#wechat appid
wechat.appid=appid
#wechat app secret
wechat.appsecret=secret
```

##wechat.token
此配置项配置你在微信公众平台上的token，你可以登录微信公众平台，在开发模式下看到。
##wechat.appid
此项配置是你的appid，你可以登录微信公众平台，在开发模式下看到。
##wechat.appsecret
此项配置是你的app secret信息，你可以登录微信公众平台，在开发模式下看到。

