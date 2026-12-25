---
layout: post
title: I wrote a 300 KB web server in C11. Then I let Rust handle HTTPS.
date: '2026-12-25'
category: tech-news
source: Dev.to
url: https://dev.to/fomadev/i-wrote-a-300-kb-web-server-in-c11-then-i-let-rust-handle-https-3il5
tags:
- tech-news
- dev.to
---

## I wrote a 300 KB web server in C11. Then I let Rust handle HTTPS.

**Source**: Dev.to

     

 
  
  
  Introduction (ready to publish)
 

 Pull the official  nginx:alpine  image and you download about 29 MB. For a busy site with HTTP/2 and a dozen modules, that's a bargain. For a folder of HTML files and one  /api  route, it's a lot of machinery. 

 I wanted to know how small a useful web server could be. Not a toy that answers  Hello, world  and falls over on the first malformed header, but one with keep-alive, caching, gzip, Range requests, a load-balancing reverse proxy and me

**Lien**: [Lire](https://dev.to/fomadev/i-wrote-a-300-kb-web-server-in-c11-then-i-let-rust-handle-https-3il5)
