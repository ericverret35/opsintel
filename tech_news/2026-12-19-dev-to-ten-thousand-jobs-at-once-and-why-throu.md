---
layout: post
title: Ten thousand jobs at once, and why throughput was never the problem
date: '2026-12-19'
category: tech-news
source: Dev.to
url: https://dev.to/sagrawal486/ten-thousand-jobs-at-once-and-why-throughput-was-never-the-problem-p0c
tags:
- tech-news
- dev.to
---

## Ten thousand jobs at once, and why throughput was never the problem

**Source**: Dev.to

 A job in the service I owned was one asset, one provider, one time window. At peak there were about ten thousand of them in flight. 

 The first version was wrong, and it took an incident for me to see why. The lesson wasn't really about Python. At that size you don't have a throughput problem. You have a flow-control problem, and flow has to be counted per dependency. 

 
  
  
  The version that looked right
 

 We had a list of jobs and we had asyncio, so we did what the documentation tells 

**Lien**: [Lire](https://dev.to/sagrawal486/ten-thousand-jobs-at-once-and-why-throughput-was-never-the-problem-p0c)
