# Design system

Flat, square, oversized type and a strong grid, in a navy, royal blue, purple, white and gold palette.
The palette is an inspiration only: the site uses no ministry, Garuda, university or agency logo as branding.

## Tokens

All colours are CSS variables defined on `:root` in `styles/theme.scss`; `styles/site.css` uses only those variables.

| Token | Value | Use |
|---|---|---|
| `--color-brand` | `#14213D` navy | Home hero, page banners, header rule, footer |
| `--color-purple` | `#4C2A85` | The one dark band on the home page, tags, eyebrows |
| `--color-action` | `#1D4ED8` royal blue | Links, buttons and the active nav item on light backgrounds |
| `--color-gold` | `#C9A227` | Thin rules, card top rules, eyebrows on navy, focus on dark. Under 5% of the area |
| `--color-gold-text` | `#8A6D0B` | The only gold allowed as text on white |
| `--color-bg` / `--color-surface` / `--color-surface-alt` | `#F8F7FC` / `#FFFFFF` / `#ECE8F6` | Page, cards, alternating sections |

## Contrast rules (WCAG 2.2 AA)

- White on navy 15.97:1, gold on navy 6.60:1, white on purple 10.62:1, royal blue on white 6.70:1, dark gold on white 4.91:1.
- Gold on purple is 4.39:1: large text (24px+, or 18.7px+ bold) only.
- Bright gold is never text on a light background.

## Type

IBM Plex Sans and IBM Plex Sans Thai, self-hosted in `assets/fonts/plex/` (SIL OFL). No Google Fonts calls.
Fluid sizes: display `clamp(2.75rem, 1.5rem + 5.5vw, 6rem)`, h1 `clamp(2.5rem, 1.6rem + 4vw, 4.75rem)`, h2 `clamp(1.75rem, 1.3rem + 1.8vw, 2.75rem)`, body 17px.
Thai text uses line-height 1.8 and no negative letter-spacing.

## Home page

`index.qmd`: navy hero → research areas → selected projects (first 3 by `order`) → latest 4 publications → purple "research focus" band → 3 recent news items → contact strip. Use only verified facts and no unverified numbers.
