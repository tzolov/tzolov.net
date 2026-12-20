# Working on tzolov.net

- Write in Christian's voice for engineers. Lead with the engineering problem and explain trade-offs across frameworks.
- Use only supplied or verified professional claims. Keep drafts marked with `draft: true`.
- Edit Markdown in `docs/`. Keep working notes and decisions in `planning/`. Never store secrets in either directory.
- Prefer native Zensical features. Preserve existing URLs and keep dependencies pinned.
- Follow README.md for setup. Run `.venv/bin/zensical build --clean --strict` and inspect affected pages before handing off changes. Do not edit generated files.
- Get explicit authorization before pushing, publishing or changing DNS. Pushes to main run the strict build. Deployment requires manual dispatch on main.
