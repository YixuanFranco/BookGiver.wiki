#### 需求
- 完成 微信 和 SAE 对接后，开始尝试简单的回复
- 用户向公众号发送`hi`，公众号自动回复`欢迎！`

#### 分析
- 按照 微信官方文档的说明，用户向 公众号 发送消息后，微信服务器会向 SAE 发送 POST 请求
- SAE 应用需要用 get 返回特定 __XML 结构__，以响应用户的消息
- 微信要求的，SAE 对文本消息的回复格式

```
<xml>
<ToUserName><![CDATA[toUser]]></ToUserName>
<FromUserName><![CDATA[fromUser]]></FromUserName>
<CreateTime>12345678</CreateTime>
<MsgType><![CDATA[text]]></MsgType>
<Content><![CDATA[你好]]></Content>
</xml>
```

那么微信服务器是将用户的消息以什么格式发送给 SAE 的呢？

部署以下的代码，向公众号发送消息`hi`，到 SAE 后台查看微信服务器发来的消息的格式

```
@APP.post('/echo/')
def wechat_test():
        print request.forms.keys()[0]      #print，会在 SAE 后台的 `debug` 日志中打印出来
```

SAE 后台看到的，微信服务器发来的消息格式。也是 XML 格式

```
<xml><ToUserName><![CDATA[gh_9ea32bddfe6b]]></ToUserName>
<FromUserName><![CDATA[ovcFVtwLC-7dEArda7gzgfgOPaH0]]></FromUserName>
<CreateTime>1432291999</CreateTime>
<MsgType><![CDATA[text]]></MsgType>
<Content><![CDATA[hi]]></Content>
<MsgId>6151647294233015767</MsgId>
</xml>
```

那么，只需要提取两个`Content`标签之间的内容，并进行匹配和回复就可以了


#### 实现应答逻辑(公众号对特定消息自动回复)
`index.wsgi`
```
import sae
import config                #调用config模块
from bottle import *
from web import APP

application = sae.create_wsgi_app(APP)       #创建 SAE APP
```
`config.py`
```
import sys
import os.path

app_root = os.path.dirname(__file__)
sys.path.insert(0, os.path.join(app_root, 'site-packages'))
sys.path.insert(0, os.path.join(app_root, "web"))

class Borg():                                                             #创建类`Borg`，将回复的消息作为对象
    '''base http://blog.youxu.info/2010/04/29/borg
        - 单例式配置收集类
    '''
    __collective_mind = {}
    def __init__(self):
        self.__dict__ = self.__collective_mind

    TPL_TEXT=''' <xml>
     <ToUserName><![CDATA[%(toUser)s]]></ToUserName>
     <FromUserName><![CDATA[%(fromUser)s]]></FromUserName>
     <CreateTime>%(tStamp)s</CreateTime>
     <MsgType><![CDATA[text]]></MsgType>
     <Content><![CDATA[%(content)s]]></Content>
     </xml>'''

CFG = Borg()
```
`web/_init.py`
```
from bottle import *     #bottle 是一个单文件实现的框架，可以在官网下载`bottle.py`文件，放到应用目录导入使用

APP = Bottle()                #实例化
APP.mount('/api', __import__('mana4api').APP)      #关联URL 中`/api/`和应用下文件'mana4api'
```
```
import sae
import time
from bottle import *
from config import CFG

import xml.etree.ElementTree as ET    #`xml.etree.ElementTree`是python中处理XML的模块，使用名称`ET`进行调用

APP = Bottle()

@APP.post('/echo/')
def wechat_post():
     xml = ET.fromstring(request.forms.keys()[0])               #将 http 发来的消息提取，并用`ET.fromstring`实例化
     fromUser = xml.findtext("ToUserName")                     #查找消息中的 `ToUserName`
     toUser = xml.findtext("FromUserName")
     __MsgType = xml.findtext("MsgType")
     __Content = xml.findtext("Content")
     if "text" == __MsgType:                                                   #如果发来的是文本消息
        if "hi" == __Content:                                                     #同时消息内容是`hi`
            tStamp = time.time()
            content = "欢迎！"                                                  #回复`欢迎！`
            print CFG.TPL_TEXT% locals()                                 #在 SAE 的`debug`日志中打印
            return CFG.TPL_TEXT% locals()                              #用类`CFG`中的`TPL_TEXT`作为模板填充参数，回复消息
     return None
```

#### 参考资料
- (公众平台开发者文档：被动回复用户消息)[http://mp.weixin.qq.com/wiki/14/89b871b5466b19b3efa4ada8e577d45e.html]
- (42分钟乱入 wechat 手册! : 乱入初阶)[https://chaos2wechat.readthedocs.org/en/latest/ch01/index.html]
