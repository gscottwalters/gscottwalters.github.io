---
layout: post
title: "12 Posts on 12c: Concurrent Statistics Collection"
date: 2014-12-08 16:30:00 +0000
tags: ["12c", "tcoug", "stats"]
excerpt: "Starting with Oracle 10gR2, a nightly maintenance job is included by default to collect statistics on the data in your database. While there have been significant improvements to the algorithms used…"
redirect_from:
  - /2014/12/12-posts-on-12c-concurrent-statistics.html
---
Starting with Oracle 10gR2, a nightly maintenance job is included by default to collect statistics on the data in your database. While there have been significant improvements to the algorithms used to calculate those statistics since it's initial release, these operations have all been single threaded. Now with Oracle 12c, DBAs can enable concurrent statistics collections. 

### Different than Parallel

This is different than parallel collection of statistics. Parallelism allowed for multiple threads to be used to collect statistics for a single database object or partition. Concurrent statistics collection allows for multiple jobs to run against a set of objects. Concurrent stats and parallel stats work together.

The Math, with no concurrency: 

*total threads = 1 \* parallelism*

*  
*

The Math, with concurrency: 

*total threads = \# of concurrent stats jobs \* parallelism*

This is a potentially dangerous situation. Adjusting parallelism and concurrency to find the correct balance. 

### Enable Concurrency

Concurrent statistics collection is managed by the JOB_QUEUE_PROCESSES initialization parameter. Make sure this is set to a sane value before enabling concurrent collections. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiE4DlW5DOSKA64hM-5f3BusY_vzmU294r7Va7iO2bzUmYaaiooFBB-sw2teFppeKVU2uypqBgsaApnH1n9rKQMUhE8GIzOHo4FBICVMzNVg3gNhYjf8XtEuuoO5JO5MnV38gJjFiUTa70/s1600/stats1.png)

In this case, up to 8 jobs can run concurrently. If there are no other jobs scheduled, all 8 could be statistics jobs. 

Next, use DBMS_STATS.SET_GLOBAL_PREFS to enable CONCURRENT jobs. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiZ5_IrILuXOzOewTHJBzIRNcDThdJwJMdnLrDyDlfbBEER4tt1evkiEnNY45TAjykbCk743Mft8umV_PlgYb1JaSht1dSaw-RXwG88wxzDvypN5nuQBcZKxRjSqcarCx2661mUG990X_M/s1600/Screen+Shot+2014-12-05+at+10.25.53+AM.png)

From this point forward, any execution of a DBMS_STATS.GATHER\_\*\_STATS procedure will execute with concurrency. 

Source: 

<https://blogs.oracle.com/optimizer/entry/gathering_optimizer_statistics_is_one>
