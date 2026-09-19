# Design Principles

This page is the project's decision-making foundation. When systems conflict, when scope is unclear, when a new idea needs a yes-or-no, return here. If a proposal contradicts these principles, it must justify why it should be an exception.

---

## 1. Design Philosophy

The foundational commitments that define what this game is and what it refuses to be.

- **Deep tactics, accessible story.** The mechanical system is niche and deep. The narrative is human, grounded, and understandable. Neither should be sacrificed for the other, but they serve different masters: depth serves the player's tactical expression; clarity serves the player's emotional engagement.
- **The commander fantasy.** The player is a general and manager of specialists, not a chosen one. They lead, build, adapt, and make hard calls. They are not destiny's instrument.
- **Dark, human, morally ambiguous.** The tone is grounded in human conflict, political tension, and difficult choices. There are no angels, no demons, no cosmic good-vs-evil. There are people, factions, interests, and consequences.
- **Mechanical depth as player expression.** Every system exists to give the player more meaningful choices, not to simulate complexity for its own sake. If a mechanic doesn't open a new tactical or strategic option, it doesn't belong.
- **Reactive structure, authored cohesion.** The story is not procedurally generated. It is an authored event web that reacts to player behavior. The player's choices matter, but the world is coherent and handcrafted.

---

## 2. Player Experience Priorities

What the player should feel, moment to moment and mission to mission.

- **Build freedom.** The player should be able to experiment with unit builds without fear of irreversible mistakes. Specialization should emerge from use, not from a class selection menu. Hybrid builds should be viable. Late-game builds should not collapse into a single optimal template.
- **Tactical readability.** The player should understand why they won or lost. Positioning, counterplay, and terrain should be legible. Enemy intent should be learnable. The game should never feel like it's hiding the ball.
- **Meaningful consequences.** Choices in and out of battle should ripple. Sparing a leader, executing a prisoner, retreating from a fight, recruiting from a faction—these should be tracked and should matter. But consequences should be traceable, not invisible.
- **Army stewardship, not survival scraping.** The player is nurturing a small army of specialists. The emotional core is investment in those units, not anxiety about resource depletion. Management should feel like tending a garden, not rationing water in a desert.

---

## 3. Systems Design Principles

Rules that govern how mechanical systems should behave.

- **Counterplay over stat checks.** No enemy should be a wall of numbers. Every enemy type should have a readable weakness or vulnerability that the player can exploit through positioning, skill choice, or build. High armor is countered by magic or armor-breaking. Magic is countered by disruption, speed, or anti-magic. Ranged pressure is countered by mobility and cover.
- **No hidden gotchas.** Exact formulas may be internal, but the player should never be punished by information they had no way to access. Tooltips, documentation, and the recommendation system should make the system learnable. Experimentation should be rewarded, not punished.
- **Depth without bloat.** The system should support deep experimentation, but late-game should not feel like every unit is the same. Specialization should remain distinct. If every build converges on the same five skills, the system has failed.
- **Skills improve through use.** The player's actions in battle should shape their units' growth. This is the core of the One Vision-inspired philosophy: doing a thing makes you better at that thing, and the player chooses what to do.
- **Recommendation guides, never gates.** The skill recommendation system should help new players find effective builds, but it should never prevent the player from choosing a different path. Recommendations are suggestions, not requirements.
- **Enemies use the same rules.** Enemies should be built from the same stat, skill, and equipment systems available to the player. No enemy should have a mechanic the player can't access or understand. Asymmetry comes from composition and doctrine, not from secret rules.

---

## 4. Narrative Design Principles

Rules that govern how story, reactivity, and player behavior interact.

- **Event web, not branching tree.** The narrative is a web of tagged, conditioned nodes. Events can be mutually exclusive, time-sensitive, cumulative, or gated by behavior. The structure should feel like a living political landscape, not a choose-your-own-adventure flowchart.
- **Battlefield behavior is narrative input.** How the player fights—who they spare, who they execute, how many of each faction they recruit or kill, whether they retreat—should feed into the event web. This is not a morality meter. It is a record of behavior that factions and characters react to.
- **No killable civilians as a morality lever.** Battles should not include civilians the player can choose to kill. Civilian casualties and destruction should result from event choices, not from tactical gameplay. This avoids cheap shock and keeps the tactical layer focused on combat.
- **Consequences should be visible.** The player should be able to trace the effects of their choices. A cause-and-effect summary at chapter breaks is a goal. Hidden consequences that the player never learns about are worse than no consequences.
- **Political drama, not melodrama.** The story should be driven by factions, interests, alliances, betrayals, and pragmatic decisions. Personal melodrama is acceptable as seasoning, but the engine of the plot should be political and strategic. If the writing feels like it requires a soap opera to function, the structure is wrong.
- **The protagonist has a voice.** The player character is not a silent puppet. They have written dialogue, a demeanor, and a worldview shaped by creation and by events. Their voice evolves, but they are never a blank slate.

---

## 5. Scope Guardrails

Things this game deliberately does not do. These are not "not yet decided." They are decided: these are out.

