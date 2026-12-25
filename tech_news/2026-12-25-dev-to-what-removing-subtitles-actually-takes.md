---
layout: post
title: 'What Removing Subtitles Actually Takes: 4 Bytes for a Track, a Mask for Burned-In
  Text'
date: '2026-12-25'
category: tech-news
source: Dev.to
url: https://dev.to/animatemypic/what-removing-subtitles-actually-takes-4-bytes-for-a-track-a-mask-for-burned-in-text-47nj
tags:
- tech-news
- dev.to
---

## What Removing Subtitles Actually Takes: 4 Bytes for a Track, a Mask for Burned-In Text

**Source**: Dev.to

 Every few weeks someone asks how to “remove subtitles from a video”. The answer depends on which of two very different things the file contains. 

 One is a  subtitle track : a separate stream a player can turn off. The other is  burned-in text : pixels baked into the frames. Same user request, nearly opposite engineering problem. 

 While building  RemoveSubtitle , a browser-based subtitle remover, I wrote code for both. Here is what each actually involves. 

 
  
  
  Soft subtitles: usually 

**Lien**: [Lire](https://dev.to/animatemypic/what-removing-subtitles-actually-takes-4-bytes-for-a-track-a-mask-for-burned-in-text-47nj)
