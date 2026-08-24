# Unreal Engine — Version Reference

| Field | Value |
|-------|-------|
| **Engine Version** | Unreal Engine 5.8 |
| **Release Date** | ~June 2026 (State of Unreal 2026) |
| **Project Pinned** | 2026-08-23 |
| **Last Docs Verified** | 2026-08-23 |
| **LLM Knowledge Cutoff** | May 2025 |
| **Risk Level** | HIGH — version is well beyond LLM training data |

## Knowledge Gap Warning

The LLM's training data covers Unreal Engine up to roughly 4.3-era-equivalent for Godot terms, or approximately **UE 5.3/5.4** for Unreal. Versions 5.5 through 5.8 introduced substantial changes — most notably a major Mass Entity/MassAI architecture overhaul, Enhanced Input/Common UI unification, and multiple deprecations. Always cross-reference this directory before suggesting Unreal Engine API calls, especially for **Mass Entity/MassAI** (this project's ambient NPC LOD system depends on it), World Partition, and Enhanced Input.

## Post-Cutoff Version Timeline

| Version | Approx. Release | Risk Level | Key Theme |
|---------|-----------------|------------|-----------|
| 5.4 | ~mid 2024 | LOW-MEDIUM | Near LLM cutoff; largely within training data |
| 5.5 | ~late 2024 | MEDIUM | Volumetric Cloud material replacement; Virtual Scouting deprecation begins |
| 5.6 | ~mid 2025 | MEDIUM-HIGH | Legacy Virtual Scouting tools removed |
| 5.7 | ~late 2025 | HIGH | Pre-5.8 foundation changes |
| 5.8 (pinned) | ~June 2026 | HIGH | Mass Entity/MassAI architecture overhaul, Enhanced Input + Common UI unification, MegaLights production-ready, Mesh Terrain (experimental), last planned UE5 release before UE6 |

## Verified Sources

- Official docs: https://dev.epicgames.com/documentation/unreal-engine
- 5.8 Release Notes: https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?lang=en-US
- UE5 Migration Guide: https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-migration-guide
- Mass Entity docs: https://dev.epicgames.com/documentation/en-us/unreal-engine/mass-entity-in-unreal-engine
- Community migration guide (5.7→5.8): https://www.strayspark.studio/blog/unreal-engine-5-7-to-5-8-upgrade-guide-2026