- **No survival/scarcity mechanics.** The game is not Darkest Dungeon. There is no stress meter, no starvation, no resource depletion as a core loop. Army management is about building and specializing, not about keeping people alive through deprivation.
- **No ammunition management.** Ranged weapons do not track ammo as a resource. This is a tactical game, not a logistics sim.
- **No sanity or morale management.** Units do not have a sanity meter. They do not break psychologically as a persistent system. Fear and routing may exist as battlefield effects, but not as a resource to manage between battles.
- **No time pressure as a core strategic driver.** The player should not be forced into decisions by a ticking clock at the strategic layer. Time-sensitive events may exist in the narrative, but the core loop is not about racing a timer.
- **No angels or demons.** The world may have magic, creatures, and supernatural elements, but it should not default to cosmic good-vs-evil archetypes. The conflicts are human.
- **No young chosen-one savior.** The protagonist is not a teenager discovering their destiny. They are an adult with experience, a history, and a worldview.
- **No voice acting as a core requirement.** The protagonist has written dialogue. Full voice acting is not a design dependency.

---

## 6. Engineering & Modding Direction

How the codebase should be structured. This section serves two audiences: future contributors, and you, the designer. A modding-friendly architecture is also a solo-dev-friendly architecture. If you can tweak a skill's behavior by editing a data file instead of rewriting a script, that's good for modders *and* good for your own iteration speed.

### Core Principle: Data Over Code

Game content should live in data, not in scripts. Logic should be generic and reusable; content should be declarative and editable.

- **Skills, items, weapons, and armor** should be defined as Godot Resources (`.tres` files) or structured data. A new skill should be creatable by filling out a form, not by writing GDScript.
- **Stats, growth rates, and scaling formulas** should be data-driven. Balancing numbers should live in tables or config files, not scattered across scripts.
- **Events, dialogue, and narrative nodes** should be defined in a structured data format. A new event node—its conditions, text, and outcomes—should be addable without editing the core event engine.
- **Enemy compositions and doctrine templates** should be data-defined. A new enemy army should be buildable by selecting units, skills, and behavior priorities from existing data.

### Architecture Principles

- **Composition over inheritance.** Units, skills, and behaviors should be assembled from modular components, not locked into deep class hierarchies. A unit is not "a subclass of Soldier"; a unit is a collection of stats, skills, equipment, and behavior flags. This makes it easier to mix and match, and easier to extend.
- **Signal-based communication.** Systems should talk to each other through Godot's signal system, not through direct references. The combat system emits a signal when a unit is killed; the narrative system listens for that signal and updates tags. This decouples systems and lets new hooks be added without modifying core scripts.
- **Clear separation of concerns.** The UI should not contain game logic. The game logic should not contain narrative content. The narrative engine should not hardcode specific events. Each layer should do one job and expose clean interfaces.
- **Autoload managers for global state, but keep them thin.** Singleton managers (for the event system, the army state, the save/load system) should coordinate between systems, not contain all the logic. The heavy lifting should live in the data and in modular components.

### Modding Accessibility

- **Document the data schema.** Every data-driven system should have clear documentation: what fields are available, what types they expect, what values are valid. The format should not need to be reverse-engineered.
- **Provide example content.** The base game should include a variety of skills, events, and enemy compositions that serve as templates. Learning by example is the most effective onboarding.
- **Avoid hardcoded assumptions.** The engine should not assume a fixed number of factions, a fixed number of skills, a fixed grid size, or a fixed turn structure. Where possible, these should be configurable.
- **Design for override and extension.** The architecture should support loading additional content that can extend or override base-game data. This is a long-term goal, but it needs to be designed for early, not bolted on later.

### What This Means for the Design Workflow

This architecture is not just for external modders. It is for the day-to-day process of designing systems:

- When prototyping a new skill, it should be possible to define it in a data file and test it without rewriting core logic.
- When rebalancing stats, it should be possible to edit a table, not hunt through scripts.
- When adding a narrative event, it should be possible to define its conditions, text, and outcomes in a structured format.
- When iterating on enemy compositions, it should be possible to swap units and skills in a template file.

The goal is to make the codebase a tool that can be played, not a wall that has to be climbed.

---

## 7. Art & Presentation Principles

How visuals serve gameplay and tone.

- **Readability over fidelity.** The PS1-era low-poly aesthetic is a deliberate choice, not a limitation. But low-poly does not mean unclear. Unit silhouettes, terrain heights, threat ranges, and status effects must be instantly readable. If the player can't tell who's in danger, the art has failed the design.
- **A more modern, readable Koudelka.** The visual reference is Koudelka's graphical style—gritty, atmospheric, grounded—but with improved readability, cleaner UI, and better spatial clarity. The reference is texture and mood, not setting or theme.
- **Knightly but not strictly medieval.** The world may include firearms, magic, and non-medieval technology. The aesthetic should feel like a world that has history, weight, and human craft, not a generic fantasy catalog.
- **Art informs design, design informs art.** Systems should be designed with visual clarity in mind. Art should be created with mechanical legibility in mind. If a skill's effect can't be communicated visually, the skill may need to be redesigned. If a mechanic requires a visual effect that breaks the aesthetic, the mechanic may need to be rethought. This is a two-way conversation, not a handoff.