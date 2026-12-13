# Wilderness Emergence: first design review

Date: November 7, 2026. Status: discussion draft, not an approved implementation specification. No plugin implementation has begun.

**Historical review:** the subsequent landscape direction was also retired by the user because it overlaps existing work. [Living-world opportunities](living-world-opportunities.md) is the active research reference. This first review is retained as assessment history and a technical reference; its proposed priorities, milestones, and requirements are not an active plan.

## Confirmed direction

- Continuous landscape quality leads: beautiful, believable, varied regional nature throughout the world, with integrated signs of habitation and optional generated POIs. This supersedes the initial interpretation that discovery journeys should lead.
- Prefer native assets; permit selective additions that make a substantial difference.
- Begin with vanilla Daggerfall Unity. Choose supported mod combinations later.
- Preserve the ambitious long-term scope while using milestones that expose risks early.

The original submission is preserved separately in `original-proposal.md`. Recommendations below remain proposals unless listed above.

## Assessment

The strongest parts are the sensory examples, navigation through visible landmarks, discovery without mandatory map markers, data-driven authoring, and regeneration with saved player consequences. These belong in the design foundation.

The architecture currently specifies scatter and rendering more thoroughly than exploration. Its largest missing layer is a world model that explains why places occur together, what can be learned from them, and what remains different after a visit. More objects and cosmetic variants alone will reveal repetition quickly.

Suggested design promise: **A journey through the wilderness offers readable clues, distinctive places, optional discoveries, and consequences worth remembering, with enough quiet space to preserve distance and anticipation.**

