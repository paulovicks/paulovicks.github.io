---
icon: fas fa-book
order: 1
title: Knowledge Base
---

A curated index of operational runbooks, detection snippets, hardening baselines, and DFIR quick-references. Built from 21+ years of hands-on IT, systems administration, and cybersecurity engineering.

---

## <span class="badge-hunt">Packet Analysis</span> Network & Threat Hunting

### `tshark` Rapid Triage One-Liners
Extract top DNS queries from an offline PCAP:
```bash
tshark -r capture.pcap -Y "dns.flags.response == 0" -T fields -e dns.qry.name | sort | uniq -c | sort -rn | head -n 20
```

List TLS SNI hostnames and destination IPs for C2/beaconing review:
```bash
tshark -r capture.pcap -Y "tls.handshake.type == 1" -T fields -e ip.dst -e tls.handshake.extensions_server_name | sort -u
```

Filter suspicious HTTP User-Agents:
```bash
tshark -r capture.pcap -Y "http.user_agent" -T fields -e ip.src -e http.user_agent | sort -u
```

### Suricata Offline PCAP Testing
Run custom signatures against a captured PCAP without live interface capture:
```bash
suricata -r capture.pcap -s custom.rules -l ./suricata-logs
```

> **Related Repo:** [`threat-hunting`](https://github.com/<username>/threat-hunting) — Suricata signatures, `tshark` workflows, and multi-SIEM Sigma validation.

---

## <span class="badge-dfir">DFIR</span> Incident Response & Triage

### RFC 3227 Order of Volatility (Quick Reference)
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

---

## <span class="badge-harden">Hardening</span> System & Network Baselines

### Linux `sysctl` Network Stack Checks (CIS / NIST 800-53)
Verify IP forwarding, ICMP redirect handling, and SYN cookies on a live host:
```bash
sysctl net.ipv4.ip_forward \
       net.ipv4.conf.all.accept_redirects \
       net.ipv4.conf.all.send_redirects \
       net.ipv4.tcp_syncookies \
       net.ipv4.conf.all.log_martians
```

### OpenSSH Hardening Quick Audit
Confirm key baseline directives are enforced before restarting `sshd`:
```bash
sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|x11forwarding'
```

> **Related Repo:** [`net-hardening-baselines`](https://github.com/<username>/net-hardening-baselines) — Production-tested `sysctl` and OpenSSH baselines with a non-destructive compliance audit script.

---

## <span class="badge-auto">CI/CD</span> Detection-as-Code Pipeline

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
