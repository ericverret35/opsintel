---
title: "GHSA-fhjh-xqqj-cjf5 — PyPI lightgbm"
date: "2026-09-16"
layout: post
category: "advisory"
osv_id: "GHSA-fhjh-xqqj-cjf5"
ecosystem: "PyPI"
packages: ["lightgbm"]
cvss: 0
links: ["https://nvd.nist.gov/vuln/detail/CVE-2026-92786", "https://github.com/lightgbm-org/LightGBM/issues/7357", "https://github.com/lightgbm-org/LightGBM", "https://github.com/lightgbm-org/LightGBM/blob/v4.6.0/include/LightGBM/tree.h#L691-L698", "https://github.com/lightgbm-org/LightGBM/blob/v4.6.0/src/io/tree.cpp#L750-L766", "https://www.vulncheck.com/advisories/lightgbm-through-4.7.0-out-of-bounds-write-via-crafted-model"]
tags: ["pypi"]
---

LightGBM crafted text models can cause out-of-bounds writes during SHAP prediction

## References
- https://nvd.nist.gov/vuln/detail/CVE-2026-92786
- https://github.com/lightgbm-org/LightGBM/issues/7357
- https://github.com/lightgbm-org/LightGBM
- https://github.com/lightgbm-org/LightGBM/blob/v4.6.0/include/LightGBM/tree.h#L691-L698
- https://github.com/lightgbm-org/LightGBM/blob/v4.6.0/src/io/tree.cpp#L750-L766
- https://www.vulncheck.com/advisories/lightgbm-through-4.7.0-out-of-bounds-write-via-crafted-model

