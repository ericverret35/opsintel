---
layout: post
title: I built a weekly price index for 149 open-weight LLMs and 19 cloud GPUs. Here's
  the pipeline and the self-host math
date: '2026-12-09'
category: tech-news
source: Dev.to
url: https://dev.to/kayvanzahiri/i-built-a-weekly-price-index-for-149-open-weight-llms-and-19-cloud-gpus-heres-the-pipeline-and-28bp
tags:
- tech-news
- dev.to
---

## I built a weekly price index for 149 open-weight LLMs and 19 cloud GPUs. Here's the pipeline and the self-host math

**Source**: Dev.to

 The same open-weight model can cost very different amounts depending on who serves it. GLM 5.3's cheapest output price is $1.10 per million tokens; the median provider charges $3.78. So I built  InferenceIndex : one table of 149 open-weight models across 66 providers (801 endpoints), plus live rental prices for 19 GPUs, refreshed every week. 

 
  
  
  The pipeline
 

 A Python job runs every Monday on GitHub Actions: 

 
 
 LLM prices : OpenRouter's public models and endpoints APIs, filtered 

**Lien**: [Lire](https://dev.to/kayvanzahiri/i-built-a-weekly-price-index-for-149-open-weight-llms-and-19-cloud-gpus-heres-the-pipeline-and-28bp)
