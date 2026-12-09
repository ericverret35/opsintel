---
layout: post
title: wasm-opt made our WebAssembly module smaller and the download bigger
date: '2026-12-09'
category: tech-news
source: Dev.to
url: https://dev.to/revobill/wasm-opt-made-our-webassembly-module-smaller-and-the-download-bigger-48jg
tags:
- tech-news
- dev.to
---

## wasm-opt made our WebAssembly module smaller and the download bigger

**Source**: Dev.to

 Every guide on shipping Rust to the browser says the same thing: build with  opt-level = "s"  or  "z" , then run   wasm-opt   from Binaryen over the output. We did that for months. Then we measured what actually goes over the network, and removed it. 

 
  
  
  The module
 

  Revobill  has a public e-invoice validator that runs entirely in the browser: the visitor drops a file, and a WebAssembly module in a Web Worker checks it locally, with no upload. The module contains our full inspection 

**Lien**: [Lire](https://dev.to/revobill/wasm-opt-made-our-webassembly-module-smaller-and-the-download-bigger-48jg)
