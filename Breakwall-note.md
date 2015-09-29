```
$ sudo sysctl -w net.ipv4.ip_forward=1
```

Uncomment this line in `/etc/sysctl.conf`
```
#net.ipv4.ip_forward=1
```

```
$ sudo vim /etc/network/interfaces
```