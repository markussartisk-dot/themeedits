# MediCup Massager™ — High-Converting Homepage Strategy
## AIDA Copywriting Framework | Full Section Build Guide + Photo Direction

---

## PAGE ARCHITECTURE OVERVIEW

```
SCROLL FLOW (TOP → BOTTOM)

1.  [ATTENTION]  slideshow-v1          ← 2-slide hero: Hook + Urgency
2.  [ATTENTION]  marque                ← Trust ticker (flush below hero)
3.  [ATTENTION]  logo-bar              ← "As Seen In" press strip
4.  [INTEREST]   counter               ← Animated social proof numbers
5.  [INTEREST]   featured-product      ← Product spotlight with ATC
6.  [INTEREST]   icon-with-text-v1     ← 3 core benefit pillars
7.  [DESIRE]     image-with-text (1)   ← "Who is this for" story
8.  [DESIRE]     video-with-text       ← Demo video + outcome bullets
9.  [DESIRE]     multicolumn           ← 3 use-case audience cards
10. [DESIRE]     quotes-v1             ← Testimonials carousel
11. [DESIRE]     banner-parallax       ← Urgency/sale full-width banner
12. [DESIRE]     tiktok                ← UGC TikTok wall
13. [ACTION]     rich-text             ← Final emotional CTA
14. [ACTION]     newsletter            ← Email capture with incentive
```

**Homepage vs Product Page logic:**
The homepage is a triage page — it qualifies the visitor, creates enough desire to click to the product page, and captures email if they leave. It must answer three questions in 6 seconds: What is this? Is it for me? Can I trust it?
Every section earns the next scroll.

---

## SECTION 1 — HERO SLIDESHOW

**SECTION USED:** `slideshow-v1.liquid`

**WHY THIS SECTION:**
The slideshow-v1 is the most powerful opening section in the theme — full-width, fade-transition, supports a text panel beside each slide image, and allows per-slide custom colors. Two slides gives a second chance to hook different customer types (pain relief seeker on slide 1, active recovery/athlete on slide 2) without feeling like a carousel nobody clicks.

---

### SETTINGS

```
Layout: full-width
Style: animation-1 (clean fade)
Style text: none-style-text
Heading tag: h1
Heading size: h0  (largest — this is the most viewed text on the site)
Image height: h-700 (desktop) / h-500 (mobile)
Text box position: center-left
Text alignment: text-start
Enable navigation arrows: ON
Enable pagination: ON
Auto-rotate: ON
Change slides speed: 6 seconds
Loop: ON
```

---

### SLIDE 1 — PRIMARY HERO

**DESKTOP IMAGE:**
> Wide lifestyle photograph. A woman sitting in a sunlit bedroom, the MediCup in her hand, pressed to her upper back. She is relaxed — eyes slightly closed, chin tilted up, the body language of pure relief. Morning light streaming through a window to her left. White linen bedding. Warm, aspirational but believable. Shot landscape, 2560×1400px minimum.
>
> The text panel will overlay the left side — so keep the subject center-right in the frame, with clear negative space on the left third of the image.

**MOBILE IMAGE:**
> Tighter crop of the same shot — woman from shoulders up, device visible on neck/shoulder, same warm lighting. Portrait orientation 800×1000px. Text overlays above her on the dark upper portion.

**SLIDE 1 COPY FIELDS:**
```
Preheading: TRUSTED BY 40,000+ CUSTOMERS

Heading: The At-Home Spa Treatment Your Body Has Been Begging For.

Subheading:
  <p>Professional vacuum therapy. Cordless. Rechargeable. $120 spa results — at home, on demand.</p>

Button label: Shop MediCup — Free Shipping
Button link: [product URL]
Button style: primary

Custom colors per slide: ON
Text color: #FFFFFF
Background (text panel): rgba(0,0,0,0)  (transparent — text over image)
```

---

### SLIDE 2 — ATHLETE/RECOVERY ANGLE

**DESKTOP IMAGE:**
> Wide lifestyle photograph. A man in gym clothes (fitted t-shirt, joggers) sitting on a weight bench in a gym or home gym setting. He's using the MediCup on his quad/thigh after a workout. Expression is focused and satisfied — not grimacing, not over-smiling. A water bottle and gym bag are blurred in the background. Darker, cooler tone than slide 1 — more energetic, less spa-like.
>
> Subject center-right, clear negative space on the left third for text.

