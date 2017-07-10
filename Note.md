## Change apt-get source
* [网易](http://mirrors.163.com/.help/ubuntu.html)
* [http://wiki.ubuntu.org.cn](http://wiki.ubuntu.org.cn/%E6%BA%90%E5%88%97%E8%A1%A8)

```
###### Ubuntu Main Repos
deb http://archive.ubuntu.com/ubuntu/ precise main restricted universe multiverse 
deb-src http://archive.ubuntu.com/ubuntu/ precise main restricted universe multiverse 

###### Ubuntu Update Repos
deb http://archive.ubuntu.com/ubuntu/ precise-security main restricted universe multiverse 
deb http://archive.ubuntu.com/ubuntu/ precise-updates main restricted universe multiverse 
deb http://archive.ubuntu.com/ubuntu/ precise-proposed main restricted universe multiverse 
deb http://archive.ubuntu.com/ubuntu/ precise-backports main restricted universe multiverse 
deb-src http://archive.ubuntu.com/ubuntu/ precise-security main restricted universe multiverse 
deb-src http://archive.ubuntu.com/ubuntu/ precise-updates main restricted universe multiverse 
deb-src http://archive.ubuntu.com/ubuntu/ precise-proposed main restricted universe multiverse 
deb-src http://archive.ubuntu.com/ubuntu/ precise-backports main restricted universe multiverse 

###### Ubuntu Partner Repo
deb http://archive.canonical.com/ubuntu precise partner
deb-src http://archive.canonical.com/ubuntu precise partner

###### Ubuntu Extras Repo
deb http://extras.ubuntu.com/ubuntu precise main
deb-src http://extras.ubuntu.com/ubuntu precise main
```

## Install Ubuntu on RaspberryPi
* [https://wiki.ubuntu.com](https://wiki.ubuntu.com/ARM/RaspberryPi)
* [Installing Ubuntu 14.04 on a Raspberry Pi 2 (Over-clocked)](https://www.youtube.com/watch?v=UGSQ7nzVCs4)

## WIFI
[Raspberry Pi树莓派无线网卡配置[多重方法备选]](http://blog.appdevp.com/archives/188)

## Set static ip
[Linux Basics - Set A Static IP On Ubuntu](https://www.howtoforge.com/linux-basics-set-a-static-ip-on-ubuntu)
```
$ sudo vi /etc/network/interfaces
```

```
auto lo eth0
iface lo inet loopback
iface eth0 inet static
	address 192.168.1.101
	netmask 255.255.255.0
	gateway 192.168.1.1
```

## Install golang
[GVM](https://github.com/moovweb/gvm)

## Mount driver
[MOUNT AN SMB NETWORK DRIVE ON RASPBERRY PI](http://geeks.noeit.com/mount-an-smb-network-drive-on-raspberry-pi/)

## 中文问题

```
$ vim /etc/environment
```
```
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games"
LANG="zh_CN.UTF-8"
LANGUAGE="zh_CN:zh:en_US:en"
LC_ALL="en_US.UTF-8"
```

## 挂载ssd
[树莓派使用外置SSD硬盘作主盘](http://www.yougam.com/topic/1086/)
1. 准备一个SSD盘或者优盘，当然了如果你选了SSD盘作主盘这里肯定是需要一根USB连接线，以及一张装有树莓派系统可以正常启动树莓派机器的SD卡。
2. 查看树莓派开机挂载设备的情况。cat /etc/fstab回车，可以看到SD卡两个分区，第二个mmcblk0p2是 挂载到 / 根分区的，意思就是SD卡的第二个分区就是根分区，我们就是要把这个分区里的所有东西一模一样的移到优盘上。
3. 插入你的SSD盘或者优盘，由于我的是SSD盘，如果插上的话，供电不太稳定，所以，我这里把小风扇撤掉了，让出电来驱动SSD盘。树莓派3上发热量其实不高，而且我这里有散热片贴着。转入正题，插入之后我们暂时不要挂载。分区不要太复杂，整个SSD盘一个分区就好了，所以这里直接格式化SSD盘，创建ext4文件系统。命令：sudo mkfs.ext4 /dev/sda,然后执行sudo fdisk /dev/sda,进入fdisk后输入n新建一个分区，选p，然后w写入分区表并退出fdisk。
4. 执行sudo nano /etc/fstab 打开fstab并把其中的/dev/mmcblk0p2改成/dev/sda1，Ctrl+x退出，回答Y，再回车保存退出，这步也可以再dd完成复制后再做。
5. 使用dd命令把SD卡第二分区内容镜像复制到SSD硬盘的sda1。命令：sudo dd if=/dev/mmcblk0p2 of=/dev/sda1 回车执行，然后等着复制成功，需要一段比较长的时间，所以千万别急着拔出来。等到显示3行文字，最后一行写着类似“xxx bytes (x GB) copied, x.x s, x.x MB/s”字样提示就表示成功复制完成了。
6. 修改启动项，命令：sudo nano /boot/cmdline.txt，将其中root=/dev/mmcblk0p2 修改为 root=/dev/sda1，同样的Ctrl+x退出，回答Y，再回车保存退出。
7. 执行sudo reboot命令重启机器，执行df -h查看挂载和容量使用情况。如果容量和挂载的硬盘不一致的话，则执行sudo resize2fs /dev/sda1进行自动调整。


```
# 1. check which is the system partition
$ cat /etc/fstab
# result is
# mmcblk0p2 mount on /


# 2. check ssd is which file
$ sudo fdisk -l
# may be ssd is /dev/sdb

# 3. copy system to ssd
$ sudo dd if=/dev/mmcblk0p2 of=/dev/sdb1 

```
