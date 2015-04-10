##ubuntu 

**On the beaglebone black**  
```
$ ifconfig usb0 192.168.7.2
$ route add default gw 192.168.7.1
$ echo "nameserver 8.8.8.8" >> etc/resolv.conf
```

**on the linux pc**
```
$ sudo su
$ #eth0 is my internet facing interface, eth3 is the BeagleBone USB connection
$ ifconfig eth3 192.168.7.1
$ iptables --table nat --append POSTROUTING --out-interface eth0 -j MASQUERADE
$ iptables --append FORWARD --in-interface eth3 -j ACCEPT
$ echo 1 > /proc/sys/net/ipv4/ip_forward
```
`eth3` will be changed by user's `ifconfig` state  

##Mac OS X
We need a change static ip of bealgebone's usb0
change 192.168.2.2 (for mac os x internet sharing)
http://ewong.me/changing-usb0-ip-address-on-the-beaglebone-black/

and then 
**On the Beaglebone black**  
```
$ ifconfig usb0 192.168.2.2
$ route add default gw 192.168.2.1
$ echo "nameserver 8.8.8.8" >> /etc/resolv.conf
```

**On the macbook**
change preference of sharing state 