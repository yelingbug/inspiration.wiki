"自己动手写Docker"书中用源码介绍Docker原理时,提到了`mount`选项`--bind`,有点好奇,研究了一下写在这里.

mount --bind /a /b,将a目录重新挂载一次在b目录下,a和b的视图是一样的.

摘取来自网上的一段介绍:

>>> 

_mount 的 bind 选项将第一个目录克隆到第二个。一个目录中的改变将会在另一个中出现 — 毕竟，它是同一磁盘上的同一个块。_

_使用 bind 与对同一设备进行两次挂载的区别在于:您可以挂载子目录而无需挂载整个文件系统。_

_绑定挂载（bind mount）允许从任何其他位置访问任何文件或目录。_

_范例七：将 /home 这个目录暂时挂载到 /mnt/home 底下：_
```shell
[root@www ~]# mkdir /mnt/home
[root@www ~]# mount --bind /home /mnt/home
[root@www ~]# ls -lid /home/ /mnt/home
2 drwxr-xr-x 6 root root 4096 Sep 29 02:21 /home/
2 drwxr-xr-x 6 root root 4096 Sep 29 02:21 /mnt/home

[root@www ~]# mount -l
/home on /mnt/home type none (rw,bind)
```

_由上面的实验可知，其实两者连结到同一个 inode 。透过这个 mount --bind 的功能， 您可以将某个目录挂载到其他目录去喔！而并不是整块 filesystem 的啦！所以从此进入 /mnt/home 就是进入 /home 的意思喔！_

>>>

因为对mount来说,一般来说是挂载整个文件系统,而--bind选项可以挂载单个目录.

[来自这里的参考](https://www.cnblogs.com/linuxbo/p/4298048.html)