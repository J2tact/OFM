# Design Mockup Generator

Generate a Shopify-compatible Liquid section with DRVN design tokens. Specify the component type as an argument.

## Usage
```
/mockup-design [component name — e.g., "upsell popup", "hero banner", "comparison table"]
```

## Instructions

1. Read `CLAUDE.md` for design tokens, typography, and architecture
2. Read `website-prd.md` for brand guidelines and content hierarchy
3. Read `assets/drvn-custom.css` for existing token definitions and patterns
4. Generate a complete, production-ready Shopify section for: $ARGUMENTS

## Output Requirements

### Liquid Section File (`sections/drvn-[name].liquid`)
- Valid Shopify Liquid syntax
- Complete `{% schema %}` block with all settings editable in theme editor
- Proper `{% stylesheet %}` or reference to `drvn-custom.css`
- Mobile-first responsive design (390px → 749px → 1440px)
- Uses DRVN CSS variables: `var(--drvn-rose-gold)`, `var(--drvn-cream)`, etc.
- Uses font variables: `var(--font-heading-family)`, `var(--font-body-family)`
- Section naming: `"name": "DRVN [Component Name]"`
- Prefix class names with `drvn-` to avoid Dawn conflicts

### Schema Must Include
- All text content as settings (editable in theme editor)
- Color scheme selector
- Padding top/bottom controls
- Block support where repeatable content exists (e.g., features, steps, testimonials)

### CSS Rules
- Add all new styles to `assets/drvn-custom.css` (never inline large blocks)
- Mobile breakpoint: `@media (max-width: 749px)`
- Desktop breakpoint: `@media (min-width: 750px)`
- Use spacing system: 8px base grid (8, 16, 24, 32, 48, 64)
- Minimum touch targets: 44px on mobile

### Template Integration
- Show the JSON snippet to add the section to the appropriate `templates/*.json`
- Include the section in the correct position within the page order

## If No Component Specified
If $ARGUMENTS is empty, list available mockup types:
- Hero banner (full-width with CTA)
- Feature grid (icons + text)
- Comparison table (us vs them)
- Upsell popup (post-add-to-cart)
- Cart drawer upsell
- Volume discount tiers
- Free shipping progress bar
- Before/after slider
- Video testimonial section
- Instagram feed
- Announcement bar (rotating)
- Exit-intent popup
