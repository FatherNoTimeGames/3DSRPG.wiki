[[Home]] > [[Tactical Combat]] > Debuffs

# Debuffs

Master reference list and rules for negative status effects. This page is the reference used while building weapon identities on [[Weapon Skills]] and all other content. The list is not exhaustive; it grows as content is designed on [[Skill List]] category pages. Positive statuses (buffs) share the duration, stacking, and removal rules defined here; a dedicated buffs reference will be added when content requires it.

---

## 1. Terminology (Locked)

- **Turn:** a unit's full charge-time turn, comprising up to three **Components**: Move, Action, Active Skill.
- **Component:** one of the three things a unit may do on its turn.
- **CT (Charge Time tick):** the base unit of time in the charge-time system. 1 CT tick passes; every unit's charge gauge receives +1 CT.
- **Global turn:** 50 CT ticks. Strictly a pacing descriptor for design and narrative (e.g., "Turn 1", "Turn 2"). It is not a mechanical measurement, must never trigger mechanics, and must never be displayed in the UI.
- **Debuff durations are measured in CT ticks.**
- The term "activation" is retired and must not be used in wiki text or tooltips.

---

## 2. Master Debuff List

All debuff effects are **fixed and percentage-based** so they remain relevant across the whole level curve (Locked; may be revisited on balancing passes). Source skill level increases **application chance only,** never effect potency.

### V1 (Reference for Weapon Identities)

| Debuff | Family | Effect (fixed, %-based) |
|---|---|---|
| **Stun** | Action economy | For its duration, each attempted Action or Active Skill component has a chance to be skipped and lost. Move is never affected. |
| **Sunder** | Defense down | Reduced physical armor |
| **Off-balance** | Defense down | Reduced dodge |
| **Stagger** | Offense down | Reduced accuracy for the duration |
| **Hamstring** | Movement down | Reduced movement range |
| **Shaken** | Sustain down | Reduced healing received |
| **Enfeeble** | Offense down | Reduced damage dealt |
| **Bleed** | Damage-over-time | % max HP loss per tick (every 50 CT ticks). Secondary: reduced damage dealt by ≤5% while active. |

### Planned

| Debuff | Family | Effect (fixed, %-based) |
|---|---|---|
| **Poison** | Damage-over-time | % max HP loss per tick (every 50 CT ticks). Secondary: reduced physical armor by ≤5% while active. |
| **Burn** | Damage-over-time | % max HP loss per tick (every 50 CT ticks). Secondary: reduced dodge by ≤5% while active. |
| **Oil** | Synergy | The next Fire damage received also applies Burn. |
| **Slow** | Action economy | Reduced charge fill rate |
| **Stop** | Action economy | Charge gauge frozen: no CT accumulates for the duration |
| **Suppression** | Action economy | +fixed charge cost to next turn. Reserved for very special skills and arts only. |
| **Shackle** | Action economy | Cannot use Action or Active Skill components; Move unaffected. Deterministic counterpart to Stun; rare and skill-gated. |
| **Expose** | Defense down | Reduced magic mitigation |
| **Averse (Element)** | Defense down | Increased damage taken from the named element |
| **Root** | Movement down | Cannot move; can still act |
| **Hamstring** | Movement down | Reduced movement range |
| **Leaden** | Movement down | Movement across elevation differences costs double |
| **Knockdown** | Movement down | Package: reduced dodge vs melee, increased dodge vs ranged; standing requires a Move component |
| **Withered** | Pool down | Reduced Max HP (current HP clamped) |
| **Addled** | Pool down | Reduced Max Mana |
| **Pain Aura** | Retaliation | Melee attackers receive a % of the damage they deal |
| **Marked** | Amplification | Increased damage taken from all sources |
| **Fear** | Behavior | Demoralized package: −10% to accuracy, damage dealt, physical armor, dodge, magic mitigation, and healing received. Target is unrecruitable for the duration. |
| **Charm** | Behavior | Compelled to attack allies or aid enemies. Target is unrecruitable for the duration. **Removed by any damage.** |
| **Confuse** | Behavior | Offensive Actions target randomly among units in range, including allies |
| **Berserk** | Behavior | Must use the Action component to basic-attack the nearest unit; cannot use Active Skills or Magic payloads |
| **Taunted** | Behavior | Must target the taunting unit with offensive Actions |
| **Silence** | Behavior | Prevents Magic payloads and recruitment abilities (Recruit, social recruitment). Target can still be recruited. |
| **Sleep** | Behavior | Skips turns entirely; cannot dodge. **Removed by any damage.** |
| **Petrify** | Behavior | Cannot move, act, or dodge; damage taken reduced by a %. A protective time-out: removes a unit from the fight but makes it hard to finish. |
| **Disarmed** | Equipment | Cannot make weapon attacks (punch only) for the duration |
| **Deafened** | Behavior | Immune to Singing and Command school payloads, friendly and hostile alike |

