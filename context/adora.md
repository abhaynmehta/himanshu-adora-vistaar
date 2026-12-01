# Adora.style: full brain

## Snapshot
- **What it is:** a new artificial (fashion) jewellery D2C brand on Shopify (adora.style). Sells only on the website: no FB/IG Shop, no live orders right now, no developer on the store day to day.
- **Audience:** fashion-forward and working women, ages 18–30 and 25–45. Women 25–34 performed best.
- **Range:** about 65 products on the site (144 in the catalogue). Deep in waist chains and arm cuffs (bajuband). Claims anti-tarnish, skin-friendly and free shipping; the site offers a free gift and 10%.
- **Store numbers (Nov 2026):** 7 real orders, ₹5,375 lifetime, AOV about ₹768, mostly single items. Homepage about 12 MB and about 11.8 s to fully load.

## IDs (no credentials, ever)
| Thing | ID |
|---|---|
| Ad account "Adora Style" | 684251521142531 |
| Business portfolio holding it (named **"Podcast Studio"**) | 1219528572403380 |
| **Pixel the ads now use:** "Adora Accessories's pixel" (Shopify Pixel + CAPI) | **2574268983010338** |
| Old dataset "Adora Style Dataset" (no longer the ads' pixel) | 1986330325249643 |
| Business "Adora Accessories" (owns the FB Page, IG and an empty "Tasha Label" ad account) | 1241295320717525 |
| Catalogue (144 products) | 1625286592543763 |
| Shopify store handle | adora-style-2 |

## Audit findings (19–21 Nov 2026)
Full detail: `../audits/Adora_Vistaar_Meta_Audit_Nov2026.md` and the PDF.
- **Spend:** ₹9,806 between Feb and Oct 2026. Ads ran only 18 days in total. **0 purchases ever tracked.** The ROAS in the Meta export is fake, because it was computed on product-view value.
- **Wrong goal:** campaigns never optimised for Purchase (reach → views → add to cart only).
- **Location changed every campaign:** all India → 8 metros → "South" → Kolkata only → 4 South states.
- **Vague targeting:**
  - 20+ lifestyle interests in one ad set (cosmetics, nails, skincare, Myntra…) with Advantage+ audience ON, so interests, age and gender were only suggestions.
  - Gender never locked, so **59% of spend went to men.**
- **Messy structure:**
  - Same creative copied into 3 ad sets; duplicate campaigns; overlapping interest and open ad sets.
  - Multi-advertiser ads ON.
  - One creative auto-stretched into 7 sizes.
  - Collab post not run as a partnership ad.
  - No UTMs.
- **Stop-start:** ads ran a few days and stopped, so Meta never finished learning.
- **Signal worth keeping:**
  - The Sep campaign got 5.8% link CTR at ₹1.80 a click and 235 add-to-carts, but only about 1 order.
  - Organic reels and collab posts were the best creatives. The most polished video ("Dinner…") got 0.27% CTR.
- **Tracking (as found):**
  - Dataset 1986 got PageView/ViewContent/AddToCart but never Purchase.
  - An InitiateCheckout event added by hand on 16 Oct died around 30 Oct.
  - GA4 counts add_to_cart twice. Match quality 6.1.
  - An unknown 2nd pixel (2574) was on the site.

## The pixel saga (why it took days) and where it stands
1. **21 Nov:**
   - Events Manager showed Pixel and CAPI both connected, but integration "Multiple" on every event and events near zero since about 3 Nov.
   - Shopify had the Facebook & Instagram app installed (Server + Web, Optimized). The 19 Nov audit wrongly said it wasn't; this was corrected.
   - There was also a hand-made custom pixel, "Meta Purchase Events": browser-only fbq on 1986, firing ViewContent, AddToCart, InitiateCheckout, Purchase and Search, with no matching event IDs, so it duplicated the app's events.
2. **Root cause:**
   - The Shopify FB&IG app sends Pixel + CAPI (including Purchase) to **Adora Accessories's pixel 2574**, which sits in a different business.
   - The ad account sat on **1986**, in "Podcast Studio".
   - So the ads never saw the store's real purchase data.
   - Dataset 1986 was also polluted by developer test hosts (localhost, a trycloudflare tunnel, 127.0.0.1, workers.dev, an old myshopify domain).
3. **23 Nov, trying to point the app at 1986:**
   - The app only lists Adora Accessories datasets, and sharing 1986 into Accessories didn't make it appear.
   - Pixel 2574 turned out to be strong: PageView/ViewContent/ATC/Search/InitiateCheckout via Browser + Server, EMQ about 4.4.
   - Reverse route: Accessories can't assign partners yet ("new business"), and sharing the ad account failed. The real cause was a Meta "Verify account" check on Himanshu's login, so we paused for his OK.
4. **30 Nov, with Himanshu's SMS code:**
   - The Adora Style ad account was shared to Adora Accessories as a partner (manage campaigns, view performance, Creative Hub).
   - **Pixel 2574 connected to ad account 684251521142531. Ads use 2574 from now on.**
   - Custom pixel "Meta Purchase Events" disconnected (stays saved and can be reconnected).
   - Data Advisor test: 2574 fires PageView, ViewContent, AddToCart and SubscribedButtonClick ✅. Catalogue connected to 2574 with an 82.8% match.
   - 1986 still fires 5 events, likely old fbq code in the theme. This is harmless to ads; the website team should remove it.
5. **Still to do:**
   - A test order (tell Himanshu first; COD; confirm Purchase on 2574 in Data Advisor/Events Manager; then cancel the order).
   - A 48-hour Events Manager check.
   - Later: set an allow-list on the dataset (adora.style only).

## Relaunch plan (₹30k/month)
- **Prospecting, about ₹21k:**
  - Women 22–45, locked. Purchase objective.
  - Delhi NCR (Delhi, Noida, Gurgaon, Ghaziabad, Faridabad) + Tier 1/2. Broad, with 4–6 different creatives in ONE ad set.
  - Ask Himanshu to confirm the locations.
- **Retargeting, about ₹6k:** questioned on 21 Nov. The audience is tiny, so hold it until traffic builds.
- **Testing, about ₹3k.**
- **What to advertise:** ads go to product pages. Push the ₹999–1,399 two-item combos with the free gift (raises AOV).
- **Pace:** run continuously. Expect stable results in 6–8 weeks.
- **Launch gate:** a successful test order plus 4–6 creatives from his team.

## What his teams were given
| Doc (in `../deliverables/`) | For | Gist |
|---|---|---|
| `Adora_Vistaar_Audit.md` (21–22 Nov) | Himanshu | Findings from both accounts, website review with screenshots, what we need, next steps |
| `Adora_Website_SEO_Creative_Brief.md` (24 Nov) | Website team | 7 fixes, each shown as "Adora now / we want this": colour-matched photos, reviews/stars, visible trust icons, a clear sticky ATC, filled "You may also like", a cart showing offers and full cost, speed. Plus "don't touch tracking", SEO fixes and a creative brief with reference ads from Mia by Tanishq, Palmonas, Kushals and Accessorize |
| `Adora_Website_SEO_Fix_Guide.md` (25 Nov) | Dev team | The same fixes as a now / change / where / why / done-when checklist, plus SEO |
| `Adora_Ad_Creative_Guide.md` (25 Nov) | Creative team | 6 creative types: C1 worn-on-body reel, C2 creator/customer reel (collab ad), C3 combo/offer, C4 product + benefits, C5 gifting/occasion, C6 saree/lehenga styling test. Plus say/don't-say, Ad Library references, formats, checklist |
| `../data/Adora_Bestseller_Action_Sheet_from_Himanshu.md` | From Himanshu's side | 65 products in tiers: A Hero (15, spend ad money), B Support (22), C Long tail (28) |

## Open asks to Himanshu
- The "Payment error" on the ad account
- Margin per piece, top 5 bestsellers, OK on the combos
- Who "Piyush" is; who left unpublished edits on "New Sales ad"
- Is the Adora Accessories pixel used anywhere else (now moot; we use it)
- Locations to target; the creative delivery date

## Live account pull (1 Dec 2026)
Full detail: `../audits/Adora_Campaign_Teardown_Dec2026.md`.
- **"Payment error" = account spending limit reached:** ₹9,806.15 limit vs ₹9,806.17 spent, with a prepaid balance of ₹0. Delivery has been stopped since mid-Oct.
- **3 campaigns are still ACTIVE** (Ear Rings "piyush", 2 × New Sales), ₹1,900/day in total. They run on **old pixel 1986**, optimise for ATC/Content View and have no gender lock (except Ear Rings). **Pause them before billing is fixed.**
- **Correction to the 21 Nov audit:** Feb–Mar campaigns did optimise for Purchase, but on pixel 1986, which never got a Purchase event. Ear Rings did lock women only, but it never delivered.
- **Settings found on every ad set:**
  - Advantage+ audience ON (so age, gender and interests were only suggestions)
  - location type includes "recent" (travellers)
  - attribution includes 1-day engaged view
  - no UTMs on any ad
- **Ads:**
  - "Propose Day" status posts with **no link or CTA** ran in Sales campaigns.
  - The tennis bracelet ad said "DM us to order" on a website-sales ad.
  - The Holi copy claims "water-resistant", which the Creative Guide bans.
  - Ear Rings had every Advantage+ creative enhancement ON (templates, touch-ups) and went to a collection page.
  - Multi-advertiser was ON for the Sep and Oct ads.
- **Best ever: "Crystal Leaf Tulip Bracelet"** (Sep): all-India broad, all placements, ₹49 CPM, 6.19% link CTR, ₹0.80 per click, 62.5% 3s hook, 133 ATC at ₹13.
  - The Instagram-only 8-metro twin cost ₹408 CPM and ₹26 per ATC. **Broad beat narrow by 8× on CPM.**
- **235 ATC → ~1 order:** the leak is checkout and the website, not the ads.
