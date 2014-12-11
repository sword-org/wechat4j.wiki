你的微信应用程序接收到用户发送的消息事件之后，可以进行响应。wechat4j支持多种消息的响应。

wechat4j响应消息的部分在wechat4j的入口WechatSupport.java中定义，直接使用即可。如下以接收文本消息然后回复给用户文本消息为例来说明。

```java
public class YouWechat extends WechatSupport{
	public Lejian(HttpServletRequest request, String token) {
		super(request, token);
	}

	@Override
	protected void onText() {
		this.wechatRequest.getFromUserName();
		String content = "test ok";
		responseText(content);
	}
}
```
上面代码的意思就是创建一个你自己的微信服务YouWechat.java必须继承wechat4j的WechatSupport。实现其``onText``事件。通过``String content = "test ok"``来设置回复的消息，然后使用``responseText(content)``进行消息回复，其中``responseText(content)``就是响应文本消息方法。
##wechat4j响应消息列表

* responseText(String) 
* responseText()


