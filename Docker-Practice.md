#### 私有仓库搭建遇到的坑：
* 新的registry版本是v2，和v1有很大的区别，目前v2的api不支持search，而且直接访问/v2/返回的是空的json文件
* 在Ubuntu上push镜像到registry时，会碰到错误"server gave HTTP response to HTTPS client"
* > 参考 http://www.cnblogs.com/hobinly/p/6110624.html 添加/etc/docker/daemon.json解决该问题
* 在Ubuntu上pull镜像没有问题，但是在rhel上pull又碰到"tls: oversized record received with length 20527"，也是v2 https的问题，但是用Ubuntu上的方法解决不了，通过修改/etc/init.d/docker，在start中加入参数"--insecure-registry registry_ip:5000"解决

#### systemd中修改dockerd启动参数
* 直接修改/etc/default/docker不会生效，需要同时修改/lib/systemd/system/docker.service
* > 将"ExecStart=/usr/bin/dockerd -H fd://" 改为 "ExecStart=/usr/bin/dockerd -H fd:// $DOCKER_OPTS"
* > 下面添加一行: "EnvironmentFile=/etc/default/docker"
* 然后 systemctl daemon-reload
* 然后 systemctl restart docker.service
* 以后就可以编辑/etc/default/docker来修改启动参数了

#### dockerd启动参数加入"--icc=false"后，容器间通过建立link还是没有办法互相访问，iptables的rule没有修改，原因尚不了解

#### 使用Supervisor来管理进程一节，按照书中直接用"deb http://archive.ubuntu.com/ubuntu precise main universe"会出现"Hash Sum Mismatch"，其实是因为连接源服务器太慢，需要修改源为"deb http://hk.archive.ubuntu.com/ubuntu precise main universe"

#### 多台物理机上容器互联
* 在虚拟机上添加了一张网卡
* 创建完br0后，通过brctl addbr br0来使其有效，在虚拟机里给br0指定的地址是10.220.131.186
* 创建的docker容器的ip地址会从整个network里面从头分配，在我的虚拟机里，会从10.220.131.1开始分配
* 建好后，外部不能访问容器内的ip，容器也不能访问外部ip，容器间可以互相访问，不知道是防火墙的原因还是虚拟机的原因，参考了这个还是不行: http://www.cnblogs.com/huanxiyun/p/5623021.html

#### 介绍docker底层实现的一组好文章"自己动手写docker"，链接在这里
* https://yq.aliyun.com/articles/65145?spm=5176.100239.blogcont40494.78.DNpHlI

#### 使用docker compose搭建Django时db没有ready，web就启动导致无法建立数据库连接
* 解决方案在：https://docs.docker.com/compose/startup-order/
* wait-for-it.sh的脚本在：https://github.com/vishnubob/wait-for-it