---
layout: post
title: Cash runway to a reserve floor, in integer cents
date: '2026-12-11'
category: tech-news
source: Dev.to
url: https://dev.to/tidycents/cash-runway-to-a-reserve-floor-in-integer-cents-3831
tags:
- tech-news
- dev.to
---

## Cash runway to a reserve floor, in integer cents

**Source**: Dev.to

 Most runway snippets compute  balance / monthlyLoss . Two problems: they run to zero, and they use floats. 

 Here is a version that stops at a reserve and keeps money in integer cents. 
 

 
   // all money in integer cents 
 function   runway  (  {   cash  ,   reserve  ,   sales  ,   marginBp  ,   outflows   }  )   { 
   const   gross   =   (  sales   *   marginBp  )   /   10000  ;            // basis points, exact for these inputs 
   const   monthly   =   gross   -   outflows  ;            

**Lien**: [Lire](https://dev.to/tidycents/cash-runway-to-a-reserve-floor-in-integer-cents-3831)
