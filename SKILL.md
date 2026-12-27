---
name: trading-handbook-chapter
description: Generate standardized, modular HTML chapter pages for a GitHub-hosted trading and price action knowledge base. Use whenever the user asks to create a new handbook chapter, turn trading notes, book excerpts, or trade reviews into a styled HTML page, or expand their GitHub trading handbook repository with consistent typography, interactive SVG schematics, diagnostic checklists, and A4 print styling.
---
# Trading Handbook Chapter

Generate self-contained, modular HTML chapter files designed to drop directly into a GitHub Pages trading knowledge base (`chapters/NN-slug.html`) with zero manual merging into the main shell.

## When to Use

- The user provides trading notes, price action concepts, book excerpts, or trade post-mortems and asks to generate a new chapter or handbook page.
- The user asks to follow their trading handbook format or add content to their GitHub trading knowledge base.
- The user wants a printable, visually consistent HTML study guide with interactive SVG diagrams and deliberate practice schedules.

## Visual & Structural Specification

Every generated chapter must preserve the exact Tier 3 Utilitarian editorial design system so all pages feel like one cohesive book:

- **Palette**: Crisp white paper (`#FFFFFF`), cool slate band (`#F1F5F9`), slate ink (`#0F172A` / `#334155`), muted slate (`#475569`), hairline borders (`#CBD5E1`), deep teal primary accent (`#0F766E` / `#0D4F4B`), and crimson warning accent (`#B91C1C` / `#881313`).
- **Typography**: `Plus Jakarta Sans` + `Noto Sans SC` for display/headings, `Noto Sans SC` for body (`16px`, line-height `1.72`), and `IBM Plex Mono` for numeric metrics, ratios, and key parameters (`.mono-val`).
- **Layout Grid**: 12-column CSS grid, answer-first compact hero split (`span-8` title + deck, `span-4` emphasis metric with hairline left border), open 2-column hairline grids (`.layer-grid`), borderless open tables (no zebra stripes), at most one full-bleed tinted band (`.full-band`), a left-bordered pull quote, and a source note section.
- **Zero Border Radius**: Keep cards, callouts, and SVG elements sharp (`border-radius: 0px`) to maintain an editorial print aesthetic.
- **A4 Print Ready**: Include `@media print` rules with `@page { size: A4; margin: 12mm 8mm; }` and `break-inside: avoid` on figures, tables, and cards.

## Required Metadata Block (For Auto-Indexing)

Every chapter file must include a `<meta>` block in `<head>` so the GitHub Action (`build-index.yml`) automatically extracts navigation metadata into `chapters.json`:

```html
<meta name="chapter-id" content="04-slug-name">
<meta name="chapter-num" content="04">
<meta name="chapter-category" content="市场结构">
<meta name="chapter-title" content="章节简短标题">
<meta name="chapter-summary" content="一句话核心摘要，用于首页卡片展示。">
```

Standard categories:

- `市场结构`
- `动能与信号`
- `实战复盘`
- `风控与心法`
