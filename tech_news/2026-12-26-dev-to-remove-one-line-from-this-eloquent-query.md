---
layout: post
title: Remove One Line from This Eloquent Query. Which Test Fails?
date: '2026-12-26'
category: tech-news
source: Dev.to
url: https://dev.to/ardavan_shamroshan/remove-one-line-from-this-eloquent-query-which-test-fails-1a39
tags:
- tech-news
- dev.to
---

## Remove One Line from This Eloquent Query. Which Test Fails?

**Source**: Dev.to

 I have a little PHP script that checks an order list twice. First it asks for one order, then it asks for 20. Both times it checks the customer names, the order they appear in and the number of SQL queries. 

 Here’s the line I want you to take out. 
 

 
   $query  -&gt;  with  (  'customer'  )  ; 
  

 



 Which check catches it? And how far can you shrink the list before the bug disappears from the test? 

 
  
  
  Get the example running
 

 You’ll need Composer, PHP 8.2 or later and PDO 

**Lien**: [Lire](https://dev.to/ardavan_shamroshan/remove-one-line-from-this-eloquent-query-which-test-fails-1a39)
