---
title: "GHSA-fchq-xxfc-3c5m — npm @hono/aws-lambda"
date: "2026-12-22"
layout: post
category: "advisory"
osv_id: "GHSA-fchq-xxfc-3c5m"
ecosystem: "npm"
packages: ["@hono/aws-lambda", "@hono/lambda-edge", "hono"]
cvss: 0
links: ["https://github.com/honojs/hono/security/advisories/GHSA-fchq-xxfc-3c5m", "https://nvd.nist.gov/vuln/detail/CVE-2026-154431", "https://github.com/honojs/hono/commit/1639ded0ea69a47cf157c768c6f179c479e69015", "https://github.com/honojs/hono/commit/dac2420fa00e7fdc586e739b9e31ad7ad0267896", "https://github.com/honojs/hono", "https://github.com/honojs/hono/blob/44b51ce9995b297365f7808f5c3bf47d52973ecb/src/adapter/aws-lambda/handler.ts#L347-L352", "https://github.com/honojs/hono/releases/tag/%40hono/aws-lambda%401.0.3", "https://github.com/honojs/hono/releases/tag/%40hono/lambda-edge%401.0.3", "https://github.com/honojs/hono/releases/tag/v4.13.26", "https://www.vulncheck.com/advisories/hono-before-4.13.26-aws-lambda-adapter-path-confusion-via-host-header"]
tags: ["npm"]
---

Hono: AWS Lambda adapters put the `Host` header into the request URL without a check, leading to path confusion behind an Application Load Balancer

## References
- https://github.com/honojs/hono/security/advisories/GHSA-fchq-xxfc-3c5m
- https://nvd.nist.gov/vuln/detail/CVE-2026-154431
- https://github.com/honojs/hono/commit/1639ded0ea69a47cf157c768c6f179c479e69015
- https://github.com/honojs/hono/commit/dac2420fa00e7fdc586e739b9e31ad7ad0267896
- https://github.com/honojs/hono
- https://github.com/honojs/hono/blob/44b51ce9995b297365f7808f5c3bf47d52973ecb/src/adapter/aws-lambda/handler.ts#L347-L352
- https://github.com/honojs/hono/releases/tag/%40hono/aws-lambda%401.0.3
- https://github.com/honojs/hono/releases/tag/%40hono/lambda-edge%401.0.3
- https://github.com/honojs/hono/releases/tag/v4.13.26
- https://www.vulncheck.com/advisories/hono-before-4.13.26-aws-lambda-adapter-path-confusion-via-host-header

