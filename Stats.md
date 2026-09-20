[[Home]] > [[Unit Build & Specialization]] > Stats

# Stats

Stats define a unit's aptitudes. They determine how skills scale, how fast skills grow, and what a unit is naturally good at. They are the skeleton of the [[Unit Build & Specialization]] system.

Per the [[Design Principles]], all characters share the same possible base stat ceiling, but differ in starting base stats and growth rates. Stats are data-driven and their scaling weights are configurable per skill (see [[Engineering & Modding Direction|Design Principles]]).

---

## 1. The Eight Stats

The system is built around **8 stats**. All eight are now identified.

### Strength (STR)
- **Primary:** Physical damage from non-magic sources.
- **Secondary:** Weight mitigation (ability to carry heavy gear without movement/initiative penalties).
- **Not governed by STR:** Knockback (exclusive to specific skills and shield attacks). Armor-breaking (exclusive to specific skills and some magic).
- **Design Note:** STR is the brute-force stat. It governs impact, not accuracy.

### Vitality (VIT)
- **Primary:** Maximum HP.
- **Secondary:** Light magic healing scales off INT (1.0×) and VIT (0.3×), supporting the paladin hybrid archetype.
- **Not governed by VIT:** Physical armor/mitigation (comes from equipment only). Injury resistance (deferred to [[Death, Injury & Consequence]]). Down resistance (downed state triggers at 0 HP, no stat check).
- **Design Note:** VIT is strictly about how much punishment you can soak. It does not contribute to the armor formula.

### Agility (AGI)
- **Primary:** Dodge rating / evasion (scales with current AGI as it grows through leveling).
- **Secondary:** Movement range modifier (based on base AGI thresholds, does NOT grow with leveling).
- **Not governed by AGI:** Initiative/turn order (handled by the charge-time system and equipment weight). Turn speed (removed to prevent god-stat).
- **Movement Thresholds (from base AGI):**
  - Base AGI 1–2: **-1 move**
  - Base AGI 3–5: **+0 move** (average)
  - Base AGI 6–9: **+1 move**
  - Base AGI 10: **+2 move**
- **Design Note:** AGI's dodge scales with current AGI, but its movement bonus is locked to base AGI. This means two characters with the same current AGI can have different movement profiles based on their base AGI. See UI clarity requirement below.

### Dexterity (DEX)
- **Primary:** Physical accuracy. Physical critical rate.
- **Secondary:** Contributes to magic accuracy and magic crit at a reduced rate (~0.25×), supporting hybrid spellblade/skirmisher archetypes.
- **Not governed by DEX:** Healing crits (healing does not crit, no exceptions).
- **Design Note:** DEX is the physical precision stat. Its reduced-rate contribution to magic supports hybrids without creating a universal tax.

### Intelligence (INT)
- **Primary:** Magic damage. Magic hit rate.
- **Not governed by INT:** Healing amount (healing scales off WIS). Magic crit (scales off WIS).
- **Design Note:** INT is the offensive caster stat. It governs the force and application of damage magic.

### Wisdom (WIS)
- **Primary:** Magic critical rate. Debuff chance and application strength. Healing amount.
- **Secondary:** None. Magic mitigation belongs solely to Resolve.
- **Not governed by WIS:** Buff/debuff duration (static, set by the skill/spell). Magic damage mitigation (Resolve only).
- **Design Note:** WIS is the support/finesse caster stat. It governs healing, debuffs, and magical precision. WIS carries three core responsibilities (magic crit, debuff chance, healing). Watch for dominance during playtesting.

