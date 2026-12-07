# Design Completion Proposals v1.0.0.4 (design only, DRAFT, PENDING USER REVIEW)

Last updated: 2026-12-07. Purpose: one proposal for EVERY design item still open across the project docs, so the design phase can close in one review pass (user chose "draft all, review in one pass", roadmap order). Nothing here is decided. For each item, reply "accept", "change: ...", or "reject". Accepted items move into their owning doc (version bump), and this doc is then closed.

Rules every proposal follows: never punish long grinders; no pay-to-win; the Blacksmith has no combat; skill trees ship after the alpha; solo-developer scope; data-driven (a new thing is new data, not new code); original names (no copied names or rank letters); every number is a placeholder tuned from alpha data.

Format per item: **Proposal**, *Alternatives* (one line), Target doc, Concerns.

---

## B. Class skill trees (roadmap step 5)

### B0. Shared rules for all four trees
1. **Basic-kit slots (foundation-skills, Notes on slots):** **Proposal: the three basic-kit actions are LOCKED to slots 1-3; slots 4-6 are flexible.** Every player always has attack, defend/move and signature. The Blacksmith fills slots 1-3 with its three default crafting techniques instead. *Alternatives: all six swappable; lock only the signature.* Target: foundation-skills.md. Concerns: locking keeps the HUD layout stable on mobile and stops a build from removing its own defence; it makes three slots fixed, so tree actives compete for only three slots (a stronger build choice).
2. **Interrupts and stuns (foundation-skills, Status):** **Proposal: ONE shared effect `control` with three kinds (interrupt, slow, stun), a hard duration cap, and diminishing returns per target (each repeat within 15 s lasts half as long; immune after the third).** PvP durations are half of PvE durations. *Alternatives: no hard control at foundation (slows only); per-class bespoke control.* Target: foundation-skills.md (shared effect set). Concerns: stun-lock in open-world PvP is a griefing risk, so the diminishing return is server-owned and logged; bosses ignore stun, only take interrupt and slow.
3. **Tree size (all classes):** **Proposal: 3 branches per class at launch of trees, 4 tiers per branch, about 6 nodes per branch (about 18 nodes per class).** With 1 point per level (99 points) and ranked actives (placeholder: up to 5 ranks), a full tree costs about 150 points, so builds stay a choice. Mastery gates per tier: 1, 25, 50, 75. *Alternatives: 2 branches (less content); 4 branches (more design work).* Target: foundation-skills.md (data placeholders). Concerns: 18 nodes x 4 classes = 72 nodes of data for a solo developer; ship trees class by class after the alpha.

### B1. Blacksmith tree (crafting only)
1. **Resource: HEAT (keep the placeholder name).** Heat rises as you work a piece and is spent by techniques; overheating ruins quality, cooling wastes time. Heat lives only inside a forging session (not saved, like Qi). *Alternatives: Stamina-style pool; no resource (mini-game skill only).* Target: class-template.md.
2. **Default techniques (the basic kit, slots 1-3), each a short mini-game (5-15 s):**
   - **Strike** (timing): hit when a marker crosses a zone; sets base quality.
   - **Temper** (hold and release): keep Heat in a band; sets the quality ceiling.
   - **Quench** (one press): finish the piece; a good press locks in quality, a bad one lowers it one step.
   *Alternatives: one single mini-game; four techniques.* Target: class-template.md, foundation-items.md (forging flow, step 5).
3. **Branches:**
   - **Craft** (quality): wider timing windows, higher quality ceiling, fewer quality steps lost on a bad Quench.
   - **Economy** (materials and value): chance to save a material, better sell-back on the system shelf, cheaper upgrades for others (a service).
   - **Mastery** (range): new techniques in flexible slots 4-6 (for example *Fold* for extra stat rolls, *Inlay* for a socket, *Reforge* to reroll one stat at a cost), unlocked by Will gates.
   *Alternatives: branches per gear type (weapons / armor / accessories).* Target: class-template.md.
4. **How techniques fit the skill data shape (foundation-skills, Skill data shape concern):** **Proposal: one new shared effect `forge_step` with a mini-game id and a result table.** The mini-game is client UI only; the client sends timing intents, and the SERVER scores them against its own clock with a latency allowance and decides the quality. Ranks change only window width and quality caps, as data. *Alternatives: a named Blacksmith hook outside the effect set (not approved earlier).* Concerns: mini-game scoring is a cheat surface (perfect inputs); log perfect-rate per player into the cheat counters (Foundation 4, item 6) and cap quality by Will regardless of score; test on mobile touch latency.

