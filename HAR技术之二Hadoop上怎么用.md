虽说hive和hadoop上的har是同样的技术，用起来还是有些不同哦。
相对来说，Hadoop上使用较为简单。

* Overview

HAR是一种特殊格式的归档文件。一个HAR会映射到一个文件系统目录。
HAR里总是有一个*.har。

包含元数据(以_index和_masterindex的形式)和数据(part-*)文件。
_index文件包含归档文件的名称和部分文件中的位置。

* How to Create an Archive

`Usage: hadoop archive -archiveName name -p <parent> [-r <replication factor>] <src>* <dest>`

-archiveName用来指定你想创建的归档名称，parent用来指定需要归档文件的相对路径的父参数。需要注意的是归档会启动一个map/reduce。如下使用例子：

`hadoop archive -archiveName zoo.har -p /foo/bar a/b/c e/f/g /outputdir`

在以上例子中/foo/bar是a/b/c, e/f/g的父目录。如果你想直接对一个目录进行归档，可以直接使用如下命令：

`hadoop archive -archiveName zoo.har -p /foo/bar /outputdir`

