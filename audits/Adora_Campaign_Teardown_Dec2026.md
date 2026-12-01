# Adora.style: campaign teardown, settings level (1 Dec 2026)

Internal working file. Not for forwarding to Himanshu as-is.

- **Sources:**
  - Live pull from the Meta Marketing API on 1 Dec 2026, ad account 684251521142531: every campaign, ad set, ad and creative, with insights for 1 Dec 2025 – 1 Dec 2026.
  - The 21 Nov audit (`Adora_Vistaar_Meta_Audit_Nov2026.md`) covers the export-level numbers.
- **What this file adds:** the settings behind those numbers, plus the problems the export couldn't show.

---

## 0. Account status right now (blocks everything)

| Check | Live value | What it means |
|---|---|---|
| Account spending limit | ₹9,806.15 | Lifetime spend is ₹9,806.17, so **the limit has been reached**. This is the "Payment error" on the open-items list. |
| Prepaid balance | ₹0.00 | Nothing to spend even after the limit is raised |
| Campaigns still set to ACTIVE | 3 (Ear Rings "piyush", 2 × "New Sales campaign") | ₹500 + ₹600 + ₹800 = **₹1,900/day queued** |
| Pixel on those 3 ad sets | **1986330325249643 (old dataset)** | Not 2574, which the ads should use since 30 Nov |
| Their optimisation event | Add to Cart / Content View | Not Purchase |

**Order of operations:** (1) pause these 3 campaigns → (2) Himanshu raises or removes the spending limit and tops up → (3) new campaigns are built on pixel 2574.
- If billing is fixed first, ₹1,900/day starts flowing into the old setup.
- Delivery stopped mid-Oct: only 4 impressions this quarter.

---

## 1. Structure at a glance

| # | Campaign | Ran | Spend | Objective → optimised for | Pixel | Ad sets | Verdict |
|---|---|---|---|---|---|---|---|
| 01 | VM – Adora – Awareness | 6–9 Feb | ₹620 | Awareness → Reach | — | 1 | Junk reach: 3.27 lakh impressions, 0.00% link CTR, ₹2 CPM |
| 02 | Sales – Metro Cities | 10–11 Feb | ₹1,287 | Sales → **Purchase** | 1986 | 4 | Purchase goal on a pixel that never received a Purchase |
| 03 | Sales – Metro Cities (copy) | 10 Feb | ₹304 | Sales → **Purchase** | 1986 | 3 | Same as 02, running alongside it, competing in the same auction |
| 04 | Holi Campaign | 2–4 Mar | ₹966 | Sales → **Purchase** | 1986 | 1 | Average clicks, 0 tracked results |
| 05 | New Sales (Dinner Date) | 2–4 Mar | ₹2,199 | Sales → **Purchase** | 1986 | 3 | Worst creative: 0.16–0.28% link CTR |
| — | New Sales campaign (A) | 14–18 Sep | ₹2,653 | Sales → Add to Cart | 1986 | 1 | 102 ATC at ₹26 each |
| — | New Sales campaign (B) | 14–18 Sep | ₹1,776 | Sales → Content View | 1986 | 1 | **Best ever:** 133 ATC at ₹13 each, 6.19% link CTR |
| — | Adora \| Ear Rngs \| piyush | 15 Oct | ₹0 | Sales → Add to Cart | 1986 | 1 | Never delivered (4 impressions) |
| | **Total** | **18 days** | **₹9,806** | | | 15 | **0 purchases tracked** |

> **Correction to the 21 Nov audit:** campaigns 02–05 **did** optimise for Purchase. They did it on pixel 1986, which never received a Purchase event, so Meta optimised blind. Then the September and October campaigns dropped the goal to Content View and Add to Cart. Either way, Meta never learned who buys.

---

## 2. Ad set settings: what was actually set

