[[Home]] > [[Unit Build & Specialization]] > [[Skills]] > [[Skill List]] > Weapon Skills

# Weapon Skills

Weapon skills are proficiency tracks. Each is an Unlock + Modify skill: leveling it improves attacks made with that weapon type (damage, accuracy, critical chance) and eventually unlocks Weapon Arts. Proficiency is gained by attacking with the weapon. This page defines the tracks, their scaling affinities, and the category structure. Per-item statistics — range, weight, arc, debuff identity, base chances — are finalized on [[Equipment & Loadout]], because they are properties of weapons, not of skill tracks. Weapon Arts use the **Stamina** resource (dumping the bar; base cost to activate + overflow = bonus damage). Specific arts and their gating will be detailed when content is designed.

---

## 1. Page-Level Rules (Locked unless noted)

- **Weapon skill level cap:** 5.
- **Scaling model (Locked): all weapons are dual-stat, weighted 0.7 primary / 0.3 secondary.** Attack scaling = 0.7×primary + 0.3×secondary. Measured band: primary specialist ~84% of the either/or ceiling, balanced hybrid 100%, off-primary ~61%. Ladder: primary specialist > hybrid > off-primary. Because the weighted sum never reaches the old either/or max for lopsided builds, weapon damage coefficients are renormalized during balancing (see [[Equipment & Loadout]]).
- **Recommendation stars (Locked):** a weapon is starred when its **primary (0.7)** stat is 6+ at recruitment. The secondary (0.3) stat never triggers a star.
- **Hybrid discovery (Locked):** the 0.7/0.3 splits are published in the game's documentation so advanced players can plan hybrid builds, but the in-game recommendation UI does not advertise secondary-stat hybrids, letting new players discover them naturally. Consistent with [[Interface & Readability]] transparency and no-handholding rules. Carry the star rule and disclosure rule to [[Skill Recommendation System]] when that page is built.
- **Proficiency:** gained by attacking with the weapon; improves damage, accuracy, and critical chance (tune-level).
- **Weapon Arts:** use the Stamina resource. Arts are shared across all subtypes of a weapon type. Specific arts and their gating will be detailed when content is designed.
- **Subtypes:** share the base type's arts, but may diverge in range, weight, arc, debuff, and other effects (designed on [[Equipment & Loadout]]).
- **Weapon debuff rules live on [[Equipment & Loadout]]:** debuff identities per weapon and subtype, base application chances, fixed durations, shared-debuff parity, and the no-base-DoT rule.
- **Knockback:** exclusive to specific skills and shield attacks. No weapon type knocks back innately except Shields.
- **Piercing line attacks:** belong to Spears and polearm subtypes.
- **Cross-category unlocks:** Mighty Strike (any level 2 melee weapon skill), Precision Shot (any level 2 ranged weapon skill).
- **No Exotic category:** future weapon types earn their own category or subtype when they have a purpose.

*All primary/secondary stat pairs in the entries below are proposed defaults for editing; the 0.7/0.3 dual-stat model itself is locked.*

---

## 2. Melee Weapons

**Fists**
- **Identity:** Unarmed combat and fist weapons (claws, gauntlets). The universal fallback and a viable build axis.
- **Included:** unarmed strikes, claws, gauntlets, cestus.
- **Scaling:** DEX 0.7 / STR 0.3 [?]
- **Range / Weight:** 1; none unarmed, very light for fist weapons *(provisional)*
- **Special:** unarmed attacks carry the lowest charge cost in the game.

**Daggers**
- **Identity:** Light, fast, backstab synergy; the offhand staple.
- **Included:** daggers, knives, stilettos.
- **Scaling:** DEX 0.7 / AGI 0.3
- **Range / Weight:** 1; very light *(provisional)*

**1H Swords**
- **Identity:** The duelist's one-hander; parry and riposte arts.
- **Included:** arming swords, shortswords, rapiers.
- **Scaling:** DEX 0.7 / STR 0.3 [?]
- **Range / Weight:** 1; light-medium *(provisional)*

**2H Swords**
- **Identity:** Heavy cleaving cuts; wide-arc arts.
- **Included:** longswords, greatswords, zweihanders.
- **Scaling:** STR 0.7 / DEX 0.3 [?]
- **Range / Weight:** 1; heavy *(provisional)*

