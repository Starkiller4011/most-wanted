# Input System

> **Status**: In Design (8/8 required sections complete; Visual/Audio, UI Requirements deferred)
> **Author**: Derek Blue + Claude
> **Last Updated**: 2026-08-23
> **Implements Pillar**: Foundation/Infrastructure (enables Pillar 2: Weight Over Spectacle)
> **Creative Director Review (CD-GDD-ALIGN)**: CONCERNS (recorded, deferred to next session) 2026-08-23

## Overview

The Input System is the foundational infrastructure layer that translates raw device input (keyboard, mouse, and gamepad) into abstracted, context-aware gameplay actions. It owns no gameplay logic itself — it exists purely to give every downstream system (Player Controller, Vehicle Controller, Combat & Confrontation System, Settings/Options Menu, Accessibility Options) a single, consistent source of player intent, regardless of which physical device produced it. Because Most Wanted: Montreal requires full keyboard/mouse and gamepad parity from day one — to avoid locking out a future console release — the Input System must treat both input schemes as first-class from the start, rather than retrofitting gamepad support onto a mouse-first design.

## Player Fantasy

The player never consciously thinks about input — but the entire game depends on them never being able to blame it. Most Wanted: Montreal does not let you reset a botched confrontation, so every failure must be traceable to a decision the player made, not a press the game missed. The anchor moment: a deal goes wrong, the player panics, draws late, and someone dies — and in the replay in their head, they know exactly which quarter-second was theirs. Input's job is to make that certainty possible.

This extends directly to Pillar 2, Weight Over Spectacle: the world is meant to resist the player — the car understeers on wet Saint-Laurent asphalt, the shotgun takes a beat to come back on target, a door takes a shoulder to open. None of that resistance may ever come from the input layer itself. **Design test**: if a moment of friction is authored (the world fighting back), it belongs in gameplay systems; if it's the controller lagging behind player intent, it's a bug, never a feature.

## Detailed Design

### Core Rules

1. **Translation, not interpretation.** Raw device signals are never read by gameplay code directly — every input event routes through an Input Mapping Context (IMC) to a device-agnostic Input Action (e.g. `IA_Throttle`, `IA_Interact`). Gameplay systems only ever bind to Input Actions.
2. **One action, two bindings, zero capability gaps.** Every Input Action must have both a keyboard/mouse and a gamepad binding before it ships. No action may be gamepad-only or mouse-only — this is a hard, PR-blocking rule.
3. **Both devices are always live.** There's no input-mode toggle gating gameplay; `CommonInputSubsystem` tracks the last-used device purely to drive UI iconography.
4. **Context is a priority stack, not a switch.** A single `InputContextManager` (on PlayerController) owns Push/Pop of IMCs. Exactly one gameplay context (OnFoot **XOR** Vehicle) is active at a time; `IMC_Always` (Pause, etc.) is never popped.
5. **No hidden latency.** Input is dispatched the same tick it occurs — the Input System never buffers or debounces to "feel better." Any intentional buffering (jump-buffer, combat input queue) belongs in the consuming gameplay system, never here. This is the direct implementation of the Player Fantasy design test: friction is authored downstream, never a symptom of this layer.
6. **Held-input continuity across transitions** — a held key/stick is re-evaluated immediately on context push/pop, with a one-frame input-swallow to prevent bleed (e.g. a menu-confirm press also triggering a gameplay action on close).
7. **UI is built once, works on both** — all UI uses `UCommonActivatableWidget`, giving automatic gamepad focus/navigation via UE 5.8's Common Input unification, so no hand-authored separate gamepad-nav paths.
8. **Confrontation is a mode within Gameplay-OnFoot, not its own context** — Combat & Confrontation System owns all confrontation-specific gating and any authored weapon-up delay; it must never manifest as input lag.
9. **Rebind everything except Pause/Back**, which keeps a guaranteed fixed fallback so a player can never button-lock themselves out.
10. **Gamepad face-button remapping is an accessibility requirement**, not a nice-to-have.
11. **Deadzone (inner/outer), sensitivity (look and vehicle steering tracked separately), and response curve** (linear vs. ramped) are exposed as visible, live-preview player-facing sliders — not buried config.
12. **Drag-and-drop interactions** (e.g. heist crew/loadout assignment) always have a "pick up / move focus / place" gamepad equivalent — click-drag is never the only path.
13. **Text entry uses a gamepad-navigable on-screen keyboard.** Tooltips trigger on gamepad focus, not just mouse-hover.

