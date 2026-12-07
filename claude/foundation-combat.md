# Foundation 1: Combat and Stat Model v1.0.0.41 (design only, DRAFT, nothing tested)

Last updated: 2026-11-05 (consistency pass). User decision: build the foundation first, in depth, one piece at a time. Order: (1) combat/stat model, (2) item and currency model (see claude/foundation-items.md), (3) skill framework, (4) instrumentation, then class skill trees (Blacksmith first). See claude/pet-master-roadmap.md for the current plan.

## Principles
- Server decides every hit; clients send intents only.
- Core sees one number per attacker ("total attack power"); each class supplies how it is built.
- Tuned by target time-to-kill (hits to defeat a same-level enemy), not by feel.
- Constants live in one data table.

## Core stats (proposal)
Vitality (HP), Power (damage), Guard (defense), Speed. Class resource (Qi, Stamina, Mana, Heat) is separate.

## Decided
- **Guard = percentage reduction with diminishing returns:** Mitigation = Guard / (Guard + K x AttackerLevel), with a cap. K and cap are placeholders.
- **Total attack power (user): raw power from the player + attack power from gear + boosts.**
- **Boosts add into ONE shared pool**, then apply once.
- **Mastery cap limits RAW POWER only; boosts apply on top, but the shared boost pool is clamped to a ceiling** (placeholder +50%).
- **LevelFactor = smooth curve with a soft floor and ceiling.**
- **Elements: NOT in the foundation/alpha; PLANNED FOR A LATER UPDATE (user).** Reserve a damage-type slot.
- **Fight pace = "Snappy":** normal enemy about 3-5 hits, elite about 10, boss about 1-3 minutes for a party. (My guesses.)
- **Party size cap = 4 players per Threshold.**
- **Enemy buff scales with party size on smooth, concave curves for HP and damage; damage curve much lower (about +50% at a full party).**
- **Party XP: every contributing player gets FULL XP, not split.**
- **PROTECTION PROTOCOL = RANK RESTRICTION (user).** Reach a rank's required level to enter. Reward caps rejected.
- **RANK LADDER (user, option A, 2026-11-07): FIVE Threshold ranks, each a band of player levels (placeholders: 1-10, 11-25, 26-50, 51-75, 76-100).** Band edges are data. Rank 1 matches the beginner protection band (level 10 and below). Names are TBD and must be original (not E-to-S letters). Concerns (mine): the bands must line up with gear tiers and drop odds (rank decides Tier odds); alpha needs content for all five or it ships fewer open ranks; Blacksmiths level only by forging, so they may stay in low bands (accepted).
- **RECOVERY (user, option C, 2026-11-07): out-of-combat HP regeneration (faster in safe zones) PLUS a shared potion consumable (heals a fixed share of max HP, with a cooldown, sold at the shelf), and a SHIELD mechanic added LATER as a skill.** Potions are items: they drop on death, can be banked, and are a currency sink. Concerns (mine): one shared potion cooldown for all potion types so spamming cannot out-heal damage; potions may need a PvP rule (placeholder: lower heal in PvP) so fights are not decided by who carries more; potion tiers by rank need a price table; potion use is server-validated, never client-reported; shield design waits for the skill framework.
- **CRITS (user, option B, 2026-11-07): a shared crit system. Every attacker has a crit chance and a crit multiplier, both fed through the shared boost pool (clamped).** Placeholders: base chance 5%, base multiplier x1.5, chance cap 50%. The server rolls every crit; the client never reports one. Concerns (mine): variance in hits-to-kill, so tune using the AVERAGE damage (expected crit value) and keep the chance cap low; PvP luck can decide fights, so consider a smaller crit multiplier in PvP (not decided); crit rolls should use per-player server randomness and be logged for alpha tuning.
- **PARTY COUNT (user, option C, 2026-11-07): n = everyone who ENTERED the dungeon, dead or alive, and it is NEVER reduced.** Enemies cannot be weakened by someone dying. My reading: a player who leaves voluntarily still counts. Concerns (mine): a party that has lost players keeps fighting enemies tuned for the full count (accepted by the user; watch quit rates after wipes in alpha); late joiners raise n (rule: joining is allowed only through the entrance, and n rises for enemies that spawn after); a solo player who leaves cannot lower it; count is server-owned per instance.
- **High-level players MAY enter low-level Thresholds and join parties there (user).**
- **BANK (user):** banked items cannot be used in battle and are NOT lost on death (exception: PKers in debt, see below). Capacity: see claude/foundation-items.md.
- **BEGINNER PROTECTION (user, 2026-11-07): MUTUAL, at level 10 and below. Players cannot attack level-10-and-below players in the open world, and level-10-and-below players cannot attack anyone.** (My reading: level 10 is included on both sides; they also cannot accept open-world PvP. It is player-vs-player only; monsters still attack them.) The level is a data constant. Concerns (mine): a protected player standing in a fight can still pull monsters onto others (kill-steal/harassment surface), so allow reporting and consider that the protected player can still be hit by area effects of others' fights (needs a rule: protected players take no player damage); the level-10 cap also lets veterans' alts sit protected in the open world, so protection must end the moment they reach level 11, and any attack attempt by them is rejected (never ends protection by attacking, since they cannot attack); the 'level' used is player level, not mastery.
- **SAFE ZONE (user, option A, 2026-11-07): fixed places only (town hubs, guild shop, bank, Blacksmith workshops). NOBODY can attack anyone inside, at any level.** No level rule to track. Beginner risk outside is handled by the protection level (open item). Zones are data (a region list the server checks on every attack). Concerns (mine): camping just outside a zone edge (a death-penalty griefing spot), so keep a buffer strip with PvP off or a visible warning; attacks that start outside and finish inside must be rejected by the server; leaving the zone mid-fight should not let a victim escape instantly (small cooldown, placeholder).
- **CURRENCY DEATH PENALTY (user, latest 2026-11-05): death costs a share of total currency, 10% minimum (small wallets) rising to 50% (wallets far above normal for the player's mastery level).** Lost currency vanishes. Details in claude/foundation-items.md.
- **FREE BASIC STARTER SET that never drops (user accepted).** **Party log of dungeon pickups: NOT accepted.**
- **Blacksmith has NO combat abilities and gets no player EXP from battles (user, 2026-11-05).** It supplies no RawPower and does not fight; it forges. See claude/class-template.md.
- **Monster drops are PERSONAL LOOT per party member (user, 2026-11-05).** Details in claude/foundation-items.md.

## Pet death (user, 2026-11-07; REPLACES the earlier "pet loss via bond" direction)
- **Pets CAN DIE.** The player has a PET HEALTH TRACKER on screen. **The player can PULL the pet out of battle and CALL IT BACK to the Spiritual Space** (user), so death is preventable by the owner's choice.
- **PET DEATH = FAINTING (user, option A, 2026-11-07): the pet is NOT lost.** A fainted pet returns to the Spiritual Space with ALL its stats and cannot be summoned until it recovers: a long rest (placeholder 30 minutes) or a revive item from the shelf. The cost is time or currency, never progress. **The re-tame idea is WITHDRAWN** (the pet is never lost, so nobody else can take it and the trading loophole does not arise from this). Implementation notes (mine): store a `faintedUntil` server timestamp per pet (lazy, no per-pet timer or loop); the revive item is an ordinary item (it drops on death, can be banked, is a currency sink); rest time should count while the player is offline (timestamp) so it does not punish players; fainted pets still take their Spiritual Space slot.
- **RECALL (user, option A, 2026-11-07): after any recall the pet cannot be summoned again for a short cooldown (placeholder 10 s) and returns with the HP it had when recalled. No instant heal.** Recall saves a pet; it never resets a fight. HP recovers by rest (out-of-combat regen), potions or items. Cooldown and the rate limit are server-owned.
- **OWNER DEAD OR AWAY (user, option C with change, 2026-11-07): the pet STAYS OUT and keeps fighting on its own until the fight ends; if it loses, it faints.** **Auto-recall: once the pet defeats the LAST enemy it was fighting, it auto-recalls to the Spiritual Space.** **A living owner can also recall the pet from ANY DISTANCE** (no range limit). Concerns (mine): (1) a DISCONNECTED owner leaves the server, so the pet's model and fight cannot continue there; rule needed: the pet is removed with the player, with no faint (proposal), since nobody can run its fight; (2) in PvP, an owner killed by a player leaves a pet fighting the killer, which needs a rule (proposal: pets never fight players on their own, they auto-recall instead); (3) a pet left alone in a boss fight is likely to faint (accepted); (4) pet autonomy while the owner is dead ties to Qi=0 and Bond-shaped autonomy from the Pet Master design (later); (5) the server must define 'last enemy' (no enemy aggro'd to the pet) so auto-recall cannot be abused by attacking a dummy.
- **DISCONNECT (user, 2026-11-07; REPLACES the 30 s stay): if the owner DISCONNECTS, the pet is AUTO-RECALLED to the Spiritual Space** with its current HP, no faint. This removes the earlier data-layer problem (no profile held after leave, no pending-pet state). If the owner is DEAD (still connected), the pet stays and fights as decided above.
- **PETS FIGHT PLAYERS (user, earlier edge-case choice kept).** **A pet kill counts as its OWNER'S PK (user, option A, 2026-11-07): a pet's attack is its owner's attack,** with the same consent notice, bounty and debt. That also holds when the owner is dead, since the owner chose to leave the pet out. Concerns (mine): beginner protection applies to pets (a pet cannot attack a protected player, and a protected owner's pet cannot attack players); safe zones block pet attacks; a pet attack puts the owner in combat state; the consent notice goes to the pet's victim naming the owner; a dead owner's pet could trigger a PK after the owner died, so PK bounty applies to the owner's wallet or debt as usual; pet HP and damage are server-owned, never client-reported.
- The earlier bond-based loss and re-tame rules are PARKED, not applied. The pet-trading loophole concern (releasing a pet so a friend re-tames it) only matters if a dead or lost pet becomes tameable by others.
- Pets are still excluded from death drops and from bank seizure.
- Server rules (mine): pet HP is server-owned (the Pet Master Prototype 1 spec already treats pet HP as server state); the recall action is a client intent the server validates and cools down so the owner cannot recall at 1 HP and re-summon instantly to farm; recall and summon are rate-limited; pet HP carries between summons (no instant full heal) unless healed by rest or an item; Qi cost interacts (see the Qi design).
- Concerns (mine): the player must be able to SEE the danger in time on mobile (clear low-HP warning, big recall button); an owner who is dead or disconnected cannot recall (rule needed: pets are auto-recalled on owner death or disconnect, so they cannot be killed unattended); permanent pet death plus "never punish long grinders" needs a clear, avoidable cost.

