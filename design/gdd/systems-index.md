# Systems Index: Most Wanted: Montreal

> **Status**: Draft
> **Created**: 2026-08-23
> **Last Updated**: 2026-08-23
> **Source Concept**: design/gdd/game-concept.md

---

## Overview

Most Wanted: Montreal's mechanical scope is built around a story-first crime saga (Core Fantasy: "You're the up-and-comer whose choices write Montreal's criminal history") layered with two deliberately optional depth systems: a Schedule 1-grade production economy (Pillar 6, Depth Is Optional) and Payday-style one-off heists (Pillar 5, Every Job Sets Up the Next). The MVP tests a systems-first hypothesis — drive → produce → delegate → heist → **spend** — before any narrative content is written, per the Producer's explicit recommendation that the narrative go/no-go belongs at Vertical Slice, not MVP. Pillar 4 ("The Crew Is the Story") ships a minimal crew stub at MVP itself (named slots + a non-purchasable loyalty scalar) rather than waiting for Vertical Slice, so the tension between purchasable power and non-purchasable loyalty is present in the loop being tuned from day one. Corruption (bribing law enforcement) is implemented as a feature within Police & Heat System and Production/Economy Simulation rather than a standalone system. Political Influence remains a Full Vision-tier idea whose pillar-level justification is still an open question — see High-Risk Systems.

---

## Systems Enumeration

