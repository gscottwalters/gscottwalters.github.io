---
layout: post
title: "MacMini build -- Introduction"
date: 2018-03-07 03:26:00 +0000
excerpt: "I have an old MacMini, running OS 10.6.4 (aka Snow Leopard). Instead of getting rid of it, I thought I'd take up the challenge of squeezing some extra life out of it as a headless box. I plugged it…"
redirect_from:
  - /2018/03/macmini-build-introduction.html
---
I have an old MacMini, running OS 10.6.4 (aka Snow Leopard). Instead of getting rid of it, I thought I'd take up the challenge of squeezing some extra life out of it as a headless box.  

I plugged it in next to my cable modem and voila: a unix-like box for fun and enjoyment. Or not. 

While I've pretty familiar with Linux, OS X is certainly NOT linux. Package management is different, commands are different, it's not wrong or bad, I just don't know how to do it. So maybe figuring that out is fun, maybe?

Step one: Let's confirm that version of the operating system: 

[View the code on GitHub Gist](https://gist.github.com/gscottwalters/c1051bf157b172a05da71ea951490a0a)

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEictoh4YSaTuaPH67TxeiDvxxhlxraFSHUoz3Cjh-SX-gToWS0cjj4zH9-LJeNsUIHAPGaTGGlEyeSGAuWYxU4ToiUd05eg2g3-vooAnk63aUTFOWcww0UM19sRqOk_a9klRDw4_5a0L3g/s1600/Screen+Shot+2018-03-06+at+9.20.55+PM.png)

 Step two: change the hostname to something more reasonable. Not 100% why all of these are necessary, but it did the trick.

[View the code on GitHub Gist](https://gist.github.com/gscottwalters/67ef8df024bb9271587ad2f646f25039)

Step three: Let's install a package manager, like <a href="https://brew.sh/" target="_blank">HomeBrew</a>. That looks simple enough.

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg5MpDemXf7j9YRTvo0vKjDACadMLkaEFYQlTZMqnB0e-FHSb0RJan2WxybD0wUcBKG0s1CgMYsCXyq4vcNAucg48RUO7OkdPSfnoXupkY_jSDTXh5wgmv3WqN8ole5Bg4JBUtviOXpWOE/s1600/Screen+Shot+2018-03-06+at+9.25.02+PM.png)

Well, that sucks. Curl doesn't like me. But there has to be a way, right?
