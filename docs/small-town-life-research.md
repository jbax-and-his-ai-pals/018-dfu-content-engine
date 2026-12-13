# Small-town life and individual townspeople

Research date: November 7, 2026. Status: exploration of the user's new interest; no implementation selected. Descriptions below are documented features or author claims, not runtime verification. No mod combination has been installed or certified compatible.

## Question

How much work already makes random town crowds into recognizable people? Could the player establish a life in an existing small town, with relationships and recurring activities reminiscent of Stardew Valley?

Assessment: many component mechanics exist, and a very recent mod directly claims broad social simulation. A cohesive, dependable small-town life experience has not been established by this research. We should evaluate that closest competitor before claiming a unique opportunity.

## Existing work

| Area | Existing work | What it establishes and what remains uncertain |
| --- | --- | --- |
| Crowd variety | [Villager Immersion Overhaul II](https://www.nexusmods.com/daggerfallunity/mods/7) | The page describes a pre-alpha rebuild adding varied NPCs, with population, race, portrait, clothing, and weather-related goals. Roadmap items are not all delivered features. It does not establish a persistent town relationship system. |
| Situated town activity | [Lively Cities](https://www.nexusmods.com/daggerfallunity/mods/239?tab=docs) | Adds placed NPCs such as patrons, priests, commoners, children and performers; supports interaction, some guild recognition, day/night appearances and weather conditions. This improves town activity but does not by itself demonstrate resident biographies or long-term personal relationships. |
| Broad social simulation | [NPC Minds 1.6](https://www.nexusmods.com/daggerfallunity/mods/1466?tab=description) | Advertises personal identities/memory, relationships, romance, marriage, work, social events, companions and quests. The author describes optional AI conversation with offline functionality. Released in early November 2026; its broad behavior has not been validated here. It is the most direct overlap to assess. |
| Older social-system limitations | [NPC Minds 1.5 documentation](https://www.nexusmods.com/daggerfallunity/mods/1465) | Describes much town life through conversation/journals rather than new farming/cooking animations, warns that random walkers with the same name need not be the same person, and stores much memory per character rather than per save slot. These are documented 1.5 semantics, not proven limitations of 1.6. Check what changed. |
| Earlier romantic relationships | [Prostitutes and Lovers, author's catalogue](https://harbinger451.co.uk/daggerfall01) | Includes longer-term affairs/relationships. Relevant overlap with romance, without establishing an integrated town-life simulation. |
| Living in a chosen village | [Iliac Bay Real Estate, author announcement](https://forums.dfworkshop.net/viewtopic.php?t=5523) | Explicitly supports purchasing residences in small settlements and farmsteads, beyond bank-selected properties. Current behavior and interaction with other housing/social mods need testing. |
| Making a home | [Decorator](https://www.nexusmods.com/daggerfallunity/mods/70?tab=description) | Furniture, containers, lights and other decoration for player homes/ships. It supplies domestic customization; social residence rules are separate. |
| Crop growing | [Farmerfall](https://www.nexusmods.com/daggerfallunity/mods/1419) | Early release: seed extraction, planting, timed growth, harvesting and saved crops. Planting is limited to farm-type locations, excluding town/wilderness planting. This is a modest farming foundation, not evidence of animals, irrigation, seasonal crop planning or a complete farm economy. |
| Business ownership | [Acquisition](https://www.nexusmods.com/daggerfallunity/mods/261?tab=description) and [Landlord](https://www.nexusmods.com/daggerfallunity/mods/982?tab=description) | Shop/tavern contracts with monthly income and property rental respectively. Ownership income differs from actively running a shop and building relationships with customers. |
| Recurring pastimes/work | [Author catalogue for Bards and Balladeers and Games and Gambling](https://harbinger451.co.uk/daggerfall01), [Foraging](https://www.nexusmods.com/daggerfallunity/mods/1260?tab=docs) | Performing for money, games/challenges and tool-based gathering provide non-dungeon activities. Repeatability, cleanup and integration with persistent residents require validation. These are examples to investigate, not a recommended installation bundle. |

## How close is it to the intended experience?

Separate several levels that a feature checklist can obscure:

1. **A place to live:** housing and furnishing have direct existing solutions.
2. **Things to do nearby:** several gathering, farming, performance and ownership systems exist, with differing scopes and maturity.
3. **Familiar neighbors:** requires durable identities across time, interiors, town boundaries, saves and revisits. Broad claims exist; reliable embodiment and persistence remain untested.
4. **A community:** requires relationships among residents as well as with the player, predictable routines and shared local context. A biography or conversation history is insufficient evidence on its own.
5. **An integrated life loop:** local work, resources, spending, social visits and longer-term goals reinforce each other over many days. No tested configuration demonstrating this whole loop was established here.

We cannot responsibly assign a completion percentage or development estimate from mod pages. The ingredients are available in greater breadth than the original wilderness investigation suggested; how well they work together is the unresolved question.

## What individual residents need

Suggested evaluation criteria, not an architecture commitment:

- A stable identity and recognizable appearance; a resident remains that person rather than another procedural passerby with the same name.
- A meaningful place in town: home, occupation, destinations and a few routines the player can learn.
- Preferences, concerns and distinctive responses that influence interactions.
- Several personal relationship dimensions where useful: familiarity, trust, affection, respect or grievance; a single friendliness number need not carry everything.
- Relationships to other residents, so the town has social context beyond the player.
- Opportunities to do something together: help, share a meal, play a game, exchange useful gifts, perform work, settle a dispute or undertake a local outing.
- Consistent save/load and time-skip behavior. Clarify whether loading an earlier save restores social state, especially for systems storing external per-character memory.

AI dialogue is one presentation option. Residents, rules and meaningful actions can also be built with authored/templated dialogue. We should evaluate the preference rather than treating AI chat as synonymous with individual people.

## A defensible project opportunity, if comparison supports it

An optional system that makes an existing settlement a place the player can belong: a manageable recurring resident population, learnable routines, local livelihoods and lasting relationships, with other mods supplying housing, activities or appearance where appropriate.

This is a candidate framing, not an established empty niche. NPC Minds is a direct competitor on advertised scope. A new project must identify a concrete missing quality, interaction or integration after evaluation; simply proposing persistence, friendship or marriage would repeat that overlap.

For a small town, a recurring core cast plus occasional visitors may be more legible than attempting to make every passing sprite equally important. A prototype can use one existing settlement without committing the finished system to a single authored town. Later options include procedural residents with authored role templates, specific authored town packs, or a hybrid.

## Closest-comparison test before design selection

Use an isolated test environment if installation is later authorized. No such installation has occurred.

Pick one suitable existing settlement and inspect a handful of residents. Meet them, enter their workplaces/homes, advance a day, leave town and return, save/reload, and load an earlier save. Record whether identity, appearance, location, relationship and remembered events agree.

Then evaluate an ordinary morning/evening, one favor or shared activity, a few days away, and a return visit. For NPC Minds, separately examine offline social behavior, AI conversation, on-screen actions, and off-screen journal reports. Check whether generated dialogue reliably corresponds to executable actions.

Only after that should we decide whether the work is a new resident system, a companion integration among existing mods, a content pack of richer personalities/local events, or an improvement to an existing project.

Questions that would shape a later design: should the focus be ordinary friendship/community or also romance/family? Is AI conversation desirable, optional, or unwanted? Should the finished system work in many existing towns, or deliver deeper authored life in selected towns? These do not prevent the present comparison research.
