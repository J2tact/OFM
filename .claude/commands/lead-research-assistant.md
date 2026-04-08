---
name: lead-research-assistant
description: Identifies high-quality leads for your product or service by analyzing your business, searching for target companies, and providing actionable contact strategies. Perfect for wholesale, influencer outreach, and B2B partnerships.
source: https://github.com/ComposioHQ/awesome-claude-skills/tree/master/lead-research-assistant
vetted: true
verdict: INSTALL - No API keys required, uses web research only, no external data transmission
---

# Lead Research Assistant

This skill helps you identify and qualify potential leads for your business — whether that's wholesale buyers, influencer partners, retail stockists, or brand collaborations.

## When to Use This Skill

- Finding beauty influencers to partner with for DRVN
- Identifying spas, salons, or beauty retailers to stock The Buffer Brush
- Building a wholesale outreach list
- Finding brand collaboration opportunities
- Identifying distributors in new markets

## What This Skill Does

1. **Understands Your Business**: Analyzes your product and target market
2. **Identifies Targets**: Finds companies/creators matching your ideal profile
3. **Prioritizes Leads**: Scores each lead 1-10 by fit and likelihood
4. **Contact Strategy**: Suggests personalized outreach for each target
5. **Enriches Data**: Finds decision-maker info and conversation starters

## How to Use

### Influencer Research
```
I sell The Buffer Brush — a premium rose-gold beauty tool for blending foundation
and setting powder. Find me 20 beauty/makeup influencers on Instagram/TikTok 
with 50k-500k followers who focus on base makeup and skin prep. 
Prioritize those who review tools, not just products.
```

### Wholesale/Retail Outreach
```
Find 15 luxury beauty boutiques, spas, or upscale salons in [City/State] 
that carry premium makeup tools. I want to pitch The Buffer Brush for 
wholesale stocking. Include buyer/owner contact info where available.
```

### Brand Collaboration
```
Identify 10 complementary beauty brands (skincare, primer, foundation) 
that target the same premium female consumer as DRVN. 
We're looking for collab/bundle partnership opportunities.
```

## Output Format

For each lead:

```markdown
## Lead: [Name/Brand]

**Platform/Website**: [URL]
**Priority Score**: [X/10]
**Audience/Size**: [followers or location details]

**Why They're a Good Fit**:
- [Specific reason 1]
- [Specific reason 2]

**Contact Strategy**:
[Personalized outreach approach — what angle to use, what to reference]

**Value Proposition for Them**:
[Why The Buffer Brush benefits their audience/business]

**Conversation Starters**:
- [Specific point 1 — reference their content or business]
- [Specific point 2]
```

## Tips for Best Results

- Be specific about your ICP (ideal customer profile)
- Mention DRVN's price point and aesthetic to get accurate matches
- Specify follower range for influencers
- Ask for deeper research on your top 3-5 priorities
- Request CRM-ready CSV format if you want to import to a tool
