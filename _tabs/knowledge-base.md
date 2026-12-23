---
icon: fas fa-book-open
order: 2
title: Knowledge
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

---

## <span class="badge-arch">SOP</span> Chirpy Theme Updating

When using the Chirpy Starter template, updating is handled by pulling upstream tags into your repository and updating your Ruby gems. Always run this on your `development` branch first so you can verify everything locally before merging to `main`.

* **NOTE:** Before upgrading major versions (e.g., `1.x` -> `2.x`), review the GitHub release notes beforehand to catch any breaking configuration changes.

### Checkout the Repository Branch (`development`)
```bash
git checkout development
````

### Add the Upstream Remote
Link the repository to the official `chirpy-starter` repository and verify it:
```bash
git remote add chirpy https://github.com/cotes2020/chirpy-starter.git
git remote -v
```
* **Optional:** If your workflow does not use the `assets/lib` submodules, tell Git to ignore it to avoid unnecessary pulls:
    ```bash
    git config submodule.assets/lib.ignore all
    ```

### Fetch Upstream Tags
```bash
git fetch chirpy --tags
```

### Merge the Target Release
Replace `<TARGET_VERSION_TAG>` with the version tag you are upgrading to:
```bash
git merge v<TARGET_VERSION_TAG> --squash --allow-unrelated-histories
```

### Resolve Conflicts
* If `assets/lib` shows up as a conflict, and you do not use the submodule, run:
    ```bash
    git restore --staged assets/lib
    ```
    * If you do use it, run the following with the recorded commit hash.
        ```bash
        git -C assets/lib merge <COMMIT_HASH>
        ```
    * Manually resolve any remaining conflicts in files you customized

### Commit the Upgrade
Replace `<TARGET_VERSION_TAG>` with the version tag you upgraded to:
```bash
git add . && git commit -m "chore: upgrade to <TARGET_VERSION_TAG>"
```

### Update Theme Gems
```bash
bundle update
```

### Verify & Deploy
Preview locally to confirm your updates.
```bash
bundle install
bundle exec jekyll serve --livereload
```
* Open `http://localhost:4000` in your browser

#### Pre-Flight Checks on `development`
Before touching `main`, make sure your working tree and builds are clean:

1. Confirm no leftover test/debug rules exist:
   * Remove any temporary rules (e.g., border/outline rule from `../assets/css/custom.css.bak`)
   * Check for unresolved merge markers: `git grep -nE "<<<<<<<|=======|>>>>>>>"`
2. Verify placeholders are replaced:
   * Confirm `_config.yml`, `_data/contact.yml` and `_tabs/XXX.md`
3. Run a production local build:
    ```bash
    git checkout development
    git status
    JEKYLL_ENV=production bundle exec jekyll build
    ```
   * **Optional:** Spot-check `_site/assets/css/custom.css`, `_site/index.html` and your custom `tabs` before publishing
4. Commit and push `development`:
    ```bash
    git add .
    git commit -m "chore: finalize chirpy <TARGET_VERSION_TAG> release"
    git push origin development
    ```

#### Option A: Pull Request Workflow (Recommended)
1. Open a `Pull Request` on GitHub from `development` -> `main`
2. Confirm no accidental secrets, (`_drafts/` shouldn't publish, verify front matter dates), or broken relative links are included
3. Merge using **Create a merge commit** (or **Squash and merge** if you prefer a single release commit on `main`)
4. Watch the **Actions** tab for `.github/workflows/pages-deploy.yml` to finish both `build` and `deploy`

#### Option B: Local Fast-Forward / Merge Workflow
If you prefer merging from the terminal:
```bash
git fetch origin
git checkout main
git pull origin main

## Merge development into main (use --no-ff to preserve release boundary)
git merge --no-ff development -m "Release: merge development into main"

git push origin main
```

#### Post-Deploy Verification
1. **GitHub Actions:** Confirm the `Build and Deploy` run is green (including `htmlproofer` if enabled)
2. **Live Site Check:** Hard-refresh ( `Ctrl+Shift+R` / `Cmd+Shift+R`) your GitHub Pages URL and check:
   * Variables and semantic badges render without strikethrough
   * Sidebar icons (`_data/contact.yml`) and `_tabs/*` load cleanly
   * Search and RSS feed respond with `200`
3. **Sync `development` (if needed):** If GitHub added a merge commit or you made a hotfix on `main`, bring `main` back into `:
   ```bash
   git checkout development && git merge main
   ```

#### Rollback SOP (If Production Breaks)
1. **Fastest Revert:** Revert the merge commit on `main` so **Actions** redeploys the last known-good build
    ```bash
    git revert -m 1 <MERGE_COMMIT_SHA> && git push origin main
    ```
2. **Fix Forward:** Patch on `development`, re-verify with the following and re-merge to `main`
    ```bash
    bundle exec jekyll serve --livereload
    ```

---

## <span class="badge-arch">SOP</span> RHEL: Reset Forgotten `root` Password

