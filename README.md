# Handoff: WHEREFORE Blog Post

## Overview
A long-form editorial blog post titled **"The AI Tutor That Refuses to Answer — Notes on WHEREFORE."** It tells the story of a critical-thinking tutor product (Quill / WHEREFORE) through five inline screenshots, a pull quote, a three-pillar grid, a transcript snippet, and marginalia.

The piece is meant to read like a thoughtful designer-y essay (think *The Verge* long-form crossed with a Risograph zine): warm paper background, dot grid, taped-down screenshots with playful tilt, hand-drawn marginalia, and stamp-like JetBrains Mono micro-labels.

## About the Design Files
The files in this bundle are **design references created in HTML** — a prototype showing intended look, type, color, and layout. They are not production code to ship directly.

Your task is to **recreate this blog post in the target codebase's existing environment** (Next.js MDX, Astro, Hugo, WordPress, a CMS template, whatever the engineering team is on) using its established patterns and component library. If no environment exists yet, pick whatever framework best suits a content-driven editorial site (Astro and Next.js are both solid choices) and implement there.

If your CMS already has a "long-form article" template, the lift here is mostly tokens + a handful of custom block types (pull quote, taped figure, transcript, pillar grid). Don't recreate it as a one-off HTML page in `/public` unless that genuinely matches the rest of the site.

## Fidelity
**High-fidelity (hifi).** Final colors, type ramps, spacing, shadow offsets, rotation values, and content are all locked. Recreate pixel-perfectly using the codebase's existing component primitives — typography from the design system, a real `<Image>` component for screenshots, etc.

## Page anatomy (top to bottom)

| Block | Purpose |
|---|---|
| **Masthead** | Brand wordmark + meta (issue / date / read time) — full-width, separated by a 2.5px ink rule |
| **Title block** | Red mono kicker → display headline (with one red emphasized word) → italic dek → byline rule |
| **Lede paragraph** | Drop cap (Bricolage Grotesque 800, red, 76px) on the first letter |
| **Body sections** | `<h2>` with a small red mono "01 / 02 / 03 …" eyebrow, followed by 2–4 body paragraphs |
| **Pull quote** | Dark ink card, slightly rotated, with a yellow drop-shadow offset 6px / 6px |
| **Taped figures** (×5) | Paper-colored cards with a 2.5px ink border, 6–8px ink drop shadow, alternating ±0.5° tilt; full-width screenshots inside an inner frame |
| **Transcript** | Two-column "who / what" grid; Quill's lines in italic Newsreader on white, user lines in Instrument Sans on the sage background |
| **Three pillars** | Three paper cards in a `1fr 1fr 1fr` grid, each with a large red Bricolage numeral, title, and supporting sentence |
| **Marginalia** | Inline `<span class="marg">` runs of Caveat handwriting, rotated −3°, mid-paragraph |
| **Endmark** | Small dark square at the end of the final paragraph |
| **Tag chips** | Pill-shaped paper chips with ink border, all-caps JetBrains Mono |
| **Footer** | Ink-ruled top border, mono meta row (issue / next piece / copyright) |

## Design tokens

```
/* Palette */
--bg:        #C8D5A4;   /* sage page background */
--paper:     #FBF4DD;   /* warm cream card / chip surface */
--ink:       #1A1626;   /* near-black for type and borders */
--ink-soft:  #4A3F5C;   /* muted ink for meta, captions, dek */
--primary:   #E63946;   /* signal red — kickers, drop cap, accents */
--secondary: #2EC4B6;   /* teal (reserved) */
--accent:    #FFB703;   /* yellow — pull-quote shadow */
--violet:    #7B61FF;   /* violet (reserved) */
--ok:        #06A77D;   /* success green (reserved) */
--shadow:    #1A1626;   /* hard ink shadow */

/* Page texture */
background-image: radial-gradient(circle at 1px 1px, rgba(26,22,38,0.10) 1px, transparent 0);
background-size: 22px 22px;

/* Layout */
max-width: 720px;                                  /* article column */
padding:   56px clamp(20px, 4vw, 40px) 96px;       /* page padding */
figure margin: 32–40px -20…-28px;                  /* figures bleed past column */

/* Shadows */
figure / shot:   6–8px 6–8px 0 var(--shadow)       /* hard offset, no blur */
pull quote:      6px 6px 0 var(--accent)
pillar card:     4px 4px 0 var(--shadow)
```

## Typography

