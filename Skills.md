[[Home]] > [[Unit Build & Specialization]] > Skills

# Skills

**Contents:**
- [[Skill List]]

Skills define what a unit can do. They are unlocked with skill points, improve through use, and are governed by stats. Skills are assembled from [[Behavior Blocks]] and carry their own scaling, resource costs, ranges, and payloads. This page defines the skill system's rules and framework. The catalog of individual skills is maintained on [[Skill List]] and the category pages.

---

## 1. Anatomy of a Skill (Locked Structure)

Every skill is a data object with the following fields. Per the [[Engineering & Modding Direction|Design Principles]], all fields are editable without touching core code.

- **Name / ID**
- **Category:** The player-facing unlock tree (Weapon, Armor, Support, Technique, Magic, Handling, Traits).
- **Behavior Family (Skill Function):** One or more singular-purpose tags describing what the skill object does at the system level. See Section 6.
- **Activation Mode:** Passive, Action, Active Skill, or Reaction.
- **Scaling:** Stat weights, configurable per skill. Multi-stat scaling is supported.
- **Behavior Blocks:** The chained effect blocks the skill executes.
- **Level & Proficiency:** Current level (starts at 1, ends at the category cap) and a visible progress bar toward the next level. Progress is never hidden.
- **Unlock Cost:** Skill points required to unlock (level 1).
- **Unlock Prerequisites:** Cross-category eligibility conditions and/or level thresholds of related previous skills.
- **UI Visibility:** Locked skills appear greyed with their requirement text, plus a "newly unlocked" highlight when the threshold is met (locked rule).
- **Payload List:** The attacks, spells, techniques, or arts the skill grants the unit the ability to use in battle, gated by skill level. Each payload carries its own Effect Type tag, targeting rules, and tooltip.
- **Resource Costs:** Charge Time cost and/or Mana cost.
- **Range / Shape:** Targeting rules.
- **Friendly Fire Flag:** Whether piercing/AOE payloads affect allies.
- **Recommendation Thresholds:** Base stat values that mark the skill as "recommended".
- **Tooltip Text:** Explicit, unambiguous language.

**There are no per-skill trees.** Unlocking a skill grants access to its payload list. Progression within a skill is level-based. A cross-category unlock graph exists between skills, but no skill contains internal branching trees.

---

## 2. The Action vs. Active Skill Paradigm (Locked)

- **The Action Component (the payload):** Used for anything that causes damage, heals, interacts with the environment, or applies a primary effect. Basic attacks, casting spells, throwing items, using items, and executing weapon arts all use the Action component. **Damage and Heal are properties of Actions and their payloads, never of skills directly.**
- **The Active Skill Component (the modifier):** Used strictly for modification, utility, and tactical setup. **Direct damage or healing on activation is exclusive to the Action component.** Active Skills never roll damage or healing on activation, but may enable later damage/healing events: triggered attacks (Overwatch, Zone of Control), persistent zones, or modifiers to the next Action. The damage or healing of those events is attributed to the weapon, zone, or payload — not to the Active Skill.
  - *Example:* "Mighty Strike" is an Active Skill. It modifies the unit's state so that their next Action (a basic attack) deals guaranteed critical damage.
- **Passive:** Always on once unlocked. No component, no cost.
- **Reaction:** Triggers outside the unit's turn under [[Reactions & Overwatch|Tactical Combat]] rules.

### Dual Wield (Locked)

- A unit wielding two one-handed weapons — including empty-hand punches, which count as weapons — strikes with only one hand per Action component unless they have the Dual Wield skill.
- **With Dual Wield:** a single Action includes both hands' attacks (two strikes), each applying its own weapon behavior and debuffs.
- **Without Dual Wield:** the player freely chooses which hand's weapon to use per Action.

---

## 3. Skill Categories (Locked)

- **Weapon Skills:** Fists, Daggers, 1H Swords, 2H Swords, Axes, Spears, Hammers, 1H Katana, 2H Katana, Cudgels, Whips, Bows, Crossbows, Firearms, Spellbooks, Instruments, Sidearms, Exotic (catch-all for future types), Shields. Subtypes copied from TOOV; Shields and Exotic retained from our own list (shield attacks are locked on [[Tactical Combat]]). More types may be added later.
- **Armor Skills:** Heavy Armor, Medium Armor, Light Armor, Clothing. **No gating:** armor skills never restrict who can equip what; equipment is restricted only by stat and weight thresholds. Each armor skill provides a per-piece supportive bonus (below). **Clothing is granted to all recruits at creation.** Armor skills do not modify equipment weight.
  - **Heavy Armor:** +flat physical armor per piece of heavy armor equipped. (The Wall.)
  - **Medium Armor:** +HP per piece of medium armor equipped; formula tune-level, may scale with VIT-derived HP. (The Bruiser / Spellblade / Cleric buffer.)
  - **Light Armor:** +dodge chance per piece of light armor equipped. (The Skirmisher.)
  - **Clothing:** +Max Mana per piece of clothing equipped. (The Caster and the mana-melee blademaster.)
