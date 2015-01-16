```
ifconfig -a   # look for whether there's an ip address for eth0

sudo service network-manager restart
sudo dhclient -r
sudo dhclient eth0
```