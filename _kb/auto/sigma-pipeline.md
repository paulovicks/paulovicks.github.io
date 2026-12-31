---
title: Sigma Rules to SIEM Queries
permalink: /kb/auto/sigma-pipeline/
repo: dfir
last_verified: 2026-12-28
---

# Detection-as-Code Pipeline

Validating Sigma rules locally before pushing to `development` or `main`:
```bash
# Check YAML schema integrity
sigma check ./rules/

# Example transpilation targets (Splunk, Elastic, Sentinel KQL, QRadar)
sigma convert -t splunk -p splunk_windows ./rules/
sigma convert -t lucene ./rules/
sigma convert -t kusto ./rules/
sigma convert -t qradar ./rules/
```
