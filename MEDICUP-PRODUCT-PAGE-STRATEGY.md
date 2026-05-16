# MediCup Massager™ — High-Converting Product Page Strategy
## AIDA Copywriting Framework | Complete Section-by-Section Build Guide

---

## PAGE ARCHITECTURE OVERVIEW

```
SCROLL FLOW (TOP → BOTTOM)

1.  [ATTENTION]  main-product          ← Hero: Product + ATC above fold
2.  [ATTENTION]  marque                ← Trust ticker: social proof strip
3.  [INTEREST]   counter               ← Social proof numbers (animated)
4.  [INTEREST]   image-with-text (1)   ← Pain → Solution (left image)
5.  [INTEREST]   image-with-text (2)   ← How it works (right image, alt layout)
6.  [DESIRE]     video-with-text       ← Demo video + key outcome statement
7.  [DESIRE]     icon-with-text-v1     ← 6 benefits as icon grid
8.  [DESIRE]     quotes-v1             ← Testimonials carousel (avatar + star)
9.  [DESIRE]     tiktok                ← UGC TikTok wall (social proof)
10. [ACTION]     rich-text             ← Final emotional CTA before FAQ
11. [ACTION]     collapsible-content   ← FAQ (removes buying objections)
12. [ACTION]     related-products      ← Upsell / cross-sell
```

**Why this order?**
- Grabs attention with a premium product shot + outcome-first copy
- Immediately validates with scrolling trust signals (no dead space)
- Anchors belief with hard numbers before going deep on benefits
- Alternating image-with-text rows create visual rhythm and depth
- Video builds desire right before the icon benefits block hits rationality
- Testimonials + TikTok UGC stack social proof at the peak of desire
- FAQ kills objections so the customer arrives at cart with zero doubt

---

## SECTION 1 — PRODUCT HERO

**SECTION USED:** `main-product.liquid`

**WHY THIS SECTION:**
This is the highest-stakes section on the page. Every customer lands here first. The main-product section in this theme supports a full media gallery, variant picker, ATC, buy-now, and rich block-based content panel — everything needed to create an above-fold conversion machine. The product title and description blocks do the heavy AIDA lifting before the customer scrolls.

---

### SHOPIFY ADMIN SETTINGS

**Product Title (in Shopify admin — Products):**
```
MediCup Massager™ — Electric Vacuum Therapy Device
```

**Product Description (in Shopify admin — Products):**
```
Your muscles are crying out for relief. The MediCup delivers professional-grade vacuum therapy in the comfort of your home — dissolving knots, boosting circulation, and leaving you feeling lighter, looser, and more alive in minutes.

This isn't a gimmick. It's the same cupping + suction technology trusted by physios, athletes, and sports clinics — now cordless, silent, and engineered to work on every part of your body.

★★★★★  Loved by 40,000+ customers worldwide.
```

**Template to use:** `product.json` (default product template)

---

### MAIN-PRODUCT SECTION BLOCKS — EXACT CONFIGURATION

Configure these blocks in Shopify theme editor under the product template, in this order:

---

**BLOCK: `title`**
```
Settings:
- Heading size: h1
- Margin top: 0
```

---

**BLOCK: `text` (use this for the hook subtitle)**
```
Field: Inline richtext
Content:
  Finally. Professional-grade muscle relief — without leaving home.
Settings:
- Font size: Subheading style (h5 or body lead)
- Margin top: 2
```

---

**BLOCK: `price`**
```
Settings:
- Show badges: ON
- Margin top: 2
```

---

**BLOCK: `variant_picker`**
```
Settings:
- Style: Buttons (not dropdown — visual choice increases conversion)
- Margin top: 2
```

---

**BLOCK: `quantity_selector`**
```
Settings:
- Margin top: 2
```

---

**BLOCK: `buy_buttons`**
```
Settings:
- Show dynamic checkout button: ON  (shows PayPal/Apple Pay/ShopPay)
- Margin top: 3
```

