# ForgeSync

ForgeSync is a planned Windows desktop application that keeps a user's owned Bambu filament collection available in HueForge. It enriches matching filaments with the highest-voted transmission distance (TD) values published by the 3DFilamentProfiles community.

> [!IMPORTANT]
> Bambu is always the source of truth. ForgeSync derives the HueForge Personal Library from the user's Bambu filament collection; it does not treat HueForge or 3DFilamentProfiles as authoritative inventory sources.

## Project status

ForgeSync is in discovery and design. No application implementation exists yet.

The first milestone is to understand and document:

- the local Bambu filament file format and its ownership semantics;
- the HueForge Personal Library JSON format;
- safe read, mapping, validation, backup, and write behaviour;
- representative fixtures and compatibility risks.

See the [roadmap](docs/ROADMAP.md) for the planned delivery sequence.

## Intended workflow

1. Read the user's locally available Bambu filament collection.
2. Normalise filament identity without changing the Bambu source.
3. Match owned filaments to entries from 3DFilamentProfiles.
4. Select the highest-voted valid TD value for each confident match.
5. Preview additions, updates, ambiguities, and skipped items.
6. Back up and safely update the HueForge Personal Library JSON.
7. Report the outcome and retain enough detail to diagnose problems.

Ambiguous matches must require user review. A missing or uncertain TD value must never be invented.

## Documentation

- [Vision](docs/VISION.md) — purpose, principles, users, and success measures
- [Requirements](docs/REQUIREMENTS.md) — functional and quality requirements
- [Architecture](docs/ARCHITECTURE.md) — proposed boundaries, data flow, and safety model
- [Roadmap](docs/ROADMAP.md) — milestones and exit criteria

## Contributing

The project is currently focused on evidence-led format discovery. Contributions are welcome when they provide legally shareable, redacted examples; reproducible observations; format notes; test cases; or design feedback.

Do not commit personal data, account identifiers, access tokens, proprietary application files, or unredacted local libraries. Any sample fixture should be synthetic or explicitly sanitised.

Before implementation begins, contribution guidance, a code of conduct, security reporting instructions, and the project's licence will be added. Until a licence is present, copyright remains with the repository owner and no licence to use, modify, or redistribute the project is granted.

## Independence and trademarks

ForgeSync is an independent community project. It is not affiliated with, endorsed by, or sponsored by Bambu Lab, HueForge, or 3DFilamentProfiles. Product names and trademarks belong to their respective owners.