**MOBILE IMAGE:**
> Close-up of hands holding the device against a muscle. The gym setting visible softly in the background. Portrait orientation.

**SLIDE 2 COPY FIELDS:**
```
Preheading: FOR ATHLETES & ACTIVE RECOVERY

Heading: Train Harder. Recover Faster. Wake Up Ready to Go Again.

Subheading:
  <p>The same vacuum therapy used in elite sports clinics — now in your hands, your schedule, your budget.</p>

Button label: Discover MediCup
Button link: [product URL]
Button style: light

Custom colors per slide: ON
Text color: #FFFFFF
Background (text panel): rgba(0,0,0,0)
```

---

## SECTION 2 — TRUST TICKER

**SECTION USED:** `marque.liquid`

**WHY THIS SECTION:**
Placed immediately below the hero with zero margin — it acts as a visual "seal" that validates the brand claim the hero just made. No dead white space between hero and first scroll.

---

### SETTINGS

```
Layout: full-width
Time: 20 seconds
Font size: h6
Custom colors: ON
Background: #1A1A2E  (deep navy)
Text color: #FFFFFF
Padding top: 14px
Padding bottom: 14px
Margin top: 0
Margin bottom: 0
```

### MARQUEE BLOCKS

> **No images needed in this section.** Text only.

```
Block 1: ★★★★★  Over 40,000 Happy Customers
Block 2: ⚡  5 Adjustable Suction Levels
Block 3: 🔒  30-Day Money-Back Guarantee
Block 4: 🚚  Free Shipping on All Orders
Block 5: 🏆  As Seen on TikTok · Loved by Physios
Block 6: 💆  Works on Back · Neck · Thighs · Glutes · Arms
```
*(Repeat all 6 a second time — the section renders two loops)*

---

## SECTION 3 — PRESS / "AS SEEN IN"

**SECTION USED:** `logo-bar.liquid`

**WHY THIS SECTION:**
Third-party credibility is the fastest trust shortcut in ecommerce. Logos from media outlets, publications, or notable mentions tell the customer: "other people have vetted this." Even if the customer doesn't recognise the outlet, the presence of logos creates authority. Placed before the product feature, it pre-qualifies the brand.

---

### SETTINGS

```
Preheading: AS SEEN IN
Heading: (leave blank — logos carry this section)
Subheading: (leave blank)
Columns desktop: 5
Columns tablet: 3
Columns mobile: 3
Heading alignment: text-center
Padding top: 40px
Padding bottom: 40px
```

### LOGO IMAGES (5 blocks)

> **Format:** PNG with transparent background. Greyscale/monochrome preferred — they look premium and cohesive. Width 160px, height auto.

**Block 1:**
> Logo of a health/wellness magazine or blog that featured or mentioned MediCup (e.g., Women's Health, Men's Health, Healthline).

**Block 2:**
> Logo of a physiotherapy association, health journal, or sports media brand.

**Block 3:**
> Logo of a notable TikTok creator, influencer collab, or media outlet.

**Block 4:**
> Logo of another publication, review site, or healthcare brand.

**Block 5:**
> Logo of a TV segment, podcast, or media appearance.

> **If you have no press yet:** Use logos of trusted platforms where MediCup is sold/reviewed (Amazon, Trustpilot, Google Reviews) OR replace this section entirely with a second `icon-with-text` row showing 5 trust icons (padlock, truck, star, shield, heart) with captions like "Secure Payment", "Free Delivery", "4.9 Stars", "Medical Grade", "Customer Loved."

---

## SECTION 4 — SOCIAL PROOF NUMBERS

**SECTION USED:** `counter.liquid`

**WHY THIS SECTION:**
The count-up animation stops the scroll and anchors trust with hard data before the customer reaches the product. Placed after press logos, the numbers feel more credible because they follow third-party validation.

---

### SETTINGS

```
Layout: container page-width
Style: style-v1
Preheading: THE NUMBERS
Heading: (leave blank)
Heading alignment: text-center
Custom colors: ON
Background: #F8F7F4
Text color: #1A1A2E
Enable parallax: ON
Background image: [upload — see photo direction below]
Parallax type: scale-opacity
Speed: 0.3
Padding top: 60px
Padding bottom: 60px
```

