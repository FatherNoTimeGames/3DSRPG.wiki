[[Home]] > [[Tactical Combat]] > Debuffs

# Debuffs

Master reference list and rules for negative status effects. This page is the reference used while building weapon identities on [[Weapon Skills]] and all other content. The list is not exhaustive; it grows as content is designed on [[Skill List]] category pages. Positive statuses (buffs) share the duration, stacking, and removal rules defined here; a dedicated buffs reference will be added when content requires it.

---

## 1. Terminology (Locked)

- **Turn:** a unit's full charge-time turn, comprising up to three **Components**: Move, Action, Active Skill.
- **Component:** one of the three things a unit may do on its turn.
- **RT (Charge Time tick):** the base unit of time in the charge-time system. Charge meters fill at X charge per RT tick. Turn frequency is determined by how many RT ticks it takes for a unit's meter to reach the activation threshold.
- **Debuff durations are measured in RT ticks.**
- The term "activation" is retired and must not be used in wiki text or tooltips.

---

## 2. Master Debuff List

All debuff effects are **fixed and percentage-based** so they remain relevant across the whole level curve (Locked; may be revisited on balancing passes). Source skill level increases **application chance only,** never effect potency.

| Debuff | Family | Effect (fixed, %-based) |
|---|---|---|
| **Stun** | Action economy | For its duration, each attempted Action or Active Skill component has a chance to be skipped and lost. Move is never affected. |
| **Sunder** | Defense down | Reduced physical armor |
| **Off-balance** | Defense down | Reduced dodge |
| **Stagger** | Offense down | Reduced accuracy for the duration |
| **Hamstring** | Movement down | Reduced movement range |
| **Shaken** | Sustain down | Reduced healing received |
| **Enfeeble** | Offense down | Reduced damage dealt |
| **Bleed** | Damage-over-time | % max HP loss per tick (every N RT ticks). Secondary: reduced damage dealt by ≤5% while active. |
| **Poison** | Damage-over-time | % max HP loss per tick (every N RT ticks). Secondary: reduced physical armor by ≤5% while active. |
| **Burn** | Damage-over-time | % max HP loss per tick (every N RT ticks). Secondary: reduced dodge by ≤5% while active. |
| **Suppression** | Action economy | +fixed charge cost to next turn |
| **Slow** | Action economy | Reduced charge fill rate |
| **Expose** | Defense down | Reduced magic mitigation |
| **Root** | Movement down | Cannot move |
| **Fear** | Behavior | Demoralized package: −10% to accuracy, damage dealt, physical armor, dodge, magic mitigation, and healing received. Target is unrecruitable for the duration. |
| **Charm** | Behavior | Compelled to attack allies or aid enemies. Target is unrecruitable for the duration. **Removed by any damage.** |
| **Silence** | Behavior | Prevents the target from using Magic payloads. Target can still be recruited. |
| **Sleep** | Behavior | Target skips turns entirely. **Removed by any damage.** |

**Availability:** V1 — Stun, Sunder, Off-balance, Stagger, Hamstring, Shaken, Enfeeble, Bleed. Planned — Poison, Burn, Slow, Expose, Root, Fear, Charm, Silence, Sleep. Suppression is Planned and reserved for very special skills and arts only.

---

## 3. Application Paths (Locked)

- **On-hit riders (weapons and weapon-like payloads):** when the attack hits, the debuff applies with a chance equal to a **flat base (≈20%, tune) + weapon skill level bonus + a small WIS bonus, reduced by the target's Resolve.** No separate attack roll.
- **Standalone debuff payloads (spells, techniques):** a separate hit chance scaling off WIS, resisted by the target's Resolve, per the [[Skills]] universal effect rules. A miss applies nothing; no partial application.
- **Amendment (scoped):** the [[Skills]] universal rule "Debuff application is a hit chance, scales off WIS, resisted by Resolve" governs **standalone debuff payloads only.** On-hit riders use the flat-base formula above, in which WIS contributes a small bonus rather than the primary scaling.

---

## 4. Resistance (Locked)

- **Resolve is the sole stat that reduces debuff application chance,** on both paths.
- Resolve does not shorten durations (durations are static in RT ticks) and does not grant immunity at any threshold.
- **One-shot ward exception (Current Direction):** a ward buff payload may grant immunity to a **single** debuff application, consumed on that instance (used and lost whether or not the debuff would have stuck). Medium-high cost, skill-level gated to mid-game. This is the only immunity in the system.

---

## 5. Duration & Timing (Current Direction)

- Durations are static per payload (Locked), measured in **RT ticks.**
- **Damage-over-time ticks resolve at fixed RT tick intervals** (tune per DoT; TOOV poison = 50 RT ticks; we will likely use higher frequency, e.g., every 20 RT ticks, for DoTs to feel impactful). A DoT does **not** tick on application.
- **Stun (Locked ruling):** for its duration (in RT ticks), each time the affected unit attempts an **Action component or an Active Skill component,** there is a fixed chance (tune) that the component is skipped and lost. **Move components are never affected.** The roll happens per attempted component, independently.
- **Suppression (planned):** adds a fixed charge cost to the target's next turn; the target still acts, but later.

---

## 6. Stacking & Refresh (Locked)

- **DoT does not stack.** A target is either Bleeding (or Poisoned/Burned) or not. Reapplication **refreshes duration only.** Multiple different DoTs can coexist freely (a unit can be Bleeding, Poisoned, and Burned at once).
- **Same-debuff reapplication from any source refreshes duration.** Instances never stack and never overlap. Because every debuff has a set effect, there is no "stronger instance" to compare.
- **Different debuffs coexist freely** (a unit can be Bleeding, Sundered, and Staggered at once).
- **One set effect per debuff,** scoped precisely: stat debuffs carry a single % number; DoTs carry their % tick plus exactly one small fixed secondary (≤5%); behavior debuffs may carry a small fixed package (Fear at 10% each) or a control effect plus the unrecruitable tag (Charm). Source skill level never increases potency, only application chance.

---

## 7. Removal & Expiry (Locked)

- **Debuff removal is guaranteed:** any Cleanse-family effect removes its stated debuffs with no roll and no chance of failure.
- **All debuffs expire/cancel when the unit becomes Downed.** A revived unit returns clean.
- **Charm and Sleep are removed by any damage** (DoT ticks, weapon hits, spell damage, etc.).
- Expiry, guaranteed removal, Downed, and damage-removal (for Charm/Sleep) are the only ways debuffs end (plus ward consumption preventing application entirely).
- **Family distinction:** Cleanse removes debuffs; Dispel removes buffs (per [[Skills]] Payload Effect Types).

---

## 8. Open Questions

- **DoT tick frequency:** confirm a higher frequency than TOOV's 50 RT ticks (e.g., every 20 RT ticks) for our DoTs to feel impactful, or stick with 50.
- **Stun skip chance per component:** confirm the fixed % (tune) applied to each Action/Active Skill attempt.