### B2. Pet Master tree (REVIEWED 2026-12-07: items 1, 2, 4, 6 accepted; item 5 CHANGED to "any tier at any stage"; item 3 CHANGED to a species + attribute + stage + rarity tree; saved in claude/pet-master-design-notes.md v1.0.0.18. Item 7 still pending. All other Pet Master details: claude/pet-master-build-design.md)
1. **Linked-tree rule (foundation-skills item 7):** **Proposal: the COMMAND tree uses the player's skill points; each pet's ability tree uses that PET's own points, earned from the pet's own Level.** Pet trees stay with the pet (a released or traded pet keeps its tree). The Command tree has passive nodes that boost every active pet; pet trees hold that pet's active skills. *Alternatives: one shared point pool across both (simpler, but every new pet is a respec problem).* Target: pet-master-design-notes.md, foundation-skills.md. Concerns: pet points must be server-granted from pet XP only; a pet's tree is saved inside the pet record (small, additive).
2. **Command branches: Orders** (command speed, Qi cost, multi-pet focus), **Presence** (pet survival, recall cooldown, Bond growth), **Mastery** (Control XP gain within the cap, active-summon budget use). Already named in decisions; this sets their content.
3. **Pet tree branches by temperament/species family: Fang** (damage), **Hide** (toughness, taunt), **Instinct** (utility: slow, scout, gather). Already named; one shared pet-tree template, species change only data.
4. **Pet skills and cooldowns (pet-master-design-notes, Parked + Open 2):** **Proposal: stage 1 pets have 1 active, stage 2 = 2, stage 3 = 3, stage 4 = 4; each pet skill costs Qi and has a server `readyAt` cooldown like every skill; Devour (existing, 1.0 s) becomes the stage-2 Fang skill.** *Alternatives: actives only from stage 2.* Concerns: pets share the 6 slots (decided), so 3 pets x 4 skills is a big choice set; the UI shows only equipped ones.
5. **Min stage per tier (Open 1):** **Proposal: Common from stage 1, Epic from stage 2, Legendary from stage 3, Mythic from stage 4.** Matches the pacing sketch (Lv20 Epic, Lv50 Legendary, Lv100 Mythic). *Alternative: Epic and Legendary both from stage 2.*
6. **Control table and Qi vs Control (Open 1):** **Proposal: Control XP per level reuses the shared curve (100 x L) on its own track; Control raises max Qi by a small step per 10 levels (placeholder +5%) and never Qi regen.** So high Control means longer commanding, not faster refills. Numbers tuned from alpha.
7. **Parked items stay parked:** essence feeding, evolution trials, release, rhythm-Qi, feedback polish (post-alpha).

### B3. Warrior tree (DEFERRED by user, 2026-12-07: focus on Pet Master first; not reviewed)
1. **Resource: VIGOR** (candidate name, replaces "Stamina"). Fills by landing and blocking hits, drains slowly out of combat. Rewards staying in the fight. *Alternative: classic regen pool.*
2. **Basic kit:** Strike (attack), **Brace** (block; a well-timed block = a counter window), **Riposte** (signature: guard-and-counter stance; spends Vigor).
3. **Branches: Bulwark** (defence, party protection, taunt), **Onslaught** (damage, Vigor spending), **Discipline** (mobility, control resistance, gear-tier use within Resolve).
Target: class-template.md, new section in foundation-skills or a class doc later.

### B4. Mage tree (DEFERRED by user, 2026-12-07: focus on Pet Master first; not reviewed)
1. **Mastery name: INSIGHT** (candidate; replaces "Focus"-style placeholder). Caps highest spell tier and spellbook size, like the shared rule.
2. **Resource: AETHER** (candidate; replaces "Mana"). Regenerates over time; charged spells spend more for more effect.
3. **Basic kit:** Bolt (attack), **Blink** (short teleport; server-validated distance), **Surge** (signature: one chargeable spell).
4. **Branches: Flame** (damage over area), **Frost** (control: uses the shared `control` effect), **Ward** (barriers for self and party; the "shield later as a skill" from Foundation 1 lands here).
*Alternatives: element branches wait for the elements update, use neutral branches now (Power / Control / Ward).* Concerns: elements are a later update; if Flame/Frost would preempt it, use the neutral names.

---

## C. General systems still open