Existing work already covers portions of this ambition. [World of Daggerfall terrain](https://github.com/drcarademono/wod-terrain), [Wilderness Overhaul](https://www.nexusmods.com/daggerfallunity/mods/390), and [Hazelnut's roads and travel projects](https://github.com/ajrb/dfunity-mods) belong in a comparative audit. No comprehensive novelty claim has been established. Distinctiveness should be demonstrated through journeys and interacting systems.

## Technical corrections before implementation

| Proposal assumption | Finding or design concern | Recommended treatment |
| --- | --- | --- |
| `Graphics.RenderMeshIndirect` | DFU master currently specifies Unity 2019.4.41f2. The applicable documented indirect API is `DrawMeshInstancedIndirect`. | Pin a supported DFU release/commit and editor version. Benchmark available rendering paths before selecting one. |
| `Game.ITerrainSampler.GenerateHeightmap(...)` | The interface is in `DaggerfallWorkshop`; it exposes `GenerateSamples` and `ScheduleGenerateSamplesJob`. The default sampler uses jobs. | Rewrite the integration specification against the pinned source. |
| `StreamingWorld.OnChunkLoaded/Unloaded` | These named events are absent from the inspected class. Terrain instances are recycled, and floating-origin changes are explicit. | Validate an adapter around actual lifecycle hooks. Test recycling, world resets, origin shifts, and teleportation. |
| Assigning terrain indices provides bi-planar splatting | `ITerrainTexturing` assigns tiles through jobs. Projection and continuous blending concern the terrain material/shader as well. | Separate tile classification from optional material rendering work. |
| 80 m around a vanilla location protects it | A location centre and a location footprint are different things; neighbouring cells can contain protected geometry. | Reserve actual footprints plus access corridors and blending margins. Query adjacent spatial areas. |
| The hash is 64-bit | The supplied implementation is a 32-bit `uint` hash. A hash is not a unique identity. | Specify structured site IDs, independent random streams, deterministic neighbour arbitration, and versioned generation. |
| All slopes are clamped below 32 degrees, but cliffs use 45 degrees | These requirements conflict when applied to the same terrain. A height gradient is also not itself an angle. | Define traversable corridors separately from permitted steep terrain. Convert gradients using world units. |
| Noise produces creek systems and limestone shelves | Noise can decorate terrain but does not establish connected drainage or geological structure. | Plan coherent landforms at a broader scale, then add local relief. Validate physical sampling resolution. |
| Native model IDs and automatic regional material changes are established | The example asset IDs, meanings, pivots, animation availability, and materials have not been audited. Climate support is not a guarantee of every proposed regional appearance. | Build a visual asset catalogue and validated palette. Treat all example IDs as placeholders until inspected. |
| Ground cover masks the player's silhouette | Non-colliding cosmetic GPU foliage does not automatically affect AI visibility. | Decide whether vegetation is cosmetic or provides an explicit CPU-side concealment field. |
| A cellar is another exterior prefab | Shelter, weather exposure, enemies, resting, and interior transitions require defined behavior. Heightfields alone cannot describe a roofed underground volume. | Distinguish open ruins, roofed exterior shelter, and transitioned interiors. Prove each separately. |

Engine evidence: [project version](https://github.com/Interkarma/daggerfall-unity/blob/master/ProjectSettings/ProjectVersion.txt), [sampler interface](https://github.com/Interkarma/daggerfall-unity/blob/master/Assets/Scripts/Terrain/TerrainSampler.cs), [default sampler](https://github.com/Interkarma/daggerfall-unity/blob/master/Assets/Scripts/Terrain/DefaultTerrainSampler.cs), [streaming world](https://github.com/Interkarma/daggerfall-unity/blob/master/Assets/Scripts/Terrain/StreamingWorld.cs), [texturing interface and implementation](https://github.com/Interkarma/daggerfall-unity/blob/master/Assets/Scripts/Terrain/TerrainTexturing.cs), [Unity 2019.4 indirect drawing](https://docs.unity3d.com/2019.4/Documentation/ScriptReference/Graphics.DrawMeshInstancedIndirect.html). These links track moving sources; the eventual implementation audit must record an exact commit.

## World design to add

### Spatial relationships

Generate broad environmental and human patterns before individual props: woodland edges, exposed ridges, drainage, settlement hinterlands, routes, abandoned working landscapes, and remote areas. Use existing climate/location data where available; distinguish derived fictional context from actual engine data.

A ruined watchpost should relate to a pass or former route. A charcoal camp should relate to woodland and access. A damaged shrine might be connected to pilgrim traces and a nearby refuge. Such relationships should support player inference without forcing every site into a quest chain.

Use several scales: regional context; groups of related places; authored site layouts with constrained variation; small dressing. Resolve placement conflicts before spawning. Cross-border decisions must not depend on which chunk loaded first.

### Discovery and rewards

For each archetype, author its approach cue, first interpretation, possible discovery, player choices, rewards, aftermath, and reasons to revisit. A rotated chest or different enemy is not automatically a different experience.

Suggested content families include natural curiosities, traces of ordinary work, abandoned infrastructure, places of faith or burial, travelers and refuges, dangerous sites, and rare mysteries. Rewards can include information, shortcuts, views, shelter, social help, clues, and material finds. Loot must respect the wider game's economy.

Example: a broken roadside marker points toward an obsolete pass; weathered cart remains confirm the route; a lookout reveals an abandoned waystation; its cistern offers shelter while a note explains why the route failed. The individual sites can also stand alone.

### Pacing

An 80 x 80 m grid yields 156.25 candidate cells/km². Allocating 65/25/10 percent with no empty outcome means approximately 156 features and 15.6 interactive sites/km² before rejection. This is a density consequence, not a measured in-game result.

Separate ambient detail density, visible curiosities, substantial destinations, and active encounters. Reserve quiet stretches. Tune with measured real travel times on foot and horseback, visible landmarks per view, repeated archetypes per journey, and voluntary detours. Time acceleration needs its own policy later; it must not become an encounter generator running at multiplied rates.

### Time and persistence

Separate permanent site identity and geometry from occupancy, weather/seasonal presentation, replenishment, and player-caused changes. Define what changes after hours, days, and weeks, including time skipped by rest and fast travel. Most distant activity can be resolved from elapsed game time when revisited; avoid committing to continuously simulating the whole bay.

Persistence belongs in the first interactive milestone. Save stable site/component identities, generator and content versions, important outcomes, inventory/container changes, and transition times. A seed alone does not preserve the world when placement algorithms or content libraries change.

The [terrain sampler contract](https://github.com/Interkarma/daggerfall-unity/blob/master/Assets/Scripts/Terrain/TerrainSampler.cs) explicitly requires changing its version when height generation changes. Plan safe player restoration and upgrade behavior before shipping modified terrain.

### Encounter behavior

Separate awareness, intent, and relationship. A neutral woodcutter, wary patrol, territorial criminal, and ambusher should not share a compulsory suspicion-to-combat ladder. Sheathing a weapon may reduce tension; it should not universally grant trust or access to owned supplies.

Specify warning grace periods, retreat/de-escalation, group response, theft, repeat visits, and interruption by other threats. Validate control over native AI before promising complex sentry animation or dialogue. Avoid assigning faction IDs until their meaning is verified.

### Rendering and embodiment

Keep authoritative placement and gameplay on a deterministic CPU-side model. GPU visibility can vary without relocating containers, concealment, or colliders. Placement generation and per-frame culling need not be the same operation.

Use separate distances for distant landmarks, visible site details, and active encounters. A smoke plume should identify a real site whose distant and near representations agree. Define fog, seasonal appearance, night lights, audio priority, collision and movement clearance, billboards viewed from above, and feature degradation by quality setting.

Prefer a modular internal architecture even for a single distributed mod: world planning, content, presentation, optional terrain ownership, and encounters. DFU exposes individual terrain service properties; replacing them is a compatibility boundary, not automatic composition. See [DaggerfallUnity services](https://github.com/Interkarma/daggerfall-unity/blob/master/Assets/Scripts/DaggerfallUnity.cs).

## Proposed milestones and evidence

| Milestone | Deliverable | Exit evidence |
| --- | --- | --- |
| 0. Design and feasibility | Journey examples, comparative mod audit, pinned engine target, asset feasibility catalogue, compatibility ownership map, hardware target, risk-ranked experiments | Every major promise classified as supported, requires an experiment, or intentionally deferred; key design questions resolved. |
| 1. A memorable small journey | One representative climate; a handful of contrasting sites; clues and distant cues; one simple interaction; first save persistence; initially use existing terrain/rendering where practical | A repeatable 15–20 minute evaluation route supports voluntary discovery, quiet stretches, readable approaches, and a reliable return visit. Duration is an experiment target. |
| 2. Reliable world foundation | Streaming lifecycle, stable identity, reservations, neighbour conflict resolution, authoring validation, diagnostics, version policy | Stable results under different approach directions/load orders; safe saving and restoring at sites; no duplicated gameplay objects or blocked protected access. |
| 3. Landscape and presentation | Terrain feasibility results; accepted terrain changes; vegetation tiers; materials; audio; distant site representation | Traversal, seams, location transitions, seasonal appearance, frame-time and memory budgets pass on named hardware. Isolate difficult terrain/GPU experiments earlier if they threaten the concept. |
| 4. Living places | Distinct dispositions, site lifecycles, elapsed-time updates, wider discovery/reward patterns | Warnings and withdrawal behave predictably; time skips and reloads do not duplicate loot or erase consequences; decisions provide meaningful variation. |
| 5. Regional breadth and release | Additional climates/content families, rare discoveries, selected integrations, migration support, extended playtests | Sustained journeys remain varied; supported combinations pass; old saves upgrade safely; packaged mod installs and diagnoses failures clearly. |

Milestones are evidence gates rather than fixed dates. Small feasibility experiments can precede a milestone without turning into premature full subsystem implementation.

## Testing strategy

- **Automated invariants:** stable IDs, independent random streams, deterministic neighbour decisions, reserved footprint clearance, schema/asset validation, identical terrain border samples where applicable, persistence round trips, and migration fixtures. Use fixed seeds and generated adverse cases.
- **Engine integration:** foot/horse traversal, spawning across terrain boundaries, floating origin, terrain recycling, save/load inside a site and during an encounter, fast travel, teleportation, death/reload, interior entry/exit, storms, night, seasonal changes, shorelines and location approaches.
- **Performance:** a named baseline machine, resolution, DFU settings and build. Compare unmodded and modded routes. Measure CPU/GPU frame time, high-percentile frames and worst hitches, resident memory/VRAM, streaming queue depth, garbage allocation after warm-up, and growth after repeated loops. A 60 FPS goal implies about 16.7 ms for the entire frame; set the mod's incremental budget from baseline measurements. Pooling alone does not establish absence of allocation or stutter.
- **Experience:** blind route choices and longer free exploration. Record repeated content, cue readability, detour rate, discovery timing, reward usefulness, encounter interruption, and what players remember afterward. Object count and average FPS cannot establish that exploration is enjoyable.

Start with a small regression set spanning inland woodland, mountains, desert, wet lowlands, coast, location edges, and chunk corners; expand when actual failure modes justify it. No executable tests have been run: there is no implementation yet.

## Open decisions for the next discussion

1. What should a satisfying 20-minute journey contain, and how long should quiet stretches last?
2. Which rewards should dominate: knowledge and atmosphere, practical travel advantages, treasure, social interaction, or small stories?
3. How much change should a return visit reveal: mostly stable discovery sites, changing occupants, or consequences extending between related sites?
4. What tone and lore boundaries apply to rare mysteries, danger, and ordinary rural life?
5. Which hardware/platforms and existing player saves must the first release support?

The submitted YouTube reference could not be retrieved during this review and was not used as technical evidence. Asset records, game runtime behavior, packaging hooks, and existing-mod compatibility have not yet been tested.
