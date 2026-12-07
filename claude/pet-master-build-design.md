# Pet Master: Build-Ready Design v1.0.0.1 (design only, DRAFT, PENDING USER REVIEW, nothing tested)

Last updated: 2026-12-07. Purpose: close EVERY Pet Master detail the build needs, so the alpha build can start from one doc. Decisions already made live in claude/pet-master-design-notes.md (class decisions), claude/foundation-combat.md (pet death, recall, PvP), claude/foundation-skills.md (skills, slots) and are only referenced here. Everything marked **PROPOSED** is mine and waits for the user's review: reply per section with "accept", "change: ..." or "reject". All numbers are placeholders in data tables, tuned from alpha data.

Scope reminder: the ALPHA ships the Pet Master's basic kit, pets with their stage skills, taming, Control, Qi, Spiritual Space and evolution. Skill TREES (Command tree, pet trees) ship AFTER the alpha; their data shape is fixed here so the alpha saves the right fields.

---

## 1. Repo conflicts found (read-only check of main, 2026-12-07) and PROPOSED resolutions
| # | Repo today | Design | PROPOSED resolution |
|---|---|---|---|
| 1 | `PetTaming_Stats` shows a visual "WEIGHT" in kg | "Pet weight" = Spiritual Space cost | Rename the design term to **Space cost**; kg weight stays cosmetic on the stat card. |
| 2 | `PetConfig.MaxSlots = 9` (3x3 grid) | Space capacity by Control | Capacity replaces slot count; the inventory grid scrolls. `MaxSlots` removed at build. |
| 3 | One `equipped` pet per profile | Up to 3 active pets, budget by Control | Save `active = {petId, ...}`; sanitize moves the old `equipped` into `active[1]` (additive, no schema bump). |
| 4 | Pet command state (FOLLOW/WANDER/ATTACK/DRAG) is client-owned | Commanding is server-inferred (Qi drain) | Server owns command state; the client sends intents only. |
| 5 | `AttackImpact` hits players only, `DEVOUR_DAMAGE = 25` constant | Pets fight enemies and players through the core formula | All pet hits go through the core damage formula (section 4); constant removed. |
| 6 | Evolution by `XPToEvolve` per stage | Control caps stage | Evolution needs pet Level and Control (section 6); `XPToEvolve` replaced by `EvolveLevel`. |
| 7 | Wild spawns: stage max 2, weights {6, 3}, species fallback Kun | Tier odds per zone (decided), any tier at any stage (decided) | One zone spawn table: species list, stage weights, tier odds, level range (section 9). |
| 8 | Taming chance: `BaseChance 0.9 - PenaltyPerLevel 0.05` x levels | Control gates taming (decided) | Hard gates first, then the chance formula in section 9 (keeps the repo's min/max and fail damage). |
| 9 | Kun stage 3 has `Devour`, stage 4 `Devour + TidalMaw`; stages 1-2 `Skills = {}` | 1/2/3/4 actives per stage (decided) | Kun data row in section 11 keeps Devour at stage 3 (the earlier note "Devour = stage-2 skill" was wrong and is corrected). |
| 10 | Saved pet fields: Id, Species, Stage, XP, Level, SizeMultiplier, Nickname | Needs tier, Bond, HP, faint, tree | Additive fields in section 2. |
| 11 | `PetConfig` comment: Kun "confirmed from show" | Originality rule | Kun is from public myth, but the look must not copy a show's design. **Check the Kun model and stage names against that show before launch** (not legal advice). |

## 2. Saved data (PROPOSED; additive, repaired by sanitize, server-only writes)
Pet record `pets[id]`:
- Existing: `Id, Species, Stage, XP, Level, SizeMultiplier, Nickname`.
- New: `Tier` (1-4: Common, Epic, Legendary, Mythic), `Bond` (0-100), `Hp` (current HP; nil = full), `FaintedUntil` (server timestamp or nil), `Tree` (`{ [nodeId] = rank }`, empty in alpha), `Tamed` (timestamp, for logs).
- Attribute is NOT saved: it comes from the species data row, so a data fix updates every pet.
- Pet skill points are NOT saved: rebuilt from pet Level (1 per level) minus ranks spent, so they cannot drift.

Player profile:
- `active` = array of pet ids (replaces `equipped`), length capped by the summon budget.
- `control` = `{ level, xp }`.
- Qi is NOT saved (lazy state, full on rejoin; decided in Prototype 1 notes).
- Skill slots and respec tokens live in the existing `skills` table (claude/foundation-skills.md).

Size bound: the pet count is limited by Space capacity, so profile size stays bounded.

## 3. Control (mastery level) table (PROPOSED)
- XP to clear Control level L = 100 x L (same curve as Player EXP, own track); total 1-100 = 495,000.
- Control caps (one data table; values between rows interpolate linearly):

| Control | Max stage held | Max tier held | Space capacity | Active pets |
|---|---|---|---|---|
| 1 | 1 | Common | 11 | 1 |
| 15 | 1 | Epic | 25 | 1 |
| 20 | 2 | Epic | 30 | 1 |
| 40 | 2 | Legendary | 50 | 2 |
| 50 | 3 | Legendary | 60 | 2 |
| 70 | 3 | Mythic | 80 | 3 |
| 90 | 4 | Mythic | 100 | 3 |
| 100 | 4 | Mythic | 110 | 3 |

- **Control value (the RawPower cap) is DERIVED, not a hand-made column (review fix 1):** Control value(C) = the Power of the strongest pet the owner may hold: base Power of the highest-Power species at Max stage held, x TierStat of Max tier held, x the pet level factor at level C. So the cap only bites on a pet the owner could not legally hold at that level, and tier and stage keep their value at every Control level.

- Space capacity = 10 + Control level. Space cost = stage weight (1/2/4/8) x tier multiplier (1/1.5/2/3) (decided); the largest pet costs 24.
- Stage 4 opens at Control 90, which is the start of the 90-100 gate (the pacing sketch said 100; changed so stage 4 is usable for the last band). Reaching 90 still needs the level-90 trial (hub section 5).
- Max Qi = 100 x (1 + 0.05 x floor(Control / 10)) (decided: +5% per 10 levels; 150 at 100).

## 4. Pet stats and damage (PROPOSED)
- Core stats per pet: Power, Vitality, Guard, Speed (core stat set). The species data gives base stats per stage (the repo has Power and Vitality; Guard and Speed are added).
- Pet stat = StageBase x TierStat (1.00 / 1.15 / 1.30 / 1.50) x (1 + 0.02 x (pet Level - 1)).
- SizeMultiplier stays cosmetic (no stat effect), so a lucky size roll never decides power.
- Pet potential = pet Power. **One shared cap across all active pets (review fix 2):** total RawPower = min(sum of active pets' potentials, Control value); each pet's share = total x (its potential / sum of potentials). So 3 pets spread the same cap instead of tripling it; extra pets add coverage, targets and skills, not raw burst. Vitality is not capped (a tank pet stays a tank).
- Pet damage = core formula (claude/foundation-combat.md): (RawPower share + GearPower share) x (1 + BoostPool) x SkillMultiplier x LevelFactor x CritFactor x (1 - Mitigation). Pets have no gear; the master's GearPower is split across active pets by the same shares, so the owner stays ONE attacker number (core rule).
- Pet HP = Vitality. HP, fainting (30 min rest or revive item), recall (10 s cooldown, no heal) and auto-recall rules: claude/foundation-combat.md.

## 5. Qi (PROPOSED numbers; rules decided in Prototype 1 notes)
- Max Qi 100 (+5% per 10 Control). Regen 8 per second while not commanding. Drain 4 per second per commanding pet (1 pet: about 25 s of commanding from full; 3 pets: about 8 s).
- Pet skill use costs Qi on top (data per skill, placeholder 10-30).
- Qi = 0: pets return to Heel, commands are rejected until Qi reaches 30 (resume threshold).
- Heel (guarding) drains no Qi.
- Lazy state `{qi0, t0, commanding}`, one timer per commanding player, server pushes only on anchor changes.

## 6. Pet level, XP, evolution (PROPOSED)
- Pet XP comes from kills where the pet did real damage (at least 10% of the enemy's HP), server-spawned enemies only, once per enemy id. Each qualifying pet gets full XP (same as the party rule).
- Pet XP per kill = BaseXP(enemy level) x RelFactor(enemy level - pet level). XP to clear pet level L = 40 x L (faster than Control so pets feel alive).
- **Pet level can never exceed the owner's Control level.** XP beyond the cap is kept as stored XP, not lost (never punish grinders). This stops carry-levelling a pet past its owner.
- Evolution (stage N to N+1) needs: pet Level at least EvolveLevel (stage 2: 20, stage 3: 50, stage 4: 90), the owner's Control at least the stage gate in section 3, Space for the larger Space cost, and the pet not fainted or in combat. Evolution keeps species, attribute, tier, Bond, level and tree.
- The existing evolution cinematic (PetConfig.Timing) is kept.

## 7. Control XP (PROPOSED numbers; rule decided)
- BaseXP(enemy level) = 10 + 2 x enemy level (normal enemy; elite x5, boss x20 in data).
- RelFactor(d), d = enemy level - Control level: d at most -10 gives 0.05; between -10 and 0 rises linearly to 1.0; 0 to +5 rises to 1.25; above +5 stays 1.25 (cap).
- **Control XP = BaseXP x RelFactor, FULL to the owner if the owner's pets did at least 10% of the enemy's HP (review fix 3: party XP is never split, hub section 5).** Only server-spawned kills, once per enemy id.
- The locked rule "Control XP scales with Qi spent" (claude/pet-master-design-notes.md, anti-abuse) is kept as a qualify check, not a split: a kill pays Control XP only if the owner spent Qi commanding during that fight (no Qi spent = no Control XP), so an idle pet on Heel cannot farm Control.
- Check: at Control 50 a same-level kill pays 110 XP and level 50 needs 5,000, about 45 kills per level; tune toward the 100-150 h pacing target.

## 8. Basic kit (alpha) (PROPOSED; uses locked slots 1-3 if B0.1 is accepted)
1. **Command: Attack** (slot 1). Active pets attack the target (tap an enemy or the nearest target in range). Starts commanding (Qi drain).
2. **Command: Heel** (slot 2, the defend/move action). Pets break off, return to the master and guard: they attack only enemies that hit the master. No Qi drain. Works with the existing Dash for the master's own movement.
3. **Unleash** (slot 3, signature). The lead pet uses its first active skill (the stage-1 skill), at its Qi cost and cooldown. That skill cannot also be equipped in slots 4-6 (review fix 5; the server rejects the duplicate).
- Slots 4-6: other pet stage skills (shared slots, decided).
- **Summon/Recall** is NOT a slot: it lives on the pet health tracker as a large button per pet (mobile safety, combat doc concern).
- The master keeps the existing weak unarmed strike (CombatService M1-M4, Block) for self-defence. It earns no Control XP and no Player EXP; in PvP it counts like any attack.
- Player EXP for the Pet Master comes from kills where the owner's pets did real damage (same rule as other classes, credit through the pet).

## 9. Taming and wild pets (PROPOSED)
- Hard gates, checked by the server before the ceremony: wild stage at most Max stage held; wild tier at most Max tier held; free Space at least the pet's Space cost. A failed gate shows the Control level needed (decided rule 14) and starts no ceremony.
- Chance = clamp(BaseChance(temperament) - 0.05 x max(0, wild level - Control level), 0.10, 0.95). BaseChance: Willing 0.90, Wary 0.70, Hostile 0.50. Keeps the repo's min, max, fail damage 20 (never lethal) and 5 s concussion.
- Temperament odds: Hostile = 10% + 10% x (stage - 1) + 10% x (tier - 1), capped at 70%; Willing = 30% at stage 1 Common, falling by the same steps to a floor of 5%; the rest Wary. Hostile pets attack nearby players and can kill them (decided); Wary pets flee after one failed attempt.
- Zone spawn table (one row per zone and Threshold rank): species list, stage weights, tier odds (decided: fixed per zone), wild level range = the zone's level band. Placeholder tier odds for the first zone: 80 / 15 / 4.5 / 0.5%.
- Wild Mythic pets in low zones are visible but untameable by new players (gated), which advertises the long goal.
- First hour: one guaranteed Willing, Common, stage-1 pet spawns near the start for each new player (first tame in the first minute; hub recommendation 2).
- Released-pet retame penalty stays as in the repo; the release design is parked.

## 10. Bond (PROPOSED; rule decided: one meter per pet)
- 0-100. A successful tame sets Bond 10 (Willing 15, Hostile 5). +0.2 per qualifying kill; no daily cap.
- Alpha effect: none on power. Bond shows on the pet card and unlocks cosmetic titles (25 / 50 / 100). The Qi=0 autonomy hook reads Bond later.
- Bond never decays (never punish absence).

## 11. Pet trees (post-alpha content; data shape fixed now) (PROPOSED)
Template (decided layers): species picks 2 of 3 role branches; attribute adds 1 branch; stage N opens tier rows 1-N; rarity sets rank caps (Common 3, Epic 4, Legendary 5, Mythic 5 plus one Mythic-only node). Points: 1 per pet level. Respec: token or paid, per pet (decided).

Role branches (passives single-point, actives ranked; T = tier row):
- **Fang:** T1 Keen Edge (passive, crit chance +2% to the pool), T2 Pounce (active, leap to target, damage x1.4), T3 Rend (active, damage over 4 s), T4 Apex (passive, +5% Power boost to the pool when attacking a target above 50% HP).
- **Hide:** T1 Thick Hide (passive, Guard +), T2 Taunt (active, PvE only: enemies target this pet for 4 s), T3 Endure (active, -30% damage taken for 5 s), T4 Last Stand (passive, Guard + when below 25% HP).
- **Instinct:** T1 Keen Senses (passive, wild pets of higher tier are highlighted), T2 Hamstring (active, shared `control` effect: slow), T3 Swift (passive, Speed +), T4 Pack Sense (passive, +boost to the pool for each other active pet on the same target).

Attribute branches (elements are a TAG ONLY until the elements update; no matchups):
- **Water:** T1 Tidal Body (passive, out-of-combat HP regen +), T2 Undertow (active, slow), T3 Riptide (active, area damage), T4 Mythic-only: Deep Current (passive, Qi drain of this pet -15%).
- **Fire:** T1 Kindle (passive, Power boost +), T2 Flare (active, area damage), T3 Scorch (active, damage over time), T4 Mythic-only: Blaze Heart (passive, crit multiplier + in the pool).
- **Earth:** T1 Bedrock (passive, Guard +), T2 Tremor (active, short stun, shared `control` effect), T3 Stone Skin (active, damage taken -), T4 Mythic-only: Mountain (passive, Vitality +).
- **Wind:** T1 Tailwind (passive, Speed +), T2 Gust (active, interrupt and knockback), T3 Cyclone (active, area damage), T4 Mythic-only: Zephyr (passive, recall cooldown of this pet -30%).

All passives feed the shared BoostPool (clamped); actives use SkillMultiplier only; nothing raises RawPower past the Control value.

Command tree (accepted content; passives single-point; player points):
- **Orders:** Quick Command (command response faster), Measured Breath (Qi drain -10%), Focus Fire (+boost when 2+ pets hit one target), Second Wind (resume threshold 30 to 20).
- **Presence:** Steady Bond (Bond gain +25%), Swift Recall (recall cooldown 10 s to 7 s), Guardian Aura (pets' Guard +), Shared Breath (Heel restores 2 Qi per second).
- **Mastery:** Studied Hunt (Control XP +10%), Light Leash (Qi drain of the 2nd and 3rd active pet -15%).
- **Polish fix:** the accepted "active-summon budget" content must NOT raise the number of active pets, because the cap rule says skills never bypass mastery caps. Proposed reading: Mastery nodes make extra pets cheaper to run (Light Leash), never more numerous.

## 12. Species rows (alpha roster) (PROPOSED)
Alpha ships 4 species, one per attribute, so every attribute branch is tested later. Names marked TBD must be original.

| Species | Attribute | Roles | Stage skills (1 / 2 / 3 / 4) |
|---|---|---|---|
| Kun (exists) | Water | Fang + Instinct | Tail Slap / Whirlpool (slow) / Devour (exists) / Tidal Maw (exists) |
| Fire species (name TBD, fox-like) | Fire | Fang + Instinct | Ember Bite / Flame Dash / Firestorm / Inferno Howl |
| Earth species (name TBD, tortoise-like) | Earth | Hide + Fang | Shell Bash / Shell Guard / Quake Stomp / Mountain Wall |
| Wind species (name TBD, bird-like) | Wind | Instinct + Hide | Wing Cut / Gust / Wind Shear / Tempest |

Each species needs 4 stage models (the repo builds models in `PetModelBuilder`), base stats per stage, and its skills as data in the shared effect set. New effect types needed: `control` (B0.2 proposal) and `taunt` (PvE only). Everything else uses damage, heal, shield, buff.

## 13. Server authority and remotes (PROPOSED)
- PetEvent actions: keep RequestSync, RequestTame, TameNickname, TameFinish, Evolve, ReleasePet; add `Command` (target or "heel"), `UseSkill` (skillId, target), `Summon` (petId), `Recall` (petId); replace `Equip`/`Unequip` with Summon/Recall; `AttackImpact` becomes a server-run hit from `Command`, not a client report.
- Every action: type checks, ownership, rate limit per player, range and line checks, Qi and cooldown checks, safe zone and beginner protection checks (pets obey PvP rules, decided). Rejections feed the cheat counters (claude/foundation-instrumentation.md, item 6).
- Lazy timestamps only (`readyAt`, `FaintedUntil`, Qi anchor); no per-pet loops.

## 14. Instrumentation additions (PROPOSED; catalog grows only when an alpha question needs it)
- `pet_tame` (result, temperament, stage, tier, Control): is taming fair and fun?
- `pet_evolve` (species, stage, pet level, Control): pacing check against the sketch.
- `pet_faint` (zone, owner alive or dead): is fainting a quit trigger? Session end gets a "last event was a faint" flag beside death-then-quit.
- Funnel: "first tame" joins the new-player funnel for the Pet Master (first kill stays).

## 15. Pet Master anti-abuse checklist (build)
- Control, pet XP and Bond only from server-spawned kills, once per enemy id, real damage only.
- Pet level capped by Control; evolution gated server-side; Space and stage/tier caps checked on tame and evolve.
- Commanding is server-inferred; Qi cannot be skipped by a client flag.
- Recall and summon are rate-limited with the 10 s cooldown; HP carries over.
- Pet kills of players are the owner's PK; protection and safe zones apply to pets.
- Never sell Control XP, Space capacity, pet levels or Bond for Robux.

## 16. Still open after this doc (needs alpha data or later updates, not blocking the build)
- All numbers above (tuned from alpha data).
- Original names for the three new species and their stage names.
- Pet release, essence feeding, evolution trials, rhythm-Qi (parked).
- Whether attribute matchups ever affect damage (elements update).
- Bond effects beyond cosmetics (Qi=0 autonomy, later).
