# Design study v0.1

Status: awaiting review of the three-view composition and scope. No production patch has been applied.

## Presentation

Retain the existing Swiss grid, dark workbench and game accent. Add a Design choice alongside event details. A selected Design inspector expands as space permits, with rhythm, geometry/values and group/conditions tabs. On narrow screens it stacks below the editor. Only the active view is rendered. The initial case review is a separate local HTML artifact, not a replacement application.

Each view contains one principal diagram, its directly supported conclusion, and at most one current design hypothesis or research question. Raw records, long identifiers and evidence are disclosed on demand. Missing evidence is concise. Avoid empty five-step dashboards, numeric grades, speculative counterplay regions or fabricated arena diagrams.

Boss and character workflows share visualization components, while their questions differ. The first verified pilot is a Boss dataset. Character contracts are exercised with explicitly synthetic fixtures; no real character coverage is claimed until independently checked.

## Proposed data contract

An optional combatlens-design-study/1 sidecar binds game_build, package_fingerprint, subject_id and sequence_id. It contains:

- facts: stable ID, evidence type, original source IDs/digests, locator and field path, scalar/raw value, unit, exact event or sequence reference, and limitations;
- calculations: input fact IDs, whitelisted operation, result and compatible unit;
- relationships: explicit type, source/target record IDs, original condition fields and supporting facts;
- findings: evidence type, statement/question, supporting facts, reasoning, counterevidence when present and next verification;
- views: safe visualization descriptors referencing facts, never executable scripts or arbitrary HTML.

The backend validates source identity and constrains lengths, counts, paths and IDs. Use a new runtime design-study module and endpoint, reusing repository source validation. Existing event-guide execution proofs remain independent; a design hypothesis cannot satisfy an execution-rule requirement. A missing sidecar leaves existing workspaces usable.

## Pipeline and integration

Reviewed local adapters produce source-backed facts and typed links. Shared derivations calculate intervals and compatible value comparisons. Optional reviewed annotations add author statements or hypotheses. Generation carries the sidecar into each object's workspace and fixed local bundles. Real game-specific dictionaries stay in private/ignored adapter locations.

The frontend adds pure model derivations and a lazy inspector renderer. app.js provides current subject/action, read-only source records and the existing selection callback. The module never owns a second playback clock and never rerenders from every pointer event. Existing model/Timeline remain mounted while inspector tabs change.

## Failure behavior

Missing or stale evidence blocks the affected view and leaves the model and other proven facts usable. Unsupported shape, enum or dynamic field stays visible as an original value with a gap. Conflicting timing produces an unresolved list. Request generation/context guards discard late results after switching subjects.

## Validation

Synthetic checks cover evidence changes, object isolation, derived units, dynamic values, zero/false, unresolved coordinates, safe text rendering and typed edges. Browser acceptance covers selecting a known event, selecting an unresolved reference without seeking, returning from a source dialog, object switches, compact layout, playback and drag history. Do not infer original game behavior from successful rendering.

## Deliberate limits

No combat simulator, auto-rating, author-intent inference, runtime phase reconstruction, generated matchup strategy or real-character support claim. Concept, narrative, arena, resource loops and rewards can be shown when evidence exists; otherwise their absence is explicit in the study record. Initial source recovery remains bounded to previously extracted material.
