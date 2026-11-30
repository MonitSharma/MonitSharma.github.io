# monitsharma.github.io

The source repository for the root of [monitsharma.github.io](https://monitsharma.github.io/). The main site is the portfolio at [monitsharma.github.io/portfolio](https://monitsharma.github.io/portfolio/); this repository's home page redirects there.

## What is here

- **Redirect** — [`index.html`](index.html) sends visitors to the portfolio.
- **Writing** — the Markdown sources and build for essays under [`/writing/`](writing/), including series, tags, search and RSS. The build also exports each essay to the portfolio repository.
- **Browser tools** — the [Practice Lab](practice.html) and [circuit simulator](simulator.html), kept as standalone pages.

The site is a static GitHub Pages project. There is no database, login, or server runtime required to read the published pages.

## Local development

Requires Node.js and npm.

```bash
npm install
npm run build
npm test
```

`npm run build` validates the Markdown sources and generates the writing pages, search index, RSS feed, sitemap, and robots file.

Useful checks:

```bash
npm run audit:links
npm run audit:a11y
```

These audits write reports under [`reports/`](reports/). Some migrated images intentionally remain flagged for alt-text review until meaningful descriptions are available.

## Writing workflow

Create a new article in [`content/writing/posts/`](content/writing/posts/) with front matter like:

```yaml
---
title: "A clear article title"
slug: a-clear-article-title
date: "2026-08-12"
status: published
excerpt: "One sentence used for cards, metadata, and the feed."
tags:
  - quantum computing
authors:
  - Monit Sharma
canonical_url: https://monitsharma.github.io/writing/a-clear-article-title/
draft: false
---
```

Then run:

```bash
npm run build:writing
npm test
```

The publisher supports KaTeX equations, syntax-highlighted code blocks with copy buttons, Mermaid diagrams, tables, footnotes, citations, images with captions, YouTube embeds, article series, tags, search, and related-article navigation.

Do not edit generated files in [`writing/`](writing/) directly. Edit the Markdown source, series YAML, or tag descriptions and rebuild instead.

## Repository layout

```text
content/writing/       Markdown posts, series, tags, and migration data
writing/               Generated static writing pages and search assets
scripts/               Writing, migration, and audit build scripts
tests/                 Node test suite and Markdown feature fixtures
docs/                  Authoring and publishing notes
index.html             Redirect to the portfolio
practice.html          Browser-based Practice Lab
simulator.html         Browser-based circuit simulator
```

## Deployment

The repository is designed for GitHub Pages. Generated static output should be committed alongside its source files before publishing. The main branch is the deployment source for the public site.

## License and content

The repository contains personal educational material, migrated writing, project links, and generated site output. Please open an issue before reusing substantial content or changing the publishing structure.
