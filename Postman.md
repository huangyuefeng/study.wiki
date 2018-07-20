# 网络测试工具

[src_url](https://github.com/huangyuefeng/study/wiki/Postman)

在使用flume、Kafka或Storm等一系列组件里，

免不了是有发布Web服务的功能的，

这时候，我们需要测试刚刚发布的Web服务。

工具当然有不少，只是Get请求，浏览器就可以了。

命令行下，curl也是极好的。

但是，这里介绍一个最好的，Postman，中文名，邮差。

https://www.getpostman.com/apps

上述连接可以下载，

下载之后，免费注册用户名，就可以用了。

在下图的GET 右边输入url，就可以得到格式非常好的应答了，会把json等应答格式化好。

![postman](https://www.getpostman.com/img/v2/nextstep/onboard-illustration-large-4.svg)

也可以把GET改为POST，还是那个url，就可以上送测试数据，并且获取应答了。

200应答真美丽。

* 来个题目

附加题，用Flume搭建一个HTTP-SOURCE的Agent，并且配置一个FILE-SINK的。
实现这样的逻辑，把HTTP收到的请求数据，原封不动写入到FILE里。

这时候，我们再用Postman发送一个POST给Flume，
验证是否有200应答，文件是否Sink到指定的目录。

