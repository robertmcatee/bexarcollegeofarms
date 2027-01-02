# The Roll of Arms (College of Arms of Bexar) — Design Specification

Live at https://robertmcatee.net/bexarcollegeofarms/ and
https://robertmcatee.net/bexarcollegeofarms/records.html ·
Repo: `robertmcatee/bexarcollegeofarms` · Pages: `index.md` (the Roll) and
`records.md` (the Records), both Jekyll fragments — front matter with a
title only, then link/style/markup blocks; no doctype, no layout key.
Heraldic canon (blazon, construction, entry rules) lives in the estate
Style of Record, not here; this file covers page design only.

## Register

Record — paper ground, Tobacco Serif, estate ribbon and grouped footer.
Heraldry is the subject, in the formal register above the house style.

## Build / Jekyll relationship

- `_config.yml` sets only `title`, `description`, and
  `baseurl: "/bexarcollegeofarms"`. It names **no theme and no layout**.
- GitHub Pages therefore wraps each fragment in its default layout:
  the served pages carry the Jekyll SEO tag (Jekyll 3.10.0) and the
  content sits inside `<div class="container-lg px-3 my-5 markdown-body">`.
  Every page-local selector that must beat the theme is scoped under
  `.markdown-body`, and the theme's first generated `h1` is hidden
  (`.markdown-body > h1:first-child { display: none; }`).
- Data: the Roll iterates `site.data.arms`; the Records page iterates a
  fixed slug list over `site.data.records[<slug>]`, with downloadable
  copies under `records/<slug>.arm.json`.

## Colours (as coded in `index.md` / `records.md` — identical `body` rule on both)

| Role | Value | Use |
|---|---|---|
| Record paper | `#f7f1e1` | `body` background |
| Body ink | `#33241a` | `body` text, site-nav links |
| Accent gold-brown | `#8a6d2f` | Rules, labels, filter buttons, Records links |
| Accent red | `#9e1b1b` | Registrum line, site-nav top border / hover / current |
| Muted | `#7a6a55` | Spanish subtitle, Records subtitle and status lines |
| Hover tile | `#f3ecd9` | Filter / toggle button hover |
| Credit grey | `#666` | Image credits (Roll) |
| Records divider | `#c9ba98` | Record entry and foot top borders (Records) |

The body tokens now match the Record tokens of record: ink `#33241a`,
muted `#7a6a55`, border `#c9ba98`. The earlier drift (ink `#1a1a1a`,
muted `#6b6252`, divider `#d8d2c2`) was brought onto the Record values
on 2027-01-01 on Robert's ruling. One deviation stands: neither accent
(`#8a6d2f`, `#9e1b1b`) is a livery colour — the livery pair `#86160E` /
`#BC8A4A` appears on these pages only inside the kit ribbon and footer.

## Fonts

- **Tobacco Serif** — `"Tobacco Serif", Georgia, serif` for `body` and,
  via a `.markdown-body` rule, for every heading the theme generates.
  Served by the kit's `@font-face` (see Kit status); the pages declare
  no `@font-face` of their own. (OTF files sit unused under
  `assets/fonts/` in this repo; no page code references them.)
- Body size 20px, line-height 1.5.

## Load-bearing layout rules (as coded)

- `body`: max-width 44em, margin 2em auto, padding 0 1em — the measure
  the Jekyll wrapper then centres inside `.markdown-body`.
- Ribbon placeholder is positioned out of flow:
  `<div data-estate-ribbon style="position:absolute;top:0;left:0;right:0;z-index:10">`.
- Site nav (`.markdown-body .site-nav`): centred small-caps over a 3px
  `#9e1b1b` top border; the current stop takes the red and a 2px red
  bottom border. Stops: The Roll · The Records · Armorial Record Format.
- Roll masthead: centred; name at 2em, weight 600, letter-spacing .12em,
  uppercase; Spanish line letter-spacing .32em in the muted; Registrum
  line italic, 1.18em, in the accent red. Rules are 2px `#8a6d2f`.
- Roll entries: image centred, max-height 340px; labels
  (`.label`) small-caps, letter-spacing .06em, accent gold-brown, weight
  600; credits .85em centred grey. Category filters and the
  depiction/device image toggle are pill buttons (2em radius, 1px
  accent border; active state accent ground, white text).
- Records entries: top border 1px divider colour; the field list is a
  definition grid, `grid-template-columns: 6.5em 1fr`, with
  `.markdown-body`-scoped `dt`/`dd` resets (margin 0, padding 0,
  `dt` not italic) that outrank the theme's own `dl` rules; `dt` in
  small-caps accent gold-brown.

## Kit status

Conformant, verified in the source and in the live HTML of both pages,
2027-01-01:

- Both pages link the kit by absolute URL —
  `https://robertmcatee.net/assets/estate/estate.css` and
  `estate.js` (defer) — and opt in with `<div data-estate-ribbon …>`
  and `<div data-estate-footer>` placeholders. The grouped footer and
  the ribbon are the kit's, injected by `estate.js`.
- No local `@font-face`, no local `.mc`, no local ribbon markup or CSS,
  no local footer map on either page.
- The only kit-adjacent local CSS is the allowed two-line theme-compat
  shim, identical on both pages, values identical to the kit's:
  `.markdown-body .estate-footer-title { margin: 0 0 5px; }` and
  `.markdown-body .estate-colophon { margin: 16px 0 4px; }` — it counters
  the Jekyll theme's paragraph margins and is not a copy of a shared block.

## Dark mode — the night scheme

The canon night scheme (Style of Record, "The night scheme," ruled
2027-01-02) is applied: each page's inline `<style>` ends with a
`@media (prefers-color-scheme: dark)` block mapping its tokens by
role — body ink `#f7f1e1` on ground `#171009`, muted `#b39b72`,
rules `#8a7a58`, tile `#241a12` (the filter-button hover ground).
No toggle, no JavaScript; light rendering is unchanged, and there
is still no `color-scheme` meta. The grouped footer takes the
kit's own night block in estate.css.

The Roll's two accents stand outside the scheme, unruled and
untouched: `#8a6d2f` (rule, labels, filter buttons, and — on the
Records page — every link) and `#9e1b1b` (the registrum line, the
site-nav rule, current and hover states). Measured on the night
ground `#171009` on 2027-01-02: `#8a6d2f` is 3.87:1 and `#9e1b1b`
is 2.36:1 — the red fails text legibility at night, the gold-brown
passes for large and bold text only. Both await Robert's ruling;
neither was improvised here. The `.credit` grey `#666` is not an
accent: it takes the muted role at night (`#b39b72`).

---

Design changes are made in this file first, then in code.
