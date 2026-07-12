# Engineering Decision Log

This document records ForgeSync's significant long-term engineering, architectural, and product design decisions so that future contributors can understand both what was decided and why.

Decisions should be added only after they have been agreed. Accepted decisions must not be edited retrospectively. If a decision changes, add a new decision that explains the change and identifies the earlier decision it supersedes. Every decision must have a unique, sequential identifier.

## Decision template

```markdown
# Decision XXX

## Title

## Status

Accepted | Superseded | Deprecated

## Date

## Decision

## Reason

## Alternatives Considered

## Consequences
```

# Decision 001

## Title

Bambu Studio is the Source of Truth

## Status

Accepted

## Date

2026-07-11

## Decision

ForgeSync will treat the user's local Bambu Studio filament library as the authoritative inventory. ForgeSync will never maintain its own separate inventory.

## Reason

Maintaining multiple inventories leads to duplication, inconsistency and additional user effort.

## Alternatives Considered

- Maintain a separate ForgeSync inventory and reconcile it with Bambu Studio.
- Treat the HueForge Personal Library as an equal or authoritative inventory source.
- Merge inventory records from all connected sources.

## Consequences

- The set of owned filaments must always be derived from the current Bambu Studio library.
- ForgeSync-specific metadata must be stored separately without becoming an inventory.
- Filaments present only in HueForge or 3DFilamentProfiles must not be treated as owned.
- If Bambu Studio data is unavailable or unsupported, ForgeSync cannot perform an authoritative synchronisation.

# Decision 002

## Title

Highest-Voted TD Values

## Status

Accepted

## Date

2026-07-11

## Decision

ForgeSync will use the highest-voted Transmission Distance (TD) value available from 3DFilamentProfiles for each matched filament.

## Reason

This provides a community-validated default while avoiding unnecessary user intervention.

## Alternatives Considered

- Ask the user to choose a TD value for every filament.
- Select the newest submitted TD value.
- Calculate an average or median across all submitted TD values.
- Maintain independent ForgeSync TD measurements.

## Consequences

- ForgeSync must obtain and interpret voting data as well as TD values.
- Selection and tie-breaking rules must be deterministic, documented, and testable.
- The selected value should retain enough provenance to explain the result.
- A filament without a valid, confidently matched candidate cannot receive an invented TD value.

# Decision 003

## Title

Read-Only Access to Bambu

## Status

Accepted

## Date

2026-07-11

## Decision

ForgeSync will never modify Bambu Studio's local files. It will only read inventory data.

## Reason

Bambu Studio remains the authoritative system and must not be altered by ForgeSync.

## Alternatives Considered

- Write synchronisation metadata into Bambu Studio's local files.
- Correct or enrich Bambu Studio records during synchronisation.
- Provide optional two-way synchronisation.

## Consequences

- The Bambu integration must expose read-only operations by design.
- Match overrides, preferences, and synchronisation history must be stored outside Bambu Studio's files.
- ForgeSync cannot repair incomplete or incorrect Bambu Studio inventory data; the user must correct it at the source.
- Tests must verify that Bambu fixtures and live source files are never written.

# Decision 004

## Title

Safe HueForge Updates

## Status

Accepted

## Date

2026-07-11

## Decision

ForgeSync shall create a timestamped backup of the user's HueForge personal library before generating or replacing any managed library.

## Reason

The user must always be able to restore their previous HueForge configuration.

## Alternatives Considered

- Replace the personal library without creating a backup.
- Rely on operating-system, cloud-storage, or third-party backup facilities.
- Create a backup only when the user explicitly requests one.
- Keep only an in-memory copy during synchronisation.

## Consequences

- A verified backup is a required precondition for every managed library write.
- Backups need deterministic naming, documented retention behaviour, and a clear restore path.
- Synchronisation must stop safely if the backup cannot be created or verified.
- Backup storage consumes additional disk space and may contain the same sensitive data as the original library.
