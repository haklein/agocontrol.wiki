---
title: File locations
permalink: /File_locations/
---

Agocontrol file locations
=========================

File locations can vary depending on installation. This is the default
locations for Linux installs.

Configuration files
-------------------

/etc/opt/agocontrol/

| Sub dir   | Content                                                                                   |
|-----------|-------------------------------------------------------------------------------------------|
| conf.d/   | All configuration files                                                                   |
| db/       | Inventory database                                                                        |
| lua/      | This is where Blockly stores LUA scripts and also where you'll place your own LUA scripts |
| maps/     | Core system state directory                                                               |
| ozw/      | OpenZWave configuration files                                                             |
| rpc/      | Certificatate (containing key file)                                                       |
| schema.d/ | All yaml schemas for the system                                                           |
| ui/       | This is where the web UI stores some configuration files                                  |
| uuidmap/  | State directory, various programs store state as JSON files                               |

Executables
-----------

`- /opt/agocontrol/bin`
`- /usr/lib/python2.7/dist-packages/agoclient/`

Database
--------

Also contains the Datalogger's log files

`- /var/opt/agocontrol/`