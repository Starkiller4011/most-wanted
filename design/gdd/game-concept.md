# Game Concept: Most Wanted: Montreal

*Created: 2026-08-23*
*Status: Draft*

---

## Elevator Pitch

> It's a story-driven open-world crime game where you build a criminal reputation in Montreal — earning crew loyalty, running an optional deep operation, and pulling off world-changing heists — to become the name whispered across the city's underworld.
>
> First entry in the "Most Wanted" series.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | Open-world action-crime / narrative-driven crime saga, with management-sim and heist-mission subgenres |
| **Platform** | PC (Steam / Epic) |
| **Target Audience** | Story & Discovery-driven open-world crime fans; secondary appeal to Strategy/Completion-driven economy fans and Challenge-driven heist fans (see Target Player Profile) |
| **Player Count** | Single-player |
| **Session Length** | 30-120 minutes (session-level loop; see Core Loop) |
| **Monetization** | Premium (assumed — not yet formally decided) |
| **Estimated Scope** | Large (30-42 months, solo, multi-year full vision) |
| **Comparable Titles** | GTA V, Schedule 1, Payday 2 (structural mashup); RDR2, Mafia, Sleeping Dogs (narrative comps) |

---

## Core Fantasy

"You're the up-and-comer whose choices write Montreal's criminal history."

The player rises from a single foothold to a name that shapes the city's underworld — not through raw power accumulation, but through relationships built (or burned), an optional operation grown as deep as they want it, and a handful of world-changing heists that permanently reshape who controls what. The emotional promise is authorship: this is *your* version of Montreal's criminal history, and it doesn't reset.

---

## Unique Hook

Like GTA V's character-driven crime saga, AND ALSO Montreal's underworld runs on a Schedule 1-deep production/economy system that's entirely optional — an AI manager can run it for you at 25% of self-managed payout, narratively framed as the AI managers being visibly less capable than the player — with Payday-style heists functioning as pivotal, one-off story set-pieces that permanently reshape the city's factions, alongside a separate repeatable side-job layer for players who want to grind without touching story state.

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics (What the player FEELS)

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Narrative** (drama, story arc) | 1 | Branching story driven by persistent faction/relationship state flags; crew relationships as emotional throughline |
| **Challenge** (obstacle course, mastery) | 2 | Grounded, weighty driving/combat/confrontation; heist execution built on a reusable framework with real stakes |
| **Fantasy** (make-believe, role-playing) | 3 | Rise-to-power crime-boss fantasy; authorship over Montreal's criminal history |
| **Discovery** (exploration, secrets) | 4 | Montreal's real geography and faction-territory texture, read through architecture and material |
| **Expression** (self-expression, creativity) | 5 | Choice in confrontations, self-manage vs. delegate the economy, 3-mode language system (player chooses how they experience bilingual dialogue) |
| **Submission** (relaxation, comfort zone) | 6 | The optional economy/production loop as a calm, masterable management space for players who want it |
| **Sensation** (sensory pleasure) | 7 | Grounded movement/combat feel; stylized "Concrete & Sodium"-derived visual atmosphere |
| **Fellowship** (social connection) | N/A | Single-player; crew relationships serve Relatedness (see Player Motivation Profile) but are NPC-driven, not multiplayer |

### Key Dynamics (Emergent player behaviors)

- Players will weigh the cost/benefit of self-managing the economy vs. delegating to the AI manager, and revisit that choice as their priorities shift.
- Players will develop personal read on crew members and factor loyalty into how they resolve confrontations.
- Players will scout and plan before story-critical heists, since each is a unique, non-repeatable set-piece.
- Players will read faction control through environmental storytelling (architecture, material, signage) before dialogue confirms it.

### Core Mechanics (Systems we build)

1. Grounded, weighty movement/driving/combat/confrontation system — the default tone, with rare authored spectacle exceptions (quota-bound).
2. Persistent faction/relationship state system driving narrative branching — implemented as state flags, not branching cutscene trees.
3. Deep, optional production/economy system with an AI-delegation toggle (25% of self-managed payout).
4. Reusable heist framework (phase state machine, heat/alarm model, objective graph) powering both unique story heists and repeatable side jobs.
5. Zone-based ambient NPC LOD system — full simulation near the player, degrading to cheap schedule-lookups at distance.

