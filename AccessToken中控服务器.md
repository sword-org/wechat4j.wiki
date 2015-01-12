    access_token是与微信服务器交互过程中的一个凭证，每次客户服务器主动与微信服务器通信都需要带上access_token以确认自己的身份。wechat4j内部封装了对access_token的操作，包括获取access_token和access_token中控服务器的实现。 
## access_token获取 
 要获取access_token可以使用如下的方法
```java
String accessToken = AccessTokenProxy.token();
```

## access_token中控服务器 
  而access_token每日有一个次数限制，所以客户服务器不能每次是都去请求一个新的access_token，每次请求之后，access_token都有一个过期时间。因此微信平台建议你使用一个中控服务器来定时刷新token，取得之后存起来不用再去请求token，因为access_token请求有次数限制。 这样处理只有有两个好处：
1. 保证access_token每日都不会超出访问限制，保证服务的正常。
2. 提高服务的性能，不用每次发送业务请求之前都先发送一次access_token获取请求。
  wechat4j获取access_token是通过access_token的代理AccessTokenProxy来获取，而此代理封装了access_token的中控服务器。 

* access_token默认中控服务器
* access_token自定义中控服务器

## 默认中控服务器

## 自定义中控服务器