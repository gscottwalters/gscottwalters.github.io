---
layout: post
title: "12 Posts on 12c: DataPump LOGTIME parameter"
date: 2014-12-04 14:15:00 +0000
tags: ["12c", "tcoug", "datapump"]
excerpt: "With the introduction of the LOGTIME parameter, DataPump operations will now report report timestamps from the system. LOGTIME parameter accepts four different values: - NONE : (default) No timestamp…"
redirect_from:
  - /2014/12/12-posts-on-12c-datapump-logtime.html
---
With the introduction of the LOGTIME parameter, DataPump operations will now report report timestamps from the system. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEip8UafAUrV7OppE0k91iLa5OcLfy5SHwUkF-ibAX8qCVHxqJT_-h4NDc1RtHK3Lwg9GKn2wohy1sakUy37JwEivg0uDjcfutvXlBU9sPWP9Qzj9IFR-LGAwNuGY5bdgkvyw5rtwC_K_P8/s1600/logtime2.png)

 LOGTIME parameter accepts four different values:

- NONE : (default) No timestamp information reported; classic 11g behavior.
- STATUS : Timestamp information only reported to STDOUT
- LOGFILE : Timestamp information only reported to specified log file. 
- ALL : Timestamp information reported to both STDOUT and log file. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiKNhk9LmOr-lY6mI2zBt2ccekBFKuwd_P5-BYAnFBcHyu8bxPKd8mJkN7s0I4j71vpjT7YKEunGRD1_CZ_OhNUWHl5tcn4OZGEEstfX7YZmu52jOfx3_JAa7ZCdBbWbH2iZskiH2IiGnM/s1600/logtime1.png)

 Timestamp information can be included in DataPump operations using the DBMS_DATAPUMP package as well. The SET_PARMETER procedure can set the value of the LOGTIME  parameter with the following syntax:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgNeGf1xfnOC7Jz-stltgfGJmvb5NkOZ3s1j_zE2NOZ7mlDAK9XN-KmqixSTJUYZF17EbT2Zbtj9ppeRtuiptJPApIWobaeYf0uiSFzOacY6af6td_hchAl98qG8xvhvL6_A7YjwXBBgyo/s1600/Screen+Shot+2014-12-04+at+8.14.10+AM.png)

Editor note: When I started this series, twitter friendly URL titles weren't part of the consideration. This is the same series, but better titles. Thanks
