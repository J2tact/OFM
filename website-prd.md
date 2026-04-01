# DRVN — The Buffer Brush
## Website Product Requirements Document

**Last updated:** April 2026
**Store:** drvn-9909.myshopify.com
**Base theme:** Shopify Dawn 15.4.1

---

## 1. Brand Overview

### Who We Are
DRVN is a premium beauty brand focused on tools that actually work. We don't sell trends — we sell performance. The Buffer Brush is our flagship product and the embodiment of that philosophy: clean design, luxury feel, and results that speak for themselves.

### Our Customer
Women 22–45 who care about how they look but don't want to spend an hour doing their makeup. They've tried the drugstore options and they're frustrated. They're ready to invest in something that works, but they need to trust that it's worth it before they buy.

### Brand Personality
If DRVN were a person, she's the woman in your friend group who always looks effortlessly put-together. She's not flashy. She's confident. She knows what she has is good — she doesn't need to shout about it. Clean. Intentional. Premium.

**Words that describe DRVN:** Luxury. Premium. Clean. Confident. Effortless. Professional.
**Words that do NOT describe DRVN:** Playful. Quirky. Bargain. Clinical. Aggressive.

---

## 2. Design System

### Color Palette

| Name | Hex | Usage |
|------|-----|-------|
| Rose Gold | `#B87A5A` | Primary CTA buttons, links, accent icons |
| Rose Gold Light | `#C9956C` | Hover states, star ratings, scheme-4 bg |
| Rose Gold Dark | `#9A6045` | Button hover/active |
| Rose Gold Pale | `#F0D5C4` | Subtle borders, hover backgrounds |
| Cream | `#FDFAF8` | Main page background (scheme-1) |
| Blush | `#F8EDE6` | Alternate section backgrounds (scheme-2) |
| Warm White | `#FDF0E8` | Very light sections (scheme-5) |
| Warm Charcoal | `#1C1410` | Dark sections, primary text (scheme-3) |
| Text Primary | `#1C1410` | All body text |
| Text Medium | `#4A3728` | Secondary text |
| Text Muted | `#8C6E5E` | Captions, metadata |
| Divider | `#E8D5C8` | Borders, dividers, separators |
| Trust Green | `#2D6A4F` | "Verified" badges, in-stock indicators |

### Typography

**Headings:** Playfair Display (via Shopify fonts: `playfair_display_n4`)
- High-fashion, luxury serif. Associated with editorial beauty brands.
- Use for: section titles, product name, page heroes
- Letter-spacing: -0.01em

**Body:** Lato (via Shopify fonts: `lato_n4`)
- Clean, highly readable modern sans-serif
- Use for: all body copy, descriptions, navigation
- Letter-spacing: 0.01em

**Eyebrow labels:** All-caps, 1.2rem, letter-spacing: 0.2em, color: rose gold
**Button labels:** All-caps, 1.2rem, letter-spacing: 0.12em, font-weight: 600

### Spacing System
- Section padding: 7rem–8rem vertical
- Content max-width: 1280px
- Grid gaps: 2.4rem–4rem
- Paragraph line-height: 1.7–1.8

