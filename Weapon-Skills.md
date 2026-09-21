[[Home]] > [[Unit Build & Specialization]] > [[Skills]] > [[Skill List]] > Weapon Skills

# Weapon Skills

Weapon skills are proficiency tracks. Each is an Unlock + Modify skill: leveling it improves attacks made with that weapon type (damage, accuracy, critical chance) and eventually unlocks Weapon Arts. Proficiency is gained by attacking with the weapon. This page defines each weapon skill's identity, debuff, scaling, and mechanical niche. Weapon Arts use the **Stamina** resource (dumping the bar; base cost to activate + overflow = bonus damage). Specific arts and their gating will be detailed when content is designed.

---

## 1. Page-Level Rules (Locked)

- **Weapon skill level cap:** 5.
- **Scaling & Recommendation:** Each weapon type scales with 1-2 primary stats. The Skill Recommendation System uses these stats to suggest weapons to recruits.
- **Debuff Identity:** Every weapon type has an associated debuff chance defining its identity, except where an explicit no-debuff identity is stated (Spears, Bows, Crossbows, and implement skills). Debuff application follows the on-hit rider rules on [[Debuffs]].
- **Shared Debuffs:** When two or more weapon types share a debuff (e.g., Blunt and 2H Blunt both applying Stun), they share the exact same base application chance and fixed duration. The only differences between them are base damage, weight, and range.
- **No Base DoTs:** Damage-over-Time debuffs (Bleed, Poison, Burn) are not assigned to base weapon types. They are reserved for subtypes, weapon arts, and skills/spells.
- **Subtypes:** Weapon subtypes (e.g., Halberds under Spears, Flails under Blunt) share the base weapon's arts, but may diverge in range, weight, and debuff.
- **Knockback:** Exclusive to specific skills and shield attacks. No weapon type knocks back innately except Shields.
- **Armor-breaking:** Permanent equipment destruction is not a weapon innate. "Sunder" is a temporary armor debuff.
- **Piercing line attacks:** Belong to Spears (and polearm subtypes).
- **Cross-category unlocks:** Mighty Strike (any level 2 melee weapon skill), Precision Shot (any level 2 ranged skill).

---

## 2. Melee Weapons

**Fists**
- **Identity:** Unarmed combat and fist weapons (claws, gauntlets). The universal fallback and a viable build axis.
- **Range:** 1
- **Weight:** None (unarmed) / Very light (fist weapons)
- **Scaling:** STR / DEX
- **Debuff:** Stagger (reduced accuracy). Martial arts and rapid strikes disorient the target's guard.
- **Special:** Unarmed attacks carry the lowest charge cost in the game.

**Daggers**
- **Identity:** Light, fast, backstab synergy; the offhand staple.
- **Range:** 1
- **Weight:** Very light
- **Scaling:** DEX / AGI
- **Debuff:** Unsteady (reduced dodge). Slashing tendons and muscles breaks the target's footing.

**1H Swords**
- **Identity:** The balanced one-hander; parry and riposte arts.
- **Range:** 1
- **Weight:** Light-medium
- **Scaling:** STR / DEX
- **Debuff:** Unsteady (reduced dodge). Disorienting strikes and parries break the target's guard.

**2H Swords**
- **Identity:** Heavy cleaving cuts; wide-arc arts.
- **Range:** 1
- **Weight:** Heavy
- **Scaling:** STR
- **Debuff:** Enfeeble (reduced damage dealt). Devastating blows sap the target's physical power.

**Axes**
- **Identity:** Armor-crushing chops.
- **Range:** 1
- **Weight:** Medium-heavy
- **Scaling:** STR
- **Debuff:** Sunder (reduced physical armor). Cleaving through plate and mail.

**Blunt (1H)**
- **Identity:** The stunner; shield-compatible blunt.
- **Range:** 1
- **Weight:** Light-medium
- **Scaling:** STR
- **Debuff:** Stun (chance to skip Action/Active Skill components). Concussive blows to the helm.

**2H Blunt**
- **Identity:** Siege blunt; anti-structure specialist.
- **Range:** 1
- **Weight:** Very heavy
- **Scaling:** STR
- **Debuff:** Stun (chance to skip Action/Active Skill components; shares exact base chance and duration with 1H Blunt).

**1H Katana**
- **Identity:** Precision cutting; critical-focused.
- **Range:** 1
- **Weight:** Light-medium
- **Scaling:** DEX
- **Debuff:** Shaken (reduced healing received). Shocking, precise cuts disrupt the target's focus and mending.

**2H Katana**
- **Identity:** Committed cutting power; counter-stance arts.
- **Range:** 1
- **Weight:** Heavy
- **Scaling:** STR / DEX
- **Debuff:** Enfeeble (reduced damage dealt). Massive sweeping cuts sever muscle and sap power.

