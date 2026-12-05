---
layout: post
title: Two `<FormField>`s, One `id`. `useId` Stops Them From Colliding.
date: '2026-12-05'
category: tech-news
source: Dev.to
url: https://dev.to/parsajiravand/two-s-one-id-useid-stops-them-from-colliding-182b
tags:
- tech-news
- dev.to
---

## Two `<FormField>`s, One `id`. `useId` Stops Them From Colliding.

**Source**: Dev.to

 A design system component passes its accessibility audit in isolation. Put two  &lt;FormField&gt; s on the same settings page — say, "Email" and "Backup email" — and the audit tool flags the second one: label not associated with its control. Click the first label and the first input focuses, exactly like it should. Click the second label and nothing happens. 

 Open the DOM and the bug is sitting right there: both inputs have  id="field-input" . Both labels have  for="field-input" . The browser

**Lien**: [Lire](https://dev.to/parsajiravand/two-s-one-id-useid-stops-them-from-colliding-182b)
