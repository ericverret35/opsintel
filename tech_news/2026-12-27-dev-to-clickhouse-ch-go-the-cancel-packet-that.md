---
layout: post
title: 'ClickHouse/ch-go: the cancel packet that started with 00'
date: '2026-12-27'
category: tech-news
source: Dev.to
url: https://dev.to/joshbarros/clickhousech-go-the-cancel-packet-that-started-with-00-2fe9
tags:
- tech-news
- dev.to
---

## ClickHouse/ch-go: the cancel packet that started with 00

**Source**: Dev.to

 Client.cancelQuery allocated make([]byte, 1) before encoding ClientCodeCancel. ClientCode.Encode appends with PutByte, so the buffer already contained a zero byte. The client sent 00 03 instead of 03. 

 This is one of the pull requests behind Six merged PRs in 72 hours. The series looks at the failure, the fix and the review evidence, one merge at a time. 

 The change: +62 / -1 across 2 files. PR 1239. 

 
  
  
  The bug
 

 The server read the leading 00 as a Hello packet and recorded the c

**Lien**: [Lire](https://dev.to/joshbarros/clickhousech-go-the-cancel-packet-that-started-with-00-2fe9)
