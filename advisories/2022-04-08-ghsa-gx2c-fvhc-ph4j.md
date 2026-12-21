---
title: "GHSA-gx2c-fvhc-ph4j — Maven org.apache.hadoop:hadoop-common"
date: "2022-04-08"
layout: post
category: "advisory"
osv_id: "GHSA-gx2c-fvhc-ph4j"
ecosystem: "Maven"
packages: ["org.apache.hadoop:hadoop-common", "org.apache.hadoop:hadoop-common", "org.apache.hadoop:hadoop-common"]
cvss: 0
links: ["https://nvd.nist.gov/vuln/detail/CVE-2022-26612", "https://github.com/apache/hadoop", "https://github.com/apache/hadoop/commits/rel/release-2.10.2/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java", "https://github.com/apache/hadoop/commits/rel/release-3.2.3/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java", "https://github.com/apache/hadoop/commits/rel/release-3.3.3/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java", "https://github.com/apache/hadoop/commits/rel/release-3.4.0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java", "https://issues.apache.org/jira/browse/HADOOP-18317", "https://lists.apache.org/thread/hslo7wzw2449gv1jyjk8g6ttd7935fyz", "https://security.netapp.com/advisory/ntap-20220519-0004"]
tags: ["maven"]
---

Path traversal in Hadoop

## References
- https://nvd.nist.gov/vuln/detail/CVE-2022-26612
- https://github.com/apache/hadoop
- https://github.com/apache/hadoop/commits/rel/release-2.10.2/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java
- https://github.com/apache/hadoop/commits/rel/release-3.2.3/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java
- https://github.com/apache/hadoop/commits/rel/release-3.3.3/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java
- https://github.com/apache/hadoop/commits/rel/release-3.4.0/hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/fs/FileUtil.java
- https://issues.apache.org/jira/browse/HADOOP-18317
- https://lists.apache.org/thread/hslo7wzw2449gv1jyjk8g6ttd7935fyz
- https://security.netapp.com/advisory/ntap-20220519-0004

