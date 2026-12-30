---
layout: post
title: Running an agent on a Mac and two VPS? One inventory script tells you what
  is missing
date: '2026-12-30'
category: tech-news
source: Dev.to
url: https://dev.to/coreintentdev/running-an-agent-on-a-mac-and-two-vps-one-inventory-script-tells-you-what-is-missing-2b0l
tags:
- tech-news
- dev.to
---

## Running an agent on a Mac and two VPS? One inventory script tells you what is missing

**Source**: Dev.to

 If your AI agents run on one laptop and two Linux boxes, the first question is not which model to buy. It is: does every machine have the same tools, keys and permissions? Today I ran the check across my own fleet — a Mac over SSH, and two Debian-family VDS/VPS nodes — and found three gaps in about ten minutes of commands. 

 
  
  
  The problem
 

 A mixed fleet fails in boring ways: one node lacks curl, another has an old Node, a third has no firewall rule for the agent's port. Agents then "

**Lien**: [Lire](https://dev.to/coreintentdev/running-an-agent-on-a-mac-and-two-vps-one-inventory-script-tells-you-what-is-missing-2b0l)
