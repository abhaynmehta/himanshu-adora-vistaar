# Vistaar Events: full brain

## Snapshot
- **What they do:** corporate event shoots, a podcast studio, social events (weddings, birthdays), plus web design and SaaS under Vistaar Media. Meta's job here is **lead generation**, not ecommerce.
- **Ad budget:** ₹30k/month.
- **Ad account:** 424916374700715. It sat in Himanshu's personal ad account; we work through his login.
- **Website:** unknown. Ask Himanshu for the link and who manages it. vistaarevents.in is a different company (stand design, on Wix).
- **Careful:** the first Meta export we got (19–20 Nov) was from a **different account**. The real exports, v1 and v2 (Aug 2024 – 18 Nov 2026), are in `../data/`.

## Audit (Aug 2024 – Nov 2026)
Full tables: Part 1 of `../audits/Adora_Vistaar_Meta_Audit_Nov2026.md`.
- **Spend and structure:**
  - ₹4,58,839 spent across 104 campaigns; 61 of them ran 5 days or less.
  - **54% (₹2.47L) went to one campaign, "[02] VM – New – Leads"**, with 40+ ad sets mixing corporate, weddings, birthdays and festivals.
- **Corporate (the priority) is the costliest lead:** ₹758 per lead, 24 leads from ₹18,204.
- **About 30% of spend didn't go to customers:** hiring ads (~₹75k) and promotions of other events (~₹61k).
- **Narrow interests made reach expensive:** CPM ₹400–1,000, against ₹34–115 on broad targeting.
- **Winners (occasion-specific and WhatsApp/DM ads):**

  | Ad | Result |
  |---|---|
  | Pre-wedding | ₹43 per lead |
  | Holi | ₹69 per lead |
  | Birthday | ₹100 per lead |
  | Wedding | ₹103 per lead (83 leads) |
  | DM ads | ₹36 per chat |

- **Other gaps:** link CTR 0.38%; no record of which leads became bookings.

## Tracking
- **The ad account holds 5 datasets, all with 0 events in 28 days and no integrations:**
  - Vistaar Pixel 1933499037384795: **keep this one**
  - Vistaar Lead Management 1767841351085994: CRM lead stages for lead ads
  - Payment remainder WA 1393660569280747: WhatsApp payment reminders, not for ads
  - Conversions API Application 1947499366168394: auto-created, likely a duplicate
  - Conversions API Application 1297304395787486: auto-created, likely a duplicate
- Only 5 website leads were ever recorded (₹2,091).
- **Key point:** instant-form and click-to-WhatsApp/DM leads are counted inside Meta, so **no pixel is needed to launch.**
  - The pixel is only for website enquiries and retargeting: 1933… via the site platform's Meta integration, a Lead event on the thank-you page, plus CAPI.
  - Lead quality is handled through Leads Center stages (Contacted → Qualified → Quote sent → Booked).
  - Later, at around 200 leads a month, optimise on qualified leads via the Lead Management dataset.

## Himanshu's call notes (30 Nov 2026)
- He wants ad sets split so the CPL drops, with **corporate CPL reduction** as the main goal.
- **Corporate event types:** podcast, R&R (rewards and recognition: award nights for top employees), townhall (all-hands company meeting), product launches, HNI meets, founder meets, new inauguration/expansion, explainer videos.
- **Fastest to convert:** R&R, townhall, quarterly meets/parties, financial-year-end events.
- **His problem:** corporate leads look good quality but arrive without knowing what they want ("they don't know anything"), so the sales call has nothing to work with.

## Plan (doc: `../deliverables/Vistaar_Meta_Ads_Plan.md`, 30 Nov)

| Campaign | Ad set | Budget | Lead type |
|---|---|---|---|
| Corporate | **A. Team events:** R&R, townhall, quarterly meets, year-end and FY-end parties | ₹10,500 | Qualifying instant form |
| Corporate | **B. Brand moments:** launch, inauguration/expansion, HNI and founder meets | ₹4,500 | Qualifying instant form |
| Social events | Weddings and pre-wedding · birthdays and baby showers | ₹15,000 | WhatsApp / DM |

- **Targeting:** broad, ages 25–55, only the cities served. Run continuously.
- **Outside this budget:** hiring ads. Podcast and explainer videos are a later test.
- **Timing:** about 70% of the corporate budget goes to the fast converters. December parties and Jan–Mar FY-end are their season.
- **The qualifying form asks:** event type, company, team size (<50 / 50–200 / 200+), city, event month, budget range (optional), work email, phone.
  - Its intro screen shows "starting from ₹X".
  - Leads get a call within 15 minutes using a short script (still to be drafted).
- **Targets:** corporate CPL under ₹500 by week 6 (from ₹758). Social cost per chat ₹40–100.
- **Timeline:** live within 24 hours of getting creatives → weeks 1–2: website pixel and weak ads paused → weeks 3–4: budget shifted to the better ad set → week 6 target.

## What we need from Himanshu
- 5–10 corporate event clips (R&R, townhall, launch) and 2–3 social event reels
- Starting price per event type
- The cities they take events in
- Website link and who manages it
- Name of the person who calls leads

## Live account pull (1 Dec 2026)
Full detail: `../audits/Vistaar_Campaign_Teardown_Dec2026.md`.
- **Account spending limit reached** (₹4,73,483.08); ₹22 spent on 1 Dec, so delivery has stopped.
- **32 campaigns marked ACTIVE**; 6 spent in the last 30 days. Spend continued on the old structure: Jul ₹33k, Aug ₹35.9k, Sep ₹27.6k, Oct ₹36.3k, Nov ₹21.8k.
- **Last 30 days:**
  - ₹21,856 spent. Customer campaigns ₹20,492 → 44 leads (₹466).
  - **Corporate ₹6,063 → 3 leads (₹2,021).** Its targeting was 13 HR/event job titles in a 16 km pin, at CPM ₹449–765; 3 test ads got 0 leads.
  - Best: baby shower ₹247/lead (CPM ₹67), wedding ₹288.
  - Facebook Reels, Stories and in-stream: ₹2,638 for 0 leads. Instagram brought 95% of leads; IG Stories had the cheapest CPM (₹114).
- **Social ad sets share one 23-interest list** (interior design, banquet, founder, birthdays, MICE…), with Advantage+ audience ON and 2–3 km pins.
- **Ad issues:**
  - "Get offer" CTA with no offer.
  - A live ad's copy reads "Christmas marketing Campaign".
- **Himanshu's note: "location – Bangalore (exact locations)"**, so use pins. Widen them to 5–8 km on office clusters for corporate, and ask him for the list.
- **Messages sent 1 Dec:**
  - Launch on instant forms + WhatsApp first; the website enquiry page + pixel is optional, his call.
  - Both-account update.
  - Plan doc sent in its edited version (`../deliverables/original-files/Vistaar_Meta_Ads_Plan_SENT_v2.docx`).
