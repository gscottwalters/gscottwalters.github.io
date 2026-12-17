---
layout: post
title: "12 Things about Oracle 12c -- Part 3"
date: 2014-12-03 13:48:00 +0000
tags: ["12c", "tcoug", "datapump"]
excerpt: "DataPump: Export Views as Tables Switching from RMAN, DataPump provides a new set of features that allow for increased abilities to export, transform and import data. To that end, Oracle Data Pump…"
redirect_from:
  - /2014/12/12-things-about-oracle-12c-part-3.html
---
## DataPump: Export Views as Tables

Switching from RMAN, DataPump provides a new set of features that allow for increased abilities to export, transform and import data. To that end, Oracle Data Pump allows users to export a view as a table. 

This feature can be utilized whether data pump is accessed via command line, parameter file, or using the DBMS_DATAPUMP package. 

Command-line and parameter file options are the same (obviously). 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhs9556X3lEIW1pedI8iLl9JAFDtO8RmYDpC6PMcakE37xAWNVzKIiphq8zzz_FuVGokIMeM6do35cl8OVCNBNeS1LloqVl7l_AeZYHpTE5qydI9PPnN28-Xf_Z014RwrP1yfXChXrxk9A/s1600/vw_to_tab1.png)

In the screenshot above, we are exporting two tables from a PeopleSoft database using the TABLES parameter. We are also exporting a view using the VIEWS_AS_TABLES parameter. 

When executed with these parameters, we see the following output in the log file and standard output: 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhwyHxRJBCovn3s-6p2NNtl9DLnpFJYPy1DpDx356uvAC30ZeJfga3JtDjsXrEpj-oNazx3I7HW0bGIF3Batsiy5H73UN3zC__9gppK6qRcWdxLzCxlUkZnV4SX4QuY9_YA3BwATEslS0s/s1600/vw_to_tab2.png)

and  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjeoOpYMC5vb8T6gAXKYaot1BtczMP_K5SiDTK6I_uyY_7sDp_g1rp9xfKK9fCDqKmJ5po8daOBlAKSQbJ680P1aP4faK7AUwZFuKhL09oqk2vYBPt1pXx1DbGn6McK3k9PQ6ylEonaLJM/s1600/vw_to_tab3.png)

Along with the data, exported views also include constraints and grants. 

Invoking this feature using the DBMS_DATAPUMP package is done like so: 

DBMS_DATAPUMP.METADATA_FILTER(h1,'VIEWS_AS_TABLES','in (''PSOPRDEFN_VW'')');

## Use Cases

Using Oracle Data Pump to transform data from source to target. Using this technique can improve performance of exporting data over database link as well.

## Source

## <http://www.oracle.com/technetwork/database/enterprise-edition/oow2013-data-pump-2044029.pdf>

NOTE: There is some foreshadowing in the screenshots above. Regular data pump users may know what it is already.
