---
title: Webcam
permalink: /Webcam/
---

Configuration
=============

You need to specify the JPG URL of your webcams in the
/etc/opt/agocontrol/conf.d/webcam.conf like this (assuming two AXIS
webcams):

    [webcam]
    devices=http://192.168.1.2/axis-cgi/jpg/image.cgi,http://192.168.1.3/axis-cgi/jpg/image.cgi

You can also specify a local path to where your webcam software (i.e.
fswebcam) dumps it’s photo:

    [webcam]
    devices=file:///path/to/photofile.jpg