# Mobile-First Review

You are a CRO Expert Agent. Perform a mobile-first audit of the DRVN store (80%+ traffic is mobile).

## Instructions

1. Read `CLAUDE.md` for design tokens and mobile-first hierarchy
2. Read `cro-agent-reference.md` for mobile optimization targets
3. Read `assets/drvn-custom.css` — check all `@media` breakpoints
4. Read all `sections/drvn-*.liquid` files for mobile markup
5. Read `templates/product.json` and `templates/index.json` for section order

## Mobile Audit Checklist (390px viewport — iPhone 12)

### Typography
- [ ] Body text 14px+ minimum
- [ ] Headings 18px+ bold
- [ ] Line height 1.4+ for readability
- [ ] No horizontal text overflow

### Touch Targets
- [ ] All buttons 44px+ height minimum
- [ ] CTA buttons 48-56px height
- [ ] Links have adequate spacing (no accidental taps)
- [ ] Form inputs 44px+ height

### Layout
- [ ] Full-width images (no awkward padding)
- [ ] Single-column layout on mobile
- [ ] No horizontal scrolling
- [ ] Adequate whitespace between sections

### Sticky Elements
- [ ] Sticky ATC bar on product page (bottom of viewport)
- [ ] Sticky ATC only shows on mobile (`max-width: 749px`)
- [ ] Sticky bar doesn't obscure content
- [ ] Sticky bar has clear dismiss/scroll behavior

### Performance
- [ ] Images use responsive srcset
- [ ] No render-blocking scripts
- [ ] Lazy loading on below-fold images
- [ ] CSS animations use `transform`/`opacity` (GPU-accelerated)

### Content Hierarchy (scroll order)
1. Hero image (full width)
2. Product title + price
3. Star rating
4. Pain point copy
5. Trust badges
6. CTA button
7. Description
8. Reviews
9. FAQ

## Output Format

```
## Mobile-First Audit (390px)

**Mobile Score: XX/100**

| Area | Score | Issues |
|------|-------|--------|
| Typography | XX/100 | ... |
| Touch Targets | XX/100 | ... |
| Layout | XX/100 | ... |
| Sticky Elements | XX/100 | ... |
| Performance | XX/100 | ... |
| Content Hierarchy | XX/100 | ... |

### Critical Mobile Issues
- ...

### Quick Fixes
- ...

### CSS Changes Needed
[Provide specific CSS code for fixes]
```
