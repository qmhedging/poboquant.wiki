在poboquant中进行debug，有两种主要方式。
1，利用print输出要监测的变量，然后在“用户”日志中检查，是否与预期一致。
![image](https://i.postimg.cc/6pvWH9x4/way-Debug1.jpg)
利用此方法，在进行tick级别回测时要注意不要将回测时间段设置过长，否则需要花费大量时间。一般在tick级别，以这种方式进行debug回测时间段设为1～2天比较合理。当日志信息较多时，用户可点击日志信息栏下方的“点此按钮加载更新日志”去显示更多日志内容。
![image](https://i.postimg.cc/cHsd4wgf/way-Debug2.jpg)

2，检查“系统”日志，如果代码出现问题，系统日志会显示错误信息。当开始测试后，用户日志未显示足够信息，而回测无法执行，用户一般可以在系统日志查询代码出错信息。
![image](https://i.postimg.cc/026PQ8QX/way-Debug3.jpg)
在系统日志中，出错信息会被明确指出
![image](https://i.postimg.cc/vHVnFwWf/way-Debug4.jpg)

例子：
比如开始回测后，用户日志未能显示预期的信息：
![image](https://i.postimg.cc/pXcPc768/waydebug5.jpg)

此时需要查看系统日志，定位出错的语句,系统日志中“main.py”即为用户写的代码，系统一般会提示出错行号：
![image](https://i.postimg.cc/nLBZzLcY/way-Debug6.jpg)

如果策略已经上架，会进入不可编辑状态，此时需要先将策略停止（如果该策略仍在运行），下架。然后进行修改。修改好后重新上架。

[![image.jpg](https://i.postimg.cc/cCzfGTJf/image.jpg)](https://postimg.cc/jnzDzHPj)