**BACKGROUND IMAGE:**
> A very dark, high-contrast close-up of healthy skin — a back, forearm, or shoulder. Shot tightly (macro lens feel). The parallax effect and scale-opacity will make this almost invisible — it reads as texture, not photography. The image should be dark enough that white/navy numbers sit on top without needing a text overlay.

### COUNTER BLOCKS (4 items)

```
Block 1:
  Number: 40000
  Info number: +
  Enable stars: OFF
  Heading: Customers Relieved

Block 2:
  Number: 4.9
  Info number: ★
  Enable stars: ON
  Heading: Average Rating

Block 3:
  Number: 90
  Info number: %
  Enable stars: OFF
  Heading: Report Results in Week 1

Block 4:
  Number: 30
  Info number: -Day
  Enable stars: OFF
  Heading: Returns Guarantee
```

---

## SECTION 5 — FEATURED PRODUCT

**SECTION USED:** `featured-product.liquid`

**WHY THIS SECTION:**
The featured product section renders the full product card — media gallery, variant picker, ATC button, price — directly on the homepage. This is the homepage's most powerful conversion tool: a customer who has been warmed up by the hero, trust ticker, press logos, and numbers can now add to cart WITHOUT leaving the homepage. Zero-click-to-purchase for warm traffic.

---

### SETTINGS

```
Product: [Select MediCup Massager from Shopify products]
Media size: large (image gets more weight)
Media position: left
Layout: container page-width

Custom colors: ON
Background: #FFFFFF

Preheading: OUR BESTSELLER
Heading: (leave blank — product title displays automatically)

Padding top: 80px
Padding bottom: 80px
```

### FEATURED PRODUCT IMAGES
> These are pulled automatically from the product's Shopify media gallery.
> Ensure your product has the following images uploaded in this order:

**Featured product image 1 (Hero):**
> Lifestyle — woman using it on her neck/back, warm bedroom setting. This is the first image the customer sees in the featured product card.

**Featured product image 2:**
> Studio — device alone on clean white background, front-facing. Premium product photography.

**Featured product image 3:**
> Close-up — suction head on skin, vacuum lift effect visible.

*(Same images as product page gallery — the featured product section displays them)*

---

## SECTION 6 — CORE BENEFIT PILLARS

**SECTION USED:** `icon-with-text-v1.liquid`

**WHY THIS SECTION:**
After the featured product ATC opportunity, this 3-column icon strip answers the customer's next question: "Why is this better than what I've already tried?" Three pillars — Relief, Recovery, Results — each with an icon and short copy. Scannable. On mobile it stacks cleanly. Sets up the deeper storytelling sections that follow.

---

### SETTINGS

```
Layout: container page-width
Preheading: WHY MEDICUP WORKS
Heading: Three Things No Foam Roller Can Do.
Subheading: (leave blank)
Heading size: h2
Heading alignment: text-center
Columns desktop: 3
Columns tablet: 3
Columns mobile: 1
Gutter: 4

Custom colors: ON
Background: #1A1A2E
Text color: #FFFFFF

Padding top: 80px
Padding bottom: 80px
```

### ICON BLOCKS (3 total)

> **Icons:** White line-art PNG, transparent background, 80×80px. Consistent style.

**Block 1:**
```
Icon image:
  Upload: A circular lift/suction icon OR cupping cup silhouette — white on transparent.
  Something that visually communicates "upward pull" or "lift".

Heading: Instant Tension Release

Subheading:
  <p>MediCup lifts the tissue — not compresses it. Vacuum therapy reaches into the fascia that foam rollers and massage guns physically cannot. Knots that have lived in your body for months dissolve in minutes.</p>
```

**Block 2:**
```
Icon image:
  Upload: A blood circulation / pulse wave icon — white, line art.
  Think: a heart with flowing arrows, or a wave representing blood flow.

Heading: Accelerated Recovery

Subheading:
  <p>The suction floods oxygen-starved muscles with fresh blood. DOMS is reduced. Inflammation is flushed. Athletes use this exact technology to cut their recovery time by days — not hours.</p>
```

**Block 3:**
```
Icon image:
  Upload: A star or results/checkmark icon — white, clean.
  Or a simple "before → after" arrow icon.

Heading: Visible Results Fast

Subheading:
  <p>90% of MediCup customers report feeling a difference within the first session. Consistent use over 7 days produces lasting changes in muscle flexibility, circulation, and daily comfort.</p>
```

