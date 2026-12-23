---
title: "GitHub Pages: Updating Chirpy Theme"
date: 2026-12-22 11:00:00 -0500
categories: [GitHub]
tags: [github-pages, jekyll, chirpy, ssg, sop]
---

When using the Chirpy Starter template, updating is handled by pulling upstream tags into your repository and updating your Ruby gems. Always run this on your `development` branch first so you can verify everything locally before merging to `main`.

## Pipeline Overview
1. **Schema Check:** Runs `sigma check` to fail fast on YAML or schema errors.
2. **Parallel Matrix Conversion:** Validates backend compatibility across all target SIEMs before merging to `main`.
