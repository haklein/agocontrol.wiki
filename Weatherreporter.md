---
title: Weatherreporter
permalink: /Weatherreporter/
---

Weather Reporter
================

The agoweatherreporter module uploads environment data such as
temperature to sites for weather crowd sourcing.

The module is listening for event.environment.temperaturechanged or
event.environment.humiditychanged events. The config file contains a
list of sensors that should be reported.

Supported weather bnetworks
---------------------------

-   [temperatur.nu](http://www.temperatur.nu/orter.html) - Swedish
    weather crowd sourcing site
-   [Weather Underground](https://www.wunderground.com/)

Configuration
-------------

Config file example

    [weatherreporter]
    log_level=INFO

    [General]
    Delay = 150
    sensors=S1-temp,S2-temp

    [WeatherUnderground]
    Password=<your password>
    Delay=151

    [temperatur.nu]
    Delay=152


    [S1-temp]
    Desc=Garage sensor
    UUID = <UUID of the device>>
    WU-Station=<station for Weather Underground>
    TN-Hash = <Temperature.nu API key>

    [S2-temp]
    Desc=Entrance sensor
    UUID = <UUID of the device>>
    TN-Hash = <Temperature.nu API key>

Parameters explained:
Delay - Delay between uploads, can be overrideen for each sensor

`[S1-temp]                - Just a name you select`
`TN- Hash                 - Temperatur.nu: The key you received when registering your station`
`WU-Station               - Weather Underground: Station name`
`Sensor = S1-temp,S2-temp - The agocontrol device names`
`UUID =                   - The agocontrol UUID for the device`

Install package
---------------

`sudo apt-get install agocontrol-weatherreporter`

Dependencies
------------

Likely depreciated:

`sudo apt-get install python-configobj`

or use:

&lt;&lt;Is this still needed?&gt;&gt;

`cd /home/`<your username>
`wget `[`https://pypi.python.org/packages/source/s/six/six-1.9.0.tar.gz`](https://pypi.python.org/packages/source/s/six/six-1.9.0.tar.gz)
`tar -xvf six-1.9.0.tar.gz`
`cd six-1.9.0`
`sudo python setup.py install`

Enable and start daemon
-----------------------

Then enable and start the daemon

`sudo systemctl enable agoweatherreporter.service`
`sudo systemctl start agoweatherreporter.service`