---

## Player Motivation Profile

### Primary Psychological Needs Served

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Autonomy** (freedom, meaningful choice) | Branching narrative; who you trust or betray; self-manage vs. delegate the economy; how confrontations resolve | Core |
| **Competence** (mastery, skill growth) | Grounded movement/combat mastery; heist execution skill; economy mastery for players who engage with it | Core |
| **Relatedness** (connection, belonging) | Crew loyalty as the emotional throughline; relationships earned only through persistent consequences, never bought | Core |

### Player Type Appeal (Bartle Taxonomy)

- [x] **Achievers** (goal completion, collection, progression) — How: mastering the deep economy system and the heist framework's escalating complexity.
- [x] **Explorers** (discovery, understanding systems, finding secrets) — How: reading Montreal's faction territories through environmental storytelling; discovering the depth of the optional economy.
- [x] **Socializers** (relationships, cooperation, community) — How: crew loyalty and relationship-building (NPC-driven, not multiplayer).
- [ ] **Killers/Competitors** (domination, PvP, leaderboards) — Not a target; no PvP planned.

### Flow State Design

- **Onboarding curve**: First session teaches grounded movement, then introduces one economy chain, then walks through the reusable heist framework via the first story-critical heist.
- **Difficulty scaling**: Heist framework complexity escalates across the campaign; the economy system's difficulty is player-paced (self-manage for depth, delegate for simplicity).
- **Feedback clarity**: Persistent state changes are visibly legible — faction reputation shifts, relationship changes, and the payout gap between self-managed and delegated economy all give direct feedback.
- **Recovery from failure**: Per Pillar 1, failure isn't undone — botched confrontations complicate the story rather than resetting or ending it. Failure is narratively meaningful, not punishing in a "game over" sense.

---

## Core Loop

### Moment-to-Moment (30 seconds)
Drive, scout, confront, extract — grounded physicality where speed and force are earned. A car chase through narrow streets, or a tense confrontation that could go either way (talk your way out / it goes loud).

### Short-Term (5-15 minutes)
A mission beat — reach a contact, case a location, resolve a confrontation, escape a hot zone. Choices here begin accumulating toward faction reputation and relationship state.

