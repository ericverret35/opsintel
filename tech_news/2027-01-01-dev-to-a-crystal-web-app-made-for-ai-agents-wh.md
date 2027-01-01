---
layout: post
title: A Crystal web app made for AI agents, where I still get to write the fun part
date: '2027-01-01'
category: tech-news
source: Dev.to
url: https://dev.to/eliasjpr/a-crystal-web-app-made-for-ai-agents-where-i-still-get-to-write-the-fun-part-35do
tags:
- tech-news
- dev.to
---

## A Crystal web app made for AI agents, where I still get to write the fun part

**Source**: Dev.to

 
   struct   AgentTools  ::  RefundStatusEndpoint 
   include   Azu  ::  Endpoint  (  AgentTools  ::  RefundStatusRequest  ,   AgentTools  ::  RefundResponse  ) 

   get   "/agent/refund_status" 
   description   "Read where a refund stands: requested, approved, issued, declined or closed." 
   mcp_tool   "refund_status"  ,   title  :   "Read a refund" 

   def   call   :   AgentTools  ::  RefundResponse 
     content_type   "application/json" 
     person   =   AgentAccess  .  person  (  princ

**Lien**: [Lire](https://dev.to/eliasjpr/a-crystal-web-app-made-for-ai-agents-where-i-still-get-to-write-the-fun-part-35do)