---

**BLOCK: `payment`**
```
Field: Text
Content:
  🔒 Secure checkout · Free shipping on all orders · 30-day returns
Settings:
- Margin top: 2
```

---

**BLOCK: `description`**
```
Settings:
- Button label: Read Full Description
- Show button: OFF (display description inline, not hidden behind button)
- Margin top: 3
```
*(Description content = Shopify product description above)*

---

**BLOCK: `collapsible_row` #1 — How It Works**
```
Field: Heading
  Content: How Does It Work?

Field: Row content (richtext)
  Content:
    The MediCup uses controlled negative pressure — medical-grade vacuum suction — to:
    
    • Lift the skin and fascia, releasing tight muscle fibers below
    • Stimulate blood flow to oxygen-deprived tissue (this is where that ache lives)
    • Break up adhesions and scar tissue that cause chronic tightness
    • Trigger the lymphatic system to flush out inflammation
    
    Set your level (1–5), glide it along the muscle, and feel the tension melt.
    Most users feel a difference in the first 90 seconds.
```

---

**BLOCK: `collapsible_row` #2 — What's In The Box**
```
Field: Heading
  Content: What's Included?

Field: Row content (richtext)
  Content:
    ✓ MediCup Electric Vacuum Massager
    ✓ 3 interchangeable suction heads (small, medium, large)
    ✓ USB-C charging cable
    ✓ Carrying pouch
    ✓ Quick-start guide
    
    Battery life: Up to 90 minutes per charge.
    Charge time: 90 minutes via USB-C.
```

---

**BLOCK: `collapsible_row` #3 — Shipping & Returns**
```
Field: Heading
  Content: Shipping & 30-Day Guarantee

Field: Row content (richtext)
  Content:
    We ship free to all orders, dispatched within 1–2 business days.
    Estimated delivery: 3–7 business days.
    
    Not satisfied? We offer a full no-questions-asked 30-day return guarantee.
    Your investment is completely protected.
    
    Questions? Email us at support@[yourstore].com — we reply within 24 hours.
```

---

## SECTION 2 — TRUST TICKER

**SECTION USED:** `marque.liquid`

**WHY THIS SECTION:**
A scrolling marquee placed immediately below the product hero acts as a "trust conveyor belt." It keeps the eye moving, delivers rapid-fire social proof signals, and bridges the gap between the hero and the next value section. This pattern is used by $100M+ DTC brands (Obvi, Doe Lashes, LMNT) because it maintains momentum without asking for anything.

---

### SETTINGS

```
Layout: container-fluid (full width feels more premium and cinematic)
Speed/Time: 20 seconds (fast enough to feel energetic, slow enough to read)
Font size: h6 (tight and elegant, not oversized)
Custom colors: ON
Background color: #1A1A2E  (deep navy / near-black — premium, medical feel)
Text color: #FFFFFF
Padding top: 16px
Padding bottom: 16px
Margin bottom: 0 (flush into counter section)
```

### MARQUEE BLOCKS (repeat 6 blocks for continuous loop effect)

**Block 1:**
```
Content: ★★★★★  Over 40,000 Happy Customers
```

**Block 2:**
```
Content: ⚡  5 Adjustable Suction Levels
```

**Block 3:**
```
Content: 🔒  30-Day Money-Back Guarantee
```

**Block 4:**
```
Content: 🚚  Free Shipping on All Orders
```

**Block 5:**
```
Content: 💆  Works on Back · Neck · Thighs · Glutes · Arms
```

**Block 6:**
```
Content: 🏆  As Seen on TikTok · Trusted by Physios
```

*(Repeat all 6 blocks a second time — the marquee section renders them twice, so you need content in both loops)*

---

## SECTION 3 — SOCIAL PROOF NUMBERS

**SECTION USED:** `counter.liquid`