| Role | Family | Weight | Size | Notes |
|---|---|---|---|---|
| Display / `h1` | Bricolage Grotesque | 800, `opsz` 96 | `clamp(44px, 6vw, 72px)` | letter-spacing −0.04em, line-height 0.96 |
| Section `h2` | Bricolage Grotesque | 800 | 34px | red mono eyebrow above |
| Sub `h3` / pillar h4 | Bricolage Grotesque | 800 | 18–22px | |
| Body | Newsreader (serif) | 400 | 19px / 1.6 | `text-wrap: pretty` |
| Dek / pull quote attribution | Newsreader italic | 400 | 22px | dek color `--ink-soft` |
| Pull quote | Bricolage Grotesque | 700 | `clamp(24px, 3.4vw, 34px)` | on dark ink card |
| Captions / UI body | Instrument Sans | 400, italic for caption | 14–16px | |
| Meta / labels / kicker / tags | JetBrains Mono | 400–700 | 10.5–14px | UPPERCASE, letter-spacing 1.2–2px |
| Marginalia / scribbles | Caveat | 700 | 22px | rotated −3° to −4° |

All five families load from Google Fonts in one `<link>` request — keep that consolidated.

## Block-level CSS recipes

**Pull quote** — Dark card that lifts off the page:
- background `--ink`, color `--paper`, `border-radius: 4px`
- `transform: rotate(-0.3deg)`
- `box-shadow: 6px 6px 0 var(--accent)`
- attribution: `--accent` (yellow), JetBrains Mono 11px / 1.4 letter-spacing

**Taped figure (`.shot`)** — Bleeds past the column:
- margin `40px -28px` (negative horizontal pulls it outside the 720px column)
- `border: 2.5px solid var(--ink); border-radius: 14px; box-shadow: 8px 8px 0 var(--ink)`
- alternate `.tilt-l { transform: rotate(-0.5deg) }` and `.tilt-r { rotate(0.45deg) }`
- inner `.frame`: 2px ink border, 8px radius, holds the image
- label row: `FIG. 0X` (red mono 700) + descriptor, on the right a meta tag
- caption: dashed top border, italic Instrument Sans 14px, **bolded keywords** inside

**Pillar card** — One of three side-by-side:
- paper bg, 2.5px ink border, 10px radius, 4×4 hard shadow
- big red numeral (Bricolage 800, 40px) → bold title → muted supporting sentence
- collapse to single column under 640px

**Transcript** — Two-column dialogue:
- grid `90px 1fr`, gap 14px
- `.who` (right-aligned mono label, red when Quill speaks)
- `.what` rounded pill, 3px ink left-border accent; Quill's pill is white + italic serif with red border accent

## Interactions & Behavior
This page is **mostly static editorial.** No state, no JS required.

- Links: red, underlined, `text-underline-offset: 3px`
- Images: lazy-loaded if your platform supports it; serve `.webp` with the existing `<Image>` component
- Responsive: figures collapse from `-28px` bleed to `-20px` under ~720px; pillar grid stacks at 640px; transcript stays a 2-col grid
- Print: `@media print` already strips shadows and removes the column cap — keep equivalent behavior

## Assets (screenshots)

All screenshots live in `design/screenshots/`. They're labelled by figure number and content:

| File | Alt text (use verbatim) |
|---|---|
| `blog-01-questmap.png` | WHEREFORE quest map: Quill mascot, XP / streak / badges, and a pinned note from Prof. Chen. |
| `blog-02-scene.png` | Phase 1 of the Heckler's Veto challenge: a case file stamped HECKLER'S VETO with four bullet-point facts and the core question. |
| `blog-06b-bank.png` | Phase 4 reasoning-chain premise bank: three premises legible, three blurred under a frosted overlay labelled "tap to peek (−1 Ink)". |
| `blog-07-teacher-editor.png` | Teacher view of the Frame phase: student submission, then a feedback editor with PRAISE / FLAG FOR REVIEW / PLEASE REVISE tag pills and three quick-start chips. |
| `blog-08-tweaks.png` | Tweaks panel exposing Quill's persona (Strict / Friendly / Sassy), scaffolding intensity, hint reveal delay slider, read-aloud toggle, and reset. |

These are **screenshots of the WHEREFORE product prototype** — keep them as raster images. Do not try to re-render them as live components in the blog.

## Content / copy
The full text of the article (headline, kicker, dek, byline, every paragraph, every caption, every pillar, the pull quote, the transcript, the tag chips, the footer meta) lives in `design/Blog Post.html` between the obvious semantic blocks. Copy lifted verbatim from there is the source of truth; do not rewrite or paraphrase.

## Files in this bundle

```
design_handoff_blog_post/
├── README.md                          ← this file
└── design/
    ├── Blog Post.html                 ← the design reference
    └── screenshots/                   ← the five inline figure images
        ├── blog-01-questmap.png
        ├── blog-02-scene.png
        ├── blog-06b-bank.png
        ├── blog-07-teacher-editor.png
        └── blog-08-tweaks.png
```

## Hosting note
If the target is a static blog (Astro, Next.js with MDX, Eleventy, Jekyll, etc.), this post should slot in as a single MDX/Markdown entry with a handful of custom components (`<PullQuote>`, `<Figure>`, `<Transcript>`, `<Pillars>`). Don't ship the raw HTML file — port it into whatever templating layer the rest of the blog uses, so navigation, SEO, RSS, and analytics work consistently.
