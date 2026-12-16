---
layout: post
title: 'HDF5 in Pure Go: Appending Rows Without Rewriting the File, and a 732 MB File
  for 24 MB of Data'
date: '2026-12-16'
category: tech-news
source: Dev.to
url: https://dev.to/scigolib/hdf5-in-pure-go-appending-rows-without-rewriting-the-file-and-a-732-mb-file-for-24-mb-of-data-59p1
tags:
- tech-news
- dev.to
---

## HDF5 in Pure Go: Appending Rows Without Rewriting the File, and a 732 MB File for 24 MB of Data

**Source**: Dev.to

 Last month I wrote about  HDF5 in Pure Go: a 5 KB file that allocated 40 GB, and round-trip tests that lied . That was v0.14.3. Since then  scigolib/hdf5  went through v0.15.0, then two releases this article is about: v0.15.1, which shipped several capabilities quietly, and v0.16.0 on December 16, which adds the feature that started as an issue proposal: appending rows to a dataset without rewriting the file. 

  60 appends of 100 rows by 1,000 float32 made a 732 MB file for 24 MB of data.  Tha

**Lien**: [Lire](https://dev.to/scigolib/hdf5-in-pure-go-appending-rows-without-rewriting-the-file-and-a-732-mb-file-for-24-mb-of-data-59p1)
