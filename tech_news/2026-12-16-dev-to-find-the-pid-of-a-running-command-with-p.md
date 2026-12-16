---
layout: post
title: Find the PID of a Running Command with ps
date: '2026-12-16'
category: tech-news
source: Dev.to
url: https://dev.to/labex/find-the-pid-of-a-running-command-with-ps-497i
tags:
- tech-news
- dev.to
---

## Find the PID of a Running Command with ps

**Source**: Dev.to

 Originally published on  LabEx Blog . 

 A terminal running  sleep 300  stays busy for five minutes. While it waits, open a second terminal in the same Linux environment and use  ps  to find the waiting process. Its process ID, or PID, is the number assigned to that particular running instance. 

 
  
  
  Start a command you can recognize
 

 In Terminal A, run: 
 

 
  sleep 300
  

 



 Leave that terminal open. In Terminal B, use the same LabEx VM and run: 
 

 
  ps -u labex
  

 



 On 

**Lien**: [Lire](https://dev.to/labex/find-the-pid-of-a-running-command-with-ps-497i)
