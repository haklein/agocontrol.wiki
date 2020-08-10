---
title: Rain8Net
permalink: /Rain8Net/
---

Rain8net
========

Ago control supports [rain8net](http://www.wgldesigns.com/rain8pc.html)
irrigation controller. You easily can install the package:

agocontrol-rain8net

Configuration
-------------

Create a device settings file /etc/opt/agocontrol/conf.d/rain8net.conf

This example would specify a rain8net device that shows up as serial
port:

`[rain8net]`
`device=/dev/ttyS0`

A switch will be created for each port on the rain8 controller

Startup
-------

Start the service:

`systemctl start agorain8net.service`