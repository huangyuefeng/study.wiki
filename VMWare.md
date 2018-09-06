# 虚拟机

* 磁盘扩容    

MAC版本

https://blog.csdn.net/jameshadoop/article/details/41262267

WIN版本

1.    扩展硬盘（虚拟机关机状态）

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image001.jpg)

2.开机，查看现在磁盘的情况，空间增加了，但是还需要分区

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image002.jpg)

3.新建分区

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image003.jpg)
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image004.jpg)
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image005.jpg)

4.格式化分区

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image006.jpg)
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image007.jpg)

5.挂载分区
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image008.jpg)
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image009.jpg)


查看现在磁盘分区情况：
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image010.jpg)

6.把home目录中的所有文件都拷贝到挂载目录的这个磁盘中

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image011.jpg)
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image012.jpg)

7.取消挂载

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image013.jpg)

8. /home 目录中的文件全部删除, 重新挂载新分区到/home

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image014.jpg)

9.修改配置文件： vim /etc/fstab

![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image015.jpg)

重启，拷贝大文件后的结果：
![JPG](https://github.com/huangyuefeng/study/blob/master/pic/VmwareConfV/image016.jpg)





[refer](https://blog.csdn.net/it_superman/article/details/14497333)
