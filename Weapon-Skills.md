[[Home]] > [[Unit Build & Specialization]] > [[Skills]] > [[Skill List]] > Weapon Skills

# Weapon Skills

Weapon skills are proficiency tracks. Each is an Unlock + Modify skill: leveling it improves attacks made with that weapon type (damage, accuracy, critical chance) and eventually unlocks Weapon Arts. Proficiency is gained by attacking with the weapon. This page defines the tracks, their scaling affinities, and the category structure. Per-item statistics — range, weight, arc, debuff identity, base chances — are finalized on [[Equipment & Loadout]], because they are properties of weapons, not of skill tracks. Weapon Arts unlock at skill levels 2, 3, 4, and 5 — one art per level above unlock — for a target of 4 arts per weapon skill. Weapon Arts use the **Stamina** resource (dumping the bar; base cost to activate + overflow = bonus damage). Specific arts will be detailed when content is designed.

---

## 1. Page-Level Rules (Locked)

- **Weapon skill level cap:** 5.
- **Scaling model (Locked): every weapon is dual-stat, weighted 0.7 primary / 0.3 secondary.** The field is labeled **Majority Scaling** and lists primary first. Attack scaling = 0.7×primary + 0.3×secondary. Measured band: primary specialist ~84% of the old either/or ceiling, balanced hybrid 100%, off-primary ~61%. Ladder: primary specialist > hybrid > off-primary. Weapon damage coefficients are renormalized during balancing (see [[Equipment & Loadout]]).
- **Defensive stats in scaling (Locked):** VIT and RES are never primary (0.7) damage scalars. VIT may appear as a secondary (0.3) where thematically strong (the bruiser signature on axes/blunt/shields). RES is excluded from weapon scaling entirely.
- **Recommendation stars (Locked):** a weapon is starred when its **primary (0.7)** stat is 6+ at recruitment. The secondary (0.3) stat never triggers a star.
- **Hybrid discovery (Locked):** the 0.7/0.3 splits are published in the game's documentation so advanced players can plan hybrid builds, but the in-game recommendation UI does not advertise secondary-stat hybrids. Carry the star rule and disclosure rule to [[Skill Recommendation System]] when built.
- **Proficiency:** gained by attacking with the weapon; improves damage, accuracy, and critical chance (tune-level).
- **Weapon Arts:** use the Stamina resource; shared across all subtypes of a weapon type.
- **Subtypes:** share the base type's arts, but may diverge in range, weight, arc, debuff, and other effects (designed on [[Equipment & Loadout]]).
- **Weapon debuff rules live on [[Equipment & Loadout]]:** debuff identities per weapon and subtype, base application chances, fixed durations, shared-debuff parity, and the no-base-DoT rule.
- **Knockback:** exclusive to specific skills and shield attacks. No weapon type knocks back innately except Shields.
- **Piercing line attacks:** belong to Spears and polearm subtypes.
- **Cross-category unlocks:** Mighty Strike (any level 2 melee weapon skill), Precision Shot (any level 2 ranged weapon skill).
- **No Exotic category:** future weapon types earn their own category or subtype when they have a purpose.

---

## 2. Melee Weapons

**Fists**
- **Identity:** Unarmed combat and fist weapons (claws, gauntlets). The universal fallback and a viable build axis.
- **Included:** unarmed strikes, claws, gauntlets, cestus.
- **Majority Scaling:** DEX 0.7 / STR 0.3
- **Range / Weight:** 1; none unarmed, very light for fist weapons *(provisional)*
- **Special:** unarmed attacks carry the lowest charge cost in the game.

**Daggers**
- **Identity:** Light, fast, backstab synergy; the offhand staple.
- **Included:** daggers, knives, stilettos.
- **Majority Scaling:** DEX 0.7 / AGI 0.3
- **Range / Weight:** 1; very light *(provisional)*

**1H Swords**
- **Identity:** The knight's one-hander; strength with mobility, parry and riposte arts.
- **Included:** arming swords, shortswords, rapiers.
- **Majority Scaling:** STR 0.7 / AGI 0.3
- **Range / Weight:** 1; light-medium *(provisional)*

**2H Swords**
- **Identity:** Heavy cleaving cuts; the precision greatsword, wide-arc arts.
- **Included:** longswords, greatswords, zweihanders.
- **Majority Scaling:** STR 0.7 / DEX 0.3
- **Range / Weight:** 1; heavy *(provisional)*

**Axes**
- **Identity:** Armor-crushing chops.
- **Included:** hand axes, battle axes.
- **Majority Scaling:** STR 0.7 / VIT 0.3
- **Range / Weight:** 1; medium-heavy *(provisional)*

