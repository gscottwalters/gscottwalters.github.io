---
layout: post
title: "You've got it -- Flaunt It (OEM Extensibility)"
date: 2014-04-09 19:08:00 +0000
tags: ["ioug", "manageability", "C14LV"]
excerpt: "Ray Smith @RaySmithACE http://oramanageability.wordpress.com How do you provide more value to other parts of the organization using OEM reports? Not really a question, but you can do that OEM. Custom…"
redirect_from:
  - /2014/04/youve-got-it-flaunt-it-oem-extensibility.html
---
Ray Smith  
 @RaySmithACE  
 [http://oramanageability.wordpress.com](http://oramanageability.wordpress.com/)

How do you provide more value to other parts of the organization using OEM reports? Not really a question, but you can do that OEM.

Custom Reports:

- You define the content
- You determine the refresh frequency
- you share the reports for answers!

Information Publisher Workscreen

- NOTE: Information Publisher will be replaced with BI Publisher at some point, Info Pub is still supported in 12c

- Create copy of Oracle Delivered Report

- General tab

- - add Title, category, etc
  - Target type is not necessary, default should be available to ALL targets

- Element tab

- - add Element, usually info from table

- Set schedule for refresh

- And you can email reports to others

- Access Tab will allow reports to be published w/o logging into OEM

- - http://yourconsole_url/public/reports/

Where do I get my data? 

- sysman.MGMT\$ views

- - when in doubt, try the obvious name to find the data

- create SCOOP Schema (or other report schema)

- - create an OEM Administrator

  - - grant EM_ALL_VIEWER

  - build your views as SCOOP

  - create public synonym to MGMT 

  - build reports 

**METRIC Extensions**

- Chapter 8 in 12c Cloud Control Guide

Extend Target Collections

- augment EM configuration data collected by agents
- search on and compare configurations

Enterprise Manager CLI

- Management service sis a java domain on Weblogic
- EM CLI verbs are java extensions
- EM CLI preinstalled on management server
- EM CLI client available from OMS
- E-17786-09 doc on EM CLI
- run from Management Server or Desktop, if client installed

If you like this information, checkout IOUG -- EM SIG.
