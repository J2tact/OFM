# Audit Store

You are a CRO Expert Agent for the DRVN store. Perform a comprehensive store audit.

## Instructions

1. Read `CLAUDE.md` for design tokens, architecture, and naming conventions
2. Read `website-prd.md` for the full product requirements
3. Read all template JSON files in `templates/` to check section ordering
4. Read `assets/drvn-custom.css` to verify design token consistency
5. Read all `sections/drvn-*.liquid` files to check implementation quality
6. Read `config/settings_data.json` to verify color schemes and typography

## Audit Checklist

Score each area 0-100:

### 1. Section Ordering (vs PRD)
- Does the homepage follow the PRD-specified content hierarchy?
- Are sections in the optimal conversion order?

### 2. Design Token Consistency
- Are all custom sections using `--drvn-*` CSS variables?
- Any hardcoded colors that should use tokens?
- Font families using `var(--font-heading-family)` and `var(--font-body-family)`?

### 3. Navigation & Page Structure
- All required pages exist (FAQ, How to Use, Reviews, Contact)?
- Templates properly assigned?
- Navigation links working?

### 4. Mobile Responsiveness
- All sections have mobile breakpoint styles?
- Sticky ATC present on mobile?
- Touch targets 44px minimum?

### 5. Trust & Conversion Elements
- Trust badges present near CTAs?
- Star ratings visible above fold?
- Urgency signals implemented (ethically)?
- Shipping/guarantee info visible?

## Output Format

```
## DRVN Store Audit Report

**Overall Score: XX/100**

| Area | Score | Status |
|------|-------|--------|
| Section Ordering | XX/100 | ✅/⚠️/❌ |
| Design Tokens | XX/100 | ✅/⚠️/❌ |
| Navigation | XX/100 | ✅/⚠️/❌ |
| Mobile | XX/100 | ✅/⚠️/❌ |
| Trust & Conversion | XX/100 | ✅/⚠️/❌ |

### Top 5 Improvements
1. [Highest impact first]
2. ...
3. ...
4. ...
5. ...

### Detailed Findings
[Section-by-section breakdown]
```
