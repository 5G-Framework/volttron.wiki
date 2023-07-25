# [Video about how to setup Rapsberry Pi and install OS](https://www.youtube.com/watch?v=7rcNjgVgc-I&t=608s&ab_channel=Wagner%27sTechTalk)

# How to install Raspberry Pi OS using Raspberry Pi Imager
```
sudo apt install rpi-imager
```
Reference: https://www.raspberrypi.com/software/
* Use this imager GUI, and make a boost up micro SD card
* Choose other OS -> 64 bit OS

* Make sure to register the device before using the BNL ethernet.

# How to ssh into Raspberry Pi
```
sudo raspi-config
```
* Select the following three contents
 - `3 Interface Options`
 -  `P2 SSH`
 - `Finish`

Using the other machine
```
ssh <username>@<ipaddress>
```

1. Check the IP address using a router web page if using a home WiFi
or
2. Check the IP address directly using the Raspberry Pi
```
ifconfig
```

## SSH
* Generate ssh keygen
```
ssh-keygen
```
* Setup the ssh in github using the key.

## Update
```
sudo apt update
sudo apt upgrade
```

* install emacs
```
sudo apt install emacs -y
```

* change color theme in emacs
```
M-x customize-themes
```

* Add .bash_aliases