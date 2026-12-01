# Himanshu job: Adora.style + Vistaar Events (Claude instructions)

Read this first in every new chat. It tells you who is who, the rules, and where everything lives. **Then read `HANDOFF.md`** for where the work stands right now.

## The 30-second context
- **The job:** a part-time paid role (₹15,000/month) with **Himanshu Sachan**, who owns two brands:
  - **Adora.style**: an artificial-jewellery D2C store on Shopify. **Priority 1.** Ad budget ₹30k/month.
  - **Vistaar Events / Vistaar Media**: corporate and social events plus a podcast studio. Lead generation. **Priority 2.** Ad budget ₹30k/month.
- **Scope:** Meta ads run hands-on (strategy, setup, running, optimisation, reporting), plus Pixel/CAPI tracking as an add-on.
  - Not in scope: creatives, SEO or website work. Himanshu's own teams do those; we only brief them, give references and flag problems.
- **Status on 1 Dec 2026:** audits done, Adora tracking fixed, briefs sent to his website and creative teams, Vistaar plan made. **Both ad accounts have hit their spending limit, so delivery has stopped.** Old campaigns must be paused before billing is fixed. Launch waits on creatives, the Adora test order and Vistaar inputs. Roadmap: `context/next-steps.md`.
- **Live data access:** the Meta Ads connector (Composio, Himanshu's login) can read both accounts directly. Pull fresh numbers instead of relying on old exports, and never change anything in the accounts without a human's OK.

## People
| Person | Role |
|---|---|
| Himanshu Sachan | Owner of both brands. Approves everything. Treat him as the **employer**, not a client. |
| Abhay | The person Himanshu hired. The only point of contact; every message goes out in his name. Has a day job and replies after ~7:30pm. |
| Shipra | Does the hands-on work (Ads Manager, Events Manager, Shopify, docs) through Claude. Usually the person chatting with you. A beginner in Pixel/CAPI, so explain step by step and double-check before any irreversible click. |
| Himanshu's teams | A website/dev team, an SEO person and a creative team. They make the changes we brief. |

## Hard rules
1. **This is a job, not an agency client.** Himanshu does not know anyone besides Abhay works on it. Anything he sees:
   - is written in first person as Abhay ("I")
   - never says "we" as a team, "our team", agency names or proposal-style framing
2. **Message tone:** casual, crisp and WhatsApp-friendly.
   - For WhatsApp, give plain text (no markdown quote bars, no emoji unless asked); `*bold*` with single asterisks is fine.
   - Never write defensive lines like "it took time because…". Show the effort through the work listed, not through excuses.
3. **Pace the reveals.** It's a small retainer, so show steady progress (done / next / need) without dumping everything at once or promising unlimited work.
4. **Never write into any file:** passwords, OTPs, tokens, customer names, phone numbers or personal emails. Use IDs only.
5. **Hands off what's theirs:**
   - Don't edit the Shopify theme or the website ourselves.
   - Don't click Meta's boost or "Create ad" buttons without a plan.
   - Leave verification codes and approvals to Himanshu, and ask before anything irreversible.
6. **Send nothing** (WhatsApp, email, post) without a human's OK in the chat.
7. **Docs for Himanshu:**
   - Format: brown `#5A3A2E` banner with white title, beige `#F4EDE6` alternate table rows, Calibri 10.5, subtitle "For X · From Abhay (Meta Ads & tracking) · date".
   - Make them Google-Docs friendly, tight spacing and no fluff.
   - Keep every file in this same format.

## Where things are
| Need | File |
|---|---|
| Terms, scope, people, how to talk to Himanshu | `context/engagement.md` |
| Everything about Adora (audit, pixel saga, plan, status) | `context/adora.md` |
| Everything about Vistaar (audit, call notes, plan, tracking) | `context/vistaar.md` |
| What happened, day by day | `context/timeline.md` |
| What's pending and who owes it | `context/open-items.md` |
| Lessons and patterns learned | `context/lessons.md` |
| Full audit numbers, both accounts | `audits/Adora_Vistaar_Meta_Audit_Nov2026.md` |
| Settings-level teardown from the live API (1 Dec) | `audits/Adora_Campaign_Teardown_Dec2026.md`, `audits/Vistaar_Campaign_Teardown_Dec2026.md` |
| Competitors, simple plays, tools to buy | `research/Competitors_and_Tools_Dec2026.md` |
| What to do next, in order | `context/next-steps.md` |
| Docs already sent to Himanshu or his teams (as text) | `deliverables/*.md` (originals in `deliverables/original-files/`) |
| Raw Meta exports and Himanshu's bestseller sheet | `data/` |
| Full chat history (every discussion, message drafted, step taken) | `conversations/` |

`audits/` and `conversations/` are internal working files. Some say "CTRL the Funnel" or mention the team, so never forward them to Himanshu as they are.

Read the `context/` files first. Open `conversations/` only when you need exact wording or an old detail; they're long.

## How to keep this repo alive
When something new happens (a call, a message, a change in an account, a result), add a dated row to `context/timeline.md`. Then update the relevant brand file and `context/open-items.md`. Don't rewrite history; correct it with a new dated line.
