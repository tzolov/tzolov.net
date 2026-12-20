# tzolov.net

Source of Christian Tzolov's website, technical blog and knowledge base.
Markdown content, built with [Zensical](https://zensical.org/).

## Local preview

Requires Python 3.11 or newer.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/zensical serve
```

Then open <http://localhost:8000>. For the same strict build that CI runs:

```bash
.venv/bin/zensical build --clean --strict
```

## Layout

| Path | Purpose |
|---|---|
| `docs/` | Site content. Everything here is published. |
| `docs/writing/posts/` | Blog posts, one Markdown file each |
| `docs/patterns/` | Knowledge Base notes |
| `overrides/` | Template overrides |
| `zensical.toml` | Site configuration |
| `.github/workflows/publish.yml` | Build and deploy to GitHub Pages |

## Write a post

Add a file to `docs/writing/posts/`:

```markdown
---
description: One sentence for search results and link previews
date:
  created: 2026-12-20
categories:
  - Agent Architecture
tags:
  - Memory
slug: my-post
draft: true
---
# Title

Excerpt shown in the listing.

<!-- more -->

Rest of the post.
```

Drafts appear in the local preview and are left out of the published build.

Remove `draft: true` when the article is ready. The native blog generates listings, archives and categories under `/writing/`. Keep the slug and publication year stable to preserve links.

## Deployment

Pushes and pull requests to `main` run a strict build with Python 3.13. Only a manual run of [the workflow](https://github.com/tzolov/tzolov.net/actions/workflows/publish.yml) on `main` uploads `site/` and deploys to GitHub Pages.

The site is served at <https://tzolov.net>. The custom domain and HTTPS are configured under repository Settings → Pages, which uses GitHub Actions as its source.

## Republished articles

The Spring engineering archive lives under `docs/writing/posts/YYYY/`.
Keep the source publication date in `date.created` and the Spring article URL
in `original_url`. The template uses that URL as the canonical link.
Omit `original_url` for articles first published on tzolov.net.

Every page shares `docs/assets/social-card.png` as its link preview image.

Images in `docs/assets/blog/` come from Spring's static assets, Spring AI
documentation (v1.0.0-M4 and v1.1.0), Spring AI Examples and Spring Cloud
Stream Applications. The five Anthropic workflow diagrams remain external.

## Organizing articles

Choose one category based on the main design question. Use the headings in
[the Knowledge Base](docs/patterns/index.md) as the category list. Add tags
for technologies and specific techniques. Reuse existing spellings.

Each category has a native archive under `/writing/category/`. When adding
a category, link the archive from the blog and add a short Knowledge Base
note with a concrete example and a link to a working implementation.
