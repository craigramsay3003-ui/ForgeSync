# Product vision

## Vision

ForgeSync makes a maker's real filament collection immediately useful in HueForge without repetitive data entry or guesswork. It provides a trustworthy, reviewable bridge between locally represented Bambu inventory, community-maintained TD knowledge, and the HueForge Personal Library.

## Problem

HueForge results depend on accurate filament metadata, particularly transmission distance. Users who maintain their filament collection in Bambu software can face repeated manual work when recreating that collection in HueForge, researching TD values, choosing between community measurements, and keeping both libraries aligned. Manual updates are slow and prone to transcription errors.

## Product principles

### Bambu is authoritative

The set of owned filaments comes only from Bambu. ForgeSync may enrich those filaments for HueForge, but it must not add ownership because an item exists in HueForge or 3DFilamentProfiles. Changes made only in HueForge must not flow back into Bambu or become owned inventory during the next sync.

### Safe before automatic

Every proposed change should be explainable and previewable. Backups, schema validation, atomic replacement, and clear recovery instructions take priority over convenience. Uncertain identity matches remain unresolved until reviewed.

### Evidence over assumptions

File formats and matching behaviour will be based on observed fixtures and documented experiments. Unknown fields are preserved where feasible, unsupported format versions fail safely, and confidence is never presented as certainty.

### Local-first privacy

Local library contents stay on the user's computer except for the minimum requests needed to obtain public profile data. Diagnostics must minimise personal information and make any exported support bundle reviewable.

### Community data remains attributable

TD values are derived from 3DFilamentProfiles voting data. ForgeSync should retain the selected profile, value, vote evidence, retrieval time, and source reference when permitted, so users can understand why a value was chosen.

## Target users

- HueForge creators who own Bambu-compatible or Bambu-managed filament collections.
- Makers who want community-supported TD values without manually maintaining duplicate libraries.
- Advanced users who need a transparent preview and deterministic control over library updates.

## Core user outcome

Given a valid local Bambu filament source and HueForge Personal Library, a user can review and apply a reliable HueForge library update in minutes, with confident matches enriched by the highest-voted valid TD values and ambiguous items clearly identified.

## Success measures

Initial product success will be assessed by:

- zero silent loss of HueForge library data in supported workflows;
- deterministic output for identical inputs and profile snapshots;
- high-confidence automatic matching on a representative fixture set;
- every applied TD value being traceable to its selection evidence;
- recovery from an interrupted or rejected write using an automatic backup;
- a clear resolution path for every skipped or ambiguous filament.

Quantitative matching and performance targets will be set after milestone 1 provides representative, legally shareable fixtures.

## Non-goals for the initial release

- Replacing Bambu's filament or inventory management experience.
- Writing changes back to Bambu.
- Treating HueForge as an inventory source.
- Measuring TD directly or asserting that community values are laboratory truth.
- Synchronising printer, AMS, project, or slicing settings.
- Supporting operating systems other than Windows.
- Cloud-hosting users' filament libraries.

## Product boundary

ForgeSync coordinates data owned or controlled by separate products and services. Compatibility can change without notice. The project will document supported versions and observed formats, avoid bypassing access controls, and prefer stable, permitted integration mechanisms whenever they are available.
