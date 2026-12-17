# RAKHSHA GAME

An original third-person, single-player open-world fantasy RPG inspired by the landscapes and ancient cultures of northern Iran, especially the historical Cadusian region.

> **Project status:** Pre-production / design baseline. No playable game has been implemented yet.
>
> **Current constraint:** Development must begin on SHO's existing PC with no upgrade budget. Available time is approximately 5–10 hours per week. Scope and milestones must respect this constraint.

## Canonical decisions

- **Project name:** Rakhsha Game
- **Playable protagonist in Version 1:** Shoeib
- **Shoeib's dragon:** Rakhsha (رخشا), female
- **Shoeib's love interest:** Roshanak (رشنک); English spelling in this repository: `Roshanak`
- **Reserved future character/name:** Azarakhsh (آذرخش), potentially connected to Rakhsha in a later installment; not canon yet.
- **Historical inspiration:** Cadusian lands and the southern Caspian / northern Iranian landscape, loosely inspired by the Achaemenid era. The story is fictional and avoids direct royal or imperial politics in Version 1.
- **Camera:** Third-person, Red Dead-inspired framing, adjustable distance, with dedicated exploration/combat/horse/dragon camera behavior.
- **Platform:** Windows PC first; keyboard/mouse and gamepad support are planned.
- **Engine direction:** Godot 4.x, Compatibility renderer, subject to a hardware test before committing to production.

## Start here

1. [Story Bible](docs/STORY_BIBLE.md) — narrative premise, cast, five-act structure, mission outline, and ending.
2. [Development Roadmap](docs/DEVELOPMENT_ROADMAP.md) — staged plan from zero to a presentable first release, including time estimates.
3. [World Bible](docs/WORLD_BIBLE.md) — setting, geography, history, culture, and research rules.
4. [Character Bible](docs/CHARACTER_BIBLE.md) — canonical cast and dragon design principles.
5. [Technical Design](docs/TECHNICAL_DESIGN.md) — engine, architecture, performance constraints, controls, and production pipeline.
6. [AGENTS.md](AGENTS.md) — instructions for AI coding agents and future contributors.
7. [Session Handoff](docs/SESSION_HANDOFF.md) — current verified state and next action.

## Repository structure

```
Rakhsha-Game/
├── AGENTS.md
├── README.md
├── .gitignore
├── docs/
│   ├── STORY_BIBLE.md
│   ├── DEVELOPMENT_ROADMAP.md
│   ├── WORLD_BIBLE.md
│   ├── CHARACTER_BIBLE.md
│   ├── TECHNICAL_DESIGN.md
│   └── SESSION_HANDOFF.md
├── game/                 # Godot project will live here
├── assets/
│   ├── characters/
│   ├── creatures/
│   ├── environments/
│   ├── animations/
│   ├── audio/
│   ├── materials/
│   └── ui/
├── references/
│   ├── geography/
│   ├── history/
│   ├── visual/
│   └── licenses/
├── tools/
└── tests/
```

## Project rules

- Treat approved decisions as canon; clearly label proposals and unresolved questions.
- Do not silently expand Version 1 scope.
- Prefer reusable systems over mission-specific hacks.
- Keep the project playable and testable in small increments.
- Do not add paid services, paid assets, cloud GPUs, or subscriptions without SHO's explicit approval.
- Record the license and source of every third-party asset before shipping it.
- Never commit API keys, passwords, tokens, private data, or local machine secrets.
- Do not claim a feature is implemented or tested until the repository and a real test confirm it.

## Current first milestone

Create a tiny third-person forest prototype with a placeholder protagonist, a short path, a river, a cave entrance, and an interactable dragon egg. This is a learning and technical validation milestone, not a promise of final visual quality.

## How to resume in a new ChatGPT conversation

Use the project handoff prompt supplied by SHO. The assistant must read this README, AGENTS.md, and the current roadmap/handoff before proposing changes. GitHub is the source of truth for repository contents and implementation status.
