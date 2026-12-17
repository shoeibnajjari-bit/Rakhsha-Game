# TECHNICAL DESIGN — RAKHSHA GAME

**Status:** Initial proposal. Engine and renderer must pass a local performance test before the project is committed to a production pipeline.

## 1. Target

- Windows PC first.
- Offline single-player.
- Keyboard/mouse and gamepad.
- Local save files.
- No dedicated server or online database.
- Expandable content architecture for later regions and characters.

## 2. Engine recommendation

**Godot 4.x stable + Compatibility renderer** is the current recommendation because the known PC has a GT 1030 2 GB GPU and 8 GB RAM.

Do not assume compatibility or acceptable performance until a real test scene runs on SHO's machine. Record exact Godot version and graphics driver.

Avoid committing to Unreal Engine 5 or expensive rendering features on the current hardware.

## 3. Proposed project layout

The Godot project will be placed in `game/` once M0 is complete.

```
game/
├── project.godot
├── scenes/
│   ├── bootstrap/
│   ├── player/
│   ├── world/
│   ├── characters/
│   ├── creatures/
│   ├── missions/
│   ├── ui/
│   └── cinematics/
├── scripts/
│   ├── core/
│   ├── player/
│   ├── camera/
│   ├── combat/
│   ├── archery/
│   ├── stealth/
│   ├── ai/
│   ├── dragon/
│   ├── horse/
│   ├── missions/
│   ├── dialogue/
│   └── save/
├── data/
│   ├── characters/
│   ├── items/
│   ├── missions/
│   └── dialogue/
└── addons/
```

Keep reusable assets outside the engine project in the repository's `assets/` directory where practical; import final game assets into `game/` through a documented pipeline.

## 4. Core architecture

Recommended high-level systems:
- Game bootstrap and scene transitions.
- Input abstraction and remappable actions.
- Third-person character controller.
- Camera rig with separate tuning profiles.
- Interaction system.
- Combat and damage components.
- Bow/arrow projectile system.
- Enemy perception and AI state machine.
- Stealth detection and takedown system.
- Mission state machine / data-driven objectives.
- Dialogue and subtitle system.
- Companion/dragon state and bonding.
- Horse mount/riding.
- Dragon flight controller.
- Local save slots and checkpoint system.
- UI, map, journal, inventory, settings.

Do not implement all systems at once. Add them only as roadmap milestones require them.

## 5. Camera design

Default to a close third-person follow camera inspired by the general framing of cinematic western action-adventure games, without copying proprietary code or exact UI.

Camera profiles:
- Exploration: standard follow distance, broad environmental visibility.
- Combat: tighter shoulder framing and aim offset.
- Horse: wider follow camera with turn anticipation.
- Dragon: wider aerial framing and adjustable pitch.
- Cinematic: authored camera paths and cuts.

Player settings:
- Camera distance slider.
- Horizontal/vertical sensitivity.
- Invert Y option.
- Aim sensitivity.
- Optional camera shake toggle/intensity.

## 6. Initial input map proposal

| Action | Keyboard/mouse | Gamepad |
|---|---|---|
| Move | WASD | Left stick |
| Look | Mouse | Right stick |
| Aim | Right mouse | LT / L2 |
| Attack / shoot | Left mouse | RT / R2 |
| Sprint | Shift | L3 or configured button |
| Jump / climb | Space | A / Cross |
| Crouch / stealth | Ctrl | B / Circle |
| Interact | E | X / Square |
| Weapon wheel | Tab | LB / L1 |
| Special ability | Q | Y / Triangle |
| Horse whistle | H | D-pad down |
| Dragon call | G | D-pad up |
| Map | M | View / Touchpad |
| Pause | Esc | Menu / Options |

These bindings are provisional and must be configurable. Avoid hard-coding controls into gameplay scripts.

## 7. Performance budget and art constraints

Known baseline:
- CPU: Intel Core i3-9100F (4 cores / 4 threads).
- RAM: 8 GB.
- GPU: NVIDIA GeForce GT 1030 2 GB VRAM.
- OS: Windows 10 Pro 64-bit.

Initial constraints:
- Compatibility renderer.
- No ray tracing.
- Conservative real-time shadow count and distance.
- Small test scenes and limited active NPCs.
- Texture sizes chosen per asset importance; avoid blanket high-resolution textures.
- LODs for trees, rocks, and distant props.
- Occlusion/culling and region-based loading.
- Baked or simplified lighting where appropriate.
- Avoid heavy post-processing and particle effects.
- Profile on the actual PC after every major environment change.

Do not promise a specific FPS until measured.

## 8. Asset pipeline

1. Concept/reference and license check.
2. Blockout or placeholder.
3. Blender model / material / UV / LOD.
4. Rig and animation if needed.
5. Export to a Godot-supported format (prefer a tested glTF workflow).
6. Import and configure collision, materials, and LOD.
7. Test performance and visual quality.
8. Record source and license.

## 9. Cinematic pipeline

Prefer in-engine cutscenes:
- Timeline/state-driven sequences.
- Camera paths and shot changes.
- Character animation and facial animation only where feasible.
- Dialogue, subtitles, sound, and music cues.
- Player control handoff at defined points.
- Skip option for replayable scenes where appropriate.

Do not render every cutscene as a separate video. In-engine scenes are easier to localize, revise, and keep visually consistent with gameplay.

## 10. Save system

Use local save slots. Save:
- Player position and safe checkpoint.
- Health/stamina and progression.
- Inventory and equipment.
- Mission states and objective flags.
- NPC/settlement state where required.
- Rakhsha's growth, trust, and unlocked abilities.
- Settings separately from gameplay progress.

Use versioned save data so future game updates can migrate older saves safely.

## 11. Quality and test gates

- Every milestone must run locally.
- Test fresh launch, pause/resume, scene transition, and save/load.
- Keep a manual test checklist in `tests/`.
- Capture performance observations from the target PC.
- Track known issues instead of silently ignoring them.
- A feature is not "done" until tested in a build, not merely written.

## 12. Risks and unresolved decisions

- Godot version and renderer compatibility with current GPU driver.
- Exact current disk space and GPU driver.
- Whether the PC can run Blender and Godot simultaneously.
- Character/dragon asset quality achievable without paid tools.
- Gamepad availability and target controller layout.
- Final world scale and mission count.
- Final first-release runtime and distribution target.
