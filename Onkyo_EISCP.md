---
title: Onkyo EISCP
permalink: /Onkyo_EISCP/
---

Onkyo eISCP device support
==========================

The Onkyo eISCP protocol, which is used by many Onkyo AV Receivers, is
implemented with the help of the onkyo-eiscp upstream project:
<https://github.com/miracle2k/onkyo-eiscp> It is provided in the
agocontrol-iscp package.

Configuration
=============

The ago control Onkyo interface auto detects devices. There is no need
for any configuration.

Supported commands
==================

Currently it supports on, off, mute, unmute, mutetoggle, vol+, vol-,
setlevel (volume from 0-100) and setinput (with an input parameter).