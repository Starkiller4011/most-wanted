# Unreal Engine — Breaking Changes (5.4 → 5.8)

*Last verified: 2026-08-23*

Version-by-version breaking changes relevant to this project, compiled from official release notes and community migration guides. The LLM's training data covers roughly up to 5.3/5.4 — treat everything below as new information.

## 5.5
- **Volumetric Cloud Material replaced.** A new material completely replaces the original; existing projects auto-update, but visual results may shift. Verify any cloud/atmosphere work against the new material.
- **Virtual Scouting tools deprecated** (still functional in 5.5, removed in 5.6).

## 5.6
- **Legacy Virtual Scouting tools removed.** Do not reference or plan around them.

## 5.7 → 5.8
- **No hard breaking changes**, but a substantial pile of deprecation warnings accumulate — treat these as must-fix, not optional, since a future UE6 migration will not carry deprecated code forward cleanly.
- **Default Windows audio backend switched from XAudio2 to WASAPI** (`AudioMixerWasapi` module auto-selected). XAudio2 remains available as an opt-in fallback — verify audio init code doesn't hardcode backend assumptions.

## 5.8 — Major Architecture Changes

### Mass Entity / MassAI (HIGH relevance — powers our zone-based NPC LOD system)
- Mass Signals moved into the **core engine** (previously more peripheral to the Mass plugin stack).
- **Archetype-based, lock-free scheduling** — entities can now be created off the game thread.
- New **sparse/virtual fragment system** eliminates costly archetype changes for optional per-entity data.
- Processor execution **completely overhauled** for multi-core optimization.
- New **`MassCore`** module separates the core entity system from the broader Mass gameplay stack.
- **Migration impact**: any project using Mass extensively should expect scheduling and processor dependency-resolution differences from pre-5.8 tutorials/examples. Do not follow Mass Entity tutorials or answers dated before ~2026 without verifying against the current API — the underlying scheduling model has changed. See `modules/mass-entity.md`.

### Enhanced Input System
- **Unified with Common UI/Common Input** — eliminates duplicate input data assets, simplifies cross-platform (keyboard/mouse + gamepad) handling. Exact API removals aren't fully documented in available sources — verify against current Enhanced Input docs before implementing input handling, especially since this project requires full parity between keyboard/mouse and gamepad.

### World Partition / HLOD
- Batched HLOD deletion operations added (reduces source control overhead).
- Standalone HLOD support for multiple sub-world-partition-level instances.
- New perceptual-difference heuristic for selective HLOD updates.
- **Mesh Terrain** introduced as an experimental 3D-mesh-based terrain system (alternative to heightfield Landscape) — experimental, not yet production-proven; do not commit to it for MVP.

### StateTree
- Property binding now supports reversal workflows; a new Compiler Manager tracks compilation status. Impact on existing Blueprint/StateTree integration isn't fully detailed in available sources — verify before building any StateTree-based systems (relevant to our heist phase state machine).

## Deprecated APIs Introduced in 5.8
- `UInputTriggerCombo` — deprecated, replacement unclear from available sources as of this doc's verification date.
- `FVertexInterface` — replaced by `FClassInterface` directly via `FNodeClassMetadata::DefaultInterface`.
- AES, RSA, and RSA Key AES Encryption Handlers — deprecated, planned for removal. Do not use for any save-data encryption.

See `deprecated-apis.md` for the consolidated table.
