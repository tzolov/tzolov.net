# ADR 0001: Use Zensical as the static site generator

- Status: Proposed
- Date: 2026-12-20
- Decider: Christian Tzolov

## Context

tzolov.net needs a Markdown-first, git-based generator for a personal site, a blog and a growing knowledge base, deployed with GitHub Actions to GitHub Pages, with low maintenance. Christian already knows MkDocs and Material for MkDocs.

The ground has moved under the MkDocs ecosystem:

- MkDocs 1.x is effectively unmaintained. MkDocs 2.0 is a pre-release rewrite with no plugin support, TOML config and no migration path, and Material for MkDocs will not run on it. [1]
- Material for MkDocs 9.x pins `mkdocs<2` and is in critical-maintenance mode, extended to **5 May 2027**. [1] Latest is 9.8.3.
- The Material team's successor is Zensical (MIT, Rust core, Python packaging). It reached 0.1.x in November 2026 and ships roughly weekly (0.1.7 on 17 Dec 2026). [2]

## Options

| | Zensical 0.1.7 | Material for MkDocs 9.8 |
|---|---|---|
| Blog (posts, archive, categories, read time, drafts, pagination) | Built in, verified | Built in, mature |
| Tags, RSS/JSON feed, social cards, privacy, llms.txt | Built in (native ports of the Material/MkDocs plugins), verified tags + RSS | Built in or via plugins |
| Theming | Same Material look; extra CSS and template overrides work (verified). Reusable components not shipped yet [3] | Mature, fully documented overrides |
| Third-party plugins | Only the listed compatible set; public module API is still "up next" [3] | Large ecosystem |
| Maintenance | Active, funded, frequent releases | Ends 5 May 2027 |
| Migration path | Reads `mkdocs.yml` directly or native `zensical.toml` | Must migrate within ~16 months anyway |
| Accessibility | Same base markup: `lang`, skip link, keyboard nav (spot-checked) | Same |
| Build speed | 5-page starter: 0.07s build, 864 KB output | Slower Python build, fine at this size |
| GitHub Pages | Official Actions workflow in docs [4] | Same pattern |

## Decision

Use **Zensical**, pinned to an exact version, with the native `zensical.toml` config.

Starting on Material would mean a guaranteed migration before May 2027, for a site that doesn't exist yet. Everything tzolov.net needs on day one (blog, tags, feed, search, overrides, Pages) already works in Zensical, and its config keys mirror Material's, so Christian's MkDocs knowledge carries over.

## Consequences

- Pre-1.0 software: pin the version, read release notes before bumping, keep `--strict` in CI.
- Avoid niche third-party MkDocs plugins until Zensical's module API lands.
- Keep custom templates small; the component system will change how theming is done.
- Fallback: since the config is near-identical, dropping back to Material 9.x for a few months is cheap if a blocker appears.

## Open questions

- Repo name and whether the site lives at the repo root (assumed `tzolov/tzolov.net`, custom domain `tzolov.net`).
- Visual identity (colours, fonts, logo) beyond the default theme.

## Sources

1. [MkDocs 2.0, Material for MkDocs blog](https://squidfunk.github.io/mkdocs-material/blog/2026/02/18/mkdocs-2.0)
2. [Zensical announcement](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/), [PyPI release history](https://pypi.org/project/zensical/)
3. [Zensical roadmap](https://zensical.org/roadmap/), [plugin compatibility](https://zensical.org/compatibility/plugins/)
4. [Zensical: publish your site](https://zensical.org/docs/publish-your-site/)
