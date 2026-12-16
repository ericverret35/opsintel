---
layout: post
title: 'We switched our local LLM from qwen3-coder 30B to qwen4: re-running the July
  comparison on 30 tasks'
date: '2026-12-16'
category: tech-news
source: Dev.to
url: https://dev.to/uehara/we-switched-our-local-llm-from-qwen3-coder-30b-to-qwen4-re-running-the-july-comparison-on-30-tasks-4d2n
tags:
- tech-news
- dev.to
---

## We switched our local LLM from qwen3-coder 30B to qwen4: re-running the July comparison on 30 tasks

**Source**: Dev.to

 We told our router to switch thinking off for the local model, and qwen3.8 kept thinking anyway. The setting sent  reasoning_effort=low ; on Ollama that only turns thinking down. It takes  none  to stop it. On our 30 tasks, that one parameter made qwen3.8 look more than twice as slow as it is: 76.8 seconds a task with  low , 29.1 with  none . 

 That was the one surprise in an otherwise routine job: re-checking the local model we picked in July. We run AI-driven development on a desk-side DGX S

**Lien**: [Lire](https://dev.to/uehara/we-switched-our-local-llm-from-qwen3-coder-30b-to-qwen4-re-running-the-july-comparison-on-30-tasks-4d2n)
