---
title: Main Page
permalink: /Main_Page/
---

<div style="float:right">
__TOC__

</div>
[<File:ago-control-logo.png>](/File:ago-control-logo.png "wikilink")

What is ago control?
--------------------

ago control is a framework for device control. The aim is to provide a
complete home automation solution. It can also be used in other areas,
like agriculture. ago control uses an AMQP Enterprise Message Bus as
communication backend, a lightweight protocol, readable by humans and
machines, modern and modular architecture, cloud features and more!

ago control boasts great performance and also runs on embedded devices
like the [Raspberry Pi](http://www.raspberrypi.org/) and multiple plug
computes like
[Sheevaplug](http://www.globalscaletechnologies.com/t-sheevaplugs.aspx),
[Guruplug](http://www.globalscaletechnologies.com/t-guruplugdetails.aspx)
and Pogoplug.
It has support for many devices and protocols like
[Z-Wave](http://www.z-wave.com/),
[KNX](http://en.wikipedia.org/wiki/KNX_(standard)), [433 Mhz
trancievers](/433Mhz "wikilink"),
[EnOcean](http://www.enocean.com/en/home/),
[X10](http://x10pro-usa.com/),
[1wire](http://www.maximintegrated.com/products/1-wire/), [Asterisk
PBX](http://www.asterisk.org/),
[Dreambox/Enigma2](http://en.wikipedia.org/wiki/Dreambox), Onkyo eISCP
AVR, [Chromoflex USP3 RGB LED
dimmer](http://wiki.linuxmce.org/index.php/Chromoflex_RGB_LED), APC
Power Distribution Unit (PDU), [DMX Interfaces via the
OpenLightingArchitecture
(OLA)](http://www.opendmx.net/index.php/Open_Lighting_Architecture),
[Phillips TV sets (Jointspace)](http://jointspace.sourceforge.net/),
[Arduino Firmata](http://arduino.cc/en/reference/firmata), [IRTrans
Ethernet consumer infrared blaster](http://www.irtrans.de/de/index.php),
[Kwikwai HDMI CEC Ethernet bridge](http://www.kwikwai.com/), Rain8net
irrigation controller, Webcam support, and [BlinkM
LED](http://thingm.com/products/blinkm) support. ago control is easy to
extend and has a growing list of user submitted device drivers.

Additional help can be found on the [ago control
forums](http://www.agocontrol.com/forum/index.php) and/or on IRC via
freenode.net in channel \#agocontrol .

Getting started
---------------

**Introduction**

-   [ago control basics](/Readme1st "wikilink") - Start here. Learn the
    basics behind ago control

**Installation**

-   [Install ago control on Debian
    Jessie](/ago_control_install_debian_jessie "wikilink")
-   [Install ago control on Debian
    Wheezy](/ago_control_install_debian_wheezy "wikilink")
-   Install ago control on Fedora 17
-   [Install ago control on Raspberry Pi
    (Headless)](/Raspberry_Pi "wikilink")
-   [Compiling from source](/CompilingSource "wikilink")

**Usage**

-   [ago control Web Admin](/agoAdmin "wikilink") - Configure and
    monitor devices, events and scenarios using ago control Web Admin
-   [Logging](/Logging "wikilink") - Runtime & debug logging
-   [SecuritySystem](/SecuritySystem "wikilink") - Description of the
    security system in ago control

**Device Specific**

-   [1Wire](/1Wire "wikilink") - 1Wire interface set up
-   [Asterisk](/AsteriskPBXHowTo "wikilink") - Set up Asterisk PBX with
    ago control in 5 Minutes
-   [KNX](/KNX "wikilink") - KNX set up
-   [Tellstick](/Tellstick "wikilink") - Tellstick configuration
-   [X10](/X10 "wikilink") - X10 configuration
-   [Z-Wave](/zwave_basics "wikilink") - The basics about setup,
    inclusion, association and parameters of a Z-Wave device
-   [MySensors](/MySensors "wikilink") - MySensors configuration

System overview
---------------

### Core Components

Listed below are the various components that monitor and act upon system
variables and various input devices configured within the ago control
system:

-   [Resolver](/Resolver "wikilink") - The central component that
    handles device "registrations" and does name resolving
-   [Timer](/Timer "wikilink") - The timer component of ago control used
    to trigger time based events
-   [Eventconfiguration](/Event "wikilink") - The component that uses
    user defined triggers matching certain criteria and then acts upon
    them as defined by an action
-   [Scenarioconfiguration](/Scenario "wikilink") - The component used
    to group ago control commands to create simple or complex actions
    that can be triggered by events, from the dashboard, or from
    floorplans
-   [RPC Interface](/RPC "wikilink") - The server side component of ago
    control web admin
-   [Web Admin](/agoAdmin "wikilink") - Configure and monitor devices,
    events and scenarios using ago control Web Admin
-   [Data Logger](/DataLogger "wikilink") - The data logger logs all
    events which are sent by devices
-   [Blockly](/Blockly "wikilink") - An easy way to create actions
    without any computer skills (or a little bit) using blocks
    construction
-   [SecuritySystem](/SecuritySystem "wikilink") - Alarm system
    functions

### Device Interfaces

Listed below are various device interfaces for ago control:

**Communications**

-   [Asterisk PBX](/Asterisk_PBX "wikilink")
-   [AgoAlert](/AgoAlert "wikilink"): Send sms, email, tweet, push
    notifications

**Raspberry Pi (rpi) specific**

-   [Raspberry Pi 1Wire](/RaspberryPi1Wire "wikilink")
-   [Raspberry Pi GPIO](/RaspberryPiGPIO "wikilink")
-   [Raspberry Pi Camera](/Raspberry_Pi_Camera "wikilink")
-   [Raspberry Pi K-Thermocouple with
    MAX31855](/Raspithermocouple "wikilink")

**Development**

-   [Arduino Firmata](/Firmata "wikilink")
-   [Global Cache GC100](/GC100 "wikilink")
-   [I2C device support](/I2C "wikilink")
-   [Simulator](/Simulator "wikilink")

**Device Specific**

-   [1Wire](/1Wire "wikilink")
-   [Asterisk](/AsteriskPBXHowTo "wikilink")
-   [IPX800-v3 board](/IPX800-v3_board "wikilink")
-   [KNX](/KNX "wikilink")
-   [X10](/X10 "wikilink")
-   [Z-Wave](/zwave_basics "wikilink")

**Entertainment & Multimedia**

-   [Dreambox/Engima2](/Dreambox/Engima2 "wikilink")
-   [Irtrans Ethernet](/IrtransEthernet "wikilink")
-   [JointSpace](/JointSpace "wikilink")
-   [Kwikwai HDMI CEC](/Kwikwai "wikilink")
-   [Onkyo EISCP](/Onkyo_EISCP "wikilink")
-   [Squeezebox](/Squeezebox "wikilink")
-   [Yamaha](/Yamaha "wikilink")

**Enviromental**

-   [rain8net irrigation device](/Rain8Net "wikilink")
-   [Weather](/Weather "wikilink")
-   [Weatherreporter](/Weatherreporter "wikilink")
-   [MQTT](/MQTT "wikilink")

**Lighting**

-   [BlinkM RGB LED](/BlinkM "wikilink")
-   [Chromoflex USP3](/Chromoflex_USP3 "wikilink")
-   [DMX - Open Lighting Architecture](/OLA "wikilink")

**Power Management**

-   [APC Switched Rack PDU](/APC "wikilink")
-   [EnOcean](/EnOcean "wikilink") - Energy monitoring

**Security & Monitoring**

-   [Webcam](/Webcam "wikilink")
-   [Wifi Device Detect](/WifiDeviceDetect "wikilink")
-   [Distance with sonar sr-hc04](/sonar "wikilink")

Development Notes
-----------------

-   [Git](/Git "wikilink") - Git and Account information for developers
-   [Message Reference](/Message_Reference "wikilink") - How we use qpid
    messages
-   [MessageFormat](/MessageFormat "wikilink") - exact specification of
    message/response content
-   [MessageFormat\#commandHandler_response](/MessageFormat#commandHandler_response "wikilink") -
    Standardised responses for the command handler
-   [Developing tutorial](/Developing_tutorial "wikilink") - Collection
    of information of interest to developers
-   [Development environment](/Development_environment "wikilink") - How
    to set up a developmnent/build environment
-   [Example Device](/Example_Device "wikilink") - easily create your
    own custom devices for use in ago control
-   [Autostart Devices](/Autostart_Devices "wikilink") - learn to set up
    your custom devices so they automatically start on boot
-   [LUA Scripting](/LUA_Scripting "wikilink") - add more control using
    LUA scripting
-   [Adding a new device type](/Adding_a_new_device_type "wikilink") -
    tutorial for adding a new device type
-   [Basic Security for Web
    Access](/BasicSecurityforWebAccess "wikilink") - Add
    username/password log in for web access
-   [Python code style](/Python_code_style "wikilink")
-   [Agologging](/Agologging "wikilink") - discussion on standalone ago
    control logging functionality
-   [Translation](/Translation "wikilink") -Translate agocontrol to a
    new language
-   [File locations](/File_locations "wikilink") - File locations for
    all files in a running system

Roadmap
-------

-   [GoalsV1.0](/GoalsV1.0 "wikilink")
-   [GoalsV2.0](/GoalsV2.0 "wikilink")

Example Setups
--------------

-   [User:CrawTech](/User:CrawTech "wikilink")
-   [User:JoakimL](/User:JoakimL "wikilink")
