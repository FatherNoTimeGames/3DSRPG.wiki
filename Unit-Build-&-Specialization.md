[[Home]] > Unit Build & Specialization

# Unit Build & Specialization

This is the trunk of the system tree. Every other pillar depends on decisions made here. [[Combat|Tactical Combat]] expresses these builds. [[Enemies|Enemy AI & Doctrine]] use these builds. The [[narrative|Narrative & Event Web]] tracks behavior through these builds. The [[meta-game|Army Management & Meta-Game]] manages these builds. If this pillar is unclear, everything downstream is unclear.

---

## 1. Philosophy & Core Principles

These are locked. They govern every decision on this page and its sub-pages.

- **Specialists through build, not through titles.** There are no formal classes. A unit's role is defined by their current skills, equipment, and battlefield capability. A unit is not "a Knight." A unit is "a character with high armor, a polearm, and a reaction skill that protects adjacent allies." The player builds the identity; the game does not assign it.
- **Full build agency.** The player has complete control over how a unit develops. The game suggests, guides, and recommends, but it never locks. If the player wants to put a high-Strength character into magic, they can. It may not be optimal, but it is allowed.
- **Specialization is emergent from use.** Skills improve through use. A unit that uses a polearm becomes better with polearms. A unit that casts fire magic becomes better at fire magic. The player's choices in battle shape the unit's growth. This is the core of the One Vision-inspired philosophy.
- **Depth without bloat.** The system should support deep experimentation and hybrid builds, but late-game should not collapse into every unit being the same. Specialization should remain distinct. If every build converges on the same five skills, the system has failed.
- **No hidden gotchas.** Exact formulas may be internal, but the player should never be punished by information they had no way to access. Tooltips, tutorials, and extensive documentation should make the system learnable. Experimentation should be rewarded, not punished.
- **Recommendation guides, never gates.** The [[Skill Recommendation System]] suggests skills based on base stat thresholds, but it never prevents the player from choosing a different path. Recommendations are suggestions, not requirements.

---

## 2. System Architecture

The unit build system is composed of four interconnected layers:

- [[Stats]] — Define a unit's aptitudes and scaling potential.
- [[Skills]] — Define what a unit can do. Unlocked with points, improved through use.
- [[Equipment & Loadout]] — Define what a unit is carrying. Interacts with skills and stats.
- [[Stat Progression & Growth]] — How skill points are earned, spent, and how skills level up.

These layers are data-driven. Per the [[Engineering & Modding Direction|Design Principles]], all four layers should be defined as Godot Resources or structured data. A unit's build is a composition of stat values, unlocked skills, skill levels, and equipped items. No hard-coded class templates.

**Behavior Block connection.** Skills are assembled from [[Behavior Blocks]]. Each skill is a chain of blocks with parameters. The stat system determines how those blocks scale. The equipment system determines which blocks are available or modified. This is the data flow:

```
Stats → inform → Skill scaling and effectiveness
Skills → assembled from → Behavior Blocks
Equipment → enables/modifies → Skills and Behavior Blocks
Progression → governs → Skill unlocks, skill levels, stat growth
```

---

## 3. Unit Acquisition & Recruitment

Units enter the army through [[Recruitment]]. Recruitment is a separate concern from the build system; it governs how characters arrive, not how they develop. The following are locked:

- **The player recruits characters.** Units are not generated as blank slates. Each recruit is a character with a name, a background, and a set of base stats.
- **Recruits may come from a recruitment menu.** The player selects from available candidates.
- **Recruits from the recruitment menu may begin without equipment or skills.** They arrive as raw potential: base stats and skill points, but no gear and no trained abilities.
- **Recruits have base stats.** These determine their aptitudes and growth potential. Base stats are fixed at recruitment; all growth happens on top of them.
- **Recruits begin with skill points.** The player spends these points to unlock the recruit's starting skills.

