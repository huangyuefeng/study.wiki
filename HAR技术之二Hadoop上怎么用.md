虽说hive和hadoop上的har是同样的技术，用起来还是有些不同哦。
相对来说，Hadoop上使用较为简单。

* Overview

HAR是一种特殊格式的归档文件。一个HAR会映射到一个文件系统目录。
HAR里总是有一个*.har。

包含元数据(以_index和_masterindex的形式)和数据(part-*)文件。
_index文件包含归档文件的名称和部分文件中的位置。

* How to Create an Archive

`Usage: hadoop archive -archiveName name -p <parent> [-r <replication factor>] <src>* <dest>`