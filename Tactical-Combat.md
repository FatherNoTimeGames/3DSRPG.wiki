[[Home]] > Tactical Combat

# Tactical Combat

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