**Current Direction:**
- A recruited character may start with something like **10 skill points**.
- Base stat budget for an average character is around **40 total points** across 8 stats (see [[Stats]]).
- Characters **10–13 points above or below** the average budget (roughly 27–30 or 50–53 total) are outliers. Outliers should be noticeable and meaningful.

**Open Questions:**
- Whether all recruits come from a menu, or whether some are acquired through events, battlefield capture, or story progression.
- Whether recruits can appear multiple times if dismissed, or whether they are unique.
- Whether the recruitment menu refreshes, expands, or is gated by story progression.

---

## 4. Stats

Stats define a unit's aptitudes. They determine how skills scale, how fast skills grow, and what a unit is naturally good at. The full responsibilities, scaling rules, budgets, caps, derived stats, and tuning warnings live on the [[Stats]] sub-page. This section is a summary index only, kept deliberately thin so it cannot drift out of sync with [[Stats]].

### Stat Identities (Summary)

| Stat | Identity |
|---|---|
| **Strength (STR)** | Physical damage; weight mitigation. |
| **Vitality (VIT)** | Max HP; secondary scaling for light magic healing (INT 1.0× / VIT 0.3×). |
| **Agility (AGI)** | Dodge (scales with current AGI); movement thresholds (locked to base AGI). |
| **Dexterity (DEX)** | Physical accuracy and crit; minor contribution to magic accuracy/crit (~0.25×). |
| **Intelligence (INT)** | Magic damage and magic hit rate. |
| **Wisdom (WIS)** | Magic crit, debuff chance, healing amount. |
| **Charisma (CHA)** | Recruitment, social skills, surrender dialogue checks vs. enemy loyalty. |
| **Resolve (RES)** | Magic damage mitigation (sole stat source); debuff resistance. |

### Stat System Principles (Locked)

- **Base stats are the level 1 innate values, capped at 10.** Fixed at recruitment; all growth happens on top of them.
- **There is a global hard cap on growth:** the maximum value a stat can reach through level-ups, dictated by max level and the growth curve. Unrelated to temporary buffs at this time.
- **Growth is deterministic, not random.** Each level, every stat gains a fractional amount derived from its base stat and modified by invested skills.
- **Growth per level scales with base stats.** A character with STR 10 and AGI 5 gains substantially more STR than AGI on each level up.
- **Some stats may have soft caps.** Beyond a soft cap, the marginal benefit of additional points decreases.
- **Dodge should not reach 100%.** 95% may already be too high. Evasion must leave room for counterplay.
- **At level 1, current stats equal base stats.** Growth begins at level 2.
- **Growth rates may shift slightly depending on invested skills.** A character who invests heavily in polearm skills may see slightly faster Strength growth.

See [[Stats]] for budgets, outliers, caps, progression, derived stats, and system risks.

### Training and Underleveled Units (Current Direction)

- **Bench units can train in the mobile hub.** A training facility allows underleveled units to gain XP without being in the active party, supporting the "army stewardship" fantasy. See [[Army Management & Meta-Game]] for details.

---

## 5. Skills

Skills define what a unit can do. They are unlocked with skill points, improve through use, and are governed by stats. The full skill catalog and system rules live on the [[Skills]] sub-page. This section establishes the high-level architecture.

### Skill System Principles (Locked)

- **Skills are governed by stats.** A skill's effectiveness scales from one or more stats. The stat used determines how well the skill performs.
- **Skills improve through use.** Using a skill in battle increases its level or proficiency. A unit that uses a skill becomes better at that skill.
- **Skills are unlocked with points.** The player spends skill points to unlock new skills. Points are scarce enough that choices matter.
- **Some skills unlock other skills.** Skill trees are not rigid class trees; they are cross-category unlock chains.
- **Weapon arts unlock at skill level thresholds.** When a weapon skill reaches a certain level, a weapon art becomes available.
- **Skills should support hybrid builds.** A character can invest in multiple weapon categories or mix melee and magic.
- **Skills should support specialist identities.** A character who invests deeply in one area should feel distinct from a generalist.
- **The system should avoid forcing a limited skill deck.** Characters should not be restricted to equipping only 3-4 skills. If a deck limit is needed, it should be generous enough to allow meaningful choice.
- **The system should prevent late-game bloat and samey builds.** If every character ends up with the same toolkit, the system has failed.

