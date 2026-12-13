---
layout: post
title: After `wait`, a shell job can still deserve one line
date: '2026-12-13'
category: tech-news
source: Dev.to
url: https://dev.to/ilya_mozerov_867dbdd91feb/after-wait-a-shell-job-can-still-deserve-one-line-45li
tags:
- tech-news
- dev.to
---

## After `wait`, a shell job can still deserve one line

**Source**: Dev.to

 A small shell detail matters when a script waits for background work and then reports what happened. 

 In dash, this sequence prints one completed job: 
 

 
  sleep 0.1  &amp;   wait 
 jobs 
 jobs 
  

 



 The first  jobs  prints: 
 

 
  [1] + Done
  

 



 The second prints nothing. The bare  wait  has collected the job, but the shell keeps its completed entry around for one listing before removing it. 

 bssh is a tool for working across machines through one shell. Its one-machine shell

**Lien**: [Lire](https://dev.to/ilya_mozerov_867dbdd91feb/after-wait-a-shell-job-can-still-deserve-one-line-45li)