### States and Transitions

| State | Active IMC(s) | Transitions In From | Transitions Out To |
|---|---|---|---|
| Gameplay-OnFoot (movement + confrontation mode) | `IMC_OnFoot` + `IMC_Always` | Vehicle exit, any UI close, game boot | Gameplay-Vehicle, UI-Menu, UI-HeistPlanning, UI-Dialogue (later) |
| Gameplay-Vehicle | `IMC_Vehicle` + `IMC_Always` | OnFoot (enter vehicle) | OnFoot (exit vehicle), UI-Menu (pause) |
| UI-Menu (pause/settings) | `IMC_UI_Menu` (exclusive, suspends gameplay input) | OnFoot, Vehicle | Back to invoking gameplay state |
| UI-HeistPlanning | `IMC_UI_HeistPrep` (exclusive) | OnFoot only | OnFoot |
| UI-Dialogue *(Vertical Slice)* | `IMC_UI_Dialogue` (exclusive) | OnFoot only | OnFoot |

Rule: exactly one gameplay context active at a time; exactly one exclusive UI context active at a time (suspends, not layers over, gameplay input); `IMC_Always` is never popped, so Pause is reachable identically everywhere.

### Interactions with Other Systems

- **Player Controller** — receives `IA_Move`, `IA_Look`, `IA_Interact`, `IA_Sprint` while OnFoot is active.
- **Vehicle Controller** — receives `IA_Throttle`, `IA_Brake`, `IA_Steer`, `IA_Handbrake` while Vehicle is active; Input System fires `OnEnterVehicle`/`OnExitVehicle` events both Player Controller and Vehicle Controller subscribe to.
- **Combat & Confrontation System** — receives `IA_Draw`, `IA_Aim`, `IA_Fire`, `IA_Deescalate` as OnFoot-context actions.
- **Settings/Options Menu** — write authority for rebinding; Input System exposes `SetActionMapping(Action, Key)`, persists via Persistence Protocol.
- **Accessibility Options** *(later)* — extends the rebinding API for hold-vs-toggle, deadzone, aim-assist strength, response curve.
- **Heist Planning/Prep UI** — built on `UCommonActivatableWidget`, inherits full gamepad parity automatically; consumes the pick-up/move/place pattern for crew and loadout assignment.

**Implementation shape (UE 5.8, C++)**: Base pattern (`UInputAction`, `UInputMappingContext`, `UEnhancedInputLocalPlayerSubsystem::AddMappingContext/RemoveMappingContext`, `UEnhancedInputComponent::BindAction`) is structurally still valid per the stale 5.7 reference doc (`docs/engine-reference/unreal/modules/input.md`) — but that doc predates 5.8's Common Input unification, so don't trust its examples for anything touching `PlayerMappableKeySlot`/rebinding specifically. Context management centralizes in one `UInputContextManager`:
```cpp
class IInputContextProvider {
  virtual void PushInputContext(UInputMappingContext* Ctx, int32 Priority) = 0;
  virtual void PopInputContext(UInputMappingContext* Ctx) = 0;
};
```
Menu/heist-prep widgets consume Input Actions through the Common Input layer rather than raw `BindAction` calls in widget C++.

## Formulas

### 1. Radial Deadzone Remap (analog stick / trigger)

```
m_raw   = min(1, sqrt(x_raw² + y_raw²))
m_out   = clamp((m_raw − d_in) / (d_out − d_in), 0, 1)
(x_out, y_out) = m_raw > 0 ? (x_raw, y_raw) × (m_out / m_raw) : (0, 0)
```
1D axes (triggers, single-axis steer): substitute `m_raw = |raw|`, output `= sign(raw) × m_out`.

