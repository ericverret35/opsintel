---
layout: post
title: We Tested CI Scanning Across Express, Vite, Curl, and 3 OSes. Here Is What
  Broke (MYPROJ~1 and yq eval) Sentinel IR MCP
date: '2026-12-20'
category: tech-news
source: Dev.to
url: https://dev.to/jackymencz/we-tested-ci-scanning-across-express-vite-curl-and-3-oses-here-is-what-broke-myproj1-and-yq-53o9
tags:
- tech-news
- dev.to
---

## We Tested CI Scanning Across Express, Vite, Curl, and 3 OSes. Here Is What Broke (MYPROJ~1 and yq eval) Sentinel IR MCP

**Source**: Dev.to

  Verdict:  Ready for Windows release with  0 blockers ,  1 should-fix  (Windows 8.3 short-path mismatch in  paths.js ), and  1 minor / upstream  sentinel-ir  anomaly  ( yq eval  in  .github/scripts/*.sh  flagged  critical  with empty  forbidden / riskSignals ). Commit  3688f36  passed  npm test  (206 pass, 0 fail, 12 platform skips), mixed-case NTFS CI folders ( .GitHub\Workflows\X.YML ,  .CircleCI\Config.YML ,  .BuildKite\Pipeline.YAML ), audit log wording ( incomplete: text patterns only ), N

**Lien**: [Lire](https://dev.to/jackymencz/we-tested-ci-scanning-across-express-vite-curl-and-3-oses-here-is-what-broke-myproj1-and-yq-53o9)
