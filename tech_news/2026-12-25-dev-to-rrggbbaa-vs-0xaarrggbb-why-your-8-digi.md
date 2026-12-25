---
layout: post
title: '#RRGGBBAA vs 0xAARRGGBB: why your 8 digit hex color breaks between CSS, Android
  and Flutter'
date: '2026-12-25'
category: tech-news
source: Dev.to
url: https://dev.to/ricco020/rrggbbaa-vs-0xaarrggbb-why-your-8-digit-hex-color-breaks-between-css-android-and-flutter-15ec
tags:
- tech-news
- dev.to
---

## #RRGGBBAA vs 0xAARRGGBB: why your 8 digit hex color breaks between CSS, Android and Flutter

**Source**: Dev.to

 Same 8 hex digits, two opposite meanings. That is the whole bug. 

 
 
 CSS  reads  #3366ff80  as  RRGGBBAA : alpha is the  last  byte. 
 
 Android  ( Color.parseColor("#803366ff") , XML  @color  values) and  Flutter  ( Color(0x803366FF) ) read 8 digits as  AARRGGBB : alpha is the  first  byte. 
 

 So a designer hands you  #3366ff80  from Figma or a CSS file, you paste it into  Color(0x3366FF80)  in Flutter, and you get a faint, mostly transparent  green  instead of a half transparent blue:  3

**Lien**: [Lire](https://dev.to/ricco020/rrggbbaa-vs-0xaarrggbb-why-your-8-digit-hex-color-breaks-between-css-android-and-flutter-15ec)