| Variable | Symbol | Type | Range | Description |
|---|---|---|---|---|
| x_raw, y_raw | — | float | [-1,1] | raw stick axes (or `raw` for trigger, [0,1]) |
| m_raw | — | float | [0,1] | clamped raw magnitude |
| d_in | — | float | [0, 0.5] | inner deadzone slider |
| d_out | — | float | [d_in+0.05, 1.0] | outer deadzone slider (default ~0.95) |
| m_out | — | float | [0,1] | rescaled magnitude |
| x_out, y_out | — | float | [-1,1] | deadzone-corrected output, direction preserved |

**Output Range:** [0,1] magnitude, continuous — zero inside `d_in`, no jump at threshold, smooth ramp to 1.0 at `d_out`.
**Example:** `d_in=0.15, d_out=0.95`, raw stick `(0.3, 0.4)` → `m_raw=0.5` → `m_out=(0.5−0.15)/0.8=0.4375` → output `(0.3,0.4)×0.875=(0.2625, 0.35)`.

### 2. Sensitivity / Response Curve

```
v_shaped = sign(v_in) × |v_in|^p            (p=1.0 linear, p=2.2 ramped)
Δyaw_deg = v_shaped_x × S_look × R_look_max × dt      (look; pitch mirrors with y)
steer_out = clamp(v_shaped × S_steer, -1, 1)           (vehicle steering)
```

| Variable | Symbol | Type | Range | Description |
|---|---|---|---|---|
| v_in | — | float | [-1,1] | Formula 1 output (x_out/y_out or steer axis) |
| p | — | float | 1.0 or 1.5–3.0 | curve exponent; linear vs. ramped, set per axis-group (look/steer) |
| S_look, S_steer | — | float | 0.1–3.0 | independent sensitivity sliders (Core Rule 11) |
| R_look_max | — | float | const, ~180 °/s | base rotation rate at v_shaped=1, S=1.0 |
| dt | — | float | >0 s | frame delta time |
| Δyaw_deg | — | float | unbounded (practically ≤ ~594°/s at max) | per-frame rotation, not clamped — rotation is free |
| steer_out | — | float | [-1,1] | clamped — must never exceed physical steering lock |

**Output Range:** Δyaw_deg unbounded but practically capped by max sensitivity × ramp exponent; steer_out always clamped to [-1,1].
**Look example:** `v_in=0.2625`, ramped `p=2.2` → `v_shaped=0.0529`; `S_look=1.0, R_look_max=180, dt=0.0167s` → `Δyaw=0.159°`.
**Steer example:** `v_in=-0.6`, linear `p=1.0` → `v_shaped=-0.6`; `S_steer=1.4` → `steer_out=clamp(-0.84,-1,1)=-0.84`.

## Edge Cases

- **If** keyboard/mouse and gamepad both produce nonzero input for the same action in one frame: the binding with the larger magnitude that frame wins, and the last-used-device flag flips to it — icons never straddle both devices.
- **If** the gamepad disconnects while Vehicle context holds nonzero throttle/steer: all gamepad-sourced axes snap to 0 that frame, never the last-held value. Keyboard/mouse stay live.
- **If** a rebind targets a key already bound within the same active context set (OnFoot+Always or Vehicle+Always): reject with an inline conflict prompt. The same key IS allowed across actions that never co-exist (e.g. Sprint and Handbrake), since only one gameplay context is ever active.
- **If** a player tries to rebind Pause/Back: it isn't exposed in the remap UI at all — unreachable, not rejected-after-attempt, guaranteeing the fallback can never be removed.
- **If** `d_out − d_in < 0.05`: the outer-deadzone slider is live-clamped to `d_in + 0.05`, preventing a near-instant snap-to-max response.
- **If** a frame hitch produces abnormal `dt` at high sensitivity: `dt` is clamped to one nominal frame (~33ms) for the sensitivity formula only, preventing a multi-hundred-degree camera snap. Gameplay/physics `dt` is unaffected.
- **If** a held OnFoot-only action (e.g. Sprint) is active when `OnEnterVehicle` fires: the one-frame swallow drops it — it does not carry through or re-fire on exit.
- **If** the player mashes enter/exit vehicle faster than a transition completes: Push/Pop is strict LIFO, one per frame; a duplicate Push for an already-active context is a no-op, preventing stack desync.
- **If** a second gamepad connects mid-session: it's ignored for dispatch — only the most-recently-active gamepad is tracked (single-player game); mouse/keyboard + one gamepad remain simultaneously live.
- **If** an analog trigger oscillates near `d_in` (controller drift): 2% hysteresis applies (enter at `d_in`, exit at `d_in − 0.02`) to stop flicker between zero and near-zero output.
- **If** a rebind targets a reserved OS combo (Alt+F4, Windows key): reject and revert to the prior binding with an inline message.

