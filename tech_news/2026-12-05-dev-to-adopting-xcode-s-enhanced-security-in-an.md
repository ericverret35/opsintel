---
layout: post
title: Adopting Xcode's Enhanced Security in an app with a Rust core
date: '2026-12-05'
category: tech-news
source: Dev.to
url: https://dev.to/puritanic/adopting-xcodes-enhanced-security-in-an-app-with-a-rust-core-63d
tags:
- tech-news
- dev.to
---

## Adopting Xcode's Enhanced Security in an app with a Rust core

**Source**: Dev.to

 I turned on Xcode's Enhanced Security capability in a reading app I'm working on, an iOS and Mac Catalyst app whose parsing and indexing live in a Rust core behind UniFFI, and most of the work ended up being around the checkbox rather than in it. This post goes through why pointer authentication had to stay off, why a simulator build can't show you whether the entitlements are there, and how to measure what they cost in memory by signing the same binary twice. 

 
  
  
  What Enhanced Security

**Lien**: [Lire](https://dev.to/puritanic/adopting-xcodes-enhanced-security-in-an-app-with-a-rust-core-63d)
