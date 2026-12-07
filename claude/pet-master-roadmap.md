# Release Roadmap v1.0.0.10 (companion to design-notes, class-template, foundation-combat, foundation-items; design only, no code)

Last updated: 2026-12-07. Owner: solo developer (user).

## Vision
See claude/unbound-experimental.md, section 2.

## First launch = ALPHA (user)
- Launching "hard" is optional. Purpose: learn whether the game can survive at the scale of millions.
- **Alpha proves BOTH technical survival and fun/retention equally.**
- A small alpha cannot prove millions; it measures per-server load, data budgets, stability and behavior, which we extrapolate.

## Alpha scope (user)
- **Foundation first.** A handful of default **Thresholds**; **all 4 classes** at foundation level (mastery stat, resource, basic kit; the Blacksmith has no combat kit, it forges); **progression**; **party system**; **guild surface** (shop for materials and upgrades only; EXP is never sold).
- Skill trees are designed now but ship after the alpha (assumption). Later: thrones/seasons, deeper guilds/factions, random Thresholds, elements, colosseum, trading.

## CURRENT PLAN (my plan, updated 2026-11-05)
Design phase, one decision at a time, each saved to the project docs:
1. **Foundation 1: Combat and stat model** (mostly decided; see claude/foundation-combat.md). Remaining loose ends are small and several are tuned from alpha data.
2. **Foundation 2: Item and currency model** (mostly decided, DRAFT; see claude/foundation-items.md): tiers, six slots, shared GearPower curve, materials, faucets and sinks, bank, forging, loot tables, personal loot, base value. Parked: guild treasury rules (with guild design).
3. **Foundation 3: Skill framework** (DONE at foundation level, DRAFT, 2026-11-20; see claude/foundation-skills.md): data-defined skills (cost, cooldown, effects) and a generic tree (nodes, prerequisites, points) in the core; 6 equipped slots, hybrid ranked/passive nodes, quest-and-token respec.
4. **Foundation 4: Instrumentation** (DONE at design level, DRAFT, 2026-12-07; see claude/foundation-instrumentation.md): built-in Roblox analytics behind one `Log` module, small fixed event catalog, economy and funnel dashboards, server health snapshots, cheat counters, event budget and sampling.
4b. **Design completion** (2026-12-07): proposals for every remaining open item (class trees, guilds, quests, names, alpha) are drafted in claude/design-completion-proposals.md, PENDING USER REVIEW. Accepted items are merged into their owning docs.
5. **Class skill trees:** Blacksmith first (mini-game techniques; crafting-only, NO combat skills since 2026-11-05), then the others.
6. **Housekeeping:** consolidate the notes (the older design-notes and prototype spec/plan docs predate several decisions and may contradict them); link GitHub so docs can be pushed to the repo.
Then, build phase (not started; needs user approval at each gate):
7. Read-only **codebase audit** against the designs (what exists, what to untangle such as the 955-line PetManager).
8. Written spec, then implementation plan, then build in the order below.

## Retention research
Moved to claude/unbound-experimental.md, section 7 (key points, what to track, significance, top recommendations).

## Alpha build list (proposal; sizes S/M/L are rough relative effort, not hours)
1. Instrumentation first (S). 2. Core data + progression framework (M). 3. Pet Master foundation (L). 4. Threshold engine, default Thresholds only (L). 5. Party system (L). 6. Guild surface (M). 7. Other 3 classes at foundation level (M each). 8. Load and abuse testing (M). 9. Alpha release with a feedback channel (S).

## Alpha measures (proposal)
Technical: stable frame rate and memory at about 50 players, save success rate, DataStore requests per player, party failure rate, error rate. Fun: day-1/day-7 return, session length, party formation rate, where players quit, deaths followed by quits. Economy: currency minted vs removed per day, forge EXP per player, wallet-by-level.

## Community/immersion ideas (proposal)
Photo mode, emotes, shareable party "moments", in-game story log, titles. Player-written text must go through Roblox text filtering; needs moderation planning.

## Concerns (not decisions)
1. Four classes at foundation level is a lot for one developer; only Pet Master is fully designed. If a class slips, ship it as "coming soon".
2. Party system is the hardest alpha system.
3. Death rules are harsh (all items drop, PvP on, 10-50% currency loss): watch quit rates and griefing in the alpha.
4. Scope creep: anything outside the list waits for a later update.
5. A non-combat Blacksmith depends on fighters for materials; a thin supply or demand can break the loop (alpha data).

## Open
- Rank ladder names; number of default Thresholds and level bands.
- Alpha tester count and how to recruit (proposal in claude/design-completion-proposals.md). Where metrics are stored and viewed: DECIDED (claude/foundation-instrumentation.md).
