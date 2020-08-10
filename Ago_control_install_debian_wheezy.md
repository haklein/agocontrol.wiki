---
title: Ago control install debian wheezy
permalink: /Ago_control_install_debian_wheezy/
---

ago control Install Debian Wheezy
=================================

Please mind that you should set up ago control on a development system
before you install it on any productive system and that we use systemd
for smooth process handling. You can download Debian Wheezy here:
[<http://www.debian.org/devel/debian-installer/>](http://www.debian.org/devel/debian-installer/)

Installation of ago control packages
------------------------------------

### Install apt key

`wget -O - `[`http://mirror.at.agocontrol.com/debian/conf/agocontrol.gpg.key`](http://mirror.at.agocontrol.com/debian/conf/agocontrol.gpg.key)` | apt-key add -`

### Add Sources

Lastest unstable development packages:

    echo "deb http://mirror.at.agocontrol.com/debian unstable main" >> /etc/apt/sources.list

Release 1.0 candidate:

    echo "deb http://mirror.at.agocontrol.com/debian testing main" >> /etc/apt/sources.list

### Install ago control

`apt-get update`
`apt-get install agocontrol`

Optional packages for hardware and extra feature support:

-   agocontrol-cloud - ago Cloud automation system suport on
    [cloud.agocontrol.com](http://cloud.agocontrol.com)
-   agocontrol-owfs - Device for 1-Wire Hardware
-   agocontrol-zwave - Device for Z-Wave Hardware
-   agocontrol-meloware - Device for Meloware iPhone App
-   agocontrol-alert - Device for to communicate via sms, email, tweet,
    push notifications
-   agocontrol-rrdtool - Device for RRDtool graphs, plot, and lists of
    your measuring sensors

**HINT:** Systemd Startup Script Support - If you want the ago control
services to be started automatically we **strongly** recommend to
install this:

`apt-get install systemd systemd-sysv`

**IMPORTANT:** After installing systemd you should **reboot** your
system

*' Configuring qpidd at installation dialog*'

Please enter the password for the Qpid daemon administrator.
Administrator password:

''' type any password you want '''

You need to restart qpid as the agocontrol package changes the ACL
configuration.

edit config file (optional)
---------------------------

The [System.conf](/haklein/agocontrol/wiki/System.conf "wikilink") file is located here:

`/etc/opt/agocontrol/conf.d/system.conf`

This page lists all available sections:
[System.conf](/haklein/agocontrol/wiki/System.conf "wikilink")

add udev rules (optional)
-------------------------

If you have more than one USB device attached, then you need to know to
exactly which ttyUSB0/ttyUSB1 etc that you device is attached. This
might change after each reboot. The task is to setup an alternative
usbdevice like the below example uses the names /dev/usbowfs and
/dev/usbzwave and /dev/usbmysensor.

    echo '# OWFS 1 Wire USB Adapter LinkUSBi
    SUBSYSTEMS=="usb", ATTRS{idVendor}=="0403", ATTRS{idProduct} =="6001", SYMLINK+="usbowfs", RUN+="/bin/systemctl restart agoowfs.service"

    # Vera Z-Wave USB Stick - Cygnal Integrated Products, Inc.
    SUBSYSTEMS=="usb", ATTRS{idVendor}=="10c4", ATTRS{idProduct} =="ea60", SYMLINK+="usbzwave", RUN+="/bin/systemctl restart agozwave.service"'> /etc/udev/rules.d/99-agocontrol.rules

You need to know your idVendor=xxxx and idProduct=yyyy. get like below
your prompt will show something like this: Bus 001 Device 002: ID
xxxx:yyyy Standard Microsystems Corp.

`lsusb `
`Bus 001 Device 002: ID 0424:9514 Standard Microsystems Corp. `
`Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub`
`Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp. `
`Bus 001 Device 004: ID 10c4:ea60 Cygnal Integrated Products, Inc. CP210x UART Bridge / myAVR mySmartUSB light`
`Bus 001 Device 005: ID 1a86:7523 QinHeng Electronics HL-340 USB-Serial adapter`

If you have mysensor.org device and need to modify the file:

`sudo nano /etc/udev/rules.d/99-agocontrol.rules `

Add the mysensor alternative usbdevice. In my case xxxx=1a86 and
yyyy=7523

    # MySensor.org serial gateway
    SUBSYSTEMS=="usb", ATTRS{idVendor}=="1a86", ATTRS{idProduct} =="7523", SYMLINK+="usbmysensor", RUN+="/bin/systemctl restart agomysensors.service"

Load the new rule:

`udevadm trigger`

Check the new alternative usbdevice (Don't care about the date stamp. a
RPI device doesn't have hwclock and after each reboot timestamp is 1970.
ntpdate is fixing internal date after network is up)

`ls -l /dev/usb* `
`lrwxrwxrwx 1 root root 7 Jan  1  1970 /dev/usbmysensor -> ttyUSB1 `
`lrwxrwxrwx 1 root root 7 Jan  1  1970 /dev/usbzwave -> ttyUSB0`

Or display detailed USB device info with:

`udevadm info --query=all --attribute-walk --name=/dev/ttyUSB0`

Remember to update your conf files to use the new alternative
/dev/usbzwave:

    sudo nano /etc/opt/agocontrol/conf.d/zwave.conf
    [zwave]
    #device=/dev/ttyUSB0
    device=/dev/usbzwave

Same goes for mysensor conf file:

    sudo nano /etc/opt/agocontrol/conf.d/mysensors.conf
    [mysensors]
    #device=/dev/ttyUSB1
    device=/dev/usbmysensor

start / stop / autostart services
---------------------------------

**Configue service autostart** This will enable all services:

    /opt/agocontrol/bin/agoctrl.sh enable

You can also use "systemctl enable <service>" to manually enable
specific services. ""Start components"" This will start all installed
components:

`/opt/agocontrol/bin/agoctrl.sh start`

Final steps
-----------

If you do not have additional hardware like Z-Wave or 1-Wire you can
start the **ago simulator** to simulate some devices:
[Simulator](/haklein/agocontrol/wiki/Simulator "wikilink")

### Access the admin interface

<http://127.0.0.1:8008/>

**Hint:** You may change "127.0.0.1" to your hostname or ip-address.