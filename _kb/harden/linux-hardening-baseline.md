---
title: Linux Hardening Baseline
permalink: /kb/harden/linux-hardening-baseline/
repo: harden
last_verified: 2026-12-28
---

# Linux Hardening

## Linux `sysctl` Network Stack Checks (CIS / NIST 800-53)
Verify IP forwarding, ICMP redirect handling, and SYN cookies on a live host:
```bash
sysctl net.ipv4.ip_forward \
       net.ipv4.conf.all.accept_redirects \
       net.ipv4.conf.all.send_redirects \
       net.ipv4.tcp_syncookies \
       net.ipv4.conf.all.log_martians
```

## OpenSSH Hardening Quick Audit
Confirm key baseline directives are enforced before restarting `sshd`:
```bash
sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|x11forwarding'
```

> **Related Repo:** [`net-hardening-baselines`](https://github.com/<username>/net-hardening-baselines) — Production-tested `sysctl` and OpenSSH baselines with a non-destructive compliance audit script.