| Setting | What the API shows | Problem | Fix for relaunch |
|---|---|---|---|
| **Advantage+ audience** | ON for all 15 ad sets | Age, gender and interests become suggestions, not limits. Every ad set reads as age 18–65. | Turn it OFF for the first 4–6 weeks so women 22–45 is a hard control. Re-test later once purchase data exists. |
| **Gender** | Locked to women only on Ear Rings (which never ran); open on the other 14 | 59% of spend went to men (21 Nov audit) | Women only |
| **Age** | 18–65 everywhere | 18–24 had the worst CTR (0.22%); 55+ clicks look accidental | 22–45 |
| **Location** | 6 different set-ups: all India · 8 metros · "South" (KL, MH, KA, TN, TG) · 4 South states · 8 metros under an ad set named "Kolkata" | Nothing was held long enough to learn. The "(04) Open – Kolkata" ad set actually targets 8 metros, so its name is wrong. | One fixed geography (Delhi NCR + agreed Tier 1/2), kept for 6+ weeks |
| **Location type** | home + recent (+ "frequently in" on 4 ad sets) | "Recent" includes travellers passing through | People living in the location only |
| **Interests** | Either 24 stacked (cosmetics, nails, skincare, Forever 21, Myntra, handbags, fragrance…) or 3 broad (shopping, online shopping, fashion accessories), or none | With Advantage+ ON they did little. The 24-interest list mixes beauty, apparel and retail, which isn't a buyer signal. | Broad (no interests). Let the creative and the Purchase signal find buyers. |
| **Placements** | Feb: hand-picked list including right column, marketplace, search, notifications, in-stream. Sep A: Instagram only. Others: automatic. | Right column, search and notifications are poor placements for jewellery. Instagram-only cost 8× more (see §4). | Advantage+ placements, with native 9:16 + 4:5 assets |
| **Optimisation event** | Purchase (on a dead pixel) → Content View → Add to Cart | Never a working Purchase signal | **Purchase on pixel 2574**, only after the test order shows up |
| **Attribution** | 7-day click + 1-day view + **1-day engaged view** | Engaged-view credits video watchers who never clicked, so reported results look better than they are | 7-day click + 1-day view; read results on click-through |
| **Bid strategy** | Highest volume (lowest cost, no cap) everywhere | Right for this stage | Keep it. No cost caps until there are 50+ purchases. |
| **Budget** | ₹200–1,200/day, stopped after 1–4 days | Learning never finished (Meta needs ~50 results a week) | ₹700–1,000/day continuously |
| **Campaign creation** | Every campaign made with Meta's guided flow; default names ("New Sales campaign" ×2) | Duplicates and unclear names | Naming convention: `ADR_<obj>_<audience>_<geo>_<date>` |

---

## 3. Ads and creatives: what was actually live

| Ad | Type | Destination / CTA | Copy issue | Settings issue |
|---|---|---|---|---|
| **Video Ad 1** (Propose Day), in 6 ad sets | **Status post, no link, no CTA** | None: people could only go to the profile | Valentine's dates; website and IG written into the caption | Run inside **Sales** campaigns with no way to click through to buy |
| Video Ad 2 ("premium luxury vibe"), 6 ad sets | Video | Shop Now, but no link_url on the ad (uses the post) | Ends in SEO keyword stuffing ("adora style jewellery, premium jewellery brand, luxury eve…") | The same post copied into 6 ad sets, so they bid against each other |
| Dinner Date Essentials, 3 ad sets | Video | Shop Now | Phone number in the copy; "effortless luxury" with no price or offer | 3s hook rate 6–7%, the weakest in the account |
| Holi collection | Video | Shop Now | **Says "water-resistant durability"**, which the Creative Guide forbids (the Finish Promise excludes water damage) | — |
| Carousel (Valentine "send this to your man") | Carousel | Shop Now | Fine hook; Valentine's-only | 3s hook 0.4% |
| **New Sales ad A: tennis bracelet** (Sep) | Video (IG post) | Shop Now | **"DM us to order"** on a website-sales ad. Copy and goal contradict each other. | Multi-advertiser ads ON |
| **New Sales ad B: "Crystal Leaf Tulip Bracelet"** (Sep) | Existing post | Shop Now | Copy is just the product name | Multi-advertiser ads ON. **Still the best ad.** |
| Ear Rings ("piyush") | Image (IG post) | Shop Now → `/collections/earrings` (collection page, not a product page) | Generic ("Endless ways to style") | **Every Advantage+ creative enhancement ON**: image templates, touch-ups, brightness, animation, text changes, site extensions. Meta can change how the jewellery looks. Multi-advertiser ON. |
| New Awareness ad | Image | Shop Now | Valentine bracelet | Reach-optimised; 0.00% link CTR |

**On every ad:**
- No UTM parameters (`url_tags` empty everywhere), so GA4 and Shopify can't tell which ad sold.
- No price on screen and no offer, even though the site has a free gift + 10% and free shipping.

---

## 4. Performance by ad (1 Dec 2025 – 1 Dec 2026)

| Ad (ad set) | Spend | CPM | Link CTR | Cost per link click | 3s hook rate | Landing page views / link clicks | ATC | Cost / ATC |
|---|---|---|---|---|---|---|---|---|
| **Tulip bracelet** (Sep B: all India, 24 interests, all placements, Content View) | ₹1,776 | **₹49** | **6.19%** | **₹0.80** | **62.5%** | 72% | **133** | **₹13** |
| Tennis bracelet (Sep A: 8 metros, Instagram only, Add to Cart) | ₹2,653 | ₹408 | 3.58% | ₹11.40 | 32.3% | 97% | 102 | ₹26 |
| Video Ad 2 (Feb, Open – Metro) | ₹364 | ₹37 | 0.66% | ₹5.60 | 21.8% | 22% | 0 | — |
| Video Ad 2 (Feb, Open – South) | ₹334 | ₹29 | 0.60% | ₹4.90 | 20.0% | 0% | 0 | — |
| Video Ad 1 (Feb, Interest – Metro) | ₹369 | ₹67 | 0.53% | ₹12.70 | 15.6% | 14% | 0 | — |
| Holi collection | ₹966 | ₹32 | 0.50% | ₹6.40 | 16.4% | 0% | 0 | — |
| Dinner Date (Adset 3) | ₹1,977 | ₹34 | 0.28% | ₹12.10 | 7.3% | 0% | 0 | — |
| New Awareness ad | ₹620 | ₹2 | 0.00% | — | 1.6% | — | 0 | — |

