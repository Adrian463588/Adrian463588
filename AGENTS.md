# AGENTS.md — Profile Repository Maintenance Guide

## Repository Layout
- `README.md` — Main GitHub profile page (`Cyber Genome — Organized Chaos`).
- `assets/branding/` — Design tokens (`design-tokens.json`) and custom light/dark SVG hero & footer artwork.
- `profile/` — Action-generated GitHub stats & top-language cards (`stats-*.svg`, `top-langs-*.svg`).
- `profile-3d-contrib/` — Action-generated dual-theme 3D contribution graph (`profile-cyber-genome.svg`).
- `.github/workflows/` — Automated workflows (`snake.yml`, `profile-3d.yml`, `profile-stats.yml`, `metrics.yml`, `blog-posts.yml`).
- `docs/profile-redesign/` — Design system, voice guidelines, reference audit, and validation reports.

## Editing Rules
1. Keep `<!-- BLOG-POST-LIST:START -->` and `<!-- BLOG-POST-LIST:END -->` intact so `blog-posts.yml` continues syncing Medium posts.
2. Put inline Shields badges on a single line separated by spaces so they stay horizontal across Markdown renderers.
3. Keep dark/light asset pairs in `<picture>` tags (`prefers-color-scheme: dark` and `light`).
4. Do not add `METRICS_TOKEN` placeholder text or broken image paths to `README.md`; only embed `profile/metrics.*.svg` after `METRICS_TOKEN` is configured and `metrics.yml` succeeds.
5. Keep third-party GitHub Actions pinned to verified commit SHAs with version comments.
6. Verify factual accuracy (dates, roles, repo links, research disclaimers) before committing changes.
