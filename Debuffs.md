[[Home]] > [[Tactical Combat]] > Debuffs

# Debuffs

Master reference list and rules for negative status effects. This page is the reference used while building weapon identities on [[Weapon Skills]] and all other content. The list is not exhaustive; it grows as content is designed on [[Skill List]] category pages. Positive statuses (buffs) share the duration, stacking, and removal rules defined here; a dedicated buffs reference will be added when content requires it.

---

## 1. Terminology (Locked)

- **Turn:** a unit's full charge-time turn, comprising up to three **Components**: Move, Action, Active Skill.
- **Component:** one of the three things a unit may do on its turn.
- Durations are measured in **target turns.** The term "activation" is retired and must not be used in wiki text or tooltips.

---

## 2. Master Debuff List

All debuff effects are **single-effect and percentage-based** so they remain relevant across the whole level curve (Locked; may be revisited on balancing passes). Source skill level increases **application chance only,** never effect potency.

| Debuff | Family | Effect (one effect, %-based) | Availability |
|---|---|---|---|
| **Stun** | Action economy | Skips the Action component of the target's next turn. Move unaffected. | V1 |
| **Sunder** | Defense down | Reduced physical armor | V1 |
| **Off-balance** | Defense down | Reduced dodge | V1 |
| **Stagger** | Offense down | Reduced accuracy on the target's next attack | V1 |
| **Shaken** | Offense down | Reduced accuracy for the duration | V1 |
| **Hamstring** | Movement down | Reduced movement range | V1 |
| **Grievous** | Sustain down | Reduced healing received | V1 |
| **Enfeeble** | Offense down | Reduced damage dealt | V1 |
| **Bleed** | Damage-over-time | % max HP loss per tick | V1 |
| **Poison** | Damage-over-time | % max HP loss per tick | Planned |
| **Burn** | Damage-over-time | % max HP loss per tick | Planned |
| **Suppression** | Action economy | +fixed charge cost to next turn | Planned (Reserved for very special skills/arts) |
| **Slow** | Action economy | Reduced charge fill rate | Planned |
| **Expose** | Defense down | Reduced magic mitigation | Planned |
| **Root** | Movement down | Cannot move | Planned |
| **Fear** | Behavior | UnitControl: forced to flee or unable to approach the source | Planned |
| **Charm** | Behavior | UnitControl: compelled to attack allies or aid enemies | Planned |
| **Silence** | Behavior | Prevents the target from using Magic payloads | Planned |

---

## 3. Application Paths

- **On-hit riders (weapons and weapon-like payloads):** when the attack hits, the debuff applies with a chance equal to a **flat base (≈20%, tune) + weapon skill level bonus + a small WIS bonus, reduced by the target's Resolve.** No separate attack roll.
- **Standalone debuff payloads (spells, techniques):** a separate hit chance scaling off WIS, resisted by the target's Resolve, per the [[Skills]] universal effect rules. A miss applies nothing; no partial application.
- **Amendment (scoped):** the [[Skills]] universal rule "Debuff application is a hit chance, scales off WIS, resisted by Resolve" governs **standalone debuff payloads only.** On-hit riders use the flat-base formula above, in which WIS contributes a small bonus rather than the primary scaling.

---

## 4. Resistance (Locked)

- **Resolve is the sole stat that reduces debuff application chance,** on both paths.
- Resolve does not shorten durations (durations are static) and does not grant immunity at any threshold.
- **One-shot ward exception (Current Direction):** a ward buff payload may grant immunity to a **single** debuff application, consumed on that instance (used and lost whether or not the debuff would have stuck). Medium-high cost, skill-level gated to mid-game. This is the only immunity in the system.

---

## 5. Duration & Timing (Current Direction)

- Durations are static per payload (Locked), measured in **target turns.**
- **Damage-over-time ticks and turn-duration changes resolve at the beginning of the affected unit's turn.** A DoT does **not** tick on the turn it is applied.
- **Stun:** applied Stun skips the Action component of the target's next turn; the turn itself still occurs (Move unaffected; Active Skill pending ruling). Stun carries a duration field like all debuffs; its functional duration is the turn whose Action it consumes (pending ruling, see Open Questions).
- **Suppression (planned):** adds a fixed charge cost to the target's next turn; the target still acts, but later.

---

## 6. Stacking & Refresh (Locked unless noted)

- **DoT does not stack.** A target is either Bleeding (or Poisoned/Burned) or not. Reapplication **refreshes duration** only. This deliberately departs from TO-style stacking and avoids rewarding single-job DoT applicators.
- **Stat and behavior debuffs do not stack from the same source;** reapplication refreshes duration. Across different sources, only the strongest instance of the same debuff applies.
- **Different debuffs coexist freely** (a unit can be Bleeding, Sundered, and Staggered at once).
- **One effect per debuff, %-based,** so effects stay meaningful across the level curve. Source skill level never increases potency, only application chance.

---

## 7. Removal & Expiry (Locked)

- **Debuff removal is guaranteed:** any Cleanse-family effect removes its stated debuffs with no roll and no chance of failure.
- **All debuffs expire/cancel when the unit becomes Downed.** A revived unit returns clean.
- Expiry, guaranteed removal, and Downed are the only ways debuffs end (plus ward consumption preventing application entirely).
- **Family distinction:** Cleanse removes debuffs; Dispel removes buffs (per [[Skills]] Payload Effect Types).

---

## 8. Open Questions

- **Stun ruling:** is applied Stun a one-shot skip of the next turn's Action component (my reading of your edit), or a duration during which each turn has a chance to skip the Action? I have drafted the one-shot reading.
- **Stun and Active Skills:** confirm the stunned unit may still use Move and Active Skill components (only Action is skipped).
- **Rider formula wording:** confirm the on-hit rider formula (flat ~20% base + weapon skill level + small WIS bonus − Resolve).