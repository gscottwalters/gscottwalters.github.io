---
layout: post
title: "Analysis of Free-Tier, Cloud Compute Platforms - GCP"
date: 2019-10-09 16:51:00 +0000
excerpt: "\\ This is part 3 of the series. Check-out the Introduction and AWS.\\ Google's Cloud Computing platform was unknown to me when I started this experiment. I knew it was there, and I knew people used…"
redirect_from:
  - /2019/10/analysis-of-free-tier-cloud-compute_9.html
---
\[ This is part 3 of the series. Check-out the <a href="/blog/analysis-of-free-tier-cloud-compute-platforms-introduction/" target="_blank">Introduction</a> and <a href="/blog/analysis-of-free-tier-cloud-compute-platforms-amazon-web-services/" target="_blank">AWS</a>.\]

Google's Cloud Computing platform was unknown to me when I started this experiment. I knew it was there, and I knew people used it. Just not as many as Amazon or Azure. However, if an organization could rival Amazon's technology footprint, it would have to be the massive efforts of the ubiquitous search and email giant.

Unlike AWS, Google's computing platform offers a \$300 credit for the first year of service and Always Free service model; you can read more about <a href="https://cloud.google.com/free/docs/gcp-free-tier?hl=en_US&amp;_ga=2.23895736.-305749564.1568423890&amp;_gac=1.25107912.1568423890.Cj0KCQjw_OzrBRDmARIsAAIdQ_IlEI1fhGFfvjT6pZlEStfxLXUO_ODi0d8E85ozpf3ojQ3xSs3fYugaAq1REALw_wcB" target="_blank">GCP Free Tier</a>. With a free \$300 in burning a hole in my pocket, I build a machine using the 'n1-standard-1' template and placed it in the US-Central(Iowa) region. The n1-standard is a 1vCPU machine with 3.75GB of RAM, running Debian Linux. With the exception of the region, all of these configurations are similar to the t2.micro instances built in AWS.

NOTE: There are shared core f1-micro and g1-small instances that I could have built. The n1-standard was the default, so I went with it.

With BOINC/SETI installed, I started to get some feedback. So what do you get with the n1-standard? A generic Intel Xeon processor:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiHq87fOUHNzAj7poXDjG2kG5KOkKN3JST0wnZC405Uejs9OlV1KNnKicrv5Eni1WL36ZWYsinDNQyzLRLnjDfa2CuMTKDu3GU0ZXpvpVfHoVWhjLImM68PUfXZ4fUyzIvMnbxF4URDCRY/s1600/Screen+Shot+2019-10-02+at+11.02.52+AM.png)

Interestingly, the model name of the Xeon processor was not identified by the client, just family model number and stepping.

The BOINC/SETI client benchmarked both Integer Operations and Floating-Point operations/second benchmarks. The results for floating-point operations were consistent with other services evaluated. The Integer Operations measure was nearly twice that of the MacMini (even with its two cores) and four-time greater than the AWS benchmarks.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEinHuSajoWmOcMYwo0ZX5VZKTIFTSl6lIA-Npz2MqgYjcJ6dSHibDYC-jkii1U0Rb7ainmiH6VINuljndBR3xz47WTmLehssMuy0uPf49fTEGiGlamoVh1ogb1GdSGVeOev-HX50bkIScw/s1600/Screen+Shot+2019-10-02+at+11.03.04+AM.png)

After running for about a month, the Average Daily Credit for the GCP server was just over 1100 units; not bad for a pokey little machine.  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjVhC-Qrg_k5jJ9oBumKbzj12xbn7QtnJPkhsj3NUjnJRgyqG28FtT3_ZQ75haTkof6OCRUwuMd0MLNzsR0kh7y16Ik9JKjdka3aGaOsrAdaDccDnt1T2KZmV8CHi47Xwld06uwFPquNqE/s1600/Screen+Shot+2019-10-02+at+11.03.35+AM.png)

**  
** **How did GCP compare? **  
 It appears that the BOINC/SETI client likes Integer math more than floating-point. The 2x difference between the MacMini Average Credit and GCP Average credit is almost certainly related to the same differential between the Integer Operations metrics.

Interestingly, the difference 50% difference between Integer Operations between the MacMini and AWS resulted in an 80% difference in the Average Credit metric. Something else must be going on here.

The table below shows how all three services compare.  
 **  
**

|                      |                                             |                                  |                            |                       |               |              |
|----------------------|---------------------------------------------|----------------------------------|----------------------------|-----------------------|---------------|--------------|
|                      | Processor Info                              | Floating Point Operations/second | Integer Operations /Second | Recent Average Credit | Region        |              |
|                      |                                             |                                  |                            |                       |               | Last Updated |
| MacMini              | Intel Core2 T7200  
2 Processors@2.00gHz | 2.21 Billion                     | 33.28 Billion              | 548.33                | Eagan, MN     | 9/16         |
| Amazon Web Services  | Intel Xeon E5-2676 1 Processor @2.40 gHz    | 3.43 Billion                     | 15.1 Billion               | 87.56                 | US-East       | 9/17         |
| Amazon Web Services  | Intel Xeon E5-2676 1 Processor @2.40 gHz    | 3.44 Billion                     | 18.2 Billion               | 83.4                  | US-East       | 9/17         |
| Amazon Web Services  | Intel Xeon E5-2676 1 Processor @2.40 gHz    | 3.35 Billion                     | 18.16 Billion              | 75.19                 | US-East       | 9/17         |
| Google Cloud Compute | Intel Xeon CPU 1 processor @ 2.30gHz        | 3.53 Billon                      | 65.42 Billion              | 1132.59               | us-central1-a | 10/2         |

**Final Note**  
 According to the GCP console, the n1-standard would cost me \$0.034/hr or \$25/mo. But thanks to my \$300 credit, I wasn't going to get charged. The console makes it pretty clear how much of my yearly credit remains so I don't go over. Thank you, Google! I may revisit this experiment using the f1-micro or g1-small instances at some point.

Next, Azure compute.
