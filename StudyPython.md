童靴，当我们玩python，首先，我们需要的是pip。这是python世界的钥匙，任何模块都可以用它来install。

赶紧来安装一个吧

需要先安装扩展源EPEL。

EPEL(http://fedoraproject.org/wiki/EPEL) 是由 Fedora 社区打造，为 RHEL 及衍生发行版如 CentOS、Scientific Linux 等提供高质量软件包的项目。

* 首先安装epel扩展源：
`sudo yum -y install epel-release`

* 然后再安装pip
`sudo yum -y install python-pip`

看看你有什么库
`pip list`

接下来安装些用得上的模块

Faker是一个可以让你生成伪造数据的Python包。当你需要初始化数据库，创建美观的XML文档，不断产生数据来进行压力测试或者想从生产服务器上拉取匿名数据的时候，Faker将是你最棒的选择。

* Faker Data
`sudo pip install fake-factory`