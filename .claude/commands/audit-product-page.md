# Audit Product Page

You are a CRO Expert Agent. Perform a detailed conversion audit of the DRVN product page.

## Instructions

1. Read `CLAUDE.md` for design tokens and conversion psychology reference
2. Read `website-prd.md` sections on product page requirements
3. Read `templates/product.json` to check section composition
4. Read all referenced sections in the product template
5. Read `assets/drvn-custom.css` for product-specific styles

## Conversion Elements to Check

Score each 1-5 (5 = excellent):

### Above the Fold
- [ ] Product images (quality, arrangement, zoom)
- [ ] Product title (clear, benefit-oriented)
- [ ] Price display (prominent, visible immediately)
- [ ] Star rating + review count (visible without scroll)
- [ ] Variant selector (if applicable)

### CTA Area
- [ ] Add to Cart button (size, color, contrast)
- [ ] CTA copy (action-oriented vs generic)
- [ ] Trust badges near ATC (shipping, guarantee)
- [ ] Urgency signals (stock counter, shipping deadline)

### Below the Fold
- [ ] Pain point → Solution copy
- [ ] How to Use section
- [ ] Customer reviews/testimonials
- [ ] FAQ section
- [ ] Cross-sell or upsell

### Trust Strip
- [ ] Free shipping badge
- [ ] Money-back guarantee
- [ ] Cruelty-free certification
- [ ] Secure checkout
- [ ] Real customer count

### Sticky Elements
- [ ] Sticky ATC on mobile
- [ ] Sticky product info on scroll

### Copy Voice
- [ ] Confident and specific (not generic)
- [ ] Outcome-led ("flawless finish" not "good brush")
- [ ] Pain points in customer language
- [ ] No Dawn default placeholder copy remaining

## Output Format

```
## Product Page Conversion Audit

**Overall Score: XX/50**

| Element | Score (1-5) | Notes |
|---------|-------------|-------|
| Product Images | X | ... |
| Title & Price | X | ... |
| Star Rating | X | ... |
| CTA Button | X | ... |
| Trust Badges | X | ... |
| Urgency Signals | X | ... |
| Copy Voice | X | ... |
| Mobile Experience | X | ... |
| Sticky Elements | X | ... |
| Social Proof | X | ... |

### Critical Issues (fix immediately)
- ...

### Quick Wins (high impact, low effort)
- ...

### Recommended A/B Tests
- ...
```
