# Vistaar Events: campaign teardown, settings level (1 Dec 2026)

Internal working file. Not for forwarding to Himanshu as-is.

- **Sources:** live pull from the Meta Marketing API on 1 Dec 2026, ad account 424916374700715:
  - all 121 campaigns and their ad sets, with targeting and settings
  - ad-level insights for 2 Sep – 1 Dec 2026
  - monthly totals for Jun–Dec 2026
  - age/gender, region and placement breakdowns for the last 30 days
- **History:** the full Aug 2024 – Nov 2026 analysis is in `Adora_Vistaar_Meta_Audit_Nov2026.md`.

---

## 0. Account status right now

| Check | Live value | What it means |
|---|---|---|
| Account spending limit | ₹4,73,483.08 | Lifetime spend is ₹4,73,483.08, so **the limit has been reached**. Only ₹22 spent on 1 Dec, so delivery has stopped. |
| Balance due | ₹21.78 | Small amount owed |
| Campaigns marked ACTIVE | **32 of 121** | Only 6 spent in the last 30 days. The rest are "zombies": ad sets with end dates from 2024–2025, or schedules that ended. |
| Spend still running on the old setup | ₹21,856 in the last 30 days | The repo says "no ads live yet", but Himanshu's side was still running campaigns until the limit hit |

> **This changes the plan:** when Himanshu raises the limit, the old campaigns restart too, unless they are paused first. Same issue as Adora.

---

## 1. Last 6 months by month

| Month | Spend | Cost per 1,000 people reached | Form leads | DM chats |
|---|---|---|---|---|
| Jun 2026 | ₹5,702 | ₹154 | 54 | 2 |
| Jul 2026 | ₹32,987 | **₹417** | 148 | 36 |
| Aug 2026 | ₹35,869 | ₹94 | 86 | 97 |
| Sep 2026 | ₹27,648 | ₹218 | 329 | 177 |
| Oct 2026 | ₹36,269 | ₹166 | 85 | 133 |
| Nov 2026 | ₹21,834 | ₹210 | 115 | 61 |

- Lead counts **include hiring applicants**.
- Sep's 329 leads are mostly the cheap hiring forms, so these totals overstate customer leads.

---

## 2. What ran in the last 30 days

| Campaign | Spend | Leads | Cost per lead | What kind of leads |
|---|---|---|---|---|
| [02] VM – New – Leads | ₹14,429 | 41 (+35 DMs) | ₹352 | Customers (social events) |
| Vm- Corporate Shoot | ₹6,063 | 3 | **₹2,021** | Customers (corporate) |
| Videographers-Hiring-19/05/26 – Copy | ₹576 | 2 | ₹288 | Hiring |
| Video Editor Dec BLR | ₹373 | 50 | ₹7 | Hiring |
| Videographers-Hiring-19/05/26 | ₹271 | 16 | ₹17 | Hiring |
| photo editor | ₹143 | 3 | ₹48 | Hiring |
| **Customer campaigns only** | **₹20,492** | **44** | **₹466** | Corporate is 3 of the 44 |

### By ad
| Ad (ad set) | Spend | Leads | Cost per lead | Link CTR | Cost per 1,000 people | Call |
|---|---|---|---|---|---|---|
| baby shower (Seemanta) | ₹1,979 | 8 | **₹247** | 0.80% | **₹67** | Keep, scale |
| wedding ([29] One-day event) | ₹4,034 | 14 | ₹288 | 1.64% | ₹334 | Keep |
| Test – wedding ([29]) | ₹1,488 | 4 | ₹372 | 0.62% | ₹116 | Cut: weaker twin of "wedding" |
| Social Event (Bithday new) | ₹2,104 | 5 | ₹421 | 1.09% | ₹332 | Cut |
| birthday/wedding (event Shoot) | ₹4,414 | 10 | ₹441 | 1.41% | ₹339 | Cut |
| One-day event – Video Ad ([29]) | ₹410 | **0** | — | 0.50% | ₹107 | Cut |
| Corporate – New Leads ad | ₹5,285 | 3 | ₹1,762 | 1.22% | ₹449 | Cut |
| Corporate – 3 × "Test – New Leads ad" | ₹778 | **0** | — | 1.7–2.2% | **₹692–765** | Cut |

---

## 3. Settings: what was actually set

