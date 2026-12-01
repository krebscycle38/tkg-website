# The Krebs Group — Design System (v1, Dec 2026)

Binding for every TKG surface: thekrebsgroup.com, decks, newsletters, op-ed docs, TV graphics, apparel.
Other projects (TKG Ops, Pour Decisions, Waymark) do NOT inherit this. Each gets its own.

## 1. Principle

Plain talk, hard problems. The look should read as **engineered, institutional and direct**, not as a boutique, a wealth manager or a lifestyle brand.
The five-stripe mark is the only asset TKG owns outright. Every page should use it as structure, not decoration.

## 2. The mark

- Five horizontal bars. Widths step down evenly (100 / 82 / 64 / 46 / 28). The right end of each bar has a bevel, angled down and to the left.
- Bevel = 13% of bar height at hero scale; 2px at 3px bar height (header).
- **Light ground (default):** bars top to bottom `#1B2A4A`, `#8B2A2A`, `#3A5A8C`, `#5E6E87`, `#A3A8AE`.
  (Bar 3 brightened from `#2A3F66`, which was nearly identical to the new navy. Bar 4 darkened from `#7D8CA3`, which merged with bar 5 at favicon size.)
- **Dark ground (reversed):** bars top to bottom `#F4F5F7`, `#D9645A`, `#C7CFDC`, `#9FB3D6`, `#6F82A3`. Every bar clears 3.6:1 on navy.
  Never place the light-ground mark on navy: bar 1 disappears, and red (1.7:1) and blue (1.4:1) nearly do.
- **One-color:** all bars a single color (navy, white or black) for embroidery, stamps and fax-grade output. Embroidery uses the one-color mark with a minimum bar height of 2.5mm.
- **Clear space:** the height of one bar plus one gap on every side.
- **Never:** recolor bars individually, change the step ratio, add a sixth bar, flip, rotate or outline.

## 3. Color

| Token | Hex | Use |
|---|---|---|
| `--navy` | `#1B2A4A` | Primary text, dark sections, primary buttons |
| `--red` | `#8B2A2A` | One accent per view: live dot, hover, key number. Never body text, never on navy (use `--red-on-dark`) |
| `--red-on-dark` | `#D9645A` | Accent on navy (4.0:1) |
| `--blue` | `#3A5A8C` | Secondary data series, links in dense lists |
| `--ink` | `#252D38` | Body copy |
| `--muted` | `#566274` | Metadata, captions, kickers |
| `--ground` | `#EFF1F4` | Page ground (Mineral) |
| `--panel` | `#E1E5EA` | One secondary section at a time (How we work). Never two panels adjacent |
| `--num` | `#6F82A3` | Advisory numerals |
| `--on-dark` | `#C7CFDC` | Secondary text on navy |
| `--rule` | `rgba(27,42,74,.14)` | Hairlines |

- Cream, ivory and warm whites are retired. Pure white and Paper `#F8F9FB` were tested and rejected. The palette is locked (Dec 1, 2026).
- Ratio: roughly 70% paper/stone, 25% navy, under 5% red.
- **Charts** use the bar colors in order (navy, red, blue, slate, grey). Bars only; horizontal where possible, so a chart echoes the mark.

Navy `#1B2A4A` is the single navy for site, docs, decks and newsletter (decided Dec 1, 2026).

## 3a. Tonal geometry (signature device)

Five oversized beveled bars, mark proportions, cropped off the right edge in tones just above navy (`#1F2F50`–`#263A63`) at 65% opacity. Used **only** behind the navy "What we're seeing" and contact sections, and in decks and research covers. It should be discovered, not noticed. Section openers use a single 48×6px taper bar.

## 4. Type

- **Public Sans** (USWDS, the U.S. government's open typeface) for headlines and body. Headlines 800, tracking -0.03 to -0.04em. Desktop scale (frozen): hero 116, POV 96, section 52, advisory titles 44, positioning 40, featured articles 38, bio 22, body and engagements 20, media entries 20. Line height 1.65. Never shrink substantive copy to save space.
- **IBM Plex Mono** for metadata only: dates, outlets, datelines, figures in tables, the Latest line. Set in sentence case, not caps.
- **Docs and decks:** Arial remains the fallback where Public Sans isn't installed (current media-project rule).
- **Retired:** Cormorant Garamond and every other display serif; DM Sans; letter-spaced all-caps eyebrow labels.

## 5. Layout and components

- **Corners:** 0–2px radius everywhere. No pills, no 8px+ rounded cards, no drop shadows.
- **Rules:** a 2px navy rule opens each major section. Hairlines separate items.
- **Section openers:** a short stripe (the top bar of the mark, 48–96px wide) above the section heading replaces the eyebrow label.
- **Numbers:** lead with them. A figure in Plex Mono plus a one-line source beats a paragraph.
- **Photos:** one excellent photograph beats two uneven ones. Commissioned editorial portraits (hero: environmental; founder: direct, restrained background) are pending; until then the founder section is text-only. Never stock, conference-audience shots, flags, monuments or crossed-arm headshots.
- **Motion:** the stripe draw-in and scroll stretch only. Respect `prefers-reduced-motion`. No parallax, no carousels, no globes.
- **Mobile:** headlines wrap naturally; nav stays visible; geometry drops to 40% opacity.

## 6. Banned defaults (common AI-generated-design tells)

Cream/ivory/beige ground · serif-headline-over-sans pairing · letter-spaced uppercase eyebrows above every heading · terracotta, sage or brass accents · Inter / DM Sans / Space Grotesk · rounded cards with soft shadows · gradient blobs, glassmorphism, emoji icons · "trusted by" logo strips · three-column icon grids of services · centered hero with two pill buttons.

## 7. Voice on surfaces

Short declaratives. No "solutions," "empower," "navigate the landscape." Client names never appear. Confidence labels (Confirmed / Reported / Assessed / Claimed) appear wherever a claim is made in analytic content.
