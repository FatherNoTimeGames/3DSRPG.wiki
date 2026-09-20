[[Home]] > [[Unit Build & Specialization]] > Skills

# Skills

Skills define what a unit can do. They are unlocked with skill points, improve through use, and are governed by stats. Skills are assembled from [[Behavior Blocks]] and carry their own scaling, charge costs, ranges, and payloads. This page defines the skill system's rules and framework. The catalog of individual skills is maintained on the [[Skill List]] and category-specific pages.

---

## 1. Anatomy of a Skill (Locked Structure)

Every skill is a data object with the following fields. Per the [[Engineering & Modding Direction|Design Principles]], all fields are editable without touching core code.

- **Name / ID**
- **Category:** The player-facing unlock tree. (Weapon, Armor, Support, Technique, Magic).
- **Behavior Family:** The internal engine tag defining the skill's singular mechanical purpose (e.g., Damage, Heal, Buff, Debuff, Movement, UnitControl, TerrainModify).
- **Activation Mode:** How the skill is used in combat (Passive, Action, Active Skill, Reaction).
- **Scaling:** Stat weights, configurable per skill. Multi-stat scaling is supported.
- **Behavior Blocks:** The chained effect blocks the skill executes.
- **Level & Proficiency:** Current level (1 to category cap) and a visible progress bar toward the next level.
- **Unlock Cost:** Skill points required to unlock (level 1).
- **Unlock Prerequisites:** Cross-category eligibility conditions OR level thresholds of related previous skills.
- **Payload List:** The specific attacks, spells, or arts the skill grants access to, gated by skill level.
- **Resource Costs:** Charge Time cost and/or Mana cost.
- **Range / Shape:** Targeting rules.
- **Friendly Fire Flag:** Whether piercing/AOE payloads affect allies.
- **Recommendation Thresholds:** Base stat values that mark the skill as "recommended".
- **Tooltip Text:** Explicit, unambiguous language.

---

## 2. The Action vs. Active Skill Paradigm (Locked)

To maintain turn structure clarity, the system enforces a strict division of labor between the Action component and the Active Skill component.

- **The Action Component (The "Payload"):** Used for anything that causes damage, interacts with the environment, or applies a primary effect. Basic Attacks, Casting Spells, Using Items, and executing Weapon Arts all use the Action component.
- **The Active Skill Component (The "Modifier"):** Used strictly for modification, utility, and tactical setup. Active Skills **cannot cause direct damage**. They apply self-buffs, change stances, grant movement modifiers, or alter the behavior of the *next* Action. 
  - *Example:* "Mighty Strike" is an Active Skill. It costs mana/charge, modifies the unit's state, and dictates that their *next* Action (a Basic Attack) will deal guaranteed critical damage.

---

## 3. Skill Categories (Current Direction)

Categories represent the player-facing unlock trees. 

- **Weapon Skills:** Blade, Polearm, Blunt, Staff, Fists, Bows, Crossbows, Firearms, Axe, Exotic, Spellbooks, Shields.
- **Armor Skills:** Heavy Armor, Medium Armor, Light Armor, Clothing.
- **Support Skills:** Healing, buffing, and utility magic.
- **Technique Skills:** Non-magic tactical abilities (Steal, Sneak, Recruit, Overwatch).
- **Magic Skills:** Fire, Ice, Water, Lightning, Earth, Air, Light, Dark.

*Note: Reaction and Passive are Activation Modes, not Categories. A skill from any category can have a Passive or Reaction activation mode.*

---

## 4. Skill Levels: Unlocking, Improvement, Caps

### Unlocking (Locked)

- **Skills are unlocked by spending skill points.** Unlocking sets the skill to level 1.
- **Skill points do not raise skill levels above 1.** Levels above 1 are earned through use only.
- **Unlock Prerequisites:** May require cross-category eligibility (e.g., "Any Level 2 Melee Skill") OR a level threshold in a specific prerequisite skill (e.g., "Requires Fire Magic Level 3").

### Improvement Through Use (Locked Principle)

- **Using a skill grants proficiency.** When accumulated proficiency crosses a visible threshold, the skill levels up.
- **Thresholds scale with level:** Each level requires more uses than the last.
- **Qualifying uses:** Any genuine use counts, including misses. 

### Level Caps (Deferred)

- Exact level caps per category are deferred until the full payload/unlock structure for each category is mapped out. 
- Similar skill types will share caps; caps will not be universal across all types.

---

## 5. Payloads: Spells, Abilities, Weapon Arts

- **A skill grants access to payloads.** Unlocking Fire Magic grants access to the Fire payload list; individual spells gate behind Fire Magic levels.
- **Each payload is its own data entry:** behavior blocks, scaling, charge/mana cost, range/shape, friendly fire flag, tooltip text.
- **Weapon Arts:** Special high-level payloads of weapon skills. 
  - **Target:** 4 weapon arts per weapon skill category.
  - **Subtypes:** Weapon arts may differ per weapon subtype (e.g., Dagger arts vs. Greatsword arts).
  - **Staff/Spellbooks:** Function as standard weapons. Leveling them increases spell potency/accuracy and grants thematic weapon arts (e.g., "Staff Sweep").
- **Field Medicine:** A Technique skill that grants the ability to throw consumable items. Throw range increases with skill level.

---

## 6. Reaction Skills & Auras (Locked Rules)

All reaction behavior is governed by [[Reactions & Overwatch|Tactical Combat]]. 

- **Counterattack:** Reaction. Weapons only (punch counts as a weapon). Fallback chain: Primary Weapon > Secondary Weapon > Punch (if hands empty).
- **Rampart Aura (Baseline):** Passive/Reaction hybrid. Acts as a Zone of Control (ZOC). **Stops enemy movement:** An enemy cannot move through a tile marked by a Rampart Aura in a single turn. Does *not* preemptively attack on entry.
- **Zone of Control (Variant):** A level unlock for Rampart Aura. Grants a free attack (drawing from the reaction cap) when an enemy *leaves* the aura.
- **Overwatch:** Active Skill. Sets a watched front arc, ends the turn. Single-shot per activation.

---

## 7. Resources: Mana and Charge (Current Direction)

Skills interact with the game's two primary resource systems:

- **Charge Time:** Governs turn frequency. All Actions and Active Skills carry a Charge Cost.
- **Mana:** A secondary resource pool. Used primarily for Magic payloads, but also for powerful Active Skills (modifiers) and specific Weapon Arts (e.g., the Swordmaster's mana-consuming damage scaling). 
- **Implement Skills (Staff/Spellbook):** Leveling these weapon skills may reduce the Mana cost or Charge cost of spells, in addition to increasing potency.

---

## 8. Universal Effect Rules (Locked)

- **Healing does not crit.** 
- **Debuff removal is guaranteed.** 
- **Debuff application is a hit chance,** scaling off WIS, resisted by Resolve.
- **Friendly fire is ON by default** for piercing and AOE.
- **Buff/debuff durations are static.**
- **Destructible Environments:** The "TerrainModify" behavior family allows skills to interact with modular map elements. Level 1 may allow instant destruction of small objects (rocks/trees). Level 2 may allow targeting walls for destruction over multiple turns (giving AI time to react).

---

## 9. Open Questions

- **Exact level caps per category.**
- **Proficiency math:** Uses-per-level curve.
- **Skill point tiers:** Exact unlock cost tiers.
- **Dual Wield interactions:** Confirming both punches (or two 1H weapons) in one Action requires the Dual Wield skill.
- **Weapon arts and elements:** Deferred.
- **Charge/Mana cost bands:** Default costs per payload.
- **Persistent overwatch passive:** Unlock tier.