---
layout: post
title: "Identity Columns in Oracle 12c"
date: 2015-01-19 15:30:00 +0000
tags: ["12c", "sql"]
excerpt: "If you are familiar with the database platforms mostly found on Windows platforms, you're know that you can set a default value for a column. This is commonly referred to as an Identity column. This…"
redirect_from:
  - /2015/01/identity-columns-in-oracle-12c.html
---
If you are familiar with the database platforms mostly found on Windows platforms, you're know that  you can set a default value for a column. This is commonly referred to as an Identity column. This feature was not available in Oracle, until the release of 12c. Let's see how it's done.

0) set your container (yes, I've been playing with Pluggable Databases).  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEirI-s9XSAihrbF-ieU_Af86Fnd8Nbvxsj9VHOGkpn-4UFZmrr0jZWq3NBP2CQaiXGhJrUBvCsl2Qe2q8j0TftWESeGmHoi_aAQE8R5AybSTiH_kbjd-g18EbgUDL-PEwOJLf6KwT-bxNo/s1600/Screen+Shot+2015-01-15+at+9.25.53+PM.png)

NOTE: before we go any farther, you will need two roles assigned to create a table with an identity column:

- CREATE TABLE 
- CREATE SEQUENCE

 When you thought about it, that was pretty obvious, wasn't it.

1) create table, with a column defined like so:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg45GQ0VSdwaLHioN23Px1-eyABD-v9rb0ACPV3vSwQLou22us7SKPz3YL_zsMkCUTGyIxDgjJRh9Td4zh2QnCq9NoNd7vv_c2Ew0sr6JpEj_uOiovOuq0KXc4SzxXA63GFnTHTMUlf3sE/s1600/Screen+Shot+2015-01-15+at+9.35.50+PM.png)

 2) Insert some data like so:  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgLn0Ec9bKwvuOBXcF5AGcz06nVT3lWAHaMijANRHFW1WPAtri2S5qgyr_sfDTlGXoYw-p66TP4389qLNqe8_c8w81-PpMJNFhpjiZaTMvhcYUVRCgmpOZWH_G37l1bqU1NNecacjocVJg/s1600/Screen+Shot+2015-01-15+at+9.40.27+PM.png)

 NOTE: these statements will cause errors still:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhva5rqDpYf1dtSFn_AGbhQHKW3yNkcC4F7KCnnL3mO7z7dWCyisu0Mjpf84xr7E8EMot56SonsjtQmPGDgLmWQaFJZknVNxYngqx7Xh9jj-AobChcZk1iKLesphNoAIDqfvU9vQu7be84/s1600/Screen+Shot+2015-01-15+at+9.45.01+PM.png)

The first statement fails, because the order of columns is not specified even though we have a default value specified for the identity column. Identity columns are traditionally the first column, but they don't have to be.

The second and third statement fails because we can not specify the value of an identity column set with GENERATED ALWAYS parameter.

3) When we select from the table, we see that the ID_COL has values:  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgQ_oxyAs6RYLQe4ccEOvWewHIQdzdP5XuQ3Vg5ZZAHCK3Teo3Ls8Tl5Cz2OkwlEnjtP_x0xD8l5YG0L46Z4_SDxkaYrcNRR-eQ35G4-M3VOrL4iuj-3lNbENNcmLNo-fxtgYoNVVKRXbg/s1600/Screen+Shot+2015-01-15+at+9.49.48+PM.png)

 Because this is new functionality, you can see the metadata for these objects with the following views:

- \*\_TAB_IDENTITY_COLS
- \*\_OBJECTS

*sources:*  
 <https://docs.oracle.com/database/121/SQLRF/statements_7002.htm#SQLRF01402>  
 <http://oracle-base.com/articles/12c/identity-columns-in-oracle-12cr1.php>
