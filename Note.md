## Change apt-get source
* [网易](http://mirrors.163.com/.help/ubuntu.html)
* [http://wiki.ubuntu.org.cn](http://wiki.ubuntu.org.cn/%E6%BA%90%E5%88%97%E8%A1%A8)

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