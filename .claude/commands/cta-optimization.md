# CTA Optimization

You are a CRO Expert Agent. Audit and optimize all CTA buttons across the DRVN store for maximum click-through.

## Instructions

1. Read `CLAUDE.md` for design tokens (especially `--drvn-rose-gold` CTA color)
2. Read `cro-agent-reference.md` for CTA best practices
3. Read `assets/drvn-custom.css` — find all `.drvn-*` button styles
4. Read `sections/drvn-*.liquid` — find all CTA buttons and their copy
5. Read `templates/product.json` for product page CTA placement

## CTA Audit Checklist

### Button Design
- [ ] Primary CTA uses rose gold (`#B87A5A`) background
- [ ] Text is white/cream with high contrast ratio (4.5:1+)
- [ ] Button height: 48-56px on mobile, 44-52px on desktop
- [ ] Full width on mobile (`width: 100%`)
- [ ] Border radius consistent (use design token)
- [ ] Hover state uses `--drvn-rose-gold-dark` (`#9A6045`)

### Button Copy
- [ ] Action-oriented verbs ("Shop", "Get", "Try")
- [ ] Specific to product ("Shop The Buffer Brush" not "Buy Now")
- [ ] No generic "Submit" or "Click Here"
- [ ] Urgency where appropriate ("Shop Now — Free Shipping")

### Button Placement
- [ ] Primary CTA visible above fold on product page
- [ ] CTA follows pain-point → solution copy (not before)
- [ ] Trust badges immediately near CTA
- [ ] No competing CTAs that dilute focus
- [ ] Sticky CTA on mobile product page

### CTA Hierarchy
- [ ] One primary CTA per viewport (rose gold, large)
- [ ] Secondary CTAs use outline/ghost style
- [ ] Tertiary CTAs use text links
- [ ] Clear visual hierarchy between CTA levels

## A/B Test Suggestions

| Test | Variation A | Variation B | Expected Lift |
|------|------------|------------|--------------|
| CTA Copy | "Add to Cart" | "Shop The Buffer Brush" | +3-5% |
| CTA Color | Rose gold | Charcoal | +2-4% |
| Sticky CTA | With price | Without price | +3-5% |

## Output Format

```
## CTA Optimization Report

**CTA Score: XX/100**

### All CTAs Found
| Location | Current Copy | Style | Score |
|----------|-------------|-------|-------|
| Product page | ... | ... | X/10 |
| Homepage hero | ... | ... | X/10 |
| ... | ... | ... | X/10 |

### Issues
- ...

### Recommended Changes
1. [Highest impact first with code]
2. ...

### CSS/Liquid Code for Fixes
[Provide implementation code]
```
