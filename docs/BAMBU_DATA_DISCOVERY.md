# Bambu Studio Filament Inventory Discovery

## Purpose and scope

This document records the findings for [Issue #2](https://github.com/craigramsay3003-ui/ForgeSync/issues/2). The investigation assessed whether ForgeSync can safely use Bambu Studio as the source of truth for owned filament inventory and translate that inventory into HueForge's Personal Library format.

The work was discovery only. No production integration code was created, no private APIs were reverse engineered, and no credentials or complete private inventory snapshots are included here.

## Summary

- Bambu Studio Beta stores its filament inventory locally in `spools.json`.
- The file is JSON and contains both manually entered spools and spools synchronised from an AMS.
- Each physical spool is primarily identified by `spool_id`.
- `net_weight` stores remaining weight and `remain_percent` stores remaining percentage.
- Controlled edits, zero-weight changes, removal/archive behaviour, and offline availability were tested. The local JSON changed predictably and remained usable offline.
- ForgeSync can therefore implement a local, read-only Bambu Reader without modifying Bambu Studio data.
- HueForge Personal Library exports are also JSON and provide a small, well-defined target schema.
- Full private inventory snapshots are unnecessary as committed evidence. Tests and documentation should use minimal, sanitised fixtures.

## Bambu Studio Beta storage

### Location and format

The tested Bambu Studio Beta installation stores Filament Manager inventory in the application's local data area in a file named `spools.json`. The precise parent directory is installation/channel and user-profile dependent, so the future reader should discover or configure the path rather than hard-code one machine-specific absolute path.

The file contains a local JSON spool collection. Both manual and AMS-synchronised inventory records are represented in that collection. The inventory remained present and readable while offline; cloud synchronisation is supplementary and is not required for local read access.

ForgeSync must treat this file and all other Bambu application files as strictly read-only.

### Spool identity and origin

`spool_id` is the primary stable identifier for an individual spool. ForgeSync should match snapshots by `spool_id` and then compare relevant fields. It must not infer identity from colour, material, AMS position, timestamps, or display names.

The `entry_method` field distinguishes the observed origins:

- `"manual"` identifies a manually created spool.
- `"ams_sync"` identifies a spool synchronised from an AMS.

In the tested data, manual records had empty `tag_uid` and `tray_id_name` values, while AMS-synchronised Bambu spools normally populated them. Those two fields are useful supporting metadata, but neither should replace `spool_id` as the record identity.

### Useful fields

| Field | Observed meaning | ForgeSync use |
| --- | --- | --- |
| `spool_id` | Stable identifier for the physical spool | Primary record key and snapshot matching |
| `brand` | Manufacturer or brand | HueForge brand and grouping |
| `series` | Product line or filament series | HueForge name candidate and grouping |
| `material_type` | Material, such as PLA or PC | HueForge filament type |
| `color_code` | Spool colour value | HueForge colour after validation/normalisation |
| `initial_weight` | Starting spool weight | Context and validation |
| `net_weight` | Remaining weight | Inventory state; not directly represented by HueForge |
| `remain_percent` | Remaining percentage | Inventory state and ownership policy input |
| `entry_method` | `manual` or `ams_sync` in observed records | Origin/provenance |
| `setting_id` | Associated Bambu filament-setting identifier | Supporting metadata only |
| `status` | Current spool state | Filter and removal/archive interpretation |
| `note` | User-entered note | Optional supporting metadata; do not expose by default |
| `updated_at` | Record/regeneration timestamp | Informational only; not a change identity |
| `cloud_synced` | Cloud synchronisation state | Diagnostic metadata only |
| `tag_uid` | RFID/tag identifier when present | Supporting AMS metadata |
| `tray_id_name` | AMS tray identifier/name when present | Supporting AMS metadata; not a stable identity |

### Controlled behavioural tests

The investigation compared the local JSON before and after controlled Filament Manager operations.

| Operation | Observed result | Reader implication |
| --- | --- | --- |
| Add a manual spool | A new object appeared in the spool collection with its own `spool_id` and `entry_method: "manual"` | Detect additions by previously unseen `spool_id` values |
| Synchronise an AMS spool | The spool was represented locally with `entry_method: "ams_sync"` and AMS-related metadata where available | Process through the same spool model while preserving origin |
| Edit remaining weight | `net_weight` and the corresponding inventory state updated predictably | Compare fields within records matched by `spool_id` |
| Set remaining weight to zero | Zero state was represented predictably in the JSON | Apply an explicit ownership/filter policy; do not treat zero as a parse failure |
| Remove or archive a spool | The JSON reflected the removal/archive action predictably | Reconcile a full snapshot and use status/presence according to the chosen policy |
| Read while offline | The local JSON remained available and usable | Local read-only operation does not require a cloud API |

The examples above intentionally describe field-level behaviour rather than reproduce a user's complete inventory.

### Timestamp warning

`updated_at` can be regenerated across multiple existing records when Bambu Studio rewrites the JSON. A changed timestamp therefore does not prove that the corresponding spool was edited. ForgeSync must not use `updated_at` alone for change detection.

The safe comparison strategy is:

1. match records by `spool_id`;
2. compare the fields ForgeSync cares about;
3. identify additions and removals from the set of spool IDs; and
4. retain `updated_at` only as supporting metadata.

## HueForge Personal Library format

The supplied HueForge Personal Library export is valid JSON with `format` set to `hueforge_personal_library` and `version` set to `1`.

### Top-level object

| Field | Purpose |
| --- | --- |
| `Filaments` | Array of personal-library filament objects |
| `exported_at` | Export timestamp |
| `format` | Format discriminator; observed as `hueforge_personal_library` |
| `version` | Schema version; observed as `1` |

### Per-filament object

Each item in `Filaments` contains:

| Field | Purpose |
| --- | --- |
| `Brand` | Filament manufacturer or brand |
| `Color` | Colour value, observed as a hex colour string |
| `Name` | HueForge display name |
| `Owned` | Whether the user owns the filament |
| `Tags` | User or application tags |
| `Transmissivity` | HueForge transmissivity value |
| `Type` | Material type |
| `uuid` | HueForge filament identifier |

A sanitised shape-only example is sufficient for fixtures and documentation:

```json
{
  "Filaments": [
    {
      "Brand": "Example Brand",
      "Color": "#336699",
      "Name": "Example Blue",
      "Owned": true,
      "Tags": "",
      "Transmissivity": 1.0,
      "Type": "PLA",
      "uuid": "{00000000-0000-0000-0000-000000000000}"
    }
  ],
  "exported_at": "2000-01-01T00:00:00",
  "format": "hueforge_personal_library",
  "version": 1
}
```

## Sanitised Bambu-to-HueForge mapping

| Bambu source | HueForge target | Recommended transformation |
| --- | --- | --- |
| `brand` | `Brand` | Copy after trimming; retain a stable fallback for missing values |
| `color_code` | `Color` | Validate and normalise to HueForge's hex colour representation |
| `series` | `Name` | Use the series/product name where meaningful; otherwise derive a deterministic display name from non-sensitive descriptive fields |
| `material_type` | `Type` | Normalise material spelling and casing |
| `net_weight`, `remain_percent`, `status` | `Owned` | Apply an explicit policy; for example, active spools with remaining material are owned. Do not silently discard zero/archived records before policy evaluation |
| No direct Bambu equivalent | `Tags` | Default to an empty string or add only documented, non-sensitive ForgeSync tags |
| No reliable Bambu equivalent | `Transmissivity` | Preserve an existing HueForge value or require a configured/default value; do not invent a measurement from colour or material |
| `spool_id` plus the normalised filament identity | `uuid` | Do not copy `spool_id` directly. Preserve an existing HueForge UUID; create and persist a UUID only for a genuinely new HueForge library entry |

Fields such as `note`, `tag_uid`, `tray_id_name`, `setting_id`, `cloud_synced`, and `updated_at` have no required HueForge target. They may support diagnostics or reconciliation in memory, but should not be copied into the Personal Library without a specific, documented need.

Multiple physical Bambu spools may describe the same HueForge filament. The writer should group records using a normalised filament identity such as brand, series/name, material type, and colour, while retaining `spool_id`-level detail in the reader's snapshot. The exact grouping and zero/archive ownership policy remains a product decision and should be tested explicitly before production implementation.

## Architectural recommendation

### Bambu Reader

Implement a narrowly scoped, read-only component that:

1. resolves a configured or discovered `spools.json` path for supported Bambu Studio channels;
2. opens the file for reading without acquiring a write intent;
3. parses a complete snapshot and validates the expected collection and field types;
4. normalises records into an internal spool model keyed by `spool_id`;
5. compares snapshots by ID and field values rather than timestamps alone;
6. tolerates unknown fields and reports malformed input without changing the source; and
7. exposes provenance and inventory fields to the mapping layer without leaking private notes or identifiers into logs.

Because Bambu Studio may rewrite the file while ForgeSync reads it, the reader should use a bounded retry strategy for transient partial reads or parse failures. It must never repair, rewrite, rename, lock, or delete a Bambu file.

### Mapping layer

Place the Bambu-to-HueForge rules in a separate pure transformation layer. This keeps physical-spool identity and inventory state distinct from HueForge's filament-library identity. It also makes ownership, deduplication, material normalisation, default transmissivity, and naming policies independently testable with sanitised fixtures.

### HueForge Writer

Implement a component that writes only to a user-approved HueForge export/import destination, never to Bambu storage. It should:

1. validate the supported HueForge `format` and `version`;
2. preserve existing filament UUIDs and user-managed values such as `Transmissivity` and `Tags` when updating matches;
3. create UUIDs only for new HueForge entries;
4. produce deterministic ordering and a fresh `exported_at` value;
5. write to a temporary file and replace the destination atomically after validation; and
6. offer a preview/dry-run summary before overwriting an existing library export.

The components should communicate through versioned internal models rather than passing raw Bambu JSON directly to the HueForge writer:

```text
Bambu spools.json (read-only)
        -> Bambu Reader
        -> Normalised spool snapshot
        -> Mapping and grouping policy
        -> HueForge library model
        -> HueForge Writer
        -> User-approved HueForge import/export file
```

## Assumptions and open decisions

- The findings apply to the tested Bambu Studio Beta version. Other channels or future versions may use different parent directories or schemas.
- `spool_id` is treated as stable within the local inventory based on the observed controlled changes; schema-drift tests should guard this assumption.
- The handling of zero-weight, archived, removed, and duplicate physical spools must be expressed as a product policy rather than embedded implicitly in parsing.
- Bambu data does not provide a dependable HueForge transmissivity measurement. Existing or user-supplied HueForge values must take precedence.
- Stable-channel storage paths and cross-version compatibility should be confirmed before claiming support for those versions.

## Conclusion

The discovery meets the issue's core feasibility goal. Bambu Studio Beta provides a sufficiently rich local JSON inventory for a read-only ForgeSync reader, and HueForge Personal Library exports provide a clear JSON target. The safest design separates read-only acquisition, spool-level normalisation, policy-driven grouping, and controlled HueForge export writing. Production implementation should proceed only with sanitised fixtures and must preserve the non-negotiable rule that ForgeSync never modifies Bambu Studio files.
