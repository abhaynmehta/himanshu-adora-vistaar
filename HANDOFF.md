# Handoff: read this to pick up where the last session stopped (1 Dec 2026)

Start with `CLAUDE.md` (rules and people), then this file, then `context/next-steps.md`.

## Where things stand in one paragraph
- **Audits:** both accounts audited twice: from exports on 21 Nov, and live at settings level through the Meta API on 1 Dec.
- **Adora tracking:** pixel 2574 is connected to the ad account. The COD test order is still pending.
- **Vistaar plan:** sent to Himanshu (the edited version, with no numeric targets).
- **Both ad accounts have hit their account spending limit**, so nothing is delivering.
  - Old campaigns are still marked ACTIVE in both accounts: Adora 3 (on old pixel 1986), Vistaar 32.
  - They will restart the moment billing is fixed, so **pause them first, with Himanshu's OK.**
- **Launch** waits on: Adora creatives + test order + margins; Vistaar videos + prices + exact Bangalore locations + the lead caller.

## Do next (in order)
1. Send Himanshu the update. **Redrafted 2 Dec for both accounts' limits:** `conversations/chat-4_resume-billing-and-pauses.md` (also has Shipra's pause checklist).
2. With his OK: pause the old campaigns (Adora 3, Vistaar 32) and discard drafts.
3. Himanshu raises or removes both spending limits and tops up; he also completes "Verify who's behind your ads".
4. Adora: test order → Purchase visible on 2574 → 48-hour check.
5. Build the campaigns exactly as in the teardowns (§6 Adora, §5 Vistaar) once creatives arrive.
6. Propose tools to Himanshu: Judge.me, Razorpay Magic Checkout, Interakt/Wati (`research/Competitors_and_Tools_Dec2026.md`).

## Key numbers to remember
| | Adora | Vistaar |
|---|---|---|
| Account | 684251521142531 | 424916374700715 |
| Lifetime spend | ₹9,806 (limit reached) | ₹4,73,483 (limit reached) |
| Pixel for ads | 2574268983010338 (not 1986!) | 1933499037384795 (website, not installed); forms/WhatsApp need none |
| Best ever | Tulip bracelet post: ₹49 CPM, 6.19% link CTR, ₹13 per ATC (broad, all India) | Pre-wedding ₹43, Holi ₹69, wedding ₹103 (DMs); last 30 days: baby shower ₹247 |
| Worst / problem | 235 ATC → ~1 order (checkout leak); Dinner Date 0.28% CTR | Corporate ₹2,021/lead (last 30 days), ₹758 historically; FB Reels/Stories ₹2.6k for 0 leads |
| Budget | ₹30k/month | ₹30k/month (₹15k corporate + ₹15k social) |

## Access for the next session
- **Meta Ads (live read):** Composio `metaads` connection on Himanshu's Facebook login. Use it to pull fresh numbers. **Never change anything in an account without a human's OK.**
- **GitHub:** Composio `github` connection as abhaynmehta commits to this repo. Alternatively, install the Claude GitHub App on the repo so a cloud session can `git push`.
- **2 Dec note:** a Claude Code cloud session may not have the Composio Meta connector attached. Check before promising live numbers. The Shopify connector seen there was a different store, not Adora.
- **Meta Ad Library:** open it from a laptop; facebook.com wasn't reachable from the cloud session.

## File map for the 1 Dec work
| File | What |
|---|---|
| `audits/Adora_Campaign_Teardown_Dec2026.md` | Every Adora setting, ad set and ad; what worked and didn't; launch gates; build; kill/scale rules |
| `audits/Vistaar_Campaign_Teardown_Dec2026.md` | Same for Vistaar, including the last-30-day ads and placement/age breakdowns |
| `research/Competitors_and_Tools_Dec2026.md` | Competitors, simple plays, tools worth buying, Ad Library table to fill in |
| `context/next-steps.md` | Week-by-week roadmap |
| `conversations/chat-3_live-meta-api-teardown.md` | What happened in the 1 Dec chat; messages sent; plan-as-sent differences; draft message |

## Always
- Every message to Himanshu is from Abhay, first person, WhatsApp-short: done / next / need.
- After any work: add a dated row to `context/timeline.md`, update the brand file and `open-items.md`, and commit to `main`.
