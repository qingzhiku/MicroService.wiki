# 第一节：pve安装
pve  install  in hardware pc  

1、download image  
* url：<https://www.proxmox.com/en/downloads>   
* version：[proxmox-ve_7.1-2.iso](https://www.proxmox.com/en/downloads?task=callelement&format=raw&item_id=638&element=f85c494b-2b32-4109-b8c1-083cca2b7db6&method=download&args[0]=894a15e72ec01863cc18396f276617b8) 

2、write diver image with ultralISO  
~~~javascript
// step:
-> open ultraliso 
-> start 
-> write diver image
~~~

3、insert usb   &   bios set  
```shell
enable vt or vt-d  
select boot
```

4、start pc  

5、select first option " install proxmox ve "  

6、next-> -> -> ->   

7、target harddisk  

8、country->china  
```shell
time zone -> shanghai
keyboard layout -> u.s.
```

9、set password  and e-mail(can custom)  

10、set hostname  (eg.pve1.xxx.com) and set network and ip -> next  

11、next-> -> -> -> wait....  

12、open web console  
~~~
eg:https://192.168.1.9:8006
~~~

|url段|值|
|----|----|
|schemas|https|
|port|8006|  

# 第二节：pve同步时间  

1、 查看当前系统时间  
```shell
date -R
```

2、 如果不是东八区，那么就接着要调整时区  
```shell
tzselect
```

3、 过程略
```shell
# 选择  Asia=>中国（China)=>北京(Beijing)
```

4、 拷贝配置生效  
```shell
sudo cp /usr/share/zoneinfo/Asia/Shanghai  /etc/localtime
```  

5、检查生效情况  
```shell
date -R
```

6、修改时间  
~~~shell
sudo date -s MM/DD/YY //修改日期  
sudo date -s hh:mm:ss //修改时间  
~~~

7、在修改时间以后，修改硬件CMOS的时间  
~~~shell
sudo hwclock --systohc //非常重要，如果没有这一步的话，后面时间还是不准  
~~~

# 第三节：使用

## 一）设置更新源    
1、注释掉Proxmox企业版更新源source list  
```shell
# 方法一：注释掉（推荐）
vi /etc/apt/sources.list.d/pve-enterprise.list
# nano /etc/apt/sources.list.d/pve-enterprise.list

# 然后用 '#' 注释掉其中的地址
# deb https://enterprise.proxmox.com/debian/pve buster pve-enterprise

# 方法二：删除
rm -rf /etc/apt/sources.list.d/pve-enterprise.list

# 方法二：更改为备份
mv /etc/apt/sources.list.d/pve-enterprise.list /etc/apt/sources.list.d/pve-enterprise.list.bak

```

2、设置Debian系统源（阿里云源）和proxmox源  
```shell
nano /etc/apt/sources.list
# vi /etc/apt/sources.list
```
修改为：
```shell

#deb http://ftp.debian.org/debian buster main contrib
#deb http://ftp.debian.org/debian buster-updates main contrib

# security updates
#deb http://security.debian.org buster/updates main contrib

# debian aliyun source
deb https://mirrors.aliyun.com/debian buster main contrib non-free
deb https://mirrors.aliyun.com/debian buster-updates main contrib non-free
deb https://mirrors.aliyun.com/debian-security buster/updates main contrib non-free

# debian 清华大学 source
# deb https://mirrors.tuna.tsinghua.edu.cn/debian/ buster main contrib non-free
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ buster main contrib non-free
# deb https://mirrors.tuna.tsinghua.edu.cn/debian/ buster-updates main contrib non-free
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ buster-updates main contrib # non-free
# deb https://mirrors.tuna.tsinghua.edu.cn/debian/ buster-backports main contrib non-free
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ buster-backports main contrib # non-free
# deb https://mirrors.tuna.tsinghua.edu.cn/debian-security buster/updates main contrib # non-free
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/debian-security buster/updates main contrib non-free

# proxmox source
# deb http://download.proxmox.com/debian/pve buster pve-no-subscription
deb https://mirrors.ustc.edu.cn/proxmox/debian/pve buster pve-no-subscription

# deb https://mirrors.tuna.tsinghua.edu.cn/proxmox/debian buster pve-no-subscription

```
使用nano编辑完之后，使用组合键 <kbd>Ctl</kbd>+<kbd>O</kbd> 保存,使用组合键 <kbd>Ctl</kbd>+<kbd>X</kbd> 退出

3、Ceph源
```shell
vi  /etc/apt/sources.list.d/ceph.list
# nano  /etc/apt/sources.list.d/ceph.list
```
修改为：
```shell
#deb http://download.proxmox.com/debian/ceph-nautilus buster main
deb http://mirrors.ustc.edu.cn/proxmox/debian/ceph-nautilus buster main
```
4、执行更新源
```shell
apt update   #更新源
apt upgrade  #更新已安装的包
```
__注__：下面命令请根据自己情况选择执行，可以定期执行升级操作
```shell
apt update && apt dist-upgrade -y #如需升级pve，则执行该命令
```



# 第四节：存储  

挂载磁盘方式：  
> 本地磁盘：目录（常用）、LVM、ZFS  
> 网络存储：ceph、iscsi、nfs、cifs  

## 一）默认存储  
1、查看磁盘
```shell
fdisk -l

# pve-root  作为根目录   
# pve-swap  作为虚拟内存  
# pve-data  作为磁盘镜像储存
```

LVM还建了一个thinpool，名为data  
从运维的角度，建议直接不使用lvm-thin（pve节点-磁盘-lvm-thin），并且将所有空间给到pve-root  

## 二）合并存储lvm存储   
*PVE删除Local-lvm（实际是lvm-thin）存储空间并合并到local中  

1、删除local-lvm存储空间   
```shell
lvremove pve/data
# or lvremove /dev/pve/data
```  

2、再将lvm-thin的空间转移到pve-root  
```shell
lvextend -l +100%FREE -r pve/root
# or lvextend -L +100%FREE -r /dev/pve/root
```  

3、使用resize2fs调整文件系统大小  
```shell
resize2fs /dev/mapper/pve-root
```

4、查看大小/dev/mapper/pve-root  
```shell
df -Th
```  

5、修改一下储存配置：删除web界面local-lvm(即lvm-thin)  
~~~javascript
// 路径 
数据中心 -> 存储-local -> lvm -> 删除

//编辑local
目录 -> 内容 -> 添加 -> 磁盘映像和容器
~~~



# 第五节：集群  

## 一）创建集群  
```shell
# 数据中心 -> 集群 -> 创建集群
```

## 二）加入集群  
```shell
# 数据中心 -> 集群 -> 创建集群
```

## 三）退出集群  
1、在待隔离节点上停止 pve-cluster 服务  
```shell
systemctl stop pve-cluster.service
systemctl stop corosync.service
```  

2、 将待隔离节点的集群文件系统设置为本地模式  
```shell
pmxcfs -l
```  

3、 删除corosync 配置文件  
```shell
rm /etc/pve/corosync.conf
rm -rf /etc/corosync/*
```  

4、 重启cluster集群文件系统服务  
```shell
killall pmxcfs
systemctl start pve-cluster.service
```

5、 离线节点删除 WEB-UI 上的除当前 node 外的 node  
```shell
cd /etc/pve/nodes
rm -rf ***
# or
# rm -rf node_name(eg.pve2)
```

6、清理集群残留信息（正常的节点）  
```shell
cd /etc/pve/nodes
rm -rf ***
pvecm delnode NodeName(eg.pve2)
```   


## ）故障  
1、Proxmox服务器SSH可以登录但WebUI无法访问  
```shell
systemctl restart pveproxy pvedaemon
```




