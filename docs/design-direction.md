# Wilderness Emergence: retired landscape direction

Written November 7, 2026, following the user's landscape clarification. This was the planning reference that superseded the first review's journey-led priorities. No plugin implementation began.

**Subsequently retired by the user:** the standalone wilderness overhaul is too close to existing work. This document is historical. See [living-world opportunities](living-world-opportunities.md) for the active investigation; no replacement project has been selected. Statements below describe the former direction.

## Confirmed intent

The goal is a beautiful, believable landscape throughout Daggerfall's wilderness. The spaces between existing locations need substance and regional variety at the game's enormous scale. Nature is the foundation. Human traces, bandit camps, and other generated points of interest sit within that landscape.

The user's comparison with Arena expresses a preference for the character and substance of its road/wilderness spaces; it is a reference for discussion, not a requirement to reproduce its scale or generation rules.

- Improve the ordinary view from an arbitrary position, including ground near the player, middle distance, and horizon.
- Make countryside feel continuous across the edges of existing location areas.
- Preserve regional identity while providing substantial variation within regions.
- Prefer native assets; allow selective additions where they substantially improve the result.
- Initially target vanilla DFU. Select supported mod combinations later.
- Work through rapid prototypes: change a small number of things, enter a very short test scenario, inspect, adjust, repeat.
- Changing occupants, story consequences, and evolving sites can come much later or remain absent.
- Generated content need not be permanently fixed. Its regeneration policy remains open.

The user also sees future value in collections, completion lists, fighting a range of threats, and visiting distinctive POIs. These remain candidate extensions of the landscape foundation. [Ecosystem comparison and positioning](ecosystem-and-positioning.md) evaluates their overlap and potential role; it does not commit the project to implementing every direction.

## Design principles to test

### Landscape substance at several scales

Large-scale shapes establish character and readable silhouettes. Middle-scale patterns establish woodland masses, groves, clearings, rocky areas, and transitions. Nearby ground treatment establishes texture, undergrowth, exposed soil, small rocks, and other appropriate detail.

Treat each scale as an independent visual question. Dense ground clutter cannot fix an empty middle distance. Extra tree variants cannot repair uniform spacing. More terrain noise cannot establish coherent landforms on its own.

Use related environmental fields to guide terrain appearance, vegetation coverage, and feature placement where practical. The result should suggest plausible exposure, moisture, and land use without requiring a complex ecological simulation. These are generation heuristics and need not be accurate physical models.

Variation includes structure: dense and open areas, transitions, distributions, silhouettes, and relative proportions. Asset count, rotation, scale, and random seeds contribute but are insufficient alone. An open plain or desert should succeed on its own visual terms rather than receiving woodland density.

### Continuous signs of habitation

Aim for evidence that people use the land: worn ground, informal paths, field edges, rough boundaries, working clearings, traces of woodcutting, or modest roadside features, subject to asset feasibility. These can be small environmental details without NPCs, quests, or interactions.

Settlement approaches and transitions deserve early attention because the user specifically identifies isolated location boxes as a problem. Respect entrances, existing geometry, traversal, and terrain blending while testing how the surrounding landscape visually connects to a location.

### Generated points of interest

After landscape substance is established, introduce a small set of suitable camps, ruins, shrines, and other features. Context can be simple: footprint suitability, climate, terrain, spacing, and proximity to settlement or travel corridors where data is available.

Begin with placement and appearance. Combat, loot, dialogue, shelter rules, and persistence each create additional requirements and should be added when they serve the prototype being evaluated. Authored discovery chains are optional content, not a prerequisite for convincing countryside.

Generation should remain stable during observation and ordinary movement: objects must not relocate because the camera turns or an adjacent cell loads. A reproducible test seed is valuable without committing the released mod to permanently static POIs. Decide unload/revisit and session regeneration behavior before releasing interactive sites; preserve gameplay state when interactions require it.

## Rapid prototype workflow

The first development investment should make the next iteration cheap. Avoid building a general-purpose engine before there is a promising visible result.

