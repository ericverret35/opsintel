---
layout: post
title: Your Static Host Can Silently Break Import Attributes
date: '2026-12-03'
category: tech-news
source: Dev.to
url: https://dev.to/parsajiravand/your-static-host-can-silently-break-import-attributes-56g3
tags:
- tech-news
- dev.to
---

## Your Static Host Can Silently Break Import Attributes

**Source**: Dev.to

 Your local dev server has been quietly lying to you. 

 You write  import config from './settings.json' with { type: 'json' }; , run it locally, and it works — the object shows up, no bundler, no  fetch , no  JSON.parse . You ship it. Same code, same file, same browser. It throws. 

 Nothing in your diff changed. The only thing that's different is which server answered the request — and what header it decided to send back. 
 

 
   // works on your machine 
 import   config   from   './settings

**Lien**: [Lire](https://dev.to/parsajiravand/your-static-host-can-silently-break-import-attributes-56g3)
