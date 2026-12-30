---
layout: post
title: A rate-limit check is two Redis commands on Upstash and one request on Durable
  Objects
date: '2026-12-30'
category: tech-news
source: Dev.to
url: https://dev.to/_d9e0e8cf1d78750485f339/a-rate-limit-check-is-two-redis-commands-on-upstash-and-one-request-on-durable-objects-538
tags:
- tech-news
- dev.to
---

## A rate-limit check is two Redis commands on Upstash and one request on Durable Objects

**Source**: Dev.to

 Most teams treat a rate-limit check as a single round trip to Redis. Upstash's own SDK cost table says otherwise. With the fixed-window algorithm, the server executes EVAL and then INCR, and the meter counts both. That makes the pay-as-you-go rate of $0.20 per 100,000 commands equal to $4.00 for a million checks, and a sliding window, which also runs two GETs, doubles it to $8.00. The free allowance of 500,000 commands therefore stops at 250,000 checks a month. 

 Cloudflare measures the same o

**Lien**: [Lire](https://dev.to/_d9e0e8cf1d78750485f339/a-rate-limit-check-is-two-redis-commands-on-upstash-and-one-request-on-durable-objects-538)
