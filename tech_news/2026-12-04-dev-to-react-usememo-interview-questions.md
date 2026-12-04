---
layout: post
title: 'React : useMemo – Interview Questions'
date: '2026-12-04'
category: tech-news
source: Dev.to
url: https://dev.to/sajin_joe/react-usememo-interview-questions-1da8
tags:
- tech-news
- dev.to
---

## React : useMemo – Interview Questions

**Source**: Dev.to

  Q1. What is useMemo in React?  
useMemo is a React Hook used to memorize the result of an expensive calculation. It prevents recalculating the value on every render unless its dependencies change. 
* Syntax : *  
 

 
   const   memoizedValue   =   useMemo  (  (  )   =&gt;   { 
   return   calculation  ; 
 }  ,   [  dependencies  ]  )  ; 
  

 



  Q2. Why do we use useMemo?  
We use useMemo to: 

 
 Avoid unnecessary calculations. 
 Improve application performance. 
 Cache calculated values 

**Lien**: [Lire](https://dev.to/sajin_joe/react-usememo-interview-questions-1da8)
