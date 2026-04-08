---
name: pptx
description: "Use this skill any time a .pptx file is involved — creating slide decks, pitch decks, presentations; reading or extracting content from .pptx files; editing existing presentations; working with templates, layouts, speaker notes. Trigger whenever user mentions 'deck', 'slides', 'presentation', or a .pptx filename."
source: https://github.com/anthropics/skills/tree/main/skills/pptx
author: Anthropic (official)
vetted: true
verdict: INSTALL - Official Anthropic skill, no API keys, uses PptxGenJS and markitdown locally
---

# PPTX Skill

## Quick Reference

| Task | Guide |
|------|-------|
| Read/analyze content | `python -m markitdown presentation.pptx` |
| Visual overview | `python scripts/thumbnail.py presentation.pptx` |
| Edit existing | Unpack → edit slides → repack |
| Create from scratch | Use PptxGenJS |

## Reading Content

```bash
# Extract text
python -m markitdown presentation.pptx

# Visual overview of all slides
python scripts/thumbnail.py presentation.pptx

# Raw XML access
python scripts/office/unpack.py presentation.pptx unpacked/
```

## Design Principles

**Don't create boring slides.** Plain bullets on white are forgettable.

### Before You Start

- **Pick a bold, content-informed color palette** — if your colors work for any topic, they're not specific enough
- **One dominant color** (60-70% visual weight) + 1-2 supporting tones + one accent
- **Commit to a visual motif** — pick ONE element (rounded frames, colored icon circles, thick borders) and repeat it every slide
- **Every slide needs a visual element** — image, chart, icon, or shape; text-only slides are unacceptable

### Color Palettes

| Theme | Primary | Secondary | Accent |
|-------|---------|-----------|--------|
| **Luxury Rose** | `B87A5A` (rose gold) | `FDFAF8` (cream) | `1C1410` (charcoal) |
| **Midnight Executive** | `1E2761` (navy) | `CADCFC` (ice blue) | `FFFFFF` (white) |
| **Warm Terracotta** | `B85042` (terracotta) | `E7E8D1` (sand) | `A7BEAE` (sage) |
| **Berry & Cream** | `6D2E46` (berry) | `A26769` (dusty rose) | `ECE2D0` (cream) |
| **Charcoal Minimal** | `36454F` (charcoal) | `F2F2F2` (off-white) | `212121` (black) |
| **Forest & Moss** | `2C5F2D` (forest) | `97BC62` (moss) | `F5F5F5` (cream) |

*Note: First row uses DRVN brand colors.*

### Typography

| Element | Size |
|---------|------|
| Slide title | 36-44pt bold |
| Section header | 20-24pt bold |
| Body text | 14-16pt |
| Captions | 10-12pt muted |

Font pairings: Georgia/Calibri, Cambria/Calibri, Trebuchet MS/Calibri

### Layout Options Per Slide

- Two-column (text left, visual right)
- Icon + text rows (icon in colored circle + bold header + description)
- 2x2 or 2x3 grid blocks
- Half-bleed image (full left/right side) with content overlay
- Large stat callouts (60-72pt number + small label)
- Before/after comparison columns

### Avoid

- Same layout on every slide
- Center-aligned body text (left-align paragraphs)
- Text-only slides
- Low-contrast elements
- Accent lines under titles (AI tell — use whitespace instead)
- Default blue color schemes

## QA (Required)

```bash
# Content check
python -m markitdown output.pptx

# Visual check — convert to images, review every slide
python scripts/thumbnail.py output.pptx
```

**Assume there are problems.** Check for: overlapping elements, text overflow, alignment issues, low contrast, inconsistent spacing.

**Do not declare success until you've completed at least one fix-and-verify cycle.**

## Common Use Cases for DRVN

```
Create a 10-slide investor pitch deck for DRVN.
Product: The Buffer Brush (premium beauty tool).
Include: Problem, Solution, Market Size, Product Demo, 
Business Model, Traction, Team, Financials, Ask.
Use DRVN brand colors: rose gold (#B87A5A), cream (#FDFAF8), charcoal (#1C1410).
```

```
Create a supplier presentation deck to pitch DRVN 
to potential wholesale buyers. 
5 slides: Brand Story, Product Overview, Pricing/MOQ, 
Target Customer, Partnership Benefits.
```

```
Extract all text and data from this competitor pitch deck (competitor.pptx)
and summarize their business model, pricing, and market positioning.
```
