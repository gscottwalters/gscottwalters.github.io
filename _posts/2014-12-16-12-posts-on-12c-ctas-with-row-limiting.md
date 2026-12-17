---
layout: post
title: "12 Posts on 12c: CTAS with Row-Limiting Clause"
date: 2014-12-16 15:30:00 +0000
tags: ["12c", "tcoug", "sql"]
excerpt: "The following is another example of how row-limiting clause can be applied. Row limiting clauses can be any select statements, this includes CREATE TABLE AS SELECT statements. In the following…"
redirect_from:
  - /2014/12/12-posts-on-12c-ctas-with-row-limiting.html
---
The following is another example of how row-limiting clause can be applied. Row limiting clauses can be any select statements, this includes CREATE TABLE AS SELECT statements.

In the following example, we are able to create a new table in our PeopleSoft database by selecting the top 10% of rows by EMPLID.  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhGXZUv6cZoZ1rqYhN0pB0aPU8CRXYlpefy7k7TQk_c5DU7VIv8Q2T7HgGX0IrTj53j0JtZnBhDVOeoHaYxDa_iqiaTS9GC-tGGsw5M0hEU17cBzz0Uhyphenhyphenq1BB_IOMnW2iN_HBKjXwpreaE/s1600/ctas1.png)

 You may recall from [previous posts](/blog/12-posts-on-12c-ctas-with-statistics/) that CTAS operations in Oracle 12c include statistics. This is true for operations which include the Row-Limiting clauses as well.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEippY4K5RZPAp0klPb-IMaGkKijsr8Zg1Lxd9WQmwW5_NCrzTfvPqkWWuZFr5TuYLLcVuQlpYm9l2ryXUmWaBs_GFVfNduR8oCDedtjVzhWmqd00h07KrWB1L72XNIp2SdyytnCeFMD5Zg/s1600/Screen+Shot+2014-12-16+at+8.48.13+AM.png)

As you can see, we have a new table, with a brand new set of statistics to go along with it.
