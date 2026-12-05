# Reference Audit

## Visual & Personal Branding References
- **DenverCoder1 / Awesome GitHub Profile README:** Adopted selective dynamic SVG components and clear section pacing; rejected noisy multi-widget stacking.
- **Sindre Sorhus:** Adopted restrained, authentic developer voice and clean non-corporate framing without copying layout verbatim.
- **Catppuccin Style Guide:** Adopted Mocha (dark) and Latte (light) pastel palettes with adjusted light-mode green (`#2D7A1E`) and muted (`#5C5F77`) tokens for WCAG AA text contrast.
- **NN/g & WCAG 2.2:** Applied progressive disclosure (`<details>`), scannable 2-column grids over cramped 4-column tables, single-line badge wrapping prevention, and `prefers-reduced-motion` CSS guards in SVGs.

## Dynamic Component & Action Audit
- **`Platane/snk/svg-only` (`v3.5.0`) + `crazy-max/ghaction-github-pages` (`v4.2.0`):** Active, generates `snake-dark.svg` and `snake-light.svg` on `output` branch via `GITHUB_TOKEN`.
- **`yoshi389111/github-profile-3d-contrib` (`v0.9.3`):** Active replacement for `lowlighter/metrics` `plugin_skyline`, because GitHub shut down `skyline.github.com` (causing default `plugin_skyline` runs to fail). Generates dual-theme `profile-3d-contrib/profile-cyber-genome.svg` via `GITHUB_TOKEN`.
- **`stats-organization/github-readme-stats-action` (`v2.1.1`):** Active replacement for rate-limited public `github-readme-stats.vercel.app` endpoints; generates committed SVGs under `profile/` (`card_width=350` prevents `top-langs` label clipping).
- **`gautamkrishnar/blog-post-workflow` (`1.9.8`):** Active RSS sync for `https://medium.com/feed/@adriansyah1230` preserving `BLOG-POST-LIST` markers.
- **`lowlighter/metrics` (`v3.34`):** Retained in `.github/workflows/metrics.yml` guarded by `env.HAS_METRICS_TOKEN == 'true'` so workflows remain green when `METRICS_TOKEN` is unset, and no unfinished setup text or broken images appear in `README.md`.
- **`capsule-render` & `readme-typing-svg`:** Replaced in the hero by self-hosted `assets/branding/hero-*.svg` so frame-0 text is always visible, zero Heroku latency occurs, and the DNA helix + blueprint grid reflects Cyber Genome directly.
