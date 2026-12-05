# Design System — Cyber Genome

Design tokens live in [`assets/branding/design-tokens.json`](../../assets/branding/design-tokens.json).

## Color System (Catppuccin Mocha & Latte)
- **Dark (`hero-dark.svg`, `footer-dark.svg`, `stats-dark.svg`, `top-langs-dark.svg`):**
  - Mantle `#181825`, Base `#1E1E2E`, Border `#45475A`, Primary Text `#CDD6F4`, Secondary `#BAC2DE`, Muted `#9399B2`.
  - Accents: Bio Mint `#94E2D5`, Lavender `#CBA6F7`, Cyber Blue `#89B4FA`, Peach `#FAB387`, Soft Pink `#F5C2E7`, Green `#A6E3A1`.
- **Light (`hero-light.svg`, `footer-light.svg`, `stats-light.svg`, `top-langs-light.svg`):**
  - Base `#EFF1F5`, Mantle `#E6E9EF`, Border `#BCC0CC`, Primary Text `#4C4F69`, Secondary/Muted `#5C5F77`.
  - Accents: Bio Mint `#179299`, Mauve `#8839EF`, Blue `#1E66F5`, Peach `#FE640B`, Green `#2D7A1E` (tuned for >= 4.5:1 text contrast).

## Semantic Roles
- **Teal (Bio Mint):** Scientific computing, status indicators, bioengineering motifs.
- **Lavender / Mauve:** Creativity, research curiosity, terminal accents.
- **Blue:** Software engineering and navigation.
- **Peach / Pink:** Secondary personality accents.

## Typography, Spacing & Motion
- **Markdown content:** GitHub-native typography, sentence-case headings, short paragraphs, generous horizontal rules.
- **Custom SVGs:** System sans-serif (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`) + monospace companion (`ui-monospace, 'Cascadia Code', 'JetBrains Mono', Consolas, monospace`), 4px/8px spacing increments.
- **Motion:** Subtle helix pulse and status indicator dot in hero, cursor blink in footer, animated contribution snake; wrapped in `@media (prefers-reduced-motion: reduce)` inside custom SVGs.
