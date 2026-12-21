---
layout: post
title: 'NGRX plus SSR: why the first paint has no data'
date: '2026-12-21'
category: tech-news
source: Dev.to
url: https://dev.to/ziadtaha/ngrx-plus-ssr-why-the-first-paint-has-no-data-4h7
tags:
- tech-news
- dev.to
---

## NGRX plus SSR: why the first paint has no data

**Source**: Dev.to

 You turn on Angular Universal, curl the page, and the HTML looks right. Title is there, meta description is there, the header and footer are there. The product grid is a row of skeleton cards. The server rendered the component tree and none of the data the components exist to show. 

 That is not SSR failing. That is the store doing exactly what you told it to. 

 
  
  
  The server renders once
 

 On the client, an effect that is still in flight is harmless. The browser paints the shell, the

**Lien**: [Lire](https://dev.to/ziadtaha/ngrx-plus-ssr-why-the-first-paint-has-no-data-4h7)
