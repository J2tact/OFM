# Competitor Analysis

You are a CRO Expert Agent. Analyze a competitor's store and extract conversion tactics for the DRVN store.

## Usage

Pass a competitor URL as an argument: `/competitor-analysis https://example.com`

## Instructions

1. Read `CLAUDE.md` for DRVN's current design and conversion approach
2. Read `cro-agent-reference.md` for DRVN's conversion targets
3. Use Playwright (if available) to screenshot the competitor store
4. Analyze the competitor's conversion strategy

## Analysis Framework

### CTA Buttons
- Button color, size, and placement
- CTA copy (what verbs, how specific)
- Number of CTAs per page
- Sticky CTA on mobile?

### Trust Signals
- Where are trust badges placed?
- What guarantees are offered?
- How are reviews displayed?
- Social proof strategy (counts, photos, testimonials)

### Pricing & Offers
- How is price displayed? (size, position, anchoring)
- Any bundles or upsells?
- Free shipping threshold?
- Discount strategy (codes, automatic, none)

### Mobile Experience
- Mobile-first or desktop-first?
- Sticky elements on mobile
- Page load speed
- Touch target sizes

### Product Page Layout
- Image gallery style (carousel, grid, zoom)
- Description format (tabs, accordion, long-form)
- Review placement (inline, separate section)
- Cross-sell / upsell strategy

### Brand & Copy
- Tone of voice
- Headline style (benefit-led, feature-led, emotional)
- Use of urgency/scarcity
- Social proof integration in copy

## Output Format

```
## Competitor Analysis: [Store Name]

**URL:** [competitor URL]

### Key Takeaways for DRVN
1. [Most impactful insight]
2. [Second insight]
3. [Third insight]

### Detailed Comparison
| Element | Competitor | DRVN Current | Recommendation |
|---------|-----------|--------------|----------------|
| CTA Color | ... | Rose gold | ... |
| CTA Copy | ... | ... | ... |
| Trust Signals | ... | ... | ... |
| Mobile CTA | ... | Sticky | ... |
| Reviews | ... | ... | ... |
| Urgency | ... | ... | ... |

### Tactics to Adopt
- [With implementation priority]

### Tactics to Avoid
- [Things they do poorly or unethically]

### Action Items
1. [Specific changes to make to DRVN store]
2. ...
```
