---
title: "GHSA-q6pp-gp3x-fc7h — npm tar"
date: "2026-12-29"
layout: post
category: "advisory"
osv_id: "GHSA-q6pp-gp3x-fc7h"
ecosystem: "npm"
packages: ["tar"]
cvss: 0
links: ["https://github.com/isaacs/node-tar/security/advisories/GHSA-q6pp-gp3x-fc7h", "https://nvd.nist.gov/vuln/detail/CVE-2026-162092", "https://github.com/isaacs/node-tar/commit/31e0dddd470f3fff7a91cfd8194ee3fe740c3856", "https://github.com/isaacs/node-tar", "https://github.com/isaacs/node-tar/releases/tag/v8.1.4"]
tags: ["npm"]
---

node-tar: ReadEntry.arrayBuffer() returns the whole zlib output buffer or shared Buffer pool behind a small entry, disclosing other process memory

## References
- https://github.com/isaacs/node-tar/security/advisories/GHSA-q6pp-gp3x-fc7h
- https://nvd.nist.gov/vuln/detail/CVE-2026-162092
- https://github.com/isaacs/node-tar/commit/31e0dddd470f3fff7a91cfd8194ee3fe740c3856
- https://github.com/isaacs/node-tar
- https://github.com/isaacs/node-tar/releases/tag/v8.1.4

