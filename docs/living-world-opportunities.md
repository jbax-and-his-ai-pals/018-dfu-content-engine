# Living-world opportunities: research after the wilderness pivot

November 7, 2026. Status: initial evidence-backed shortlist, not a selected design or implementation plan.

## Current instruction

Stop pursuing a standalone wilderness overhaul. The user considers its overlap with existing work too substantial to justify it as a unique, ambitious project. Adding collections does not resolve that objection.

Investigate two directions: complementary work around the existing ecosystem, and other distinctive ways to make the world feel alive and worth exploring. Retain rapid prototype iteration as a preference. Former constraints about owning terrain, starting from vanilla alone, avoiding all temporal systems, or prioritizing a collection journal are not requirements for this new investigation.

## Method and limitations

Sources below are author descriptions, changelogs, and public repository documentation. They establish advertised scope and some extension mechanisms; they do not demonstrate quality, compatibility, absence of competing projects, or current released API behavior. No mods have been installed or tested. Potential gaps are explicitly hypotheses.

Novelty must be assessed at the interaction level: what can a player perceive, infer, choose, or change that the installed ecosystem does not already provide? A new project name, more random variations, or a larger feature bundle is insufficient evidence.

## New overlap found

| Existing work | Documented scope relevant to the pivot | Consequence |
| --- | --- | --- |
| [Location Loader](https://github.com/KABoissonneault/DFU-LocationLoader) | Provides prefab/instance infrastructure used by other mods. Documentation distinguishes location and decoration instances; it documents enemy/treasure markers, IDs, placement and road exclusions. Its marker table lists quest person/item markers as unsupported. | Concrete extension foundation. Verify released behavior and source before interpreting unsupported quest markers as an unresolved integration gap. Do not describe existing camps as purely decorative. |
| [WoD](https://github.com/drcarademono/world-of-daggerfall) and [GIS Construction Set](https://github.com/drcarademono/GIS-construction-set) | Existing content library and tools for placing exterior content at large scale. | Content and placement infrastructure already exist. New functionality or focused content can potentially use them. Exact integration hooks and data access still need inspection. |
| [Atlas of the Iliac Bay](https://www.nexusmods.com/daggerfallunity/mods/1198?tab=description) | Place names consider nearby WoD features, Wilderness Overhaul vegetation, Basic Roads junctions, services, lore, and relationships among locations. | Geographic coherence and place identity are already an explicit complementary project. Naming existing features is not a fresh angle by itself. |
| [Rumors of the Iliac Bay](https://www.nexusmods.com/daggerfallunity/mods/199?tab=description) | Adds news/rumor material. The [author's clarification](https://www.nexusmods.com/daggerfallunity/mods/199?tab=posts) describes it as flavor text without related quests. | Testable distinction between ambient prose and information grounded in actual installed exterior content. Native quests already use actionable rumors, so actionable dialogue alone is not novel. |
| [DoomFeud](https://www.nexusmods.com/daggerfallunity/mods/1214?tab=description) | Expands Power Struggle with town events associated with war, plague, famine, and other political/social conditions. | Giving background politics visible local manifestations is occupied territory. A candidate must add a specific missing interaction or connection. |
| [WanderingNPCs](https://www.nexusmods.com/daggerfallunity/mods/1362?tab=description) | Advertises travelers heading toward towns, wayside rest/camping, contextual conversation, trading, and reactions to monsters. | Travelers with destinations and schedules are not sufficient differentiation. Any logistics proposal needs to establish something beyond moving merchants and encounter scenes. |
| [ArtixFire's Economy Mod](https://www.nexusmods.com/daggerfallunity/mods/1129?tab=description) | Advertises production, consumption, caravan trade, bulk cargo, regional markets, seasons, and event-driven prices. | A trade simulation already exists. Determine whether its logistics are physically represented, whether player interventions affect it, and what integration it exposes. |
| [Hunter's Instincts](https://www.nexusmods.com/daggerfallunity/mods/1207) | Generates directional/distance-aware creature messages from nearby active enemies, including DEX support. | Creature awareness and sensory flavor already exist. Tracks/evidence would need to support investigation beyond a nearby-enemy detector. |
| [Rituals and Rites](https://www.nexusmods.com/daggerfallunity/mods/1061) | Adds witch-coven rituals and uses rumors as hints. | Ritual services and lore-guided progression already have a neighbour. A cultural/calendar proposal must establish its actual additional experience. |
| [NPC Minds](https://www.nexusmods.com/daggerfallunity/mods/1465) | The author advertises jobs, routines, social memory, and town life. This very broad claim has not been validated here. | Do not assume NPC relationships and persistent memory are empty territory. Evaluate actual implementation if considering that direction. |

## Track A: complement or extend existing projects

### A1. Existing exterior sites as quest and interaction locations

Candidate experience: a job, local need, or encounter uses a real installed exterior site. A WoD watchtower could be a rendezvous, a missing person's last known destination, a refuge, or a location used by patrols. Existing camps already have enemies and loot; the increment must be a genuinely different use.

Possible form: a focused add-on, contributed Location Loader capability, or content pack, depending on what the source audit reveals. Avoid replacing the landscape or loader.

Evidence to seek: stable enumeration/identity of sites; which instance types are addressable; existing quest integration and extensions; supported spawn roles; quest state across unload/reload; ownership of any enemies/loot. The README's unsupported quest-marker entries are a concrete starting question, not a conclusion about all current functionality.

Small proof if selected: one existing site used as a rendezvous, with a noncombat choice and reliable reload behavior. This is an integration experiment, not an early promise of procedural quest generation across every site.

Reject or narrow if current releases already provide equivalent exterior-site quest support or the proposed content is merely another fetch/kill task.

### A2. Local knowledge grounded in installed places and events

Candidate experience: townspeople, road travelers, maps and notices refer consistently to real landmarks, routes, services, and current circumstances. Knowledge can be geographically limited, incomplete, or stale in understandable ways. Following a report leads to something identifiable in the world.

Potential partners: WoD/Location Loader for sites, Atlas for meaningful names, roads/travel mods for routes, and event mods for actual conditions. A1 and A2 could combine later, but test them independently first.

Evidence to seek: how much native quests, Atlas, travel mods, and rumor mods already connect; whether geographic descriptions can be generated reliably; how identifiers survive renaming/content updates; whether an NPC can know something useful without revealing every hidden place.

Small proof if selected: one accurate local report with landmark-based directions to an existing modded site. Compare it with native quest rumors and map markers to establish an actual experiential increment.

Reject if it amounts to ambient random prose, a location tooltip, or a differently styled quest marker.

### A3. Consequences shared between travel, sites, and regional conditions

Candidate experience: one grounded situation appears through several existing systems. A disrupted route could produce a warning, a meaningful encounter near an existing site, and a local practical consequence; resolving it updates those manifestations consistently.

This is a possible ambitious direction. It needs a focused causal model and data ownership agreement, not a continuous simulation of the entire bay.

Evidence to seek: DoomFeud and economic-mod behavior; whether their conditions can be observed/changed; whether caravan outcomes already have consequences; how to preserve classic quests and avoid contradictory scenes. Do not spawn a duplicate independent war/plague/economy system under a new name.

Small proof if selected: a single situation whose report, physical encounter, and consequence agree before and after one player action.

Reject or contribute upstream if an existing project already implements the same causal loop. Defer if integration would require brittle duplication of private state.

## Track B: other ways to make the world alive and explorable

### B1. Tracking and investigation through environmental evidence

Candidate experience: tracks, damaged ground, feeding signs, abandoned belongings, and other evidence let players infer activity and follow it. Evidence should have a real cause and useful spatial/temporal meaning. Some traces can remain after their source moves away or unloads.

Distinct question: can the player reconstruct what happened and find a source or destination, rather than simply receive a proximity alert? Warm Ashes hunting and Hunter's Instincts are the first comparisons.

Small proof if selected: one short evidence trail from an existing encounter to a real destination, with an inspectable clue and meaningful choice at its end. Investigate weather/age effects only if the basic inference works.

Risk: misleading traces, excessive visual noise, sources disappearing through streaming, and a technical trail system with little playable deduction. No comprehensive physical-tracking/ecology gap has been established by the search.

### B2. Regional culture expressed through public activity

Candidate experience: local observances, fairs, pilgrim gatherings, rites, seasonal work, or temporary services make places worth visiting for reasons tied to region and time. This can work in towns, at existing shrines, or along established routes.

Evidence to seek: native calendar/holiday behavior, religion/pilgrimage mods, event mods, current cultural content and NPC systems. Decorations or text alone may add atmosphere but may not justify an ambitious new project.

Small proof if selected: one regional observance at an existing site that visibly changes activity and offers a distinctive participation choice. A complete festival calendar is not required to evaluate it.

Risk: large bespoke authoring cost, missed-event frustration, lore coherence, and overlap not yet mapped. Keep as a research candidate rather than a leading recommendation.

### B3. Economic activity the player can encounter and affect

Candidate experience: deliveries, working parties, escorts, route disruption, or recoveries connect actual places and produce outcomes recognized by the relevant system. Signs of work and transport would express those relationships physically.

This overlaps A3 but starts from everyday livelihoods rather than regional crises. Moving traders already exist, and economy simulation already exists; investigate their connection before claiming a gap.

Small proof if selected: one real delivery whose completion/failure is recognized by an economic or local service system, with an observable opportunity for the player to intervene.

Risk: navigation, waiting for actors, time acceleration, unloaded simulation, and a dependency that exposes no usable integration. If the existing economy already does this, consider improving its embodiment or contributing rather than creating a rival.

## Initial research priority

1. **A1: exterior-site interactions and quest support.** Strongest concrete extension foundation and the most specific source-documentation question.
2. **A2: local knowledge grounded in existing content.** Strong potential connection among complementary mods; must surpass native actionable quest rumors.
3. **B1: evidence and tracking.** A plausible new exploration activity, with novelty and feasibility still uncertain.
4. **A3/B3: connected consequences and livelihoods.** Ambitious, but assess existing simulation/integration first.
5. **B2: cultural activity.** Worth investigating, with lower confidence in novelty and potentially high authoring cost.

These are research priorities, not a request to choose a project from titles alone. A combined A1/A2 direction is plausible, but selection should follow a targeted source audit and actual comparison scenario.

## Decision gate before choosing an implementation

For each surviving candidate, record the exact existing feature that comes closest, the additional player action or understanding, the dependency/extension boundary, unresolved save/streaming issues, and a tiny demonstration that can establish value. Also record the finding that would invalidate the proposal.

Choose between an independent complementary mod, an add-on/content pack, and an upstream contribution based on that evidence. A broad interoperability framework is not a first deliverable. Collections can be reconsidered if a selected mechanic gives them purpose; they are not the current project identity.

No author contact, downloads, environment installation, source modification, or runtime tests have occurred in this research pass. The existing documents are historical and no replacement project has been approved.
