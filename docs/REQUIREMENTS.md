# Requirements

## Status and conventions

This document defines the proposed product requirements for ForgeSync. It is intentionally implementation-neutral while format discovery is incomplete.

The terms **must**, **should**, and **may** indicate required, recommended, and optional behaviour. Requirement identifiers are stable references for design, tests, issues, and release decisions.

## Assumptions requiring validation

- A local Bambu-managed data source exposes enough information to identify the user's owned filaments.
- HueForge's Personal Library is represented by JSON that can be safely read and updated while HueForge is not writing it.
- 3DFilamentProfiles exposes voting information and TD values through an access method the project is permitted to use.
- Filament identity can be matched with useful confidence from available manufacturer, material, colour, and product metadata.

Milestone 1 must confirm or revise these assumptions before implementation commitments are made.

## Functional requirements

### Source discovery and reading

- **FR-001:** ForgeSync must locate or let the user select the supported local Bambu filament source.
- **FR-002:** ForgeSync must read the Bambu source without modifying it.
- **FR-003:** ForgeSync must derive owned filament inventory only from Bambu data.
- **FR-004:** ForgeSync must detect unsupported, malformed, inaccessible, or concurrently changing Bambu data and fail with an actionable message.
- **FR-005:** ForgeSync must locate or let the user select the HueForge Personal Library JSON.
- **FR-006:** ForgeSync must validate the HueForge document before proposing or applying changes.
- **FR-007:** ForgeSync should preserve unknown HueForge fields and records that it does not own whenever the format permits lossless round-tripping.

### Profile acquisition and selection

- **FR-010:** ForgeSync must obtain TD candidates and their voting evidence from 3DFilamentProfiles through a documented, permitted interface.
- **FR-011:** ForgeSync must cache source data responsibly and expose its retrieval time.
- **FR-012:** ForgeSync must reject missing, malformed, non-numeric, or out-of-supported-range TD candidates.
- **FR-013:** For a confident filament match, ForgeSync must select the valid TD candidate with the highest vote ranking available from the source.
- **FR-014:** Tie-breaking must be deterministic, documented, and visible in the preview.
- **FR-015:** ForgeSync must not fabricate a TD value when no valid candidate exists.

### Identity matching

- **FR-020:** ForgeSync must normalise identifiers, manufacturer, product line, material, colour, and colour codes without losing the original values.
- **FR-021:** Matching must be deterministic for the same inputs and profile snapshot.
- **FR-022:** Every match must include a confidence classification and human-readable reasons.
- **FR-023:** Only matches meeting a documented high-confidence threshold may be selected automatically.
- **FR-024:** Ambiguous, conflicting, or low-confidence matches must be skipped or presented for explicit user resolution.
- **FR-025:** User-approved match overrides should be stored separately from Bambu data and be revocable.

### Planning and synchronisation

- **FR-030:** ForgeSync must compute a change plan before writing.
- **FR-031:** The plan must distinguish additions, TD updates, unchanged records, ambiguous matches, missing profiles, and validation failures.
- **FR-032:** The user must be able to preview the source identity, target record, selected TD value, supporting vote evidence, and intended action.
- **FR-033:** ForgeSync must require explicit confirmation before changing the HueForge library.
- **FR-034:** A sync must not add filaments that are absent from the Bambu owned collection.
- **FR-035:** Removal behaviour for HueForge records absent from Bambu must be conservative and disabled until ownership and record-provenance semantics are proven.
- **FR-036:** ForgeSync must not write to Bambu.
- **FR-037:** Repeating an already successful sync with unchanged inputs must produce no changes.

### Safe writing and recovery

- **FR-040:** ForgeSync must create a timestamped backup before changing the HueForge library.
- **FR-041:** ForgeSync must write to a temporary file, validate the complete result, and replace the target atomically where Windows and the target filesystem support it.
- **FR-042:** ForgeSync must avoid writing while HueForge is using or changing the library, or require the user to close HueForge when safe coordination cannot be proven.
- **FR-043:** A failed write must leave the last valid library intact or provide a verified restoration path.
- **FR-044:** ForgeSync must report the backup location and final outcome.

### History and diagnostics

- **FR-050:** ForgeSync must produce a local sync summary containing counts, warnings, source versions, and timestamps.
- **FR-051:** Diagnostic logs must redact secrets and minimise personal data.
- **FR-052:** The user should be able to export a reviewable diagnostic bundle that excludes library contents by default.

## Quality requirements

- **QR-001 — Platform:** The supported platform must be explicitly listed by Windows version and architecture before release.
- **QR-002 — Data integrity:** Supported sync operations must never silently discard valid HueForge records or unknown fields covered by round-trip guarantees.
- **QR-003 — Security:** Secrets must use Windows-provided secure storage and must never be written to logs or repository fixtures.
- **QR-004 — Privacy:** Local inventory must remain local except for fields demonstrably required for profile lookup, and outbound data must be documented.
- **QR-005 — Reliability:** Critical parsers, matching rules, change planning, and file replacement must be covered by automated tests using sanitised fixtures.
- **QR-006 — Performance:** Targets for startup and sync duration must be established after representative library sizes are measured in milestone 1.
- **QR-007 — Accessibility:** The desktop UI should follow current Windows accessibility guidance, support keyboard use, and expose meaningful names and states to assistive technology.
- **QR-008 — Observability:** Errors must identify the failed stage, affected path or record where safe, and a recovery action.
- **QR-009 — Maintainability:** External formats and profile access must be isolated behind versioned adapters.
- **QR-010 — Compatibility:** Unsupported format versions must fail closed rather than be rewritten speculatively.

## Milestone 1 acceptance criteria

Milestone 1 is complete when the repository contains:

- sanitised or synthetic fixtures representing the smallest valid and representative Bambu and HueForge files;
- field-level format notes with observed types, optionality, identifiers, ownership meaning, and version indicators;
- repeatable experiments showing where files live and when each application reads or writes them;
- a lossless HueForge read/serialise round-trip test design, including treatment of unknown fields;
- documented concurrency, encoding, newline, backup, and atomic-replacement findings;
- a mapping gap analysis between Bambu filament fields and HueForge Personal Library fields;
- resolved legal and access questions for redistributing fixtures and consuming 3DFilamentProfiles data;
- an architecture decision confirming or revising the proposed adapter boundaries.

## Open questions

- What precisely makes a filament “owned” in the local Bambu data?
- Are Bambu filaments identified by stable IDs across application versions and machines?
- Does HueForge preserve or require fields not visible in its UI?
- How are custom filaments and duplicate colours represented in both formats?
- Can ForgeSync-owned HueForge records be marked without breaking compatibility?
- How should vote totals, vote quality, ties, stale profiles, and multiple measurements be ranked?
- What interface and usage terms are available for 3DFilamentProfiles?
- What happens when OneDrive, antivirus software, HueForge, or another process holds the target file?
