在poboquant中进行debug，有两种主要方式。
1，利用print输出要监测的变量，然后在“用户”日志中检查，是否与与预期一致。
![image](https://i.postimg.cc/6pvWH9x4/way-Debug1.jpg)
利用此方法，在进行tick级别回测时要注意不要将回测时间段设置过长，否则需要花费大量时间。一般在tick级别，以这种方式进行debug回测时间段设为1～2天比较合理。
![image](https://i.postimg.cc/cHsd4wgf/way-Debug2.jpg)

2，检查“系统”日志，如果代码出现问题，系统日志会显示错误信息。当开始测试后，用户日志未显示足够信息，而回测无法执行，用户一般可以在系统日志查询代码出错信息。
![image](https://i.postimg.cc/026PQ8QX/way-Debug3.jpg)
