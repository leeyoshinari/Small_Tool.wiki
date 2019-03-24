# Python小脚本
记录自己在学习和工作中觉得比较好的脚本

***
### 1、[linux-performance-monitor](https://github.com/leeyoshinari/Small_Tool/tree/master/linux-performance-monitor)
&emsp;&emsp;在工作中，有时候需要知道进程占用的系统资源，主要是CPU和内存。由于公司Linux服务器默认是python2.x，且不方便在上面安装第三方库。怕万一出问题了理不清。<br>
&emsp;&emsp;因此，此脚本运行在客户端（Windows系统），仅支持python3.x。**脚本可持续监控指定进程占用系统资源**。可将监控到的数据写入到MySQL数据库，或保存到本地excel中。<br>
&emsp;&emsp;需要的第三方库：***paramiko***

***
### 2、[pyjson](https://github.com/leeyoshinari/Small_Tool/tree/master/pyjson)
&emsp;&emsp;比较**两个json文件中的value是否一致**。程序中将json转换成dict或list，采用递归调用的方式，如果是dict，则调用处理dict的函数，如果是list，则调用list函数，直至最后将所有结果比对完成。其中field跟踪key，如果哪个value不一样，则会输出对应的key。程序已打包完成，可以通过pip安装。

***
### 3、[timeoutLimit](https://github.com/leeyoshinari/Small_Tool/tree/master/timeoutLimit)
&emsp;&emsp;有时候程序运行过程中卡住，且无法设置超时时间，例如：本人遇到的，通过程序打开windows资源管理器，选择本地文件，如果文件夹下的文件数量较多，打开文件夹的时间会比较长，导致资源管理器无法关闭，程序无法执行下一步，可能是自己程序写的有问题。因此想写一个超时时间函数，用于所有可能会有超时的函数，且尽量不改变原函数的任何代码，经过查找资料，**采用装饰器来限制函数运行时间**。<br>
&emsp;&emsp;网上又说singal模块中的信号机制不能在windows上运行，于是使用多线程。timeoutLimit是主线程，被装饰的函数是子线程，主线程达到超时时间结束后，子线程直接结束。如果子线程函数运行未超时，子线程函数结束后会接着运行下一个函数。使用装饰器，对原函数无需做任何修改，对系统主流程无任何影响，使用起来很简单。<br>
&emsp;&emsp;使用timeoutLimit装饰函数，被装饰函数如果未超时，则返回函数运行结果；如果超时，则返回None；如果被装饰函数没有返回结果，则返回None（这是目前存在的一个问题）。

***
### 4、[element](https://github.com/leeyoshinari/Small_Tool/tree/master/element)
&emsp;&emsp;对selenium进行封装，以**判断网页元素是否加载完成**，避免做不必要的等待。

***
### 5、[crawl-ip](https://github.com/leeyoshinari/Small_Tool/tree/master/crawl-ip)
&emsp;&emsp;爬取西刺免费ip代理网站，获取代理ip。爬取的ip存储在本地MySQL中。

***
### 6、[CosmoLady](https://github.com/leeyoshinari/Small_Tool/tree/master/CosmoLady)
&emsp;&emsp;爬取京东都市丽人自营店中文胸tab页中所有文胸的评论，并简单分析爬取结果。

***
### 7、[]()