**Axes**
- **Identity:** Armor-crushing chops.
- **Included:** hand axes, battle axes, greataxes.
- **Scaling:** STR 0.7 / VIT 0.3 [?]
- **Range / Weight:** 1; medium-heavy *(provisional)*

**Blunt (1H)**
- **Identity:** The stunner; shield-compatible blunt.
- **Included:** maces, clubs, warhammers, flails.
- **Scaling:** STR 0.7 / VIT 0.3 [?]
- **Range / Weight:** 1; light-medium *(provisional)*

**2H Blunt**
- **Identity:** Siege blunt; the heaviest melee impact in the game.
- **Included:** mauls, great hammers.
- **Scaling:** STR 0.7 / VIT 0.3 [?]
- **Range / Weight:** 1; very heavy *(provisional)*

**1H Katana**
- **Identity:** Precision cutting; critical-focused.
- **Included:** wakizashi, uchigatana.
- **Scaling:** DEX 0.7 / AGI 0.3
- **Range / Weight:** 1; light-medium *(provisional)*

**2H Katana**
- **Identity:** Committed cutting power; counter-stance arts.
- **Included:** katana, nodachi, odachi.
- **Scaling:** DEX 0.7 / STR 0.3 [?]
- **Range / Weight:** 1; heavy *(provisional)*

**Spears**
- **Identity:** Reach and piercing lines.
- **Included:** spears, pikes, tridents, halberds, glaives.
- **Scaling:** STR 0.7 / DEX 0.3 [?]
- **Range / Weight:** 1-2; medium *(provisional)*
- **Special:** piercing line attacks; exempt from the 1-step melee elevation limit.

**Whips**
- **Identity:** Reaching control; battlefield manipulation.
- **Included:** whips, chains.
- **Scaling:** DEX 0.7 / AGI 0.3
- **Range / Weight:** 1-2; light *(provisional)*
- **Special:** exempt from the 1-step melee elevation limit.

---

## 3. Ranged Weapons

*Arc rules (provisional; finalize on Equipment):* **High Arc** weapons can target tiles over low cover or intervening units (lobbed trajectory). **Flat Arc** weapons require strict line of sight and are blocked by low cover or intervening units.

**Bows**
- **Identity:** Mobile skirmish ranged; the longest-reaching high arc.
- **Included:** shortbows, longbows.
- **Scaling:** DEX 0.7 / AGI 0.3
- **Range / Arc / Weight:** 4-5, minimum 2 *(tune)*; High Arc; light-medium *(provisional)*
- **Special:** lowest charge cost among ranged weapons; move-and-shoot friendly.

**Crossbows**
- **Identity:** The static heavy hitter; highest base damage, shortest range.
- **Included:** hand crossbows, crossbows, arbalests.
- **Scaling:** DEX 0.7 / STR 0.3 [?]
- **Range / Arc / Weight:** 2-3, minimum 2 *(tune)*; Flat Arc; medium-heavy *(provisional)*
- **Special:** high charge cost (slow reload).

**1H Firearms**
- **Identity:** The offhand gun; gunblade and sword-and-pistol builds.
- **Included:** pistols.
- **Scaling:** DEX 0.7 / AGI 0.3 [?]
- **Range / Arc / Weight:** 2-3, minimum 2 *(tune)*; Flat Arc; light *(provisional)*
- **Special:** innate armor penetration. Occupies one hand, enabling Dual Wield combinations.

**2H Firearms**
- **Identity:** Long-range armor answer.
- **Included:** muskets, rifles.
- **Scaling:** DEX 0.7 / STR 0.3
- **Range / Arc / Weight:** 4-5, minimum 2 *(tune)*; Flat Arc; heavy *(provisional)*
- **Special:** innate armor penetration (identical to 1H Firearms).

