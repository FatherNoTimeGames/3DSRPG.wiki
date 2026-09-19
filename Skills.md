[[Home]] > [[Unit Build & Specialization]] > Skills

# Skills

Skills define what a unit can do. They are unlocked with skill points, improve through use, and are governed by stats. Skills are assembled from [[Behavior Blocks]] and carry their own scaling, charge costs, ranges, and payloads. This page defines the skill system's rules and framework. The catalog of individual skills, spells, and arts is content that grows over time.

---

## 1. Anatomy of a Skill (Locked Structure)

Every skill is a data object with the following fields. Per the [[Design Principles#6. Engineering & Modding Direction|Engineering & Modding Direction]], all fields are editable without touching core code.

- **Name / ID**
- **Category:** weapon, armor, support/technique, magic, or reaction.
- **Behavior Family (Type):** passive, support, reaction, area buff, area debuff, movement, control, or active.
- **Activation Mode:** Passive (always on once unlocked) / Activated (uses the Active Skill component) / Spell Payload (uses the Action component, "cast spell") / Reaction (triggers outside the turn).
- **Scaling:** stat weights, configurable per skill (e.g., Light Magic healing = INT 1.0× / VIT 0.3×). Multi-stat scaling is supported; readability is prioritized.
- **Behavior Blocks:** the chained effect blocks the skill executes.
- **Level & Proficiency:** current level (1 to category cap) and hidden progress toward the next.
- **Unlock Cost:** skill points required to unlock (level 1).
- **Unlock Prerequisites:** cross-category eligibility conditions (e.g., "any level 2 melee weapon skill").
- **Payload List:** the spells, abilities, or arts the skill grants, each gated by skill level.
- **Charge Cost:** the charge-time cost of activating the skill or its payloads.
- **Range / Shape:** targeting rules (single target, line, hex circle radius, arc).
- **Friendly Fire Flag:** whether piercing/AOE payloads affect allies (default ON; exceptions explicit).
- **Recommendation Thresholds:** base stat values that mark the skill as "recommended" (threshold 6+, see [[Skill Recommendation System]]).
- **Tooltip Text:** written under the explicit-language rule (see Section 8).

**There are no per-skill trees.** Unlocking a skill grants access to its payload list. Progression within a skill is level-based, not branch-based. A cross-category unlock graph exists between skills, but no skill contains internal branching trees.

---

## 2. Skill Types & Combat Integration (Locked)

Behavior families describe what a skill does; activation mode describes when it fires. The two are independent fields.

- **Passive:** Always active once unlocked. No component, no charge cost. (e.g., Swiftfoot, Wade, armor skills while worn.)
- **Support:** Buffs, heals, utility. Non-magic support skills use the Active Skill component. Magical support lives in magic payloads and uses the Action component.
- **Reaction:** Triggers outside the unit's turn. Draws from the shared per-cycle reaction cap. Subject to all reaction rules on [[Tactical Combat]] (active turn immunity, no countering a counter, enemy-only trigger, weapons-only for counters).
- **Area Buff / Area Debuff:** Zone effects. May be spell payloads or activated skills. Friendly fire flag governs whether allies in the zone are affected.
- **Movement:** Modifies how a unit moves. May be passive (Swiftfoot) or activated (Jump).
- **Control:** Affects map positioning or unit behavior. Map/positioning control may be passive or active. **Unit control should be active** (locked from the brief).
- **Active:** Directly activated by the player using the Active Skill component.

**Component mapping (Locked):** Magic payloads use the **Action** component ("cast spell"). Non-magic activated skills use the **Active Skill** component. The turn structure allows at most one of each per turn, which is the system's only action limiter — **there is no equipped skill deck** (locked principle: avoid forcing a limited deck).

---

## 3. Skill Categories (Current Direction)

**Weapon Skills:** Blade, Polearm, Blunt, Staff, Fists, Bows, Crossbows, Firearms, Axe, Exotic, Spellbooks, Shields.

**Armor Skills:** Heavy Armor, Medium Armor, Light Armor, Clothing.

**Support & Technique Skills:** One Hand, Two Hand, Dual Wield, Rampart Aura, Counterattack (renamed from the brief's "Counterhit"), Overwatch, Field Medicine, Bash, Clarity, Efficacy, Swiftfoot, Jump, Wade, Steadfast, Tactician, Sneak, Steal, Recruit.

**Magic Categories:** Fire, Ice, Water, Lightning, Earth, Air, Light (healing, buffs, stabilization), Dark (necromancy, debuffs, fear, curse-like effects).

**Reaction Skills** are not a separate category; they are support/technique or weapon skills with the Reaction activation mode (Counterattack, Rampart Aura, Overwatch).

Category lists are provisional and will grow with content.

---

## 4. Skill Levels: Unlocking, Improvement, Caps

### Unlocking (Locked)

- **Skills are unlocked by spending skill points.** Unlocking sets the skill to level 1.
- **Skill points do not raise skill levels above 1 (Current Direction).** Levels above 1 are earned through use only. This keeps "specialization is emergent from use" honest.
- **Unlock costs are tiered (Current Direction):** common skills cost 1 point; strong or broadly useful skills cost 2; capstone-tier skills cost 3. Exact tiers open.

### Improvement Through Use (Locked Principle, Math Open)

- **Using a skill grants proficiency.** When accumulated proficiency crosses a threshold, the skill levels up.
- **Thresholds scale with level (Current Direction):** each level requires more uses than the last, so early levels come fast and mastery is earned.
- **Qualifying uses (Current Direction):** any genuine use counts, including misses (practice is practice). Impact-based bonuses are open for discussion.
- **UI shows level and comparative progress,** not exact formulas (per the transparency direction).

### Level Caps (Current Direction, Pending Confirmation)

- **Weapon skills:** cap 5.
- **Magic skills:** cap 5.
- **Armor skills:** cap 5.
- **Support/technique skills:** cap 3.
- **Reaction skills:** cap 3 (a max-level Counterattack allows ~3 triggers per cycle).
- Similar skill types share caps; caps are not universal across all types (locked principle).

### What Levels Grant

- **Scaling increases:** per-level bonuses defined per skill.
- **Payload gates:** spells, abilities, and techniques unlock at defined skill levels.
- **Weapon art gates:** weapon arts unlock at high weapon skill levels (first art proposed at level 4).
- **Cross-category eligibility:** some unlocks require "any level N skill in category X."

---

## 5. Payloads: Spells, Abilities, Weapon Arts

- **A skill is a key, not a tree.** Unlocking Fire Magic grants access to the Fire payload list; individual spells gate behind Fire Magic levels.
- **Each payload is its own data entry:** behavior blocks, scaling, charge cost, range/shape, friendly fire flag, tooltip text.
- **Field Medicine** functions identically to a magic skill: unlocking it grants the ability to throw consumable items; its throw range increases by +1 at level intervals. Its payloads are the game's consumables (one consumable planned per buff and debuff).
- **Weapon arts** are special high-level payloads of weapon skills. **The elemental question is unresolved:** Tactics Ogre attaches elements to weapon arts, creating unclear investment decisions. One Vision's approach is preferred over Revenant's, but the system must justify itself. See open questions.

---

## 6. Reaction Skills (Locked Rules, Reference)

All reaction behavior is governed by [[Tactical Combat#4. Reactions & Overwatch]]. Summary of the core reaction skills:

- **Counterattack:** Reaction. Weapons only (the unarmed punch counts as a weapon). Per-cycle trigger cap, skill-scalable, ~3 at max level. Uses the weapon fallback chain (primary → secondary → punch).
- **Rampart Aura:** Reaction/Passive hybrid. Free attack when an adjacent enemy enters or moves through the aura. **Zone of Control variant** (free attack when an enemy *leaves* the aura) is a skill level unlock.
- **Overwatch:** Active Skill. Sets a watched front arc, ends the turn. Single-shot per activation; draws from the shared per-cycle cap; coexists with counters. **Persistent overwatch** (resume after firing) is a planned passive unlock.

---

## 7. Cross-Category Unlocks

### Design Philosophy (Locked)

**Skills should be usable outside their unlock context wherever it makes sense.** The unlock path determines how you access a skill; the skill's own logic determines where it applies. This is explored heavily throughout the catalog.

### Eligibility Format

Unlocks are expressed as category + level conditions, e.g., "any level 2 melee weapon skill" or "any level 2 ranged skill."

### Examples (Current Direction)

- **Mighty Strike:** any level 2 melee weapon skill. Guaranteed hit and crit. Works with melee or ranged weapons.
- **Precision Shot:** any level 2 ranged skill. Treats the next hit as a back attack (increased accuracy). Works with melee or ranged weapons.
- **Burning Edge (example):** Fire Magic level 3 unlocks a passive adding burn to melee attacks.
- **Shieldmate (example):** Heavy Armor level 2 unlocks a reaction protecting an adjacent ally.

The full unlock map is built here as content is designed.

---

## 8. Universal Effect Rules (Locked)

- **Healing does not crit.** Healing amounts are guaranteed per scaling. No exceptions.
- **Debuff removal is guaranteed.** Any debuff-removal payload succeeds automatically.
- **Debuff application is a hit chance,** scaling off WIS, resisted by the target's Resolve.
- **Friendly fire is ON by default** for piercing and AOE payloads (affects all units). Exceptions are explicit per-skill flags (e.g., "all enemies in area").
- **Buff and debuff durations are static,** set by the payload, not modified by stats.
- **Tooltip language is explicit and unambiguous:** payloads state exactly who they affect using "all units," "all allies," or "all enemies." The UI does not solve tactical puzzles for the player (see [[Tactical Combat#7. UI Requirements]]).

---

## 9. Open Questions

- **Level caps:** confirm the proposed 5/5/5/3/3 split.
- **Proficiency math:** uses-per-level curve; whether impactful uses grant bonus proficiency.
- **Skill point tiers:** exact unlock cost tiers (1/2/3 proposed).
- **Staff and Spellbook weapon skills:** what do implement skills do for casters? (Proposed options: reduce cast charge cost at thresholds, add spell range at thresholds, or small magic hit bonus.) Needs a ruling.
- **Dual Wield and unarmed:** can a fully unarmed unit strike with both punches in one Action component? (Proposed: only with the Dual Wield skill; otherwise one punch per Action.)
- **Weapon arts and elements:** whether arts carry elements at all; if so, how elemental augmentation interacts with scaling.
- **Charge cost bands:** default light/medium/heavy charge costs per payload, to be tuned.
- **Persistent overwatch passive:** unlock tier and exact behavior.
- **Training facility proficiency:** whether hub training can grant skill proficiency or only XP (belongs on [[Army Management & Meta-Game]]).