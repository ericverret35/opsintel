---
layout: post
title: Abandoned 3DS challenges were holding inventory for a full day
date: '2026-12-16'
category: tech-news
source: Dev.to
url: https://dev.to/payneteasy/abandoned-3ds-challenges-were-holding-inventory-for-a-full-day-5hmc
tags:
- tech-news
- dev.to
---

## Abandoned 3DS challenges were holding inventory for a full day

**Source**: Dev.to

 A limited-stock store we looked at reserved items the moment the customer hit "Pay". The reservation had a 24-hour TTL, and the only thing that released it early was a failed-payment webhook. 

 With 3DS in the flow, that assumption breaks. A customer who opens the bank challenge and closes the tab, or whose OTP SMS never arrives, doesn't produce a failure. The payment just sits in a pending 3DS state until the issuer session expires. Some gateways send no webhook at all for that expiry, and ot

**Lien**: [Lire](https://dev.to/payneteasy/abandoned-3ds-challenges-were-holding-inventory-for-a-full-day-5hmc)
