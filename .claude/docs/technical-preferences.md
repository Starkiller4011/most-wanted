# Technical Preferences

<!-- Populated by /setup-engine. Updated as the user makes decisions throughout development. -->
<!-- All agents reference this file for project-specific standards and conventions. -->

## Engine & Language

- **Engine**: Unreal Engine 5.8
- **Language**: C++ (primary), Blueprint (gameplay prototyping)
- **Rendering**: Lumen (dynamic GI), Nanite (virtualized geometry)
- **Physics**: Chaos Physics

## Input & Platform

<!-- Written by /setup-engine. Read by /ux-design, /ux-review, /test-setup, /team-ui, and /dev-story -->
<!-- to scope interaction specs, test helpers, and implementation to the correct input methods. -->

- **Target Platforms**: PC (Steam / Epic) — console-readiness kept open for future entries
- **Input Methods**: Keyboard/Mouse, Gamepad
- **Primary Input**: Keyboard/Mouse (current platform target), with full Gamepad support maintained in parallel
- **Gamepad Support**: Full
- **Touch Support**: None
- **Platform Notes**: All UI must support both keyboard/mouse and full gamepad navigation (no hover-only or mouse-only interactions) to avoid locking out a future console release.

## Naming Conventions

- **Classes**: Prefixed PascalCase (`A` for Actor, `U` for UObject, `F` for struct)
- **Variables**: PascalCase (e.g., `MoveSpeed`)
- **Signals/Events**: PascalCase delegates (e.g., `FOnHealthChanged`, `OnHealthChanged` property); functions PascalCase (e.g., `TakeDamage()`); booleans use `b` prefix (e.g., `bIsAlive`)
- **Files**: Match class without prefix (e.g., `PlayerController.h`)
- **Scenes/Prefabs**: Levels/Maps use PascalCase (e.g., `L_Hyland_District01`); Blueprint classes use `BP_` prefix + PascalCase (e.g., `BP_PlayerCharacter`)
- **Constants**: PascalCase or `UPPER_SNAKE_CASE`

## Performance Budgets

- **Target Framerate**: 60 FPS (30 FPS floor)
- **Frame Budget**: 16.6ms
- **Draw Calls**: <5,000 per frame (Nanite reduces traditional draw-call pressure for static geometry; budget mainly governs dynamic/skeletal draws)
- **Memory Ceiling**: [TO BE CONFIGURED — set once target hardware spec is known]

## Testing

- **Framework**: Unreal Automation System (functional tests, Automation Spec unit tests)
- **Minimum Coverage**: [TO BE CONFIGURED]
- **Required Tests**: Balance formulas, gameplay systems, networking (if applicable)

## Forbidden Patterns

<!-- Add patterns that should never appear in this project's codebase -->
- [None configured yet — add as architectural decisions are made]

## Allowed Libraries / Addons

<!-- Add approved third-party dependencies here -->
- [None configured yet — add as dependencies are approved]

## Architecture Decisions Log

<!-- Quick reference linking to full ADRs in docs/architecture/ -->
- [No ADRs yet — use /architecture-decision to create one]

## Engine Specialists

<!-- Written by /setup-engine when engine is configured. -->
<!-- Read by /code-review, /architecture-decision, /architecture-review, and team skills -->
<!-- to know which specialist to spawn for engine-specific validation. -->

- **Primary**: unreal-specialist
- **Language/Code Specialist**: ue-blueprint-specialist (Blueprint graphs) or unreal-specialist (C++)
- **Shader Specialist**: unreal-specialist (no dedicated shader specialist — primary covers materials)
- **UI Specialist**: ue-umg-specialist (UMG widgets, CommonUI, input routing, widget styling)
- **Additional Specialists**: ue-gas-specialist (Gameplay Ability System, attributes, gameplay effects), ue-replication-specialist (property replication, RPCs, client prediction, netcode)
- **Routing Notes**: Invoke primary for C++ architecture and broad engine decisions. Invoke Blueprint specialist for Blueprint graph architecture and BP/C++ boundary design. Invoke GAS specialist for all ability and attribute code. Invoke replication specialist for any multiplayer or networked systems (not currently planned — single-player). Invoke UMG specialist for all UI implementation.

### File Extension Routing

<!-- Skills use this table to select the right specialist per file type. -->
<!-- If a row says [TO BE CONFIGURED], fall back to Primary for that file type. -->

| File Extension / Type | Specialist to Spawn |
|-----------------------|---------------------|
| Game code (.cpp, .h files) | unreal-specialist |
| Shader / material files (.usf, .ush, Material assets) | unreal-specialist |
| UI / screen files (.umg, UMG Widget Blueprints) | ue-umg-specialist |
| Scene / prefab / level files (.umap, .uasset) | unreal-specialist |
| Native extension / plugin files (Plugin .uplugin, modules) | unreal-specialist |
| Blueprint graphs (.uasset BP classes) | ue-blueprint-specialist |
| General architecture review | unreal-specialist |