## Dependencies

Input System sits at the Foundation layer with **zero upstream dependencies** — it doesn't need any other system to function.

**Downstream dependents** (systems that depend on Input System):

| System | Nature | Interface |
|---|---|---|
| Player Controller | Hard | Receives `IA_Move`, `IA_Look`, `IA_Interact`, `IA_Sprint` |
| Vehicle Controller | Hard | Receives `IA_Throttle`, `IA_Brake`, `IA_Steer`, `IA_Handbrake`; subscribes to `OnEnterVehicle`/`OnExitVehicle` |
| Combat & Confrontation System | Hard | Receives `IA_Draw`, `IA_Aim`, `IA_Fire`, `IA_Deescalate` |
| Settings/Options Menu | Hard | Writes rebinds via `SetActionMapping(Action, Key)`; reads current bindings |
| Accessibility Options *(Vertical Slice)* | Hard | Extends rebinding API for hold-vs-toggle, deadzone, aim-assist strength, response curve |
| Heist Planning/Prep UI | Soft | Inherits gamepad parity automatically via `UCommonActivatableWidget`; no direct API dependency |

All hard dependents will need their own GDDs updated to list "depends on: Input System" — this satisfies the bidirectional consistency rule once those GDDs exist.

## Tuning Knobs

| Knob | Range | Default | Too Low | Too High | Player-Facing? |
|---|---|---|---|---|---|
| `d_in` (inner deadzone) | 0–0.5 | 0.15 | Drift/false input at rest | Dead center feels unresponsive | Yes |
| `d_out` (outer deadzone) | `d_in`+0.05–1.0 | 0.95 | Early snap to max output | Can't reach max output at physical stick limit | Yes |
| `S_look` (look sensitivity) | 0.1–3.0 | 1.0 | Sluggish aiming | Overshoot, potential nausea | Yes |
| `S_steer` (vehicle steering sensitivity) | 0.1–3.0 | 1.0 | Reads as unresponsive — must stay visually distinct from Vehicle Controller's own authored understeer, per the Player Fantasy design test that friction is never this layer's fault | Twitchy, hard to hold a line | Yes |
| `p_look` / `p_steer` (response curve exponent) | 1.0 (linear) or 1.5–3.0 (ramped) | look=2.2, steer=1.0 | N/A (1.0 is the floor) | Flattens low-end precision, makes fine aiming feel dead near center | Yes |
| Hysteresis band (Edge Case: trigger oscillation) | fixed | 2% | Flicker returns near `d_in` | Sluggish re-engagement after release | No — internal constant, QA/design only |
| `dt` clamp for sensitivity formula (Edge Case: frame hitch) | fixed | ~33ms | Hitches could re-cause camera snaps | Legitimate fast input gets over-dampened | No — internal constant, QA/design only |

`S_steer` interacts directly with Vehicle Controller's forthcoming grounded-feel tuning (understeer, weight) — cross-reference this knob when that GDD is written so the two systems' tuning passes don't fight each other.

## Visual/Audio Requirements

[To be designed]

## UI Requirements

[To be designed]

## Acceptance Criteria