### Skill Categories (Current Direction)

Skills are organized into broad categories. These are provisional and will be refined on their respective category pages.

**Weapon Skill Categories:**
Blade, Polearm, Blunt, Staff, Fists, Bows, Crossbows, Firearms, Axe, Exotic, Spellbooks, Shields.

**Armor / Equipment Skill Categories:**
Heavy Armor, Medium Armor, Light Armor, Clothing.

**Support Skills:** 
Non-magic ally-oriented abilities: Singing, Command, Rally, First Aid, and similar CHA-scaled kits.

**Technique Skills:** 
Personal tactical utility: Steal, Sneak, Recruit, Overwatch, Field Medicine (grants the Throw Item Action), Jump, Wade, and similar.

**Magic Categories:**
Fire, Ice, Water, Lightning, Earth, Air, Light (healing, buffs, stabilization), Dark (necromancy, debuffs, fear, curse-like effects).

### Skill Typing (Superseded — see [[Skills]])

Skill behavior is categorized by the two-layer model on [[Skills]]: **Behavior Family (Skill Function)** tags (Unlock, Modify, Reaction, Zone, Displace, UnitControl, TerrainModify, Resource, Transfer, Social) and **Activation Mode** (Passive, Action, Active Skill, Reaction). The earlier single-list "skill types" vocabulary is superseded and retained here only as a historical note.

---

## 6. Skill Progression & Economy

### Skill Points (Current Direction)

- **Skill points are gained on level up.** The gain is probably flat per level (e.g., +1 skill point per level).
- **Skill points should be scarce enough that choices matter.** If the player can unlock everything, choices don't matter. If the player can only unlock one thing, choices are too restrictive. The target is meaningful scarcity.
- **There will probably be a level cap.** This limits the total number of skill points a character can earn and prevents infinite accumulation.

### Skill Unlocking

- **Skills are unlocked by spending skill points.** The player selects a skill from the available pool and spends points to unlock it.
- **Some skills unlock other skills.** Unlocking a skill may make new skills available. These unlocks can cross weapon categories or skill categories.
- **Cross-category unlock examples:**
  - Any level 2 melee weapon skill unlocks a "Mighty Strike"-like skill with guaranteed hit and crit.
  - Any level 2 ranged skill unlocks a skill that treats the next hit as if it were a back attack (increased accuracy).
  - Both of these skills work with either melee or ranged weapons.

### Skill Improvement

- **Skills improve through use.** Using a skill in battle increases its level or proficiency.
- **Skill level affects performance.** Higher-level skills are more effective: more damage, more accuracy, more duration, etc.
- **Weapon arts unlock at skill level thresholds.** When a weapon skill reaches a certain level, a weapon art becomes available. Weapon arts are special, powerful abilities tied to that weapon category.

### Weapon Arts (Current Direction)

- **Weapon arts unlock at skill level thresholds.** When a weapon skill reaches a certain level, a weapon art becomes available. Weapon arts are special, powerful abilities tied to that weapon category.
- **The elemental question is unresolved.** In Tactics Ogre, weapon arts all carry an elemental attachment. This creates unclear investment decisions: should the player invest in elemental augmentation just because a unit's first weapon art happens to be that element? The elemental system is not rejected, but its implementation needs to justify itself. The approach in One Vision (TOOV) is preferred over Revenant (TOR), but the system should be evaluated on its own merits.
- **Weapon arts should not be implemented exactly like Tactics Ogre if that feels unsatisfying.** The TO weapon art system may not be the right model. The system should be evaluated on what makes weapon arts meaningful and readable.

