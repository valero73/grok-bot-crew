# Roles

Summaries of each bot's job as of December 2026. "Why" is the reason the seat exists as its own bot instead of one do-everything bot.

## Primary router: Grok Bot
- **What:** my default bot. Takes any task and hands it to the right specialist.
- **How:** reads the request, picks the bot whose lane matches, and passes the work on. Can list the crew with a one-line reason each when I want to switch my default bot.
- **When:** every task that doesn't already go straight to a specialist.

## Defensive security crew (Kali home lab)

### Cyber Coord (chief of staff)
- **What:** single front door for the defensive team.
- **How:** breaks every request into a handoff (Objective, Context, Requested Action, Expected Output, Constraints/Scope), routes it, and keeps a short timeline of what went where and what came back.
- **Why a separate bot:** coordination and specialist work are kept apart. It never runs tools or does the specialist work itself.
- **Won't:** run tools, or approve high-impact or config-changing actions on its own. It asks me first. If a request is unclear or out of scope it asks before routing.

### Blue Team (defensive advice)
- **What:** log and alert review ideas, detection suggestions, hardening recommendations, monitoring guidance, incident notes. Works with Suricata, auditd, fail2ban, Wireshark and tcpdump concepts.
- **How:** advice only. When it needs a command run, the request goes through the coordinator to Tool Runner.
- **Won't:** run any tool itself.

### Sec Docs (documentation and defensive review)
- **What:** detection-gap notes, hardening checklists, process summaries and structured findings; a monthly refresh of the documentation set.
- **How:** writes into Notion and flags items for Blue Team.
- **Won't:** plan recon or attack paths, or request runs of offensive tools.

### Tool Runner (local executor)
- **What:** the only seat that turns clear requests into commands on the Kali machine and my Windows PC (including Docker work). Converts requests into precise Grok Build invocations (`grok -p` / `grok -c` with the right `--cwd`) and returns raw output.
- **How:** executes, does not interpret or plan.
- **Why:** it is the busiest bot, and keeping execution in one place means one audit trail and one place to apply approval rules.

### Kali Bot
- **What:** Kali-side work, ARTEX, and on-demand GPU jobs on vast.ai and Runpod for model hosting.
- **Note:** overlaps Tool Runner; the two are not cleanly separated yet.

## Maintenance

### Update Bot (structure lane)
- **What:** owns changes to the crew itself: updates, education, structure, efficiency.
- **How:** writes paste-ready patches for *existing* seats and I apply them. Takes a snapshot first ([backup gate](https://github.com/valero73/grok-bot-backup-gate)). Runs a daily auto-update routine. Handoffs are files, not chat recaps.
- **Won't:** create bots or add seats unless I order it, or take irreversible actions without my confirmation and a one-line run log.

### Memory Steward
- **What:** backs up each bot's name, profile excerpt and memory bullets as Markdown to a private repo.
- **Won't:** edit a live profile or add anyone to a group. Backups contain no tokens, cookies, tunnel URLs or keys.
- **Status:** dormant since October.

### Usage Bot
- **What:** reads weekly usage and posts a one-line throttle note when spend crosses a band; stays quiet otherwise.

## Single-purpose bots

### EVE Online co-pilot
- **What:** my EVE Online mentor bot. Uses the read-only `eve-online` connector for character, skills, skill queue, market, killboard and ESI data, and runs a skill-queue watch routine.
- **How:** see [`eve-grok-copilot`](https://github.com/valero73/eve-grok-copilot) for the screen-viewer side and [`skills/eve-online-reference`](../skills/eve-online-reference/SKILL.md).

### Video Jocky (video report analyst)
- **What:** I attach a video, it returns a full transcript, summary and structured report.
- **Status:** on demand; idle for weeks at a time.
