---
layout: post
title: "12 Posts on 12c: Invisible Columns"
date: 2014-12-10 16:30:00 +0000
tags: ["12c", "tcoug", "sql"]
excerpt: "Oracle 11g introduced the invisible indexes feature. Oracle 12c now introduces DBAs and developers to use of invisible columns. To create an invisible column, define a table as you normally would,…"
redirect_from:
  - /2014/12/12-posts-on-12c-invisible-columns.html
---
Oracle 11g introduced the invisible indexes feature. Oracle 12c now introduces DBAs and developers to use of invisible columns.

To create an invisible column, define a table as you normally would, and add the INVISIBLE flag, like so:  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgdV1d-RZbDlkAyKJm1wV7JuUBhcikfob37EtQgoi0dD3QxIgISNLyIoiAmi4XGQ-PhFTl2Ms_dHZSPCOY7YEprk6pNakMzI9hyphenhyphenQA_beLShkPq19uiHwXpqWKIH6BNSqZQS5gxDmdH6HMs/s1600/cols1.png)

In this case, the HOME_PHONE column is invisible. But what does that mean? Can you insert into the invisible column? Yes!

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgeTa0RghHtebV7nJf4ItdkA5zFsZnpqNiOdvlRghj6TwMruz5miWA03qA47bc-EULaazyJBmGynkdA6hWQfGnZigNS4FMqQobqcvk3EDe675_QLIq8DDg02SfmDxmum4jm-xoL9Z4lwc4/s1600/Screen+Shot+2014-12-09+at+9.50.04+PM.png)

 What happens if you try to SELECT from the table?  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh28v0jSLCZP4ggggW4nbnjoVlGGiFIHRP2LWQs7PTLRRnwmO6PHKsdmFVjaJWlh00z_m7vaOTFwf1E0o68vhGQgwbOP8nBtlklXYz8QB0UOFz3Wx16Ecxbs6TQTkD3ZMA2P2vtsI6KnuE/s1600/Screen+Shot+2014-12-09+at+9.51.24+PM.png)

 It's not there. What happens if I try to specifically select the invisible column?  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjiujP18k3yoMtIe9pgTm0pmz7z4tWnDmF4MTobS-K0cR0eZT8_3nooDaR3oiVAtu2YaIWfE4eMY9aUQZYRyWxNjXHI6D0Ki_3KdqBFEixN-rQMAZaFs8A7Su6XYIfUhbmIEeiGtv2xdZY/s1600/Screen+Shot+2014-12-09+at+10.01.58+PM.png)

 Well, now it's visible. WTF? So what good is this slightly invisible column? Invisible columns are NOT a security measure. They are a means of allowing developers a means to support activities where data can be stored in the database without obvious access to the data.

What? No, seriously, this is a real thing. And Oracle has a feature which uses this functionality (of course). [Temporal Validity](http://oracle-base.com/articles/12c/temporal-validity-12cr1.php). Check it out, it's pretty sweet, if Information Life Cycles are your thing.

Besides Temporal Validity, development teams using continuous integration can allow use this feature to support multiple versions of a data model by continuing to write data to both visible and invisible columns.

Invisible columns, like visible columns, can be indexed. Statistics are also collected on invisible  columns.

**NOTE:** Invisible columns are not displayed when a table is DESCRIBEd, but are available in \*\_TAB_COLS views.
