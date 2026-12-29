---
layout: post
title: "Canary Tokens"
date: 2026-12-29 08:00:00 -0600
categories: [security,lab]
---
I was looking for new podcasts and stumbled upon an episode of [Changelog](https://changelog.com/podcast/683) with Haroon Meer, the founder of Thinkst, the company behind [Canarytokens](https://canarytokens.org/). The episode was on canary tokens and digital tripwires. They are simple to implement and help raise visibility if your services become compromised.

## What is a Canary Token?

A bit of a history lesson: carbon monoxide is odorless and deadly, and coal miners had no easy way to detect it. So they carried canaries, which are far more sensitive to it than people. If the canary passed out, the miners got out. The canary acts as a warning signal to take action, while you can.

In modern systems architecture, we don't have literal birds to signal trouble. Instead, you can plant a digital tripwire, a canary token, to signal a breach.

## Isn't this a Honey Pot?

They're related, but not the same. A honey pot is a decoy system that attracts attackers so you can watch how they behave. For example, a honey pot may masquerade as an unsecured Kubernetes cluster waiting to be discovered and attacked. Its owners can then trace and block the networks from which these attacks originate.

A canary token is much smaller: a single decoy that does nothing until someone uses it. If your token is captured AND someone attempts to use it, you get a notification that something is wrong and your system is insecure.

## How do I use Canary Tokens?

I have a homelab, which is behind a firewall with only a handful of services exposed, but I'm not a security expert. So I created a fake AWS access key and secret key and put them in my credentials file. This way, if something does manage to crack my machine and steal my keys, I'll know.

One tip: put the fake key under a tempting profile name other than `default`, so your own tools don't trip it.

```ini
[prod-admin]
aws_access_key_id = <your canary access key>
aws_secret_access_key = <your canary secret key>
```

If the token fires, Canarytokens sends an email alert. At that point I'd take the machine off the network, work out how they got in, and rotate my real keys.

There are several other canaries you can use. The Canarytokens website can generate Terraform that creates decoy resources in AWS. There are credit card canaries you can keep in a password vault, and database canaries that alert you if someone loads a stolen MySQL dump or touches a decoy object in SQL Server.

## Bottom line

Canary tokens won't prevent unauthorized access to your network. But they offer an extra layer of visibility should someone attempt to use information gained through malicious intent or poor practices. And best of all, Canarytokens is free, so your only investment is time. Thinkst has commercial options too, but you can start small and decide the value.
