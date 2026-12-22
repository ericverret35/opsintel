---
layout: post
title: UNION or UNION ALL? First Decide What a Row Means
date: '2026-12-22'
category: tech-news
source: Dev.to
url: https://dev.to/roktim_ashraful/union-or-union-all-first-decide-what-a-row-means-57h9
tags:
- tech-news
- dev.to
---

## UNION or UNION ALL? First Decide What a Row Means

**Source**: Dev.to

 When combining two lists, decide whether you need distinct values or every recorded event. Two records with the same address might be two real sends. 
 

 
   WITH   spring  (  email  )   AS   (  VALUES   (  'a@example.com'  )  ,   (  'b@example.com'  )  )  , 
 summer  (  email  )   AS   (  VALUES   (  'a@example.com'  )  ,   (  'c@example.com'  )  ) 
 SELECT   email   FROM   spring 
 UNION   ALL 
 SELECT   email   FROM   summer 
 ORDER   BY   email  ; 
  

 



  UNION ALL  returns four rows, 

**Lien**: [Lire](https://dev.to/roktim_ashraful/union-or-union-all-first-decide-what-a-row-means-57h9)
