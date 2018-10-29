原文来自[这里](https://segmentfault.com/a/1190000006917884)

Cgroup和Subsystem之间的关系中,注意下面这几点:

* 在很多使用systemd的系统中，比如ubuntu 16.04，systemd已经帮我们将各个subsystem和cgroup树关联并挂载好了,比如:

> 
```shell
dev@ubuntu:~$ mount|grep cgroup
tmpfs on /sys/fs/cgroup type tmpfs (ro,nosuid,nodev,noexec,mode=755)
cgroup on /sys/fs/cgroup/systemd type cgroup (rw,nosuid,nodev,noexec,relatime,xattr,release_agent=/lib/systemd/systemd-cgroups-agent,name=systemd)
cgroup on /sys/fs/cgroup/pids type cgroup (rw,nosuid,nodev,noexec,relatime,pids)
cgroup on /sys/fs/cgroup/cpu,cpuacct type cgroup (rw,nosuid,nodev,noexec,relatime,cpu,cpuacct)
cgroup on /sys/fs/cgroup/hugetlb type cgroup (rw,nosuid,nodev,noexec,relatime,hugetlb)
cgroup on /sys/fs/cgroup/devices type cgroup (rw,nosuid,nodev,noexec,relatime,devices)
cgroup on /sys/fs/cgroup/net_cls,net_prio type cgroup (rw,nosuid,nodev,noexec,relatime,net_cls,net_prio)
cgroup on /sys/fs/cgroup/perf_event type cgroup (rw,nosuid,nodev,noexec,relatime,perf_event)
cgroup on /sys/fs/cgroup/blkio type cgroup (rw,nosuid,nodev,noexec,relatime,blkio)
cgroup on /sys/fs/cgroup/memory type cgroup (rw,nosuid,nodev,noexec,relatime,memory)
cgroup on /sys/fs/cgroup/freezer type cgroup (rw,nosuid,nodev,noexec,relatime,freezer)
cgroup on /sys/fs/cgroup/cpuset type cgroup (rw,nosuid,nodev,noexec,relatime,cpuset)
```

* 第一次挂载一颗和指定subsystem关联的cgroup树时，会创建一颗新的cgroup树，当再一次用_**同样的参数**_挂载时，会重用现有的cgroup树，也即两个挂载点看到的内容是一样的。以上面的例子为基础,如果我再一次`sudo mount -t cgroup -o cpu,cpuacct new-cpu-cpuacct /tmp/cpu,cpuacct`,'/tmp/cpu,cpuacct'的内容和`/sys/fs/cgroup/cpu,cpuacct`是完全一样的.

* (_**这点不好理解**_)挂载一颗cgroup树时，可以指定多个subsystem与之关联，但一个subsystem只能关联到一颗cgroup树，一旦关联并在这颗树上创建了子cgroup，subsystems和这棵cgroup树就成了一个整体，不能再重新组合。以上面ubuntu 16.04为例，由于已经将cpu,cpuacct和一颗cgroup树关联并且他们下面有子cgroup了，所以就不能单独的将cpu和另一颗cgroup树关联。

>> 观察`/sys/fs/cgroup/blkio`目录,已经有子Cgroup(就是有子目录),如果我用`sudo mount -t cgroup -o blkio,pids newbp /tmp/bp`,将`blkio,pids`一起挂载(注意这里-o选项的后面是`blkio,pids一起`)到`/tmp/bp`目录,那么系统会提示`...already mounted or mount point busy.`,因为这里`blkio已经挂载到`/sys/fs/cgroup/blkio`这个cgroup,并且这个cgroup里有子cgroup,不能再和其他subsystem组合再次挂载.说到这里就要和上一点说明区分开来,假如不和`pids`一起挂载,使用`sudo mount -t cgroup -o blkio newbp /tmp/bp`也就是上一点所说的场景,就是用_**同样的参数**_挂载时，会重用现有的cgroup树，也即两个挂载点看到的内容是一样的.