## PvP rules (user)
- **PvP is ON in the open world, EXCEPT in safe zones. Thresholds (dungeons) are PvE only.**
- **A "PK" = killing a player WITHOUT their consent.** Only PKs trigger the bounty/debt system.
- **CONSENT NOTICE (user):** when a player is attacked in the open world, they get a SHORT-WINDOW notice to ACCEPT or DECLINE the fight. **If they fail to accept or decline before they die, the kill counts as a PK.** (My reading: Decline = no consent, so a death is a PK; Accept = consensual fight, not a PK.) **Window length: 10 seconds (user, 2026-11-07).** No answer in time counts as no consent (decline); Decline is the default. **During the window the attacker keeps fighting and the victim can fight back (user, option A): the window does not pause damage. A victim who dies before answering is a PK.** Concerns (mine): a kill within a few seconds gives the victim almost no chance to answer, so consider a short grace (placeholder: first 3 s of the window cannot be fatal) if alpha data shows it feels unfair; the prompt must be visible on mobile and with a slow connection; the server owns the timer.
- **ACCEPTING the fight (user): only means the kill is not a PK. Normal death rules still apply (the loser drops their items and loses currency).** Proposed with it: players under a protection level cannot accept open-world PvP; the prompt shows the attacker's level and a loss warning, with Decline as the default; prompts are rate-limited; the server records who attacked first, the prompt and the response for every kill.
- **Colosseum (user, LATER UPDATE):** consensual duels and betting, like a Roman arena. Duel kills are consensual, NOT PKs. Cautions (mine): betting moves money between players (match-fixing risk between alts); check Roblox's rules on betting/gambling-like features; in-game currency only, never Robux.

