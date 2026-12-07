# Pet Master Class Notes v1.0.0.20 (class-specific only; formerly "Pet Master Design Notes")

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
- **Pet actives per stage: 1 / 2 / 3 / 4** (stage 1 to stage 4). Each pet skill costs Qi and uses a server `readyAt` cooldown like every skill. The existing Devour (1.0 s cooldown) stays Kun's stage-3 skill, as in the repo (CORRECTED 2026-12-07; an earlier line said stage 2). Pet skills share the player's 6 slots (claude/foundation-skills.md). Concerns (mine): 3 active pets x up to 4 skills is a large choice set for 6 slots, so the UI lists only skills of pets that are out; stage 1-2 repo pets have `Skills = {}` today, so data must add stage-1 skills.
- **Control vs Qi: Control raises MAX Qi only** (placeholder: +5% per 10 Control levels; one data constant). Qi regen never changes with Control, so high Control means longer commanding, not faster refills. Command-tree Orders nodes may still lower Qi costs (through the skill data, within caps).

- **Tier odds (user, 2026-12-07): FIXED ODDS PER ZONE.** Each zone and Threshold rank has its own fixed tier-odds row in one data table (placeholder for the lowest zone: Common 80%, Epic 15%, Legendary 4.5%, Mythic 0.5%; harder zones shift toward high tiers). Inside a zone, odds are the same at every stage. Concerns (mine): odds are server-side and never sent as a promise; the pity counter still never applies to pets (decision 11); published odds are not required (no Robux involved), but showing them builds trust.
- **Pet-tree respec (user, 2026-12-07): SAME AS THE PLAYER.** One respec token or one paid respec resets ONE pet's tree. Same token counter, same paid price curve (claude/foundation-skills.md). Concerns (mine): a player with many pets may burn tokens fast; watch respec counts per pet in alpha data.
- **Command tree content (user, accepted 2026-12-07):** Orders (command speed, Qi cost, multi-pet focus), Presence (pet survival, recall cooldown, Bond growth), Mastery (Control XP gain within the cap, active-summon budget). Node lists at spec time.
- **Pet tree build (user direction 2026-12-07: the tree depends on species, attribute (water, fire, etc.), stage and rarity, but stays simple to build). Structure is MINE, please correct:** one shared pet-tree template, assembled from four data layers, no per-pet hand-made trees:
  1. **Species** picks 2 of the 3 role branches (Fang damage, Hide toughness/taunt, Instinct utility); for example a wolf gets Fang + Instinct.
  2. **Attribute** adds 1 attribute branch (Water, Fire, Earth, Wind as placeholders) with a few shared nodes per attribute, reused by every pet of that attribute.
  3. **Stage** unlocks tree tiers: stage N opens tier rows 1 to N (and its Nth active skill, per the 1/2/3/4 rule).
  4. **Rarity** raises rank caps (placeholder: Common 3, Epic 4, Legendary 5, Mythic 5 plus one extra Mythic-only node in the attribute branch).
  So content = 3 role branches + 4 attribute branches, written once; each species is only a data row (2 roles + 1 attribute + skill list). Concerns (mine): attributes bring ELEMENTS forward, which the hub lists as a later update; proposal: at foundation an attribute is only a tag plus its branch, with NO element damage matchups until the elements update; evolution keeps the same species and attribute, so a pet's tree only grows; rarity must not raise power past the Control cap and BoostPool clamp (rank caps feed SkillMultiplier only).

## Build-ready details
Every remaining Pet Master detail the build needs (Control table, Qi numbers, pet stats, evolution, taming gates, basic kit, saved fields, remotes, tree node lists, alpha species) is PROPOSED in claude/pet-master-build-design.md (pending user review).

## Pet Master anti-abuse
- Control XP only to players whose pet did real damage; scales with Qi spent.
- Control and Bond are minted only by server-spawned kills, once per enemy id. Pet HP is server-owned.
- Never sell Control XP or Spiritual Space capacity.

## Pacing sketch (PLACEHOLDER, untested; stage and tier gates proposed to change in claude/pet-master-build-design.md section 3: stage 4 at Control 90, Mythic held from 70)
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
1. ~~Min stage per tier~~ DONE (any tier at any stage). ~~Qi vs Control~~ DONE (max Qi only). Still open: the full Control level table. ~~Tier rarity~~ DONE (fixed odds per zone).
2. ~~Pet ability count and cooldowns~~ DONE (1/2/3/4 per stage, Qi cost, server cooldowns). ~~Pet-tree respec~~ DONE (same as player). ~~Tree build~~ DONE (species + attribute + stage + rarity layers). Still open: node and skill lists per role and attribute branch; attribute list; species data rows; whether attribute matchups ever affect damage (elements update).
