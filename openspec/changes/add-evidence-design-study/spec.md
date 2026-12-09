# Design study requirements

Status: v0.1 review pending.

## Evidence identity

WHEN a study is loaded THEN its Build, package fingerprint, subject and source digests must match the current workspace. WHEN a source changes, disappears or cannot be verified THEN dependent facts and findings become unavailable; they cannot continue to appear as current evidence. Native field paths and record locators remain available.

## Types of knowledge

Entries distinguish configuration, derived results, author statement, runtime observation, hypothesis and gap. A numeric result records its exact inputs, operation and unit. A hypothesis requires supporting fact IDs, reasoning and a verification question. Author intent is only an author statement when an attributable source supports it. Candidate field names and unknown enums remain candidates.

## Timing

WHEN an event has a proven coordinate and current clip mapping THEN selection uses the existing event-selection/seek gate and pauses at its registered sample. WHEN coordinates conflict or lack proof THEN the event stays outside the verified time axis and does not move the model. Missing duration, zero and a point event are distinct. Empty animation time does not imply recovery or a punish window.

## Space and values

Geometry displays only declared shapes and dimensions with original units. Unverified transforms produce a local parameter diagram, not a model-aligned hitbox. Dynamic values show their key and unresolved value, not a cached fixedValue. Zero and false are preserved. Configuration values are not converted into final damage, hit count, metres, or runtime seconds without evidence.

## Selection and grouping

Edges represent exact typed references or serialized branches. Parent-child AI links are not automatic combo transitions. Configuration thresholds are not asserted as runtime phase boundaries. Group membership and sort order remain explicit. Metrics are scoped to the loaded subject and report their denominator; no strength/confidence score is generated from counts.

## Interaction

Design appears as an inspector mode and does not replace the shared model/Timeline. It refreshes on subject, action or fact selection; pointer movement updates only the existing cursor/pose. Loading a different object clears old selection and pending work. Source facts are read-only and independent from analysis overrides. Narrow screens stack the inspector and keep keyboard access.
