# Hardware
~~[给树莓派挂载移动硬盘或U盘](http://shumeipai.nxez.com/2013/09/08/raspberry-pi-to-mount-the-removable-hard-disk.html)~~ 开机自动挂载会导致系统不能启动

```
# 解决中文显示问题 
$ mount -o iocharset=utf8 /dev/sda1 /samba

# 取消挂载
$ umount /dev/sda1
```

`开机自动挂载`把 `mount -o iocharset=utf8 /dev/sda1 /samba`
加入 /etc/rc.local

[samba中文乱码问题](http://sonice.blog.51cto.com/994545/230821/)
```
$ locale
# 如果是utf8 
$ vim /etc/samba/smb.conf

# 在 global 加入下面
#     display charset=utf8
#     unix charset=utf8
#     dos  charset=utf8

```

# Install
[Raspbian 中国软件源](http://shumeipai.nxez.com/2013/08/31/raspbian-chinese-software-source.html)

# Login with root

```
# Change root password
$ sudo passwd root

$ sudo vi /etc/ssh/sshd_config
# `PermitRootLogin without-password`
# Just below it, add the following line:
# `PermitRootLogin yes`
# Then restart SSH:

$ service ssh restart
```

# Delete 
[How To Add and Delete Users](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-an-ubuntu-14-04-vps)

# SSH login time out
```
$ sudo vi /etc/ssh/sshd_config
```
```
TCPKeepAlive yes
ClientAliveCountMax 4
ClientAliveInterval 15
```