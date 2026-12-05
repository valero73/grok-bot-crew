# Design principles

What I learned running several bots on one machine.

1. **Separate thinking from running.** Advice bots can't execute; one executor bot can. If something goes wrong there's one place to look.
2. **One front door.** A coordinator that only routes and tracks keeps me from broadcasting the same request to five bots.
3. **Approval before impact.** Anything that changes configuration, installs, deletes, spends or sends needs my explicit OK. A question needs no action.
4. **Snapshot before structural change.** The crew's own configuration is treated like production config. See [`grok-bot-backup-gate`](https://github.com/valero73/grok-bot-backup-gate).
5. **No secrets in prose or repos.** Tokens, cookies, tunnel URLs and keys never go in chat, notes, backups or Git. Services bind to `127.0.0.1` unless a review says otherwise.
6. **Source and date or omit.** Bots state a fact with where it came from and when, or leave it out.
7. **Handoffs are files, not chat recaps.** A patch or report in a file survives the conversation.
8. **Don't create bots by default.** New seats only when I order them; an extra bot is an extra thing to keep consistent.
9. **Scope.** Security work happens only on my own machines and network.
