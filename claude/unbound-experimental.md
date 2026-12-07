# UNBOUND Experimental: General Game Notes v1.0.0.6 (hub; design only, DRAFT, nothing tested)

Last updated: 2026-12-07. Purpose: ONE place for everything that is general to the whole game (not specific to one class or one foundation system), plus a map that sorts every project doc by its use. "UNBOUND" is the game's WORKING TITLE (user, 2026-11-20); the name may still change before launch. Newest decision wins. When a general note conflicts with a foundation doc, the foundation doc wins.

## 1. Document map (sorted by use)
| Use | Doc | Status |
|---|---|---|
| General game notes (this file) | claude/unbound-experimental.md | current |
| Plan, scope, measures, concerns | claude/pet-master-roadmap.md (v1.0.0.10) | current |
| Foundation 1: combat, stats, PvP, death, pets in combat | claude/foundation-combat.md (v1.0.0.41) | current, source of truth |
| Foundation 2: items, currency, forging, loot, bank | claude/foundation-items.md (v1.0.0.25) | current, source of truth |
| Foundation 3: skills, trees, respec, equipped slots | claude/foundation-skills.md (v1.0.0.15) | current, source of truth |
| Foundation 4: instrumentation, metrics, cheat signals, sampling | claude/foundation-instrumentation.md (v1.0.0.7) | current, source of truth |
| Design completion proposals (all remaining open items) | claude/design-completion-proposals.md (v1.0.0.4) | PENDING USER REVIEW |
| Class rules (shared mastery rule, class table, Blacksmith) | claude/class-template.md (v1.0.0.5) | current |
| Pet Master class design (Control, Spiritual Space, pets, Qi) | claude/pet-master-design-notes.md (v1.0.0.20, class-only) | current |
| Pet Master build-ready details (numbers, data, remotes, trees, alpha species) | claude/pet-master-build-design.md (v1.0.0.1) | PENDING USER REVIEW |
| User's older tooling and game notes | claude/notes.md | user's own, not edited |
| Retention research report | sent to the user as a file; key points are in section 7 below | reference |

## 2. Vision and principles (user)
- An enjoyable, immersive Roblox game where millions of players share moments and ideas. Not pay-to-win, not "brainrot". Goal: change the world of Roblox games.
- Simple on the surface, complex underneath: few numbers, deep interactions.
- **Never punish long grinders.** No time-based caps or penalties. Only cheaters (behavior-based detection) are throttled.
- Balanced grind: steady, predictable gain per hour. Roblox audience: no endless grind.
- Retain players for years. Status and titles are rewards, not just strength.
- Solo developer: keep scope small; data-driven content, reuse, ship in slices.
- Economy first; trading later.
- Originality: avoid copying names, characters, rank letters or designs from other IP. Mechanics and ideas are fine. Check Roblox IP rules before launch (not legal advice).
- Scale target: millions of average players across many Roblox servers; about 50 players per server (user figure, not verified against current Roblox limits).
- Project working rules: design only until the user says we move to the codebase; label every file with a version; every code output goes through the Quality Gate (Approval Gate, Analysis, Draft Output, Quality Critique).

## 3. Architecture (approved): core game vs class plug-in
- Core (all classes): player data and saving, Player EXP level, mastery framework, enemies and damage, kill credit, loot, dungeon engine (Thresholds), parties, random spawn scheduler (server time), quests, guilds, factions, titles, economy, anti-cheat, season and story state.
- Class plug-ins (Pet Master, Warrior, Mage, Blacksmith): supply a mastery stat, skill trees as data, a resource, and a kill-credit hook. Core never mentions pets; a class never touches the DataStore directly.
- Four classes: Pet Master (Control, Qi), Warrior (Resolve), Mage (name TBD), Blacksmith (Will; no combat). Details: claude/class-template.md.
- Repo note: `PetManager.luau` (955 lines, CRLF) mixes both layers; first thing to untangle when we reach the codebase. Do NOT change now.

