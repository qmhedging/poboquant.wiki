有部分用户反映希望收到交易信号提醒，例如
https://www.zhihu.com/question/308759311/answer/571536927

这一功能用poboquant python很容易实现。

首先，我们需要在import部分导入和发邮件相关的库：

from PoboAPI import *
import datetime
import numpy as np
#以下部分是发邮件功能需要的库：
from email.header import Header
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.application import MIMEApplication
from email.mime.text import MIMEText

然后我们写一个发邮件函数：
[![image.jpg](https://i.postimg.cc/C5GGCJ6s/image.jpg)](https://postimg.cc/7JLJw145)

然后我们可以将发邮件函数放到我们处理信号或执行交易的代码之后：
[![image.jpg](https://i.postimg.cc/rskWpxF0/image.jpg)](https://postimg.cc/CBcdPZ8S)

最后将带有邮件发送功能策略上架实跑即可实现交易信号提醒和成交提醒功能，效果如下：

[![image.jpg](https://i.postimg.cc/Y0r9V3C3/image.jpg)](https://postimg.cc/wyrgRDJy)

策略如何上架实跑可参考
https://quant.pobo.net.cn/quant/doc?name=quickstart#%E4%BB%80%E4%B9%88%E6%98%AF%E4%B8%8A%E6%9E%B6%E5%AE%9E%E8%B7%91%EF%BC%9F

该带有发邮件提醒功能的简单范例代码可参考：

https://github.com/qmhedging/poboquant/blob/master/%E9%82%AE%E4%BB%B6%E6%8F%90%E9%86%92%E4%BA%A4%E6%98%93%E4%BF%A1%E5%8F%B7%E4%B8%8E%E6%88%90%E4%BA%A4%20Email%20Notification%20of%20Trading%20Signals%20and%20Closed%20Trades

如果有问题可以加群 726895887 向python工程师请教