---
layout: post
title: "Introducing my Mac Mini"
date: 2026-12-29 08:00:00 -0600
categories: [lab]
---

Mac Mini, model A1284),
Last supported OS was El Capitan (OSx 10.11)
El Capitan stopped recieving offical Security updates in 2018, which meant when the root TLS expired in 2021, I'd have to hack around and find a new one. 

At this point, this was not a primary driver for anything, but was still serving up images to Google Picasa. 

Fortunately, Google Photos could host the images, and I whipped the machine and installed Debian Buster. 

Linux was better supported, since this is still an Intel-Mac: Core 2 Duo @ 2.0 gHz, plus 2GB ram and 200GB HD. And it had a Wifi, so I could stash it in a corner.       

## what does it do? 

What can't it do? It can do quite a bit, but not as much as it used to. See, this little guy is still running on 32-bit CPUs, which means we gotta dig deep, or compile from source. But really, runs an Apache webserver (and reverse proxy for my containers), a static website host, and video stream for my back yard. And for that, the load average is about 0.5, and Memory is about 50% full. i

## Why not a Rasberry Pi?

It's good question. The Rasberry Pi v5 is a step up in overall CPU, which I'd consider if I was CPU bound, which I'm not. Otherwise, I could get same RAM, same storage, and spend more for an enclosure. The Rasberry Pi uses 90% less power than my Mac Mini(3W vs 13W); that averages out to about $13/year.  Why spend $145 to do exactly the same thing? Doesn't seem worth it. 