**2H Axes**
- **Identity:** Two-handed cleaving chops; heavier armor-crushing than 1H axes.
- **Included:** greataxes, executioner's axes.
- **Majority Scaling:** STR 0.7 / VIT 0.3
- **Range / Weight:** 1; very heavy *(provisional)*

**Blunt (1H)**
- **Identity:** The stunner; shield-compatible blunt.
- **Included:** maces, clubs, warhammers, flails.
- **Majority Scaling:** STR 0.7 / VIT 0.3
- **Range / Weight:** 1; light-medium *(provisional)*

**2H Blunt**
- **Identity:** Siege blunt; the heaviest melee impact in the game.
- **Included:** mauls, great hammers.
- **Majority Scaling:** STR 0.7 / VIT 0.3
- **Range / Weight:** 1; very heavy *(provisional)*

**1H Katana**
- **Identity:** Precision cutting; critical-focused, ki-discipline flavor.
- **Included:** wakizashi, uchigatana.
- **Majority Scaling:** DEX 0.7 / INT 0.3
- **Range / Weight:** 1; light-medium *(provisional)*

**2H Katana**
- **Identity:** Committed cutting power; counter-stance arts, ki-discipline flavor.
- **Included:** katana, nodachi, odachi.
- **Majority Scaling:** DEX 0.7 / WIS 0.3
- **Range / Weight:** 1; heavy *(provisional)*

**Spears**
- **Identity:** Reach and piercing lines; the precision thrust.
- **Included:** spears, pikes, tridents, halberds, glaives.
- **Majority Scaling:** DEX 0.7 / STR 0.3
- **Range / Weight:** 1-2; medium *(provisional)*
- **Special:** piercing line attacks; exempt from the 1-step melee elevation limit.

**Whips**
- **Identity:** Reaching control; battlefield manipulation.
- **Included:** whips, chains.
- **Majority Scaling:** DEX 0.7 / AGI 0.3
- **Range / Weight:** 1-2; light *(provisional)*
- **Special:** exempt from the 1-step melee elevation limit.

**Staffs**
- **Identity:** The monk's implement; a melee-capable caster focus and the canonical hybrid weapon.
- **Included:** quarterstaffs, staves, monk's staves.
- **Majority Scaling:** WIS 0.7 / DEX 0.3
- **Range / Weight:** 1; light-medium *(provisional)*
- **Special:** leveling increases spell potency and accuracy. Staffs make melee attacks treated as blunt-type. Functions as a spell focus.

**Spellbooks**
- **Identity:** The support/control implement; offhand-compatible caster focus.
- **Included:** grimoires, tomes.
- **Majority Scaling:** WIS 0.7 / INT 0.3
- **Range / Weight:** 1; light *(provisional)*
- **Special:** leveling increases spell potency and accuracy. Occupies one hand. Functions as a spell focus.

**Instruments**
- **Identity:** The singer's implement.
- **Included:** lutes, harps, drums, flutes.
- **Majority Scaling:** CHA 0.7 / WIS 0.3
- **Range / Weight:** 1; light *(provisional)*
- **Special:** governs and enhances Singing-school payloads; weak as a melee weapon.

**Shields**
- **Identity:** The defensive weapon; bash and deny.
- **Included:** bucklers, kite shields, tower shields.
- **Majority Scaling:** STR 0.7 / VIT 0.3
- **Range / Weight:** 1; light-medium, offhand *(provisional)*
- **Special:** shield attacks are one of only two innate knockback sources. Shield skill passives grant parry/evasion bonuses, including vs. ranged attacks.

---

## 3. Ranged Weapons

*Arc rules (provisional; finalize on Equipment):* **High Arc** weapons can target tiles over low cover or intervening units (lobbed trajectory). **Flat Arc** weapons require strict line of sight and are blocked by low cover or intervening units.

**Bows**
- **Identity:** Mobile skirmish ranged; the longest-reaching high arc.
- **Included:** shortbows, longbows.
- **Majority Scaling:** DEX 0.7 / AGI 0.3
- **Range / Arc / Weight:** 4-5, minimum 2 *(tune)*; High Arc; light-medium *(provisional)*
- **Special:** lowest charge cost among ranged weapons; move-and-shoot friendly.

**Crossbows**
- **Identity:** The static heavy hitter; highest base damage, shortest range.
- **Included:** hand crossbows, crossbows, arbalests.
- **Majority Scaling:** DEX 0.7 / STR 0.3
- **Range / Arc / Weight:** 2-3, minimum 2 *(tune)*; Flat Arc; medium-heavy *(provisional)*
- **Special:** high charge cost (slow reload).

