---
title: System.conf
permalink: /System.conf/
---

system.conf
===========

The file /etc/opt/agocontrol/conf.d/system.conf is used to configure the
core components of ago control. Here is an example config:

    [system]
    uuid=1258d9f3-47d6-4548-a2ad-3e422d336909
    broker=127.0.0.1

    username=agocontrol
    password=letmein
    units=SI

    # coordinates for sunrise/sunset event calculation
    lat=47.07
    lon=15.42

    # debug: WARN, DEBUG
    debug=WARN