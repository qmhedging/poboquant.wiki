对于需要导入外部文件的用户，可参考这个例子。
比如要导入一个比特币价格的csv文件（该文件名应该不超过8位，不要使用长文件名），在云量化编辑器点击上传附近按钮：
[![1.jpg](https://i.postimg.cc/fLvh0Qfz/1.jpg)](https://postimg.cc/XGXPThPm)

上传成功后，可以直接在策略代码中引用该文件，不需要提供路径，但该文件名应该不超过8位，不要使用长文件名：

如果是csv文件，需要在import部分导入处理csv文件的库
import csv

[![2.jpg](https://i.postimg.cc/1zhxC3WR/2.jpg)](https://postimg.cc/ZWcD04tX)

然后即可在策略代码中引用该外部文件的数据。

如果有问题可以加群 726895887 向python工程师请教

