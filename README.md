# blog.brianrotich.com

Source for [blog.brianrotich.com](https://blog.brianrotich.com/), a collection of runbooks and technical notes built with Jekyll and published by GitHub Pages.

## Adding a post

Create a file at `_posts/YYYY-MM-DD-slug.md`:

```markdown
---
layout: post
title: A clear, specific title
date: 2026-12-19
description: One or two sentences shown on the home page and used for search and social previews.
tags:
  - linux
---

Start the body with a `##` heading. The post layout renders the title from front matter.
```

The `permalink` default in `_config.yml` publishes the post at `/runbooks/YYYY/MM/slug.html`. Keep that pattern so existing links continue to work.

## How the site is put together

- `_config.yml` holds site metadata, plugin configuration, and post defaults.
- `_layouts/` contains the shared page, home, and post templates.
- `_posts/` contains published posts. Feed and sitemap files are generated from them.
- `assets/css/main.css` contains all styling, including light and dark color schemes.
- `CNAME` sets the custom domain. Do not change or remove it.
- `index.md`, `404.html`, and `robots.txt` are the remaining top-level pages.

## Publishing

Push to `master`. GitHub Pages builds the site with Jekyll and deploys it to <https://blog.brianrotich.com/> automatically.

Only plugins supported by GitHub Pages are used (`jekyll-seo-tag`, `jekyll-feed`, and `jekyll-sitemap`), so there is no separate build workflow to maintain.