## Death rules (user)
- **On death a player drops ALL items on them, equipped gear included, EXCEPT PETS** (user plans something else for pets), and loses a share of currency (10-50%, see above). Banked items are safe (except PK debt). The starter set never drops.
- **PvP immunity after death: 60 seconds (user, option B, 2026-11-07), matching the owner-only loot window.** **If the protected player attacks another player, the protection ENDS immediately and they enter a COMBAT STATE (user).** **COMBAT STATE (user, option A, 2026-11-07): lasts a set time after the player's LAST attack on a player OR the last time a player attacked THEM (placeholder 15 s); each new player attack or hit refreshes it.** While in it the player cannot enter a safe zone, cannot use the bank, and cannot log out safely (a quit counts as a death). PvP fights only, not monsters. Concerns (mine): being hit puts a victim in combat too, so an attacker can trap a victim outside a safe zone (intended, but the victim should still be able to decline via the consent notice); a victim could also be kept in combat by repeated hits as a lock, so watch it; quit-as-death needs server-side tracking so crashes and Roblox disconnects are not unfairly punished (share the dungeon disconnect grace logic, placeholder); timer is server-owned. Concerns (mine): a long window can be used to move safely; the immunity must end on any player attack, not only kills; protection must not carry through zone or server changes in a way that can be exploited.
- **Open world: a dead player's dropped loot has owner-only protection of about 1 minute, then anyone can take it; it despawns at about 5 minutes.** Overflow drops (full inventory) have NO owner rule.
- **Dungeons: the open-world timers do not apply (my reading).** The dungeon resets when no one is left. A dead player with a party either **spectates or leaves the party/dungeon**.
- **Dungeon loot: a dead player's loot stays on the dungeon floor and ANY party member can take it.**
- **NO REVIVAL at foundation (user, option A, 2026-11-07).** A dead player respawns at a safe place (a town hub). Nothing brings them back mid-fight; a revive skill may come later through the skill framework. Respawn point is data (placeholder: nearest town hub). Concern (mine): in a dungeon a dead player who stays as a spectator must not block the party's scaling count (count living players only for scaling, or at spawn; see open item).
- **Disconnect mid-dungeon: grace window (placeholder 2 minutes) to rejoin the same dungeon; character stays in place and is safe meanwhile; otherwise counts as a death.** Needs server-side tracking so a rejoin cannot duplicate items.

