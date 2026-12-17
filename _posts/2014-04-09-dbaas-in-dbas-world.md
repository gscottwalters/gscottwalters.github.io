---
layout: post
title: "DBaaS in a DBAs World"
date: 2014-04-09 23:52:00 +0000
tags: ["cloud", "ioug", "C14LV"]
excerpt: "Why Database as a Service - standardize and optimze environment - self-service portal for database creation, etc Options for database as a service for creation - DBCA Template - SnapClone - Schema…"
redirect_from:
  - /2014/04/dbaas-in-dbas-world.html
---
Why Database as a Service

- standardize and optimze environment 
- self-service portal for database creation, etc

Options for database as a service for creation

- DBCA Template
- SnapClone
- Schema Refresh

How much can you do with DBaaS?

- Schema as a service
- new optimization with RAT
- ability to add data-masking
- ability to automate preliminary and post-scripting
- full-featured chargeback

Making a SnapClone

- Image from production
- masking/sub-setting
- moves it into Test-Master database
- All other databases are created using Test-Master

Rapid Start Kit

- simplifies the creation of creation steps for the database pools, zones, etc
- python scripts which call EMCLI commands and a setup or XML config files
- deploy changes on a global level (many targets)
-   

------------------------------------------------------------------------

So, Kellyn Pot'Vin is an awesome speaker, and knows a LOT about OEM. She knows so much that I'm going to stop taking notes and just try to listen. Fortunatly, she has uploaded her slides AND a whitepaper on the topic (and all her topics).
