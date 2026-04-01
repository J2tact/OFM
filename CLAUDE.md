# DRVN — The Buffer Brush
## Claude Code Project Reference

**Full specs in `website-prd.md`. This is the pocket cheat sheet.**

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
