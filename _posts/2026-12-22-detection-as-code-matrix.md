---
title: "Multi-SIEM Detection-as-Code with Sigma and GitHub Actions"
date: 2026-12-22 10:00:00 -0500
categories: [Detection Engineering, CI/CD]
tags: [sigma, suricata, threat-hunting, github-actions]
---

Managing SIEM detections like software prevents drift and vendor lock-in. In my [`threat-hunting`](https://github.com/<username>/threat-hunting) repository, I use a GitHub Actions strategy matrix to validate Sigma YAML syntax and transpile rules simultaneously across Splunk, Elasticsearch, Microsoft Sentinel (KQL), and IBM QRadar.

## Pipeline Overview
1. **Schema Check:** Runs `sigma check` to fail fast on YAML or schema errors.
2. **Parallel Matrix Conversion:** Validates backend compatibility across all target SIEMs before merging to `main`.
