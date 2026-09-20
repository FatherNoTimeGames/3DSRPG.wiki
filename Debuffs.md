[[Home]] > [[Tactical Combat]] > Debuffs

# Debuffs

Reference page for negative status effects: how they apply, resist, persist, stack, and are removed, plus the v1 roster that weapon identities on [[Weapon Skills]] reference. This is not the exhaustive list; the roster grows as content is designed on [[Skill List]] category pages. Positive statuses (buffs) share the duration, stacking, and removal rules defined here; a dedicated buffs reference will be added when content requires it.

---

## 1. Application Paths

- **On-hit riders (weapons and weapon-like payloads):** the debuff applies when the attack hits, with a base chance defined per weapon type or skill, increased by the relevant weapon skill level, and reduced by the target's Resolve. No separate attack roll.
- **Standalone debuff payloads (spells, techniques):** a separate hit chance scaling off WIS, resisted by the target's Resolve, per the [[Skills]] universal effect rules. A miss applies nothing; there is no partial application.
- **Amendment pending confirmation:** the [[Skills]] universal rule "Debuff application is a hit chance, scales off WIS, resisted by Resolve" is scoped to **standalone debuff payloads only.** On-hit riders do not scale off WIS — an axe specialist should not need Wisdom to sunder armor. Weapon riders scale off their weapon skill level instead.

---

## 2. Resistance (Locked)

- **Resolve is the sole stat that reduces debuff application chance,** on both application paths.
- Resolve does not shorten durations (durations are static) and does not grant immunity at any threshold (Current Direction: no immunity breakpoints; application chance may be reduced but not to zero by Resolve alone).

---

## 3. Duration & Timing in the Charge-Time System (Current Direction)

- Durations are static per payload (Locked) and are measured in **target activations** (e.g., "lasts 2 of the target's activations"), not global rounds, so charge-time asymmetry between fast and slow units does not distort debuff value.
- Damage-over-time ticks resolve at the **end of each of the target's activations** (tune-level).
- **Stun** replaces the target's next ready activation entirely: the activation is skipped and charge resumes afterward.
- **Suppression** adds a fixed charge cost to the target's next turn: the target still acts, but later.

---

## 4. Stacking & Refresh (Current Direction)

- **Damage-over-time (Bleed, and later Poison/Burn):** stacks add potency up to a per-source cap (tune). Reapplying refreshes duration to the longest remaining.
- **Stat and behavior debuffs (Sunder, Off-balance, Stagger, Hamstring, Suppression):** do not stack from the same source; reapplication refreshes duration. Across different sources, only the strongest instance of the same debuff applies. Different debuffs coexist freely (a unit can be Bleeding, Sundered, and Staggered at once).

---

## 5. Removal (Locked)

- **Debuff removal is guaranteed:** any Cleanse-family effect removes its stated debuffs with no roll and no chance of failure.
- Expiry and guaranteed removal are the only ways debuffs end, except as noted in Open Questions (downed interaction).
- **Family distinction:** Cleanse removes debuffs; Dispel removes buffs (per [[Skills]] Payload Effect Types).

---

## 6. V1 Debuff Roster (Reference for Weapon Identities)

| Debuff | Family | Effect | V1 Sources | Stacks |
|---|---|---|---|---|
| **Bleed** | Damage-over-time | HP loss at end of each activation | Daggers, 2H Swords, 1H Katana, 2H Katana | Yes (cap tune) |
| **Stun** | Action economy | Skips next ready activation | Cudgels, Hammers, staff melee | No |
| **Suppression** | Action economy | +fixed charge cost to next turn | Sidearms, Longarms | No (refresh) |
| **Sunder** | Defense down | Reduced physical armor | Axes, Halberds | No (strongest) |
| **Off-balance** | Defense down | Reduced dodge | 1H Swords, Shield bash | No (strongest) |
| **Stagger** | Offense down | Reduced accuracy on attacks | Fists | No (refresh) |
| **Hamstring** | Movement down | Reduced movement range | Whips | No (strongest) |

Every weapon type that is not an explicit no-debuff exception (Spears, Bows, Crossbows, implements) carries at least one v1 debuff, satisfying the weapon-identity lock.

---

## 7. Planned (Not V1)

Each enters only with content that needs it and a purpose statement:
- **Poison, Burn** (damage-over-time; consumables, Dark/Fire magic).
- **Slow** (reduced charge fill rate; Time-type effects).
- **Expose** (reduced magic mitigation; magic synergy).
- **Enfeeble** (reduced damage output).
- **Root** (cannot move; stronger control tier than Hamstring).
- **Fear, Charm, Silence** (UnitControl and Dark/Light magic territories).

---

## 8. Open Questions

- Confirm the WIS-scoping amendment in Section 1.
- Confirm duration unit = target activations.
- Confirm DoT tick timing (end of activation).
- **Downed interaction:** do debuffs persist, pause, or expire on a downed unit? (Proposed: persist, but DoT does not tick while downed; the death roll is unaffected.)
- Stack caps per DoT source.
- Whether any payload may grant debuff immunity (e.g., a ward skill) despite the no-immunity-breakpoints direction.