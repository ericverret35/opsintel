---
layout: post
title: Designing a data pipeline that keeps raw spreadsheet values out of LLM requests
date: '2026-12-04'
category: tech-news
source: Dev.to
url: https://dev.to/bhavya_79a98e7fdaa95b51a2/designing-a-data-pipeline-that-keeps-raw-spreadsheet-values-out-of-llm-requests-25j
tags:
- tech-news
- dev.to
---

## Designing a data pipeline that keeps raw spreadsheet values out of LLM requests

**Source**: Dev.to

 My team is designing Litmus for the Calfus hackathon. The goal is to turn CSV and Excel files into a validated dataset for analysis and forecasting, while keeping raw spreadsheet values out of requests to external LLMs. 
Where we draw the boundary 
The design splits the workflow into two services: 

 
 Private data service. Reads the original files, validates and transforms the data, computes statistics, and trains forecasting models. 
 Agent service. Coordinates the workflow and pauses for hum

**Lien**: [Lire](https://dev.to/bhavya_79a98e7fdaa95b51a2/designing-a-data-pipeline-that-keeps-raw-spreadsheet-values-out-of-llm-requests-25j)
