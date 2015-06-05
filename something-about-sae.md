#### SAE 中，文件作用
- config.yaml  告诉 SAE，这是哪个 app 的第几个版本。每个 app 都有。
- index.wsgi 应用的根代码，使用应用时，从这里开始执行。被注释的是最开始的版本，后来根据大妈的教程，改成多文件结构了。每个 app 都有。

- bottle.py  使用 bottle 框架需要的文件，没错，只需要一个文件。`request`方法就是`bottle`提供的。从官网下载。
- web/ 存放应用代码
- web/\_\_init__.py  将应用路径`http://bookgiver.sinaapp.com/api/echo/`里面的`/api`和文件`mana4api.py`绑定
- web/mana4api.py  处理微信服务器发来的请求、 KVDB的创建、读写。
- config.py  向微信服务器发送的消息需要有固定的格式，保存这个格式，用于调用

- cli.py  本地 SAE 测试时执行的文件，python cli.py [消息内容]。主要用来保存一些固定的内容，将从 xetting.py 和 执行时传递的 消息内容 组成命令，然后执行。其实可以不用部署到 SAE 的。。
- xsetting.py 配合 cli.py 完成本地测试的文件，确定一些参数，比如 用户的openid、注册公众号的微信的openid。其实可以不用部署到 SAE 的。。

- site-packages/  APP 需要的第三方包，都安装在这里。__目前里面的内容都没有使用__
- site-packages/ wechat开头的两个包，是微信第三方 SDK，可以在使用 微信官方接口时更方便。 
- site-packages/ requests开头的两个包，wechat的依赖包。

#### 文件之间的调用关系
```
index.wsgi
       ->import config.py
       ->from bottle import *
       ->web        ->__init__.py  ->APP.mount`/api`mana4api  ->@APP.post('/echo/')
```
[大妈教程](http://chaos2.zoomquiet.io/wechat/build/html/ch01/try.html)
#### 消息格式
###### 微信服务器 向 SAE 发送消息
- 当微信用户向公众账号发消息时，微信服务器会将消息放入 XML 结构，并 POST 到 SAE 应用。各消息类型的推送 XML 结构如下：
```
 <xml>
 <ToUserName><![CDATA[toUser]]></ToUserName>
 <FromUserName><![CDATA[fromUser]]></FromUserName> 
 <CreateTime>1348831860</CreateTime>
 <MsgType><![CDATA[text]]></MsgType>
 <Content><![CDATA[this is a test]]></Content>
 <MsgId>1234567890123456</MsgId>
 </xml>
```
- `MsgType`为`text`，表示文本消息；`Content`是消息的内容，`this is a test`
[微信开发文档](http://mp.weixin.qq.com/wiki/10/79502792eef98d6e0c6e1739da387346.html)

###### SAE 向 微信服务器 返回消息
- 对于每一个微信服务器发送的 POST 请求，app 需要返回特定结构的 XML 消息，对该消息进行响应。
- 这里回复的是文本，内容`你好`

```
<xml>
<ToUserName><![CDATA[toUser]]></ToUserName>
<FromUserName><![CDATA[fromUser]]></FromUserName>
<CreateTime>12345678</CreateTime>
<MsgType><![CDATA[text]]></MsgType>
<Content><![CDATA[你好]]></Content>
</xml>
```
[微信开发文档](http://mp.weixin.qq.com/wiki/14/89b871b5466b19b3efa4ada8e577d45e.html)

- 真正需要我们关注的部分是`toUser`、`fromUser`、`12345678`、`你好`
