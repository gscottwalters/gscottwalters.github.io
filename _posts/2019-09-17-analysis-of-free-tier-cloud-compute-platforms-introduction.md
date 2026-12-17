---
layout: post
title: "Analysis of Free-Tier, Cloud Compute Platforms - Introduction"
date: 2019-09-17 19:57:00 +0000
excerpt: "Introduction I didn't start out with the idea of analyzing different cloud services, but then that's what happens when tinkering becomes interesting. Since its release in 1997, I've been a fan of the…"
redirect_from:
  - /2019/09/analysis-of-free-tier-cloud-compute.html
---
**Introduction**

I didn't start out with the idea of analyzing different cloud services, but then that's what happens when tinkering becomes interesting. 

Since its release in 1997, I've been a fan of the movie <a href="https://en.wikipedia.org/wiki/Contact_(1997_American_film)" target="_blank">Contact</a>. It was my first introduction to SETI and radio telescopes. Around the same time, computing started to become a thing. When I heard about distributed.net and the <a href="https://setiathome.berkeley.edu/" target="_blank">SETI@Home</a> project, I immediately latched on....because I'm a nerd. 

Initially, SETI@Home was released as a stand-alone client. More recently, it was rebuilt as a project under the <a href="https://boinc.berkeley.edu/" target="_blank">BOINC</a> program at the University of California Berkeley. As part of this program, you can donate CPU cycles to any number of (non-cryptocurrency) projects. The Clean Energy Project, The SkyNet, and Einstein@Home are all other projects available the BOINC program. 

To participate, the BOINC client is installed on the target system and registered. Based on the user's preferences, data blocks one or more of several projects will be downloaded, analyzed and results returned to the project. The analysis is a very CPU intensive operation. By distributing the load among thousands of volunteers, the project can avoid costly investments in supercomputing hardware. 

What does this have to do with Cloud Computing? With the proliferation of cloud platforms, such as Amazon Web Services, Google Cloud Platform, Microsoft Azure, I thought it would be interesting to see how these services handle CPU intensive workloads with SETI@home being the use case. 

**Baseline**

My rebuilt <a href="https://everymac.com/systems/apple/mac_mini/specs/mac-mini-core-2-duo-2.0-specs.html" target="_blank">MacMini</a> was released in approximately 2008. It has an <a href="https://ark.intel.com/content/www/us/en/ark/products/27255/intel-core-2-duo-processor-t7200-4m-cache-2-00-ghz-667-mhz-fsb.html" target="_blank">Intel Core2 T7200</a> processor with 2 cores running at 2.00gHz, 1GB of RAM and a small hard drive.  As part of my functional rebuild, I installed Debian Linux 10(buster) and connected to my home's wifi network, but without any peripherals. 

 ![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgxUWYONoReDrMqCzQzoMo51gFVj2UR5hzK7pXnOXPsdHJ3qrnth3UehS4El0WeJeNatJ0l5HlFZsaw43ZQ-hNEZ9EGttiaotCuxoAuUOUqJ4mPlWBzWNLtsFpHBpn2XMTOhIIM6c3W4cg/s1600/CPU.PNG)

The SETI@home client does some basic benchmarks on the CPUs. For the purpose of this evaluation, we'll look at Measured Integer Operations/second and Measured Floating Point Operations/second. From what I can tell, these measures occur the first time the client starts and remain static otherwise. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgEEuxjo0Kk2QbmVnyGOXZsHwBnolH9Dc2tyPsW-dNu7-po0js6cuc7ScL2pyihyphenhyphenRIvo13bElmoaxjHnyHP9Tse8-tjrL22VIOYk_5sKC6rGVHKpCnr00zvKy9TOh9LqMpR9miEzHwHdoo/s1600/mathops.PNG)

In addition to these metrics, there is also the <a href="https://en.wikipedia.org/wiki/BOINC_Credit_System#Recent_average_credit" target="_blank">Recent Average Credit</a> (or RAC) as calculated by the BOINC client. RAC is an independent measurement of daily work performed by a system. RAC is a preferred unit of measure due to the potentially irregular amount of CPU time necessary to analyze the block. 

Since September 9, 2019, the Recent Average Credit for my MacMini has been in the mid 500s. The Screenshot below was taken on September 16, 2019. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhvWA-jgv2FHD5wdaknAL65kAa-f7BY0cwndua-9xpNv7HMYi-HKxJ7kFA-vx0z1vCYwM6lKnMYvGpyhwLoJ-NmLweYLWs91tDuCwSd_uLNlUUtnNhsboj3GW4wyhvv6kR4eFjJ3BUw20o/s1600/RAC.PNG)

Is that good? Is it bad? Wait for Part II.

Also, if tabular data is more your thing, the metrics are available in <a href="https://docs.google.com/spreadsheets/d/1nAAyAu9nYriTcRW45933jcSlNi7VPgz1uVYtYhNdocc/edit?usp=sharing" target="_blank">spreadsheet</a> form.