**Thrown Weapons** *(name pending confirmation)*
- **Identity:** The short-mid ranged catch-all: reusable thrown weapons and hand-propelled projectiles.
- **Included:** throwing knives, shuriken, bolas, nets, boomerangs, blowguns, slings.
- **Scaling:** DEX 0.7 / STR 0.3 [?]
- **Range / Arc / Weight:** 1-3 *(tune)*; arc varies by subtype; light-medium *(provisional)*
- **Special:** an umbrella of many subtypes, each with its own debuff and other effects (designed on [[Equipment & Loadout]]). **No ammo management.**

---

## 4. Implements

**Staffs**
- **Identity:** The monk's implement; the canonical hybrid weapon.
- **Included:** quarterstaffs, staves, monk's staves.
- **Scaling:** WIS 0.7 / DEX 0.3
- **Special:** leveling increases spell potency and accuracy. Staffs can make melee attacks treated as blunt-type.

**Wands**
- **Identity:** The focused offensive implement; fast, precise spell channeling.
- **Included:** wands, rods, scepters.
- **Scaling:** INT 0.7 / WIS 0.3
- **Special:** leveling increases spell potency and accuracy. Occupies one hand.

**Spellbooks**
- **Identity:** The support and control implement; offhand-compatible.
- **Included:** grimoires, tomes.
- **Scaling:** WIS 0.7 / INT 0.3
- **Special:** leveling increases spell potency and accuracy. Occupies one hand.

**Instruments**
- **Identity:** The singer's implement.
- **Included:** lutes, harps, drums, flutes.
- **Scaling:** CHA 0.7 / WIS 0.3 [?]
- **Special:** governs and enhances Singing-school payloads; weak as a melee weapon.

**Shields**
- **Identity:** The defensive weapon; bash and deny.
- **Included:** bucklers, kite shields, tower shields.
- **Scaling:** STR 0.7 / VIT 0.3
- **Range / Weight:** 1; light-medium, offhand *(provisional)*
- **Special:** shield attacks are one of only two innate knockback sources. Shield skill passives grant parry/evasion bonuses, including vs. ranged attacks.

---

## 5. Deviations From TOOV (Purpose Statements)

- **Shields added.** Shield attacks (knockback) are locked on [[Tactical Combat]]; a shield proficiency track is required to scale them and to host parry passives.
- **Fusils split into 1H and 2H Firearms.** TOOV's single firearms entry cannot express the offhand-gun build (sword + pistol under Dual Wield), a purposeful archetype in a no-class system.
- **Thrown Weapons category added.** A catch-all for reusable thrown and hand-propelled weapons (bolas, nets, blowguns, etc.), with subtype-level debuffs and effects.
- **Implements differentiated by weighted scaling.** Wands (INT-primary), Spellbooks (WIS-primary), and Staffs (WIS/DEX) are distinct identities under the weighted model.
- **Instruments repurposed.** TOOV treats Instruments as a combat weapon; we move songs to the Singing Support school and make Instruments the singer's implement.
- **Exotic removed.** A catch-all category invited purposeless additions; future weapon types now earn their own category or subtype.
- **No Anatomy/slayer skills here.** Slayer cluster (beasts only) lives in Technique per locked decisions.
- **No elemental Augments here.** Elemental augmentation clusters live on [[Magic Skills]].

---

## 6. Open Questions & Handoff

- **Thrown Weapons name:** confirm, or propose an alternative.
- **Flagged stat pairs [?]** for your edit: Fists, 1H Swords, 2H Swords, Axes, Blunt, 2H Blunt, 2H Katana, Spears, Crossbows, 1H Firearms, Thrown Weapons, Instruments.
- **Handoff to [[Equipment & Loadout]]:** renormalize weapon damage coefficients for the 0.7/0.3 weighted model; finalize ranges/weights/arcs; relocate and finalize the provisional V1 weapon-debuff mapping (Fists = Stagger; Daggers = Unsteady; 1H Swords = Unsteady; 2H Swords = Enfeeble; Axes = Sunder; Blunt = Stun; 2H Blunt = Stun; 1H Katana = Shaken; 2H Katana = Enfeeble; Whips = Hamstring; exceptions: Spears, Bows, Crossbows, Firearms, implements, Shields; Thrown = subtype-dependent).
- **Carry to [[Skill Recommendation System]] when built:** star = primary (0.7) stat 6+; documentation-disclosure rule for the 0.7/0.3 splits.