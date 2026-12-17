---
layout: post
title: "Mastering Enterprise Manager 12c"
date: 2014-04-09 21:22:00 +0000
tags: ["ioug", "manageability", "C14LV"]
excerpt: "Oracle 12c is the 'center of the oracle universe'. OMS - Oracle Database, repository - emcli - console - agents Autodiscoverty - a way for EM to automatically search for targets - can be configured…"
redirect_from:
  - /2014/04/mastering-enterprise-manager-12c.html
---
Oracle 12c is the 'center of the oracle universe'.

OMS

- Oracle Database, repository
- emcli
- console
- agents

Autodiscoverty

- a way for EM to automatically search for targets

- can be configured to pool for targets regularly

- can pool on a range of IP address ranges

- Inspecting Targets

- - managed targets 
  - Discovered targets

- Promote discovered target to managed

Monitoring Templates

- ensures consistant monitors for groups of targets

- can modify at any time

- - but have to re-apply to all deployed targets

Insident Rules sets

- rules for which you like to be notified for

- can be deployed to targets, groups, or all

- - **Kellyn's rule: Don't use create white noise**

- Warnings?

- - set critcal setting thresholds
  - set warning thresholds for metric alerts
  - Professional preference on this...

- when to change a rule:

- - notification does not provide value
  - always retain the email notificiation to ensure you are editing the correct notification

Edit Actions

- choose if it should be done for all actions
- create insident, auto assign
- set a priority and update

\[Author Note: almost word-for-word from slides, will try to update later.\]

Groups are simple ways to group targets.  
 Admin Groups

- Plan out line of business, lifesycle status

- - Line of business

-