1. Start from a known location and record a baseline. Identify one visible deficiency.
2. Change one coherent aspect, such as clustered tree distribution, ground coverage, terrain shape, or location-edge blending. Use a few exposed controls.
3. Refresh affected content safely if feasible. Where engine restart or reload is required, provide the shortest reliable path back to the same view. Do not promise universal hot reload before testing it.
4. Inspect the fixed view, rotate the camera, and take a short walk or horse ride. Look for improved composition, ground contact, repetition, obstruction, pop-in, and performance problems.
5. Check a few contrasting views elsewhere. Retain, revise, or discard the experiment; record a short finding and useful parameter values.

Desired eventual tools are a location-preset selector, reproducible seeds, parameter presets, safe rebuild/reset, comparable screenshots, and a small performance display. Implement each only when it measurably reduces iteration time. A compact in-game developer panel or console commands may suffice; a separate elaborate authoring application is unnecessary initially.

Separate adjustable content/distribution settings from compiled code where useful. Keep a known-good preset so an unsuccessful experiment is easy to reverse.

## Proposed milestones

| Milestone | Scope | Evidence to move on |
| --- | --- | --- |
| 0. Shortest useful test loop | Pin engine target, validate a few needed assets/hooks, establish location presets and baseline captures | A small visual change can be evaluated repeatedly without manually recreating the scenario. Resolve only feasibility questions needed for the next experiment. |
| 1. Substantial nature prototype | One representative landscape; multiple vegetation scales, structured distribution, ground treatment, targeted terrain experiments | Ordinary camera positions and short movement show clear improvement. Use existing rendering paths first where suitable; prototype specialized rendering when measurements justify it. |
| 2. Regional breadth and transitions | Extend the approach to contrasting landscapes and settlement edges; tune region-specific palettes and distributions | Improvement generalizes beyond the initial attractive test location. Open, dry, wet, wooded, exposed, and boundary conditions remain convincing. |
| 3. Human traces and POIs | Integrated land-use details and a small varied library of contextually placed sites | The land feels used and inhabited without turning every view into a concentration of camps or ruins. Placement remains safe and reproducible for debugging. |
| 4. Substance threshold and hardening | Broader world sampling, movement/streaming/performance checks, optional simple interactions | No recurring major failure class in the agreed sample. Save/load, packaging, quality settings, and any introduced interactive state behave reliably. |

Milestones are overlapping prototype passes, not a waterfall schedule. An inexpensive experiment in settlement-edge dressing or terrain shape can happen early. Large rendering or terrain commitments require evidence that they improve the desired result.

## How to evaluate 'good enough wherever I stand'

We cannot prove every position is beautiful through a finite sample. Use broad coverage, random inspection, and explicit minimum quality criteria to expose weak areas.

- Maintain a small fixed set of contrasting views and short movement segments for fast comparisons.
- Add fresh randomly sampled valid outdoor positions and viewing directions to catch overfitting. Track poorly performing cases alongside attractive ones.
- Cover regional/climate differences, local variation, coasts, slopes, location edges, terrain boundaries, and relevant weather/seasonal conditions over successive passes. Do not require the full matrix for every tiny edit.
- Judge regional character, local coherence, visual repetition, believable ground contact, near/middle/far substance, and unobstructed movement. Some views should remain open and sparse by design.
- Measure frame time and streaming hitches alongside appearance. Specify hardware and settings before turning performance aspirations into acceptance thresholds.
- Keep a short failure list with reproducible coordinates, seed, settings, and screenshots. Fix recurring classes rather than hand-polishing individual showcase locations.

Early testing should be lightweight: a repeatable view, a short traversal, a few contrasting checks, and appropriate diagnostics. Add automated invariant tests when placement, terrain boundaries, streaming, or persistence make them useful. Broad save migration and evolving-world tests are not prerequisites for an initial visual-only experiment.

## Open choices

- Visual direction: native pixel-art character with richer composition, selectively enhanced assets, or a broader visual overhaul? The preference for native assets is settled; the desired overall appearance is not yet fully specified.
- Initial development/test environment, installed DFU/editor versions, and baseline hardware.
- First representative landscape and contrasting regional presets, chosen for useful coverage rather than a prescribed player journey.
- POI regeneration across revisits/sessions, deferred until relevant to the prototype.

Technical integration findings and source links remain in `design-review.md`. The original proposal is preserved in `original-proposal.md`.
