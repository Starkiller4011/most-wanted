# Unreal Engine — Current Best Practices (Since Training Cutoff)

*Last verified: 2026-08-23*

New practices and recommended approaches introduced since the LLM's ~5.3/5.4 training baseline.

## Mass Entity / MassAI (HIGH relevance to this project)

- Take advantage of **off-game-thread entity creation** (new in 5.8) for bulk NPC spawning/despawning during zone transitions — this directly benefits our zone-based LOD approach (players teleporting or fast-traveling across districts).
- Use the new **sparse/virtual fragment system** for per-NPC optional data (e.g., quest-override state on Important NPCs) instead of forcing archetype changes for every NPC that gains temporary state — this reduces the cost of the "quest override" pattern from our prior-work NPC design.
- Structure processors with the **overhauled multi-core scheduling** in mind — don't assume single-threaded processor execution order from older tutorials.

## Enhanced Input + Common UI

- Given this project's full keyboard/mouse + gamepad parity requirement, use the unified Enhanced Input/Common UI/Common Input data assets rather than maintaining separate input data assets per input method — this is the new recommended pattern as of 5.8's unification.

## General UE 5.8 Recommendations

- **MegaLights is now Production Ready** (was experimental) — worth evaluating for the "Stylized Grounded" lighting approach, particularly for sodium-vapor/accent lighting in dense urban scenes.
- **Lumen Lite** (new medium-quality GI setting, ~2x faster than full Lumen) — worth evaluating for MVP performance budget given the 60fps target on PC.
- Sequential version migration (5.4→5.5→5.6→5.7→5.8) is recommended over skipping versions if migrating an existing project — not directly relevant since this is a fresh project starting on 5.8, but relevant for future engine upgrades.

## Open Question for Architecture Phase

Several 5.8 changes (exact Enhanced Input API specifics, StateTree compiler changes relevant to the heist phase state machine, exact Mass Entity scheduling API) aren't fully detailed in publicly available sources as of this doc's verification date. Flag these for a `TD-ENGINE-RISK` gate review once specific API usage is proposed during `/create-architecture` or `/architecture-decision`.