### Considered (Pending Ruling)

- **Spoilheal / Diminish** (reduced healing output): Shaken already counters healing from the receiving side; this is the caster-side angle. Risk of status bloat.
- **Paranoia / Panic** (forced retreat): position-changing control. Deferred pending a position-change policy (see Open Questions).

---

## 3. Application Paths (Locked)

- **On-hit riders (weapons and weapon-like payloads):** when the attack hits, the debuff applies with a chance equal to a **flat base (≈20%, tune) + weapon skill level bonus + a small WIS bonus, reduced by the target's Resolve.** No separate attack roll.
- **Standalone debuff payloads (spells, techniques):** a separate hit chance scaling off WIS, resisted by the target's Resolve, per the [[Skills]] universal effect rules. A miss applies nothing; no partial application.
- **Amendment (scoped):** the [[Skills]] universal rule "Debuff application is a hit chance, scales off WIS, resisted by Resolve" governs **standalone debuff payloads only.** On-hit riders use the flat-base formula above, in which WIS contributes a small bonus rather than the primary scaling.
- **Combo payloads:** a single payload may apply multiple distinct debuffs (e.g., a thrown net applies Root + Off-balance; a curse payload applies Withered + Addled). Each debuff then follows all rules independently.

---

## 4. Resistance (Locked)

