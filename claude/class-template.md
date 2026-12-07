# Class Template v1.0.0.5 (design only; companion to design-notes and roadmap)

Last updated: 2026-11-05.

## Rule (APPROVED by user, option A)
Every class uses the SAME mastery rule: **the mastery level caps the tier of what you can use and how much you can keep.** One cap system lives in the core; classes differ in resource, basic kit, play style and XP source. Varied per-class mastery systems are deferred to a later update.

## Template per class (foundation level)
- A mastery stat that levels up from use. Each class DECLARES its XP sources as data.
- One resource that limits how long you can act.
- A basic kit: one attack, one defend/move, one signature action. (Blacksmith exception: no combat kit, see below.)
- Skill tree: designed now, ships AFTER the alpha (assumed; user earlier said no skill trees at launch).

## Classes (names are placeholders unless marked)
| Class | Mastery stat | Caps | Resource | Signature action | Mastery XP source |
|---|---|---|---|---|---|
| Pet Master | **Control** (final) | pet stage/tier held, Spiritual Space, active summons | Qi | Command the pet | Battles |
| Warrior | **Resolve** (final) | highest gear tier usable, gear storage | Stamina (placeholder) | Guard-and-counter stance | Battles |
| Mage | "Focus"-style (name not final) | highest spell tier, spellbook size | Mana (placeholder) | One chargeable spell | Battles |
| Blacksmith | **Will** (final) | highest item tier forgeable, workshop space | Heat or similar (placeholder) | Forge/upgrade an item | Crafting (forging) |

## Blacksmith decisions (user)
- Will is earned through crafting, not only battles (exception to "EXP only from battles" for this class's mastery).
- **Craft techniques are mini-games, with a default set built into the class.**
- **Forging EXP scales with the forged item's power and tier** (cheap items pay ~0 at high Will).
- **2026-11-05 CHANGE (user): the Blacksmith has NO combat abilities and earns NO player EXP from battles or dungeons**, because they create items and hoarding plus fast levelling could occur. This replaces the 2026-11-03 decision that the Blacksmith also has combat skills and a combat tree.
- **Blacksmith player EXP comes ONLY from forging**, with a diminishing-return curve tied to the forged item relative to player level (details in claude/foundation-items.md).
- **Forging gates:** Will gates the Tier you can craft and your quality range; player level gates the top Item Levels inside that Tier.
- The Blacksmith's skill tree is crafting-only.
- Guardrails (proposed): crafting consumes materials (from dungeons, guild shop or other players); quality depends on mini-game skill.

## Open
- Mage mastery name; Warrior/Mage/Blacksmith resource names.
- Whether classes feel distinct under one shared rule (revisit after alpha feedback).