**WHY THIS SECTION:**
Numbers are the fastest trust-builder in ecommerce. The animated count-up effect triggers dopamine and stops the scroll — the customer watches the number hit its target. Placing this right after the trust ticker and before the deep-benefit content anchors belief at a rational level before you hit them emotionally.

---

### SETTINGS

```
Layout: container page-width
Style: style-v1 (centered, full-width number row)
Preheading: THE NUMBERS SPEAK
Heading: (leave blank — let the stats carry the section)
Subheading: (leave blank)
Heading alignment: text-center

Custom colors: ON
Background color: #F8F7F4  (warm off-white — creates visual contrast from dark marquee)
Text color: #1A1A2E

Background image: Upload a subtle texture or body/skin close-up image
Enable parallax: ON
Parallax type: scale-opacity
Speed: 0.3

Padding top: 60px
Padding bottom: 60px
```

### COUNTER BLOCKS

**Block 1:**
```
Number: 40000
Info number: +
Enable stars: OFF
Heading: Customers Relieved
```

**Block 2:**
```
Number: 4.9
Info number: ★
Enable stars: ON
Heading: Average Rating
```

**Block 3:**
```
Number: 90
Info number: %
Enable stars: OFF
Heading: Feel Results in Week 1
```

**Block 4:**
```
Number: 30
Info number: -Day
Enable stars: OFF
Heading: Money-Back Guarantee
```

---

## SECTION 4 — PAIN → SOLUTION

**SECTION USED:** `image-with-text.liquid`

**WHY THIS SECTION:**
The first image-with-text block delivers the most critical emotional hook on the page: it names the customer's pain, validates their frustration, then positions MediCup as the only logical solution. Image left / text right layout reads naturally for Western audiences on desktop. Mobile stacks perfectly. The block system (caption → heading → text → button) maps perfectly to AIDA micro-structure.

---

### SETTINGS

```
Layout: container page-width
Image width: 50%
Image position: left (image_second: OFF)
Image height: h-600
Style layout: style-1
Text alignment (desktop): text-start
Text alignment (mobile): text-start
Text box position: (center vertically)

Custom colors: ON
Background: #FFFFFF
Block background (content side): #F8F7F4

Padding top: 60px
Padding bottom: 60px
```

### IMAGE
```
Upload: Lifestyle shot of someone relaxing with the device on their back/neck
         — warm lighting, natural setting (bed/couch/bathroom counter)
         Avoid clinical/white-background images here
```

### BLOCKS (in this order)

**Block: `caption`**
```
Content: THE PROBLEM
Margin top: 0
```

**Block: `heading`**
```
Heading tag: h2
Heading size: h2
Content: You Shouldn't Have to Live With That Ache.
Margin top: 2
```

**Block: `text`**
```
Content (richtext):
  <p>The tension in your shoulders. The knot in your lower back that never fully goes away. The stiffness after a long day at the desk, or the soreness that follows a hard workout.</p>
  
  <p>You've tried stretching. You've tried hot patches. You've booked massages that cost $80+ and wear off in 48 hours.</p>
  
  <p><strong>The root cause isn't in your muscles — it's in your fascia.</strong> The connective tissue that wraps around every muscle fiber in your body. When it gets tight, nothing on the surface fixes it.</p>
  
  <p>Vacuum therapy — the same technique used by Olympic athletes and physios — works from underneath. Lifting the tissue, not pressing down on it. That's why it feels different the moment you try it.</p>
Margin top: 3
```

**Block: `button`**
```
Button label: Get Your MediCup — Free Shipping
Button link: /cart (or product ATC anchor)
Button style: primary
Margin top: 4
```

---

## SECTION 5 — HOW IT WORKS

**SECTION USED:** `image-with-text.liquid` (second instance)

**WHY THIS SECTION:**
The second image-with-text block flips the layout (image right, text left) for visual rhythm — the alternating pattern keeps the page feeling dynamic rather than monotonous. This section shifts from pain to solution mechanism, building rational understanding that supports emotional desire. Customers who understand *how* something works are far more likely to trust and buy.

