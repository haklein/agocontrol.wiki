---
title: Raspberry Pi Camera
permalink: /Raspberry_Pi_Camera/
---

Raspberry pi Camera device
==========================

This device enables the pi camera as a security camera

Installation
============

Follow this to enable the camera <http://www.raspberrypi.org/camera>

`sudo apt-get install agocontrol-raspicamera`

Known problems
==============

Resolution
----------

Due to a bug in python-qpidd the camera can only display a very low
resolution image

1-wire conflict
---------------

If you are using any 1-wire GPIO devices you have to add the following 2
lines at the beginning of /etc/modules

`w1-gpio`
`w1-therm `

`sudo nano /etc/modules`

<https://github.com/raspberrypi/linux/issues/435>