# Architecture

## Status

This is a proposed architecture, not an implementation commitment. Milestone 1 format research must validate the boundaries and data assumptions before a technology stack is selected.

## Architectural drivers

- Bambu is the sole authority for owned filament inventory.
- Local files must be handled conservatively and recoverably.
- External formats and services will evolve independently.
- Matching and TD selection must be deterministic, explainable, and testable.
- A previewed plan must be separated from the operation that applies it.
- The core rules should not depend on the desktop UI or direct filesystem access.

## Context and data flow

```mermaid
flowchart LR
    B["Local Bambu data<br/>source of truth"] --> BR["Bambu read adapter"]
    P["3DFilamentProfiles<br/>TD candidates and votes"] --> PR["Profile provider adapter"]
    H["HueForge Personal Library JSON"] --> HR["HueForge read/write adapter"]
    BR --> N["Canonical filament inventory"]
    PR --> M["Matcher and TD selector"]
    N --> M
    HR --> C["Current HueForge model"]
    M --> S["Sync planner"]
    C --> S
    S --> V["Preview and user approval"]
    V --> W["Backup, validate, and atomic write"]
    W --> H
```

The arrows are intentionally one-way at the Bambu boundary. ForgeSync reads Bambu data but never writes to it. HueForge receives an approved projection of the Bambu-owned inventory enriched with selected community TD data.

## Proposed component boundaries

### Desktop shell

Owns Windows integration, navigation, accessibility, user prompts, progress, and presentation of previews and recovery guidance. It invokes application use cases but contains no format parsing or matching rules.

### Application orchestration

Coordinates discovery, import, profile refresh, matching, plan generation, approval, apply, and reporting. It enforces that a plan cannot be applied if its inputs have changed since preview.

### Domain core

Defines implementation-independent concepts such as owned filament, normalised filament identity, TD candidate, vote evidence, match decision, sync action, and sync plan. It owns deterministic matching, ranking, conflict, and idempotency rules.

### Bambu adapter

Finds and reads supported local Bambu formats, detects versions, validates required fields, and maps observed records into the canonical inventory. It is read-only by design.

### 3DFilamentProfiles adapter

Obtains permitted public profile data, handles rate limits and caching, validates candidates, records provenance, and maps source voting semantics into an explicit ranking input. It must not hide uncertainty or silently reinterpret missing votes.

### HueForge adapter

Parses and validates supported Personal Library JSON versions, maps them to a target model, preserves unknown data covered by compatibility guarantees, serialises deterministically, and supports safe replacement through a filesystem boundary.

### Persistence and diagnostics

Stores preferences, approved overrides, cache metadata, sync summaries, and redacted logs outside source application files. User decisions must not contaminate the Bambu source-of-truth model.

## Canonical data model

The canonical model should preserve both normalised fields and their original source representations. Expected concepts include:

- **OwnedFilament:** Bambu source identifier, manufacturer, product line, material, colour name, colour value, and source metadata.
- **ProfileCandidate:** source profile identifier, comparable identity fields, TD value, vote evidence, source reference, and retrieval time.
- **MatchDecision:** candidate set, confidence, reasons, conflicts, and optional user override.
- **HueForgeRecord:** target identity and TD fields plus preserved target-specific data.
- **SyncAction:** add, update, unchanged, skip, conflict, or—only after provenance is proven—remove.
- **SyncPlan:** immutable input fingerprints, ordered actions, warnings, and validation result.

Exact fields and constraints remain undecided until milestone 1.

## Synchronisation invariants

1. The owned set is derived exclusively from the current Bambu input.
2. Bambu data is never written by ForgeSync.
3. No TD value is applied without a valid profile candidate and recorded selection reason.
4. Ambiguity never becomes an automatic match.
5. No target write occurs without a validated plan and explicit user approval.
6. The target is backed up before replacement.
7. Identical effective inputs produce identical plans and output.
8. A changed input fingerprint invalidates an earlier preview.

## Safe-write protocol

The proposed write transaction is:

1. Confirm the Bambu source, profile snapshot, and HueForge library still match the preview fingerprints.
2. Confirm HueForge is closed or that safe concurrent access has been demonstrated.
3. Read and validate the target again.
4. Create and verify a timestamped backup.
5. Serialise the proposed document to a temporary file in the target directory.
6. Re-read and validate the temporary file.
7. Replace the target atomically where supported.
8. Re-read the final target and verify its fingerprint and semantic contents.
9. Record the result and recovery location.

If any pre-replacement step fails, the original remains untouched. If replacement or verification fails, ForgeSync stops and directs the user to the verified backup.

## Matching and TD ranking

Matching should use explicit, weighted evidence rather than fuzzy name similarity alone. Stable source identifiers are preferred where cross-source meaning is proven; otherwise manufacturer, product line, material, colour value, and aliases contribute to a documented confidence score. Material conflicts or materially different colours should be hard exclusions.

For a confident match, candidate TD values are filtered for validity and ranked using the voting semantics supplied by 3DFilamentProfiles. “Highest-voted” must be defined from observed source data before implementation. Tie resolution must be stable and visible; unresolved ties may require user selection.

## Security and privacy

- Use least-privilege access to user-selected or discovered local files.
- Store credentials only through Windows secure-storage facilities.
- Do not log tokens, complete libraries, personal paths unnecessarily, or source records by default.
- Document all outbound requests and send only fields required for profile retrieval.
- Treat remote data and local JSON as untrusted input with bounded parsing and clear validation errors.
- Sign releases and publish checksums when distribution begins.

## Testing strategy

- **Contract fixtures:** sanitised samples for every supported observed format version.
- **Round-trip tests:** prove documented preservation guarantees for HueForge JSON.
- **Golden plan tests:** verify deterministic matching, ranking, and action ordering.
- **Property tests:** exercise parser boundaries, idempotency, and serialisation invariants.
- **Failure-injection tests:** simulate locks, partial writes, disk exhaustion, malformed inputs, and changed fingerprints.
- **Integration tests:** operate entirely on temporary copies, never a user's live library.
- **Manual compatibility matrix:** record supported Windows, Bambu, and HueForge versions.

## Decisions deferred until discovery

- Windows UI framework and runtime.
- Packaging, signing, and update mechanism.
- Exact local storage locations and schemas.
- Online access method and cache policy for 3DFilamentProfiles.
- Removal and provenance rules for previously synchronised HueForge records.
- Whether format adapters can preserve unknown fields losslessly across all supported versions.
