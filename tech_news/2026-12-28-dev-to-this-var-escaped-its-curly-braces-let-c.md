---
layout: post
title: This var escaped its curly braces. let can't.
date: '2026-12-28'
category: tech-news
source: Dev.to
url: https://dev.to/matthill8286/this-var-escaped-its-curly-braces-let-cant-4cc6
tags:
- tech-news
- dev.to
---

## This var escaped its curly braces. let can't.

**Source**: Dev.to

 Here's a four-line puzzle. A variable is made inside an  if  block, between a pair of curly braces. Then, outside those braces, we log it. Before you scroll, decide what line 4 prints. 
 

 
   if   (  true  )   { 
   var   team   =   'impakt'  ; 
 } 
 console  .  log  (  team  )  ; 
  

 



 A) "impakt" B) undefined C) ReferenceError 

  if (true)  always runs its block, so line 2 does run. The question is whether line 4 can still see  team  once the block has closed. 

 
  
  
  The answer: 

**Lien**: [Lire](https://dev.to/matthill8286/this-var-escaped-its-curly-braces-let-cant-4cc6)
