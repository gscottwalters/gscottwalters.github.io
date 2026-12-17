---
layout: post
title: "12 Posts on 12c: Transform to Disable Logging"
date: 2014-12-05 16:00:00 +0000
tags: ["12c", "tcoug", "datapump"]
excerpt: "Archive logging during import operations can be disabled. By disabling archive logging, we accept the trade-off of recovery with reduced resource contention on the database during data loads and…"
redirect_from:
  - /2014/12/12-posts-on-12c-transform-to-disable.html
---
Archive logging during import operations can be disabled. By disabling archive logging, we accept the trade-off of recovery with reduced resource contention on the database during data loads and index rebuilds on import.  Disabling archive logging is especially handy for those DBA performing table or schema refreshes on a regular basis in non-production environments where recovery is less of a concern.  

Disabling archive logs can be performed on import operations invoked by command-line and parameter file. To disable archive logs on import, specify the following parameter: 

TRANSFORM=DISABLE_ARCHIVE_LOGGING:Y

The screenshot below shows how this may be using during an import and remap to new schema.  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgZcCaMXxObWNsKlwWuen3eKMq7lZMj2M95aQW2udsYGSeVy0Gih7MIFv2Zqx8Q6-xAiE2MNjQ8Q2fls7ttemei7gSsX_pu7uvfcWtw7DketFckmjH1qlJnHrU28JIyE1wlxhb4ZQAQSpI/s1600/arc1.png)

DBMS_DATAPUMP allows for additional granularity by accepting options to disable archive logs at the index or table level specifically. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgakTZYLePVyzqZZOI3_mAOtd3lPYgL1zxXHrTJ_Xny7gyc56HOy34nLSjKsUcP6NFW0stR6qJE-7FShX8SgxjPYkqKcVekFf6OJFKvIqIztrWA05mG6oO2I-6zyC98ELhyphenhyphenvNa9Dsk7RNY/s1600/Screen+Shot+2014-12-05+at+8.15.56+AM.png)

**NOTE**: This parameter is ignored for create table  and index operations if the database or tablespace is in FORCE LOGGING mode. 

**Source**: 

<https://docs.oracle.com/database/121/ARPLS/d_datpmp.htm#ARPLS66050>
