---
title: "GitHub Pages: Going from Development Drafts to Published Posts"
date: 2026-12-22 10:00:00 -0500
categories: [GitHub]
tags: [github-pages, jekyll, chirpy, ssg, sop, writing, publishing]
---

When your blog posts are still in a development phase make sure they live in `_drafts` at the repository root, not inside
a subdirectory of `_posts/`

Jekyll only looks for unpublished drafts at the root-level `_drafts/` directory (e.g., `./_drafts/`). Putting a `_drafts` folder inside `_posts/` won't make Jekyll treat its files as drafts—Jekyll will either treat them as ordinary post content/assets or ignore them depending on layout/front matter, and it breaks the standard draft workflow.

## How to use it with Chirpy & GitHub Actions

* **Folder Path:** `_drafts/1970-01-01-my-next-post.md` (date prefix os optional for drafts, though keeping the naming convention makes promoting to `_posts/` easier)
* **Local Preview:**
    ```bash
    bundle exec jekyll serve --drafts --livereload
    ```
* **Promoting to Publish:** Move the file to `_posts/` (and ensure it has a valid `YYYY-MM-DD-` filename and front matter date)
* **Production Safety:** Because the `pages-deploy.yml` runs `bundle exec jekyll b` (without `--drafts`), drafts in the root `_drafts/` folder are excluded from production builds automatically
