---
title: "GHSA-fvj4-9rvp-wvfc — PyPI svglib"
date: "2026-11-27"
layout: post
category: "advisory"
osv_id: "GHSA-fvj4-9rvp-wvfc"
ecosystem: "PyPI"
packages: ["svglib"]
cvss: 0
links: ["https://github.com/deeplook/svglib/security/advisories/GHSA-cmj4-5g24-pp37", "https://nvd.nist.gov/vuln/detail/CVE-2026-137952", "https://github.com/deeplook/svglib/commit/be3c218c35845acb5ad88cca6352a85b0eaad00e", "https://github.com/deeplook/svglib/blob/f99f799e6ed5841e3a405d0536a0a79ed991331c/src/svglib/svglib.py#L1427-L1440", "https://github.com/deeplook/svglib/releases/tag/v2.5.0", "https://www.vulncheck.com/advisories/svglib-before-2.5.0-denial-of-service-via-recursive-image-fragment-references"]
tags: ["pypi"]
---

Duplicate Advisory: svglib allows unbounded recursive fragment expansion through internal <image> references

## References
- https://github.com/deeplook/svglib/security/advisories/GHSA-cmj4-5g24-pp37
- https://nvd.nist.gov/vuln/detail/CVE-2026-137952
- https://github.com/deeplook/svglib/commit/be3c218c35845acb5ad88cca6352a85b0eaad00e
- https://github.com/deeplook/svglib/blob/f99f799e6ed5841e3a405d0536a0a79ed991331c/src/svglib/svglib.py#L1427-L1440
- https://github.com/deeplook/svglib/releases/tag/v2.5.0
- https://www.vulncheck.com/advisories/svglib-before-2.5.0-denial-of-service-via-recursive-image-fragment-references

