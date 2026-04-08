---
name: twitter-algorithm-optimizer
description: Analyze and optimize tweets for maximum reach using Twitter's open-source algorithm. Rewrites tweets to improve engagement based on Real-graph, SimClusters, TwHIN, and Tweepcred ranking signals.
source: https://github.com/ComposioHQ/awesome-claude-skills/tree/master/twitter-algorithm-optimizer
license: AGPL-3.0 (references Twitter's open-source algorithm)
vetted: true
verdict: INSTALL - No API keys required, prompt-only skill, no external connections
---

# Twitter/X Algorithm Optimizer

Optimize tweets for maximum reach using insights from Twitter's open-source algorithm. Rewrites your drafts to trigger the right engagement signals.

## When to Use This Skill

- Optimizing DRVN brand tweets before posting
- Rewriting underperforming content
- Planning a Twitter/X content strategy for product launches
- Building authority in the beauty/e-commerce space on X

## Twitter's Core Algorithm Systems

**Real-graph**: Predicts if YOUR followers will engage → determines reach
**SimClusters**: Community detection → are you speaking to a tight niche?
**TwHIN**: Content-user fit → does this match your established identity?
**Tweepcred**: Your reputation score → consistency builds credibility

## Engagement Signal Hierarchy

**Strongest signals** (triggers wide distribution):
- Retweets — someone wants to share it with their followers
- Replies — valuable enough to discuss
- Quote tweets — drives debate

**Medium signals**:
- Likes, bookmarks, profile visits

**Negative signals** (kills reach):
- Reports, blocks, mutes, fast scrolls

## How to Use

### Optimize a Draft Tweet
```
Optimize this tweet for maximum reach on X:
"[Your draft tweet here]"

Context: DRVN beauty brand, selling The Buffer Brush. 
Target audience: makeup enthusiasts, beauty professionals, women 25-45.
Goal: [awareness / engagement / clicks / follower growth]
```

### Analyze Why a Tweet Underperformed
```
This tweet got low engagement. Tell me why algorithmically and rewrite it:
"[Tweet text]"
Impressions: [X], Likes: [X], Replies: [X], Retweets: [X]
```

### Plan a Content Strategy
```
Create a 7-day tweet plan for the DRVN brand launch.
Mix: product content, beauty tips, social proof, behind-the-scenes.
Optimize each for algorithm reach in the beauty/cosmetics niche.
```

## Optimization Strategies

### For Product Tweets
- ❌ "Check out The Buffer Brush — link in bio"
- ✅ "I applied my foundation with my fingers for 10 years. Tried a kabuki brush. Tried sponges. Nothing worked until I found this. What's your foundation routine?" (triggers replies)

### For Brand Authority
- ❌ "Makeup tips are important for everyone"
- ✅ "The #1 mistake I see in foundation application: skipping the blending step at the jawline. Here's how to fix it in 30 seconds:" (specific + teachable + niche community)

### For Launches
- ❌ "We launched The Buffer Brush today! Shop now."
- ✅ "Spent 8 months perfecting the bristle density. Too soft = streaky. Too firm = cakey. The sweet spot took 23 prototypes to find. Worth it. Now shipping. What took you the longest to get right in your work?"

## Output Format

For each tweet optimization:

```
## Original
[Your tweet]

## Algorithm Analysis
- Real-graph score: [Low/Med/High] — [reason]
- SimClusters fit: [which community] — [how well it targets them]
- TwHIN consistency: [matches your brand identity? Y/N]
- Engagement triggers: [what signals it tries to fire]
- Risk signals: [anything that could hurt reach]

## Optimized Version
[Rewritten tweet]

## Why It Works
[2-3 specific algorithm reasons]

## A/B Variant
[Alternative version targeting different signal]
```
