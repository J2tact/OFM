# Weekly Conversion Report

Generate a weekly CRO progress report for the DRVN store.

## Instructions

1. Read `CLAUDE.md` for current architecture and design tokens
2. Read `website-prd.md` for success criteria and conversion targets
3. Run `git log --oneline --since="7 days ago"` to see recent changes
4. Scan all `templates/*.json` and `sections/drvn-*.liquid` for current state
5. Read `assets/drvn-custom.css` for style completeness

## Report Structure

### 1. Changes This Week
List all commits and file changes from the past 7 days. Group by category:
- **New sections added**
- **Bugs fixed**
- **Design improvements**
- **Copy updates**
- **Configuration changes**

### 2. PRD Completion Status
Cross-reference `website-prd.md` sections against what exists:

| PRD Section | Status | Notes |
|------------|--------|-------|
| Homepage (§X) | ✅/⚠️/❌ | details |
| Product Page (§X) | ✅/⚠️/❌ | details |
| Trust Signals (§X) | ✅/⚠️/❌ | details |
| ... | ... | ... |

### 3. Conversion Targets Check

| Metric | Target | Current Evidence | Status |
|--------|--------|-----------------|--------|
| Mobile CTA sticky | Implemented | Yes/No | ✅/❌ |
| Trust badges near ATC | Implemented | Yes/No | ✅/❌ |
| Star rating above fold | Implemented | Yes/No | ✅/❌ |
| FAQ section | Implemented | Yes/No | ✅/❌ |
| Reviews section | Implemented | Yes/No | ✅/❌ |

### 4. Top 3 Priorities for Next Week
Ranked by expected conversion impact. Include:
- What to do
- Which files to modify
- Expected lift

### 5. Blockers
Any issues preventing progress (missing assets, access problems, broken dependencies).