**1H Firearms**
- **Identity:** The offhand gun; gunblade and sword-and-pistol builds.
- **Included:** pistols.
- **Majority Scaling:** DEX 0.7 / AGI 0.3
- **Range / Arc / Weight:** 2-3, minimum 2 *(tune)*; Flat Arc; light *(provisional)*
- **Special:** innate armor penetration. Occupies one hand, enabling Dual Wield combinations.

**2H Firearms**
- **Identity:** Long-range armor answer.
- **Included:** muskets, rifles.
- **Majority Scaling:** DEX 0.7 / STR 0.3
- **Range / Arc / Weight:** 4-5, minimum 2 *(tune)*; Flat Arc; heavy *(provisional)*
- **Special:** innate armor penetration (identical to 1H Firearms).

**Wands**
- **Identity:** The focused offensive implement; fast, precise spell channeling at range.
- **Included:** wands, rods, scepters.
- **Majority Scaling:** INT 0.7 / WIS 0.3
- **Range / Arc / Weight:** 2-3 *(tune)*; Flat Arc; very light *(provisional)*
- **Special:** leveling increases spell potency and accuracy. Occupies one hand. Functions as a spell focus.

**Implements**
- **Identity:** Unconventional combat tools you propel by hand or breath rather than bowstring, mechanism, or gunpowder: the short-mid ranged catch-all.
- **Included:** throwing knives, shuriken, bolas, nets, boomerangs, blowguns, slings.
- **Majority Scaling:** DEX 0.7 / AGI 0.3
- **Range / Arc / Weight:** 1-3 *(tune)*; arc varies by subtype; light-medium *(provisional)*
- **Special:** an umbrella of many subtypes, each with its own debuff and other effects (designed on [[Equipment & Loadout]]). **No ammo management.**

---

## 4. Design Decisions (Decision Log)

1. **Scaling model.** Debated either/or (both specialists at full power, but wastes points in the lower stat and makes hybrids worst) vs weighted (clean primary>hybrid>off-primary ladder, but compresses ceilings and demotes off-primary). Ran math exercises on STR/DEX and INT/WIS weapons to measure both. **Locked: every weapon is dual-stat weighted 0.7 primary / 0.3 secondary** (tightened from 0.75/0.25 to close the specialist/hybrid gap). Rationale: one uniform rule, no wasted points, secondaries stay kickers, a readable ladder on every weapon, and every weapon carries a documented hybrid angle for the discovery lock. Damage coefficients renormalized in balancing.
2. **Defensive stats in scaling.** VIT and RES are never primary damage scalars; VIT may be a secondary (the bruiser signature on axes/blunt/shields); RES is excluded from weapon scaling. Rationale: VIT/RES are already load-bearing defensive stats; making them offensive creates god-stat/trap-weapon tension and hidden damage synergies.
3. **Implements restructure.** Dissolved the caster-Implements grouping and redistributed by basic-attack type: Staffs, Spellbooks, Instruments, Shields → Melee; Wands → Ranged. Repurposed the freed name **Implements** for the thrown/hand-launched catch-all, redefined as "unconventional combat tools." Rationale: organize the list by how you attack (matches the Action menu), and the freed name reads correctly for nets/bolas/blowguns.
4. **Ordinance rejected** for the thrown category: implies munitions/explosives/ammo, conflicting with the no-ammo lock and overlapping Firearms.
5. **Shields as a weapon track.** Shield attacks (knockback) are locked on [[Tactical Combat]]; a proficiency track is required to scale them and host parry passives.
6. **Firearms split 1H/2H.** Expresses the offhand-gun (sword + pistol) build under Dual Wield, a purposeful archetype in a no-class system.
7. **Instruments repurposed** to the singer's implement: songs live in the Singing Support school; Instruments governs/enhances Singing payloads.
8. **No Exotic category.** Catch-alls invite purposeless additions; future weapon types earn their own category or subtype.
9. **No slayer/Anatomy skills here.** The slayer cluster (beasts only) lives in Technique.
10. **No elemental augments here.** Elemental augmentation clusters live on [[Magic Skills]].

---

## 5. Handoff to Other Pages

- **[[Equipment & Loadout]]:** renormalize weapon damage coefficients for the 0.7/0.3 model; finalize ranges/weights/arcs; relocate and finalize the provisional V1 weapon-debuff mapping (Fists = Stagger; Daggers = Unsteady; 1H Swords = Unsteady; 2H Swords = Enfeeble; Axes/2H Axes = Sunder; Blunt/2H Blunt = Stun; 1H Katana = Shaken; 2H Katana = Enfeeble; Whips = Hamstring; exceptions: Spears, Bows, Crossbows, Firearms, implements-as-foci, Shields; Implements category = subtype-dependent).
- **[[Skill Recommendation System]] (when built):** star = primary (0.7) stat 6+; documentation-disclosure rule for the 0.7/0.3 splits.