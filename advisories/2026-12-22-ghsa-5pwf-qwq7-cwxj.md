---
title: "GHSA-5pwf-qwq7-cwxj — npm domutils"
date: "2026-12-22"
layout: post
category: "advisory"
osv_id: "GHSA-5pwf-qwq7-cwxj"
ecosystem: "npm"
packages: ["domutils"]
cvss: 0
links: ["https://github.com/fb55/domutils/security/advisories/GHSA-5pwf-qwq7-cwxj", "https://nvd.nist.gov/vuln/detail/CVE-2026-145166", "https://github.com/fb55/domutils/pull/2406", "https://github.com/fb55/domutils/commit/687bf59247f6929ee3ec86fac95dd26dcb28a017", "https://github.com/fb55/domutils/commit/ac3ba78ab40b6d7627e3d33fc684ab9719626782", "https://github.com/fb55/domutils", "https://github.com/fb55/domutils/blob/v4.0.2/src/querying.ts#L93-L129", "https://github.com/fb55/domutils/releases/tag/v4.1.0", "https://www.vulncheck.com/advisories/domutils-1.0.0-before-4.1.0-stack-overflow-via-uncontrolled-recursion-in-findone"]
tags: ["npm"]
---

domutils: Deeply nested documents overflow the call stack in findOne(), existsOne() and getElementById()

## References
- https://github.com/fb55/domutils/security/advisories/GHSA-5pwf-qwq7-cwxj
- https://nvd.nist.gov/vuln/detail/CVE-2026-145166
- https://github.com/fb55/domutils/pull/2406
- https://github.com/fb55/domutils/commit/687bf59247f6929ee3ec86fac95dd26dcb28a017
- https://github.com/fb55/domutils/commit/ac3ba78ab40b6d7627e3d33fc684ab9719626782
- https://github.com/fb55/domutils
- https://github.com/fb55/domutils/blob/v4.0.2/src/querying.ts#L93-L129
- https://github.com/fb55/domutils/releases/tag/v4.1.0
- https://www.vulncheck.com/advisories/domutils-1.0.0-before-4.1.0-stack-overflow-via-uncontrolled-recursion-in-findone