---

### SETTINGS

```
Layout: container page-width
Image width: 50%
Image position: right (image_second: ON → image appears on the right)
Image height: h-600
Style layout: style-1
Text alignment (desktop): text-start
Text alignment (mobile): text-start

Custom colors: ON
Background: #1A1A2E  (dark section — creates powerful visual contrast)
Text color: #FFFFFF
Block background (content side): transparent or #1A1A2E

Padding top: 60px
Padding bottom: 60px
```

### IMAGE
```
Upload: Clean product shot of the MediCup device itself — against dark background
         OR an animated GIF/video of it in use on skin (suction visible)
         Premium angle, studio lighting
```

### BLOCKS

**Block: `caption`**
```
Content: THE SCIENCE
Margin top: 0
```

**Block: `heading`**
```
Heading tag: h2
Heading size: h2
Content: 90 Seconds to Real Muscle Relief.
Margin top: 2
```

**Block: `text`**
```
Content (richtext):
  <p>Here's what happens the moment you power on the MediCup:</p>
  
  <p>→ <strong>Negative pressure lifts your skin and fascia</strong> — releasing the underlying muscle, not compressing it. This is the opposite of a foam roller, and that's why it actually works.</p>
  
  <p>→ <strong>Blood rushes in</strong> to oxygen-starved tissue. You'll feel heat, then tingling, then release. That's circulation being restored.</p>
  
  <p>→ <strong>Inflammation is flushed</strong> through your lymphatic system — the body's natural drainage network. Less swelling. Faster recovery.</p>
  
  <p>Start on Level 1. Work up to Level 5. Glide slowly across the target area for 90 seconds. That's all it takes.</p>
Margin top: 3
```

**Block: `button`**
```
Button label: Shop MediCup Now
Button link: /cart or product URL
Button style: light  (white button on dark background — high contrast)
Margin top: 4
```

---

## SECTION 6 — VIDEO DEMO

**SECTION USED:** `video-with-text.liquid`

**WHY THIS SECTION:**
Video is the single highest-converting content type in ecommerce. A demo video placed at this exact scroll depth — after the customer understands the problem and the mechanism — hits at peak desire. The video-with-text section plays inline (not as a popup), with a styled content panel beside it. The iconwithtext blocks inside this section let us stack 3 quick outcome bullets alongside the video.

---

### SETTINGS

```
Layout: container page-width
Image width: 60% (video gets more screen weight — it's the hero here)
Video side: left (image_second: OFF)
Text alignment: text-start

Custom colors: ON
Background: #F8F7F4
Block background (content panel): #FFFFFF

Padding top: 60px
Padding bottom: 60px
```

### VIDEO
```
Upload: Your best product demo video (30–90 seconds)
         Ideal content: Someone using it on their back, neck, thigh
         Show: device in hand → applied to skin → suction visible → person's reaction
         Hook line on video (if captioned): "I can't believe this is legal to sell..."
         
         If no video yet: Use a high-res GIF or a lifestyle image from a model using it.
```

### BLOCKS

**Block: `caption`**
```
Content: SEE IT IN ACTION
```

**Block: `heading`**
```
Heading tag: h2
Heading size: h3
Content: Watch What Happens to Your Muscles in Real Time.
```

**Block: `text`**
```
Content:
  <p>This is what 40,000+ customers describe as "the most satisfying thing I've ever used on my body." Watch the suction lift skin, fascia, and tension — all at once.</p>
```

**Block: `iconwithtext`** (use 3 icon+text rows)
```
Row 1:
  Image/Icon: Upload a lightning bolt icon or checkmark
  Heading 1: Instant warmth as circulation returns
  
Row 2:
  Image/Icon: Upload a muscle/body icon
  Heading 2: Knots visibly break up under suction
  
Row 3:
  Image/Icon: Upload a timer icon
  Heading 3: Results you feel in the first 90 seconds
```

