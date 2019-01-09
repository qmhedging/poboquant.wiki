Welcome to the poboquant wiki!
# 1，如何用云量化连接simnow账户
注意连接实盘账户和simnow账户大致相同，这里仅以simnow账户为例。


1.1 登录云量化系统，选择“用户设置”。
![image](https://i.postimg.cc/mkf1jxXR/link-Simnowstep1.jpg)

1.2 在用户设置点击“添加账户”
![image](https://i.postimg.cc/cCRg5D23/linksimnowstep2.jpg)

连接simnow正常交易时间段账户，请在柜台选择“CTP测试10000”，因为simnow标准trade front端口为["10000"](http://www.simnow.com.cn/product.action)。登录类别应选择期货交易。账户和密码即为simnow的账户和密码。
![image](https://i.postimg.cc/rmSkrwSc/linksimnowstep3.jpg)

1.3 在程序中调用添加的simnow账户,例如添加simnow账户时将其“账户名称”填写为“simnowtest”，则在策略代码中也使用此名称“simnowtest”，参考以下代码：
![image](https://i.postimg.cc/YCKd7Gfp/linksimnowstep4.jpg)

在simnow账户连接完成，策略上架运行时，可以在系统日志里检查simnow账户登录状态。

![image](https://i.postimg.cc/rmkdFTZR/linksimnowstep5.jpg)






