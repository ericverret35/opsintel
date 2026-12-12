---
layout: post
title: 'When copying text from a PDF gives you symbols: why it happens, and a short
  check'
date: '2026-12-12'
category: tech-news
source: Dev.to
url: https://dev.to/fetchloom/when-copying-text-from-a-pdf-gives-you-symbols-why-it-happens-and-a-short-check-2jc4
tags:
- tech-news
- dev.to
---

## When copying text from a PDF gives you symbols: why it happens, and a short check

**Source**: Dev.to

 The PDF looks normal on screen. You copy a paragraph, or run it through a text extractor, and get this: 
 

 
  3 \x01\x04\x05\x06\x04\x07 \x01\t\n\x04\x07 \x01\x0b\x0c \r\x0e\x0f\x10\x11\r\n 1\x18\x08\x1e\x1f
  

 



 That is the start of page 3 of the World Health Organization's constitution in Arabic, as published on the WHO website ( apps.who.int/gb/bd/PDF/bd47/AR/constitution-ar.pdf ), read with pdfium. The page shows Arabic text. Its text layer holds control characters and punctuation. 


**Lien**: [Lire](https://dev.to/fetchloom/when-copying-text-from-a-pdf-gives-you-symbols-why-it-happens-and-a-short-check-2jc4)
