# Active Session State

<!-- STATUS -->
Epic: Systems Design
Feature: Input System GDD
Task: 8/8 required sections complete. Visual/Audio + UI Requirements deferred. Next: design-system vehicle-controller (or fill deferred sections first).
<!-- /STATUS -->

## Current Task

Input System GDD (design order #1) is complete for all 8 required sections at `design/gdd/input-system.md`. CD-GDD-ALIGN gate: CONCERNS (recorded in file, 4 items deferred — see Open Questions in the GDD). Visual/Audio Requirements and UI Requirements sections deliberately left as placeholders per user request this session — revisit before considering this GDD fully done. Registry updated with 2 new formulas (radial_deadzone_remap, sensitivity_response_curve) and 1 constant (input_steer_sensitivity_default) that Vehicle Controller's GDD must cross-reference. Systems index updated: Input System status = "Designed (pending review)".

**Before marking Input System truly complete**: run `/design-review design/gdd/input-system.md` in a fresh session (never inline), and resolve the 4 deferred CD concerns (aim-assist ceiling, keyboard layout/localization, economy-management input context, UI-Dialogue stub).

## Progress Checklist

- [x] Game concept written (`design/gdd/game-concept.md`) — CD-PILLARS, AD-CONCEPT-VISUAL, TD-FEASIBILITY, PR-SCOPE gates all resolved
- [x] Engine configured — Unreal Engine 5.8, full reference docs at `docs/engine-reference/unreal/`
- [x] Systems index written (`design/gdd/systems-index.md`) — 34 systems, 24 MVP / 7 Vertical Slice / 1 Alpha / 2 Full Vision
- [x] TD-SYSTEM-BOUNDARY gate: CONCERNS → all fixes applied (split World State God Object, added Game Clock + Gameplay Message Bus, merged conflicting visual systems, fixed dependency directions)
- [x] PR-SCOPE gate (systems-level): OPTIMISTIC → adjustments applied (Ambient Traffic + Confrontation/Dialogue Choice UI moved to Vertical Slice, Police & Heat added to MVP at minimal scope)
- [x] CD-SYSTEMS gate: CONCERNS → resolved (added Inventory & Loadout System at MVP to close the "spend" gap, promoted Crew Relationship System to an MVP stub to fix a tier-ordering bug, folded Corruption into Police & Heat + Economy, flagged Political Influence's open pillar-justification question)
- [ ] Design MVP-tier GDDs in order (see `design/gdd/systems-index.md` Recommended Design Order table) — starting with Input System
- [ ] `/design-review` after each GDD
- [ ] `/gate-check systems-design` once all MVP GDDs are complete

## Key Decisions Made

- Engine: Unreal Engine 5.8, C++ primary + Blueprint prototyping, PC-only
- MVP is systems-only (no story content) — proves "drive → produce → delegate → heist → spend" is fun before any narrative investment
- Ambient NPC LOD System requires a dedicated 2-week UE5 Mass Entity spike before content commitment
- Political Influence System (user addition) has no pillar-level justification yet — must be resolved via `/architecture-decision` (or reclassified as a series sequel hook) before its GDD is written
- `docs/PriorWork/` NPC simulation docs should not be deleted until the Ambient NPC LOD System GDD (design order #9) captures the useful concepts durably — see memory note `project_npc-lod-priorwork`

## Files Being Worked On

- `design/gdd/game-concept.md` — complete
- `design/gdd/systems-index.md` — complete, 1/24 MVP systems designed
- `design/gdd/input-system.md` — 8/8 required sections complete; Visual/Audio, UI Requirements, and 4 CD concerns deferred
- `design/registry/entities.yaml` — 2 formulas + 1 constant registered

## Open Questions

- Political Influence System's pillar justification (or reclassification as a sequel hook)
- Whether `docs/engine-reference/godot/` still needs cleanup (user reported deleting it manually, along with an unused unity reference directory)