**Block: `button`**
```
Button label: Get Mine — Free Shipping Today
Button link: Product URL or cart
Button style: primary
```

---

## SECTION 7 — BENEFIT ICON GRID

**SECTION USED:** `icon-with-text-v1.liquid`

**WHY THIS SECTION:**
After the video creates emotional desire, the icon grid provides rational justification. It lists the 6 key benefits in a scannable, premium format. This is where skimmers land after scrolling through — it's the "convince me quickly" section. Icon-with-text-v1 supports per-block images (icon uploads), heading, and richtext description, arranged in a responsive grid.

---

### SETTINGS

```
Layout: container page-width
Preheading: WHY MEDICUP
Heading: Everything Your Body Has Been Missing.
Subheading: (leave blank — the icons carry this section)
Heading size: h2
Heading alignment: text-center
Columns desktop: 3
Columns tablet: 2
Columns mobile: 1 (stacked for mobile clarity)
Gutter: 4

Custom colors: ON
Background: #1A1A2E  (dark — dramatic contrast, premium feel)
Text color: #FFFFFF

Padding top: 80px
Padding bottom: 80px
```

### ICON BLOCKS (6 total)

> **Note:** Upload small square icons (white on transparent PNG, or colored icons on dark BG)

**Block 1:**
```
Icon image: [upload: wave/circulation icon]
Heading: Restores Blood Flow
Subheading:
  <p>Vacuum suction wakes up sluggish circulation — delivering fresh oxygen to muscles that have been starved of it for hours. You'll feel the warmth immediately.</p>
```

**Block 2:**
```
Icon image: [upload: knot/release icon]
Heading: Breaks Up Muscle Knots
Subheading:
  <p>Unlike massage that pushes down on knots, MediCup lifts the tissue away — creating space for the adhesion to release naturally. No pain, just relief.</p>
```

**Block 3:**
```
Icon image: [upload: lightning/energy icon]
Heading: Speeds Up Recovery
Subheading:
  <p>Athletes use vacuum therapy to bounce back faster. Less soreness. Less downtime. More training sessions. MediCup brings that edge to your daily routine.</p>
```

**Block 4:**
```
Icon image: [upload: skin/glow icon]
Heading: Reduces Puffiness
Subheading:
  <p>The lymphatic stimulation drains fluid retention from targeted areas — noticeably reducing puffiness in the face, thighs, and abdomen over consistent use.</p>
```

**Block 5:**
```
Icon image: [upload: cordless/device icon]
Heading: 5 Levels. Total Control.
Subheading:
  <p>Start gentle on Level 1 and work up to powerful deep-tissue Level 5. Every body is different — MediCup adjusts to yours, not the other way around.</p>
```

**Block 6:**
```
Icon image: [upload: travel/bag icon]
Heading: Anywhere. Anytime.
Subheading:
  <p>Cordless. Rechargeable via USB-C. 90-minute battery. Compact enough for your gym bag, carry-on, or nightstand. Your spa — in your pocket.</p>
```

---

## SECTION 8 — TESTIMONIALS

**SECTION USED:** `quotes-v1.liquid`

**WHY THIS SECTION:**
Testimonials placed after the benefit grid hit at the exact right psychological moment — the customer *wants* to believe. Real customer words seal that belief in a way no brand copy can. Quotes-v1 supports avatar images, star ratings, author name, and role/location — all the elements that make reviews feel authentic. The slider format keeps the section compact while showing many voices.

---

### SETTINGS

```
Layout: container page-width
Preheading: REAL PEOPLE. REAL RESULTS.
Heading: What 40,000+ Customers Are Saying.
Subheading: (leave blank — let reviews speak)
Heading size: h2
Heading alignment: text-center
Style slider: (enable slider/carousel mode)
Text alignment: text-center

Custom colors: ON
Background: #F8F7F4
Text color: #1A1A2E

Padding top: 80px
Padding bottom: 80px
```

### QUOTE BLOCKS (minimum 6 for a full carousel)