**Spears**
- **Identity:** Reach and piercing lines. No debuff.
- **Range:** 1-2
- **Weight:** Medium
- **Scaling:** STR / DEX
- **Special:** Piercing line attacks; exempt from the 1-step melee elevation limit (can attack across 2 steps of elevation).
- **Subtype note:** Halberds and poleaxes are spear subtypes.

**Whips**
- **Identity:** Reaching control; battlefield manipulation.
- **Range:** 1-2
- **Weight:** Light
- **Scaling:** DEX / AGI
- **Debuff:** Hamstring (reduced movement range). Tangling legs and ankles.
- **Special:** Exempt from the 1-step melee elevation limit.

---

## 3. Ranged Weapons

*Arc Rules:* **High Arc** weapons can target tiles over low cover or intervening units (lobbed trajectory). **Flat Arc** weapons require strict line of sight and are blocked by low cover or intervening units.

**Bows**
- **Identity:** Mobile skirmish ranged. No debuff.
- **Range:** 4-5 *(tune)*, minimum range 2 *(tune)*.
- **Arc:** High Arc
- **Weight:** Light-medium
- **Scaling:** DEX
- **Special:** Lowest charge cost among ranged weapons; move-and-shoot friendly.

**Crossbows**
- **Identity:** The static heavy hitter. No debuff.
- **Range:** 2-3 *(tune)*, minimum range 2 *(tune)*.
- **Arc:** Flat Arc
- **Weight:** Medium-heavy
- **Scaling:** DEX
- **Special:** Highest base damage out of all ranged weapons; high charge cost (slow reload).

**1H Firearms**
- **Identity:** The offhand gun; gunblade and sword-and-pistol builds.
- **Range:** 2-3 *(tune)*, minimum range 2 *(tune)*.
- **Arc:** Flat Arc
- **Weight:** Light
- **Scaling:** DEX
- **Debuff:** Shaken (reduced healing received). The deafening crack of gunfire shatters resolve.
- **Special:** Occupies one hand, enabling Dual Wield combinations.

**2H Firearms**
- **Identity:** Long-range armor answer.
- **Range:** 4-5 *(tune)*, minimum range 2 *(tune)*.
- **Arc:** Flat Arc
- **Weight:** Heavy
- **Scaling:** DEX / STR
- **Debuff:** Shaken (reduced healing received). Heavy caliber shock.
- **Special:** Innate armor penetration (a static percentage of damage ignores physical armor).

**Thrown**
- **Identity:** Short-range hybrid; the melee build's ranged poke.
- **Range:** 2-3 *(tune)*.
- **Arc:** High Arc
- **Weight:** Light-medium (per item)
- **Scaling:** STR / DEX
- **Debuff:** Stagger (reduced accuracy). Blunt impact from a thrown object disorients the target.
- **Special:** Infinite ammo (retrievable/weapons are not consumed like alchemical items).

---

## 4. Implements

**Staffs**
- **Identity:** The caster's melee-capable implement.
- **Scaling:** INT / WIS
- **Debuff:** N/A (implement exception).
- **Special:** Leveling increases spell potency and accuracy. Staffs can make melee attacks treated as blunt-type (stun debuff).

**Spellbooks**
- **Identity:** The pure caster's implement; offhand-compatible.
- **Scaling:** INT / WIS
- **Debuff:** N/A (implement exception).
- **Special:** Leveling increases spell potency and accuracy. Occupies one hand.

**Instruments**
- **Identity:** The singer's implement.
- **Scaling:** CHA
- **Debuff:** N/A (implement exception).
- **Special:** Governs and enhances Singing-school payloads; weak as a melee weapon.

**Shields**
- **Identity:** The defensive weapon; bash and deny.
- **Range:** 1
- **Weight:** Light-medium (offhand)
- **Scaling:** STR / VIT
- **Debuff:** N/A (identity is knockback + parry).
- **Special:** Shield attacks are one of only two innate knockback sources. Shield skill passives grant parry/evasion bonuses.

---

## 5. Exotic

- **Identity:** Reserved for future weapon types that earn a purpose. Currently empty.

---

## 6. Deviations From TOOV (Purpose Statements)

- **Shields added.** Shield attacks (knockback) are locked on [[Tactical Combat]]; a shield proficiency track is required to scale them and to host parry passives.
- **Exotic added.** A catch-all so future purposeful additions don't require restructuring the category list.
- **Fusils split into 1H and 2H Firearms.** TOOV's single firearms entry cannot express the offhand-gun build (sword + pistol under Dual Wield), which is a purposeful archetype in a no-class system.
- **Instruments repurposed.** TOOV treats Instruments as a combat weapon; we move songs to the Singing Support school and make Instruments the singer's implement, parallel to Staffs/Spellbooks.
- **No Anatomy/slayer skills here.** Slayer cluster (beasts only) lives in Technique per locked decisions.
- **No elemental Augments here.** Elemental augmentation clusters live on [[Magic Skills]].