---

## SECTION 7 — "WHO IS THIS FOR" STORY

**SECTION USED:** `image-with-text.liquid`

**WHY THIS SECTION:**
The homepage needs to do what a product page doesn't — help the customer self-identify. This image-with-text block directly names three customer types and makes each one feel seen. When a customer reads "This is for you if..." and then recognises themselves, conversion intent spikes.

---

### SETTINGS

```
Layout: container page-width
Image width: 50%
Image position: right (image_second: ON)
Image height: h-600
Style layout: style-1
Text alignment: text-start
Text alignment (mobile): text-start

Custom colors: ON
Background: #F8F7F4
Block background (content): #FFFFFF

Padding top: 60px
Padding bottom: 60px
```

### IMAGE (right side)

**Desktop + Mobile image:**
> A 3-panel lifestyle collage — or a single wide image that contains 3 people visible in the frame using the device in different settings:
> - A woman at a desk (neck/shoulder use)
> - A man post-workout (leg/calf use)
> - An older adult on a sofa (lower back use)
>
> If a 3-person image isn't available: Use one hero lifestyle image of the person who most represents your #1 customer (typically 30–50 year old woman, everyday tension). Warm, natural light. Relaxed expression.

### BLOCKS

**Block: `caption`**
```
Content: IS THIS FOR YOU?
```

**Block: `heading`**
```
Heading tag: h2
Heading size: h2
Content: You Don't Have to Keep Living With It.
```

**Block: `text`**
```
Content (richtext):
  <p><strong>MediCup is for you if:</strong></p>

  <p>✓ You sit at a desk and carry your tension in your neck, shoulders, or lower back</p>
  <p>✓ You work out and want to recover faster with less soreness</p>
  <p>✓ You've tried massage, heat pads, and foam rollers — and still feel the same</p>
  <p>✓ You want spa-quality treatment without $80–$120 appointment fees</p>
  <p>✓ You just want to feel good in your body again</p>

  <p>If any of those sound like you — this was made for you.</p>
```

**Block: `button`**
```
Button label: Get My MediCup — Free Shipping
Button link: [product URL]
Button style: primary
```

---

## SECTION 8 — VIDEO DEMO

**SECTION USED:** `video-with-text.liquid`

**WHY THIS SECTION:**
Video at this scroll depth — after the customer has been qualified — hits at maximum desire. They know what it is, they know it might be for them, now they need to SEE it. The video-with-text section plays inline (no popup). The content panel beside it anchors the outcome statement and carries a CTA.

---

### SETTINGS

```
Layout: container page-width
Image width: 60%
Image position: left (image_second: OFF)
Text alignment: text-start

Custom colors: ON
Background: #1A1A2E
Block background (content): transparent

Padding top: 80px
Padding bottom: 80px
```

### VIDEO

**Video file:**
> Your best product demo video (30–90 seconds). Ideal shot sequence:
> 1. Device picked up from a surface — beauty shot (3s)
> 2. Applied to upper back — suction pulling skin upward, visible (8s)
> 3. Slow glide along the muscle belly (10s)
> 4. Face of the person — eyes closed, expression of relief (5s)
> 5. Cut to 3 suction heads fanned out (3s)
> 6. Text on screen: "Feel the difference in 90 seconds." Logo end card.
>
> Film in natural warm light. Slightly warmer colour grade (+10 warmth in editing). Minimum 1080p.

**Video cover/poster image (shown before play button is clicked):**
> A frozen frame from the video showing the suction visibly pulling the skin — maximum visual impact before the click. This must be compelling enough to earn the play. Dark background, high contrast.

### BLOCKS

**Block: `caption`**
```
Content: WATCH IT WORK
```

**Block: `heading`**
```
Heading tag: h2
Heading size: h3
Content: See What Happens to Your Muscles in the First 90 Seconds.
```

**Block: `text`**
```
Content (richtext):
  <p>This is the part no other self-care tool can show you — the moment the fascia releases, blood rushes in, and everything unclenches.</p>
  <p>Watch 40,000 customers' favourite 90 seconds.</p>
```

**Block: `iconwithtext`** (3 rows)
```
Row 1:
  Icon: White lightning bolt PNG (40px)
  Heading: Level 1–5 suction — you control the depth

Row 2:
  Icon: White droplet/wave PNG (40px)
  Heading: Lymphatic drainage reduces puffiness & swelling

Row 3:
  Icon: White clock/timer PNG (40px)
  Heading: 90-minute cordless battery — no interruptions
```