**Block 1:**
```
Avatar: [Upload customer photo or avatar placeholder]
Quote:
  <p>"I've had a knot in my shoulder blade for literally 3 years. I used the MediCup on Level 3 for two minutes and I started crying — I forgot what it felt like not to be in pain. This thing is unreal."</p>
Author: Sarah M.
Info: Verified Customer · London, UK
```

**Block 2:**
```
Avatar: [Upload customer photo or avatar placeholder]
Quote:
  <p>"As a personal trainer, I'm sceptical of everything. But I tried the MediCup after a heavy leg session and the DOMS the next day was practically zero. My whole team has one now."</p>
Author: Jake R.
Info: Personal Trainer · Sydney, AU
```

**Block 3:**
```
Avatar: [Upload customer photo or avatar placeholder]
Quote:
  <p>"My physio charges $120 a session and I'd walk out feeling 70% better. MediCup gives me the same feeling at home, on demand. I've already saved hundreds of dollars."</p>
Author: Priya T.
Info: Verified Customer · Toronto, CA
```

**Block 4:**
```
Avatar: [Upload customer photo or avatar placeholder]
Quote:
  <p>"I sit at a desk 9 hours a day and my neck was destroying me. This was my last resort before seeing a specialist. Two weeks in — I'm sleeping through the night again. Game changer."</p>
Author: David L.
Info: Software Engineer · New York, US
```

**Block 5:**
```
Avatar: [Upload customer photo or avatar placeholder]
Quote:
  <p>"Got this as a gift for my mum who has fibromyalgia. She messaged me the same night she used it saying she hadn't felt that relaxed in years. Now she uses it every single evening."</p>
Author: Emma W.
Info: Verified Customer · Dublin, IE
```

**Block 6:**
```
Avatar: [Upload customer photo or avatar placeholder]
Quote:
  <p>"I've tried every foam roller, massage gun, and heat pad on the market. Nothing compares to the suction. It's the only thing that actually gets INTO the muscle. Worth every penny."</p>
Author: Marcus S.
Info: Marathon Runner · Berlin, DE
```

---

## SECTION 9 — TIKTOK SOCIAL PROOF

**SECTION USED:** `tiktok.liquid`

**WHY THIS SECTION:**
UGC (user-generated content) from TikTok is the most powerful trust signal for a product like this because it's inherently unscripted and visual. Embedding actual TikTok videos from real customers directly on the product page eliminates skepticism — the customer can see the product working on real bodies. This section is a direct conversion lever for any customer arriving from social media who already recognizes the TikTok brand ecosystem.

---

### SETTINGS

```
Layout: container page-width
Preheading: AS SEEN ON TIKTOK
Heading: The Internet Can't Stop Talking About MediCup.
Subheading: <p>Real customers. Zero filters. Watch what happens.</p>
Heading size: h2
Heading alignment: text-center
Columns desktop: 4
Columns tablet: 2
Gutter: 3

Button label: Follow Us on TikTok
Button link: [Your TikTok profile URL]

Padding top: 60px
Padding bottom: 60px
```

### TIKTOK BLOCKS (4–8 blocks)

```
Block 1: TikTok URL → [Paste your best performing TikTok video URL]
Block 2: TikTok URL → [Paste customer review TikTok]
Block 3: TikTok URL → [Paste before/after or reaction video]
Block 4: TikTok URL → [Paste influencer or tutorial TikTok]
```

> **If you don't have TikToks yet:** Start with 2 blocks using your best content.
> Even 2 embedded TikTok videos massively outperform no social proof here.

---

## SECTION 10 — FINAL EMOTIONAL CTA

**SECTION USED:** `rich-text.liquid`

**WHY THIS SECTION:**
This section is the emotional close — placed between the testimonials block and the FAQ, it's the last persuasive push before the customer makes their decision. Rich-text supports a preheading, large headline, body copy, and a CTA button — exactly the structure needed for a condensed, high-impact "buy now" moment. Dark background creates a cinematic pause in the scroll.

