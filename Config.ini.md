---
title: Config.ini
permalink: /Config.ini/
---

system.conf
===========

The file /etc/opt/agocontrol/conf.d/system.conf is used to configure the
core settings for the components of ago control. Here is an example
config:

    [system]
    uuid=1258d9f3-47d6-4548-a2ad-3e422d336909
    broker=127.0.0.1

    # when you change username and/or password, you also need to adjust the qpid sasl db to reflect the change
    username=agocontrol
    password=letmein
    units=SI

    # coordinates for sunrise/sunset event calculation
    lat=47.07
    lon=15.42

    # debug: WARN, DEBUG
    debug=WARN

-   Note- Use "SI" for Metric and "IP" for the Inch-Pound system.