**Block: `button`**
```
Button label: Shop Now — Free Shipping
Button link: [product URL]
Button style: light
```

---

## SECTION 9 — USE-CASE AUDIENCE CARDS

**SECTION USED:** `multicolumn.liquid`

**WHY THIS SECTION:**
The multicolumn section with 3 cards performs double duty here: it reinforces audience segmentation (the customer sees themselves) AND provides visual proof via lifestyle images. Each card represents one buyer persona — office worker, athlete, general wellness. The hover scale-image effect and card style create a premium editorial feel.

---

### SETTINGS

```
Layout: container page-width
Style: style-1
Preheading: BUILT FOR YOUR LIFE
Heading: One Device. Every Body. Every Day.
Subheading: (leave blank)
Heading size: h2
Heading alignment: text-center
Columns desktop: 3
Columns tablet: 3
Columns mobile: 1
Image width: 100%
Image height: h-400
Text alignment: text-center
Gutter: 4

Padding top: 60px
Padding bottom: 60px
```

### COLUMN BLOCKS (3 cards)

---

**Card 1 — The Desk Worker**

**Image:**
> Lifestyle. A woman at a standing desk or office chair, pausing her workday to use the MediCup on her neck/shoulder. Clean, bright home-office setting. Natural light. She looks calm — not stressed, mid-relief. The device is clearly visible and the suction is slightly visible on the skin.
>
> Shot portrait orientation to fill the card. Warm tones. Slightly elevated camera angle looking down at a slight angle.

**Copy:**
```
Preheading: FOR DESK WORKERS

Heading: "My neck finally stops hurting by 3pm."

Subheading:
  <p>If you spend hours hunched over a screen, MediCup targets the upper trap, neck, and shoulder tension that builds up every single day.</p>

Button label: Shop Now
Button link: [product URL]
Button style: primary
```

---

**Card 2 — The Athlete**

**Image:**
> Lifestyle. A man post-workout — gym clothes, towel around neck or nearby, sitting on a gym bench or gym floor using the MediCup on his quad or calf. Focused, confident, energised expression. Slightly darker, cooler tones than card 1 — athletic, not spa.
>
> The device clearly visible. Suction contact with skin. Shot portrait to fill card.

**Copy:**
```
Preheading: FOR ATHLETES

Heading: "I recover in half the time now."

Subheading:
  <p>Use MediCup post-session on legs, glutes, calves, and shoulders. Flush lactic acid, reduce DOMS, and wake up ready to go again.</p>

Button label: Shop Now
Button link: [product URL]
Button style: primary
```

---

**Card 3 — The Everyday User**

**Image:**
> Lifestyle. An older adult (50s–60s) seated comfortably in a living room armchair, using the MediCup on their lower back with a relaxed, deeply content expression. Warm, cosy home environment. Evening light. A book or cup of tea on the table beside them.
>
> This image represents the "everyday pain relief" buyer. Warm, intimate, believable. Portrait orientation.

**Copy:**
```
Preheading: FOR EVERYDAY RELIEF

Heading: "Finally something that actually works."

Subheading:
  <p>For chronic tightness, joint stiffness, and the aches that come with everyday life — MediCup gives you professional-grade relief without the appointment.</p>

Button label: Shop Now
Button link: [product URL]
Button style: primary
```

---

## SECTION 10 — TESTIMONIALS

**SECTION USED:** `quotes-v1.liquid`

**WHY THIS SECTION:**
The testimonial carousel hits at peak desire — after video, after use-case cards, the customer is now open to be convinced by people who have already made the decision they're considering. Quotes-v1 has avatar images, author name, and role — all the elements that make reviews feel real.

---

### SETTINGS

```
Layout: container page-width
Preheading: REAL PEOPLE. REAL RESULTS.
Heading: What Our Customers Say.
Subheading: (leave blank)
Heading size: h2
Heading alignment: text-center
Style slider: carousel (enable slider)
Text alignment: text-center

Custom colors: ON
Background: #F8F7F4
Text color: #1A1A2E

Padding top: 80px
Padding bottom: 80px
```

### QUOTE BLOCKS (6 total)

