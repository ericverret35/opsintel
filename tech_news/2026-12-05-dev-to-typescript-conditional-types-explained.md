---
layout: post
title: 'TypeScript Conditional Types Explained: The Complete Guide'
date: '2026-12-05'
category: tech-news
source: Dev.to
url: https://dev.to/parsajiravand/typescript-conditional-types-explained-the-complete-guide-2h01
tags:
- tech-news
- dev.to
---

## TypeScript Conditional Types Explained: The Complete Guide

**Source**: Dev.to

 You write a type alias meant to wrap anything in an array:  type ToArray&lt;T&gt; = T extends any ? T[] : never . Feed it  string , you get  string[] . Feed it  string | number , you reasonably expect  (string | number)[] . What you actually get is  string[] | number[]  — a union of two separate array types, not a single array of the union. The alias is correct. TypeScript is correct. You've just run into  distribution , one of the specific, learnable rules behind  conditional types  — the mech

**Lien**: [Lire](https://dev.to/parsajiravand/typescript-conditional-types-explained-the-complete-guide-2h01)