### Turn Structure Context & Action Paradigm

- **Combat uses a charge-time turn system** (see [[Tactical Combat]]). Actions and active skills carry charge costs defined per skill. The economy of a turn — including the rule that all three components (Move, Action, Active Skill) are optional — is governed on the combat page, not here.
- **Action vs. Active Skill (Locked):** The Action component is used for payloads that cause damage, heal, or apply primary effects (Basic Attacks, Spells, Weapon Arts). The Active Skill component is strictly for modification, utility, and tactical setup (buffs, stances, next-action modifiers). Active Skills never deal direct damage or healing on activation.

**Open Questions:**
- Exact skill point gain per level.
- Exact level cap.
- Whether skill points can be refunded or respec'd.
- Whether skill improvement is purely use-based, or whether it can be accelerated through training or items.
- Weapon art design and implementation.

---

## 7. Skill Recommendation System

The recommendation system is a guidance layer for new players. It suggests skills based on base stat thresholds, but it never locks.

### Principles (Locked)

- **The system suggests skills based on base stat thresholds.** If a character has a base stat of 6 or higher in a stat that governs a skill, that skill may be marked as "recommended."
- **The system does not lock the player out of choices.** A character with low Strength can still unlock Strength-based skills. The recommendation is a suggestion, not a gate.
- **The system should help new players find effective builds.** It should reduce the paralysis of a fully open skill tree.
- **The system should be transparent.** The player should be able to see why a skill is recommended and what the threshold is.

### Current Direction

- **Threshold of 6 or higher** may mark a skill as recommended.
- **UI may show recommended skills** with a visual indicator.
- **UI may show comparative aptitudes** rather than exact formulas.
- **UI may show skill unlock dependencies.** The player should be able to see the skill tree and understand what unlocks what.
- **UI may show likely role tendencies.** Based on a character's base stats and unlocked skills, the UI may suggest "this character is trending toward a polearm tank" or "this character is trending toward a ranged caster."

See [[Skill Recommendation System]] for the full design, threshold tables, and UI behavior.

---

## 8. Equipment & Loadout

Equipment interacts with the build system. It determines what weapons a unit can use, what armor they can wear, and what stat bonuses or penalties they receive.

### Principles (Locked)

- **Equipment is not a class restriction.** Any unit can equip any item, provided they meet the item's requirements (e.g., Strength threshold for heavy armor).
- **Equipment interacts with skills.** Some skills may require specific equipment types (e.g., a shield skill requires a shield). Some skills may be modified by equipment (e.g., a fire staff increases fire magic damage).
- **Equipment affects stats.** Weapons and armor may grant stat bonuses or penalties. These interact with the stat system.

### Weight (Locked Role)

- **Equipment weight is a continuous number** equal to the sum of all equipped items. It does three jobs:
  1. Sets the **base charge cost** applied at the start of the unit's turn.
  2. Modifies the **charge fill rate** (heavier fills slower).
  3. Applies a **continuous movement penalty** (weight / divisor; divisor to be tuned).
- **STR mitigates weight penalties.** See [[Stats]] and [[Tactical Combat]].

**Open Questions:**
- The exact movement penalty divisor.
- Whether equipment contributes to magic mitigation alongside Resolve (tied to the WIS/Resolve overlap review).
- Whether equipment has durability or can break.
- Whether equipment can be crafted, upgraded, or modified.
- Equipment rarity and acquisition.
- Consumable items (planned: one consumable per buff and debuff in the game) and their interaction with the Field Medicine item-throwing skill. See [[Skills]].

See [[Equipment & Loadout]] for the full design.

---

## 9. Cross-System Unlocks

One of the core design goals is that skill unlocks should cross category boundaries. This prevents the system from feeling like a set of isolated class trees.

### Design Philosophy

