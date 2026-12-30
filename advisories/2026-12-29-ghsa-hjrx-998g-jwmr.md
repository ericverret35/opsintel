---
title: "GHSA-hjrx-998g-jwmr — npm tar"
date: "2026-12-29"
layout: post
category: "advisory"
osv_id: "GHSA-hjrx-998g-jwmr"
ecosystem: "npm"
packages: ["tar"]
cvss: 0
links: ["https://github.com/isaacs/node-tar/security/advisories/GHSA-hjrx-998g-jwmr", "https://nvd.nist.gov/vuln/detail/CVE-2026-162095", "https://github.com/isaacs/node-tar/commit/daae9495dbd45adde342f7a5910e966a1ab6b9b7", "https://github.com/isaacs/node-tar", "https://github.com/isaacs/node-tar/releases/tag/v8.1.1"]
tags: ["npm"]
---

node-tar does not consume GNU oldgnu sparse (typeflag 'S') continuation blocks, causing an entry-framing differential

## References
- https://github.com/isaacs/node-tar/security/advisories/GHSA-hjrx-998g-jwmr
- https://nvd.nist.gov/vuln/detail/CVE-2026-162095
- https://github.com/isaacs/node-tar/commit/daae9495dbd45adde342f7a5910e966a1ab6b9b7
- https://github.com/isaacs/node-tar
- https://github.com/isaacs/node-tar/releases/tag/v8.1.1