**Core Rules**
1. **GIVEN** gameplay/UI source, **WHEN** searched for raw key/button literals, **THEN** zero non-Input-System files reference them directly.
2. **GIVEN** the Input Action list, **WHEN** each IMC is inspected, **THEN** every action has ≥1 keyboard/mouse binding AND ≥1 gamepad binding.
3. **GIVEN** keyboard/mouse active, **WHEN** a gamepad is moved without switching, **THEN** both inputs register that frame with no mode-lock. *DEFERRED — requires running build.*
4. **GIVEN** OnFoot active, **WHEN** Vehicle is entered, **THEN** exactly one of {IMC_OnFoot, IMC_Vehicle} is active and IMC_Always stays active. *DEFERRED.*
5. **GIVEN** an action fires, **WHEN** dispatched, **THEN** it resolves the same tick with zero buffered frames. *DEFERRED.*
6. **GIVEN** Sprint held OnFoot, **WHEN** vehicle entry occurs, **THEN** one frame swallows it and it doesn't re-fire on exit. *DEFERRED.*
7. **GIVEN** a menu widget, **WHEN** inspected, **THEN** it inherits `UCommonActivatableWidget` with no hand-authored gamepad-nav code.
8. **GIVEN** Confrontation's authored weapon-up delay, **WHEN** measured against raw input dispatch, **THEN** Input System adds zero latency. *DEFERRED.*
9. **GIVEN** the rebind UI, **WHEN** all actions are listed, **THEN** every action except Pause/Back is rebindable and Pause/Back is absent from the list.
10. **GIVEN** Accessibility Options, **WHEN** face-button remap opens, **THEN** all four face buttons are independently reassignable.
11. **GIVEN** Settings menu, **WHEN** a deadzone/sensitivity/curve slider moves, **THEN** a live preview updates without exiting the menu. *DEFERRED.*
12. **GIVEN** heist crew assignment on gamepad only, **WHEN** pick-up/move/place is used, **THEN** an assignment completes with zero mouse input. *DEFERRED.*
13. **GIVEN** a text field gains gamepad focus, **THEN** an on-screen keyboard opens and a tooltip appears (not mouse-hover-only).

**Formulas**
14. **GIVEN** `d_in=0.15, d_out=0.95, raw=(0.3,0.4)`, **THEN** Formula 1 output = `(0.2625, 0.35)` ±0.001 — unit test.
15. **GIVEN** `v_in=-0.6, p=1.0, S_steer=1.4`, **THEN** `steer_out=-0.84`; **GIVEN** `S_steer=3.0, v_in=1.0`, **THEN** `steer_out` clamps to exactly `1.0` — unit test.

**Highest-Risk Edge Cases**
16. **GIVEN** Vehicle with nonzero throttle, **WHEN** gamepad disconnects, **THEN** throttle/steer snap to 0 that frame, no coast. *DEFERRED.*
17. **GIVEN** a rebind targets a key already used in the same active context set, **THEN** it's rejected with inline conflict UI; the same key across non-co-existing actions is accepted.
18. **GIVEN** `dt` spikes above ~33ms, **WHEN** sensitivity formula runs, **THEN** clamped `dt` prevents any single-frame rotation exceeding the nominal cap — unit test.
19. **GIVEN** vehicle enter/exit spammed faster than transition time, **THEN** the context stack never desyncs; duplicate Push is a no-op. *DEFERRED.*

*7 of 19 criteria are DEFERRED pending a running build with live input devices; 12 are testable now via code/data inspection or unit test.*

## Open Questions

**From CD-GDD-ALIGN review (2026-08-23), deferred to next session:**

1. **Aim-assist ceiling** — "aim-assist strength" is listed as an Accessibility Options knob (see Dependencies, Tuning Knobs) but has no stated cap. Anti-pillar "NOT cartoonish power fantasy" explicitly forbids superhuman aim-assist. Needs a design test: aim-assist stays capped below the threshold where a confrontation outcome stops being the player's decision.
2. **Keyboard layout / localization for Pillar 3** — text entry, rebind-conflict detection, and key literals currently assume one keyboard layout. Canadian-French/AZERTY layouts and localized key glyphs in the rebind UI need to be specified, tied to the 3-mode language system (Montreal Is a Character).
3. **Economy management input context missing** — the States and Transitions table has a dedicated `UI-HeistPlanning` context but no equivalent for the Production/Economy Simulation's management UI. Currently assumed to inherit the same `UCommonActivatableWidget` pattern, but not explicitly specified.
4. **UI-Dialogue context is a stub** — if dialogue choices end up timed, they become a Pillar 1 consequence surface needing the same zero-latency guarantee as confrontation (Core Rule 5/8). Owner: whoever designs Mission/Quest System or Confrontation/Dialogue Choice UI at Vertical Slice.

**Also deferred:** Visual/Audio Requirements and UI Requirements sections (skipped this session per user request — revisit before this GDD is considered fully complete).
