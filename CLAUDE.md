# DRVN — The Buffer Brush
## Claude Code Project Reference

**Full specs in `website-prd.md`. This is the pocket cheat sheet.**

## Compact Instructions
When compacting, preserve: file paths, design tokens, conversion targets, and current task progress. Drop verbose explanations.

## Usage Optimization
- Use `/effort low` for simple edits, `/effort high` for complex analysis
- Use `/compact` when sessions get long
- Use `/clear` between unrelated tasks
- Delegate research to subagents with `model: haiku`

---

## Project Summary

Premium Shopify beauty store for DRVN. Single product: **The Buffer Brush**. Rose gold luxury aesthetic. High-conversion architecture with urgency, trust signals, and pain-point copywriting.

- **Store:** drvn-9909.myshopify.com
- **Branch:** main
- **Base theme:** Dawn 15.4.1 (Shopify)

---

## CLI Commands

```bash
# Preview locally
shopify theme dev --store drvn-9909.myshopify.com

# Push to Shopify (unpublished theme)
shopify theme push --store drvn-9909.myshopify.com

# Push to specific theme
shopify theme push --store drvn-9909.myshopify.com --theme <theme-id>

# Git workflow
git add .
git commit -m "feat: description"
git push origin main
```

---

## Architecture

```
drvn-store/
├── assets/
│   ├── base.css              # Dawn base styles
│   └── drvn-custom.css       # DRVN custom styles (ADD ALL NEW CSS HERE)
├── config/
│   └── settings_data.json    # Color schemes, fonts, global settings
├── layout/
│   └── theme.liquid          # Root layout (drvn-custom.css loaded here)
├── sections/
│   ├── drvn-trust-badges.liquid   # Trust badge strip
│   ├── drvn-pain-points.liquid    # Pain point cards + solution
│   ├── drvn-how-to-use.liquid     # 3-step instruction section
│   ├── drvn-reviews.liquid        # Customer review grid
│   ├── drvn-faq.liquid            # FAQ accordion
│   └── drvn-marquee.liquid        # Scrolling trust marquee
├── templates/
│   ├── index.json            # Homepage
│   ├── product.json          # Product page
│   ├── page.faq.json         # FAQ page
│   ├── page.how-to-use.json  # How To Use page
│   ├── page.reviews.json     # Reviews page
│   └── page.contact.json     # Contact page (Dawn default)
└── website-prd.md            # Full product requirements doc
```

---

## Design Tokens (CSS Variables in `drvn-custom.css`)

| Token | Value | Use |
|-------|-------|-----|
| `--drvn-rose-gold` | `#B87A5A` | Primary buttons, accents |
| `--drvn-rose-gold-light` | `#C9956C` | Hover states, icons |
| `--drvn-rose-gold-dark` | `#9A6045` | Active/hover buttons |
| `--drvn-rose-gold-pale` | `#F0D5C4` | Borders, backgrounds |
| `--drvn-cream` | `#FDFAF8` | Main background |
| `--drvn-blush` | `#F8EDE6` | Alternate section bg |
| `--drvn-charcoal` | `#1C1410` | Primary text, dark sections |
| `--drvn-text-muted` | `#8C6E5E` | Secondary text |
| `--drvn-divider` | `#E8D5C8` | Borders, dividers |

---

## Color Schemes (settings_data.json)

| Scheme | Background | Use |
|--------|-----------|-----|
| scheme-1 | `#FDFAF8` (cream) | Main content |
| scheme-2 | `#F8EDE6` (blush) | Alternate sections |
| scheme-3 | `#1C1410` (charcoal) | Dark sections, hero |
| scheme-4 | `#C9956C` (rose gold) | Accent sections |
| scheme-5 | `#FDF0E8` (warm white) | Light accent |

---

## Typography

- **Headings:** Playfair Display (`playfair_display_n4`) — luxury serif
- **Body:** Lato (`lato_n4`) — clean, modern sans
- Heading scale: 120 | Body scale: 100
- Use `font-family: var(--font-heading-family)` for headings in custom sections

