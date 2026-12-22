---
title: "GHSA-4cx6-qfwr-9vfq — PyPI gradio"
date: "2026-11-23"
layout: post
category: "advisory"
osv_id: "GHSA-4cx6-qfwr-9vfq"
ecosystem: "PyPI"
packages: ["gradio"]
cvss: 0
links: ["https://nvd.nist.gov/vuln/detail/CVE-2026-134825", "https://github.com/gradio-app/gradio/pull/14050", "https://github.com/gradio-app/gradio/commit/fda8037b83f316454e96201dfad96e50944f8547", "https://github.com/gradio-app/gradio", "https://github.com/gradio-app/gradio/blob/gradio%406.31.0/gradio/history.py#L521-L559", "https://github.com/gradio-app/gradio/releases/tag/gradio%406.32.0", "https://www.vulncheck.com/advisories/gradio-6.27.0-before-6.32.0-authentication-bypass-via-forged-host-header"]
tags: ["pypi"]
---

Gradio run-history endpoints can use the operator's Hugging Face token through a forged Host header

## References
- https://nvd.nist.gov/vuln/detail/CVE-2026-134825
- https://github.com/gradio-app/gradio/pull/14050
- https://github.com/gradio-app/gradio/commit/fda8037b83f316454e96201dfad96e50944f8547
- https://github.com/gradio-app/gradio
- https://github.com/gradio-app/gradio/blob/gradio%406.31.0/gradio/history.py#L521-L559
- https://github.com/gradio-app/gradio/releases/tag/gradio%406.32.0
- https://www.vulncheck.com/advisories/gradio-6.27.0-before-6.32.0-authentication-bypass-via-forged-host-header

