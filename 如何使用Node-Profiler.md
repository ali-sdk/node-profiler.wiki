### 楔子
我们在写代码的时候，往往开始的时候关注功能实现，然后进行性能测试，如果性能满足需求，皆大欢喜，否则，优化之路就开始了。

作为一名合格的屌丝码农，应该把性能优化始终铭记在心，哪怕满足需求了，也要想想是否可以做得更好呢。

然而，JS作为动态语言，与c/c++有很多不同之处。我们知道，JS代码是JS引擎动态编译的。动态语言的一个巨大优势就是引擎可以根据运行时产生的profile对已经在执行的代码尤其是被频繁调用的热点函数进行重新优化编译（V8的crankshaft模块），这依稀就是控制论里面的闭环控制，负反馈嘛，终于发现教科书知识的用途了。哇哈哈～～～

做任何事情都是有规则限制的，JS引擎优化JS代码也不例外，如果我们能够在JS代码里面尽量避免使用JS引擎[无法优化的格式](https://github.com/ali-sdk/node-profiler/wiki/Bailout%E6%A1%88%E4%BE%8B#bailout-case)，无疑能够最大程度的发挥引擎的能力。

web-inspector里面的cpu-profilor模块能够很好的评测某个JS函数运行十几年占整个工程的比率，这样就可以盯着排名靠前的函数进行优化。
然而，原生的web-inspector只给出了JS函数的执行占用比，并没有列出该函数是否被优化过，如果没有优化，原因又是什么。

我们在深入阅读JS引擎V8代码后，将这些十分关键/有用的信息通过web-inspector展现给码农。这样，那些排名靠前的没有被优化的函数就需要被好好修理一番了，更重要的是未被优化的原因也呈现出来，这样只要对症下药就可以了。

### 下载安装
安装成功后，文件会位于`/usr/local/bin/node-profiler`

### 使用示例
```js
var http = require('http');
http.createServer(function (req, res) {
  res.writeHead(200);
  res.end('hello world!');
}).listen(1334);
```

```shell
$ node-profiler server.js
start agent            
webkit-devtools-agent: A proxy got connected.
webkit-devtools-agent: Waiting for commands...
webkit-devtools-agent: Websockets service started on 0.0.0.0:9999  <==启动成功
```
如出现如下：
```shell
Error: listen EADDRINUSE           <== 可能是由于端口被占用
```

成功启动后，则用chrome(推荐)手动打开url (http://alinode.aliyun.com/profiler/inspector.html?host=localhost:9999&page=0)
出现如下界面：
![](https://cloud.githubusercontent.com/assets/3832082/8587127/7b54f88c-262a-11e5-9298-3a49c2b71d7c.jpg)

默认**Collect JavaSript CPU Profile**，单击**Start**。

可以采用压测脚本实现对服务进行压力测试，保证更多的结果：
```shell
$ wrk http://localhost:1334/ # 这里使用wrk，也可以使用其他工具，如ab
```
点击**Stop**，得到如下图的结果：
![](https://cloud.githubusercontent.com/assets/3832082/8587247/8dc33cbc-262b-11e5-8a10-59c8f9de280e.jpg)

可以看到更多关于函数在运行时的信息。

### UI含义
UI 栏目 | 示意
----   | ----
Self | exclusive time
Total | inclusive time
**# of Hidden Classes** | 隐藏类个数
**Bailout** | v8中提取的最后一次去优化原因
**Function** | 函数名称 script : line
**红色表示函数未被优化， 淡绿色表示函数被V8优化过。**

### 注意事项
* 该工具目前只支持X64平台（Linux, Mac, Win)。
* 切勿部署到线上，仅供自己调试使用。