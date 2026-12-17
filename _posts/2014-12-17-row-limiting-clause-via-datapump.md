---
layout: post
title: "Row-Limiting Clause via DataPump"
date: 2014-12-17 16:03:00 +0000
tags: ["datapump", "12c"]
excerpt: "The row-limiting clause in Oracle 12c is available for use in a variety of ways and applications. I've discussed two of them in this blog (CTAS with Row-Limiting…"
redirect_from:
  - /2014/12/row-limiting-clause-via-datapump.html
---
The row-limiting clause in Oracle 12c is available for use in a variety of ways and applications. I've discussed two of them in this blog ([CTAS with Row-Limiting Clause](/blog/12-posts-on-12c-ctas-with-row-limiting/) and [Row-Limiting Clause with Effective Dated Rows](/blog/12-posts-on-12c-row-limiting-clause-w/)). 

With Oracle DataPump, you can use the Row-Limiting Clause by specifying it as part of a subquery data filter. See the example below: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhDkI6rYLRTJaJSGEGuZ-Eo6rt_VwjzB5mGEoDU5KayLN9JnIr8XgTsExRvOeMWL7nKcmKzDC-shkcmr45AwJWYUsqII7_ug0OQq5bMYDk4WT9N6j5X4t90n6Spf28NoqOVROB2sje7qs4/s1600/Screen+Shot+2014-12-16+at+10.01.35+AM.png)

DataPump still continues to have the SAMPLE data_filter, but samples taken this way are applied to block level samples, not row level samples. 

From [Oracle's DBMS_DATAPUMP doc](https://docs.oracle.com/cd/B19306_01/appdev.102/b14258/d_datpmp.htm#i997260): 

> For Export jobs, specifies a percentage for sampling the data blocks to be moved. This filter allows subsets of large tables to be extracted for testing purposes.

If you need a true subset of rows exported from a table, use the row-limiting clause with a data filter.
