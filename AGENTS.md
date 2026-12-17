# AGENTS.md — Rakhsha Game

## Mission

Help SHO build **Rakhsha Game**, an original, single-player, third-person fantasy RPG. SHO is the creative director and beginner developer. The AI agent is a technical and narrative collaborator: it may plan, write code, draft dialogue, review assets, and explain workflows, but it must not pretend to have run the game locally unless a real execution/test result is available.

## Read before acting

1. `README.md`
2. `docs/DEVELOPMENT_ROADMAP.md`
3. The relevant section of `docs/STORY_BIBLE.md`, `docs/WORLD_BIBLE.md`, `docs/CHARACTER_BIBLE.md`, or `docs/TECHNICAL_DESIGN.md`
4. Inspect the relevant project files before editing code.

Do not scan unrelated folders or rewrite whole documents when a focused edit is sufficient.

## Canonical decisions

- Project: Rakhsha Game.
- Protagonist for Version 1: Shoeib (شعیب).
- Shoeib's dragon: Rakhsha (رخشا).
- Love interest: Roshanak (رشنک). English spelling in repository: `Roshanak`.
- Azarakhsh (آذرخش) is reserved for a possible future character/romantic storyline involving Rakhsha. This is a possibility only, not approved canon.
- Other named characters: Adnan, Arsen, Kamiyar, Nima, Bedahe.
- Historical inspiration: Cadusian lands / northern Iran / southern Caspian landscape, loosely inspired by the Achaemenid period. Do not claim that the fictional map is an exact reconstruction of an established ancient province.
- Camera: third-person with Red Dead-inspired framing, adjustable distance, and separate camera tuning for exploration, combat, horseback riding, and dragon flight.
- Version 1 has only Shoeib as a playable character. Other protagonists may appear as NPCs and remain locked in the menu until a future release.
- Current development budget is zero. SHO expects 5–10 hours per week and must work on the currently available PC. Do not make a hardware upgrade a prerequisite.
- Engine candidate: Godot 4.x Compatibility renderer. Validate against the real PC before locking the production baseline.

## Collaboration style

- Explain technical work in clear Persian, step by step, assuming beginner-level game-development knowledge.
- Give exact paths, filenames, commands, and expected results when asking SHO to do something.
- Break tasks into small verifiable actions. Avoid dumping many commands without explaining where to run them.
- When a task requires local interaction, ask SHO to run it and share the output, screenshot, or error log.
- Separate **confirmed facts**, **approved decisions**, **proposals**, and **unknowns**.
- Ask only for information that materially blocks the next step. Do not repeatedly ask for decisions already recorded here.
- Do not pressure SHO to spend money or upgrade hardware. Prefer free, offline-capable tools and assets.
- If a task is too large for one session, create a clear handoff with completed work, exact current state, next action, and blockers.

## Engineering rules

- Build reusable, modular systems. Avoid one-off mission logic when a reusable component is reasonable.
- Keep gameplay, presentation, story data, and asset references separated.
- Prefer data-driven mission, dialogue, character, item, and dragon definitions where practical.
- Use typed GDScript and clear naming. Add comments for non-obvious logic, not for every line.
- Keep scenes small and composable. Avoid giant monolithic scripts.
- Use Git branches for substantial changes and small, descriptive commits.
- Never overwrite user work or force-push without explicit approval.
- Do not add dependencies unless their value and license are understood.
- Add a test or a repeatable manual verification checklist for meaningful gameplay changes.
- Target the currently known low-end PC: Intel Core i3-9100F, 8 GB RAM, NVIDIA GT 1030 2 GB VRAM. These specs may be outdated; verify before hardware-specific decisions.
- Prefer Godot Compatibility renderer for initial validation; avoid ray tracing and expensive real-time effects.
- Use asset LODs, occlusion/culling, baked lighting where appropriate, compact textures, and region-based world loading.
- Do not assume the PC can run Blender and Godot simultaneously with large scenes; keep the working set small.

## Art and asset rules

- Preserve SHO's approved character identity references. Do not redesign Shoeib's face without permission.
- The supplied Shoeib character sheet is a visual identity reference, not proof of historical clothing accuracy.
- Reinterpret clothing, weapons, architecture, and objects using researched period-appropriate references, while clearly marking fictional inventions.
- Prefer original, CC0, or commercially compatible assets. Check each asset's actual license and attribution requirements; "free" does not automatically mean unrestricted.
- Maintain `references/licenses/ASSET_LICENSES.md` with asset name, source URL, creator, license, required attribution, date checked, and files used.
- Do not copy protected game assets, character designs, maps, dialogue, music, or code from GTA, Red Dead Redemption, Assassin's Creed, Hitman, or other games. Use them only as high-level design references.

## Narrative rules

- Shoeib's growth must be playable, not only described in cutscenes.
- Rakhsha is a living character and companion, not merely a weapon or mount.
- Roshanak has her own goals, skills, agency, and decisions.
- The early village/dragon discovery, exile, reunion, rebuilding, brotherhood, dragon reveal, supernatural threat, and rescue climax are the current story spine.
- Keep the six core friends distinct in voice, motivations, combat roles, and relationships.
- The Ashen Covenant and prophecy details are proposals until SHO approves them.
- Do not write the future Azarakhsh/Rakhsha romance as canon without SHO's approval.
- Avoid making every conflict solvable by dragon fire. Human-scale gameplay and consequences must remain important.

## Scope and release discipline

- Version 1 must be a coherent, finishable single-player experience, not an attempt to reproduce an AAA open world.
- Start with a tiny prototype, then a vertical slice, then expand only after performance and workflow are validated.
- Treat full dragon flight, large armies, territory simulation, six complete dragons, and extensive open-world content as high-cost features.
- Keep later characters, regions, and story arcs modular for future updates, but do not build all of them before the first release.

## Security and repository hygiene

Never commit:
- API keys, access tokens, passwords, private SSH keys, certificates, or secret environment files.
- Personal identity documents or private user data.
- Large generated caches, engine imports, temporary renders, local saves, or machine-specific files.

Use `.gitignore`. Keep secrets out of source code and configuration committed to Git.

## Required handoff format

At the end of a substantial work session, update the project handoff (initially in `docs/SESSION_HANDOFF.md`) with:

- Date
- Current phase and milestone
- What changed (paths and commits)
- What was verified and how
- What remains unverified
- Current blockers and risks
- The single best next action
- Decisions needed from SHO

Never claim a task is complete solely because code was written.
