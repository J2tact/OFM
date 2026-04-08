---
name: changelog-generator
description: Automatically creates user-facing changelogs from git commits. Transforms technical developer commits into clear, customer-friendly store update notes.
source: https://github.com/ComposioHQ/awesome-claude-skills/tree/master/changelog-generator
vetted: true
verdict: INSTALL - No API keys required, reads local git history only, fully safe
---

# Changelog Generator

Transforms your git commit history into polished, human-readable store update notes. Useful for tracking what changed between store versions, sharing updates with a team, or logging improvements over time.

## When to Use This Skill

- After a sprint of Shopify theme changes — summarize what was updated
- Creating a version log of all store improvements
- Communicating store updates to a VA or team member
- Documenting changes before pushing to live theme

## What This Skill Does

1. **Scans Git History**: Reads commits from a time period or between versions
2. **Categorizes Changes**: Groups into sections (features, improvements, fixes, design)
3. **Translates Technical → Clear**: Converts commit messages into plain English
4. **Formats Professionally**: Clean, structured update notes

## How to Use

### This Week's Store Updates
```
Create a changelog for all commits from the past 7 days.
Context: This is a Shopify theme repo for DRVN beauty store.
Translate commit messages into customer/team-friendly language.
```

### Between Versions
```
Generate a store update log for all commits since v1.0 (or since [date]).
Organize by: New sections added, Bug fixes, Design improvements, Copy updates.
```

### Before Going Live
```
I'm about to push theme changes to the live store.
Summarize what changed in the last [X] commits in plain English,
so I can review everything before publishing.
```

## Example Output

```markdown
# DRVN Store Updates — Week of April 7, 2026

## ✨ New Features
- **Sticky Add-to-Cart Bar**: Mobile users now see a persistent 
  buy button as they scroll through the product page
- **Trust Badge Strip**: Added shipping guarantee, money-back, 
  and cruelty-free badges near the checkout button

## 🎨 Design Improvements  
- Updated hero section to rose gold color scheme
- Fixed button hover colors to match brand palette
- Improved mobile font sizing on product title

## 🐛 Fixes
- Fixed broken "Shop Now" button link on homepage
- Resolved missing cart icon on mobile header
- Corrected announcement bar empty link warnings

## ⚙️ Configuration
- Added 5 new CRO slash commands for store optimization
- Updated token optimization settings
```

## Tips

- Run from the root of your git repository
- Specify date ranges for focused changelogs
- Useful before team meetings or client reviews
- Save output to CHANGELOG.md for permanent record
