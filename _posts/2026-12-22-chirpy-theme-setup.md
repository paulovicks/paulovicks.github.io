---
title: "GitHub Pages: Scaffolding the Chirpy Theme"
date: 2026-12-22 10:00:00 -0500
categories: [GitHub]
tags: [github-pages, jekyll, chirpy, ssg, sop]
---

Step-by-step scaffold to get `Chirpy` running locally from a development branch and deploying it to `main` automatically via GitHub Actions.

## Initialize from the Chirpy Starter Template
Visit the official `cotes2020/chirpy-starter` repository on GitHub, click **Use this template → Create a new repository**, or copy its starter files (`_config.yml`, `Gemfile`, `_tabs/`, `_posts/`, `.github/workflows/pages-deploy.yml`) into your existing `development` branch.

## Configure `_config.yml`
Update the key sections in `_config.yml` to reflect your brand

Minimal Example:
```yaml
theme: jekyll-theme-chirpy

lang: en
timezone: America/New_York

# Site Identity
title: "[Your Name]"
tagline: "[Your Tagline: Creative Oneliner]"
description: >-
  [Detailed description about you and your site/blog.]

url: "https://<username>.github.io"
github:
  username: <username>

social:
  name: "[Your Name]"
  email: you@example.com
  links:
    - https://github.com/<username>
    - https://linkedin.com/in/yourprofile

# Force Dark Mode by default to match Midnight Slate
theme_mode: dark

# Navigation & Pagination
toc: true
paginate: 10

# Permalinks
permalink: /posts/:title/
```

## Scaffold Your Pages
### `_tabs/about.md` (Your Site Landing Page)
```markdown
---
icon: fas fa-user-shield
order: 4
---

<PLACE_INTRO_HERE>

### Background
* **Education:**
* **Experience:**

### Featured Repositories/Publications
* **[first-repo-title](https://github.com/<username>/first-repo-title)** - First Repository
* **[second-repo-title](https://github.com/<username>/second-repo-title)** - Second Repository
* **[first-pub-title](https://example.com/first-pub-title)** - First Publication
* **[second-pub-title](https://example.com/second-pub-title)** - Second Publication

```

### `_tabs/<SOME_CUSTOM_TAB_TITLE>`
```markdown
---
icon: fas fa-book
order: 1
title: MY_CUSTOM_TAB
---
```

### First Starter Post: _posts/YYYY-MM-DD-first-post-title.md
```markdown
---
title:
date:
categories: [category1, category2, category3]
tags: [tag1, tag2, tag3]
---
```

### Preview Locally & Deploy via GitHub Actions
#### Preview Locally (Ruby/Bundler)
```bash
git checkout development
bundle install
bundle exec jekyll serve --livereload
```
* Open `http://localhost:4000` to verify your customizations and site layout

#### Configure GitHub Pages Deployment
* On your GitHub repository, go to **Settings -> Pages -> Build and Deployment***
* Change **Source** from *Deploy from a branch* to *GitHub Actions*
* When you merge `development` into `main`, `.github/workflows/pages-deploy.yml` automatically builds Chirpy and published it to `https://<username>.github.io`