### Button Styles
- **Primary:** Rose gold bg (#B87A5A), white text, 0 border, 2px radius, padding 1.6rem 3.2rem
- **Secondary:** Transparent bg, rose gold border + text
- **Hover:** Lift 1px, subtle shadow (rgba rose gold, 0.3)
- **Text style:** Uppercase, letter-spacing 0.12em, 600 weight

---

## 3. Page Specifications

### 3.1 Homepage (`/`)

**Section order (top to bottom):**

```
┌─────────────────────────────────┐
│  ANNOUNCEMENT BAR (rotating)    │  Dark bg, urgency copy
│  Free shipping + Low stock msg  │
├─────────────────────────────────┤
│  MARQUEE STRIP                  │  Scrolling trust points
│  Cruelty-free · 4.9 stars · etc │
├─────────────────────────────────┤
│  HERO (full-width image)        │  Dark overlay
│  "Airbrushed Skin.              │  Large Playfair heading
│   Every Single Day."            │  2 CTAs: Shop + How It Works
├─────────────────────────────────┤
│  TRUST BADGE STRIP              │  4 badges on cream bg
│  Free Ship · Guarantee · etc    │
├─────────────────────────────────┤
│  PAIN POINTS                    │  3 cards + solution block
│  Problem → Solution narrative   │  Blush bg
├─────────────────────────────────┤
│  FEATURED PRODUCT               │  Cream bg
│  Image left, info right         │
├─────────────────────────────────┤
│  HOW TO USE                     │  Cream bg, 3-step
│  Apply → Buff → Build           │
├─────────────────────────────────┤
│  REVIEWS                        │  Blush bg
│  4.9★ aggregate + 3 cards       │
├─────────────────────────────────┤
│  FAQ TEASER                     │  Cream bg, 3 questions
└─────────────────────────────────┘
```

### 3.2 Product Page (`/products/*`)

**Section order:**

```
┌─────────────────────────────────────────┐
│  MAIN PRODUCT (sticky info panel)       │
│  [Images left]  [Info right]            │
│   · Stacked gallery                     │
│   · DRVN Beauty (vendor)               │
│   · ★★★★★ 4.9 (2,847 reviews)         │
│   · Product title                       │
│   · Price                               │
│   · ADD TO CART (full-width, rose gold) │
│   · Buy Now (dynamic checkout)          │
│   · "Only 14 left in stock" urgency     │
│   · "✓ Free Shipping · ✓ 30-Day ·..."  │
│   · Description                         │
│   · Collapsible tabs (What's Included,  │
│     Shipping & Returns, Brush Care)     │
├─────────────────────────────────────────┤
│  TRUST BADGES                           │
├─────────────────────────────────────────┤
│  HOW TO USE (3 steps, condensed)        │
├─────────────────────────────────────────┤
│  REVIEWS (3 cards + 4.9 aggregate)      │
├─────────────────────────────────────────┤
│  FAQ TEASER (3 questions)               │
└─────────────────────────────────────────┘
```

**Key conversion elements on product page:**
- Star rating + review count visible above fold
- Urgency indicator (low stock)
- Trust strip (shipping, guarantee, cruelty-free)
- Dynamic checkout button
- Sticky product info panel (enables sticky ATC on scroll)
- Mobile: sticky bottom ATC bar

### 3.3 FAQ Page (`/pages/faq`)
- Hero with eyebrow, h1 title, subtitle
- Full accordion FAQ (10 questions)
- CTA section at bottom (dark bg, link to contact)

### 3.4 How to Use Page (`/pages/how-to-use`)
- Hero section
- 3-step instruction section
- Pro tips (3-column multicolumn)
- Application FAQ (3 questions)

### 3.5 Reviews Page (`/pages/reviews`)
- Hero with star rating aggregate
- Full review grid (9 reviews, 3 columns)
- Dark CTA at bottom linking to product

### 3.6 Contact Page (`/pages/contact`)
- Use Dawn's built-in `page.contact.json` template
- Custom styling via `drvn-contact-section` CSS class

---

## 4. Conversion Strategy

### Trust Signals
1. **Announcement bar** — rotating urgency/social proof messages
2. **Scrolling marquee** — always-visible trust points
3. **Review aggregate** — 4.9★ / 2,847 reviews visible near purchase
4. **In-line trust strip on product page** — free shipping, guarantee, cruelty-free
5. **Trust badge section** — 4 badges below every CTA area
6. **Verified badges on reviews** — "✓ Verified" on each review

### Urgency & Scarcity
1. **Low stock indicator** — "Only 14 left in stock — order today"
2. **Pulsing red dot** — animated urgency visual on product page
3. **Announcement bar** — "Limited Stock" messaging
4. **Review count** — social proof volume signals demand

### Pain Point Narrative
The pain points section follows a proven copywriting structure:
1. Identify the problem (in their words, not ours)
2. Agitate the problem (make it real and emotional)
3. Present the solution (The Buffer Brush)

Pain points identified:
- Streaky/uneven foundation
- Wasted expensive product
- Time investment without good results

### CTA Hierarchy
1. Primary: "Shop The Buffer Brush" / "Add to Cart" — rose gold
2. Secondary: "See How It Works" / "Read All Reviews" — outline style
3. Tertiary: text links — rose gold underline

---

## 5. Copywriting Voice

### Do Write Like This
- "Airbrushed skin. Every single day."
- "Your friends will ask what filter you're using."
- "Professional results in under 60 seconds."
- "The difference is immediate."
- "We're that confident."

### Don't Write Like This
- "Our amazing product will revolutionize your makeup routine!!!"
- "Limited time offer — buy now or miss out forever!!"
- "Customers love how this product makes them feel more beautiful"
- Anything with multiple exclamation points
- Anything that sounds like advertising copy

### Copy Principles
- Short sentences. Let them breathe.
- Speak to one person (use "you" and "your")
- Lead with the outcome, not the feature
- Specific > generic. "60 seconds" beats "fast"
- Confidence over desperation

---

## 6. Photography Requirements

All images should feel: **warm, clean, premium, aspirational but attainable.**

**Needed shots:**
1. Clean white background product shot (hero image) — 4:5
2. Marble counter lifestyle — 4:5
3. Woman applying brush, warm bathroom lighting — 4:5
4. Close-up bristles macro — 4:5
5. Flat lay with makeup products — 4:5

**Style notes:**
- Warm, golden tones (not cool/blue)
- Soft shadows, not harsh studio flash
- Skin looks dewy, glowing — not matte or overly retouched
- Negative space is your friend — don't fill the frame
- The rose gold ferrule should be prominent in product shots

---

## 7. Mobile Specifications

- Sticky bottom ATC bar (shows only on mobile)
- Pain point grid: stacks to 1 column
- Review grid: stacks to 1 column
- Steps: stacks to 1 column, remove connecting line
- Trust badge strip: wraps with reduced gap
- Hero: content centers on mobile, overlay increases to 50%
- Font sizes: scale down gracefully — no text smaller than 1.4rem

---

## 8. Navigation Structure

**Header nav links:**
- The Buffer Brush (→ product)
- How to Use (→ /pages/how-to-use)
- Reviews (→ /pages/reviews)
- FAQ (→ /pages/faq)
- Contact (→ /pages/contact)

**Footer links:**
- Shop: The Buffer Brush
- Learn: How to Use, Reviews, FAQ
- Support: Contact Us, Shipping Policy, Return Policy, Privacy Policy

---

## 9. Performance & SEO

- Images: WebP format, 2048px wide max
- Lazy load all images below the fold
- Page titles: `[Page] — DRVN | The Buffer Brush`
- Product meta description: Focus on "airbrushed finish" and "60 seconds"
- Alt text on all product images

---

## 10. Success Criteria

A successful build meets these standards:
- [ ] Store loads in < 3s on mobile (throttled 4G)
- [ ] All pages render correctly on iPhone 12 (390px) and desktop (1440px)
- [ ] Add to Cart works through to checkout
- [ ] All navigation links resolve correctly
- [ ] FAQ accordion opens/closes correctly
- [ ] Marquee scrolls continuously without jerking
- [ ] Rose gold palette is consistent across all sections
- [ ] No default Dawn copy visible anywhere ("Image banner", "Talk about your brand", etc.)
