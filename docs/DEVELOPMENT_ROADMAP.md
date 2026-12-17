# DEVELOPMENT ROADMAP — FROM ZERO TO VERSION 1

**Current phase:** Pre-production / repository bootstrap  
**Time budget:** approximately 5–10 hours per week  
**Cash budget:** zero for now  
**Known PC baseline:** Intel Core i3-9100F, 8 GB RAM, NVIDIA GT 1030 2 GB VRAM, Windows 10 Pro. Verify before performance decisions.

## 1. What "Version 1" means

The full concept described by SHO is larger than a sensible first project for a beginner working part-time on low-end hardware. Therefore the first commercial/presentable release should be a **contained open-zone action-adventure**, not an AAA-scale open world.

Recommended Version 1 target:
- One compact region inspired by the Cadusian/northern Iranian landscape.
- A few connected biomes: forest, river valley, mountain pass, small settlement, cave, and one main stronghold.
- Shoeib as the only playable character.
- Core friends as important NPCs.
- Rakhsha as the one fully implemented dragon.
- A complete, coherent story arc ending with Roshanak's rescue.
- A limited but polished set of main missions and optional activities.
- Third-person camera with adjustable distance.
- Keyboard/mouse and gamepad support.
- Local save system; offline single-player.
- No live service, multiplayer, dedicated server, or online database.

A 2–4 hour polished story is a possible first-release target only after the prototype proves the workflow. It is not guaranteed and may need to be shortened.

## 2. Development principles

1. Prototype before producing final assets.
2. Use placeholders until the gameplay works.
3. Test the actual PC early, especially memory and GPU limits.
4. Use free tools and assets with verified licenses.
5. Do not purchase assets, subscriptions, cloud compute, or hardware without SHO's explicit approval.
6. Build reusable systems and data-driven content.
7. Keep each milestone playable.
8. Do not start a large feature before its dependencies are proven.
9. Keep scope adjustable. A smaller finished game is better than a huge unfinished one.

## 3. Milestone roadmap

### M0 — Repository and workstation baseline
**Goal:** a clean, documented project and verified development environment.

Tasks:
- Install Godot 4.x stable and create a Compatibility-renderer test project.
- Install Git and VS Code.
- Confirm free disk space and current PC specifications.
- Record Godot version, GPU driver, and project settings.
- Run a blank 3D scene and monitor editor/game performance.
- Establish a Git workflow and backup routine.

Exit criteria:
- Project opens and runs locally.
- First commit exists.
- No paid tools or services required.

### M1 — Third-person movement prototype
**Goal:** control a placeholder Shoeib in a small test area.

Tasks:
- Character controller: walk, run, jump, crouch.
- Camera orbit and adjustable follow distance.
- Collision, slopes, gravity, and fall recovery.
- Basic keyboard/mouse input.
- Basic gamepad mapping.
- Pause menu and settings shell.

Exit criteria:
- Stable movement and camera at the target resolution.
- No persistent camera clipping or major physics defects.

### M2 — Small forest environment
**Goal:** create the first recognizable northern forest test map.

Tasks:
- Greybox terrain with slopes, path, river, and cave.
- Add a limited number of optimized trees, rocks, and ground materials.
- Add water only after frame-rate testing.
- Add basic sky, fog, and time-of-day lighting.
- Use placeholder assets where needed.
- Test culling and LOD strategy.

Exit criteria:
- A compact environment can be explored without unacceptable stutter.
- Scene remains editable on the current PC.

### M3 — Interaction and first story beat
**Goal:** implement the cave and egg discovery.

Tasks:
- Interaction system.
- Trigger volumes and mission state.
- Basic dialogue UI.
- Camera rails / scripted camera transitions.
- Dragon egg prop and hatchling placeholder.
- One short in-engine cutscene.

Exit criteria:
- Player can enter the cave, trigger the scene, and regain control.
- Mission state survives a save/load test.

### M4 — Core combat prototype
**Goal:** prove the most important human-scale combat.

Tasks:
- Melee attack, block/dodge, hit reactions, health.
- Bow aiming, draw, release, arrow projectile, hit detection.
- Target practice and basic enemy.
- Weapon switching and ammunition.
- Initial Hunter's Focus test.
- Combat camera tuning.

Exit criteria:
- One short combat encounter is playable and understandable.
- Controls work with keyboard/mouse; gamepad parity is tested.

### M5 — Stealth and basic AI
**Goal:** prove infiltration and escape.

Tasks:
- Enemy perception: sight, hearing, search, alert, combat.
- Cover and crouch behavior.
- Detection meter or readable awareness feedback.
- Silent takedown prototype.
- Patrol routes and reset behavior.
- One small stealth encounter.

Exit criteria:
- Player can complete an encounter by stealth or combat.
- AI does not become stuck in common test paths.

### M6 — Rakhsha bond and care
**Goal:** make Rakhsha a character, not a cosmetic pet.

Tasks:
- Hatchling companion follow/idle behavior.
- Feeding and trust state.
- Basic animation states and audio placeholders.
- Growth stages represented with separate models or scalable rigs only if performance permits.
- Bond Pulse ability prototype.
- Save/load dragon state.

Exit criteria:
- Rakhsha follows and reacts reliably.
- Care loop is meaningful but not tedious.
- Bond Pulse is limited and readable.

### M7 — Story vertical slice
**Goal:** a polished 10–20 minute segment demonstrating the game's identity.

