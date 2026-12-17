---
layout: post
title: "12 Things about Oracle 12c -- Part 2"
date: 2014-12-02 14:17:00 +0000
tags: ["12c", "tcoug", "rman"]
excerpt: "RMAN: SQL commands Description: This is one of those 'duh' features that makes so much sense that Oracle decided to implement four version after the introduction of RMAN. Previous to 12c, RMAN would…"
redirect_from:
  - /2014/12/12-things-about-oracle-12c-part-2.html
---
## **RMAN: SQL commands **

### **Description:**

This is one of those 'duh' features that makes so much sense that Oracle decided to implement four version after the introduction of RMAN.

Previous to 12c, RMAN would execute SQL statements like so:  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgJriGmAuapYP8nCcCrWdKTqNR8rP9nPa1I2N9ws-Sk2sQkSPrLPI9Bk4cgoRWupMBndOhJFPOMeaij5J4f8y30hzB6O4pRfTMQz8mOCmKE3dNf-FUAVrOaS5U4SZWcHr0oYK3mzhqYLKA/s1600/rman-sql11g.png)

NOTE: the SELECT statement is executed, but no results are returned to the user. While this is useful for scripting DDL statements.

Now, with Oracle 12c, we get results like so:  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEicjrqFDrWlRQU4UqyziuhZd-_VzcMfOLg9suZp8R4ZGNh8TijQHxiRa-BLkSj5aHeKj65bJAg05BCfPYOcA87A7yo3_AAV_kQlDjuRlKnzEj0g1yUsGvv0zaf6uNbFnjs6nGUELw0igHk/s1600/rman_sql12c.png)

Voila! Results.

### Use Cases:

1.  Verifying that object recovery is successful. 
2.  Scripting additional changes to be implemented immediately upon recovery. 
3.  Enabling Data Guard commands

Any shell scripts which execute RMAN commands, and then exits RMAN to connect to SQLPlus can be immediately simplified to perform these actions in one context. 

NOTE: RMAN !=SQLPlus. Formatting options are not available here. RMAN is providing better SQL Client functionality, but nothing nearly as robust as SQLPlus.