| Setting | What the API shows | Problem | Fix |
|---|---|---|---|
| **Structure** | One campaign ([02]) holds weddings, birthdays, baby showers, "one-day events", BTS and festivals. Corporate is a separate campaign with 1 ad set. | Meta can't learn what a good lead looks like for each service | Corporate campaign (2 ad sets: team events / brand moments) + social campaign. This is the 30 Nov plan; the data backs it. |
| **Audience: social** | One shared list of **23 interests** used in every social ad set: Interior design, Banquet, Business networking, Founder, Entrepreneurship, Concerts, MICE, Birthday cake, upcoming birthdays, anniversaries… | Corporate, luxury and party interests mixed. Advantage+ audience is ON, so they're only suggestions anyway. | Broad. Let the occasion-specific creative do the targeting. |
| **Audience: corporate** | **13 HR and event job titles** (Director of HR, HR Officer, Employee engagement, Event Planner…) in a 16 km radius | Job-title targeting is thin and expensive in India: ₹449–765 per 1,000 people, 3 leads from ₹6k | Broad 25–55 in the service cities, with **corporate-specific creative** (R&R, townhall). Qualify in the form, not the targeting. |
| **Geography** | Pins of **2–3 km radius** (5 pins around Indiranagar, Koramangala, Whitefield, etc.); event Shoot uses one 10 km pin | Tiny audiences, which pushes cost up. Seemanta, the cheapest ad, used 5 pins but on Instagram only. | **Himanshu's notes ask for "Bangalore (exact locations)"**, so keep pins but widen them. **Corporate:** 6–8 pins of **5–8 km** on the office clusters (ORR/Bellandur, Whitefield/ITPL, Manyata/Hebbal, Electronic City, Koramangala–HSR, MG Road/CBD). **Social:** the residential areas he names, also 5 km+. Keep the total audience above ~5 lakh, and get the exact list from him. |
| **Age / gender** | 25–65, both genders | Fine | Keep 25–55 for corporate; 22–45 for social |
| **Optimisation** | A mix: "Quality lead" on [29] One-day event, BTS and Corporate; plain "Leads" on event Shoot and Birthday | Not consistent; can't compare | Instant-form campaigns: optimise for **conversion leads** (via the Lead Management dataset) once Leads Center stages are in use; until then, "Leads" with a **higher-intent form** |
| **Placements** | Automatic, or Instagram only (Seemanta) | Last 30 days: **Facebook Reels, Stories and in-stream took ₹2,638 at ₹642–1,681 per 1,000 people for 0 leads** (12% of spend) | Keep automatic but check weekly; drop Facebook Reels and Stories if they stay at 0 leads after ₹1,000 |
| **Where leads came from** | Instagram feed 38 · Reels 37 · Stories 35 · Facebook feed 5 | Instagram drives 95% of leads; Instagram Stories is the cheapest (₹114 per 1,000) | Make every asset 9:16 first |
| **Call-to-action** | "Get offer" on the wedding and BTS ads, with **no offer in the ad**; "See details" on others | Promises something that isn't there | "Get quote" for corporate; "Send message" for social |
| **Copy** | Emotional and generic ("Every event happens once…"); "Bangalore Only" in one ad (good); an ad still live with the copy "Christmas marketing Campaign" (an internal note shown as ad text) | No price anchor and no specific deliverable | "From ₹X, with a highlight reel in 48 hrs". One occasion per ad. |
| **Hiring** | 10+ hiring campaigns in the same account, 53-interest audiences, some with end dates long gone but still "ACTIVE" | Hiring leads inflate the totals and confuse the CPL | Move to a separate account or label them; keep them out of the ₹30k |

### Audience in the last 30 days (all campaigns)
- Leads: men 25–34 = 46, men 18–24 = 28, women 25–34 = 12, women 35–44 = 4.
- The young male leads are mostly hiring applicants.
- Customer leads should be read **without hiring**. That needs the campaign split above.

---

## 4. What went right / wrong (in one place)

**Right**
- Occasion-specific social ads.
  - Last 30 days: baby shower ₹247, wedding ₹288.
  - Historically: pre-wedding ₹43, Holi ₹69, birthday ₹100 (all DMs).
- Instagram, especially Stories and Reels, brings 95% of leads.
- Hiring ads get applicants cheaply (₹7–17).

**Wrong**
- Corporate costs ₹2,021 per lead now, against ₹758 historically. Job-title targeting plus tiny pins made it expensive, and nothing in the ad screens or educates the lead.
- About 12% of spend went to Facebook Reels and Stories for 0 leads.
- 32 "active" campaigns, unpublished drafts, copies and tests make the account unreadable.
- No lead-to-booking data, so CPL can't be judged against revenue.
- The account spend limit has been hit, so everything has stopped.

---

## 5. What's needed end to end (Vistaar)

| Stage | Must be true before spending | Owner | Status 1 Dec |
|---|---|---|---|
| Billing | Spend limit raised or removed; balance cleared | Himanshu | ❌ |
| Clean-up | Old ACTIVE campaigns paused or archived (32 → 0) before billing is fixed; drafts discarded | Abhay with Himanshu's OK | ❌ |
| Inputs | 5–10 corporate clips, 2–3 social reels, starting prices, cities, website link, name of the lead caller | Himanshu | ❌ |
| Lead form | Higher-intent instant form: event type, team size, city, month, budget band, work email. Intro screen with "from ₹X". | Shipra | draft pending |
| WhatsApp | Social leads go to WhatsApp; quick replies ready (price list, portfolio link) | Himanshu's caller | ❌ |
| Lead stages | Leads Center: Contacted → Qualified → Quote sent → Booked, updated daily | Caller + Shipra | ❌ |
| Build | Corporate A (team events) ₹10.5k · Corporate B (brand moments) ₹4.5k · Social (WhatsApp) ₹15k | Shipra | plan ready ✅ |
| Website pixel | Pixel 1933499037384795 + Lead event + CAPI, once the site is known | Shipra / web person | ❌ |

### Kill / scale rules
| Campaign | Pause an ad when | Scale when |
|---|---|---|
| Corporate | ₹1,500 spent with 0 leads, or cost per lead above ₹1,000 after ₹3,000 | Cost per *qualified* lead under ₹800 for 7 days: +20% every 3 days |
| Social (WhatsApp) | ₹500 spent with fewer than 3 chats | Cost per chat under ₹100 for 7 days |