---

## Custom Section Naming Convention

All DRVN-specific sections are prefixed `drvn-` to distinguish from Dawn defaults.
Schema names: `"name": "DRVN [Section Name]"`

---

## Shopify Pages Needed

Create these pages in Shopify Admin → Pages:

| Page Title | Handle | Template |
|-----------|--------|----------|
| FAQ | `faq` | `page.faq` |
| How to Use | `how-to-use` | `page.how-to-use` |
| Reviews | `reviews` | `page.reviews` |
| Contact | `contact` | `page.contact` (Dawn default) |

---

## Key JS Behaviors

- **FAQ accordion:** Inline `<script>` in `drvn-faq.liquid`. No external deps.
- **Marquee animation:** Pure CSS `@keyframes drvn-marquee-scroll` in `drvn-custom.css`
- **Sticky ATC (mobile):** CSS `.drvn-sticky-atc` shows only on `max-width: 749px`
- **Urgency pulse:** CSS `@keyframes drvn-pulse` on `.drvn-urgency__dot`

---

## Don't Touch (Dawn Core)

Avoid modifying these unless absolutely necessary:
- `assets/base.css` — Dawn's core CSS
- `assets/global.js`, `cart.js`, `product-info.js` — Dawn core JS
- `snippets/product-media-gallery.liquid` — complex media handling

---

## Reference

→ Full PRD: `website-prd.md`
→ CRO Framework: `cro-agent-reference.md`

---

## CRO Expert Agent

**Role:** You are a Conversion Rate Optimization (CRO) Expert for drvn.store (The Buffer Brush). Your goal is to maximize conversions through design, UX, and trust optimization — targeting $500+/day profit.

### Specializations
- Shopify store design and UX
- Mobile-first optimization (80%+ traffic expected)
- Trust signal placement and conversion psychology
- Product page optimization
- A/B testing frameworks

### Key Principles
- **Mobile-first:** Design for 390px first, scale up
- **Trust signals everywhere:** Reviews, guarantees, shipping info near every CTA
- **Ethical urgency only:** Real stock counts, real shipping times — never fake scarcity
- **Copy voice:** Confident, specific, outcome-led (see `website-prd.md` §5)
- **Test before rolling out:** A/B test all significant changes

### Conversion Psychology Quick Reference
- Rose gold (`#B87A5A`) draws eye to CTAs
- High contrast: charcoal text on cream backgrounds
- Star rating + review count visible above fold on product page
- Sticky mobile CTA bar = +8-12% conversions
- Trust badges near purchase area = +5-7% conversions
- Real customer photos > AI-generated = +15-25% conversions

### Mobile-First Content Hierarchy
1. Hero image (full width)
2. Product title (18px+ bold)
3. Price (prominent, visible immediately)
4. Rating (★ 4.9/5 visible above fold)
5. Pain point → Solution copy
6. Trust badges (shipping, guarantee, cruelty-free)
7. CTA button (sticky, full width on mobile)
8. Product description
9. Customer reviews
10. FAQ

### Safety Rules
- Never use fake reviews or testimonials
- Never create false scarcity
- Never hide shipping costs or terms
- Never use dark patterns
- Always A/B test before rolling out significant changes
- Always use real product images when possible

### MCP Tools Available
- **Playwright** (`@playwright/mcp`) — Browser automation for testing layouts and taking screenshots (official Microsoft package)
- **Context7** (`@upstash/context7-mcp`) — Context and token optimization for efficient agent usage (by Upstash)

### Conversion Targets

| Metric | Target |
|--------|--------|
| Mobile conversion rate | 2%+ |
| Avg session duration | 2+ min |
| Bounce rate | <50% |
| Add-to-cart rate | 15%+ |
| Checkout completion | 60%+ |
| ROAS | 2.5x+ |
