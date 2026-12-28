---
layout: post
title: Repérer les conflits de fusion entre worktrees Claude Code avant de fusionner,
  avec git merge-tree et Merge Station d'osFoundry
date: '2026-12-28'
category: tech-news
source: Dev.to
url: https://dev.to/bbt-fr/reperer-les-conflits-de-fusion-entre-worktrees-claude-code-avant-de-fusionner-avec-git-merge-tree-37a0
tags:
- tech-news
- dev.to
---

## Repérer les conflits de fusion entre worktrees Claude Code avant de fusionner, avec git merge-tree et Merge Station d'osFoundry

**Source**: Dev.to

 
  main                  &lt;- worktree-winter-menu   exit 0
main                  &lt;- worktree-price-update  exit 0
main                  &lt;- worktree-hours         exit 0
worktree-winter-menu  &lt;- worktree-price-update  exit 1  prices.csv
worktree-winter-menu  &lt;- worktree-hours         exit 0
worktree-price-update &lt;- worktree-hours         exit 0
  

 



 Voilà la réponse complète pour un petit dépôt : trois branches comme celles que laissent les sessions worktree de Claude Code,

**Lien**: [Lire](https://dev.to/bbt-fr/reperer-les-conflits-de-fusion-entre-worktrees-claude-code-avant-de-fusionner-avec-git-merge-tree-37a0)
