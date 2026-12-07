# Foundation 2: Item and Currency Model v1.0.0.25 (design only, DRAFT, nothing tested)

Last updated: 2026-11-05 (later). Second foundation piece, after claude/foundation-combat.md. Decide one question at a time; save each decision here.

## Decided
- **Item identity:** every item has a Tier and an Item Level. Mastery level gates the Tier you can use (class-template rule). Item Level sets the item's power within its tier. Forging quality adjusts final power a little around that value.
- **Tier ladder (user): gear shares the four pet tiers: Common, Epic, Legendary, Mythic.** Item Level carries the finer progression across mastery levels 1 to 100 inside each tier.
- **Forging EXP scales with the forged item's power and tier** (user, class-template). Cheap items pay about nothing at high Will.
- **Gear slots (user): six slots: Weapon, Helm, Chest, Boots, Gloves, Charm (one accessory).** Slots are data-driven so more can be added later.
- **Materials come in one family per tier; upgrades add "+" levels to an item, paid with materials and in-game currency.**
- **Upgrade failure (user): failure only wastes the materials and currency. The item is never lowered or destroyed.**
- **Materials DROP IN DUNGEONS** (user).
- **World-wide guild stock: DISREGARDED (user).** A global black market is a later idea tied to the trading update.
- **Guild shop has TWO shelves (user):** system shelf (always available, fixed prices, sells materials and upgrades, players may sell materials back low) and guild shelf (guild-owned stock fed by members' sales, members only, cheaper). **The guild treasury pays members who sell to the guild shelf.** Closed loop; a small cut is a sink. If the treasury is empty the shelf cannot buy until it refills.
- **ONE in-game currency (user), earned by playing. No premium currency.**
- **Revenue (user): Robux can buy in-game currency and materials. NOT real power: "only through grinding you can become stronger."** EXP, mastery XP and Spiritual Space capacity are never sold.
- **Bought CURRENCY is NOT transferable (user): account-bound.**
- **Bought MATERIALS ARE transferable (user).**
- **The leak is ACCEPTED (user):** bought materials can be sold to the shelves for currency. Revisit if abuse shows in alpha data.

## Currency death penalty (user, 2026-11-03; REPLACES "currency never drops")
- **On death a player loses a share of their TOTAL currency, so hoarding millions yields no benefit** (user's aim).
- **The share scales with wallet size: small wallets lose a MINIMUM of 10% (user's floor, so beginners do not suffer much), rising to a maximum of 50% for very large wallets.** (User's earlier range was 25-50%; the floor is now 10%.)
- **Lost currency VANISHES (my proposal, no objection yet):** it is a money sink, not a pickup. A pickup would let others take bought, account-bound currency and would make PKs profitable.
- **"Large" wallet = RELATIVE TO MASTERY LEVEL (user, option A, 2026-11-05).** A "normal wallet by level" table says what a typical player holds at each mastery level. At or below normal: 10% loss. Rising smoothly to 50% at about 10x normal (placeholder shape). Hoarding means being far above normal for your level, so a veteran holding millions is not punished for being a veteran. The table is tuned from alpha data; stored as data, not code.
- Concerns (mine): together with "all items drop", still a harsh death penalty for casual players; no currency bank, so players must spend or lose; the table must be tuned from alpha data (an inflated table lets hoarders off cheap, a deflated one punishes normal play). Watch quit rates after deaths.

## Currency faucets and sinks (user, option A, 2026-11-05)
- **Faucets: currency enters ONLY by (1) selling materials and loot to the shelves, and (2) a small flat payout from quests and dungeon clears.** Monsters drop materials and loot, NOT currency. Every payout is tied to a sale or a finished task, so long grinding pays steadily but cannot flood the economy.
- **Main tuning knob: the system shelf's buy price.** One data table; change it in one place to fix inflation or deflation.
- **Sinks so far:** death loss (10-50% of wallet, vanishes), guild-shelf cut, upgrade costs, 50% haircut on seized bank items.
- Bought currency (Robux) is a separate faucet: account-bound, granted once per receipt.
- Concerns (mine): no currency numbers yet (payout sizes, shelf prices) - placeholders until alpha; needs a faucet/sink dashboard (instrumentation, Foundation 4) to watch total currency minted vs removed per day; if loot sells too well, grinding materials becomes the only faucet and one farm spot dominates, so prices may need diminishing buy price per item per day (only applied to the shelf, never to the player's time).

## Bank capacity (user, option C, 2026-11-05)
- **Items only. A small FIXED number of free slots; more slots can be bought with Robux or in-game currency.** Mastery level does NOT change bank size (Spiritual Space stays the only mastery-capped storage).
- Storage only: a bank slot never adds power, EXP or mastery, so it stays inside "not real power".
- Concerns (mine): sits close to pay-for-convenience; keep the free slot count large enough that normal play never feels blocked, and cap total purchasable slots so the bank cannot become unlimited hoarding; slot-buy steps cost more each time (currency sink); each purchase granted once per receipt; bank contents are the pool for PK debt seizure, so more slots = more seizable items (already handled: per-kill cap).
- Numbers (free slots, step prices, max slots) are placeholders for alpha.

## GearPower (user, option A, 2026-11-05)
- **One shared curve for all classes.** GearPower = ItemBudget(ItemLevel, Tier) x SlotShare(slot). Classes differ only in WHICH stat the gear feeds (e.g. Pet Master gear feeds Control-linked effects), never in the curve. One table to tune.
- **Research (user asked; WoW is the best-documented source):** WoW uses a per-item "budget" from item level, split by slot weight: 2H weapon 100%, 1H 66%, off-hand 33%; chest/legs/head 100%, shoulders/gloves/belt/boots 75%, cloak/bracers 56% (each step 75% of the one above); jewelry has little primary stat but big secondary stats. Item level grows linearly, about 1% per level (primary stats ~0.94%). Quality is a flat multiplier: Superior = Uncommon x1.1, Epic = Rare x1.25. Weapon dominates damage; WoW later did a "stat squish" to cut huge numbers. Sources: [Stat budget (Warcraft Wiki)](https://warcraft.wiki.gg/wiki/Stat_budget), [Slot Strength and Item Budget](https://wowutils.com/loot/slot-strength). Search results for Diablo / Path of Exile / Grim Dawn gave only forum threads, so I did NOT verify their curves; do not treat them as confirmed.
- **What we copy (principles, not numbers):** per-slot weights, linear Item Level growth inside a tier, tier as a flat multiplier, weapon the biggest share. **What we avoid:** huge numbers (WoW needed a squish), so keep values small from day one.
- **Placeholder six-slot shares (mine):** Weapon 40%, Chest 20%, Helm 15%, Gloves 10%, Boots 10%, Charm 5% (sum 100%). Shares are data, tunable.
- **Placeholder tier multipliers (mine):** Common x1.0, Epic x1.25, Legendary x1.5, Mythic x1.8. Item Level within a tier is linear. Forging quality is +/- a few percent.
- **Hard limit (from Foundation 1):** gear cannot exceed what mastery lets you equip, and the BoostPool cap still applies, so gear never breaks the damage formula.
- Concerns (mine): weapon at 40% makes weapon swaps decide power, so the PK drop rule hurts most there (accepted, matches "high risk"); one curve may make the Blacksmith's forging feel samey (handled later by forging technique bonuses); numbers all placeholders until alpha.

## Forging flow (user, option A, 2026-11-05)
- **Recipe-based.** The Blacksmith picks a recipe (item, Tier, Item Level). Technique mini-games decide only QUALITY, which moves final power a few percent around the base value. Anyone can use the item; only Blacksmiths can make it.
- **User addition: forging accounts for BOTH Will and player level.** Will (mastery) gates which Tier and Item Level you can craft, and sets your quality range. Player level also counts. **Split (user, option A, 2026-11-05): Will gates the Tier you can craft and sets your quality range; player level gates the top Item Levels inside that Tier.** Each stat has one job. Pure crafters still need some player level, so combat is not skippable entirely. Thresholds are data tables, placeholders.
- **User reasoning:** being a Blacksmith needs rigorous grinding, so few players will pick it ("a small player will pick this class"). My reading: a small share of players will choose it, so it must be rewarding and a Blacksmith's items must stay in demand. If the user meant something else (for example low-level players), correct me.
- Concerns (mine): few Blacksmiths means gear supply and crafting demand are thin, so non-Blacksmith players need another route to gear (dungeon drops) so the economy does not depend on one class; Blacksmith EXP from forging is only worth it if items sell, so demand and recipe prices need a floor; two gates (Will plus player level) must not make the class feel locked; all numbers placeholders.

## Blacksmith Player EXP (user, 2026-11-05; REVISED: supersedes the earlier "A + B combined")
- **The Blacksmith has NO combat abilities and earns NO player EXP from dungeons or battles (user).** Reason (user): they create items, so hoarding and fast levelling could occur.
- **Player EXP for a Blacksmith comes ONLY from forging, with a DIMINISHING-RETURN curve tied to the forged item relative to player level** (user). Forging well below your level pays almost nothing; at or above it pays the most. Will (mastery) is also earned from forging.
- Placeholder shape (mine): ForgeEXP = BaseForgeEXP(item power, tier) x Curve(ItemLevel / PlayerLevel), about 1.0 at or above parity, falling smoothly toward ~0 far below.
- Guild shop still never sells EXP.
- **Consequences to resolve (mine):** (1) ANSWERED below (materials via shelves and players). (2) The Blacksmith is defenceless in the open world, so safe zones and the consent rules matter more. (3) Rank restriction for Thresholds: a Blacksmith's player level rises only by forging, so they may never reach dungeon ranks (maybe fine). (4) Combat formula: Blacksmith supplies no RawPower. (5) Old decision "Blacksmith also has combat skills and a skill tree" is REMOVED; the Blacksmith's tree is crafting-only.
- Concerns (mine): forging cheap items repeatedly is the exploit, handled only if materials are not nearly free; a PROPOSED soft daily forge-EXP cap (not decided; honest grinders must never be throttled); the server computes forge EXP from the recipe, never from client input; log ForgeEXP per player for alpha tuning; forge EXP rate sets how fast the class levels, so tune it from alpha data.

## Blacksmith materials and safety (user, option A, 2026-11-05)
- **Materials reach Blacksmiths through the shelves and other players.** Dungeon fighters sell drops to the guild shelf or directly to Blacksmiths (direct trading arrives with the later trading update; until then the shelves are the route). Blacksmiths work in towns and safe zones.
- Builds class interdependence: fighters need forged gear, Blacksmiths need fighters' materials.
- Remaining hazard: open-world travel between towns (PvP is on outside safe zones). A Blacksmith drops all items on death like everyone else.
- Concerns (mine): until trading exists, shelf buy and sell prices decide whether Blacksmiths earn a living, so system shelf prices for materials must leave a profit margin on forged items; Blacksmiths carry valuable gear and materials, which makes them PK targets, so bank use and safe-zone coverage matter (watch alpha data); if too few fighters sell materials, supply dries up, so guild shelf stock needs monitoring; a Blacksmith-only town hub may be worth a later look.

## Loot tables (user, A + C middle point, 2026-11-05)
- **Per-enemy-type loot tables, in data.** Normal enemies drop MATERIALS of their level band. Elites, bosses and Thresholds (gates) drop materials PLUS a chance at finished gear. No currency drops.
- **Middle point (my design of the user's A/C blend):** dropped and forged gear use the SAME shared curve (Tier, Item Level). **User addition (2026-11-05): "forged is better" is ADDED as a flat ForgedBonus on top (option C's rule): forged gear is always at least one step better than a drop of the same Item Level (placeholder +10% power, one data constant).** The Blacksmith's edge is the ForgedBonus, a higher QUALITY ceiling and UPGRADES:
  - Dropped gear rolls quality in a NARROW band (placeholder: -5% to +5% around base power).
  - Forged gear can reach a HIGHER quality ceiling through the mini-games (placeholder: up to +15%), and a good forge always beats an average drop of the same Item Level.
  - "+" upgrades are a Blacksmith service, so only forged or Blacksmith-upgraded gear climbs high. Dropped gear can be upgraded only by a Blacksmith too.
  - Higher-rank Thresholds raise the odds of higher Tiers (the user's "higher loot quality" for gates).
- **Tier odds (my proposal, not decided):** Mythic gear is forge-only; Legendary can drop only from top bosses and top-rank gates at low odds; Common and Epic drop widely. Keeps Blacksmiths essential at the top while fighters still get drop moments.
- Concerns (mine): ForgedBonus plus the higher quality ceiling stack, so forged gear may out-scale drops too much; tune both from alpha data, and keep the total forged advantage inside the GearPower share so the BoostPool cap and mastery gates still bound power; the quality band widths are what keeps Blacksmiths relevant, so tune them from alpha data; "forged beats drop" must not make drops feel worthless (a good drop still beats a forged item one Item Level lower); drop odds must be server-rolled, logged and never shown as paid (no random-outcome Robux purchases).

## Party monster-drop ownership (user, option A, 2026-11-05)
- **Personal loot.** Each party member gets their OWN separate roll from the enemy's loot table and sees only their own drops. No loot fights, no stealing, matches "every contributing player gets full XP". Contribution rule (my proposal): only members who dealt damage or were in range count.
- Concerns (mine): a full party multiplies total materials entering the economy, so per-player drop rates may need a party-size factor (tune from alpha data); the server rolls and logs each member's drop separately; drops go straight to the owner's inventory or a private pile (no pickup race); inventory-full handling is still open.

## Inventory full / overflow drops (user, option A with change, 2026-11-05)
- **Inventory has a carry limit counted in slots; materials stack.** The player gets a clear warning when it is nearly full.
- **If the inventory is full, the drop simply DROPS on the floor where the enemy died. There is NO owner rule for it (user): anyone, party or not, can pick it up.** It despawns at the normal timer (about 5 minutes).
- **My reading (please correct):** "no drop owner rule" applies to overflow drops only. The earlier death rule (1 minute owner-only protection on a dead player's dropped loot, open world) is UNCHANGED.
- Concerns (mine): overflow in the open world can be grabbed by other players, so a full-inventory player risks losing high-tier drops to anyone nearby (a griefing and kill-steal surface; fine in dungeons where only the party is present); personal loot's "no pickup race" benefit applies only while the inventory has room; consider a warning icon and a quick "drop or auto-stack" prompt; carry limit size and whether materials stacks count as one slot are placeholders.

## Item base value (user, option A, 2026-11-05)
- **Base value = formula from the item's GearPower (Tier and Item Level) plus the cost of its materials**, computed on the server from data. Forging quality adds a small bonus. One number to tune. Used for shelf buy prices and the seized-item sale (50% haircut).
- Concern (mine): materials cost must exist as a number for every material, so material base prices are the first table to fill in; do not let value rise with market trading (option C was not chosen).

## Revenue vs power: my analysis
- Buying currency or materials is a shortcut to gear, so it is partly pay-for-progress, not pure convenience. Limit that supports the user's rule: raw power is capped by mastery, gear tier is gated by mastery, the boost pool is clamped. Purchases reach the mastery ceiling sooner but never above it. Mastery, EXP, Control and Spiritual Space are earned only by playing.
- Purchases are granted once per receipt (the repo's DataService has a GrantOnce helper).
- Roblox: developer-product sales are common; random-outcome purchases are restricted (not legal advice; check current policy).

## Concerns about a global black market (mine, for the later update)
- Overlaps the later trading system; trade backdoor between alts; real-money-trading and scam risk; Roblox rules on item trading must be checked; shared world-wide listings need a sharded or eventually consistent design.

## Carried over from Foundation 1
Bank, death drops, dropped-loot timers, bank seizure sale terms and the guild-shop rule are defined in claude/foundation-combat.md (single source of truth); this doc holds only the item-side numbers (bank capacity, base value, loot).

## To design (in order)
1. ~~What counts as a large wallet~~ DONE (relative to mastery level).
2. ~~Currency sources (faucets) and sinks~~ DONE (sell-loot + quest/dungeon payout; numbers TBD from alpha).
3. ~~Bank capacity~~ DONE (fixed free slots, buy more; no mastery cap).
4. ~~GearPower and Item Level mapping~~ DONE (shared curve, slot shares, tier multipliers; numbers TBD).
5. ~~Forging flow~~ DONE (recipes; mini-games set quality; Will + player level gate). Technique mini-game designs: later, with the Blacksmith tree.
5b. ~~Will vs player-level gate split~~ DONE (Will = Tier + quality range; player level = top Item Levels in tier).
5c. ~~Blacksmith Player EXP~~ DONE (forging only, no combat, diminishing curve). Player level needed per Item Level: a data table, set in alpha.
6. ~~Base value of items~~ DONE (formula: GearPower + material cost).
6b. ~~Blacksmith materials and safety~~ DONE (shelves and players; towns and safe zones).
7. ~~Loot tables basics~~ DONE (materials from all; gear from elites, bosses, gates; narrow quality band vs forged ceiling).
7b. ~~Party monster-drop ownership~~ DONE (personal loot).
8b. ~~Inventory-full handling~~ DONE (overflow drops to floor, no owner).
8. Guild treasury rules (withdrawal, roles) when guild design starts.

## Open notes
- Pets are not items for death/seizure purposes; the user plans something else for pets.
