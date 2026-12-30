---
layout: post
title: Group trading fees by UTC date — Bybit with CCXT in Go
date: '2026-12-30'
category: tech-news
source: Dev.to
url: https://dev.to/ccxt/group-trading-fees-by-utc-date-bybit-with-ccxt-in-go-1344
tags:
- tech-news
- dev.to
---

## Group trading fees by UTC date — Bybit with CCXT in Go

**Source**: Dev.to

 Group executions by both day and fee currency. Keep the report scoped to the retrieved trade page so it cannot be confused with the full account ledger. 

 In CCXT,  FetchMyTrades  returns individual fills associated with your account. 

 
  
  
  Run the example
 

 Save the code as  main.go . Set  BYBIT_API_KEY  and  BYBIT_SECRET  in the process environment. Use a read-only key. Start in a new Go module directory and run  go mod init  only once. 
 

 
  go mod init example.com/tutorial
go get

**Lien**: [Lire](https://dev.to/ccxt/group-trading-fees-by-utc-date-bybit-with-ccxt-in-go-1344)