Included content:
- Opening village introduction (compressed).
- Shoeib and Adnan hunt.
- Cave and hatching.
- Fish-gathering tutorial.
- Betrayal and escape.
- One small forest area with polished lighting, sound, UI, and dialogue.

Exit criteria:
- A new player can complete the slice without developer instructions.
- Performance, controls, story clarity, and visual direction are reviewed.
- SHO explicitly approves the direction before content production expands.

### M8 — Mission framework and survivor hub
**Goal:** reusable mission, dialogue, save, and settlement systems.

Tasks:
- Data-driven mission objectives and prerequisites.
- Dialogue branching where it matters.
- Mission journal and map markers.
- Local save slots and checkpoint logic.
- Basic settlement hub and resource counters.
- NPC interaction and companion follow behavior.

Exit criteria:
- Multiple missions can be authored without custom code for every step.
- Save/load does not break mission state.

### M9 — Archery, traversal, horse, and leadership
**Goal:** build the middle-game progression.

Tasks:
- Archery progression and target challenges.
- Climbing/traversal limited to designed routes.
- Horse mount/dismount and basic riding.
- Hunting and resource collection.
- Settlement upgrades and supply missions.
- Small allied patrols / simple squad commands.

Exit criteria:
- One complete loop: explore → gather → return → improve the refuge.
- Horse control feels reliable.

### M10 — Main story production
**Goal:** implement a carefully scoped version of Acts II–V.

Tasks:
- Survivor search and reunion.
- Rebuilding missions.
- Roshanak introduction and personal quest.
- Brotherhood scene.
- Reclaiming the stronghold.
- Supernatural enemy reveal.
- Limited dragon-flight section and rescue finale.

Scope gate:
- Do not implement five fully playable dragons or large aerial battles unless the earlier vertical slice and performance budget allow them.

### M11 — Art, audio, accessibility, and optimization
**Goal:** bring consistency and stability.

Tasks:
- Replace only the most visible placeholders with final-quality assets.
- Finalize Shoeib and Rakhsha models/animations.
- Add licensed music, sound effects, ambience, and voice work as feasible.
- Add subtitles, remappable controls, sensitivity settings, and readable UI.
- Profile frame time, RAM, VRAM, loading, and save reliability.
- Add graphics presets suitable for low-end PCs.

### M12 — Release candidate
**Goal:** deliver a stable, presentable Version 1.

Tasks:
- Full playthrough and bug triage.
- Test fresh install and save migration.
- Check all asset licenses and credits.
- Create Windows build.
- Prepare screenshots, trailer capture, store description, and credits.
- Tag release and archive source/build.

Exit criteria:
- No known critical blockers.
- Full main story can be completed.
- Save/load and controls verified.
- All shipped third-party assets have documented rights.

## 4. First 12 weeks — realistic part-time starter plan

This is a flexible learning plan, not a deadline promise.

| Period | Focus | Deliverable |
|---|---|---|
| Weeks 1–2 | Install tools, verify hardware, learn Godot editor | Empty 3D project runs |
| Weeks 3–4 | Basic third-person movement and camera | Placeholder Shoeib moves |
| Weeks 5–6 | Terrain, collision, small forest greybox | Walkable test forest |
| Weeks 7–8 | Interaction, cave, egg, dialogue trigger | First story beat |
| Weeks 9–10 | Simple bow and target practice | First playable mechanic |
| Weeks 11–12 | Hatchling placeholder, basic cutscene, save | Tiny prototype build |

At 5–10 hours/week, these 12 weeks represent approximately 60–120 hours. If learning or hardware issues take longer, extend the schedule rather than skipping tests.

## 5. Time estimate for the complete intended first release

SHO's full concept includes a large region, many story missions, stealth, melee, archery, horse riding, dragon care, dragon flight, AI, settlement rebuilding, territory conflict, several companion arcs, cinematic sequences, and a supernatural finale.

That is a substantial game. For one beginner working 5–10 hours/week on the current PC, with AI assistance and free licensed assets:

- **First movement prototype:** roughly 2–4 months.
- **First story prototype (forest, cave, egg, hatch):** roughly 4–8 months.
- **Presentable vertical slice:** roughly 9–18 months.
- **A tightly scoped, polished 2–4 hour Version 1:** likely several years of part-time work; a planning range of **4–7 years** is more honest than promising one year.
- **The full ambitious version described in the original concept:** could take much longer, especially if custom character art, animation, full dragon flight, large-scale battles, and extensive cinematic content are required.

These are planning estimates, not guarantees. The first vertical slice will provide much better evidence for a revised schedule.

A small experienced team joining later can change the schedule substantially, but only after the project has a stable prototype, clear pipeline, and documented scope.

## 6. What SHO must do

### Now
- Install Godot 4.x stable, Git, and VS Code.
- Do not install large asset packs yet.
- Share Godot version, current GPU driver, free disk space, and any installation errors.
- Keep this repository synced and maintain a second backup of the project.

### During development
- Run each test build.
- Send screenshots, error logs, and performance observations.
- Approve or reject art/story directions.
- Provide real northern Iran reference photos when ready.
- Do not spend money or upgrade hardware unless independently decided.

## 7. Definition of "presentable"

A build is not presentable merely because it launches. It should include:
- A coherent 10–20 minute vertical slice (first gate).
- A clear visual identity.
- Responsive controls and camera.
- At least one complete gameplay loop.
- Dialogue/cutscene delivery.
- Basic save/load.
- No critical progression blockers.
- A repeatable Windows build process.

The full Version 1 release has a broader definition and must be scoped after the vertical slice.
