---
layout: post
title: 'OpenAI Agents SDK evals: how to evaluate an Agents SDK agent after the hosted
  Evals shutdown'
date: '2026-12-29'
category: tech-news
source: Dev.to
url: https://dev.to/shubhampalriwala/openai-agents-sdk-evals-how-to-evaluate-an-agents-sdk-agent-after-the-hosted-evals-shutdown-16o8
tags:
- tech-news
- dev.to
---

## OpenAI Agents SDK evals: how to evaluate an Agents SDK agent after the hosted Evals shutdown

**Source**: Dev.to

  To evaluate an OpenAI Agents SDK agent, write test cases in code: run each input through  Runner.run , assert on  result.final_output , check the tool calls and handoffs in  result.new_items , grade open-ended answers with an LLM judge, and run the suite on every change.  The SDK records model calls, tool calls, guardrails and handoffs in its traces, but it has no eval runner, and OpenAI's hosted grading workflow in the Evals dashboard, including trace grading, shut down on November 30, 2026. 

**Lien**: [Lire](https://dev.to/shubhampalriwala/openai-agents-sdk-evals-how-to-evaluate-an-agents-sdk-agent-after-the-hosted-evals-shutdown-16o8)
