---
title: tshark Rapid Triage
permalink: /kb/hunt/tshark-triage/
repo: threat-hunting
last_verified: 2026-12-28
---

# `tshark` Rapid Triage One-Liners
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
