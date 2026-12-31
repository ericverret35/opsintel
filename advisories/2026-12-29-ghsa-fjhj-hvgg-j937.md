---
title: "GHSA-fjhj-hvgg-j937 — Go go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
date: "2026-12-29"
layout: post
category: "advisory"
osv_id: "GHSA-fjhj-hvgg-j937"
ecosystem: "Go"
packages: ["go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc", "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp", "go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc", "go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp", "go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc", "go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploghttp", "go.opentelemetry.io/otel/exporters/otlp/otlptrace", "go.opentelemetry.io/otel/exporters/otlp/otlpmetric", "go.opentelemetry.io/otel/exporters/otlp/internal/retry"]
cvss: 0
links: ["https://github.com/open-telemetry/opentelemetry-go/security/advisories/GHSA-fjhj-hvgg-j937", "https://nvd.nist.gov/vuln/detail/CVE-2026-162186", "https://github.com/open-telemetry/opentelemetry-go/issues/8781", "https://github.com/open-telemetry/opentelemetry-go/pull/9632", "https://github.com/open-telemetry/opentelemetry-go/commit/46cb0502fa0e4f7f3ace44d9f6bea9f0f24b402c", "https://github.com/open-telemetry/opentelemetry-go", "https://github.com/open-telemetry/opentelemetry-go/releases/tag/exporters/otlp/otlplog/otlploggrpc/v0.24.0", "https://github.com/open-telemetry/opentelemetry-go/releases/tag/exporters/otlp/otlptrace/otlptracehttp/v1.48.0", "https://github.com/open-telemetry/opentelemetry-go/releases/tag/v1.48.0"]
tags: ["go"]
---

OpenTelemetry-Go: OTLP retry budget bypass on saturated throttle can block exports

## References
- https://github.com/open-telemetry/opentelemetry-go/security/advisories/GHSA-fjhj-hvgg-j937
- https://nvd.nist.gov/vuln/detail/CVE-2026-162186
- https://github.com/open-telemetry/opentelemetry-go/issues/8781
- https://github.com/open-telemetry/opentelemetry-go/pull/9632
- https://github.com/open-telemetry/opentelemetry-go/commit/46cb0502fa0e4f7f3ace44d9f6bea9f0f24b402c
- https://github.com/open-telemetry/opentelemetry-go
- https://github.com/open-telemetry/opentelemetry-go/releases/tag/exporters/otlp/otlplog/otlploggrpc/v0.24.0
- https://github.com/open-telemetry/opentelemetry-go/releases/tag/exporters/otlp/otlptrace/otlptracehttp/v1.48.0
- https://github.com/open-telemetry/opentelemetry-go/releases/tag/v1.48.0