**Skills should be usable outside their unlock context wherever it makes sense.** If a skill is unlocked through a specific category but logically applies to another, it should be usable there. The unlock path determines *how you access* a skill; the skill's own logic determines *where it applies*. This should be explored heavily throughout the skill catalog.

### Examples (Current Direction)

- **Melee → Hybrid:** Any level 2 melee weapon skill unlocks a "Mighty Strike"-like skill with guaranteed hit and crit. This skill works with melee or ranged weapons.
- **Ranged → Hybrid:** Any level 2 ranged skill unlocks a skill that treats the next hit as if it were a back attack (increased accuracy). This skill works with melee or ranged weapons.
- **Magic → Support:** Investing in a magic category may unlock a support skill that enhances that magic type (e.g., fire magic level 3 unlocks a passive that adds a burn effect to melee attacks).
- **Armor → Reaction:** Investing in heavy armor may unlock a reaction skill that triggers when the character is hit by a physical attack.

### Principles

- **Cross-category unlocks should be meaningful.** They should open new build possibilities, not just be stat sticks.
- **Cross-category unlocks should be discoverable.** The player should be able to see the unlock chain and understand what they're working toward.
- **Cross-category unlocks should not be required.** They should be bonuses, not mandatory checkpoints.

**Open Questions:**
- Full cross-category unlock map (to be designed on [[Skills]]).
- Whether cross-category unlocks are symmetric (melee unlocks ranged, and ranged unlocks melee) or asymmetric.
- Whether cross-category unlocks are tied to skill level or to skill point investment.

---

## 10. Late-Game & Build Distinction

The system must prevent late-game bloat and samey builds. This is a locked priority.

### Principles (Locked)

- **Specialization should remain distinct.** A polearm tank should feel different from a ranged caster, even at high levels.
- **Hybrid builds should be viable but not dominant.** A character who invests in multiple areas should be flexible, but should not outperform a specialist in every situation.
- **The system should reward depth.** A character who invests deeply in one area should have access to abilities that a generalist cannot reach.
- **The system should avoid forced respecs.** The player should not feel like they need to reset their build to stay competitive.

### Approaches (Current Direction)

- **Skill point scarcity** ensures the player cannot unlock everything. Choices matter.
- **Weapon arts and high-level skills** reward deep investment in a single category.
- **Cross-category unlocks** allow hybrid builds without making them strictly better than specialists.
- **Stat growth tied to skill use** means that a character who uses polearms will grow Strength faster, reinforcing their specialization.

**Open Questions:**
- How to prevent late-game bloat without feeling restrictive.
- Whether there should be a skill cap (maximum number of skills unlocked) or a skill point cap.
- Whether there should be diminishing returns on multi-category investment.

---

## 11. Bond Mechanics (Unresolved)

The brief mentions bond mechanics that may allow characters to learn skills from one another. This is unresolved and needs design.

### Current Direction

- **Bond mechanics may allow characters to learn skills from one another.** A character with a high bond with another character may be able to learn skills that the other character knows.
- **Bond mechanics are unresolved.** The exact implementation is open.

**Open Questions:**
- How bonds are formed (battlefield proximity, events, shared combat, etc.).
- How bonds affect skill learning.
- Whether bonds affect other systems (event outcomes, dialogue, support conversations).
- Whether bonds are symmetric or asymmetric.

---

## Sub-Pages

The following sub-pages will expand on the systems introduced here:

- [[Stats]] — Full stat breakdown, scaling, growth, caps, and the 8th stat question.
- [[Skills]] — Full skill catalog, categories, types, behavior block mappings, and weapon arts.
- [[Skill Recommendation System]] — Thresholds, UI behavior, and guidance design.
- [[Equipment & Loadout]] — Equipment types, weight, interactions, and acquisition.
- [[Recruitment]] — Unit acquisition, base stats, starting skill points, and candidate pools.
- [[Stat Progression & Growth]] — Level-up mechanics, skill point economy, growth rates, and caps.