### Session-Level (30-120 minutes)
A story chapter or heist arc — manage your crew/economy, execute a job or narrative beat, deal with fallout (heat, faction relationships, crew loyalty). Natural stopping points at chapter/job boundaries; the hook is an unresolved thread (a crew member's loyalty in question, a faction war brewing).

### Long-Term Progression
Rise through Montreal's underworld — reputation with factions (Anglo, Francophone, established Mob, street gangs), crew loyalty and skill growth, and branching consequences compounding into which power structure the city ends up with. "Done" seeds sequel hooks for the next "Most Wanted" entry.

### Retention Hooks
- **Curiosity**: Unresolved faction tensions, unexplored territory, a crew member's uncertain loyalty.
- **Investment**: Relationships and reputation the player doesn't want to lose — consequences that stick mean nothing resets.
- **Mastery**: The economy system's depth for players who want it; the heist framework's escalating challenge.

---

## Game Pillars

*Note: This set intentionally holds 6 pillars rather than the usual 3-5, given the deliberate economy/AI-delegation mechanic the designer specifically wanted represented at pillar level. Reviewed by creative-director (CD-PILLARS gate, CONCERNS → revised and locked).*

### Pillar 1: Consequences That Stick
Every major choice permanently reshapes relationships and city state — tracked through persistent faction/relationship state flags, not branching cutscene trees. Consequences are primarily systemic and narrative (gating missions, dialogue, available content), not primarily visual — only a handful of authored key events physically change how a location looks; the environment's main visual variable is season.

*Design test*: A consequence needs new environment art vs. a state flag + dialogue/mission gating → **state flag, unless it's one of the handful of authored key events.**

### Pillar 2: Weight Over Spectacle (as Default)
Grounded, consequential action — driving, combat, confrontation, and moment-to-moment feel — is the default tone. Rare, deliberately over-the-top set-pieces serve as tonal comic relief: no more than 1-2 per act, none repeatable, none in the final act.

*Design test*: An absurd moment as a one-off authored beat vs. a repeatable system → **one-off, within quota, never a system.**

### Pillar 3: Montreal Is a Character
The city's bilingual, multi-faction identity (Anglo/Francophone tension, established Mob, street gangs, real geography) actively shapes missions and dialogue. Players choose how they experience the bilingual texture — French Subtitled / Code-Switched / English — with English and French as the only voiced languages, all other localizations subtitle-only.

*Design test (falsification)*: **If this mission could be reskinned to Toronto without changing anything, it fails.**

### Pillar 4: The Crew Is the Story
Power is purchasable — better gear, crew skill, territory. Loyalty and trust are not purchasable; they're earned only through choices made under Pillar 1's persistent consequences.

*Design test*: If money could substitute for loyalty, redesign it so it can't.

### Pillar 5: Every Job Sets Up the Next
Story-critical heists are unique, one-off set-pieces that permanently alter city/faction state, built on a reusable heist framework. A separate layer of repeatable side jobs/scores exists for players who want to grind the economy or crew skill — but side jobs never move the story or reshape factions.

*Design test*: Changes world state → story heist, happens once. Doesn't → repeatable side job.

### Pillar 6: Depth Is Optional, Never Gatekept
The production/economy system is built as deep as a standalone game for players who want to master it. An AI manager runs it at 25% of self-managed payout — pure passive income, framed narratively by the AI managers being visibly less capable than the player — never blocks story-critical purchases, never competitive with playing it yourself.

*Design test*: Debating whether a deep system should be mandatory to progress vs. optional-with-a-tradeoff → **optional, with AI delegation at a firm 25% payout.**

### Anti-Pillars (What This Game Is NOT)

- **NOT resettable**: We will not let players reset botched confrontations or missions to a clean state, because it would compromise Consequences That Stick.
- **NOT cartoonish power fantasy**: We will not add low-risk power-fantasy tools (superhuman aim-assist, indestructible vehicles), because it would compromise Weight Over Spectacle.
- **NOT a generic city**: We will not treat Montreal as a reskinned generic city with filler content, because it would compromise Montreal Is a Character.
- **NOT economy-mandatory**: We will not let the economy/production system become mandatory for story progression, because it would compromise Depth Is Optional, Never Gatekept and undercut The Crew Is the Story.
- **NOT story-altering side content**: Repeatable side jobs will never permanently alter faction state or story branches — that would blur the line Every Job Sets Up the Next depends on.

---

## Visual Identity Anchor

**Direction**: Stylized Grounded (evolved from an initial "Concrete & Sodium" photorealistic direction, revised to a stylized approach for production sustainability — reviewed by art-director, AD-CONCEPT-VISUAL gate, CONCEPTS verdict)

**Visual rule**: *It should feel real, not look real.*

**Supporting principles**:
- **Weight over fidelity** — the same grounded mood and restrained palette as a photorealistic approach, achieved through stylized lighting and color grading (closer to Schedule 1's semi-realistic, painterly look) rather than photoreal detail. *Design test*: Debating a fidelity increase vs. a mood/readability increase → mood and readability win.
- **Color scarcity = color meaning** — a desaturated base (concrete grey, brick red-brown, slush white) punctured by sparing, meaningful color: sodium-amber for danger/night ops, cold fluorescent for institutional spaces. *Design test*: Debating whether a new color should be added to a scene's palette → only if it carries meaning, never for decoration.
- **Territory reads through material, not paint-bucket zones** — faction identity (Mob vs. street-gang vs. institutional) is communicated through architecture era and material choice, layered onto a shared modular structural kit — baseline/fixed per neighborhood rather than reactive to most player choices.

**Color philosophy**: Desaturated base with sparing, meaningful accent color. Faction-material distinction reads as baseline territorial identity (fixed, not reactive to most player actions per Pillar 1's visual scoping), with **season as the primary dynamic visual layer** — winter white/grey, autumn amber, summer green. Spectacle beats (Pillar 2's rare comic-relief moments) earn permission to break the palette briefly, precisely because everything else stays restrained.

---

## Inspiration and References

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| GTA V | Open-world structure, character-driven crime saga, grounded-but-cinematic tone | Consequences persist via state flags rather than resetting; a real optional economy sits alongside the story | Validates the audience for narrative-driven open-world crime at scale |
| Schedule 1 | Deep, addictive production/economy management loop | Made fully optional via AI-delegation at 25% payout, so it never overshadows the story pillar | Validates strong standalone appetite for this exact kind of systemic depth |
| Payday 2 | Tense, skill-based heist execution | Story-critical heists are one-off, world-changing set-pieces (not infinitely repeatable); a separate side-job layer covers the repeatable itch | Validates the heist-execution fantasy without inheriting Payday's "same heist forever" structure |

**Non-game inspirations**: Montreal's real bilingual, multi-faction social history (Anglo/Francophone tension, organized crime history) directly informs Pillar 3 and the language-mode system.

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | 18-40 |
| **Gaming experience** | Mid-core to hardcore |
| **Time availability** | 30-120 minute sessions, comfortable with a multi-year single-player campaign |
| **Platform preference** | PC |
| **Current games they play** | GTA V, Red Dead Redemption 2, Mafia, Sleeping Dogs, Schedule 1, Payday 2 |
| **What they're looking for** | Narrative-driven open-world crime with real stakes, plus the option to go deep on a systemic economy loop without it being forced |
| **What would turn them away** | Cartoonish, consequence-free power fantasy; a heist loop that's infinitely repeatable with no story weight; a city that feels generic |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Recommended Engine** | Unreal Engine 5 (designer's existing preference; confirm exact version pin via `/setup-engine` — repo's engine reference docs are currently still pinned to Godot and need updating) |
| **Key Technical Challenges** | Persistent world-state architecture (must live in a subsystem, not on actors, per World Partition streaming); zone-based NPC LOD implementation (Mass/nav-mesh integration needs a dedicated spike); reusable heist framework must generalize across unique heists and side jobs; economy sim as compute-on-read, not per-actor ticking |
| **Art Style** | 3D stylized ("Stylized Grounded" — semi-realistic, painterly, Schedule 1-adjacent) |
| **Art Pipeline Complexity** | Medium-High (custom 3D, modular kit + stylization reduces bespoke asset need vs. photorealism) |
| **Audio Needs** | Moderate at MVP (text-only dialogue); Music-heavy/Adaptive and dual-language (EN/FR) voiceover deferred to late production, right before full launch |
| **Networking** | None (single-player) |
| **Content Volume** | MVP: 1 winter district + adjacent rural area, no story, ~systems only. Vertical Slice: 2-3 districts. Full vision: 5+ districts, 15-25+ missions/heists, 40-60+ hours |
| **Procedural Systems** | NPC name/appearance procedural generation (adapted from prior-work concept); no procedural level layout — districts are hand-authored |

---

## Risks and Open Questions

### Design Risks
- Balancing Depth Is Optional so the economy system never overshadows or feels tacked onto the story.
- Story-heist uniqueness (Pillar 5) ballooning content cost as the campaign grows.
- A systems-only MVP proves the core loop is fun, but proves nothing about whether the story lands — the narrative go/no-go decision belongs at Vertical Slice, not MVP (flagged by producer review).

### Technical Risks
- Persistent branching world-state at scale needs a `UGameInstanceSubsystem`-based architecture from day one — actor-owned state will silently corrupt saves under World Partition streaming (technical-director review).
- Zone-based ambient NPC LOD needs a dedicated 2-week UE5 spike (Mass/nav-mesh integration) before any content commitment — the design is de-risked, the UE5 implementation is not (producer review).
- The reusable heist framework must genuinely generalize across all unique heists and side jobs, or the cost risk of one-off content returns.
- Grounded driving/combat "feel" is iteration-heavy (4-8 weeks of tuning), not a fixed implementation task — a classic solo-dev schedule sink.
- Engine reference docs are still pinned to Godot 4.6; must be re-pinned to the exact UE5 version before further architecture work.

### Market Risks
- This specific three-way mashup (open-world + deep optional economy + story-critical heists) is unproven at this depth — no shipped title combines all three loops this deeply.

### Scope Risks
- Seasonal visual variation (winter/autumn/summer) is a 3x multiplier on environment art vs. a single-season baseline — mitigated by shipping MVP winter-only and deferring other seasons to Vertical Slice.
- District size must be bounded by traversal time (e.g., ~90 seconds corner-to-corner by car), not city-block count, to keep art scope honest.

### Open Questions
- Monetization model (premium assumed, not formally decided).
- Exact UE5 version pin — resolve via `/setup-engine`.
- Whether crew relationship depth needs its own dedicated GDD-level system alongside the economy system design.

---

## MVP Definition

**Core hypothesis**: The core systems loop — grounded movement/driving feel, a deep-but-optional economy with AI-delegation, and one heist built on a reusable framework — is fun on its own, before any narrative content is added.

**Required for MVP**:
1. One winter-only, compressed urban district (sized by traversal time — e.g., ~90 seconds corner-to-corner by car) plus one adjacent rural area.
2. Stylized grounded movement/driving/combat feel (Weight Over Spectacle as the default tone).
3. Zone-based ambient NPC LOD system at MVP population scale — validated via a dedicated 2-week UE5 spike before broader content commitment.
4. One production/economy chain with a working AI-delegation toggle (25% payout for delegation).
5. One story-critical heist built on the reusable heist framework (phase state machine, heat/alarm model, objective graph).
6. Two repeatable side jobs, both authored within the same heist framework's objective graph — stress-tests that the framework actually generalizes.

**Explicitly NOT in MVP** (defer to later):
- Any story/narrative content, branching choices, or crew relationship arcs.
- Voiceover — deferred to the end of production; text-only dialogue with the 3-mode language system (French Subtitled / Code-Switched / English) from the start.
- Additional seasons beyond winter (autumn/summer deferred to Vertical Slice).
- Additional districts beyond the one urban + one rural area.
- The full faction-territory visual system (Two Solitudes material layer) — baseline-only at MVP scope.

### Scope Tiers (if budget/time shrinks)

| Tier | Content | Features | Timeline |
| ---- | ---- | ---- | ---- |
| **MVP** | 1 winter district + adjacent rural area, no story | Core systems: grounded movement, 1 economy chain + AI-delegation, 1 heist + 2 side jobs on the reusable framework, zone-based NPC LOD | 9-12 months (incl. 2-week UE5 LOD spike) |
| **Vertical Slice** | 2-3 districts, faction-material variation, 2nd season added (proves the seasonal palette pipeline) | + Act 1 story, 2-3 crew relationship arcs, 2nd unique heist proving the framework, branching consequences visible in world state | +6-9 months |
| **Shippable Fallback** | 3-4 districts, complete 2-act story (not 3) | + 4-5 crew members, 1-2 economy chains, faction-war system scoped to covered districts, ~15-20 hours | Graceful-degradation ship point if time runs out |
| **Full Vision** | 5+ districts/boroughs, full 3-act branching campaign | 6-10 crew members with individual arcs, multiple economy chains, full faction-war system, 40-60+ hours across branching playthroughs, sequel hooks for the next "Most Wanted" entry | Multi-year |

---

## Next Steps

- [x] Get concept approval from creative-director (CD-PILLARS: CONCERNS → revised → locked)
- [x] Visual identity anchor approved from art-director (AD-CONCEPT-VISUAL: CONCEPTS → Stylized Grounded selected)
- [x] Technical feasibility reviewed (TD-FEASIBILITY: CONCERNS, viable at MVP scope with noted mitigations)
- [x] Scope and timeline reviewed (PR-SCOPE: UNREALISTIC → revised → OPTIMISTIC, adjustments accepted)
- [ ] Fill in CLAUDE.md technology stack based on engine choice (`/setup-engine`) — re-pin engine reference docs from Godot to UE5
- [ ] **Prototype core idea** (`/prototype`) — before committing to the 9-12 month MVP build, consider an even smaller throwaway sanity check on grounded movement feel and the heist framework concept
- [ ] Run the 2-week UE5 spike on the zone-based NPC LOD system (de-risk Mass/nav-mesh integration before content commitment)
- [ ] Decompose concept into systems (`/map-systems`)
- [ ] Design each system (`/design-system [system-name]`) — starting with movement/driving feel, the economy system, and the heist framework
- [ ] Build vertical slice in Pre-Production (`/vertical-slice`) — this is the actual narrative go/no-go decision point, not MVP
- [ ] Validate core loop with playtest (`/playtest-report`)
- [ ] Plan first milestone (`/sprint-plan new`)
