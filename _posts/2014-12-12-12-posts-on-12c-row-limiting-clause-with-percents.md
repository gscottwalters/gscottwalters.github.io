---
layout: post
title: "12 Posts on 12c: Row-Limiting Clause with Percents"
date: 2014-12-12 15:57:00 +0000
tags: ["12c", "tcoug", "sql"]
excerpt: "With Oracle 12c, you can limit the number of rows returned, not only by specifying the number of rows, but also by specifying the percent of total number of rows in the table. Before we dive into…"
redirect_from:
  - /2014/12/12-posts-on-12c-row-limiting-clause_12.html
---
With Oracle 12c, you can limit the number of rows returned, not only by specifying the number of rows, but also by specifying the percent of total number of rows in the table.

Before we dive into examples, let's think about that for a second. With Oracle 12c, you can manage your result set based on information the database already knows about your data. The database already makes decisions on how to best retrieve data (hello optimizer!), but now developers and DBAs can being to take direct advantage of this information. Gnarly.

The syntax for row-limiting clauses by present looks a lot like row-limiting clause by row.  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjGKQ6q8GieGQck5w0sTLbpqeynE6Ty0Z9ztCgYWo86kEnlhbALfxX0L_guo2LhvAa9zf5dPD1vWLVochMMzmOIMm0iFt6HcjK7ZGkdJBxdd7h5KZmVVDjgI2M0Qo2aklb0FzLW8Evi20M/s1600/Untitled.png)

This query will return the top 1% of rows in the PSOPRDEFN table, as ordered by the LASTSIGNONDTTM. 

You can also offset by a particular number of rows, and then return a percentage, like so: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgs4ZK3mFSKluffV4qrnCbqqO9BkC-XCYD8SXZB0Bj057iK1gHT5xE-_e6THGFF72aGg2ChKCOGT1Pzb2G8x3VvTz-DwDuIUSitLYI1MsJkY798ke6uNvKNtQ2HwdnRvluWZbbFUf9MEt0/s1600/Untitled2.png)

At this time you can NOT offset by a percentage. This makes pagination for percentages a bit more challenging, as you must know the previous number of rows returned, before fetching the next percentage of data. 

Examples above only display ROWS ONLY parameter, but WITH TIES is also available with row-limiting by percent. 

**NEXT WEEK:** Monday, Row-limiting clause with effective-dated rows. Tuesday, we put all of it together, sorta.
