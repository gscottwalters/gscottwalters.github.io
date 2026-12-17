---
layout: post
title: "Analysis of Free-Tier, Cloud Compute Platforms - Amazon Web Services"
date: 2019-10-02 15:59:00 +0000
excerpt: "In part one, we introduced the use case of a CPU intense workload and baseline data from my MacMini. Since I last checked, Amazon Web Services hosts roughly 70% of all cloud computing resources. For…"
redirect_from:
  - /2019/10/analysis-of-free-tier-cloud-compute.html
---
In part <a href="/blog/analysis-of-free-tier-cloud-compute-platforms-introduction/" target="_blank">one</a>, we introduced the use case of a CPU intense workload and baseline data from my MacMini.  

Since I last checked, Amazon Web Services hosts roughly 70% of all cloud computing resources. For all practical purposes, it IS the cloud; Microsoft, Oracle, and Google all struggling to catch-up. Since my cloud experience is mostly Amazon-related, I decided to start there. 

I created three, free-tier EC2 (t2.micro) instances running Amazon Linux. At the time, free-tier provides only 1 vCPU, 1GB of memory and 8GB of storage, with more available if you want to mount your S3 bucket or add EBS storage. Right away, my MacMini has an advantage, since it's a 2 processor machine, and Amazon only gives me one. 

But what does the free-tier get you in terms of CPU performance? The answer is not much.  The CPUs are Intel Xeon processors, running at 2.40gHz.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjG7n6VrNJMPZeIKnMdyWeDqFnGb2a2JkzBIzYhQVXfrOtQYegCiETkrpHM_NEsaRZ4xQH7cmU1u7q5inyaBdSx5dmttHPAfTNQFEDRMoi3qF3oqY332gwr9E1GIaSPLVlttkJGF0wvtCk/s1600/ec2-cpu.PNG)

Interesting, the SETI benchmark for Integer and Floating-Point operations fell well below what MacMini.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEika40K8IDePSmGRLyAqDRPGV_ihhD556rwT4H_yrIxpYmY1D5K99N0tkZLck0u6p01d7xRMF1rp7O0djMCBW6fwGH-Ak58pKJVBkpQ4Ewd-SkEhefTfVyFQf2xeZ9xrXKmYKQO0bkpapY/s1600/ec2-mathops1.PNG)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj1B7OLPY9V2pW_-UuV-NaQWEVl_txMWA78R1Zv9Eie2YrR0reMRLQAUPZNdV2Ef954vc403fTVONV9rWuiUrfOtQLbVWVVMRrjRJHPLyWE0igFVx4sAJBDt7II0fLgp-uqv2lTs9kixmA/s1600/ec2-mathops2.PNG)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj1GNUJUTmwoK3Pf2xGjRHwKeS9RWa-84txLs6nLWszD2ArKQrN5ONYOfngWJFtddndh-UViNiwCArqBMLS6mZkhVaMidJNKbnWPltuIVYspc9SVLYewyBwU0Ta7uTLoV0-WVnNpszrOEM/s1600/ec2-mathops3.PNG)

As you can see, they weren't exactly the same, but relatively consistent.

The Recent Average Credit, which we use to define how effectively these machines are able to process blocks. For three machines with the same processor and consistent benchmarks, I found these results strangely...inconsistent.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj2M_Eb2DCMpd1nK2PafLvSnIWc7Uje4IXof9TeNv3iTSPdGm_MfR1RVtKmN2AQJOmouHCGK062gTBM7aKhVO_zeXJhU2rxLRmh37P2rldC1Ohh8P5p45MT1JcfIXaF6i_UchPJp7p7_mA/s1600/ec2-RAC1.PNG)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEii0BF4zNGuUhrclqrQL9ZLBD-plMu31VzWuCsOCjFc0nFUqajcyg6UyolTGY9FjmP03i0N8nX3qtCT1zpVS-E9Fs_ZOf-5B6anx3U-5h3DopZRMTvSSvduBuqsbkV5r7qf4U3bC76o6RY/s1600/ec2-RAC2.PNG)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjOpev7JftHCQGOlo4a4-HAbiJS6PzKBze3Oz2XDJiPoZ4S1rOrTYWCGF5VUZfxQ5N0t3nReA0s4vXvLknRCclDXjgYga52-IrNmm1NsnRkrHCO30jjO27zlxxpim-puvQigl51JL57Lbc/s1600/ec2-RAC3.PNG)

From Amazon's documentation, the t2.micro instances operate on credited vCPU time. So even within the confines of a free-tier, additional charges may be applied if the CPU consumption rises above baseline. I don't know how the baseline would be calculated, but based on my billing summary, running a CPU-intensive process for a week does, in fact, exceed that baseline.

So, even though we are in the free tier, I spend \$7.23 for a week's worth of computing time. Oops.

**t2.micro vs MacMini**

With these numbers in mind, how did the AWS instances compare to my MacMini? Basically, awful. The performance benchmarks for Integer Ops/Sec were almost identical, on a core-for-core comparison. The t2.micro instances performed 30% better for Floating-Point Ops/sec as compared to the MacMini.

With numbers in mind, the shocking revelation was how poorly the BOINC/SETI client performed on the t2.micro instances. Over the two weeks of this experiment, the MacMini earned 125% more workload credits than the t2.micro. In other words, for every 5 work units analyzed by the MacMini, only 1 was returned for the t2.micro instances.

The table below shows a side-by-side comparison of the two machine types:  

|                     |                                             |                                    |                            |                       |           |              |
|---------------------|---------------------------------------------|------------------------------------|----------------------------|-----------------------|-----------|--------------|
|                     | Processor Info                              | Floating-Point Operations / second | Integer Operations /Second | Recent Average Credit | Region    |              |
|                     |                                             |                                    |                            |                       |           | Last Updated |
| MacMini             | Intel Core2 T7200  
2 Processors@2.00gHz | 2.21 Billion                       | 33.28 Billion              | 548.33                | Eagan, MN | 9/16         |
| Amazon Web Services | Intel Xeon E5-2676 1 Processor @2.40 gHz    | 3.43 Billion                       | 15.1 Billion               | 87.56                 | US-East   | 9/17         |
| Amazon Web Services | Intel Xeon E5-2676 1 Processor @2.40 gHz    | 3.44 Billion                       | 18.2 Billion               | 83.4                  | US-East   | 9/17         |
| Amazon Web Services | Intel Xeon E5-2676 1 Processor @2.40 gHz    | 3.35 Billion                       | 18.16 Billion              | 75.19                 | US-East   | 9/17         |

 **Conclusion**

Even with the elasticity and scalability of AWS EC2 instances, these free tier systems aren't exactly the best and brightest as far as crunching SETI numbers are concerned. It would be easy to spin up 100 of these machines, with custom AMIs to perform some parallel processing workloads for CPU intensive processes. But it might be easier, faster, and cheaper to actually pay for the correct instances to do so.

**Next, Google Cloud Computing**