- **Support Skills:** Non-magic ally-oriented unlock and modify skills: Singing, Command, Rally, First Aid, and similar CHA-scaled kits.
- **Technique Skills:** Personal tactical skills: Steal, Sneak, Recruit, Overwatch, Field Medicine, Jump, Wade, Slayer cluster (beasts only, at least two types; no Anatomy-style universal killer skill), and similar.
- **Magic Skills:** Fire, Ice, Water, Lightning, Earth, Air, Light, Dark, each with an elemental augmentation cluster. Time-type effects (haste, slow) and terrain-type effects (Geomancy-style) distribute across existing schools rather than forming new schools (Current Direction). Summon is a potential ninth school, deferred; if implemented it summons actual temporary units, not special spell-effects.
- **Handling Skills:** Beast taming and empowerment, golem control, undead mastery, summoning pacts.
- **Traits:** Beast innate abilities (breaths, natural weapons, species traits). Beast-first; architecturally open for undead and future species decisions. (Setting note: sentient non-human races are currently excluded from the setting, undead excepted; this constraint lives on the setting pages, not here.)

Reaction and Passive are Activation Modes, not Categories. A skill from any category may have a Passive or Reaction activation mode.

---

## 4. Skill Levels: Unlocking, Improvement, Caps

### Unlocking (Locked)

- **Skills are unlocked by spending skill points.** Unlocking sets the skill to level 1.
- **Skill points do not raise skill levels above 1.** Levels above 1 are earned through use only.
- **Unlock Prerequisites:** May require cross-category eligibility (e.g., "any level 2 melee weapon skill") and/or a level threshold in a specific prerequisite skill (e.g., "requires Fire Magic level 3").

### Improvement Through Use (Locked Principle)

- **Using a skill grants proficiency.** When accumulated proficiency crosses a visible threshold, the skill levels up.
- **Thresholds scale with level:** each level requires more uses than the last.
- **Qualifying uses:** any genuine use counts, including misses.

### Level Caps (Deferred)

- Exact caps per category are deferred until the payload and unlock structure of each category is mapped on its category page.
- Similar skill types will share caps; caps will not be universal across all types.

---

## 5. Unlock Skills & The Action Menu (Locked Model)

- **An Unlock skill grants access to a combat Action and its payload list.** Buying Fire Magic grants a "Fire Magic" Action entry with its spell sub-menu. Buying Field Medicine grants the "Throw Item" Action entry. Buying Ninjutsu grants a "Ninjutsu" Action entry with its payload sub-menu.
- **School-per-entry (Locked):** Each learned school — magic schools and technique schools alike — appears as its own top-level Action entry with a sub-menu of its payloads (Action > Ninjutsu > payload). This supersedes any earlier umbrella "Magic"/"Tactics" entry. If the menu grows long, the UI may visually group entries (magic together, techniques together) while keeping each school individually selectable.
- **Targeting is a property of the payload, not the skill.** Whether a given spell or technique targets self, an ally, an enemy, or an area is defined on that individual payload. The Unlock skill itself is target-agnostic.
- **The Action Menu (Action component) is dynamic,** listing: Melee, Ranged, Throw Item (if Field Medicine), Use Item, plus one entry per learned school (each Magic school, Ninjutsu, Singing, Command, Rally, First Aid, etc.).
- **Standalone skills** (Steal, Sneak, Recruit, Overwatch, Field Medicine, Jump) are their own entries with their own functions; they are not merely unlock gates.

### Payload Effect Types (Layer 2 Tags)

Individual spells, techniques, arts, and consumables carry a singular-purpose Effect Type tag:
Damage, Heal, Buff, Debuff, Cleanse, Dispel, Control, Displace (immediate relocation of any unit; self-vs-other is defined by targeting), Terrain, Resource, Utility, Summon (temporary unit summoning; implementation deferred).

---

## 6. Behavior Families (Skill Function Tags, Layer 1)

Singular-purpose tags describing what the skill object does. A skill may carry one or more.

- **Unlock:** grants access to a combat Action and its payload list.
- **Modify:** changes rules, ranges, costs, or behaviors without relocating anyone and without dealing damage/healing. Includes movement-rule modifiers (Swiftfoot +range, Wade terrain-cost, Jump obstacle-crossing/leap-over), stat/condition modifiers, next-action modifiers, and proficiency scaling.
- **Reaction:** triggers outside the unit's turn.
- **Zone:** projects a persistent area effect or aura.
- **Displace (formerly ForcedMovement):** the skill's or payload's primary effect immediately relocates a unit, self or other (dash, blink, knockback, pull, swap, charge). Whether the target is self, an ally, or an enemy is a targeting property of the payload, not of this tag.
- **UnitControl:** compels or alters another unit's behavior.
- **TerrainModify:** creates, destroys, or alters map elements.
- **Resource:** manipulates mana or charge.
- **Transfer:** moves items between units (Steal, give).
- **Social:** influences recruitment, surrender, or persuasion.

