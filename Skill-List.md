[[Home]] > [[Unit Build & Specialization]] > [[Skills]] > Skill List

# Skill List

The Skill List is the master catalog index for every skill in the game. The system rules, framework, and tagging model live on [[Skills]]; this page and its category sub-pages hold the actual skill content. This page defines how the catalog is organized and how every skill entry must be documented.

---

## 1. How to Use This Catalog

- **Navigate by category.** Every skill belongs to exactly one Category (its unlock tree). Browse the Category Index below to reach the category pages, which hold the individual skill entries.
- **Rules live elsewhere.** If a rule about how skills behave is unclear, consult [[Skills]]. This catalog records *what each skill is*, not *how the system works*.
- **Status tracking.** Each category page is marked with a completion status so we know what is drafted, in progress, or empty.

---

## 2. Category Index

| Category Page | Contents | Status |
|---|---|---|
| [[Weapon Skills]] | Blade, Polearm, Blunt, Staff, Fists, Bows, Crossbows, Firearms, Axe, Exotic, Spellbooks, Shields. Includes weapon arts. | Empty |
| [[Armor Skills]] | Heavy Armor, Medium Armor, Light Armor, Clothing. | Empty |
| [[Support Skills]] | Singing, Command, Rally, First Aid, and similar CHA-scaled ally kits. | Empty |
| [[Technique Skills]] | Steal, Sneak, Recruit, Overwatch, Field Medicine, Jump, Wade, and similar personal utility. | Empty |
| [[Magic Skills]] | Fire, Ice, Water, Lightning, Earth, Air, Light, Dark spell schools. | Empty |

Category pages are created and populated as design proceeds. A category page may be split into sub-pages (e.g., one per weapon type or per magic school) once it grows large enough to become unwieldy.

---

## 3. Skill Entry Template (Documentation Convention)

Every skill entry on a category page must include the following fields, mirroring the anatomy on [[Skills]]. Fields that do not apply are marked "N/A." Values marked *(tune)* are placeholders set during balancing.

- **Name**
- **Category / Sub-category**
- **Behavior Family:** one or more tags (see Legend).
- **Activation Mode:** Passive / Action / Active Skill / Reaction.
- **Scaling:** stat weights (e.g., "INT 1.0× / VIT 0.3×"), or "N/A" if unscaled.
- **Unlock Cost:** skill points *(tune)*.
- **Prerequisites:** cross-category eligibility and/or prerequisite skill levels, or "None."
- **Level Cap:** category cap once locked *(deferred)*.
- **Payloads:** for Unlock skills, the list of granted attacks/spells/techniques/arts with their level gates. For non-Unlock skills, "N/A."
- **Resource Costs:** Charge *(tune)* and/or Mana *(tune)*.
- **Range / Shape:** targeting rules, or "Self."
- **Friendly Fire:** Yes / No / N/A.
- **Tooltip:** explicit, unambiguous player-facing text using "all units," "all allies," or "all enemies."
- **Description:** one or two sentences of design intent / flavor.

### Example Entry (Illustrative)

**Mighty Strike**
- **Category / Sub-category:** Technique (cross-category unlock)
- **Behavior Family:** Modify
- **Activation Mode:** Active Skill
- **Scaling:** N/A (guarantees hit/crit; damage uses the weapon's normal scaling)
- **Unlock Cost:** 1 *(tune)*
- **Prerequisites:** Any level 2 melee weapon skill
- **Level Cap:** *(deferred)*
- **Payloads:** N/A
- **Resource Costs:** Charge medium *(tune)*; Mana none
- **Range / Shape:** Self (next weapon attack)
- **Friendly Fire:** N/A
- **Tooltip:** "Your next weapon attack this turn is a guaranteed hit and a guaranteed critical. Does not apply to spells, items, or thrown objects."
- **Description:** A cross-category hybrid unlock that rewards melee investment with a reliable finishing blow usable from any weapon.

---

## 4. Tag Legend (Quick Reference)

Full definitions live on [[Skills]]. Reproduced here for catalog readability.

**Behavior Family (Skill Function):** Unlock, Modify, Reaction, Zone, Displace, UnitControl, TerrainModify, Resource, Transfer, Social.

**Activation Mode:** Passive, Action, Active Skill, Reaction.

**Payload Effect Type:** Damage, Heal, Buff, Debuff, Cleanse, Dispel, Control, Displace, Terrain, Resource, Utility.

---

## 5. UI & Readability Requirements

Carried from [[Skills]] Section 10 and [[Interface & Readability]]:

- **Filter / sort:** the in-game Skill List UI must support filtering and sorting by category, behavior family, activation mode, level, and unlocked/locked state.
- **Locked-skill visibility:** locked skills appear greyed with their requirement text; a "newly unlocked" highlight fires when the threshold is met.
- **Explicit tooltips:** all payloads use precise language ("all units," "all allies," "all enemies"). No hand-holding highlights that solve tactical puzzles for the player.
- **Visible proficiency:** skill level and progress toward the next level are always shown.

---

## 6. Catalog Conventions

- **Weapon arts live on the weapon category page,** under their weapon type's entry, as payloads of that weapon skill (4 arts per weapon skill category, per [[Skills]]).
- **Spells and techniques live on their school's entry** within the Magic or Support category page, as payloads of the Unlock skill.
- **Standalone skills** (Steal, Overwatch, Field Medicine, Jump, etc.) are their own entries on the Technique category page.
- **Cross-category unlocks** are listed on the category page of their *prerequisite* (e.g., Mighty Strike appears under Weapon Skills because it requires a melee weapon skill), with a note that it is usable more broadly.

---

## 7. Open Questions

- **Sub-page splitting threshold:** at what size does a category page split into per-weapon-type or per-magic-school sub-pages? (Proposed: split when a single category page exceeds roughly 30 entries or becomes hard to scan.)
- **Naming conventions:** whether skill names follow any pattern (e.g., weapon arts named after the weapon, spells named after the school).
- **Seeding:** whether to pre-populate the catalog with skills already named in design discussion (Counterattack, Rampart Aura, Zone of Control, Overwatch, Mighty Strike, Precision Shot, Field Medicine, Dual Wield, Jump, Wade, Swiftfoot, Steal, Sneak, Recruit, etc.) as starter entries, or begin category pages empty.