- **Resolve is the sole stat that reduces debuff application chance,** on both paths.
- Resolve does not shorten durations (durations are static in CT ticks) and does not grant immunity at any threshold.
- **One-shot ward exception (Current Direction):** a ward buff payload may grant immunity to a **single** debuff application, consumed on that instance (used and lost whether or not the debuff would have stuck). Medium-high cost, skill-level gated to mid-game. This is the only immunity in the system. (Validated by TO's Negate/Nullify one-shot barriers.)

---

## 5. Duration & Timing (Current Direction)

- Durations are static per payload (Locked), measured in **CT ticks.**
- **Damage-over-time ticks resolve at fixed CT tick intervals** (baseline 50 CT ticks for all V1 DoTs, matching TOOV poison). A DoT does **not** tick on application.
- **Stun (Locked ruling):** for its duration (in CT ticks), each time the affected unit attempts an **Action component or an Active Skill component,** there is a fixed chance (tune) that the component is skipped and lost. **Move components are never affected.** The roll happens per attempted component, independently.
- **Stop:** the charge gauge accumulates no CT for the duration; the unit simply does not come up for turns.
- **Suppression (planned):** adds a fixed charge cost to the target's next turn; the target still acts, but later.

---

## 6. Stacking & Refresh (Locked)

- **DoT does not stack.** A target is either Bleeding (or Poisoned/Burned) or not. Reapplication **refreshes duration only.** Multiple different DoTs can coexist freely (a unit can be Bleeding, Poisoned, and Burned at once).
- **Same-debuff reapplication from any source refreshes duration.** Instances never stack and never overlap. Because every debuff has a set effect, there is no "stronger instance" to compare.
- **Different debuffs coexist freely** (a unit can be Bleeding, Sundered, and Staggered at once).
- **One set effect per debuff,** scoped precisely: stat debuffs carry a single % number; DoTs carry their % tick plus exactly one small fixed secondary (≤5%); behavior debuffs may carry a small fixed package (Fear at 10% each, Knockdown's dodge split) or a control effect plus the unrecruitable tag (Charm). Source skill level never increases potency, only application chance.

---

## 7. Removal & Expiry (Locked)

- **Debuff removal is guaranteed:** any Cleanse-family effect removes its stated debuffs with no roll and no chance of failure.
- **All debuffs expire/cancel when the unit becomes Downed.** A revived unit returns clean.
- **Charm and Sleep are removed by any damage** (DoT ticks, weapon hits, spell damage, etc.).
- Expiry, guaranteed removal, Downed, and damage-removal (for Charm/Sleep) are the only ways debuffs end (plus ward consumption preventing application entirely).
- **Family distinction:** Cleanse removes debuffs; Dispel removes buffs (per [[Skills]] Payload Effect Types).

---

## 8. Source Mapping & Redundancy Log

Every status reviewed from Tactics Ogre / TOOV, FFT, Battle Brothers, D&D, and Pathfinder is accounted for here: implemented, mapped into an existing debuff, or rejected with a reason.

**Implemented (new, this pass):** Stop, Petrify, Withered, Addled, Averse (Element), Leaden, Pain Aura, Marked, Taunted, Confuse, Berserk, Oil, Knockdown, Disarmed, Deafened, Shackle.

**Mapped (redundant with an existing debuff):**
- TO Breached → Sunder. TO Enfeebled → Expose. TO Weakened / Spoilspell / FFT damage-down → Enfeeble (we do not split physical/magic offense reduction).
- TO Falsestrike / Falseflight / Spellslip → Stagger (we do not split accuracy by attack type).
- TO Misstep / TO Stagger (dodge) → Off-balance (we do not split dodge by attack type).
- TO Hobbled → Hamstring. TO Bound / FFT Immobilize / Don't Move / entangle/net roots → Root. TO Slowed / FFT Slow / fatigue & exhaustion → Slow.
- TO Asleep → Sleep (refined: cannot dodge). TO Charmed → Charm. TO Frightened → Fear. TO Silenced → Silence (refined: blocks recruitment abilities). TO Stunned → Stun (refined: Move immune). TO Stopped → Stop.
- FFT Oil → Oil. BB Taunt → Taunted. FFT/TO/D&D confuse & berserk → Confuse / Berserk. D&D/FFT disarm & steal-weapon → Disarmed. D&D prone → Knockdown.

**Rejected (with reason):**
- TO Envenomed: a stronger Poison violates the single-strength rule.
- TO Cursed: redundant combination; expressed as a combo payload (Withered + Addled).
- TO Spendthrift: economy-drain status with no current design need.
- TO Soaked-equivalents: redundant with Averse (Element).
- FFT Frog / Pumpkin / Crystal transformations: tonal mismatch with the dark human narrative; transformation states deferred to the death page and Dark magic (Zombie likewise).
- TO Deceased / Incapacitated / Stilled / Near Death: not debuffs; they live on [[Death, Injury & Consequence]].

**Buff-side observations (recorded for the future buffs page):** TO Negate/Nullify validate the one-shot ward; "-Bringer" coatings (Poison-Bringer, Stun-Bringer) are the buff-side of on-hit riders (coated weapons); Battering Ram (ignore Rampart Aura) is the siege counter to Rampart Aura; Sanctified (undead repel) and Touched (elemental infusion) are candidates; Quicken is the buff mirror of Slow.

---

## 9. Open Questions

- **Approve the expanded Planned roster** (Section 2), including the new entries and refinements to Sleep, Root, and Silence.
- **Shackle:** include the deterministic lockdown as a rare, skill-gated status, or reject as redundant with Stun?
- **Deafened:** include the anti-Singing/Command status, or reject as too niche?
- **Spoilheal / Diminish:** include healing-output reduction, or reject because Shaken already counters healing?
- **Position-change policy:** allow rare forced-retreat statuses (Paranoia/Panic), or ban position-changing control entirely (your earlier Fear ruling leaned against randomness in positioning; a deterministic retreat is different)?
- **Knockdown package:** confirm the dodge-split + stand-cost package is acceptable under the one-effect scoping.
- **Disarmed retrieval:** weapon returns automatically at expiry (simple, recommended), or lies on the ground requiring a component to retrieve (complex)?
- **Stun skip chance per component:** confirm the fixed % (tune) applied to each Action/Active Skill attempt.