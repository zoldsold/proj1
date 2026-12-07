# Pet Master Class Notes v1.0.0.17 (class-specific only; formerly "Pet Master Design Notes")

Last updated: 2026-12-07 (tree decisions; earlier cleanup 2026-11-08). Only Pet Master decisions live here. General game notes (vision, principles, architecture, world, seasons, Thresholds engine, spawns, progression curve, anti-abuse, monetization, repo facts, open questions) moved to claude/unbound-experimental.md. Combat, death, PvP and pet fainting/recall live in claude/foundation-combat.md; items and loot in claude/foundation-items.md; the shared class rule in claude/class-template.md. Newest decision wins.

## Class plug-in contract (Pet Master side)
Pet Master supplies: its mastery stat (Control), pets (taming, Bond, stages, tiers, weights), Spiritual Space, a Command tree and pet ability trees, Qi and commands, wild pet temperaments, and a kill-credit hook. Core never mentions pets; the class never touches the DataStore directly.

## Decisions (locked, Pet Master)
1. Pet Master = commander. The pet is the main damage dealer; the master is the brain.
2. **Two linked trees.** Master "Command" tree (Orders, Presence, Mastery) + one ability tree per pet (Fang, Hide, Instinct).
3. Multiple active pets, **hard cap 3**. Each active pet adds Qi drain.
4. **Control Mastery = a level** with a fixed value per level. It caps: highest stage and tier held, Spiritual Space capacity, active-summon budget. One number, two uses. Control levels reach at least 100.
5. Inventory = **Spiritual Space**: weighted, capped by Control level. Over-cap pets are never deleted; owned but locked until the level catches up.
6. Pet tiers: Common, Epic, Legendary, Mythic. **CHANGED 2026-12-07 (user): every tier can appear at ANY stage** (replaces "high tiers only from stage 2 up"; no min stage per tier). Concerns (mine): a stage-1 Mythic is still gated by Control, because weight = stage weight x tier multiplier and a wild pet above the Control cap cannot be tamed (decision 14), so a new player sees it but cannot tame it; tier rarity per stage is a spawn-table weight (data), so stage-1 Mythics should be very rare; check the pacing sketch below, which assumed tiers tied to stages.
7. **Pet weight = stage weight x tier multiplier.** Placeholders: stage 1/2/4/8; tier 1/1.5/2/3.
8. **Control levels are earned by use.**
9. **Control XP compares enemy level to your CONTROL level.** Per kill = base x relative-level factor (full near your Control level, about 0 far below, capped far above).
10. **Pets come from ENCOUNTER, not eggs.** The repo already has taming.
11. **Pity counter applies only to boss drops and loot drops, never to pets.**
12. **Wild pets have temperaments (willing, hostile, etc.).** Higher tier and stage = more likely hostile. Hostile pets can kill players.
13. **Bond is ONE meter per pet:** taming fills it, and it keeps growing afterward.
14. **A wild pet above your Control cap CANNOT be tamed.** It shows the Control level required.
15. **Qi=0 (Option A, Bond-shaped autonomy):** prototype 1 builds only the "pet returns" tier and leaves a Bond hook.

## Skill tree decisions (user, 2026-12-07)
- **Linked-tree points: SPLIT POOLS.** The Command tree uses the player's skill points (from Player EXP level). Each pet's ability tree uses that PET's own points, earned from the pet's own Level. A new pet never forces a respec; a pet keeps its tree (saved inside the pet record, small and additive; sanitize repairs it). Pet points are server-granted from pet XP only. Concerns (mine): respec rules for pet trees are not decided (proposal: the same respec token or paid respec, per pet); pet XP sources must stay kill-based and server-validated like Control XP.
- **Pet actives per stage: 1 / 2 / 3 / 4** (stage 1 to stage 4). Each pet skill costs Qi and uses a server `readyAt` cooldown like every skill. The existing Devour (1.0 s cooldown) becomes a stage-2 Fang skill. Pet skills share the player's 6 slots (claude/foundation-skills.md). Concerns (mine): 3 active pets x up to 4 skills is a large choice set for 6 slots, so the UI lists only skills of pets that are out; stage 1-2 repo pets have `Skills = {}` today, so data must add stage-1 skills.
- **Control vs Qi: Control raises MAX Qi only** (placeholder: +5% per 10 Control levels; one data constant). Qi regen never changes with Control, so high Control means longer commanding, not faster refills. Command-tree Orders nodes may still lower Qi costs (through the skill data, within caps).

## Pet Master anti-abuse
- Control XP only to players whose pet did real damage; scales with Qi spent.
- Control and Bond are minted only by server-spawned kills, once per enemy id. Pet HP is server-owned.
- Never sell Control XP or Spiritual Space capacity.

## Pacing sketch (PLACEHOLDER, untested)
Lv1 Stage 1 Common (0 h); Lv20 Stage 2 Epic (about 8 h); Lv50 Stage 3 Legendary (about 40 h); Lv100 Stage 4 Mythic (about 130 h). Bands: 1-30 fast, 30-60 steady, 60-90 slower, 90-100 elite (about 1/5 of total XP).

## Parked (Pet Master)
Essence feeding, evolution trials, release, pet abilities and cooldowns, rhythm-Qi, feedback polish.

## Decided elsewhere (do not re-decide here)
- Pet death = fainting, recall, auto-recall on disconnect, pets fight players, a pet kill is the owner's PK: claude/foundation-combat.md.
- Death penalty, loot, bank, currency: claude/foundation-items.md and claude/foundation-combat.md.

## Prototype 1 technical ideas worth keeping (the old spec and plan were deleted 2026-11-08)
- Qi is lazy: state {qi0, t0, commanding}; qi(now) = clamp(qi0 + (commanding and -DRAIN or REGEN) x (now - t0), 0, MAX). The anchor changes only on a command change or exhaustion; one scheduled timer per commanding player; the server pushes Qi to the client only on anchor changes; the client interpolates. No per-player loop and no DataStore write for Qi.
- Commanding is server-inferred: the client's "commanding" flag is only a request; any accepted attack re-asserts it, so a client cannot stop Qi drain by sending false.
- Qi=0: the pet returns to follow and commands are rejected until Qi reaches a resume threshold. Qi resets to full on rejoin (accepted).
- Damage = floor(min(pet potential, Control) x factor) on the server; pet potential comes from the pet's stage Power (Essence later).
- Config in one tunables table; rules in a pure module testable without Roblox APIs; saved fields additive (control, Bond), repaired by sanitize, no schema version bump.
- Review focus for any build: duplicate win reports, player leaves mid-fight, profile not loaded yet, pet unequipped mid-fight.

## Open questions (Pet Master)
1. ~~Min stage per tier~~ DONE (any tier at any stage). ~~Qi vs Control~~ DONE (max Qi only). Still open: the full Control level table; tier rarity weights per stage.
2. ~~Pet ability count and cooldowns~~ DONE (1/2/3/4 per stage, Qi cost, server cooldowns). Still open: the actual skill list per pet family (Fang, Hide, Instinct); Command branch node lists; pet-tree respec.
