## [Change apt-get source](http://mirrors.163.com/.help/ubuntu.html)
## [Install Ubuntu on RaspberryPi](https://wiki.ubuntu.com/ARM/RaspberryPi)

## [Linux Basics - Set A Static IP On Ubuntu](https://www.howtoforge.com/linux-basics-set-a-static-ip-on-ubuntu)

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