---
title: Temperaturnu
permalink: /Temperaturnu/
---

This is a module getting temperature data from
[temperatur.nu](http://temperatur.nu) which is mainly relevant in
Sweden.

Configuration
=============

Parameters used from /etc/opt/agocontrol/conf.d/system.conf

`[system]`
`units=SI`

`# Coordinates for sunrise/sunset event`
`lat=56.05`
`lon=12.7`

`#Your mail adress`
`mailadress=a@b.c`

Lat/Lon will be used to locate the weather station with closest
proximity to you.

/etc/opt/agocontrol/conf.d/temperaturenu.conf

`[temperaturenu]`
`waittime=300`
`debug=false`

Waittime cannot be shorter than 300 seconds due to API constraints

Installation
============

`sudo apt-get install python-lxml`

Get source code from <http://pastebin.com/N8JKKQyE> and place
agotemperaturenu.pi in /opt/agocontrol/bin

`chmod +x /opt/agocontrol/binagotemperaturenu.pi`

Enable a service as per [Autostart
Devices](/haklein/agocontrol/wiki/Autostart_Devices "wikilink")