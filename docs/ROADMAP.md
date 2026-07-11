# Roadmap

ForgeSync will advance through evidence-based milestones. Dates are deliberately omitted until the foundational file formats and integration constraints are understood. A milestone is complete only when its exit criteria are met.

## Milestone 1 — Format discovery and compatibility baseline

**Goal:** understand the local Bambu filament representation and HueForge Personal Library JSON well enough to design safe, testable adapters.

Planned work:

- Identify supported file locations, lifecycle, encoding, version markers, and write behaviour.
- Determine how Bambu represents owned, custom, duplicated, renamed, and deleted filaments.
- Map HueForge Personal Library fields, constraints, defaults, identifiers, and unknown-field behaviour.
- Create synthetic or sanitised fixtures and field-level format notes.
- Test HueForge JSON round-tripping on disposable copies.
- Investigate file locking, concurrent changes, backups, and atomic replacement on Windows.
- Produce a Bambu-to-HueForge mapping and gap analysis.
- Confirm permitted access to 3DFilamentProfiles data and define “highest-voted” from its actual voting model.
- Record architecture decisions and a supported-version policy.

Exit criteria are defined in [REQUIREMENTS.md](REQUIREMENTS.md#milestone-1-acceptance-criteria). No production writer will be built before these criteria are satisfied.

## Milestone 2 — Read-only technical prototype

**Goal:** prove ingestion, normalisation, profile retrieval, and matching without modifying user data.

Planned work:

- Implement versioned read-only Bambu and HueForge adapters against fixtures.
- Implement the canonical filament model.
- Retrieve and cache profile candidates through the approved interface.
- Define deterministic matching confidence and TD ranking rules.
- Produce a machine-readable and human-readable sync plan.
- Add contract, golden, malformed-input, and privacy tests.

**Exit criteria:** representative fixtures parse reliably; identical inputs produce identical plans; every match and skip is explainable; no user library is written.

## Milestone 3 — Safe local synchronisation

**Goal:** update disposable and test HueForge libraries with strong recovery guarantees.

Planned work:

- Implement preview and explicit approval.
- Add input fingerprinting and stale-plan rejection.
- Implement backup, temporary serialization, validation, atomic replacement, and post-write verification.
- Preserve unknown fields within the declared compatibility contract.
- Add idempotency and failure-injection tests.
- Validate behaviour with locked files, interrupted operations, and cloud-synchronised folders.

**Exit criteria:** supported updates are lossless within the compatibility contract, repeat syncs are no-ops, and every tested failure retains or restores a valid target.

## Milestone 4 — Windows desktop alpha

**Goal:** provide an end-to-end experience for technically confident testers.

Planned work:

- Build accessible source discovery, preview, conflict resolution, apply, history, and recovery experiences.
- Add first-run safety guidance and clear compatibility warnings.
- Store preferences and overrides securely and separately from source files.
- Provide redacted diagnostics and opt-in issue-reporting support.
- Package an unsigned or test-signed alpha for a narrowly documented compatibility matrix.

**Exit criteria:** invited testers can complete and recover a sync without developer assistance, with no unresolved critical data-integrity or security defects.

## Milestone 5 — Public beta

**Goal:** broaden compatibility and establish release-quality operations.

Planned work:

- Expand the fixture and compatibility matrix using sanitised community reports.
- Harden upgrades, migrations, caching, accessibility, performance, and diagnostics.
- Establish release signing, checksums, vulnerability reporting, and dependency review.
- Publish contribution, support, privacy, and data-source policies.
- Measure match quality and tune only against versioned test evidence.

**Exit criteria:** release and rollback procedures are repeatable; supported versions are explicit; telemetry, if any, is opt-in and documented; known data-loss defects are zero.

## Milestone 6 — Version 1.0

**Goal:** deliver a dependable, supportable Windows application for the documented compatibility range.

Planned work:

- Freeze the v1 behaviour and compatibility contract.
- Complete security, privacy, accessibility, and recovery reviews.
- Publish signed installers, checksums, release notes, and user documentation.
- Establish a cadence for responding to upstream format and profile-source changes.

**Exit criteria:** all v1 requirements are verified, critical workflows have automated coverage, release artifacts are signed, and support boundaries are public.

## Later possibilities

These ideas are intentionally outside the initial commitment:

- additional filament inventory sources;
- user-controlled provenance-aware cleanup of ForgeSync-created records;
- offline profile snapshots;
- advanced alias management and shared match rules;
- platforms other than Windows.

They must not weaken the core rule that Bambu remains the source of truth for the initial product.
