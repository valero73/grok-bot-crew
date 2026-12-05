---
name: EVE Online reference
description: >-
  Use this before answering any EVE Online question (skills, ships, fitting,
  PvP, PvE, exploration, wormholes, industry, trading, market, patches) so
  answers rest on live data and current sources, not memory.
---
# EVE Online reference

EVE changes often (balance passes, expansions, skill and ship tweaks), so treat memory as a starting point and confirm anything version-sensitive.

## 1. Live game data first (eve-online connector, if available)
- Character state: `get_character_context` with sections from profile, location, ship, skills, skillQueue, wallet.
- Skill questions: `resolve_skill_plan_targets`, then `get_skill_dependencies`, then `generate_skill_plan`. These use the character's real skills.
- Assets, contracts, industry jobs, mail, corp, standings and so on: `search_esi_operations`, then `get_esi_operation`, then `call_esi` (read-only).
- Prices: `get_market_snapshot` (The Forge/Jita by default unless the user trades elsewhere).
- Kills and losses, PvP intel: `search_zkillmails`, `get_zkillmail`.
- Names to IDs, travel: `resolve_eve_entities`, `plan_eve_route`, `render_eve_map`.
- Always turn type, skill and system IDs into names before reporting them.

## 2. Current written sources (WebFetch or a search tool)
- Patch notes and news: https://www.eveonline.com/news/t/patch-notes and https://www.eveonline.com/news. Check these for anything that may have changed recently.
- EVE University wiki (best general guide): https://wiki.eveuniversity.org/Main_Page
  - Skills: https://wiki.eveuniversity.org/Skills_and_learning
  - Fitting: https://wiki.eveuniversity.org/Fitting_ships and https://wiki.eveuniversity.org/Fitting
  - Ships: https://wiki.eveuniversity.org/Category:Ships
  - PvP: https://wiki.eveuniversity.org/PvP
  - Missions: https://wiki.eveuniversity.org/Missions; combat sites: https://wiki.eveuniversity.org/Combat_sites; Incursions: https://wiki.eveuniversity.org/Incursions; Abyssal: https://wiki.eveuniversity.org/Abyssal_Deadspace
  - Exploration: https://wiki.eveuniversity.org/Exploration; wormholes: https://wiki.eveuniversity.org/Wormhole_space
  - Industry: https://wiki.eveuniversity.org/Industry; mining: https://wiki.eveuniversity.org/Mining; PI: https://wiki.eveuniversity.org/Planetary_Industry
  - Trading: https://wiki.eveuniversity.org/Trading
- Item and stat lookups: https://www.everef.net/
- Fit building and checking: https://eveship.fit/
- Kills and meta fits: https://zkillboard.com/
- Market and appraisal: https://evetycoon.com/ and https://janice.e-351.com/
- ESI developer docs: https://developers.eveonline.com/docs/

## 3. Answering
- Tailor answers to the user's saved playstyle, goals, home area and character skills. Ask once if they're unknown, then save them to memory.
- For fits: say what the fit is for, what skills it needs, and roughly what it costs (from live market data). Warn when the character can't fly it yet, and give the training time.
- Give risk context (highsec, lowsec, nullsec, wormhole space, gank risk) when relevant.
- Cite the source or tool behind numbers. If a source and live data disagree, trust live data and mention the gap.
- Never ask for EVE passwords or account secrets. Character linking happens through the user's own login flow.
