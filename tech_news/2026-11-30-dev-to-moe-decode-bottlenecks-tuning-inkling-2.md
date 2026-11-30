---
layout: post
title: 'MoE Decode Bottlenecks: Tuning Inkling 2 Mini on GB10'
date: '2026-11-30'
category: tech-news
source: Dev.to
url: https://dev.to/rammehta1899/moe-decode-bottlenecks-tuning-inkling-2-mini-on-gb10-1j40
tags:
- tech-news
- dev.to
---

## MoE Decode Bottlenecks: Tuning Inkling 2 Mini on GB10

**Source**: Dev.to

 Benchmarking Inkling 2 Mini on an NVIDIA GB10 unified memory system demonstrates how local Mixture-of-Experts inference shifts bottlenecks away from pure memory bandwidth toward routed expert GEMM execution. Achieving 101 tokens per second on a single stream requires pairing speculative decoding with CUDA graph replaying in vLLM to bypass CPU launch overhead. 

 However, this performance optimization introduces clear operational trade-offs. Speculative decoding relies heavily on high draft acce

**Lien**: [Lire](https://dev.to/rammehta1899/moe-decode-bottlenecks-tuning-inkling-2-mini-on-gb10-1j40)
