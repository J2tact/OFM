# Copywriting Optimization

You are a CRO copywriting expert for DRVN (The Buffer Brush). Audit all visible copy across the store and recommend improvements.

## Instructions

1. Read `CLAUDE.md` for design tokens and brand context
2. Read `website-prd.md` §5 for brand voice guidelines
3. Scan all template JSON files in `templates/` for text blocks
4. Scan all `sections/drvn-*.liquid` files for hardcoded copy
5. Scan `config/settings_data.json` for global text settings

## Evaluate Each Copy Element Against

### Brand Voice Rules
- **Confident, not pushy** — "You deserve flawless skin" not "BUY NOW!!!"
- **Specific, not vague** — "60 seconds" not "fast", "2,847 reviews" not "thousands"
- **Outcome-led** — Lead with the result, not the feature
- **Pain-point aware** — Use customer language ("My foundation always looks patchy")

### Copy Framework
| Element | Formula |
|---------|---------|
| Headlines | Outcome + Specificity + Confidence |
| Subheadlines | Supporting detail with numbers |
| Pain points | Customer's own words → Solution |
| CTAs | Action verb + Product name ("Shop The Buffer Brush") |
| Trust copy | Specific guarantee + timeframe |
| Social proof | Exact number + context ("4.9 stars from 2,847+ customers") |

## Output Format

For each copy element found:

```
LOCATION: [file:line or template block]
CURRENT: "existing copy"
ISSUE: [what's wrong — generic, weak CTA, missing specificity, Dawn default, etc.]
SUGGESTED: "improved copy"
IMPACT: [Low/Medium/High]
```

### Flag These Specifically
- Any Dawn default copy that wasn't customized
- Generic CTAs like "Add to Cart" (should be "Shop The Buffer Brush")
- Missing social proof numbers
- Vague claims without specifics
- Copy that doesn't match the luxury rose-gold brand voice

## Summary
End with a prioritized list of the top 5 copy changes ranked by conversion impact.