| # | System Name | Category | Priority | Status | Design Doc | Depends On |
|---|-------------|----------|----------|--------|------------|------------|
| 1 | Input System | Core | MVP | Designed (pending review) | design/gdd/input-system.md | — |
| 2 | Persistence Protocol (inferred, renamed from Save/Load) | Core | MVP | Not Started | — | — |
| 3 | District/Level Streaming (inferred) | Core | MVP | Not Started | — | — |
| 4 | Game Clock/Calendar System (inferred) | Core | MVP | Not Started | — | — |
| 5 | Gameplay Message Bus (inferred) | Core | MVP | Not Started | — | — |
| 6 | Music/SFX Manager (inferred) | Audio | MVP | Not Started | — | — |
| 7 | Player Controller (explicit) | Core | MVP | Not Started | — | Input System |
| 8 | World State Store (explicit — Pillar 1, split from World State & Consequence System) | Core | MVP | Not Started | — | Persistence Protocol |
| 9 | Ambient NPC LOD System (explicit, MVP-scoped population) | Gameplay | MVP | Not Started | — | District/Level Streaming, Persistence Protocol, Game Clock/Calendar |
| 10 | Camera System (inferred) | Core | MVP | Not Started | — | Player Controller |
| 11 | Vehicle Controller (explicit) | Gameplay | MVP | Not Started | — | Player Controller, Camera System |
| 12 | Combat & Confrontation System (explicit, full sandbox) | Gameplay | MVP | Not Started | — | Player Controller, World State Store |
| 13 | Production/Economy Simulation (explicit — Pillar 6; absorbs corruption bribery costs as an economy sink) | Economy | MVP | Not Started | — | World State Store, Game Clock/Calendar |
| 14 | Inventory & Loadout System (new — CD-SYSTEMS gap: no system owned "spend") | Economy | MVP | Not Started | — | Production/Economy Simulation, World State Store |
| 15 | Crew Relationship System (explicit — Pillar 4; minimal stub at MVP — named crew slots + non-purchasable loyalty scalar modulating delegation payout/heist crew availability; full relationship arcs and dialogue-driven loyalty changes arrive at Vertical Slice) | Gameplay | MVP | Not Started | — | World State Store |
| 16 | AI Delegation Manager (explicit — Pillar 6) | Economy | MVP | Not Started | — | Production/Economy Simulation (event-only), Crew Relationship System (stub) |
| 17 | Environment State System (merged Seasonal + Faction Territory Visual, minimal scope at MVP) | World | MVP | Not Started | — | District/Level Streaming, Game Clock/Calendar |
| 18 | Police & Heat System (inferred, minimal scope at MVP; absorbs corruption/bribery mechanics — players can influence response thresholds) | Gameplay | MVP | Not Started | — | Ambient NPC LOD System, Combat & Confrontation System, World State Store, Production/Economy Simulation (event-only) |
| 19 | Heist Framework (explicit — Pillar 5) | Gameplay | MVP | Not Started | — | Combat & Confrontation System, Ambient NPC LOD System, Police & Heat System (event-only), World State Store |
| 20 | Side Job System (explicit, MVP requirement) | Gameplay | MVP | Not Started | — | Heist Framework |
| 21 | HUD (inferred) | UI | MVP | Not Started | — | Gameplay Message Bus |
| 22 | Economy Management UI (inferred) | UI | MVP | Not Started | — | Production/Economy Simulation, AI Delegation Manager |
| 23 | Heist Planning/Prep UI (inferred; now includes loadout selection) | UI | MVP | Not Started | — | Heist Framework, Inventory & Loadout System |
| 24 | Settings/Options Menu (inferred, minimal scope at MVP) | Meta | MVP | Not Started | — | Input System |
| 25 | Dialogue & Language Mode System (explicit — Pillar 3) | Audio | Vertical Slice | Not Started | — | Persistence Protocol |
| 26 | Ambient Traffic System (inferred, full MassTraffic implementation) | Gameplay | Vertical Slice | Not Started | — | Ambient NPC LOD System, District/Level Streaming, Game Clock/Calendar (shared vehicle data asset with Vehicle Controller) |
| 27 | Consequence Rules Engine (split from World State & Consequence System) | Gameplay | Vertical Slice | Not Started | — | World State Store |
| 28 | Mission/Quest System (inferred; also owns the Pillar 2 spectacle-quota tracked counter — no more than 1-2 absurd beats per act, none repeatable, none in the final act) | Narrative | Vertical Slice | Not Started | — | Consequence Rules Engine, Heist Framework (event-only), Crew Relationship System (full), Dialogue & Language Mode System |
| 29 | Crew/Relationship UI (inferred; full relationship management screen — MVP's minimal crew-slot display lives inside Heist Planning/Prep UI instead) | UI | Vertical Slice | Not Started | — | Crew Relationship System (full) |
| 30 | Confrontation/Dialogue Choice UI (inferred) | UI | Vertical Slice | Not Started | — | Combat & Confrontation System, Dialogue & Language Mode System, World State Store |
| 31 | Accessibility Options (inferred, full scope) | Meta | Vertical Slice | Not Started | — | Settings/Options Menu, Input System, Dialogue & Language Mode System |
| 32 | Fast Travel / Map / POI Tracking (inferred) | UI | Alpha | Not Started | — | District/Level Streaming, World State Store |
| 33 | Political Influence System (new — user addition; pillar-level justification not yet established, see High-Risk Systems) | Gameplay | Full Vision | Not Started | — | Consequence Rules Engine, Crew Relationship System, Environment State System |
| 34 | Crew Arc/Character Content (inferred) | Narrative | Full Vision | Not Started | — | Crew Relationship System, Mission/Quest System, Dialogue & Language Mode System |

---

## Categories

| Category | Description | Typical Systems |
|----------|-------------|-----------------|
| **Core** | Foundation systems everything depends on | Input, persistence, world state, player controller, level streaming, clock, message bus |
| **Gameplay** | The systems that make the game fun | Combat, heists, side jobs, ambient AI, traffic, police/heat (incl. corruption), crew relationships, political influence |
| **Economy** | Resource creation and consumption | Production simulation (incl. bribery sink), AI delegation manager, inventory & loadout |
| **World** | Open-world environmental systems | Environment state (seasons + faction territory) |
| **UI** | Player-facing information displays | HUD, economy UI, heist prep UI (incl. loadout), confrontation UI, crew UI, map |
| **Audio** | Sound and music systems | Music/SFX manager, dialogue & language mode |
| **Narrative** | Story and dialogue delivery | Mission/quest system, crew arc content |
| **Meta** | Systems outside the core game loop | Settings, accessibility |

---

## Priority Tiers

| Tier | Definition | Target Milestone | Design Urgency |
|------|------------|------------------|----------------|
| **MVP** | Required to prove the core systems loop (drive → produce → delegate → heist → spend) is fun, with zero story content but including a minimal crew stub for Pillar 4 | First playable prototype | Design FIRST |
| **Vertical Slice** | Adds the narrative/reactive layer and full crew relationship depth — the actual narrative go/no-go decision point | Vertical slice / demo | Design SECOND |
| **Alpha** | All remaining gameplay systems in rough form | Alpha milestone | Design THIRD |
| **Full Vision** | Political Influence (pending pillar justification) and story-content-complete features | Beta / Release | Design as needed |

---

## Dependency Map

### Foundation Layer (no dependencies)

1. Input System
2. Persistence Protocol — generic serialization interface; systems register and hand it opaque payloads, never the reverse
3. District/Level Streaming
4. Game Clock/Calendar System — authoritative time source for economy decay, heat decay, NPC schedules, and seasons
5. Gameplay Message Bus — event/view-model layer UI reads from instead of holding direct gameplay references
6. Music/SFX Manager

### Core Layer (depends on Foundation)

1. Player Controller — depends on: Input System
2. World State Store — depends on: Persistence Protocol
3. Ambient NPC LOD System — depends on: District/Level Streaming, Persistence Protocol (population seed + persistent-NPC overrides only, never live Mass entity state), Game Clock/Calendar
4. Dialogue & Language Mode System — depends on: Persistence Protocol

### Feature Layer (depends on Core)

1. Camera System — depends on: Player Controller
2. Vehicle Controller — depends on: Player Controller, Camera System
3. Ambient Traffic System — depends on: Ambient NPC LOD System, District/Level Streaming, Game Clock/Calendar (shared vehicle data asset with Vehicle Controller, not a runtime dependency on it)
4. Combat & Confrontation System — depends on: Player Controller, World State Store
5. Crew Relationship System — depends on: World State Store (ships as a minimal stub at MVP, matures to full scope at Vertical Slice)
6. Production/Economy Simulation — depends on: World State Store, Game Clock/Calendar
7. Inventory & Loadout System — depends on: Production/Economy Simulation, World State Store
8. Consequence Rules Engine — depends on: World State Store
9. Environment State System — depends on: District/Level Streaming, Consequence Rules Engine, Game Clock/Calendar

### Feature+ Layer (depends on multiple Feature systems)

1. Police & Heat System — depends on: Ambient NPC LOD System, Ambient Traffic System (event-only at full scope), Combat & Confrontation System, World State Store, Production/Economy Simulation (event-only — corruption/bribery sink)
2. Heist Framework — depends on: Combat & Confrontation System, Ambient NPC LOD System, Police & Heat System (event-only), World State Store, Consequence Rules Engine
3. AI Delegation Manager — depends on: Production/Economy Simulation (event-only), Crew Relationship System (stub)
4. Political Influence System — depends on: Consequence Rules Engine, Crew Relationship System, Environment State System

### Presentation Layer — split into Content and UI

**Content:**
1. Side Job System — depends on: Heist Framework
2. Mission/Quest System — depends on: Consequence Rules Engine, Heist Framework (event-only), Crew Relationship System, Dialogue & Language Mode System
3. Fast Travel / Map / POI Tracking — depends on: District/Level Streaming, World State Store

**UI:**
1. HUD — depends on: Gameplay Message Bus (not direct gameplay-system references)
2. Economy Management UI — depends on: Production/Economy Simulation, AI Delegation Manager
3. Heist Planning/Prep UI — depends on: Heist Framework, Inventory & Loadout System
4. Confrontation/Dialogue Choice UI — depends on: Combat & Confrontation System, Dialogue & Language Mode System, World State Store
5. Crew/Relationship UI — depends on: Crew Relationship System (full scope)

### Polish Layer (depends on everything)

1. Crew Arc/Character Content — depends on: Crew Relationship System, Mission/Quest System, Dialogue & Language Mode System
2. Settings/Options Menu — depends on: Input System (minimal scope at MVP; language-mode toggle arrives with Dialogue & Language Mode System at Vertical Slice)
3. Accessibility Options — depends on: Settings/Options Menu, Input System, Dialogue & Language Mode System

---

## Recommended Design Order

| Order | System | Priority | Layer | Agent(s) | Est. Effort |
|-------|--------|----------|-------|----------|-------------|
| 1 | Input System | MVP | Foundation | game-designer | S |
| 2 | Persistence Protocol | MVP | Foundation | game-designer | S (time-boxed) |
| 3 | District/Level Streaming | MVP | Foundation | game-designer | M |
| 4 | Game Clock/Calendar System | MVP | Foundation | game-designer | S |
| 5 | Gameplay Message Bus | MVP | Foundation | game-designer | S |
| 6 | Music/SFX Manager | MVP | Foundation | game-designer | S (time-boxed) |
| 7 | Player Controller | MVP | Core | game-designer | M |
| 8 | World State Store | MVP | Core | game-designer | M |
| 9 | Ambient NPC LOD System | MVP | Core | game-designer | L (2-week UE5 spike required first) |
| 10 | Camera System | MVP | Feature | game-designer | S |
| 11 | Vehicle Controller | MVP | Feature | game-designer | L (4-8wk feel iteration) |
| 12 | Combat & Confrontation System | MVP | Feature | game-designer | L (full sandbox) |
| 13 | Production/Economy Simulation | MVP | Feature | game-designer | M |
| 14 | Inventory & Loadout System | MVP | Feature | game-designer | M |
| 15 | Crew Relationship System | MVP | Feature | game-designer | S (stub scope only) |
| 16 | Environment State System | MVP | Feature | game-designer | M (minimal scope) |
| 17 | Police & Heat System | MVP | Feature+ | game-designer | M (minimal scope, incl. corruption hooks) |
| 18 | Heist Framework | MVP | Feature+ | game-designer | L (built reusable) |
| 19 | AI Delegation Manager | MVP | Feature+ | game-designer | S |
| 20 | Side Job System | MVP | Content | game-designer | M (both jobs stress-test the framework) |
| 21 | HUD | MVP | UI | game-designer | M |
| 22 | Economy Management UI | MVP | UI | game-designer | M |
| 23 | Heist Planning/Prep UI | MVP | UI | game-designer | M |
| 24 | Settings/Options Menu | MVP | Polish | game-designer | S (time-boxed, minimal scope) |
| 25 | Dialogue & Language Mode System | Vertical Slice | Core | game-designer | M |
| 26 | Ambient Traffic System | Vertical Slice | Feature | game-designer | L (MassTraffic deserves its own spike) |
| 27 | Consequence Rules Engine | Vertical Slice | Feature | game-designer | M |
| 28 | Mission/Quest System | Vertical Slice | Content | game-designer | L |
| 29 | Crew/Relationship UI | Vertical Slice | UI | game-designer | S |
| 30 | Confrontation/Dialogue Choice UI | Vertical Slice | UI | game-designer | M |
| 31 | Accessibility Options | Vertical Slice | Polish | game-designer | M |
| 32 | Fast Travel / Map / POI Tracking | Alpha | Content | game-designer | M |
| 33 | Political Influence System | Full Vision | Feature+ | game-designer | L |
| 34 | Crew Arc/Character Content | Full Vision | Polish | game-designer | L |

*(Note: Crew Relationship System's full-scope maturation happens again at Vertical Slice — same system, expanded scope, not a separate design-order entry, matching the pattern used for Environment State System and Police & Heat System.)*

---

## Circular Dependencies

None found (verified independently by technical-director review, TD-SYSTEM-BOUNDARY gate).

**Enforced one-way (event-only) relationships** — flagged as latent cycles if implemented as hard bidirectional references. These systems read downstream directly but must communicate upstream only via the Gameplay Message Bus / an event system, never a direct code dependency:
- Heist Framework ↔ Police & Heat System
- Combat & Confrontation System ↔ Police & Heat System
- Ambient Traffic System ↔ Police & Heat System
- Mission/Quest System ↔ World State Store
- AI Delegation Manager ↔ Production/Economy Simulation
- Police & Heat System ↔ Production/Economy Simulation (corruption/bribery sink)

---

## High-Risk Systems

| System | Risk Type | Risk Description | Mitigation |
|--------|-----------|-----------------|------------|
| Ambient NPC LOD System | Technical | Mass Entity's scheduling architecture changed substantially in UE 5.8; the prior-work performance numbers predate this and assume 100k-scale population, not our MVP's small district | Dedicated 2-week UE5 spike before content commitment (already planned); see `docs/engine-reference/unreal/modules/mass-entity.md` |
| Ambient Traffic System | Technical | MassTraffic is CitySample-derived, not production-supported per Epic; deserves its own spike gate | Deferred to Vertical Slice; MVP uses scripted/spline placeholder traffic instead |
| Heist Framework | Design/Scope | Must genuinely generalize across all unique heists and both MVP side jobs, or the one-off-content cost risk returns | Both MVP side jobs are authored in the same objective graph as a generality stress test |
| World State Store / Consequence Rules Engine | Technical | Originally one God Object bundling four concerns; the split resolved the immediate boundary problem but is unproven until implemented | Validate the split during MVP's World State Store build, before Consequence Rules Engine work begins at Vertical Slice |
| Vehicle Controller | Design | "Grounded feel" is iteration-heavy (4-8 weeks of tuning per producer review), not a fixed implementation task — a classic solo-dev schedule sink | Time-boxed as an L-effort system; budget iteration passes explicitly, not just initial implementation |
| Political Influence System | Design/Scope | Added late in concept development; the creative-director's CD-SYSTEMS review found no pillar that currently demands it, and it duplicates Consequence Rules Engine's job | Full Vision tier only; resolve pillar-level justification via `/architecture-decision` (or reclassify as a series sequel hook) before its GDD is authored |

---

## Progress Tracker

| Metric | Count |
|--------|-------|
| Total systems identified | 34 |
| Design docs started | 1 |
| Design docs reviewed | 0 |
| Design docs approved | 0 |
| MVP systems designed | 1/24 |
| Vertical Slice systems designed | 0/7 |

---

## Next Steps

- [x] Review and approve this systems enumeration
- [x] Technical boundary review (technical-director, TD-SYSTEM-BOUNDARY: CONCERNS → all fixes applied)
- [x] Scope review (producer, PR-SCOPE: OPTIMISTIC → adjustments applied — Ambient Traffic and Confrontation/Dialogue Choice UI moved to Vertical Slice, Police & Heat added to MVP at minimal scope)
- [x] Vision review (creative-director, CD-SYSTEMS: CONCERNS → resolved — Inventory & Loadout System added at MVP, Crew Relationship System stub promoted to MVP, Corruption folded into Police & Heat + Economy, Political Influence's open pillar question flagged in High-Risk Systems)
- [ ] Design MVP-tier systems first, starting with Input System (use `/design-system [system-name]` or `/map-systems next`)
- [ ] Run `/design-review` on each completed GDD
- [ ] Run `/gate-check systems-design` when all MVP GDDs are complete
- [ ] Validate the highest-risk systems (Ambient NPC LOD, Vehicle Controller feel, Heist Framework generality) with `/vertical-slice` before committing to Production
