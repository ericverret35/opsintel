---
layout: post
title: Checkpoint/resume for CPU fine-tuning
date: '2026-12-11'
category: tech-news
source: Dev.to
url: https://dev.to/mycute_97b39c4e34027570f9/checkpointresume-for-cpu-fine-tuning-55of
tags:
- tech-news
- dev.to
---

## Checkpoint/resume for CPU fine-tuning

**Source**: Dev.to

 Streamft is a small fine-tuning trainer for machines that cannot hold the whole model. It streams a pre-quantized checkpoint from disk, materializes one transformer block at a time, and trains a LoRA adapter. The GPU paths already had resumable checkpoints. The CPU path did not, which was backwards: CPU runs are the ones most likely to be interrupted by a laptop sleeping, a shared machine, or a long-running shell. 

 1.4.0 fixes that.  streamft cpu  now saves a full checkpoint every N steps and

**Lien**: [Lire](https://dev.to/mycute_97b39c4e34027570f9/checkpointresume-for-cpu-fine-tuning-55of)
