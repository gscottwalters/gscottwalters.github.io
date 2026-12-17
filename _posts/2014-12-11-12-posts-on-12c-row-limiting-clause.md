---
layout: post
title: "12 Posts on 12c: Row-Limiting Clause"
date: 2014-12-11 15:00:00 +0000
tags: ["12c", "tcoug", "sql"]
excerpt: "For several versions now, other database platforms, such as MySQL and Microsoft SQL Server have been able to select the first x number of rows; Oracle has not, until 12c. Over the next several days,…"
redirect_from:
  - /2014/12/12-posts-on-12c-row-limiting-clause.html
---
For several versions now, other database platforms, such as MySQL and Microsoft SQL Server have been able to select the first *x* number of rows; Oracle has not, until 12c. Over the next several days, and several posts, I'm going to discuss implementation and use cases based on this particular feature.  

Before Oracle 12c, row limits had to be done like this: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiHPAfuojDIe3gLKp-gRVaPACma0uJOvVYkT25nsCNsXVDL6JLbak_dFIfavvxgLMzUpi3yqGfFK-QwEh5L-2kNDj747RTnuSaZiPawI-J_dHrp95PyfFPj3YPNQ0qDkBXiukRN6Ebc10I/s1600/row1.png)

This works, mostly, but there were some challenges, such as plan management, data set unpredictability, and generally, it's just confusing to look at. I'm not afraid to say, this seems 'hack-ish'. Let's not even talk about pagination. 

Now with 12c, we can replace nested SELECT statements and rownum with this instead: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjKKpOiYP68e3POviyZZXSwdUzCjY3b13IWUBdZ73-xBqHFfEwnaWMj2r7-7oc8DaoqLtxYkbm5yZMIr-HUv1fvG7nxvYZ0vePubQEHHtvcT_Iq0ieCCeOQHxsKSi_lOhAlleihinsoIek/s1600/row2.png)

Same basic premise, return only the first three rows, based on the ORDER BY sorting. Pretty simple actually. 

And if you want to page through the results? We can do that too: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjabbWrec5a9SkJjyn6Jfu7ORfPvD1amjZQz_0srd7NnJxqaxsxtBy2w4H9Eu4qvI6cSFQfHnXSa8itSTFr792WofmCG6Sgb-w8wMra8j7U5j_1mrTzKZkDmWu2n2rtDP10qBSstFWcoq4/s1600/row3.png)

In this query, we skip the first row, and return the second row only. If you are thinking that you could replace the offset value and fetch first value with bind variable...you'd be totally right. Passing bind variables to page through a data set will make your optimizer very happy.

Let's look at the syntax and functional pieces: 

{OFFSET x ROW{S}} FETCH {FIRST \| NEXT} y ROWS {ONLY \| WITH TIES}  

|                                |                                                                                                 |
|--------------------------------|-------------------------------------------------------------------------------------------------|
| {OFFSET *x* ROW{S}}            | (optional) Skip ahead to the xth row.                                                           |
| FETCH {FIRST \| NEXT} *y* ROWS | Collect the FIRST or NEXT number of rows specified by the value *y*                             |
| {ONLY \| WITH TIES}            | based on sorting criteria, return either only *y* rows, or all rows containing the *y*th value. |

For those of you counting, this is \#9 in the series.
