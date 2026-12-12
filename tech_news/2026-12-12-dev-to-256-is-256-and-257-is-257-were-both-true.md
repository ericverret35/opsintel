---
layout: post
title: '256 is 256 and 257 is 257 were both True: the small-int cache hides behind
  the compiler'
date: '2026-12-12'
category: tech-news
source: Dev.to
url: https://dev.to/autocatsol/256-is-256-and-257-is-257-were-both-true-the-small-int-cache-hides-behind-the-compiler-23ee
tags:
- tech-news
- dev.to
---

## 256 is 256 and 257 is 257 were both True: the small-int cache hides behind the compiler

**Source**: Dev.to

 A cache key in a small Python service was a tuple of integers, and a test compared two of 
them with  is  because the author had seen it work. The test passed on my machine for weeks. 
Then it failed on a value of 257, passed again after a refactor, and failed once more when 
the same comparison moved into a different function. Nothing about the data had changed. 
What changed was where the integer came from. 

 I spent an evening measuring that, because "small integers are cached" is the kind 

**Lien**: [Lire](https://dev.to/autocatsol/256-is-256-and-257-is-257-were-both-true-the-small-int-cache-hides-behind-the-compiler-23ee)
