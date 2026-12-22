---
title: "GHSA-gxwc-9pfr-x84p — PyPI orjson"
date: "2026-12-10"
layout: post
category: "advisory"
osv_id: "GHSA-gxwc-9pfr-x84p"
ecosystem: "PyPI"
packages: ["orjson"]
cvss: 0
links: ["https://nvd.nist.gov/vuln/detail/CVE-2026-111186", "https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson", "https://github.com/ijl/orjson", "https://github.com/ijl/orjson/blob/6737895a1a4e3e26df0569a40147893a786f9a58/src/serialize/writer/container.rs#L150-L170", "https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/src/serialize/writer/num.rs#L76-L86", "https://github.com/pypa/advisory-database/tree/main/vulns/orjson/PYSEC-2026-4404.yaml", "https://osv.dev/vulnerability/CVE-2026-111186", "http://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson"]
tags: ["pypi"]
---

orjson: Heap buffer overflow in orjson.dumps() when serializing strings followed by numbers

## References
- https://nvd.nist.gov/vuln/detail/CVE-2026-111186
- https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson
- https://github.com/ijl/orjson
- https://github.com/ijl/orjson/blob/6737895a1a4e3e26df0569a40147893a786f9a58/src/serialize/writer/container.rs#L150-L170
- https://github.com/ijl/orjson/blob/bd00937c5c46ab20eb5d7fe1cfc034b906c4578f/src/serialize/writer/num.rs#L76-L86
- https://github.com/pypa/advisory-database/tree/main/vulns/orjson/PYSEC-2026-4404.yaml
- https://osv.dev/vulnerability/CVE-2026-111186
- http://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson

