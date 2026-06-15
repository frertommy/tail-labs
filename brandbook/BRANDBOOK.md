# TAIL.TRADE — Brand Book

> **The First Perps for Sports.** Every team has a live price — reacting on matches, news and more. Long/short your conviction.

This document is the canonical reference for how TAIL.TRADE looks, sounds and behaves. It is distilled from the production frontend (`custom_perp/production → services/frontend`) and the Figma file [`tail.trade`](https://www.figma.com/design/FLIegXw9ktDPaTgnto8fmb/tail.trade). For a visual version, open [`index.html`](./index.html).

---

## 1. Brand essence

| | |
|---|---|
| **What it is** | A perpetuals exchange where sports teams trade like assets |
| **One-liner** | The First Perp for Sports |
| **Rallying cry** | The Hyperliquid of Sports. Join us. |
| **Promise** | Every team has a live price. Long/short your conviction. |
| **Personality** | A trading terminal that loves football: precise, fast, a little audacious |

The brand sits at the intersection of **market infrastructure** (dark, dense, tabular, monospaced) and **stadium energy** (floodlit lime, club crests, matchday tension). Lean technical first, sporty second.

## 2. Logo

The lockup is a **double-sparkle glyph + `TAIL.TRADE` wordmark** (geometric mono-style capitals with a center dot). Source SVG: [`core/brand/tail-trade-logo/`](../core/brand/tail-trade-logo/index.tsx) — a React component with `color` / `hoverColor` props, native size 117×24.

**Rules**

- Default rendering: **white on dark**. On hover or for emphasis: **Tail Lime `#B2ED68`**.
- Inverse block: the glyph alone may sit on a solid Tail Lime square (see Figma "Marketing" page) — use for avatars, app icons, social tiles.
- The glyph (two four-point sparkles, one large one small) may be used standalone at small sizes; the wordmark never appears without the glyph.
- Don't recolor outside white / lime / black, don't outline, don't shadow, don't rotate the sparkles.
- Clear space: keep at least the height of the small sparkle free on all sides.

## 3. Color

Two surfaces, one hero accent, one signal pair. Dark mode is the only mode.

### Surfaces (product)

| Token | Hex | Use |
|---|---|---|
| `bg.primary` | `#0C0E12` | App background |
| `bg.secondary` | `#0F1419` | Cards, panels, popovers |
| `bg.tertiary` | `#1A1F26` | Inputs, nested surfaces |
| `bg.quaternary` | `#34363A` | Raised chips |
| `bg.hover` | `#1F252E` | Hover states |
| `border` | `#2A3038` | All hairlines |
| `bg.landing` | `#242629` | Landing/marketing background |

### Text

| Token | Hex | Use |
|---|---|---|
| `text.primary` | `#E6E8EB` | Headlines, numbers |
| `text.secondary` | `#8C919A` | Labels, descriptions |
| `text.muted` | `#5C6370` | Hints, disabled |
| `text.landing` | `#EEF1F6` | Landing body copy |

### Accents

| Token | Hex | Meaning |
|---|---|---|
| **Tail Lime** `green` | `#B2ED68` | THE brand color. LONG, buy, CTAs, wins, logo hover. Light `#C4F285`, dark `#93D44A` |
| **Short Crimson** `red` | `#B30F43` | SHORT, sell, losses, destructive. Light `#D4135A`, dark `#8C0B34` |
| **Cyan** | `#00D9F5` | Informational, secondary charts. Light `#33E3F7`, dark `#00B8D4` |

**Ratios:** ~90% dark neutrals, ~7% lime, ~3% crimson/cyan. Lime is loud — it works because it's scarce. Never use lime and crimson decoratively; they always *mean* long/short, up/down, win/loss.

Chart series order: lime → cyan → crimson → gray → light lime.

## 4. Typography

Two faces, both from the Space family — the entire voice of the brand:

| Face | Weights | Role |
|---|---|---|
| **Space Grotesk** | 300–700 | UI, headings, body. Default sans. |
| **Space Mono** | 400, 700 | Prices, tickers, tables, hero display lines, anything that smells like a terminal |

**Rules**

- Body baseline: **14px / 1.5** — the product is information-dense by design.
- Hero display: Space Mono, **uppercase**, tight leading. Scale: 28px (mobile) → 36px (≥640px) → 48px (≥1280px).
- Numbers always get `font-variant-numeric: tabular-nums`.
- Uppercase + letterspacing for section eyebrows and stat labels; sentence case for descriptions.
- Font features: `'cv11', 'ss01'` enabled globally.

## 5. Voice & copy

Short. Declarative. Market-native. Team names are tickers.

**Canonical lines**

- `THE FIRST PERP FOR SPORTS.`
- `LONG ARSENAL.` (always lime) `SHORT PSG.` (always crimson)
- `The Hyperliquid of Sports. Join us.`
- `Every team has a live price. Reacting on matches, news and more. Long/short your conviction.`
- `OWN YOUR TEAM` · `PICK YOUR TEAM` · `EVERY TEAM HAS A PRICE`

**Patterns**

- Pair an action with a team: *Long conviction, short doubt.*
- Stats as proof: `30X Leverage`, `$1.20`, `0% slippage` — big mono numerals, small grotesk labels.
- Feature naming is engineering-flavored: "Direct Execution", "Cross-Margin", "Non-Custodial Settlement", "Every Club, One Oracle", "Real-time risk engine with circuit breakers".
- Trust markers spelled plainly: Trail of Bits, OpenZeppelin, Halborn, Sherlock.
- No exclamation marks. Periods at the end of display lines are part of the look.

## 6. Imagery

- **Stadium photography:** black & white, high contrast, floodlights and crowds — never color photos (see Figma "Marketing" banner).
- **Club crests:** rendered grayscale/desaturated on dark cards; color crests only inside product UI where identification matters.
- **Product shots:** real UI on `#0C0E12`, framed with the standard 1px `#2A3038` border, radius 10px.

## 7. Surfaces & chrome

- Radius scale: **6 / 8 / 10 / 14 px** (base 10px = `0.625rem`).
- Borders: always 1px `#2A3038`; landing uses `#242629`.
- Nav: 64px tall, transparent until scroll, then `rgba(12,14,18,0.8)` + 12px backdrop blur.
- Scrollbars: 6px, track `#0F1419`, thumb `#5C6370`, full-radius.
- Density over whitespace in product; generous vertical rhythm on landing.

## 8. Components (the reusable core)

Production-extracted, in [`core/`](../core/):

- **`core/ui/`** — Radix-based kit: button, card, dialog, dropdown-menu, input, form-input, form-select, label, popover, scroll-area, select, table, tooltip, command. Styled via the Tailwind theme tokens.
- **`core/landing/`** — page sections: `Navbar`, `HeroSection`, `FeaturesSection`, `FeaturesCards`, `CTASection`, `Footer`, `InteractiveGrid` (the animated grid background).
- **`core/brand/tail-trade-logo/`** — the logo as a React component.
- **`core/lib/utils.ts`** — `cn()` helper (clsx + tailwind-merge).

Tokens to wire them up: [`tokens/`](../tokens/) — `tail.css` (vanilla), `tailwind.theme.css` (Tailwind v4 `@theme`), `tail.tokens.json` (W3C / Tokens Studio).

## 9. Building a new page — recipe

1. Start from `#0C0E12` (product) or `#242629` (marketing). Dark only.
2. Import `tokens/tailwind.theme.css` (or `tail.css`).
3. Load Space Grotesk 300–700 + Space Mono 400/700.
4. Title in Space Mono uppercase with a period. Add one lime word maximum.
5. Body at 14px Grotesk, secondary text `#8C919A`.
6. Cards: `#0F1419`, 1px `#2A3038`, radius 10px.
7. CTAs: lime fill `#B2ED68` with near-black text, or ghost with 1px border.
8. Numbers in mono, tabular. Up = lime, down = crimson — no exceptions.
9. Reuse `core/landing` sections before designing new ones.

## 10. Sources

- **Figma:** [tail.trade](https://www.figma.com/design/FLIegXw9ktDPaTgnto8fmb/tail.trade) — pages: Landing page (`2665:7913`), Marketing (`3573:15928`), Product page and dashboard (`0:1`). Snapshots in [`design/screenshots/`](../design/screenshots/).
- **Code:** `github.com/DevLungTung/custom_perp` → `production` → `services/frontend`. The app remains the source of truth; this repo is the distilled, reusable layer.
