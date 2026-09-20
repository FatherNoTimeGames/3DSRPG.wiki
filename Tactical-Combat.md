[[Home]] > Tactical Combat

# Tactical Combat

**Contents:**
- [[Debuffs]]
- [[Stealth & Detection]]

Tactical Combat is the core gameplay moment. It expresses the [[build system|Unit Build & Specialization]], generates the inputs for the [[narrative|Narrative & Event Web]], and drives the [[death/injury system|Death, Injury & Consequence]]. The core loop uses a charge-time turn structure on a hexagonal grid.

---

## 1. The Battlefield

### Grid and Spatial Rules (Locked)

- **Grid:** Hexagonal. Chosen over square to allow clean facing zones (no diagonal orphans), true circular AOE, and uniform movement/distance.
- **Movement:** Costs 1 per hex.
- **Elevation:** Integer steps.
  - **Movement Cost:** Uphill movement costs +1 per elevation step. Downhill costs normal.
  - **Line of Sight:** Blocked if the straight line between attacker and target passes below an intervening tile's height (ridge/wall).
  - **Ranged Range:** Net height advantage adds to effective range (attacker higher), subtracts when lower (with a floor so ranged never becomes useless uphill).
  - **Melee Height Bonus:** A small accuracy or mitigation bonus is granted when attacking from higher ground, **strictly limited to a height difference of 1 step.** A unit cannot melee attack a unit 2 steps below them.
  - **Melee Height Exemptions:** Polearms, whips, and weapons with 1-2 or 2-3 range are exempt from the 1-step limit.

### AOE Shapes

- **AOE shapes are hex-based and approximate a circle.**
- **Range 1:** 7 tiles (center + 6 neighbors).
- **Range 2:** 19 tiles (center + 6 range-1 + 12 range-2).
- This provides consistent silhouette families at every radius.

---

## 2. Facing & Positioning

### Facing Rules (Locked)

- **A unit must always choose a direction to face.**
- **Facing Timing:** Set at the end of the unit's turn. Soft-locked until their next turn. One setting per multi-component turn.
- **Exceptions:** Triggering a reaction instantly changes the unit's facing to face the triggering attacker. Specific skills/spells may also change facing.

### Hex Facing Zones & Positioning Bonuses (Locked)

Positioning modifies accuracy only. Damage amplification from positioning is gated behind specific skills.

- **Front (1 tile) + Front-Sides (2 tiles):** Baseline accuracy (0% modifier).
- **Flank / Back-Sides (2 tiles):** +20% accuracy.
- **Back (1 tile):** +40% accuracy.

---

## 3. The Charge-Time Turn (Locked)

### Core System

- **CT (Charge Time tick):** The base unit of time in the charge-time system. Every time 1 CT tick passes, every unit's charge gauge receives +1 CT.
- **Charge Gauge:** Every unit has a charge gauge that fills over time. When the gauge reaches its **gauge max**, the unit's turn comes up.
- **Default gauge max:** 50 CT. A unit with no equipment weight acts once per 50 CT ticks.
- **Global turn:** 50 CT ticks (e.g., Turn 1 ends at 50 CT, Turn 2 ends at 100 CT). **Strictly a pacing descriptor** for design and narrative. It is not a mechanical measurement, must never trigger mechanics, and must never be displayed in the UI.
- **Equipment weight:** Increases the gauge max. A unit with total effective equipment weight `W` has a gauge max of `50 + W` CT. This means heavier units act less frequently (they need more CT ticks to reach their threshold).
- **Gauge Reset:** After a unit takes its turn, its gauge resets to 0. It must then accumulate enough CT ticks to reach its gauge max again.
- **STR mitigation:** STR reduces the effective weight penalty, lowering the amount of weight added to the gauge max. (Formula tune-level; see [[Equipment & Loadout]]).

### The 3-Component Turn

A unit's turn consists of up to three components. **All components are optional.**

- **Move (Optional):** Adds charge cost based on distance moved. Skipping Move saves charge.
- **Action (Optional):** One of: attack / use item / cast spell. Adds charge cost based on action type.
- **Active Skill (Optional):** Specific skills. Adds charge cost based on skill.

### The "Do Nothing" Action

- A unit can do nothing on their turn (skip all 3 components), paying only the base weight cost. This allows them to act sooner next time, promoting the "hold the line" positioning fantasy.

---

## 4. Reactions & Overwatch

### Free Reactions (Locked)

