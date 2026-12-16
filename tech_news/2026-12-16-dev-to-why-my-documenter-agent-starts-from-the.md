---
layout: post
title: Why my documenter agent starts from the diff, then checks its own draft
date: '2026-12-16'
category: tech-news
source: Dev.to
url: https://dev.to/shubham399/why-my-documenter-agent-starts-from-the-diff-then-checks-its-own-draft-3pbm
tags:
- tech-news
- dev.to
---

## Why my documenter agent starts from the diff, then checks its own draft

**Source**: Dev.to

 
  
  
  Summary
 

 After the tech lead's validation passes, if the ticket changed behavior, the tech lead spawns the  documenter . It reads the ticket and the changed files, drafts docs for what the code does now, checks the draft against the code itself, runs  unslop  on it, and updates every doc the change touches. It runs on Haiku 5.5 with 5 tools, no shell, and no way to spawn another agent. A self-check by the same agent is weaker than a second reader, and the post does not measure wheth

**Lien**: [Lire](https://dev.to/shubham399/why-my-documenter-agent-starts-from-the-diff-then-checks-its-own-draft-3pbm)
