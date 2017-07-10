# BreakWall
* [分享一个用树莓派+SS+ChinaDNS+bandwagon 做网关的帖子](http://blog.csdn.net/lostgdi/article/details/42643645)
* [Raspberry Pi 翻墙网关配置](http://briteming.blogspot.com/2013/02/raspberry-pi_11.html)
* [智能翻墙: 树莓派 + shadowsocks](http://www.darkbull.net/article/fanqiang_through_raspberrypi/)
* [Raspberry Pi 翻墙网关配置](http://yach.me/articles/obfsproxy+openvpn.html)

Add following lines at last of `/etc/samba/smb.conf`

```
[share]
        path = /samba
        guest ok = yes
        read only = no
        browseable = yes
        public = yes
        writable = yes
        create mask = 0700
```

# Download
* [树莓派做下载机，Aria2！](http://shumeipai.nxez.com/2014/07/01/raspberry-pi-do-download-machine-aria2.html)
* [用树莓派搭建BT下载服务器](http://shumeipai.nxez.com/2013/09/08/raspberry-pi-bt-download-servers.html)
* [玩转 Buffalo LS-XL 之 aria2 实现迅雷离线下载](http://felixqu.com/2013/03/31/buffalo-ls-xl-aria2-setup/)
# MediaCenter
* [用树莓派建立家庭媒体中心](http://shumeipai.nxez.com/2013/09/11/family-media-center.html)
* [树莓派学习笔记（5）：成功实现NAS家庭服务器（流媒体播放、文件共享及下载机）](http://www.cnblogs.com/xiaowuyi/p/4051238.html)