## Change apt-get source
[网易](http://mirrors.163.com/.help/ubuntu.html)
[http://wiki.ubuntu.org.cn](http://wiki.ubuntu.org.cn/%E6%BA%90%E5%88%97%E8%A1%A8)

## Install Ubuntu on RaspberryPi
[https://wiki.ubuntu.com](https://wiki.ubuntu.com/ARM/RaspberryPi)
<iframe width="560" height="315" src="https://www.youtube.com/embed/UGSQ7nzVCs4" frameborder="0" allowfullscreen></iframe>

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