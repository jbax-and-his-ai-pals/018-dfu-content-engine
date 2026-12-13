# Wilderness Emergence: ecosystem comparison and positioning

Research date: November 7, 2026. Status: historical recommendations. At the time of writing, landscape-first development was the working direction, with collections considered as future extensions.

**Subsequently superseded:** the user rejected the landscape-overhaul framing and differentiation through collections. Retain the comparison as research history. [Living-world opportunities](living-world-opportunities.md) is the active investigation; none of this document's recommended scopes is a selected project.

## Scope and evidence

This comparison uses mod authors' descriptions, changelogs, and public source repositories. It is not a hands-on comparison, compatibility certification, performance benchmark, or exhaustive inventory of every DFU mod. No comparison installation or plugin implementation has been made. Search results for other games, modpack collections, and Daggerfall Online/browser forks were excluded from direct DFU feature comparisons.

## Existing work and overlap

| Area | Existing work and documented scope | Implication for this project |
| --- | --- | --- |
| Regional nature distribution | [Wilderness Overhaul](https://www.nexusmods.com/daggerfallunity/mods/390) describes forests, open fields, rainforests, and deserts. | Clustering trees and varying vegetation by climate are established ideas. Compare coherence, transitions, ordinary views, variety, and performance rather than claiming these features are new. |
| Ground-level richness | [Real Grass](https://github.com/Hengle/realgrass-du-mod) provides grass and additional groundcover including plants, flowers, stones, and water plants. | More ground clutter alone provides limited differentiation. Evaluate how near-ground treatment agrees with the wider landscape. |
| Terrain and wilderness destinations | [World of Daggerfall](https://www.nexusmods.com/daggerfallunity/mods/249?tab=description) adds large exterior features and sites including mountains, bandit settlements, ruins, and shrines. Its [terrain project](https://github.com/drcarademono/wod-terrain) also establishes a relevant terrain reference. | This is the closest broad overlap. Mountains, camps, and generated POIs cannot establish uniqueness by themselves. Study its coverage and architecture before deciding what to replace, extend, or complement. |
| Encounters and wildlife | [Warm Ashes](https://www.nexusmods.com/daggerfallunity/mods/520) advertises roaming monsters, wildlife, hunting, travelers, merchants, priests, and integrations. [Advanced Wilderness Encounters](https://www.nexusmods.com/daggerfallunity/mods/671?tab=description) expands wilderness encounter types. | More roadside activity is an occupied area. Our own encounter work should improve the specific experience or support distinctive sites; broad encounter variety may be an integration candidate later. |
| Enemy variety | [Daggerfall Enemy Expansion](https://www.nexusmods.com/daggerfallunity/mods/372) adds monsters and human enemies for wilderness, dungeons, and quests. | Building a large new enemy roster would create a separate major workstream. Habitat, encounter presentation, and regional challenge placement are alternative contributions. |
| Combat catalogue | [Bestiary](https://www.nexusmods.com/daggerfallunity/mods/222?tab=description) tracks kill counts and offers an option to reveal entries only after slaying the relevant creature. | A fight-every-creature checklist is already partially served. Investigate compatibility or a complementary wilderness challenge catalogue before duplicating the entire bestiary. |
| Harvesting and gathering | [Wild Ingredients](https://www.nexusmods.com/daggerfallunity/mods/1292?tab=description) places harvestable ingredients by climate/region, in clusters, with seasonal reduction. [Foraging](https://www.nexusmods.com/daggerfallunity/mods/1260?tab=docs) provides tool-based wilderness gathering activities. | Plants that can be picked are established. A regional flora survey or specimen collection would need additional purpose, feedback, and completeness rules. |
| Discovery of existing locations | [Hidden Map Locations](https://www.nexusmods.com/daggerfallunity/mods/265) conceals locations and reveals them through discovery mechanisms. | Discovering existing map destinations and discovering our generated wilderness features are distinct scopes. Coordinate them if supported later. |
| Travel and encounter delivery | [Basic Roads and Travel Options](https://github.com/ajrb/dfunity-mods), [Things Betwixt](https://www.nexusmods.com/daggerfallunity/mods/987), and [WanderFall](https://www.nexusmods.com/daggerfallunity/mods/1416) respectively address roads/accelerated travel, travel interruptions, and an alternative overland map with encounters. | The project can make travel scenery and destinations better without owning travel mechanics. Fast travel, accelerated travel, and map-based travel require different eventual integration behavior. |
| Archaeological theme and guild progression | [Archaeologists](https://www.nexusmods.com/daggerfallunity/mods/14) adds a history-oriented guild, language-related gameplay, and dungeon locator services. | Archaeology has an existing thematic neighbour. Do not describe that mod as a museum/collection system based on this evidence. A wilderness relic collection would need its own rationale or a later integration. |

The reviewed sources establish substantial overlap with individual proposed features. They do not establish that a competitor lacks any particular unadvertised feature. A unified regional wilderness catalogue spanning landscape features, POIs, specimens, and optional challenges is a possible differentiator to investigate, not a proven first-in-community claim.

## Recommended project identity

**A wilderness expansion that gives the whole Iliac Bay convincing regional landscapes, varied places to discover, and optional collections and challenges worth pursuing across the land.**

The foundation should remain enjoyable when all collection tracking is ignored. The nature work establishes the quality of ordinary outdoor space; generated human traces and destinations add substance; optional goals give interested players direction and completion.

Three plausible scopes:

| Scope | Strength | Cost and weakness | Recommendation |
| --- | --- | --- | --- |
| Landscape overhaul | Focused, directly addresses the user's immediate concern, supports rapid visual iteration. | Heavy overlap with existing terrain/nature mods; long-term goals come from elsewhere. | This is the first deliverable, but need not bound the full project. |
| Wilderness expansion with optional catalogues | Connects regional scenery, discoveries, and bounded player goals. | Requires distinctive content and modest journal/state work once prototyped. | Strongest long-term framing for current intent. |
| Broad wilderness RPG overhaul | Can encompass hunting, factions, survival, crafting, settlement simulation, and progression. | Multiple expensive systems compete with landscape quality and overlap existing mods. | Keep individual ideas available; do not adopt the whole scope as a commitment. |

Uniqueness should be demonstrated by the combination and execution: regional character, coherent landscape composition, coverage of ordinary views, transitions around location edges, memorable content, achievable optional goals, and measured runtime quality. It does not require inventing every subsystem.

## Directions to consider

| Candidate direction | Fit and potential distinction | Recommendation |
| --- | --- | --- |
| Regional landscape composition and location transitions | Directly addresses the confirmed problem; benefits every outdoor player. | Core. Judge against both vanilla and an existing landscape-mod reference setup. |
| Natural feature catalogue | Record distinctive formations, habitats, or landscape feature families. Gives meaning to nature without requiring combat. | Strong candidate for the first optional progression experiment. |
| Landmark and POI collections | Discover a finite set of meaningful sites or archetypes; complete regional sets. | Strong candidate. Determine what makes each entry materially different before increasing counts. |
| Field guide for flora and wildlife | Observation, identification, or specimen collection can connect visual ecology to optional goals. | Promising. Differentiate from ingredient harvesting and Bestiary; observation need not require killing. |
| Regional combat challenges | Seek particular threats, enemy families, named encounters, or site-specific trials. | Consider after the world layer. Native enemies can support a prototype; assess Bestiary/DEX cooperation later. |
| Clues and treasure hunts | Local descriptions, sketch maps, or fragments point toward actual generated landmarks. | Selective later feature. It needs reliably identifiable destinations but no changing-world simulation. |
| Relic collections and displays | Physical finds offer ownership and completion; displays could make progress tangible. | Collection ledger first if desired. A museum, home display system, or guild is a substantial separate extension. |
| Ordinary travelers and occupied camps | Help the land feel inhabited and provide useful services or danger. | Small contextual additions when landscape/placement are ready. Broad encounter systems overlap strongly. |
| Survival, crafting, needs, settlement simulation | Potentially interesting but changes what the player must manage. | Defer or integrate selectively. They are not prerequisites for this project's identity. |
| Map replacement or travel overhaul | Can change how the wilderness is accessed. | Leave to existing systems initially. Preserve later integration possibilities. |
| Huge custom monster roster or universal kill log | Broad content and UI work already has direct neighbours. | Do not make it an early differentiator. Add only genuinely useful wilderness-specific content. |

## Collections that work at this scale

A giant procedural world and finite completion goals can coexist. Most nature and common sites can be abundant or regenerated. Collection objectives should have a bounded definition.

Distinguish three meanings of unique:

1. **Unique category:** encounter one example of each distinct site or feature type. Instances may regenerate; category credit persists.
2. **Unique local destination:** a named site with a stable identity, position, and enough visual character to recognize again. Other world content can remain random.
3. **Unique find:** a collectible identity or specimen entry, obtainable from more than one valid place. Acquiring the entry is permanent even if the spawn source changes.

These options have different costs. A generic camp with a random name does not become a meaningful unique destination. Conversely, useful early collection experiments do not require a bay-wide hand-authored landmark atlas.

Prefer small regional sets and thematic sets that can be finished during ordinary play. Avoid demanding every generated instance in the entire bay. Keep the long-lived catalogue separate from world simulation: recording a discovery or defeat does not require simulating changing ownership or inhabitants.

Fairness requirements, once collection gameplay is introduced:

- Every required entry must be obtainable under the active world configuration. Optional integrations cannot silently add impossible requirements.
- Rare finds need feasible search areas, understandable hints, or bounded bad-luck protection. Increasing rarity alone does not establish depth.
- Reveal categories and progress carefully so the journal can support both completion and surprise. Exact map markers should be a deliberate design choice.
- Avoid permanently missable completion where a transient spawn, failed encounter, or content update can invalidate a save's goals.
- Updates should preserve earned progress and distinguish new optional sets from previously completed ones.
- Rewards can be knowledge, a visual record, titles, trophies, convenience, or modest material benefits. Major statistical bonuses would create another balance commitment.

Illustrative prototype: a woodland regional page with a few distinct natural formations and a few human traces. Finding an example records it with a short description and discovery location. The examples and counts are experiments, not approved content requirements.

## What to decide now versus later

Keep the rapid landscape prototype as the first implementation. Test the nature composition in several regions and location-edge cases before building collection UI. Once meaningful content exists, add one small catalogue experiment to see whether completion makes players notice and seek its variety.

As generated content becomes real, give definitions stable identifiers and useful regional/category metadata. Add saved discovery credit when the first collection actually exists. Avoid building a universal progression framework, integration bus, museum, or authoring platform in anticipation of all possible future directions.

Before committing to replacement of existing landscape systems, perform a controlled reference comparison at matching places, times, settings, and hardware. Candidate reference components are WoD, Wilderness Overhaul, and Real Grass, with exact versions and supported combinations checked first. Compare landscape work separately from encounter/collection work. This gives us evidence about whether to replace, complement, or extend existing work while retaining the user's vanilla-first development baseline.

Suggested questions for further refinement: Should lists mainly record what the player naturally discovers, provide explicit objectives to pursue, or offer both modes? Should natural discoveries, unique destinations, or combat challenges be the first optional collection family? These do not block the landscape prototype.
