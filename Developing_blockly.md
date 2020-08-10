---
title: Developing blockly
permalink: /Developing_blockly/
---

Blockly developments
====================

The goal of this page is to explain how to have blockly environment to
update agocontrol blockly source code.

Prepare development environment
-------------------------------

### Download

-   Choose or create a root directory for blockly (we call it root in
    this document)
-   Checkout closure-library source code in your root dir:
    `svn checkout https://closure-library.googlecode.com/svn/trunk/ closure-library-read-only`
-   Checkout blockly source code in root dir:
    `svn checkout http://blockly.googlecode.com/svn/trunk/ static`
-   Checkout blockly lua source code in root dir:
    `svn checkout https://github.com/espertus/blockly-lua/trunk blockly-lua`
-   Jump into blockly main dir: `cd static`
-   Copy lua generator:
    -   `cp -a ../blockly-lua/generators/lua generators`
    -   `cp -a ../blockly-lua/generators/lua.js generators/`
-   Download agocontrol blockly source code:
    -   `wget "http://www.agocontrol.com/trac/browser/agocontrol.git/devices/blockly/agocontrol.html"`
    -   `wget "http://www.agocontrol.com/trac/browser/agocontrol.git/devices/blockly/yaml.min.js"`
    -   `wget "http://www.agocontrol.com/trac/browser/agocontrol.git/devices/blockly/patch_blockly.patch"`
    -   `wget "http://www.agocontrol.com/trac/browser/agocontrol.git/devices/blockly/patch_lua.patch"`
    -   `wget -O blocks/agocontrol.js "http://www.agocontrol.com/trac/browser/agocontrol.git/devices/blockly/blocks/agocontrol.js"`
    -   `wget -O generators/lua/agocontrol.js "http://www.agocontrol.com/trac/browser/agocontrol.git/devices/blockly/lua/agocontrol.js"`

### Patch

Some modules need to be patched:

-   root/static/build.py need to be patched to generate
    lua_compressed.js file: `patch -p1 < patch_blockly.patch`
-   root/static/generators/lua/\*.js need to be patched to remove
    deprecated warning: `patch -p1 < patch_lua.patch`

Development
-----------

The only files you need to modify are:

-   root/static/blocks/agocontrol.js
-   root/static/generators/lua/agocontrol.js

### Files content

-   blocks/agocontrol.js
    -   A global object called BlocklyAgocontrol that contains methods
        to get all needed stuff from agocontrol (list of devices,
        events, properties...)
    -   Some agocontrol specific blocks injected in Blockly editor.
-   generators/lua/agocontrol.js
    -   Lua generators for each agocontrol blocks (all blocks need to
        have a generator)

To create new blocks, the block factory available
*<file:///><root>/static/apps/blockfactory/index.html* may be really
useful. (Prefer using local block factory than online one because online
is not always up to date!)

Tests
-----

First of all you need to launch your browser with some parameters:

-   Chrome: chrome --disable-web-security or chromium-browser
    --disable-web-security under linux. In last version of
    Chrome/Chromium it is just necessary to install [the CORS
    extension](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi)
    and activate it.
-   Firefox: you must install [this
    extension](https://addons.mozilla.org/en-US/firefox/addon/forcecors/)
    and activate it (author website
    [1](http://www-jo.se/f.pfleger/forcecors)). Update: how to force
    installation of this extension under last Firefox version (&gt;29?):
    [2](http://www-jo.se/f.pfleger/forcecors-workaround)

This parameter/extension allow Cross Domain calls mandatory to load
schema.yaml and deviceMap.yaml files. Then open
*<file:///><root>/static/agocontrol.html* in your browser, you should
see blockly workspace and a button below. Make your modifications on
agocontrol.js files and reload webpages. Use a javascript debugger tool
like firebug or browser integrated one to check javascript errors.

Compilation
-----------

After validating your file modifications, you need to compile blockly
before committing your final release. The compilation tool is directly
provided by blockly and require python installed:

-   Go to root/static
-   And execute command `python build.py`
-   Check output and check errors.

This compilation generates compressed files:

-   *root/blocks_compressed* containing all blocks
-   *root/blockly_compressed* containing blockly core and useful libs
-   *root/lua_compressed* containing lua script generator

**/!\\ too much compilation during a day will ban you from google server
until the end of the day (compilation are done remotely)**

Commit changes
--------------

If everything went fine, you need to commit 3 new files to agocontrol
git repository:

-   Copy *blocks_compressed.js*, *blockly_compressed.js* and
    *lua_compressed* to
    *<agocontrol_repository>/core/rpc/html/js/blockly*
-   Copy source code *root/blocks/agocontrol.js* and
    *blocks/generators/lua/agocontrol.js* to
    *<agocontrol_repository>/devices/blockly/*
-   Add files to git, commit and push files.

Resources
---------

-   [Blockly website](http://code.google.com/p/blockly/)
-   [Blockly block
    factory](https://blockly-demo.appspot.com/static/apps/blockfactory/index.html)
-   [Blockly block
    tutorial](http://code.google.com/p/blockly/wiki/Tutorial_CreateYourFirstBlock)
-   [Blockly lua project](https://github.com/espertus/blockly-lua)