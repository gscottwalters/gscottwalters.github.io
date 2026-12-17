---
layout: post
title: "Working around the vile Ampersand(&) in SQL"
date: 2015-02-02 23:00:00 +0000
tags: ["sql"]
excerpt: "I recently had the misfortune of having to insert several URLs into an Oracle database. This trivial activity was made more challenging by having to deal with URL parameters, which were delimitated…"
redirect_from:
  - /2015/02/the-vile-ampersand.html
---
I recently had the misfortune of having to insert several URLs into an Oracle database. This trivial activity was made more challenging by having to deal with URL parameters, which were delimitated with an ampersand (&).

Inserting URL data is usually pretty easy.  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhFiZjr3THDhchWzko8aCY7-yS3_NviKCGz1mStZqmwOxUbA8jn2EvLGDD6FT1oIx70uTtNgiNeP2J489nrfTgZ6JZ5k20L-djk-GBYtl3XRcj4oE7_pEUwRQJlSgPZjAJDpmcckQQ2QHY/s1600/Screen+Shot+2015-02-02+at+4.44.20+PM.png)

But any operation I try where the URL has an ampersand, SQL Developer prompts me for an input value:  

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgUB6fFuVMmFUH_uToHyYFc57yNMdUFWbNr9R6YuaJwsGRESSMHNShXxq2Ab8piwBvXI7HXQR_nGCx1nJVSwDMd77W42sRHwQdJIdSnTuAEnESIWzz9F51YJY-LKCyqtjL689IhvtTTCOg/s1600/Screen+Shot+2015-02-02+at+4.52.30+PM.png)

That's not what I want at all!

Here's a couple different ways to get around this:

- SET DEFINE OFF; Works if you aren't going to define any variables in the session

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi9SbCIU4dv4kMheWEg0ApRt9kOT0YNtiBWEdG9BGHLvPbKjs23UR4oYeaTNFbYFiEVKdwDtaxf5kTxaRBT0PiUcFCYwtPWK1hEDyERuamDxzMKW4D5oX-JiI7UlOs-cQSNbls0Joh6XDk/s1600/Screen+Shot+2015-02-02+at+4.53.43+PM.png)

- SET ESCAPE ON;  *AND* add a forward slash (\\ in front of the ampersand; 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhX2OmL3vAxzmES1tJ4R7fg1Ylwe1nsfhNJlVNAW__Q5cojsoAqlftERcmn4w6mV1O4pf3FSHQFOfoHelhQji7uwROgXK3pTW3UU7tViIM_LNG1d9Wf8NC421MxgGmN6aViZ24cwh3xe2w/s1600/Screen+Shot+2015-02-02+at+4.55.51+PM.png)

- String concatenation is my least fav, but it works in a pinch. 

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiC4vbbOtCRM4BRsQSMThJvCUBO59Yoih3IhVGRFsg-fprCrfTdpM-hgtuPKdS6nDpS41rdPY6ZWp0NkJ8clQ3Qsr2R0jYhvQcDv6pNM44aPB7QhgkZjXEAbYox5JCkc96L7VZYfzc524k/s1600/Screen+Shot+2015-02-02+at+5.00.18+PM.png)

NOTE: Application Express avoids this issue completely by using colons instead of ampersands.