**Multi-tag example (Locked):** Counterattack, Overwatch, and Zone of Control carry **Reaction + Modify**. They never deal damage themselves; they change the conditions under which the unit may make a normal weapon attack, and that attack resolves through the standard weapon-attack pipeline.

**Weapon skill example:** A weapon skill carries **Unlock** (weapon arts) + **Modify** (proficiency scaling of that weapon's attacks).

**Blink guidance:** A blink effect is recommended as a spell/technique payload rather than a standalone active skill. As a payload it carries the Layer 2 tag **Displace**, with targeting defining whether it moves the caster, an ally, or an enemy, and is granted by an Unlock school.

---

## 7. Reaction Skills & Auras (Locked Rules)

All reaction behavior is governed by [[Reactions & Overwatch|Tactical Combat]].

- **Counterattack:** Reaction + Modify. Weapons only; the punch counts as a weapon. Fallback chain: primary weapon, then secondary weapon, then punch if a hand is empty.
- **Rampart Aura (Baseline):** Zone (Passive). Projects a Zone around the unit. Enemies cannot move through a marked tile within a single turn (movement blocker). It does not attack on entry.
- **Zone of Control (Variant):** A level unlock of Rampart Aura. Reaction + Modify: grants a free attack, drawing from the shared per-cycle reaction cap, when an enemy leaves the aura.
- **Overwatch:** Active Skill, Reaction + Modify. Sets a watched front arc and ends the turn. Single-shot per activation; draws from the shared per-cycle cap; coexists with counters. Persistent overwatch is a planned later unlock.
- **Reflect Magic:** Possible payload. Returns a percentage (e.g., 20%) of spell damage taken back to the caster. Not a counterattack; a reaction-style mitigation whose reflected damage is attributed to the payload.

---

## 8. Resources: Charge, Mana, and Stamina (Locked)

- **Charge Time:** governs turn frequency. All Actions and Active Skills carry a charge cost.
- **Mana:** a secondary resource pool. Used primarily by Magic payloads, and optionally by powerful Active Skills and specific weapon arts (e.g., a Swordmaster-style art that consumes current mana to scale damage). Clothing armor provides +Max Mana per piece. Max Mana scales with INT and WIS.
- **Stamina:** a martial/physical resource pool. Starts at 0 and builds up per battle via hits landed, hits taken, and CT ticks. Max Stamina is fixed at 100 (stat-immune, skill-raiseable). Weapon Arts dump the Stamina bar (base cost + overflow = damage); other physical skills/techniques require fixed Stamina amounts.
- **Economy details** (exact regen rates, max formulas, charge cost bands) live on [[Tactical Combat]], [[Stats]], and [[Equipment & Loadout]].

---

## 9. Universal Effect Rules (Locked)

- **Healing does not crit.**
- **Debuff removal is guaranteed.**
- **Debuff application is a hit chance,** scaling off WIS, resisted by Resolve.
- **Friendly fire is ON by default** for piercing and AOE.
- **Buff and debuff durations are static.**
- **Destructible Environments:** the TerrainModify family allows skills to interact with modular map elements. Level 1 may allow instant destruction of small objects (rocks, trees). Level 2 may allow targeting walls for destruction over multiple turns, giving the AI time to identify and respond. Destroyed walls are replaced by breach meshes the unit can step through.

---

## 10. UI Requirements (Locked)

- **Locked-skill visibility:** locked skills appear greyed with their requirement text; a "newly unlocked" highlight fires when the threshold is met.
- **Skill List filter/sort:** the Skill List UI must include filter and sort functions (by category, behavior family, level, unlocked/locked, etc.). This is also an [[Interface & Readability]] requirement.
- **Explicit tooltips:** all payloads use precise language ("all units," "all allies," "all enemies").

---

## 11. Open Questions

None on this page. Remaining questions live on their home pages:

- Level caps per category → category pages / [[Skill List]].
- Proficiency math and skill point tiers → [[Stat Progression & Growth]].
- Charge cost bands and mana economy → [[Tactical Combat]]; per-skill costs → category pages.
- Weapon arts and elements → [[Weapon Skills]] (deferred).
- Persistent overwatch unlock tier → Technique category page / [[Skill List]].
- Summoning school implementation → [[Magic Skills]] (deferred).
- Medium Armor support formula (flat vs. VIT-scaled) → [[Armor Skills]] (tune).