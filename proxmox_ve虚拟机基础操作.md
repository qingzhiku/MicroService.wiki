# 第一节：pve安装
pve  install  in hardware pc  

1、download image  
> url:`https://www.proxmox.com/en/downloads`  
> version:`proxmox-ve_7.1-2.iso`  

2、write diver image with ultralISO  
> step:open `ultraliso` -> `start` -> `write diver image`

3、insert usb   &   bios set  
> `enable vt or vt-d`  
> `select boot`

4、start pc  

5、select first option " install proxmox ve "  

6、next-> -> -> ->   

7、target harddisk  

8、country->china   
> time zone->`shanghai`  
> keyboard layout `u.s.`  

9、set password  and e-mail(can custom)  

10、set hostname  (eg.pve1.xxx.com) and set network and ip -> next  

11、next-> -> -> -> wait....  

12、open web console  
`eg:https://192.168.1.9:8006`

|url段|值|
|----|----|
|schemas|https|
|port|8006|  

# 第二节：pve同步时间  

1、 查看当前系统时间  
`date -R`  

2、 如果不是东八区，那么就接着要调整时区  
`tzselect`  

3、 过程略，选择  Asia=>中国（China)=>北京(Beijing)  

4、 拷贝配置生效  
`sudo cp /usr/share/zoneinfo/Asia/Shanghai  /etc/localtime`  

5、检查生效情况  
`date -R`  

6、修改时间  
`sudo date -s MM/DD/YY` //修改日期  
`sudo date -s hh:mm:ss` //修改时间  

7、在修改时间以后，修改硬件CMOS的时间  
`sudo hwclock --systohc` //非常重要，如果没有这一步的话，后面时间还是不准  


# 第三节：存储  

挂载磁盘方式：  
> 本地磁盘：目录（常用）、LVM、ZFS  
> 网络存储：ceph、iscsi、nfs、cifs  

## 一）默认存储  
1、查看磁盘
`fdisk -l`

> pve-root&emsp;&emsp;&emsp;&nbsp;作为根目录   
> pve-swap&emsp;&emsp;&emsp;作为虚拟内存  
> pve-data&emsp;&emsp;&emsp;&nbsp;作为磁盘镜像储存   

LVM还建了一个thinpool，名为data  
从运维的角度，建议直接不使用lvm-thin（pve节点-磁盘-lvm-thin），并且将所有空间给到pve-root  

## 二）、合并存储lvm存储   
*PVE删除Local-lvm（实际是lvm-thin）存储空间并合并到local中  
1、删除local-lvm存储空间   
`lvremove pve/data`  &emsp;or&emsp; `lvremove /dev/pve/data`  

2、再将lvm-thin的空间转移到pve-root
`lvextend -l +100%FREE -r pve/root`  &emsp;or&emsp;  `lvextend -L +100%FREE -r /dev/pve/root`  

3、使用resize2fs调整文件系统大小  
`resize2fs /dev/mapper/pve-root`  

4、查看大小/dev/mapper/pve-root  
`df -Th`  

5、修改一下储存配置：删除web界面local-lvm(即lvm-thin)  
> 数据中心->存储-local->lvm->删除  
> 编辑local，目录->内容->添加->磁盘映像和容器  





# 第四节：集群  

## 一）、创建集群  
`数据中心 -> 集群 -> 创建集群`

## 二）、加入集群  
`数据中心 -> 集群 -> 创建集群`

## 三）、退出集群  
1、在待隔离节点上停止 pve-cluster 服务  
`systemctl stop pve-cluster.service`  
`systemctl stop corosync.service`  

2、 将待隔离节点的集群文件系统设置为本地模式  
`pmxcfs -l`  

3、 删除corosync 配置文件  
`rm /etc/pve/corosync.conf`  
`rm -rf /etc/corosync/*`  

4、 重启cluster集群文件系统服务  
`killall pmxcfs`  
`systemctl start pve-cluster.service`  

5、 离线节点删除 WEB-UI 上的除当前 node 外的 node  
`cd /etc/pve/nodes`  
`rm -rf node_name(eg.pve2)`  / `rm -rf ***`   

6、清理集群残留信息（正常的节点）  
`cd /etc/pve/nodes` 
`pvecm delnode NodeName(eg.pve2)` / `rm -rf ***`   


##） 、故障  
1、Proxmox服务器SSH可以登录但WebUI无法访问  
`systemctl restart pveproxy pvedaemon`   




