---
layout: post
title: How a struct returns a ref to its own field
date: '2026-12-09'
category: tech-news
source: Dev.to
url: https://dev.to/zero_heartbeat_06a3625d7a/how-a-struct-returns-a-ref-to-its-own-field-56i0
tags:
- tech-news
- dev.to
---

## How a struct returns a ref to its own field

**Source**: Dev.to

 A struct method that returns  ref int  to one of its own fields compiles to IL that could not be simpler: load  this , take the field's address, return it. Yet write the obvious source and the compiler refuses it outright —  "Cannot return by reference"  — until you add one attribute. Decompile the assembly that attribute made legal and you hit the asymmetry that trips naive tools: the IL is three instructions, but the  reason it is allowed  lives entirely in metadata, in a single custom attrib

**Lien**: [Lire](https://dev.to/zero_heartbeat_06a3625d7a/how-a-struct-returns-a-ref-to-its-own-field-56i0)
