[[Home]] > [[Tactical Combat]] > Stealth & Detection

# Stealth & Detection

Rules for the Stealth state: entering and breaking it, Detection as its hard counter, and from-stealth attack synergies. Cross-references: [[Debuffs]] (statuses that block Stealth), [[Tactical Combat]] (turn structure and components), [[Skills]] (Stealth, Detection, and Ambush as Technique skills).

---

## 1. The Stealth State (Locked)

- **Stealth is a concealment state,** entered via the Stealth Active Skill (unlocked by the Stealth Technique skill). It is a state, not a debuff; debuff rules apply to it only where cross-referenced.
- **Visibility:** player-controlled stealthed units render translucent to their controller, with a state icon. Enemy stealthed units are **fully invisible** to the opposing team.
- **Duration:** Stealth lasts until the beginning of the stealthed unit's next turn, or until broken earlier. The unit may enter Stealth again on any later turn if it can pay the cost and no blocking status is present.
- **Stealthed units are not immune to damage.** Single-target enemy payloads cannot select an invisible unit, but area payloads can include its tile — a correctly placed AOE that deals damage breaks Stealth.
- **Physical presence remains:** a stealthed unit still occupies its tile, blocks movement, and is blocked by movement-denying zones (Rampart Aura).

---

## 2. Entering & Breaking Stealth (Locked)

- **Entry:** the Stealth Active Skill, using the Active Skill component. Charge and Mana costs (tune). Blocked by Expose, Oil, Knockdown, Charm, Sleep, Petrify, Berserk, and Marked (per [[Debuffs]] Section 2).
- **Canonical turn sequence:** Active Skill (enter Stealth) → Move (does not break) → Action (breaks Stealth on resolution, gaining Ambush benefits if learned).
- **Does NOT break Stealth:** the Move component; being targeted by an attack that misses; being included in an area effect that deals no damage.
- **Breaks Stealth:**
  - Taking any damage (weapon hit, spell, DoT tick, area effect).
  - Dealing any damage, including counterattacks.
  - Resolving any Action component (attack, use item, cast spell). Breaking occurs **on resolution,** so the resolving action still benefits from being performed from Stealth.
  - Resolving any Active Skill component other than the Stealth entry itself.
  - Entering the Detection radius (with line of sight) of an enemy possessing the Detection skill.

---

## 3. Detection (Locked)

- **Detection is a Technique skill.** It grants a Stealth detection radius; the radius value is printed per skill level (tune).
- **Effect:** a stealthed unit inside the detection radius and line of sight of an enemy with Detection has its Stealth **broken immediately.** Detection does not merely enable targeting; it ends the state.
- **Detection is the intended hard counter to Stealth,** including from-stealth bonuses: a detected ambusher loses Stealth before their attack resolves, so Ambush cannot trigger.
- **Inspection fairness:** the Detection skill, its level, and its printed radius are visible in the unit details UI for any unit, player or enemy, per inspection parity. Detection radii are not drawn on the battlefield by default.
- **Detector state (Current Direction):** Detection functions regardless of the detecting unit's own state, including its own Stealth.
- **Line of sight (Current Direction):** Detection requires line of sight in addition to radius.

---

## 4. From-Stealth Bonuses: Ambush (Current Direction)

- **Ambush is a Technique skill** with prerequisite Stealth (level 2 proposed).
- **Effect:** an attack that breaks Stealth through its resolution counts as a **back attack regardless of facing,** reusing the existing facing math with no new numbers.
- If Stealth was broken earlier in the turn (by damage, Detection, or another component), the attack gains nothing.

---

## 5. Interactions (Current Direction unless noted)

- **Rampart Aura:** applies to stealthed units normally (physical presence).
- **Zone of Control and Overwatch:** do not trigger against undetected stealthed units — a unit cannot react to what it cannot perceive. If the reacting unit's Detection covers the stealthed unit, Stealth breaks first and normal triggering resumes. (Pending confirmation.)
- **Allies:** friendly units see, target, buff, and heal allied stealthed units normally.
- **Downed:** downing a stealthed unit breaks Stealth (damage) before the downed state applies.
- **Stop edge case:** if a stealthed unit's next turn never begins (Stop), Stealth would persist indefinitely. A CT-tick failsafe cap is proposed (tune). (Open.)

---

## 6. UI Requirements (Locked unless noted)

- Player-controlled stealthed units: translucent model plus state icon.
- Enemy stealthed units: fully invisible to the opposing team.
- **Reveal feedback:** when enemy Stealth breaks, a brief reveal effect plays so the player understands the sudden appearance. This explains a state change; it does not solve tactical puzzles, so it does not violate the no-handholding rule.
- Detection radii are not drawn by default. Detection skill, level, and printed radius appear in the unit details UI.
- Stealth duration needs no dedicated countdown UI: "until the beginning of your next turn" is readable from the dynamic turn order list.

---

## 7. Open Questions

- Confirm the Zone of Control / Overwatch ruling in Section 5.
- Stop failsafe cap for Stealth duration (tune value).
- Stealth Active Skill resource costs (Charge + Mana, tune).
- Ambush name and prerequisite level (Stealth level 2 proposed).
- Confirm Detection line-of-sight requirement.
- Confirm a stealthed unit may counterattack (the counter resolves, then Stealth breaks from dealing damage).