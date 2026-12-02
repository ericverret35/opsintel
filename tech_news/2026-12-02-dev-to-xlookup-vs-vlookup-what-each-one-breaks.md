---
layout: post
title: 'XLOOKUP vs VLOOKUP: what each one breaks'
date: '2026-12-02'
category: tech-news
source: Dev.to
url: https://dev.to/karimqalam/xlookup-vs-vlookup-what-each-one-breaks-2mg8
tags:
- tech-news
- dev.to
---

## XLOOKUP vs VLOOKUP: what each one breaks

**Source**: Dev.to

 VLOOKUP's fourth argument defaults to approximate match. Leave it out and Excel returns a confidently wrong answer instead of an error, which is how a price list quietly serves last year's tier for a quarter. 

 XLOOKUP defaults to exact match, takes the lookup array and the return array separately, so it looks left without rearranging anything, and its fourth argument handles "not found" without wrapping the whole thing in IFERROR. 

 What XLOOKUP breaks: it shows #NAME? in Excel 2019, Excel 2

**Lien**: [Lire](https://dev.to/karimqalam/xlookup-vs-vlookup-what-each-one-breaks-2mg8)
