---
title: Simulator
permalink: /Simulator/
---

ago control Device Simulator
============================

If you have now hardware which is supported now you can try our ago
control simulator. The simulator is also a good start for developers who
want to create their own device. The simulator is right now available
via GIT from our source tree. This are your steps:

` cd /usr/src`
` git clone `[`http://agocontrol.com/agocontrol.git`](http://agocontrol.com/agocontrol.git)
` cp /usr/src/agocontrol/devices/agosimulator.py /opt/agocontrol/bin `
` python /opt/agocontrol/bin/agosimulator.py`

You also can start the ago control simulator in a screen session:

`cd /opt/agocontrol/bin `
`screen -S agosimulator`
`python agosimulator.py`