## 4. World, story and seasons
- A normal RPG world full of quests and side quests; the story unfolds slowly, season by season.
- Dungeon entrances are called **Thresholds**. Default Thresholds are always available (main levelling path), in fixed ranks the player chooses. Random Thresholds spawn rarely (higher-level enemies, better loot). Rank ladder: five ranks (level bands placeholders: 1-10, 11-25, 26-50, 51-75, 76-100); names TBD, original.
- Lore: a slow-reveal mystery. Origin of Thresholds unfolds season by season (another world vs the monster within us stays open).
- Season length about 6 months (one story chapter per season, two a year), chosen because the user is a solo developer. Seasons reset rankings and the throne, never player progress.
- Season leader (faction/guild) can be challenged for the "throne" (later update; details parked).
- Story delivery (proposals): current chapter is global config read by every server (mechanism unverified); lore through quests, item and pet descriptions, world changes; never lock power behind a season; "Chronicle" story log plus recap for late joiners; build chapters from reusable data; announce a roadmap so long gaps feel intentional; mid-season events fight the content treadmill.

## 5. Systems that are general (decided; details in the foundation docs)
- **Thresholds engine:** one data-driven engine with three entrance types (default, random, named trials such as a level 90-100 gate). A new dungeon is new data, not new code. In-server instance far from the map in a pre-allocated slot grid; cap concurrent dungeons per server; enemies inactive unless players are inside; full cleanup. Lock rule: once a player enters a Threshold, no one else can; groups enter as a party (cap 4). Open: server shutdown mid-run rule.
- **Random spawns:** rate-limited by SERVER time with random gaps and a minimum gap so server hopping is not rewarding. Placeholders: uncommon 1-2 h, rare 4-6 h, top tier about 10 h mean. Risk: event sniping (lock plus local-only announcements).
- **Two separate progression tracks:** Player EXP level (Grim Dawn style: skill points, skill upgrades, attribute upgrades such as HP and speed) and each class's mastery stat (for example Control). Enemies have levels; mastery XP compares enemy level to your MASTERY level.
- **Progression:** XP to clear level L = 100 x L (one data table); total level 1-100 is 495,000 XP; high levels are slowed by the level-based curve, not time played; the last stretch (for example 90-100) has a gate (trial or boss). Pacing target about 100-150 hours to max mastery (placeholder).
- **Combat, PvP, death, pets in combat:** see claude/foundation-combat.md (damage formula, party scaling, PK and bounty, safe zones, combat state, beginner protection at level 10 and below, no revival, pet fainting and recall).
- **Items, currency, forging, loot, bank:** see claude/foundation-items.md (four tiers, six slots, one account-bound currency, personal loot, Blacksmith forging and no combat).
- **Anti-abuse:** server-spawned, server-validated kills only; each enemy id pays once; XP only to players who did real damage; no purchasable mastery XP; behavior-based cheater detection with silent throttling, logged; XP on kill events only, saved via SaveSoon. No daily/hourly caps.
- **Monetization:** cosmetics and convenience; Robux can buy currency and materials but never power, EXP, mastery or Spiritual Space capacity. Random-outcome paid items are avoided (Roblox rules).

## 6. Plan and build order
Full plan, alpha scope, build list, measures and concerns: claude/pet-master-roadmap.md. Design order: Foundation 1 (done, draft), Foundation 2 (done, draft; guild treasury parked), Foundation 3 skill framework (done, draft; claude/foundation-skills.md), Foundation 4 instrumentation (done, draft, 2026-12-07; claude/foundation-instrumentation.md), then class skill trees (Blacksmith crafting-only first). Proposals for every remaining open item: claude/design-completion-proposals.md (pending user review). Build phase (not started) needs approval at each gate.