### Charisma (CHA)
- **Primary:** Recruitment chance (Recruit active skill scales off CHA, mitigated by enemy loyalty). Effectiveness of social skills (talking, singing, commanding, persuading).
- **Secondary:** Bond gain rate. Event outcomes. Surrender checks (CHA vs. enemy leader loyalty, the only in-dialogue stat roll).
- **Not governed by CHA:** Enemy surrender trigger (governed by the enemy's own loyalty gauge, not player CHA).
- **Design Note:** CHA bridges tactical combat and narrative. It is the commander's stat. Enemy leaders are not recruitable by default (see [[Recruitment]]).

### Resolve (RES)
- **Primary:** Reduces magic damage taken (the sole stat source of magic mitigation). Reduces enemy debuff success chance.
- **Design Note:** Resolve is the mental/magical toughness stat. It fills the magic-defense gap and creates distinct defensive archetypes. See the physical/magic tank split below.

---

## 2. Stat System Principles (Locked)

These govern how stats behave and are locked per the [[Unit Build & Specialization]] architecture.

- **Base stats are the level 1 innate values, capped at 10.** A recruit's base stats are fixed at recruitment and never change. All growth happens on top of them.
- **There is a global hard cap on growth:** the absolute maximum value a stat can reach through level-ups. It is dictated by max level and the growth curve. It is unrelated to temporary buffs at this time.
- **Growth per level scales with base stats.** A character with STR 10 and AGI 5 gains substantially more STR than AGI on each level up. Base stats indicate what a character is good at and what they continue to grow into.
- **Growth follows an asymptotic curve (diminishing returns).** Early and mid-level growth feels substantial, but late-level growth flattens out. This prevents high-level units from vastly outscaling mid-level units, keeping the army cohesive.
- **Some stats may have soft caps.** Beyond a soft cap, the marginal benefit of additional points decreases.
- **Dodge should not reach 100%.** 95% is likely too high. Evasion must leave room for counterplay and guaranteed-hit mechanics.
- **At level 1, current stats equal base stats.** Growth begins at level 2.
- **Growth rates may shift slightly depending on invested skills.** A character who invests heavily in polearm skills may see slightly faster STR growth.

---

## 3. Stat Budget and Outliers (Locked)

- **Base stat cap:** 10 per stat (at level 1, innate).
- **Average base stat:** 5 per stat (top of the average range).
- **Average total budget:** 40 points across 8 stats (8 × 5).
- **Outliers:** Characters with total base stats **10–13 points above or below** the average budget (roughly 27–30 or 50–53 total). Outliers should be noticeable and meaningful.
- **Recommendation threshold:** A base stat of **6 or higher** marks related skills as "recommended" (see [[Skill Recommendation System]]).

---

## 4. Stat Progression and Growth (Locked)

- **Growth is deterministic, not random.** Each level, every stat gains a fractional amount derived from its base stat and modified slightly by invested skills. Fractions accumulate; the displayed integer updates when thresholds are crossed.
- **Skill points are gained on level up.** Gain is probably flat per level.
- **Stats grow through leveling,** influenced by base stats and invested skills, per the growth scaling principle in Section 2.
- **Base stats are fixed at recruitment.** A character's base stats do not change after they are recruited. Growth happens on top of base stats.
- **Movement bonus is locked to base AGI.** The AGI movement threshold modifier does not increase as AGI grows through leveling. This makes recruitment decisions permanent and meaningful.
- **Dodge scales with current AGI.** As AGI grows through leveling, dodge chance increases.
- **Authored variance replaces dice.** Permanent or temporary stat changes come from narrative events, injuries, training facilities, and authored breakthrough moments — not random level-up rolls.

### Growth Parameters (Current Direction)

- **Level cap:** 50–100 (placeholder range). This gives meaningful progression without making each level feel too small.
- **Global stat cap & Curve:** The absolute cap is higher than 20 (likely 30–40). The *growth curve* is designed with diminishing returns: a base-10 stat should reach roughly 15 by level 20 and 20 by level 30, flattening out significantly afterward. This ensures high-level units don't vastly outscale mid-level units.
- **Growth formula (sketch, editable):** `gain_per_level(stat) = G × (base_stat / 10) × (1 − current_stat / GLOBAL_CAP)`, where G is a global growth constant (placeholder ~1.2) and the dampening term asymptotes growth toward the global cap.
- **UI shows comparative aptitudes,** not exact formulas (e.g., "STR growth: High"), per the [[Interface & Readability]] transparency direction.

---

## 5. Derived Stats

Derived stats are calculated from base stats, equipment, and skills. They are not directly upgraded with stat points.

- **Max HP:** Derived from VIT + equipment + level.
- **Movement Range:** `Base Move (5) + AGI Threshold Modifier − (Weight / Divisor) + Temporary Buffs`. See [[Tactical Combat]] for full formula.
- **Evasion %:** Derived from current AGI + equipment + skills. Capped at the global evasion limit.
- **Physical Mitigation:** Derived from equipment armor only. NOT from VIT.
- **Magic Mitigation:** Derived from Resolve (sole stat source) + possibly equipment (open question). Armor does NOT reduce magic damage.
- **Charge Fill Rate:** Modified by total equipment weight. Heavier gear fills slower. See [[Tactical Combat]].
- **Debuff Resistance:** Derived from Resolve. Reduces enemy debuff success chance.
- **Max Mana:** Flat base + scaling from INT and WIS at equal reduced weights. (Modified by Clothing armor support and specific skills).
- **Max Stamina:** Baseline 100. Not modified by any stat. Only increased by specific skills that explicitly raise it.

---

## 6. Physical / Magic Tank Split

Resolve creates distinct defensive archetypes. This is a locked design principle.

- **Physical tank:** High armor (equipment) + high VIT (HP). Resists physical damage. Vulnerable to magic and debuffs.
- **Magic tank:** High Resolve (+ magic-resist gear, open question). Resists magic and debuffs. Vulnerable to physical damage.

**Critical rule:** Armor (equipment) reduces PHYSICAL damage only. It does NOT reduce magic damage. Only Resolve reduces magic damage. WIS does not mitigate magic damage in any way. This preserves the "magic counters armor" counterplay. A high-armor unit with low Resolve is genuinely vulnerable to magic.

**Tuning warning:** We must ensure high-armor units don't also have high Resolve by default. If a unit can easily stack both armor and Resolve, they resist everything and become uncounterable. Equipment and skill design should encourage tradeoffs between physical and magical defense.

---

## 7. How Stats Interact with Combat

Stats feed into the [[Tactical Combat]] system, which uses a charge-time turn structure. Key interactions:

- **AGI → Dodge:** Current AGI determines evasion chance.
- **AGI → Movement:** Base AGI determines the movement threshold modifier.
- **Resolve → Magic Defense:** Resolve reduces magic damage and debuff chance.
- **Weight → Charge Time:** Total equipment weight affects charge fill rate and base charge cost. (Weight is derived from equipment, not a stat, but it interacts with STR for mitigation.)
- **STR → Weight Mitigation:** STR reduces the effective penalty of equipment weight.

The full charge-time system, movement formulas, and initiative mechanics are detailed on [[Tactical Combat]].

---

## 8. UI Clarity Requirement

Per the [[Interface & Readability]] pillar, the character sheet must display base and current stats separately for every stat, in the TOOV/TOR style: `Base → Current`.

This is especially critical for AGI, where base AGI determines movement but current AGI determines dodge. The UI must make this split clear to avoid confusion.

Example display:

```
Base AGI: 6 → Move +1
Current AGI: 10 → Dodge 24%
```

The recruitment screen must also show the movement and initiative implications of a recruit's base stats so the player can make informed choices. Growth aptitudes should be shown comparatively (e.g., "STR growth: High"), not as exact formulas.

---

## 9. System Risks and Tuning Warnings

These are documented blind spots and god-stat risks identified during system design. They must be respected during implementation to preserve build diversity.

### Risk A: The Dexterity Universal Tax
**The Trap:** If DEX affects magic accuracy/crit at too high a rate, every caster will be forced to invest in DEX, making it a universal tax.
**The Rule:** DEX contributes to magic accuracy/crit at ~0.25× rate. Pure casters should lose no more than ~1-2 points of effective accuracy/crit by ignoring DEX. Keep the ratio low enough that DEX is a bonus for hybrids, not a requirement for everyone.

### Risk B: The Agility Extra-Turn Trap
**The Trap:** If AGI governed turn frequency, it would be the most important stat in the game.
**The Rule:** AGI does NOT govern initiative or turn order. Turn order is handled by the charge-time system and equipment weight. AGI governs dodge and movement only.

### Risk C: The Vitality Double-Dip
**The Trap:** If VIT contributed to both HP and armor, it would be a god stat for tanks.
**The Rule:** VIT governs HP only. Armor/mitigation comes from equipment. VIT's only secondary role is light-magic healing scaling (at 0.3×).

### Risk D: Wisdom Load
**The Trap:** WIS governs magic crit, debuff chance, and healing. Now that magic defense has moved to Resolve and spell stability has been removed, WIS carries three core responsibilities — fewer than before, but still the caster's central stat.
**The Rule:** Watch WIS during playtesting. If every caster dumps everything into WIS and ignores INT, we have a problem. INT must remain the offensive caster stat.

### Risk E: Resolve / Armor Stacking
**The Trap:** If units can easily stack both high armor and high Resolve, they resist everything and become uncounterable.
**The Rule:** Equipment and skill design should encourage tradeoffs between physical and magical defense. Heavy armor and Resolve-boosting gear should be somewhat exclusive or costly.

---

## 10. Open Questions

- **Exact level cap:** 50, 100, or somewhere in between? Depends on campaign battle count.
- **Exact global hard cap value:** Likely 30-40, based on the asymptotic curve design.
- **Exact growth formula and global growth constant G.** The sketch formula is a starting point.
- **Exact movement penalty divisor:** The formula `Movement Range = Base Move + AGI Modifier − (Weight / Divisor)` needs tuning.
- **Magic defense from equipment:** Whether equipment contributes to magic mitigation alongside Resolve, or whether Resolve is the sole source.
- **Soft cap values:** Which stats have soft caps and at what values.
- **Training facility mechanics:** Active vs. passive training, limited slots, XP rate, resource costs. Lives on [[Army Management & Meta-Game]].