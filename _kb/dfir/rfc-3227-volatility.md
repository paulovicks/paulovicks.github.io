---
title: RFC-3227-Volatility
permalink: /kb/dfir/rfc-3227-volatility/
repo: dfir
last_verified: 2026-12-28
---

# RFC 3227 Order of Volatility (Quick Reference)
Always collect most volatile artifacts first before altering disk or memory state:
1. CPU registers and cache
2. Routing tables, ARP cache, process table, kernel stats, and **RAM**
3. Temporary file systems (`/tmp`, swap)
4. Disk / persistent storage
5. Remote logging and monitoring data (SIEM, NetFlow, firewall logs)
6. Physical configuration and network topology
7. Archival media and backups

### Chain-of-Custody Hashing
Generate SHA-256 hashes immediately after acquiring triage archives:
```bash
# Linux
sha256sum triage_output.tar.gz > triage_output.tar.gz.sha256
```
```powershell
# Windows (PowerShell)
Get-FileHash .\triage_output.zip -Algorithm SHA256 | Format-List
```

> **Related Repo:** [`ir-triage-collector`](https://github.com/<username>/ir-triage-collector) — Zero-dependency live-response forensic triage scripts for Windows and Linux.
