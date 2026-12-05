# PRD — GitHub Profile Redesign (Cyber Genome: Personality Edition)

## Objective
Transform `Adrian463588/Adrian463588` from a résumé-style profile into a memorable, personality-driven GitHub landing page under the **Cyber Genome — Organized Chaos** direction while keeping full technical credibility for engineering teams and recruiters.

## Scope
- Custom light/dark SVG hero and footer assets (`assets/branding/`), backed by `assets/branding/design-tokens.json`.
- 10-section `README.md` rewrite in natural, conversational English with selective developer humor.
- Preservation of all 5 GitHub Actions workflows (`.github/workflows/snake.yml`, `profile-3d.yml`, `profile-stats.yml`, `metrics.yml`, `blog-posts.yml`).
- Supporting architecture, brand voice, design system, reference audit, and validation documentation under `docs/profile-redesign/` and `AGENTS.md`.

## Constraints
- GitHub-sanitized Markdown/HTML only (no JS, no unsupported CSS, no external font assumptions in SVGs).
- Light (`Catppuccin Latte`) and dark (`Catppuccin Mocha`) support across all custom SVGs and stats cards.
- Strictly verified facts only: exact roles, dates, project statuses (`research prototype` vs `active`), and forks labeled honestly.
- No remote push or account-level bio/settings modifications until authorized.

## Acceptance Criteria
1. Conversational English copywriting with zero AI-filler clichés and zero unverified claims.
2. Original Cyber Genome hero/footer SVGs with accessible contrast (>= 4.5:1) and `prefers-reduced-motion` support.
3. All existing workflows pass YAML validation and target valid repository asset paths.
4. Rendered `README.md` shows zero horizontal overflow on desktop (`1020px`) and mobile (`375px`) in both light and dark modes.
5. `<!-- BLOG-POST-LIST:START -->` / `<!-- BLOG-POST-LIST:END -->` markers preserved intact for `blog-posts.yml`.