### What went right
1. **Worn, real, single-product content beats polished brand video by about 10×.**
   - Tulip bracelet: 62.5% hook rate, 6.19% link CTR.
   - Dinner Date: 7% hook rate, 0.28% link CTR.
   - This matches the Creative Guide: "real and worn beats polished and staged".
2. **Broad, all-India, all-placement delivery was 8× cheaper to reach people** than metro + Instagram-only (₹49 vs ₹408 CPM) and gave half the cost per ATC (₹13 vs ₹26). Narrowing made it worse.
3. **When the site loaded, people added to cart.** 1,823 landing page views → 235 ATC (~13%) in September. There is buying interest at this price point.

### What went wrong
1. **There was no learning signal at any point.** The Purchase goal sat on a pixel with no purchases, and later campaigns used Content View or Add to Cart.
2. **235 add-to-carts → about 1 order** (store data, 21 Nov audit). **The leak is after the cart: the checkout and the website**, not the ads. More ad budget won't fix this. The website brief (reviews, trust icons, cart showing the full cost, speed) does.
3. **In Feb–Mar, 0–22% of link clicks became a page view.** The 12 MB homepage and the no-link status posts lost most paid clicks before the page loaded.
4. **Every campaign changed geography, creative and goal at once,** so no test can be read.
5. **Ads stopped after 1–4 days**, and September's best ad was switched off as its cost rose from ₹80 to ₹219 per 1,000 people instead of getting fresh creative.

---

## 5. What's needed end to end (Adora)

| Stage | Must be true before spending | Owner | Status 1 Dec |
|---|---|---|---|
| **Billing** | Spending limit raised or removed; prepaid topped up (₹30k/month = ~₹1,000/day) | Himanshu | ❌ |
| **Old campaigns** | The 3 ACTIVE campaigns on pixel 1986 paused (or archived) | Abhay, with Himanshu's OK | ❌ |
| **Tracking** | Test order shows Purchase on 2574 (Browser + Server, deduplicated). 48-hour Events Manager check. 1986 snippet removed from the theme. | Shipra / dev team | 2574 connected ✅, test order ❌ |
| **UTMs** | Default URL parameters on every ad: `utm_source=meta&utm_medium=paid&utm_campaign={{campaign.name}}&utm_content={{ad.name}}` | Shipra | ❌ |
| **Landing** | Ads go to **product pages** or a **combo landing page**, not the homepage or a collection. Page must load in under 3 s on 4G. | Dev team | Fix Guide sent ✅ |
| **Checkout trust** | Reviews and stars, COD visible, the full cost shown in the cart, return policy near ATC | Dev team | Fix Guide sent ✅ |
| **Offer** | ₹999–1,399 two-piece combos + free gift; the AOV target of ₹1,250–1,400 is what makes ads break even | Himanshu (margins!) | ❌ margins pending |
| **Creatives** | 4–6 assets: C1 worn reel, C2 creator/customer, C3 combo + price, C4 product + benefits (+ C5 gifting). 9:16 and 4:5. | Creative team | ❌ date pending |
| **Campaign build** | See §6 | Shipra | ready to build |
| **Reporting** | Weekly: spend, CPM, link CTR, cost per ATC, checkout rate, purchases, ROAS (Shopify-verified) | Abhay | — |

## 6. Relaunch build (when the gates above are green)

**Campaign 1: ADR_Sales_Prospecting** (~₹700/day ≈ ₹21k/month)
- **Optimise:** Purchase on pixel 2574. Highest volume. Attribution 7-day click + 1-day view.
- **One ad set:**
  - women, 22–45
  - Delhi NCR + agreed Tier 1/2, people living there
  - Advantage+ audience OFF; no interests
  - Advantage+ placements
- **Ads:** 4–6 different creatives in that ad set.
  - Advantage+ creative: only "standard enhancements" ON. Image templates, touch-ups and text generation OFF.
  - Multi-advertiser OFF.
  - Collab or customer posts run as **partnership ads**.
- **Run continuously.** No edits for the first 7 days except pausing an ad with 2× the target cost per ATC.

**Campaign 2: ADR_Testing** (~₹100/day ≈ ₹3k/month)
- New hooks against the current best ad, 2 at a time. Winners move into campaign 1.

**Campaign 3: ADR_Retargeting (on hold, ~₹6k/month)**
- Turn on once there are 1,000+ site visitors in 30 days. Use catalogue ads (catalogue 1625286592543763, already matched to 2574 at 82.8%) to reach product viewers and cart-adders from the last 14 days.

### Kill / scale rules (plain)
| After | If | Then |
|---|---|---|
| ₹300 spent on an ad | Link CTR under 1% | Pause it |
| ₹600 spent on an ad | Cost per ATC over ₹40 | Pause it |
| 7 days | Cost per purchase under ₹600 (check against margin) | Raise the budget 20% every 3 days |
| Frequency over 2.5, or CPM up 2× | — | Add a new creative; don't switch the campaign off |

The ₹600 is a placeholder. Set the real CPA ceiling once Himanshu shares the margin per piece.