> **Avatar images:** Real, casual portrait photos. Not stock. Tight crop to face, 300×300px square. Diverse mix of ages, genders, ethnicities. Slightly different backgrounds per person — makes them feel individual, not fake.

**Block 1:**
```
Avatar: [Photo — woman, 30s, warm background]
Quote:
  <p>"I had a knot in my shoulder for THREE years. MediCup dissolved it in one session. I actually cried. I forgot what it felt like not to be in pain."</p>
Author: Sarah M.
Info: Verified Customer · London, UK
```

**Block 2:**
```
Avatar: [Photo — man, 30s, gym or neutral background]
Quote:
  <p>"As a PT I'm skeptical of everything. But my DOMS after heavy leg sessions is practically zero now. The whole team has one. It's not a gimmick — the science is real."</p>
Author: Jake R.
Info: Personal Trainer · Sydney, AU
```

**Block 3:**
```
Avatar: [Photo — woman, 40s, neutral home background]
Quote:
  <p>"My physio charges $120 a session. MediCup gives me the same result at home in 5 minutes. I've saved over $800 this year alone. Wish I'd found this sooner."</p>
Author: Priya T.
Info: Verified Customer · Toronto, CA
```

**Block 4:**
```
Avatar: [Photo — man, 40s, office or neutral setting]
Quote:
  <p>"Nine hours at a desk was destroying my neck. I'd tried everything. Two weeks with MediCup and I'm sleeping through the night for the first time in months."</p>
Author: David L.
Info: Software Engineer · New York, US
```

**Block 5:**
```
Avatar: [Photo — woman, 50s-60s, warm home setting]
Quote:
  <p>"My daughter bought me this and I thought it was silly. I used it once and messaged her immediately. I use it every single evening now. Absolute game changer."</p>
Author: Margaret W.
Info: Verified Customer · Dublin, IE
```

**Block 6:**
```
Avatar: [Photo — man, 30s, athletic setting]
Quote:
  <p>"I've tried every foam roller, gun, and heat pad. Nothing compares to suction therapy. It's the only thing that actually gets INTO the muscle. Worth ten times the price."</p>
Author: Marcus S.
Info: Marathon Runner · Berlin, DE
```

---

## SECTION 11 — URGENCY BANNER

**SECTION USED:** `banner-parallax.liquid`

**WHY THIS SECTION:**
The parallax banner at this scroll depth serves as a pattern interrupt — a full-width, full-bleed image with a strong promotional message that reactivates buying intent for customers who have been scrolling passively. The countdown timer feature (built into banner-parallax) creates scarcity without feeling manipulative when used honestly (real sale end dates).

---

### SETTINGS

```
Layout: full-width
Image height: h-450 (desktop) / h-350 (mobile)
Text box position: center (both axes)
Text alignment: text-center
Use overlay: ON
Overlay color: #000000
Overlay opacity: 0.45  (image shows through but text sits clean on top)
Enable parallax: ON
Speed: 0.4
Parallax type: scroll

Custom colors: ON
Background text panel: rgba(0,0,0,0)  (transparent)
Text color: #FFFFFF

Margin top: 0
Margin bottom: 0
```