- **No Charge Cost:** Reactions (like Counterattack) do not add charge cost to the reacting unit. They exist outside the charge economy.
- **Trigger Cap:** Per-cycle (between the unit's turns), skill-scalable. A core reaction like Counterattack should cap around 3 triggers per cycle at max skill level.
- **Skill Level Caps:** Similar skill types (weapons, magic) share a max level cap, though the cap does not have to be universal across all types.
- **Active Turn Immunity:** A unit cannot trigger reactions while actively taking their own turn.
- **No Countering a Counter:** Reactions never trigger reactions. A unit hit by a counterattack cannot counter back.
- **Enemy-Only Trigger:** Reactions only trigger when the source of damage is an enemy. Friendly fire never triggers a reaction.
- **Trigger Scope (Locked):** Counterattacks trigger on direct weapon attacks, piercing weapon attacks, and **melee AOE weapon attacks** (e.g., Cleave). They do **NOT** trigger on magical or ranged AOE spells, and they do **NOT** trigger on Weapon Arts of any kind. Weapon Arts are committed, telegraphed techniques that bypass reflexive counters.
- **Reaction Facing Shift:** Triggering a reaction instantly changes the unit's facing to face the triggering attacker.
- **Weapons Only:** Units can only counter using physical weapon attacks (including the unarmed punch). Magic spells cannot be used to counter.

### Reaction Targeting & Weapon Fallback (Locked)

When a unit with a reaction skill is hit by an enemy attack (direct, piercing, or melee AOE):

1. **Determine the attack direction:** the line from the reacting unit toward the attacker. For origin-based AOE with no clear line, the line toward the caster/origin.
2. **Valid targets are enemies only.** Allies standing along the line are ignored for trigger validity and target selection.
3. **Check primary equipped weapon:** is there an enemy within its range along that line? If yes, counter with the primary weapon.
4. **If not, check secondary equipped weapon** the same way.
5. **If neither reaches,** and a hand slot is empty, check the base punch (range 1).
6. **If nothing reaches,** no counter occurs.

The counter is a normal physical attack with the chosen weapon, aimed along that line, applying the weapon's normal behavior (piercing hits all units in the line up to the target; AOE as normal; debuff chances apply).

**Single-target tiebreak (Current Direction):** prefer the triggering attacker if they are within the chosen weapon's range; otherwise the nearest enemy along the line.

**Worked examples:**
- A crossbow user hit by a 3-range spear: the attacker is within crossbow range along the line, so the counter fires with the crossbow.
- An archer attacked in melee by a sword: the bow cannot reach an adjacent tile, and with no secondary weapon the counter falls back to the base punch (empty offhand).
- A Mage hit by an assassin: The Mage cannot cast a spell to counter. They must strike with their equipped staff, or punch if their hands are full/empty.
- A piercing spear thrust that hits the unit behind its target: that unit's counter fires back along the line. With a spear equipped, the counter itself pierces, hitting both the intervening unit and the original attacker. The original attacker does not counter back (Active Turn Immunity), and the intervening unit does not counter back either (No Countering a Counter).
- Your own mage's AOE catches you: no counter triggers (Enemy-Only Trigger).
- An enemy mage's Fireball (magical AOE) hits a unit with Counterattack: no counter triggers (Trigger Scope).
- An enemy's Cleave (melee AOE) hits a unit with Counterattack: the counter triggers (Trigger Scope).
- An enemy uses a Weapon Art on a unit with Counterattack: no counter triggers (Trigger Scope).

### Base Punch (Current Direction)

- **Each hand slot not holding a weapon, shield, or offhand item provides a base punch attack,** range 1. Both punches are the same attack.
- **A fully unarmed unit has two punch options.** This makes unarmed a viable build axis that skills can be built around, not merely a fallback.
- **Scales with the Fists weapon skill;** weak by default.
- The reaction fallback chain uses the punch when a hand is empty and no equipped weapon reaches.

### Overwatch (Locked)

- **Overwatch is an Active Skill:** it sets a watched direction and immediately ends the unit's turn. It behaves like a reaction skill but is never passive.
- **Watched zone:** the unit's front arc extended to its weapon range.
- **Trigger conditions:** enemy movement through the watched arc, or enemy attacks originating from the watched arc.
- **Shared Cap:** Overwatch triggers draw from the same per-cycle reaction cap as counters. Each overwatch trigger consumes one.
- **Single-Shot per Activation:** once overwatch fires, the state is spent. A second enemy moving into the arc gets nothing.
- **Coexists with Counters:** the unit's own counterattacks do not cancel overwatch, and overwatch firing does not cancel the unit's counter ability. Both draw from the shared cap.
- **Persistence:** the watched state lasts until it fires once, or until the unit's next turn.
- **Future unlock (Current Direction):** a passive skill granting persistent overwatch (resume watching after firing). To be designed on [[Skills]].

---

## 5. Friendly Fire (Locked)

- **Default Rule:** Piercing attacks and AOE effects affect *all units* in their path/area, including allies.
- **Exceptions:** Specific skills or spells may be explicitly designed to avoid friendly fire (e.g., "Deals damage to all *enemies* in area"). These exceptions will be defined on a case-by-case basis in [[Skills]].

---

## 6. Auras & Zones of Control

### Rampart Aura (Baseline)

- **Rampart Aura:** TO style. The unit gains a free attack when an adjacent enemy enters or moves through their aura (subject to reaction trigger rules and caps).

### Zone of Control Variant (Current Direction)

- **Zone of Control:** D&D/Those Who Rule style. Explored as a skill level unlock. Triggers a free attack when an enemy *leaves* the aura within weapon range.

### Weapon Identity & Debuffs (Locked)

- **Every weapon type — and subtype where logical — has an associated debuff chance** that defines its identity. Examples: most blunt weapons carry a chance to stun (with special outliers); axes carry a chance to sunder armor. Debuffs should be logical and create realistic weapon identities. See [[Debuffs]] for the master list and rules.
- **Exceptions:** Bows and crossbows carry no debuff. Their identity is range and safety.
- **Polearms (Locked):** spears carry no debuff; their identity is reach and piercing line attacks. Subtypes like halberds and poleaxes may carry debuffs (e.g., sunder or bleed).

---

## 7. Stealth & Detection (Pointer)

Stealth is a concealment state entered via the Stealth Active Skill. Player-controlled stealthed units render translucent to their controller; enemy stealthed units are fully invisible to the opposing team until Stealth breaks. Stealth lasts until the beginning of the stealthed unit's next turn unless broken earlier. Full rules — entry, breaking, Detection, from-stealth bonuses — live on [[Stealth & Detection]]. Combat-critical cross-references only:

- **Any damage or AOE debuff application breaks Stealth,** including DoT ticks and area effects.
- **Several debuffs block Stealth:** Expose, Oil, Knockdown, Charm, Sleep, Petrify, Berserk, and Marked (see [[Debuffs]] Section 2).
- **Single-target enemy payloads cannot select invisible units;** area payloads can include their tiles.
- **Allied Tells:** Allies interacting with a stealthed unit display persistent UI/VFX to give the opposing team a visual clue without breaking Stealth.

---

## 8. Resources: Mana & Stamina (Spend-Pools)

The charge gauge (Section 3) governs turn frequency. Two spend-pools govern ability usage.

### Mana (magical / arcane)

- Spent on Magic payloads and mana-scaling melee niches (e.g., a blademaster whose damage scales with current mana).
- **Max Mana (Current Direction):** flat base + scaling from **INT and WIS at equal reduced weights** (both caster archetypes spend mana), + Clothing armor support (+Max Mana per piece), + specific skills that raise it. Exact weights are tune-level. (Alternative considered: scale from the single higher of INT/WIS.)
- Mana regeneration and per-battle vs per-turn refresh remain open (balancing / [[Stats]]).

### Stamina (martial / physical)

- **Starts at 0** each battle and **builds up** via: a small amount per hit landed, a small amount per hit taken, and a small amount per CT tick. (Amounts tune-level.)
- **Max Stamina:** baseline **100.** **Not modified by any stat.** Only increased by specific skills that explicitly raise it.
- **Spent on:** Weapon Arts, physical Active Skills, and Techniques.
  - **Weapon Arts:** activating an art spends the unit's current Stamina. Each art has a **base cost** (minimum to activate); Stamina spent beyond the base cost (**overflow**) increases the art's damage. Dumping a full bar yields a bigger art.
  - **Skills & Techniques (default):** require/consume a **fixed Stamina amount** (which may be large), unless the skill states otherwise. No overflow damage scaling by default.
- **No armor hook:** no armor type grants +Max Stamina or +Stamina regen, because nearly all non-mage units use Stamina (too broad to tie to armor). Mana is niche (mages), which is why Clothing→Max Mana exists.

---

## 9. UI Requirements (Critical)

### Dynamic Turn Order List

- **Requirement:** The game must show a long, projected timeline of upcoming turns.
- **Dynamic Updates:** The list must update dynamically as actions are taken and charge costs are paid. When a unit acts and pays a charge cost, the list recalculates to show how that affected everyone's upcoming turn order.
- **Readability:** Must be readable at a glance, allowing the player to plan around charge delays.
- **No Global Turn Display:** The UI must never display the "Global Turn" counter.

### No Handholding / Explicit Language

- **Rule:** The UI should not solve tactical puzzles for the player. We will not color-code grid tiles to warn of friendly fire or highlight "safe" zones.
- **Explicit Tooltips:** Instead, tooltips must use precise, unambiguous language to describe exactly what an effect does.
  - *Example:* "Deals Fire damage to **all units** in a 2-hex radius." (Implies friendly fire).
  - *Example:* "Restores HP to **all allies** in a 2-hex radius." (Implies no friendly benefit to enemies).
- The player is expected to look at the spatial preview, read the explicit text, and make their own tactical decision.

---

## 10. Open Questions

- **Dual-wield and unarmed interaction:** Can a fully unarmed unit attack with both punches in one Action component? Belongs on [[Skills]].
- **Persistent overwatch passive:** exact unlock tier and behavior. Belongs on [[Skills]].
- **Ranged minimum ranges:** whether bows/crossbows have minimum ranges. Belongs on [[Equipment & Loadout]] but affects reaction logic.
- **Exact charge fill rate formulas:** the math governing STR weight mitigation.
- **Exact charge costs per component:** the math for Move (per tile), Action (per type), and Active Skill (per skill).
- **Reaction skill level caps:** exact numbers for weapon vs. magic caps.
- **Max Mana weights:** exact INT/WIS weights and flat base (Current Direction: equal reduced weights + flat base).
- **Stamina build amounts:** exact values per hit landed, per hit taken, per CT tick.
- **Mana regeneration:** per-battle vs per-turn vs per-CT-tick refresh.