## 7. Retention research (2026-11-08; source: research report "RPG retention core loop analysis")
Key points:
- Top RPGs (Blox Fruits, Genshin Impact, ARPGs) keep players by stacking return reasons on several clocks: minutes (spawns, stamina), days (dailies), weeks (resets), months (updates, seasons), years (new regions). Each layer should be cheap to skip.
- Players mostly leave over trust and quality failures: early grind, pay-to-win perception, chore anxiety that punishes absence, rushed updates, launch-day service failures (party and matchmaking). These cluster on the gacha, paid-refill and time-gated parts this design drops.
- Roblox discovery ranks on play days across D1, D2-7 and D8-28 and counts at most 60 minutes of playtime per user per day: daily-return design is rewarded over marathon sessions. Random-outcome Robux purchases need odds disclosure and policy checks (avoided). Chat needs an age check, so party bonds should not depend on text chat.
- Evidence is thin: no source measured the retention effect of any technique; Blox Fruits and Roblox figures come from third-party sites that contradict each other; open-world PvP retention is unresearched. Treat recommendations as hypotheses.

What to track from the first alpha build: D1, D7, D30 return rates per new-player group; where players quit; deaths followed by a quit; party formation rate and session length; economy (currency minted vs removed per day, forge EXP per player, wallet-by-level).
Significance: no trustworthy outside benchmark exists (typical D1 quoted from about 6-10% to 45-60%, no stated method), so the project's own numbers are the only valid ones and overrule the report when they disagree.

Top recommendations (ordered by evidence strength; later ones are weaker):
1. Drive a layered content clock from config tables: rotating spawns, a short daily goal with catch-up and no streak loss, a weekly Threshold modifier, seasonal drops.
2. Fix the first hour first: the core loop inside the first minute, varied early levels, tested on mobile.
3. Make the endgame skill-expressive and always available: Threshold tiers with player-chosen difficulty, tangible rewards plus a leaderboard.
4. Class and mastery variety for replay value; avoid hard nerfs mid-season.
5. Account-bound currency and convenience-only boosts.
6. Clear UI for PvP consent, bounty and anti-grief rules; disclose violence in the content rating (retention impact unevidenced).
7. Load-test party and teleport services before every content drop.
8. Protect content quality over cadence; a cadence a solo pipeline can sustain; old events return on rotation.
9. Non-chat social features: a server-wide community counter, party bonuses, emotes (weak evidence).

## 8. Repo facts worth keeping (verified, main @ 34f6d0b, read-only clone)
- Pet command state (FOLLOW/WANDER/ATTACK/DRAG) is client-owned.
- Server `AttackImpact` (PetManager ~L894) damages other players only, constant `DEVOUR_DAMAGE = 25`; needs skill "Devour"; cooldown 1.0 s. Stage 1-2 pets have `Skills = {}`. `Stats.Power` exists but is unused.
- Taming exists: `PetTaming_*` modules, `PetTaming_Service`, `MagicCircleService`, remotes `RequestTame`, `TameNickname`, `TameFinish`.
- Pet saved fields: Id, Species, Stage, XP, Level, SizeMultiplier, Nickname. No tier, bond, faintedUntil or HP field.
- DataService/ProfileSchema (schema v1, session lock, autosave 60 s, SaveSoon 8 s, `GrantOnce` receipt helper, one key per player). `ProfileSchema.progress = {level, xp, stats, flags}` placeholder.
- No items, gates, parties, quests, enemy damage path or server-side pet HP exist yet.
- Git: sandbox clone is read-only; push refused (no GitHub link). A local commit 3c70fcf holds old planning docs and was never pushed.

## 9. Open questions (general; class and system questions are in their own docs)
1. Foundations 1-4 are design-complete (Foundation 4 on 2026-12-07); proposals for the remaining items below are in claude/design-completion-proposals.md (pending review). Foundation 3 (open details are listed in claude/foundation-skills.md, Status).
2. Guild treasury rules (withdrawal, roles) and the guild surface for alpha.
3. Original names for the Threshold rank ladder; Mage mastery name; class resource names.
4. Server shutdown mid-run rule; throne frequency and rules; quest system design.
5. Number tuning from alpha data (all numbers are placeholders).
6. Foundation 1 is complete except numbers; loot from player kills is believed covered by the death rules (confirm).
7. Overflow-drop "no owner" rule: confirm it applies only to overflow drops (death-drop 1 minute owner window unchanged).