**BACKGROUND IMAGE:**
> A wide, moody lifestyle photograph — someone lying face-down receiving a massage, OR hands applying the MediCup device to a back from above. Shot from overhead (bird's eye / flat lay angle). Dark exposure with warm skin tones glowing through. The darker the better — text must be readable on top.
>
> The parallax effect makes the image scroll at a different rate to the content — this creates a cinematic depth effect. The image should be wider than the viewport, 2560px+ minimum width.

**MOBILE IMAGE:**
> A vertical crop of the same image, or a separate portrait-orientation shot — the parallax effect does not always look correct on mobile, so having a mobile-specific image with the key visual (hands + device on back) centered in frame is important.

### COPY FIELDS

```
Preheading: LIMITED TIME OFFER

Heading: Free Shipping on All Orders — Today Only.

Heading 2: (leave blank, or use for secondary emphasis)

Subheading:
  <p>Join 40,000+ customers who chose to stop living with pain. Order today and get free tracked shipping on us.</p>

Button label: Claim Free Shipping →
Button link: [product URL]
Button style: light

Countdown timer:
  Enable: ON if running a real sale. Set to actual sale end date.
  Leave OFF if no active sale — never fake a countdown.
```

---

## SECTION 12 — TIKTOK WALL

**SECTION USED:** `tiktok.liquid`

**WHY THIS SECTION:**
At this scroll depth, the customer has seen the brand's own claims, numbers, video, and testimonials. Now they need to see strangers — unfiltered, unscripted, unbranded — validating the product on their own. TikTok embeds are the most credible UGC format because the platform branding signals authenticity. This section converts skeptics.

---

### SETTINGS

```
Layout: container page-width
Preheading: AS SEEN ON TIKTOK
Heading: The Internet Can't Stop Talking About Us.
Subheading: <p>Real customers. Real reactions. Zero scripts.</p>
Heading size: h2
Heading alignment: text-center
Columns desktop: 4
Columns tablet: 2
Gutter: 3

Button label: Follow Us @MediCup
Button link: [Your TikTok profile URL]

Padding top: 60px
Padding bottom: 60px
```

### TIKTOK BLOCKS

> **No images needed — TikTok embeds render automatically from the URL.**

```
Block 1: [Paste URL of your most-viewed organic TikTok]
Block 2: [Paste URL of a customer reaction/review TikTok]
Block 3: [Paste URL of a before/after or "wow" moment TikTok]
Block 4: [Paste URL of an influencer or tutorial TikTok]
```

> **Tip:** Your highest-performing TikTok should go in position 1 (top-left on desktop, first on mobile). The most emotional/surprising reaction video goes in position 2.

---

## SECTION 13 — FINAL EMOTIONAL CTA

**SECTION USED:** `rich-text.liquid`

**WHY THIS SECTION:**
The homepage needs a clear emotional close before the email capture. Rich-text with a dark background and large headline creates a cinematic pause — the equivalent of a final chapter before the call to action. It re-crystallizes the core promise in one powerful sentence.

---

### SETTINGS

```
Layout: container page-width
Style: style-1
Full width: OFF
Text alignment desktop: text-center
Text alignment mobile: text-center

Custom colors: ON
Background: #1A1A2E
Text color: #FFFFFF

Padding top: 100px
Padding bottom: 100px
```

**BACKGROUND IMAGE (optional):**
> Same as counter section — very dark skin texture or abstract dark texture. Barely visible. The text is the hero of this section.

### COPY FIELDS

```
Preheading: YOUR BODY DESERVES BETTER

Heading (richtext):
  <p>Stop Managing the Pain.<br>Start Ending It.</p>

Heading tag: h2
Heading size: h1  (go maximum — this is the emotional climax)

Subheading (richtext):
  <p>MediCup ships free. Arrives in 3–7 days. Backed by a 30-day money-back guarantee. There is no risk. There is only the version of you that stopped living with that ache.</p>

Button label: Order My MediCup Now →
Button link: [product URL]
Button style: light
```

---

## SECTION 14 — EMAIL CAPTURE

**SECTION USED:** `newsletter.liquid`

**WHY THIS SECTION:**
Email capture at the bottom of the homepage catches the 70–80% of visitors who don't buy on the first visit. An email is worth 5–10x more than a lost visitor — you can retarget, send abandon sequences, and offer discounts. The offer (10% off) removes the last barrier for fence-sitters.

---

### SETTINGS

```
Color scheme: Use your theme's dark scheme (if configured) OR enable custom colors via theme settings
Full width: ON (full-bleed background)

Padding top: 60px
Padding bottom: 60px
```

### BLOCKS

**Block: `heading`**
```
Heading: Get 10% Off Your First Order.
Heading size: h2
```

**Block: `paragraph`**
```
Text:
  Join 40,000+ customers already living pain-free. Subscribe for your welcome discount, plus exclusive wellness tips, new drops, and members-only offers.
```

**Block: `email_form`**
```
(This block renders the email input field and subscribe button automatically)
```

---

## COMPLETE VISUAL FLOW SUMMARY

| # | Section | BG Color | Mood | AIDA |
|---|---|---|---|---|
| 1 | slideshow-v1 | Image (dark overlay) | Aspirational / Cinematic | Attention |
| 2 | marque | Dark Navy #1A1A2E | Energetic / Trust | Attention |
| 3 | logo-bar | White #FFFFFF | Credible / Authoritative | Attention |
| 4 | counter | Warm Off-White #F8F7F4 | Scientific / Proof | Interest |
| 5 | featured-product | White #FFFFFF | Clean / Conversion-ready | Interest |
| 6 | icon-with-text-v1 | Dark Navy #1A1A2E | Premium / Confident | Interest |
| 7 | image-with-text | Warm Off-White #F8F7F4 | Empathetic / Relatable | Desire |
| 8 | video-with-text | Dark Navy #1A1A2E | Dramatic / Exciting | Desire |
| 9 | multicolumn | White #FFFFFF | Editorial / Lifestyle | Desire |
| 10 | quotes-v1 | Warm Off-White #F8F7F4 | Human / Trusting | Desire |
| 11 | banner-parallax | Image (dark overlay) | Urgent / Cinematic | Desire |
| 12 | tiktok | White #FFFFFF | Authentic / UGC | Desire |
| 13 | rich-text | Dark Navy #1A1A2E | Emotional / Climactic | Action |
| 14 | newsletter | Contrast scheme | Warm / Inviting | Action |

---

## ALL PHOTOS — QUICK REFERENCE

| Section | Image Slot | What to Shoot / Upload |
|---|---|---|
| Hero Slide 1 (desktop) | 2560×1400px | Woman using device on back, sunlit bedroom, warm tones, subject right-third |
| Hero Slide 1 (mobile) | 800×1000px | Tight crop: shoulders up, device on neck, warm light, text-space at top |
| Hero Slide 2 (desktop) | 2560×1400px | Man post-workout using device on quad, gym setting, cooler tones, subject right-third |
| Hero Slide 2 (mobile) | 800×1000px | Hands + device on muscle, gym BG soft blur |
| Counter BG | 2560×1200px | Dark macro close-up of skin — back, arm, or shoulder. Near-black exposure |
| Logo bar (×5) | 160px wide PNG | Greyscale media/press logos, transparent background |
| Featured product (auto) | Pulled from product gallery | Same images as product page hero gallery |
| Icon-with-text icons (×3) | 80×80px white PNG | Suction/lift icon · Pulse/blood flow icon · Star/results icon |
| Image-with-text | Portrait 800×1200px | 3 people in one frame OR single hero lifestyle — desk worker / athlete / older adult |
| Video cover/poster | 1920×1080px still | Frozen frame: suction visibly lifting skin, high contrast |
| Video file | MP4, 1080p min | 30–90s product demo — device → skin → suction → relief expression |
| Video icon ×3 | 40px white PNG | Lightning bolt · Droplet/wave · Clock/timer |
| Multicolumn card 1 | Portrait 600×800px | Woman at desk using device on neck, home office, warm tones |
| Multicolumn card 2 | Portrait 600×800px | Man post-workout using device on quad, gym setting, cooler tones |
| Multicolumn card 3 | Portrait 600×800px | Older adult in armchair using on lower back, warm evening home |
| Testimonial avatars (×6) | 300×300px square | Real casual portraits — not stock. Diverse ages/genders/ethnicities |
| Parallax banner | 2560×1400px | Overhead shot — hands applying device to someone's back. Dark, moody |
| Parallax banner mobile | 800×1100px | Cropped portrait version, device + back visible and centered |
| TikTok wall (×4) | Auto from URL | Paste your 4 best TikTok video URLs — no image upload needed |

---

## PHOTO STYLE GUIDE

### Colour Temperature
- **Lifestyle shots:** Warm (+15–20 warmth in editing). Golden hour if shooting outdoors.
- **Studio/product shots:** Neutral to slightly cool. Clean shadows.
- **Athlete/gym shots:** Cooler tone (+10 cool). More dramatic lighting.

### Lighting
- **Lifestyle:** Natural window light, diffused. Never on-camera flash.
- **Studio:** Softbox 45° from front-left. White reflector on right.
- **Dark/moody:** Single light source, strong shadow on one side.

### Backgrounds to AVOID
- Pure white for lifestyle shots (feels clinical)
- Busy, colourful, or patterned backgrounds (distracting)
- Stock photo settings (office boardrooms, fake "casual" setups)
- Any image where you can't clearly see the device in use

### What MUST be visible in every in-use shot
- The MediCup device clearly in frame
- The suction head making contact with skin
- An expression or body language that communicates relief/relaxation
- Natural, believable setting (bedroom, gym, living room)

---

*Built with AIDA copywriting framework. Structured for maximum homepage-to-product-page conversion flow.*