---

### SETTINGS

```
Layout: container page-width
Style: style-1
Full width: OFF (narrow column keeps it tight and punchy)
Text alignment (desktop): text-center
Text alignment (mobile): text-center

Custom colors: ON
Background: #1A1A2E
Text color: #FFFFFF

Padding top: 100px
Padding bottom: 100px
```

### CONTENT FIELDS

```
Preheading:
  THIS IS YOUR SIGN

Heading (richtext):
  <p>Your Body Has Been Asking for This.<br>It's Time to Actually Listen.</p>

Heading tag: h2
Heading size: h1  (go big — this is the climax of the page)

Subheading (richtext):
  <p>Thousands of people have already stopped living with tension, soreness, and stiffness that they thought was just "part of life." They were wrong. And you might be too.</p>
  
  <p>The MediCup ships free, arrives in 3–7 days, and comes with a 30-day money-back guarantee. There is literally zero risk in trying it.</p>

Button label: Yes — Send Me My MediCup →
Button link: [Product URL / Add to Cart]
Button style: light  (white button on dark background — maximum contrast)
```

---

## SECTION 11 — FAQ (REMOVE OBJECTIONS)

**SECTION USED:** `collapsible-content.liquid`

**WHY THIS SECTION:**
FAQ at the bottom of a product page is not an afterthought — it's a conversion tool. Every question below represents a reason someone would NOT buy. Answering them proactively in an accordion (low cognitive load, on-demand) removes every remaining barrier. The optional image column on the left keeps this section visually anchored rather than just a wall of text.

---

### SETTINGS

```
Layout: container container-inner (narrower — feels like a proper FAQ page)
Style: style-1 (clean accordion)
Image: [Optional — upload a clean product lifestyle image to fill left column]
Image height: adapt
Image second: OFF (image on left)

Preheading: GOT QUESTIONS?
Heading: Everything You Need to Know.
Subheading: (leave blank)
Heading size: h2
Heading alignment: text-start

Padding top: 60px
Padding bottom: 80px
```

### FAQ BLOCKS

**Block 1:**
```
Heading: Is the MediCup safe to use?

Content:
  <p>Yes — when used as directed, the MediCup is completely safe for healthy adults. Start on Level 1 and increase gradually as your body adjusts. Avoid using directly on bones, joints, the face (unless using the small head designed for it), or over open skin.</p>
  <p>We always recommend consulting your GP or physio if you have a specific medical condition before use.</p>
```

**Block 2:**
```
Heading: Will it leave marks on my skin?

Content:
  <p>On higher suction levels, you may see temporary redness or light cupping marks — this is completely normal and is a sign that blood is being drawn to the surface (a good thing!). These typically fade within 20–60 minutes. Start low if you're sensitive.</p>
```

**Block 3:**
```
Heading: How quickly will I feel results?

Content:
  <p>Most customers feel a difference within the first session — typically a sense of warmth, release, and reduced tension in the treated area. For chronic conditions (long-term knots, recurring tightness), consistent use over 7–14 days produces the most dramatic results.</p>
```

**Block 4:**
```
Heading: How is this different from a massage gun?

Content:
  <p>Great question. A massage gun works by percussive pressure — hitting the muscle downward. The MediCup works by suction — pulling the tissue upward. These are fundamentally opposite mechanisms.</p>
  <p>Suction is particularly effective for fascia release, circulation, and lymphatic drainage — things percussion can't target. Many customers use both for a complete recovery routine.</p>
```

**Block 5:**
```
Heading: Where on my body can I use it?

Content:
  <p>Back · Neck · Shoulders · Lower back · Thighs · Glutes · Calves · Feet · Upper arms · Abdomen. The small suction head can be used around the jaw, temples, and face for lymphatic drainage and puffiness.</p>
  <p>Avoid: spine, neck arteries, knees, elbows, ankles, and any area with broken or sensitive skin.</p>
```

