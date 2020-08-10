---
title: Imperihome
permalink: /Imperihome/
---

Support for smart phone control app
[ImperiHome](http://www.evertygo.com/imperihome)

Installation
------------

Install with

`sudo apt-get install agocontrol-imperihome`

Then enable and start the daemon

`sudo systemctl enable agoimperihome.service`
`sudo systemctl start agoimperihome.service`

Configuration
-------------

At least for local access no changes to imperihome.conf is needed

The following parameters can be set; default value shown after equals
sign

`ports=8088 (list of ports, e.g. 8088,8089. One web server thread is started for each)`
`htdocs=`

<default HTML dir>
`numthreads=3`
`domainname=agocontrol`

Set up user/password access, as per
[BasicSecurityforWebAccess](/haklein/agocontrol/wiki/BasicSecurityforWebAccess "wikilink")

Configure in the app, add your system as "ImperiHome Standard System"

Local API Base Url: e.g. <http://192.168.1.1:8088>

Login - user and password as set above (.htaccess)