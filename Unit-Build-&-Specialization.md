[[Home]] > Unit Build & Specialization

# Unit Build & Specialization

This is the trunk of the system tree. Every other pillar depends on decisions made here. [[Tactical Combat|Combat]] expresses these builds. [[Enemy AI & Doctrine|Enemies]] use these builds. The [[Narrative & Event Web|narrative]] tracks behavior through these builds. The [[Army Management & Meta-Game|meta-game]] manages these builds. If this pillar is unclear, everything downstream is unclear.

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

| Layer | Purpose | Sub-Page |
|---|---|---|
| **Stats** | Define a unit's aptitudes and scaling potential. | [[Stats]] |
| **Skills** | Define what a unit can do. Unlocked with points, improved through use. | [[Skills]] |
| **Equipment** | Define what a unit is carrying. Interacts with skills and stats. | [[Equipment & Loadout]] |
| **Progression** | How skill points are earned, spent, and how skills level up. | [[Stat Progression & Growth]] |

These layers are data-driven. Per the [[Design Principles#6. Engineering & Modding Direction|Engineering & Modding Direction]], all four layers should be defined as Godot Resources or structured data. A unit's build is a composition of stat values, unlocked skills, skill levels, and equipped items. No hard-coded class templates.

**Behavior Block connection.** Skills are assembled from [[Behavior Blocks]]. Each skill is a chain of blocks with parameters. The stat system determines how those blocks scale. The equipment system determines which blocks are available or modified. This is the data flow:
