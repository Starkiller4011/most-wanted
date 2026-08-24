# Unreal Engine — Deprecated APIs (as of 5.8)

*Last verified: 2026-08-23*

"Don't use X → Use Y" reference. This list is not exhaustive — cross-reference official docs (`UE_DEPRECATED` macro annotations in engine source) before relying heavily on any API this project touches.

| Deprecated | Status | Replacement / Notes |
|---|---|---|
| `UInputTriggerCombo` | Deprecated in 5.8 | Replacement not confirmed in available sources — verify current Enhanced Input docs before implementing combo-trigger input logic |
| `FVertexInterface` | Superseded in 5.8 | Use `FClassInterface` directly via `FNodeClassMetadata::DefaultInterface` |
| AES Encryption Handler | Deprecated, planned removal | Do not use for save-data encryption; verify current recommended approach before implementing save security |
| RSA Encryption Handler | Deprecated, planned removal | Same as above |
| RSA Key AES Encryption Handler | Deprecated, planned removal | Same as above |
| Legacy Virtual Scouting tools | Removed in 5.6 | Not relevant to this project's gameplay systems, noted for completeness |
| Original Volumetric Cloud Material | Replaced in 5.5 | Auto-migrated on project open; verify visual output if atmosphere/cloud work is done |
| XAudio2 (as default) | Superseded in 5.8 (Windows) | WASAPI (`AudioMixerWasapi`) is now default; XAudio2 available as opt-in fallback only |

## Note on Mass Entity/MassAI

Mass Entity's scheduling model changed substantially in 5.8 (see `breaking-changes.md`). This isn't a simple "X deprecated → use Y" case — it's an architectural shift. Any Mass Entity code, tutorial, or forum answer written before this change should be treated as potentially stale, not just individual API calls. Verify against current Epic documentation and `modules/mass-entity.md` before building the zone-based NPC LOD system.
