Adora.style + Vistaar Events: Audit, Website Review & Plan Ahead

## 1. Snapshot

|  |  |  |
| --- | --- | --- |
|  | Adora.style | Vistaar Events |
| Spend to date | ₹9,806 (Dec 2025 – Nov 2026) | ₹4,58,839 (Aug 2024 – Nov 2026) |
| Campaigns | 7, ads ran only 18 days | 104, of which 61 ran 5 days or less |
| Main result | 235 add-to-carts, 0 purchases recorded by Meta | ~4,370 form leads + ~1,900 DMs |
| Core problem | Meta never received sales data | One campaign mixing every service |
| Budget from now | ₹30k / month | ₹30k / month (₹15k corporate + ₹15k social events) |

## 2. Adora.style: Meta account findings

**What went wrong**

* **235 add-to-carts (September campaign), but Meta recorded 0 purchases.** Only 3–4 orders came through on the store, and none reached Meta, so it optimised for browsers, not buyers.
* **Never optimised for Purchase.** Goals moved from reach → product views → add to cart.
* **1 campaign, 3 ad sets, the same creative in all 3.** The ad sets competed with each other for the same people, and there was nothing to test.
* **Location changed every campaign** (India → 8 metros → South → Kolkata → 4 South states). Meta restarted learning each time.
* **Gender never locked, Advantage+ audience on.** 59% of spend went to men.
* **Stop-start delivery.** Ads ran 1–4 days and were switched off before Meta could learn.

**What worked**

* **September campaign (existing posts): 5.8% CTR, ₹1.80 per click.** The best of the account.
* **Women 25–34: ₹11 per add-to-cart.** The best audience.
* **Real reels and collab posts beat produced videos.**

## 3. Vistaar Events: Meta account findings

**What went wrong**

* **54% of spend (₹2.47L) went into one campaign** with 40+ ad sets mixing corporate, weddings, birthdays, baby showers and festivals. Meta couldn't learn what a good lead looks like.
* **30% of spend didn't go to customers:** hiring ads (₹75k) and other events and brands promotions (₹61k).
* **Corporate, the priority, is the most expensive lead:** ₹758 per lead, only 24 leads.
* **Cost to reach people rose 5x** (CPM ₹28 → ₹150) as targeting narrowed.
* **No lead-to-booking tracking.** It's unclear which leads turned into business.

**What worked**

* **Occasion ads:** wedding shoot 83 leads at ₹103, pre-wedding ₹43, birthday ~₹100.
* **WhatsApp/DM ads:** ₹36 per conversation, cheaper than lead forms.
* **Video beat statics. Broad audiences beat narrow interests.**

## 4. Pixel & tracking (Adora): root cause found

|  |  |  |
| --- | --- | --- |
|  | Pixel | What it does |
|  | Adora Accessories (old) | Shopify sends all store data **including sales** here. No ads use it. |
|  | Adora Style (current) | The ads run on this one, but it only gets a manually added, browser-only copy (duplicates, no sales from the server) |
|  | Junk sources | Test sites and an external site send events into the Adora Style pixel |

**Fix: ready by 24 Nov**

* Move Shopify's Facebook integration (Pixel + Conversions API) to the Adora Style pixel
* Switch off the duplicate pixel
* Live test order to confirm Purchase is tracked
* Lock the pixel to adora.style only
* Then all campaigns optimise for **Purchase**

## 5. Website review: what will hurt the ads

![](data:image/jpeg;base64...)

*Left: homepage first screen. Middle: product page. Right: lower product page.*

* **Homepage first screen shows no product or price.** Ad traffic will land on product and collection pages, not the homepage. The homepage is also heavy (12 MB); earlier, 60% of ad clicks never reached a product page.
* **Offers are scattered in a moving bar** (free gift above ₹999, 10% off above ₹1,999, free shipping, COD ₹47 fee). People miss them. One clear offer works better.
* **Product photo doesn't match the selected colour.** "Gold" is selected, but the photo shows silver. That's an instant trust break.
* **No on-model photo first.** For jewellery, the first image should show it being worn.
* **Add to cart is below the first screen** on mobile.
* **"Be the first to write a review"** on product pages, and **"You may also like" loads empty.** No social proof, and no second-item suggestion.

![](data:image/jpeg;base64...)

*Left: cart. Right: checkout.*

* **Cart doesn't push the offers.** There's no combo suggestion. That's the easiest way to lift order value.
* **Shipping cost appears only after the full address is entered.** Surprise costs at checkout cause drop-offs.
* **Long checkout form** (10+ fields, then a payment redirect). A one-tap checkout with pre-filled phone and address would cut drop-offs.

**Website fixes, in priority order**

1. Match product photos to colour variants, with an on-model photo first
2. Add reviews (Judge.me is already installed, it just needs reviews imported or requested) and fix "You may also like"
3. Show shipping and COD charges on the product page
4. Lighter homepage; loading slowly, ads will link straight to product and collection pages

## 6. What I need from you

|  |  |  |
| --- | --- | --- |
| Need | For | By |
| Creatives, Adora: 4–6 to launch + 3–4 backups ready | Launch, plus replacing weak creatives within 3–4 days | Mon 23 Nov |
| Creatives, Vistaar: 3–4 to launch + 2–3 backups (corporate event footage, testimonials, past events) | Launch, plus quick swaps | Mon 23 Nov |
| 2–3 fresh creatives every week for both brands | Keeping ads from fatiguing | Ongoing |
| Adora bestsellers, margin per piece, OK on ₹999–1,399 combos | Offer and budget decisions | This week |
| Target cities for Adora (Delhi NCR + which others) | Locations | This week |
| Website fixes from section 5 | Conversion rate | Next 1–2 weeks |
| Lead handling: who calls the leads, how quickly, and which WhatsApp number to use. | Lead Quality |  |
| A simple lead sheet (lead → called → booked) | Launch and lead quality | Before launch |
| Payment method check on the Adora ad account | Uninterrupted delivery | Before launch |

* **Campaign**: What has to be launched next?
* **Locations: Adora** (what locations to target and prioritise)
* **Lead quality:** the minimum budget or event size you take, so I can screen out small enquiries in the form.
* **Lead handling:** who calls the leads, how quickly, and which WhatsApp number to use.

## 7. My next steps

|  |  |
| --- | --- |
| When | What |
| By 24 Nov | Pixel + Conversions API live on the Adora Style pixel, test order verified |
| After creatives | **Adora:** one campaign, one ad set, women, chosen cities, 3-4 creatives competing (no duplicate ad sets), optimising for Purchase, ₹30k/month |
| After creatives | **Vistaar:** Corporate campaign (₹15k) + Social events campaign (₹15k), lead forms + WhatsApp, hiring ads kept out of this budget |
| Every 3–4 days | Review each creative; swap a weak one with a backup straight away |
| Expectation | First signals in 1–2 weeks; steady, scalable results in 5-7 weeks |