### C1. Guild surface for alpha and guild treasury (foundation-items step 8; hub 9.2)
**Proposal (alpha): guilds are CREATE / JOIN / LEAVE with three roles (Leader, Officer, Member), a member cap (placeholder 30), a guild name filtered by Roblox text rules, and the guild shelf from Foundation 2. NO treasury in the alpha.** Guild-shelf sales pay the member directly minus the guild-shelf cut (a sink, already decided). Treasury (deposits, withdrawals by role, logs) waits for the deeper guild update. *Alternatives: a deposit-only treasury in alpha; no guilds in alpha.* Target: foundation-items.md, roadmap. Concerns: guild data is cross-server, so it needs its own DataStore key per guild with session-safe updates (spec time); a treasury is an obvious theft and scam surface, so it ships with role logs or not at all.

### C2. Quest system (hub 9.4)
**Proposal: ONE data-driven quest engine with three quest kinds: Story (one time, per season chapter), Daily goal (one short goal per day, catch-up allowed, no streak loss), and Repeatable (long cooldown, for example the weekly respec quest).** Objectives come from a small shared set: kill X, enter/clear Threshold, forge X, deliver item, talk to NPC. Rewards: small flat currency payout (decided faucet), materials, titles, respec tokens. Quest cooldowns are server timestamps. *Alternatives: story quests only in alpha.* Target: new section in unbound-experimental.md (general system). Concerns: every objective kind needs a class-neutral form (the Blacksmith has no kills, so its daily goal is forge-based); quest payouts feed the faucet dashboard with reason "quest".

### C3. Server shutdown mid-Threshold run (hub 9.4)
**Proposal: on shutdown (BindToClose), the run ends as a SAFE EXIT: players keep everything already looted, nobody loses currency or items, the run's clear reward is not paid, and the entry is refunded (if entry ever costs anything).** Players are saved first, then teleported to a fresh server where possible. Roblox soft shutdowns for updates are scheduled outside peak hours. *Alternatives: resume the run on a new server (complex); pay a partial reward (farmable).* Target: foundation-combat.md (Thresholds). Concerns: a player could try to force shutdowns to escape death; not possible from the client, so accepted.

### C4. Confirmations (hub 9.6, 9.7)
1. **Loot from player kills:** **Proposal: confirm it is fully covered by the death rules** (all carried items drop with the 1-minute owner window for the dead player, then open; PK and bounty rules apply). No separate rule.
2. **Overflow-drop "no owner":** **Proposal: confirm it applies ONLY to overflow drops;** the death-drop 1-minute owner window is unchanged.
Target: foundation-combat.md, foundation-items.md (remove "my reading" flags).

### C5. Names (hub 9.3, class-template Open)
**Proposal (candidates, all generic words; check against Roblox IP rules and existing games before launch):**
- Threshold rank ladder (5, low to high): **Ember, Iron, Storm, Abyss, Zenith.** No letters, no colours copied from known IP.
- Mage mastery: **Insight**. Resources: Warrior **Vigor**, Mage **Aether**, Blacksmith **Heat**, Pet Master **Qi** (kept).
- Working title **UNBOUND** stays until a pre-launch name check.
*Alternatives: user names them.* Target: foundation-combat.md (ranks), class-template.md.

### C6. Alpha logistics (roadmap Open)
**Proposal: a closed alpha of about 50-200 testers in two waves**: wave 1 = one full server (about 50) for load and stability; wave 2 = up to 200 for retention and economy data. Recruit from a Roblox group plus a Discord or Guilded community; feedback via an in-game feedback button (fixed categories, no free text stored in analytics) plus the community channel. Access by private server or group-rank gate. *Alternatives: open alpha (more data, more risk).* Target: pet-master-roadmap.md. Concerns: 200 players is too few for statistically strong D7/D30 numbers; treat them as direction, not proof; community spaces need moderators and age rules.

---

## D. Deferred to later updates (record as PARKED, no decision now)
Throne and season-leader rules; colosseum (duels, betting policy check); trading and the global black market; random Threshold details beyond the spawn rule; elements; factions; guild treasury (see C1); pet essence feeding, evolution trials, release; numbers (BoostPool cap, LevelFactor, Mitigation cap, K, hits-to-kill, prices, rates). **Proposal: list these once in the hub as "Later updates" and remove them from open-question lists.**

## E. Closing the design phase
1. **Consolidate notes:** the older design-notes and prototype docs predate several decisions; the hub plus the four foundation docs plus class docs are the source of truth, and older notes are marked "superseded" rather than edited. `notes.md` stays the user's own.
2. **Gate:** when the user accepts this doc (with changes), the design phase is DONE. Next is build-phase step 7 (read-only codebase audit against the designs), which needs the user's approval to start.
