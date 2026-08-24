# Unreal Engine 5.8 — Mass Entity / MassAI Module Reference

*Last verified: 2026-08-23*

This module reference exists because Mass Entity/MassAI is the planned foundation for this project's zone-based ambient NPC LOD system (see `design/gdd/game-concept.md` MVP Definition and the `docs/PriorWork/` NPC simulation concept it's adapted from). It underwent a significant architecture change in 5.8.

## What Changed in 5.8

- Mass Signals are now part of the **core engine** (previously more peripheral to the Mass plugin stack).
- **Archetype-based, lock-free scheduling** — entities can be created off the game thread.
- New **sparse/virtual fragment system** — avoids costly archetype changes for optional per-entity modifications (relevant to our "Important NPC" quest-override pattern).
- Processor execution **overhauled** for multi-core optimization.
- New **`MassCore`** module separates the core entity system from the broader Mass gameplay stack (MassAI, MassNavigation, MassAvoidance, MassRepresentation, MassSmartObjects, MassTraffic build on top of this).

## Relevant Sub-Systems (per Epic's plugin index)

- **MassNavigation** — pathfinding and movement
- **MassAvoidance** — local collision avoidance
- **MassRepresentation** — visual representation management at different LODs (directly relevant to our Z1-Z4 zone tiering concept)
- **MassSmartObjects** — integration with UE5's Smart Object system
- **MassTraffic** — vehicle traffic simulation for Mass Entity agents (relevant to ambient traffic)

## Implications for Our Zone-Based NPC LOD Design

The prior-work NPC simulation concept (`docs/PriorWork/HYLAND_POINT_NPC_SIMULATION_GDD.md`) was designed around a custom zone-manager pattern (Z1 full AI, Z2-Z4 degrading update frequency) built independently of Mass. Before implementing:

1. Evaluate whether **MassRepresentation's built-in LOD system** already covers some or all of the custom Z1-Z4 zone tiering — it may reduce custom code needed.
2. Verify the **new archetype-based scheduling** doesn't change the cost-model assumptions in the prior-work doc's performance budget (~3ms/frame, ~34MB memory at 100k NPCs) — those numbers predate 5.8's Mass overhaul and should be re-validated, not assumed, and re-scaled to our actual MVP population (one district + rural area, not 100k NPCs).
3. This is exactly the kind of API surface the producer flagged for a **dedicated 2-week UE5 spike** before content commitment — do not build content-dependent systems on top of Mass Entity assumptions until the spike validates them against 5.8's actual current behavior.

## Verified Sources

- https://dev.epicgames.com/documentation/en-us/unreal-engine/mass-entity-in-unreal-engine
- https://dev.epicgames.com/documentation/en-us/unreal-engine/API/PluginIndex/MassAI
- https://www.strayspark.studio/blog/crowd-traffic-simulation-ue5-mass-ai
