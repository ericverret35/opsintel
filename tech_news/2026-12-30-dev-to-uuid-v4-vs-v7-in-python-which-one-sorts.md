---
layout: post
title: 'UUID v4 vs v7 in Python: Which One Sorts as a Database Key'
date: '2026-12-30'
category: tech-news
source: Dev.to
url: https://dev.to/dan_lumatic/uuid-v4-vs-v7-in-python-which-one-sorts-as-a-database-key-33g8
tags:
- tech-news
- dev.to
---

## UUID v4 vs v7 in Python: Which One Sorts as a Database Key

**Source**: Dev.to

 
  TL;DR  

 
 A v4 UUID is 122 random bits plus fixed version and variant fields. A v7 starts with a 48-bit millisecond timestamp, so in Python's generator every new v7 sorts after the ones before it, and a v4 almost never does. 
 Python 3.14 generates v7 with  uuid.uuid7() ; earlier versions raise AttributeError. JavaScript's  crypto.randomUUID()  makes v4 only. 
 Collisions are not why you avoid v4. Index size and exposure decide it: v7 for tables that outgrow memory, v4 or a separate public

**Lien**: [Lire](https://dev.to/dan_lumatic/uuid-v4-vs-v7-in-python-which-one-sorts-as-a-database-key-33g8)
