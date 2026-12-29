---
layout: post
title: "Canary Tokens"
date: 2026-12-29 12:00:00 -0600
categories: [security,lab]
---
# Canary Tokens

I was surfing for some new podcasts, and I stumbled upon an episode of [Changelog](https://changelog.com/podcast), with an interview with Haroon Meer. The episode was on [Canary Tokens](https://canarytokens.org/) and digital trip wires. These are easy and cheap to implement, and help raise visibility if your services become compromised. And it's free. 

## What is a Canary Token?

A bit of a history lesson, natural gas is odorless and poisonous; the rotten egg smell is added to help humans detect leaks. Back in early days of mining, canaries were taken with the miners to help detect natural gas. If the canary passed out (or died) then the miners were evacuated for safety. 

In modern systems architecture, we don't have literal birds which can act as a signal for trouble. Instead, you can implement a digital tripwire, or Canary Tokens, to signal a data leak. 

## Isn't this a Honey Pot? 

No, not really. A honey pot is a security service meant to attract malicious bots so you can see how they behave. For example, a honey pot may mascaraed as an unsecured Kubernetes cluster waiting to be discovered and attacked. The owners of the pot can then trace and block networks which this attacks originate as a means to prevent future, more sophisticated attacks. 

Canary Tokens are almost the opposite. If your token is captured AND someone attempts to use it, then you get a notification that something is wrong and your system is insecure. 

