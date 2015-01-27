## Packages

General:

```
sudo apt-get install curl gcolor2 git vim
```

Database:

```
sudo apt-get install pgadmin3
```


## Misc 

* open file explorer: `nautilus <directory>`
* save brightness setting in ubuntu 14.04
  http://askubuntu.com/questions/3841/desktop-doesnt-remember-brightness-settings-after-a-reboot
* sublime text - make ctrl+tab go in order
  https://gist.github.com/cdransf/597561b6c22f9b633dd4
* volume control using `ctrl+alt+=` and `ctrl+alt+-`
* inserting mdash: `Ctrl+shift+U+2014` http://askubuntu.com/questions/31258/how-can-i-type-an-em-dash


### Ethernet Troubleshooting

```
ifconfig -a   # look for whether there's an ip address for eth0

sudo service network-manager restart
sudo dhclient -r
sudo dhclient eth0
```