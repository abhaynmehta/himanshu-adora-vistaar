# Himanshu job: Adora.style + Vistaar Events

This is the complete brain for the part-time Meta-ads job (Adora.style jewellery store + Vistaar Events lead gen). It holds every audit, plan, doc, decision and chat from 19 Nov 2026 onward.

**Any Claude: start with [`CLAUDE.md`](CLAUDE.md).**

## Use it on claude.ai (any account, personal or company)
1. Go to claude.ai → **Projects → Create project** (e.g. "Himanshu – Adora + Vistaar").
2. Copy the text inside [`PROJECT_INSTRUCTIONS.md`](PROJECT_INSTRUCTIONS.md) into the project's **Instructions**.
3. In **Project knowledge → + → GitHub**, connect your GitHub account the first time. Then pick this repo and select:
   - `CLAUDE.md`, `README.md` and the whole `context/` folder (always)
   - `deliverables/*.md` and `audits/Adora_Vistaar_Meta_Audit_Nov2026.md` (recommended)
   - `conversations/` only if the capacity bar allows. It's the full chat history and it's large.
4. Every new chat in that project then starts with the full context. After you push changes, click **Sync** in project knowledge.

For a one-off chat without a project, click **+ → Add from GitHub** in the chat box and pick the same files.

Claude Code: clone the repo and run `claude` inside it. `CLAUDE.md` loads automatically.

## Layout
```
CLAUDE.md                 rules, people, file map (read first)
PROJECT_INSTRUCTIONS.md   paste into a claude.ai Project
context/                  engagement, adora, vistaar, timeline, open-items, lessons, next-steps
audits/                   full Meta audit (Nov) + settings-level teardowns from the live API (Dec)
research/                 competitors, simple plays, tools worth buying
deliverables/             every doc sent to Himanshu or his teams, as text (+ original .docx)
data/                     raw Meta exports (xlsx) + Himanshu's bestseller sheet
conversations/            full chat history with Claude (user + Claude text, no tool logs)
```

## Keep it updated
After any work: add a dated row to `context/timeline.md`, update the brand file and `open-items.md`, then commit and push. In claude.ai you can ask Claude to "write the timeline row and the file updates for today" and paste the result in.
