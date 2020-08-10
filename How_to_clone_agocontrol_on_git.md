---
title: How to clone agocontrol on git
permalink: /How_to_clone_agocontrol_on_git/
---

How to clone ago control on github
----------------------------------

First create an empty repo on github named "agocontrol". After that run
the following commands to pull from upstream:

`mkdir agocontrol`
`cd agocontrol`
`git init`
`git remote add upstream `[`http://git.agocontrol.com/agocontrol/agocontrol.git`](http://git.agocontrol.com/agocontrol/agocontrol.git)` `
`git pull upstream master`
`git remote add origin `[`https://github.com/`](https://github.com/)<your github username here>`/agocontrol `
`git push -u origin master`