## Keyboard shortcuts

Terminal

* `ctrl + alt + t` open new window from anywhere (even when terminal is currently closed)
* `ctrl + shift + t` open new tab
* `ctrl + shift + n` open new window

Bash

* `ctrl + r` search for past matching commands (hit `ctrl + r` repeatedly to get additional matches)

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

* bonjour - access local development server with `your-computer-name.local:3000`
  or just port forward with ssh: `ssh -L 3000:localhost:3000 <user>@<ip_addr or computer_name.local>`
  * with rails 4.2, you now would need to do `rails server -b 0.0.0.0` to be able to hit <hostname>.local:3000
* open file explorer: `nautilus <directory>`
* save brightness setting in ubuntu 14.04
  http://askubuntu.com/questions/3841/desktop-doesnt-remember-brightness-settings-after-a-reboot
* volume control using `ctrl+alt+=` and `ctrl+alt+-`
* inserting mdash: `Ctrl+shift+U+2014` http://askubuntu.com/questions/31258/how-can-i-type-an-em-dash


### Ethernet Troubleshooting

```
ifconfig -a   # look for whether there's an ip address for eth0

sudo service network-manager restart
sudo dhclient -r
sudo dhclient eth0
```