## PK bounty and debt (user)
- Every PK puts a bounty on the PKer's head. **The PKer pays:** bounty is a share of their own money, capped by balance and per kill; the hunter who kills them receives it.
- **DEBT:** if the PKer lacks money, the bounty becomes debt, so they cannot dodge it by spending everything and banking the items.
- **Bank seizure:** if the PKer has debt AND items in the bank, those items are SOLD to pay the debt, and the proceeds go to whichever hunter killed the PKer (my reading: settled when a hunter kills the PKer; cash first, then bank items).
- **Sale terms:** the system buys seized items at a HAIRCUT (placeholder 50% of base value), cheapest first, NEVER pets, per-kill cap. A small, known money source; count it in the economy. ONE atomic, logged step.
- **Debt collection:** ALL of the PKer's earnings go to the debt, and they cannot spend until it is cleared (strictest option).
- Safeguards I recommend (awaiting user reaction): cap total debt; clear in-game warning before PKing and a visible "wanted" mark; cooldown per killer/victim pair; consensual duels and designated war zones excluded.
- Abandoning the character/alt to escape debt cannot be fully prevented; keep debt caps modest.

## Party scaling (placeholder numbers, untested)
- EnemyHP = BaseHP(level, type) x HpFactor(n); EnemyDamage = BaseDamage x DmgFactor(n); n = players in the instance.
- HpFactor(n) = 1 + 0.5 x (n-1)^0.85  ->  n=1: 1.0, 2: 1.5, 3: about 1.9, 4: about 2.3.
- DmgFactor(n) = 1 + 0.5 x ((n-1)/3)^0.85  ->  n=1: 1.0, 2: about 1.2, 3: about 1.35, 4: 1.5.

