# Routing

```mermaid
flowchart TD
    Me([Me]) --> Primary[Grok Bot<br/>primary router]
    Primary -->|security lab work| Coord[Cyber Coord<br/>front door]
    Primary -->|crew changes| Update[Update Bot<br/>structure lane]
    Primary -->|EVE questions| EVE[EVE Online co-pilot]
    Primary -->|video attached| Video[Video Jocky]
    Primary -->|usage question| Usage[Usage Bot]

    Coord -->|advice, detections, hardening| Blue[Blue Team<br/>advice only]
    Coord -->|docs, checklists, gap analysis| Docs[Sec Docs<br/>Notion]
    Coord -->|run this command| Runner[Tool Runner<br/>only executor]

    Blue -. needs a command run .-> Coord
    Docs -. flags items .-> Blue
    Runner --> Lab[(Kali machine<br/>Windows PC<br/>Docker)]
    Kali[Kali Bot<br/>Kali, GPU jobs] --> Lab

    Update -->|1. snapshot first| Backup[(private backup repo)]
    Update -->|2. paste-ready patch| Me
    Steward[Memory Steward] --> Backup

    Coord -. high-impact action .-> Approve{{My approval}}
    Update -. irreversible action .-> Approve
```

## Handoff format (Cyber Coord to a specialist)

```
Objective:          what I want at the end
Context:            only what the specialist needs
Requested Action:   the concrete step
Expected Output:    shape of the answer (checklist, raw output, notes)
Constraints/Scope:  authorized targets, read-only or not, approvals needed
```

Short and structured beats long and chatty. Raw outputs come back through the same coordinator so there is one timeline.

## Routing rules in plain words

1. Defensive analysis goes to Blue Team. Anything that needs a command goes to Tool Runner.
2. Documentation, checklists and gap analysis go to Sec Docs.
3. The coordinator never runs tools or does specialist work.
4. Config-changing or high-impact actions need my explicit approval first.
5. Unclear or out-of-scope requests get a clarifying question before routing.
6. Changes to the crew's own structure go to Update Bot, and Update Bot snapshots first.
