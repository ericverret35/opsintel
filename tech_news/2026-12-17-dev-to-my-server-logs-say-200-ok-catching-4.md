---
layout: post
title: '"My Server Logs Say 200 OK": Catching 4 Silent AI Agent Failures (and 3 Real
  Production Bugs) with Sentry Tracing'
date: '2026-12-17'
category: tech-news
source: Dev.to
url: https://dev.to/hscorpion/my-server-logs-say-200-ok-catching-4-silent-ai-agent-failures-and-3-real-production-bugs-with-4pd5
tags:
- tech-news
- dev.to
---

## "My Server Logs Say 200 OK": Catching 4 Silent AI Agent Failures (and 3 Real Production Bugs) with Sentry Tracing

**Source**: Dev.to

  This is a submission for the  Sentry Agent Tracing Challenge   

 
  
  
  What I Built
 

 Traditional APM tells you whether an HTTP endpoint crashed. It  cannot  tell you when an AI agent returned  200 OK  while lying to a customer, silently burning 5× tokens in a retry loop, stalling behind an unindexed MCP tool, or forgetting a refund cap on Turn 3 of a conversation. 

 I built  AgentOps Chaos Lab  — an interactive e-commerce support agent debugging workbench ( Next.js 16 + Sentry v11 + Ve

**Lien**: [Lire](https://dev.to/hscorpion/my-server-logs-say-200-ok-catching-4-silent-ai-agent-failures-and-3-real-production-bugs-with-4pd5)