## Draft formula (placeholder shape)
- RawPower = class-supplied, already limited by the mastery cap (Pet Master: min(pet potential, Control)). Blacksmith: none.
- GearPower = ItemBudget(ItemLevel, Tier) x SlotShare(slot), plus quality and ForgedBonus (shared curve for all classes; see claude/foundation-items.md).
- BoostPool = min(PoolCap, sum of all boosts).
- TotalAttack = (RawPower + GearPower) x (1 + BoostPool)
- Damage = TotalAttack x SkillMultiplier x LevelFactor x CritFactor x (1 - Mitigation)   [later: x ElementMultiplier]; CritFactor = 1 on a normal hit, CritMultiplier on a crit.
- Mitigation = min(Cap, Guard / (Guard + K x AttackerLevel))
- Enemy attack = BaseDamage(level, type) x DmgFactor(n), then through the same Mitigation.
- EnemyHP = BaseHP(level, type) x HpFactor(n)

## Notes and risks (mine)
- Dropping all items plus a share of currency is a harsh death penalty; watch quit rates after deaths in the alpha.
- After 1 minute anyone can take a dead player's dropped gear in the open world; watch griefing/harassment (Roblox rules apply).
- Loot piles and forced bank sales must be server-owned, atomic and exploit-proof.
- Strict debt risks soft-locking or driving away PKers; watch in alpha data.
- Count gaming for party scaling: count players present at spawn and rescale smoothly. Only players count.
- Control XP has a relative-level rule; plain Player EXP has none yet.
- Down-entry lets a high-level player carry a low-level friend in a low-rank Threshold; check in alpha data.
- Blacksmith cannot fight: it is defenceless in the open world; handled by safe zones and towns (see claude/foundation-items.md).

## Open
1. ~~Safe zone design~~ DONE (fixed places, no attacks inside). Still open: loot from player kills; ~~PvP immunity duration~~ DONE (60 s; attack ends it and starts combat state); ~~combat state rules~~ DONE (15 s after last attack or being attacked; blocks safe zone, bank, safe logout); ~~consent window length~~ DONE (10 s); ~~beginner protection level~~ DONE (mutual protection at level 10 and below).
2. ~~No revival~~ DONE.
3. ~~Rank ladder~~ DONE (five ranks, level bands placeholders). Names TBD.
4. ~~Loot ownership for parties~~ DONE (personal loot).
5. ~~Party count~~ DONE (everyone who entered, never reduced).
6. BoostPool cap; LevelFactor floor/ceiling; Mitigation cap; K; hits-to-kill table per level band (tune from alpha data).
7. ~~Crits~~ DONE (shared crit chance and multiplier via boost pool). ~~Healing and shields~~ DONE (regen + potion; shield later as a skill).
8. ~~Player EXP for Blacksmith~~ DONE (forging only; no combat).
9. Pets: DIRECTION decided (pets can die; owner sees a health tracker and can recall them to Spiritual Space). Fainting decided (rest or revive item). Recall decided (10 s cooldown, no heal). Owner-death rule decided (pet stays and fights; auto-recalls after the last enemy dies; owner can recall from any distance). Disconnect = auto-recall; pets fight players and a pet kill is the owner's PK. Pet rules DONE.
10. Colosseum design (later update): duels, betting rules, Roblox policy check.
11. ~~Item/currency questions~~ DONE in claude/foundation-items.md (bank capacity, shared GearPower curve).
