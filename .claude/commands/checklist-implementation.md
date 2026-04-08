# Implementation Checklist

Compare the current codebase against the full PRD and generate a prioritized remaining-work checklist.

## Instructions

1. Read `website-prd.md` — every section, every requirement
2. Read `CLAUDE.md` for current architecture
3. Scan all files:
   - `templates/*.json` — all page templates
   - `sections/drvn-*.liquid` — all custom sections
   - `assets/drvn-custom.css` — all custom styles
   - `config/settings_data.json` — theme settings
   - `layout/theme.liquid` — root layout
4. Cross-reference every PRD requirement against what actually exists in the code

## Output Format

### Section-by-Section Status

For each PRD section:

```
## [PRD Section Name]

✅ DONE: [requirement] — implemented in [file:line]
⚠️ PARTIAL: [requirement] — [what's missing]
❌ MISSING: [requirement] — needs [files to create/modify]
```

### Priority Matrix

| Priority | Task | Files | Impact | Effort |
|----------|------|-------|--------|--------|
| P0 (Critical) | ... | ... | High | ... |
| P1 (Important) | ... | ... | Medium | ... |
| P2 (Nice-to-have) | ... | ... | Low | ... |

### Priority Definitions
- **P0 (Critical):** Store can't launch without this — broken functionality, missing core pages, no buy button
- **P1 (Important):** Significantly impacts conversions — missing trust signals, no mobile optimization, weak copy
- **P2 (Nice-to-have):** Polish items — animation tweaks, additional pages, advanced features

### Summary Stats
- Total requirements: X
- Completed: X (X%)
- Partial: X (X%)
- Missing: X (X%)
- Estimated remaining tasks: X

### Recommended Build Order
Numbered list of what to implement next, in order of highest conversion impact per effort.
