---
layout: post
title: 'FFmpeg cropdetect measured: the fade-in that gives a wrong crop, grey bars
  it misses, and why cropping saved 0.5%'
date: '2026-12-10'
category: tech-news
source: Dev.to
url: https://dev.to/aivideogt/ffmpeg-cropdetect-measured-the-fade-in-that-gives-a-wrong-crop-grey-bars-it-misses-and-why-18d8
tags:
- tech-news
- dev.to
---

## FFmpeg cropdetect measured: the fade-in that gives a wrong crop, grey bars it misses, and why cropping saved 0.5%

**Source**: Dev.to

 The usual advice for removing black bars is two lines: run  cropdetect , paste the  crop=  value it prints. I built a test clip where I knew the right answer and checked when that works and when it quietly gives the wrong number. Two of the failures are easy to hit, and one popular reason for cropping turned out to be worth almost nothing. 

 
  
  
  The test clip
 

 An 8-second 1920×1080 clip, 24 fps, holding a 1920×800 picture, so there are 140-pixel bars at top and bottom. The correct answ

**Lien**: [Lire](https://dev.to/aivideogt/ffmpeg-cropdetect-measured-the-fade-in-that-gives-a-wrong-crop-grey-bars-it-misses-and-why-18d8)
