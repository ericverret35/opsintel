---
layout: post
title: Count Transaction Bumps from History, Not from a Counter
date: '2026-12-25'
category: tech-news
source: Dev.to
url: https://dev.to/polycratia/count-transaction-bumps-from-history-not-from-a-counter-31kd
tags:
- tech-news
- dev.to
---

## Count Transaction Bumps from History, Not from a Counter

**Source**: Dev.to

 When you rebroadcast a stuck withdrawal with a higher fee, the old transaction hash doesn't stop existing. It may still confirm, or come back in a late callback. If your system overwrites the old hash with the new one, it has thrown away the fact it needs to recover. 

 The usual data model invites that mistake. There is one  tx_hash  column, because a withdrawal has one transaction. Then fee spikes happen, someone adds replacement logic, and the column gets updated in place. A  bump_count  col

**Lien**: [Lire](https://dev.to/polycratia/count-transaction-bumps-from-history-not-from-a-counter-31kd)