**Block 6:**
```
Heading: What is your returns policy?

Content:
  <p>We offer a full 30-day money-back guarantee. If you're not completely satisfied — for any reason — contact us within 30 days of receiving your order and we'll arrange a full refund or replacement. No questions asked.</p>
  <p>Email: support@[yourstore].com</p>
```

**Block 7:**
```
Heading: How do I charge it?

Content:
  <p>Via USB-C cable (included). A full charge takes approximately 90 minutes and provides up to 90 minutes of use at medium suction levels. The LED indicator shows battery status: Green (full) → Amber (mid) → Red (low).</p>
```

---

## SECTION 12 — RELATED PRODUCTS (UPSELL)

**SECTION USED:** `related-products.liquid`

**WHY THIS SECTION:**
Never end a product page with an FAQ — always end with a forward path. Related products give indecisive customers options (different variants, accessories, bundles) while giving already-converted customers an upsell opportunity. This section renders automatically from Shopify's product recommendations engine.

---

### SETTINGS

```
Preheading: COMPLETE YOUR ROUTINE
Heading: Customers Also Love These.
Subheading: (leave blank)
Heading size: h2
Products to show: 4
Columns desktop: 4
Columns tablet: 2

Padding top: 60px
Padding bottom: 60px
```

---

## COMPLETE VISUAL FLOW SUMMARY

| # | Section | Background | Mood | AIDA Stage |
|---|---------|-----------|------|------------|
| 1 | main-product | White | Clean / Trustworthy | Attention |
| 2 | marque | Dark Navy | Energetic / Premium | Attention |
| 3 | counter | Warm Off-White | Scientific / Credible | Interest |
| 4 | image-with-text (1) | Warm Off-White | Empathetic / Pain-aware | Interest |
| 5 | image-with-text (2) | Dark Navy | Premium / Confident | Interest |
| 6 | video-with-text | Warm Off-White | Exciting / Curious | Desire |
| 7 | icon-with-text-v1 | Dark Navy | Authoritative | Desire |
| 8 | quotes-v1 | Warm Off-White | Social / Relatable | Desire |
| 9 | tiktok | White | Authentic / UGC | Desire |
| 10 | rich-text | Dark Navy | Emotional / Climactic | Action |
| 11 | collapsible-content | White | Rational / Reassuring | Action |
| 12 | related-products | White | Forward / Upsell | Action |

**Color palette alternates: Dark Navy (#1A1A2E) ↔ Warm Off-White (#F8F7F4) ↔ White (#FFFFFF)**
This creates visual rhythm that guides the eye downward without monotony.

---

## IMPLEMENTATION CHECKLIST

### In Shopify Admin → Products:
- [ ] Update product title to: `MediCup Massager™ — Electric Vacuum Therapy Device`
- [ ] Paste full product description
- [ ] Upload 6–10 high-quality product images (lifestyle + studio)
- [ ] Add product video to media gallery
- [ ] Set up variants (colors/sizes if applicable)
- [ ] Set compare-at price for sale badge

### In Shopify Theme Editor → Product Template:
- [ ] Select template: `product.json`
- [ ] Configure all 12 sections in the order above
- [ ] Configure every block exactly as specified
- [ ] Upload all icons for icon-with-text section (6 icons)
- [ ] Upload all testimonial avatars (6 photos)
- [ ] Embed TikTok URLs in tiktok section
- [ ] Set all custom colors section by section
- [ ] Review on mobile — test scroll flow

### Content Assets Needed:
- [ ] Hero product lifestyle photos (3–5 minimum)
- [ ] Product demo video (30–90 seconds)
- [ ] 6 customer avatar photos (or illustrated avatars)
- [ ] 6 benefit icons (white PNG, transparent background)
- [ ] 4+ TikTok video URLs
- [ ] Background texture image for counter section

---

*Built with AIDA copywriting framework. Sections chosen from theme architecture for maximum conversion flow.*
