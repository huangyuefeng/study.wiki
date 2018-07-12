童靴，当我们玩python，首先，我们需要的是pip。这是python世界的钥匙，任何模块都可以用它来install。

赶紧来安装一个吧

需要先安装扩展源EPEL。

EPEL(http://fedoraproject.org/wiki/EPEL) 是由 Fedora 社区打造，为 RHEL 及衍生发行版如 CentOS、Scientific Linux 等提供高质量软件包的项目。

首先安装epel扩展源：
`sudo yum -y install epel-release`

然后再安装pip
`sudo yum -y install python-pip`

接下来安装些用得上的模块

`sudo pip install fake-factory`