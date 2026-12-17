---
layout: post
title: "MacMini build: Folding@Home"
date: 2018-03-08 03:58:00 +0000
excerpt: "So I've got a server, but it's not doing a lot yet. Let's put it to good use. Options could include: - BitCoin Mining -- I'm not going to mine much BitCoin on my own and on PC hardware. - Webserver…"
redirect_from:
  - /2018/03/macmini-build-foldinghome.html
---
So I've got a server, but it's not doing a lot yet. Let's put it to good use. Options could include:

- BitCoin Mining -- I'm not going to mine much BitCoin on my own and on PC hardware. 
- Webserver -- future project
- IRC host -- YES, but I'll need to get homebrew running first. 
- <a href="http://folding.stanford.edu/start-folding/" target="_blank">Folding@Home</a> -- YES, and I can do that now. 

 Downloading the DMG file is a easy. Installing, via the commandline is a bit harder.  
 Using my new found <a href="https://gist.github.com/gscottwalters/e60d7e365c8748dee55172b8c16e1c99" target="_blank">package install skills</a>, I installed the package.

Documentation for this software is pretty sparse, but I found the *FAHClient* binary in /usr/bin. No command lines or anything, just run that and it starts downloading and grinding through work units.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgob5SHznlr6JJ7X0ZTguivTfLJqILFICPtPTFo5aczBYP6EDjkAGiTndalcj0iajxHRGYONXEYIkEm0h419sMyVuNWX9jfsrxkEYdVd37bqeILJWdH7_um_fcsndykOi4-gayRiQNaHFE/s1600/Screen+Shot+2018-03-06+at+9.55.34+PM.png)

I didn't background the process. Instead, I kept it up so I can watch it (if I care to) running in a screen session. Screen (like tmux or other utilities) lets you connect and disconnect from a running set of terminal sessions. Nice for bouncing back and forth.
