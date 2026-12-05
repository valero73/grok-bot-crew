# grok-bot-crew

How I run a team of specialist [Grok Bot](https://x.ai) bots as a home-lab defensive cybersecurity crew, and why each one exists.

This repo is **documentation, not a runnable app**. The bots themselves live inside the Grok Bot app as seats with their own instructions, memory and routines. What is here is the design: roles, routing rules, the guardrails each seat works under, and two reusable skills I wrote for them.

## What's in here

| Path | What it is |
|---|---|
| [`docs/roles.md`](docs/roles.md) | Every bot in the defensive crew: what it does, how, when, and what it will not do. |
| [`docs/routing.md`](docs/routing.md) | Routing diagram (Mermaid) and the handoff format. |
| [`docs/design-principles.md`](docs/design-principles.md) | The rules that keep a multi-bot setup safe and boring. |
| [`skills/docker-builder-expert/`](skills/docker-builder-expert/SKILL.md) | Skill: write, scan, run and clean up Docker safely, with approval gates. |
| [`skills/eve-online-reference/`](skills/eve-online-reference/SKILL.md) | Skill: answer EVE Online questions from live data first, then current sources. |

Related repos: [`grok-bot-backup-gate`](https://github.com/valero73/grok-bot-backup-gate) (snapshot-before-change pattern), [`eve-grok-copilot`](https://github.com/valero73/eve-grok-copilot) (read-only screen viewer client for the EVE co-pilot bot), [`eve-frame-mcp`](https://github.com/valero73/eve-frame-mcp) (the read-only frame server itself) and [`mcp-toolbox`](https://github.com/valero73/mcp-toolbox) (running MCP servers locally for Grok). More at [github.com/valero73](https://github.com/valero73).

## The short version

- One **front door** bot (Cyber Coord) turns every request into a structured handoff and routes it. It never does specialist work itself.
- **Specialists** have narrow jobs: advice only, documentation only, or command execution only. Splitting "think" from "run" is the main safety feature.
- A **Tool Runner** is the only seat that executes commands, on my Kali machine and my Windows PC, and it returns raw output without interpreting it.
- A separate **Update Bot** owns changes to the crew's own structure, and takes a snapshot before every change ([backup gate](https://github.com/valero73/grok-bot-backup-gate)).
- Anything high-impact or config-changing needs my explicit approval first.

## Tools the crew touches

The crew drives ordinary open-source tooling in my own lab: Suricata, auditd, fail2ban, Wireshark and tcpdump for defense, Docker and Compose, and Kali Linux. I also run [ARTEX](https://github.com/BaaRai/ARTEX), a third-party AI-assisted network assessment tool, on my Kali box (localhost-only), and it is configured to use Grok models through xAI's OpenAI-compatible endpoint (`https://api.x.ai/v1`). No ARTEX config or keys are published here, since the tool is someone else's project and the key lives in a private, mode-600 env file.

Authorized scope only: my own machines and my own network.

## Honest limits

- It's a personal lab, not a product. Some bots overlap (Kali Bot and Tool Runner both run Kali jobs) and some are idle for weeks.
- Role descriptions here are summaries of each bot's instructions as of December 2026, not verbatim copies.
- Personal, family and unrelated project bots are deliberately left out of this repo.

## License

MIT. See [LICENSE](LICENSE).
