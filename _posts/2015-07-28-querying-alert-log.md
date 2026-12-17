---
layout: post
title: "Querying the Alert Log"
date: 2015-07-28 14:00:00 +0000
tags: ["12c"]
excerpt: "As is with most things, the story BEFORE the story is the most interesting. But, I'm going to save that for another time. So, I was troubleshooting a performance issue on a new RAC database and I…"
redirect_from:
  - /2015/07/querying-alert-log.html
---
As is with most things, the story BEFORE the story is the most interesting. But, I'm going to save that for another time.

So, I was troubleshooting a performance issue on a new RAC database and I wanted to see that alert log. Rather than dig around in the file system, I found you can query an X\$ table for the contents of the alert log; a <a href="http://blog.tanelpoder.com/2009/03/21/oracle-11g-reading-alert-log-via-sql/" target="_blank">blog post by Tanel Poder</a> showed me the way.

But this post was for 11g, and ROWNUM \<= *x* is so 11g. So I added my favorite 12c SQL feature: FETCH FIRST 10 ROWS ONLY;

[View the code on GitHub Gist](https://gist.github.com/gscottwalters/6e47c2398fbc5a447ab1)

 And, if it's not in the last 10 rows, maybe it's in the next 10 row.   

[View the code on GitHub Gist](https://gist.github.com/gscottwalters/042efb150225cb02b776)

 And if you really need some help digging into the alert log, you can use some analytics and text mining functions to do more of the work, if SED, AWK and GREP aren't your thing.
