---
layout: post
title: Why Your 144Hz Monitor Still Runs at 60Hz (and How to Verify Hz, FPS & Aspect
  Ratios in the Browser)
date: '2026-12-24'
category: tech-news
source: Dev.to
url: https://dev.to/deviceutils/why-your-144hz-monitor-still-runs-at-60hz-and-how-to-verify-hz-fps-aspect-ratios-in-the-browser-3fk9
tags:
- tech-news
- dev.to
---

## Why Your 144Hz Monitor Still Runs at 60Hz (and How to Verify Hz, FPS & Aspect Ratios in the Browser)

**Source**: Dev.to

 Buying a 144Hz, 240Hz, or ultrawide 21:9 monitor doesn't guarantee it actually runs at its rated refresh rate. Windows, macOS, and older HDMI cables quietly default to  60Hz  far more often than people expect. 

 The fastest way to verify what your display is  actually  outputting is right inside the browser using  requestAnimationFrame . 

 
  
  
  1. Measuring real display Hz in pure JavaScript
 

  requestAnimationFrame  syncs to the browser compositor's VSync signal, so timing consecutive 

**Lien**: [Lire](https://dev.to/deviceutils/why-your-144hz-monitor-still-runs-at-60hz-and-how-to-verify-hz-fps-aspect-ratios-in-the-browser-3fk9)
