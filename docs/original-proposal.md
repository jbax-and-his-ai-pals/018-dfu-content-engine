# Architectural Specification & Implementation Proposal: Project Wilderness Emergence (DFU-WE)

## 1. Executive Summary & Core Objective

The Iliac Bay in vanilla *Daggerfall* encompasses roughly 161,000 square kilometers, yet the space between settlements, temples, and dungeon mounds consists almost entirely of low-frequency, featureless heightmap rolling hills and uniform, sparse billboard trees.

**Project Wilderness Emergence (DFU-WE)** is an open-world procedural content and environmental streaming engine for Daggerfall Unity. It transforms the exterior wilderness from an empty fast-travel corridor into a dense, high-frequency frontier with micro-terrain, natural points of interest, layered 2.5D vegetation, and dynamic encounters.

### Technical Constraints & Pillars

* **Zero Custom 3D Art:** Utilizes 100% native assets from Daggerfall’s `ARCH3D.BSA`, `TEXTURE.xxx`, and billboard flat catalogs (`FLATS.BSA` records). Meshes dynamically inherit regional climate variants (sandstone in Alik'r, frosted slate in Wrothgar, mossy cobblestone in Glenumbra) with zero art pipeline debt.
* **Deterministic Runtime Streaming:** All micro-terrain, rock formations, and micro-POIs calculate on-the-fly using 64-bit spatial hashing seeded from chunk world coordinates. No static geometry data is written to save files.
* **GPU-Instanced Multi-Layer Understory:** Replaces vanilla billboard scatter with an indirect compute-shader pipeline (`Graphics.RenderMeshIndirect`), rendering dense ferns, ground cover, brush thickets, and swaying tree copses at 60+ FPS.
* **Staged Encounter Tension:** Introduces a multi-tier perception and suspicion state machine for roadside camps (Unaware $\rightarrow$ Suspicious $\rightarrow$ Hostile), evoking grounded frontier encounters rather than immediate monster aggro.

---

## 2. Player Experiential Specification

```
                          [The Horizon View: Glenumbra Ridge]

               (Ruin Watchpost)                         (Smoke Plume)
                    _/\_                                      (   )
                   |    |                                      ) (
                 __|____|__                                   (   )
          ______/          \___________________________________| |_______
         /        (Dense Oak Copse)                                      \
        /          /\/\  /\/\                                             \
       /          /    \/    \        [Sunken Creek Bed]                   \
      /__________/____________\______~~~~~~~~~~~~~~~~~~_____________________\
             [Player Position: Terraced Limestone Shelf / Native Trail]

```

### What the Player Sees

* **Terraced Relief:** Ground elevation is not a smooth spline. It exhibits terraced limestone shelves, natural rainwater ruts, scree slopes, and sunken drainage gullies.
* **Dense, Layered Understory:** The ground is covered in ground-hugging clover, bracken ferns, and wild shrubs. Trees stand in tight, natural groves rather than uniform grids. Foliage exhibits synchronized, subtle vertex wind-sway.
* **Distant Navigation Cues:** Rising smoke plumes, weathered stone boundary cairns, and crumbling watchposts break the horizon, providing natural landmarks without relying on HUD compass markers.

### What the Player Hears

* **Dynamic Positional Audio:** Emitters dynamically bind to procedural elements: rushing water near creek beds, crows cawing around old battle cairns, crickets in tall grass, and crackling fire/muffled voices near campsites.

### What the Player Thinks

* *"That smoke plume over the ridge—is it a woodcutter, traveling pilgrims, or highwaymen?"*
* *"If I stay down in this dry creek bed, the brush will mask my silhouette from whatever is up on the cliff."*
* *"Night is falling and the temperature is plummeting. That ruined cellar ahead could provide a dry hearth to pitch a bedroll."*

### What the Player Does

* **Investigate:** Deviates from the road to explore a smoking hearth.
* **Assess Threat:** Approaches a camp. A sentry stands up, blade in hand: *"Keep your distance, stranger."* The player sheathes their steel; the sentry stays wary but does not attack, allowing the player to share the warmth of the fire.
* **Salvage & Discover:** Finds a half-buried stone cairn down a slope. Scraping away moss reveals a rusted strongbox wedged into the rocks containing tarnished septims, a whetstone, and a diary scrap.
* **Take Shelter:** Escapes a sudden highland storm by ducking into a collapsed watchtower cellar, lighting a torch to inspect loot safely away from roaming wildlife.

---

## 3. Architecture & Engine Pipeline

```
+-------------------------------------------------------------------------------+
|                         Daggerfall Unity Engine Hooks                         |
|   +-----------------------+  +--------------------+  +--------------------+   |
|   |    ITerrainSampler    |  | ITerrainTexturing  |  |   StreamingWorld   |   |
|   +-----------+-----------+  +---------+----------+  +---------+----------+   |
+---------------|------------------------|-----------------------|--------------+
                |                        |                       |
+---------------v------------------------v-----------------------v--------------+
|                        Wilderness Emergence Framework                         |
|                                                                               |
|  +---------------------------+   +-----------------------------------------+  |
|  |   MicroTopographySampler  |   |         BiPlanarTerrainTexturer         |  |
|  | - Simplex Domain Warping  |   | - Slope Normal Gradient ($\theta$)      |  |
|  | - Gully / Rut Sculpting   |   | - Dynamic Tri-Blend Splatting           |  |
|  | - Safe Incline Clamping   |   | - Native Climate Index Mapping          |  |
|  +---------------------------+   +-----------------------------------------+  |
|                                                                               |
|  +-------------------------------------------------------------------------+  |
|  |                      Deterministic Spatial Streamer                     |  |
|  | - 64-bit Chunk Coordinate Hashing (FNV-1a Variant)                      |  |
|  | - Vanilla Location Protection Buffer ($R \ge 80\text{m}$)               |  |
|  | - Poisson-Disk Spacing & Density Solvers                                |  |
|  +--------------------+----------------------------------------------------+  |
|                       |                                                       |
|  +--------------------v----+     +-----------------------------------------+  |
|  |   Kitbash Prefab Engine |     |        Indirect Foliage Pipeline        |  |
|  | - JSON Schema Grammar   |     | - Compute Shader Frustum Culling        |  |
|  | - ARCH3D Model Pooling  |     | - Graphics.RenderMeshIndirect (GPU)     |  |
|  | - Dynamic Climate Swaps |     | - Vertex Wind-Sway Displacement         |  |
|  +--------------------+----+     +-----------------------------------------+  |
|                       |                                                       |
|  +--------------------v----------------------------------------------------+  |
|  |              Campfire Perception & Suspicion State Machine              |  |
|  | - State Transitions: Unaware -> Suspicious (Warning) -> Hostile         |  |
|  | - Line-of-Sight, Stance, Weapon-Drawn Checks                            |  |
|  +--------------------+----------------------------------------------------+  |
+-----------------------|-------------------------------------------------------+
                        v
+-------------------------------------------------------------------------------+
|                       Sparse Delta State Serialization                        |
|    - SaveDataExtension: Coordinates, Looted Container Hashes, Cleared Camps   |
+-------------------------------------------------------------------------------+

```

---

## 4. Subsystem Technical Specifications

### 4.1. Micro-Topography Sampler (`MicroTopographySampler.cs`)

* **Interface Target:** `DaggerfallWorkshop.Game.ITerrainSampler`.
* **Execution:** Intercepts `GenerateHeightmap(int mapPixelX, int mapPixelY)` during terrain chunk mesh generation.
* **Mathematical Model:**
1. Base terrain samples vanilla heightmap elevation $H_{\text{base}}$.
2. Absolute world coordinates are domain-warped using a 2-octave Simplex noise function:

$$X' = X_{\text{world}} + \alpha \cdot \mathcal{N}_1(X_{\text{world}} \cdot f_1, Z_{\text{world}} \cdot f_1)$$


$$Z' = Z_{\text{world}} + \alpha \cdot \mathcal{N}_2(X_{\text{world}} \cdot f_1, Z_{\text{world}} \cdot f_1)$$


3. High-frequency micro-relief noise $\mathcal{N}_{\text{micro}}$ is applied:

$$H_{\text{final}} = H_{\text{base}} + \beta \cdot \mathcal{N}_{\text{micro}}(X', Z') + \gamma \cdot \text{Terrace}(H_{\text{base}})$$


4. **Slope Clamping Invariant:** To prevent character controller sliding, slopes are checked against $S = \nabla H_{\text{final}}$. If $S > 32^\circ$, $H_{\text{final}}$ is smoothed toward adjacent heights via a Gaussian kernel.



### 4.2. Slope & Bi-Planar Texturer (`BiPlanarTerrainTexturer.cs`)

* **Interface Target:** `DaggerfallWorkshop.Game.ITerrainTexturing`.
* **Execution:** Assigns texture tile indices per terrain quad on the generated terrain mesh.
* **Rules:**
* $\theta < 20^\circ$: Lowland base terrain (Soil, Meadow, Sand, depending on region).
* $20^\circ \le \theta < 45^\circ$: Scree, gravel, and weathered roots.
* $\theta \ge 45^\circ$: Sheer rockface / cliff bedrock.
* Automatic Climate Mapping: Evaluates `DaggerfallUnity.Instance.ContentReader.MapFileReader.GetClimateIndex(mapPixelX, mapPixelY)` and pulls corresponding rock and soil tiles directly from `TEXTURE.xxx`.



### 4.3. Indirect GPU Foliage Pipeline (`IndirectFoliageRenderer.cs`)

* **Pipeline:** Compute Shader + `Graphics.RenderMeshIndirect`.
* **Buffer Architecture:**
* **Input Buffers:** Chunk heightmap texture, density mask, wind vector buffer.
* **Compute Pass:**
* Evaluates spatial noise.
* Samples slope; rejects placements where $\theta > 35^\circ$ or altitude is below sea level.
* Performs camera frustum culling directly in the compute kernel.
* Appends valid transformation matrices (`float4x4`) into `StructuredBuffer<InstanceData>`.


* **Draw Pass:** Issues a single indirect draw call per texture atlas (`TEXTURE.200` through `TEXTURE.216`) using an `ArgsBuffer`.


* **Wind Sway Shader:**
* Billboard vertex shader applies dynamic horizontal displacement:

$$\Delta x = \sin(\omega t + \vec{P}_{\text{world}} \cdot \vec{k}) \cdot \text{Height} \cdot A_{\text{wind}}$$





### 4.4. Deterministic POI Streamer (`SpatialPOIStreamer.cs`)

* **Engine Events:** Listens to `StreamingWorld.OnChunkLoaded` and `StreamingWorld.OnChunkUnloaded`.
* **Exclusion Zone Guard:** Before evaluating placement, queries `DaggerfallUnity.Instance.ContentReader.MapFileReader.GetLocation(mapPixelX, mapPixelY)`. If a vanilla location exists within 80 meters, procedural placement halts.
* **Deterministic Coordinate Hash:**
```csharp
public static uint ComputeSpatialHash(int chunkX, int chunkZ, uint seed = 0x811C9DC5)
{
    unchecked
    {
        uint hash = seed;
        hash = (hash ^ (uint)chunkX) * 0x01000193;
        hash = (hash ^ (uint)chunkZ) * 0x01000193;
        return hash;
    }
}

```


* **Cadence & Density Ratios:**
* Evaluated across an 80m grid cell matrix.
* 65% Probability: Natural feature (rock outcrop, fallen log, hollow trunk).
* 25% Probability: Micro-POI (cairn, trail marker, single grave, lean-to).
* 10% Probability: Interactive Encounter (inhabited campsite, ruined cellar, trapped cache).



### 4.5. Staged Perception State Machine (`CampfireEncounterController.cs`)

Attached to all humanoid camp spawns:

```
  +------------------+
  |     UNAWARE      | <--- (Player remains outside 25m or undetected)
  | - Sit by fire    |
  | - Ambient audio  |
  +--------+---------+
           |
           | Player enters 25m detection bubble
           v
  +------------------+
  |    SUSPICIOUS    | <--- (Player enters 12-25m range)
  | - Sentry stands  |
  | - Weapon readied |
  | - Verbal warning |
  +--------+---------+
           |
     +-----+-----+
     |           |
     | Player    | Player ignores warning / draws weapon
     | sheathes  | or enters < 8m
     | weapon    v
     |      +------------------+
     |      |     HOSTILE      |
     |      | - Alarm raised   |
     |      | - Combat aggro   |
     |      +------------------+
     v
  +------------------+
  |     PACIFIED     |
  | - Allows resting |
  | - Campfire buff  |
  +------------------+

```

* **Sensory Checks:**
* Checks player weapon status via `GameManager.Instance.WeaponManager.ScreenWeapon.ShowWeapon`.
* Computes line-of-sight raycasts against terrain and obstruction colliders.
* Tests player `Stealth` and `Streetwise` skill attributes to scale detection cones.



---

## 5. Kitbash Grammar Specification (JSON Blueprint Schema)

All micro-POIs are compiled into human-readable, data-driven JSON definitions stored in `StreamingAssets/WildernessEmergence/Prefabs/`.

### Complete Specification: `poi_highrock_camp.json`

```json
{
  "id": "poi_highrock_camp",
  "category": "EncounterCamp",
  "climateRestrictions": ["Woodlands", "HauntedWoodlands"],
  "minElevation": 50.0,
  "maxElevation": 800.0,
  "maxSlope": 12.0,
  "footprintRadius": 8.0,
  "components": [
    {
      "type": "Mesh",
      "modelId": 41116,
      "description": "Weathered timber lean-to support",
      "localPosition": [0.0, 0.0, 0.0],
      "localRotation": [0.0, 35.0, 0.0],
      "localScale": [1.0, 1.0, 1.0],
      "hasCollider": true
    },
    {
      "type": "Mesh",
      "modelId": 41130,
      "description": "Canvas lean-to roof tarp",
      "localPosition": [0.1, 0.9, -0.1],
      "localRotation": [12.0, 35.0, 0.0],
      "localScale": [1.0, 1.0, 1.0],
      "hasCollider": true
    },
    {
      "type": "Mesh",
      "modelId": 41210,
      "description": "Campfire pit stones",
      "localPosition": [2.2, 0.0, 1.5],
      "localRotation": [0.0, 0.0, 0.0],
      "localScale": [1.0, 1.0, 1.0],
      "hasCollider": false
    },
    {
      "type": "LightSource",
      "color": [1.0, 0.6, 0.2, 1.0],
      "intensity": 2.2,
      "range": 12.0,
      "localPosition": [2.2, 0.3, 1.5],
      "flicker": true
    },
    {
      "type": "Billboard",
      "archive": 200,
      "record": 1,
      "description": "Bedroll on ground",
      "localPosition": [-0.6, 0.0, 0.4],
      "localRotation": [0.0, 35.0, 0.0],
      "hasCollider": false,
      "isRestSpot": true
    },
    {
      "type": "Billboard",
      "archive": 210,
      "record": 14,
      "description": "Camp supply chest",
      "localPosition": [-1.2, 0.0, -0.8],
      "localRotation": [0.0, 0.0, 0.0],
      "hasCollider": true,
      "isLootContainer": true,
      "lootTable": "BanditCampSupplies"
    },
    {
      "type": "NPCSpawn",
      "npcType": "HumanBanditOrWanderer",
      "localPosition": [1.8, 0.0, -0.5],
      "behaviorController": "CampfireEncounterController",
      "baseDisposition": "Suspicious",
      "factionId": 501
    }
  ]
}

```

---

## 6. Implementation Roadmap for Coding Agents

Execute this phased roadmap sequentially within the IDE:

### Phase 1: Micro-Topography & Splatting

* **Goal:** Break the flat polygon aesthetic of the wilderness.
* **Files:**
* `Scripts/Terrain/MicroTopographySampler.cs` (Implements `ITerrainSampler`).
* `Scripts/Terrain/BiPlanarTerrainTexturer.cs` (Implements `ITerrainTexturing`).


* **Acceptance Criteria:**
1. The terrain heightmap exhibits natural terracing and dry drainage channels.
2. Steep slopes ($\ge 45^\circ$) automatically transition to regional rockface textures.
3. No physics holes or seam cracking appear between chunk boundaries during travel.
4. The player character controller and horse mounts traverse inclines without sliding.



### Phase 2: Compute Shader GPU Foliage

* **Goal:** Deliver dense ground-cover vegetation with high frame-rate stability.
* **Files:**
* `Shaders/Compute/FoliageFrustumCull.compute`.
* `Shaders/FoliageBillboardWind.shader`.
* `Scripts/Rendering/IndirectFoliageRenderer.cs`.


* **Acceptance Criteria:**
1. Over 10,000 ground foliage instances render per active cell.
2. Ground clutter instances (ferns, clover, mushrooms) have no collision overhead.
3. Continuous 60+ FPS on mid-range hardware during full-speed horse traversal.
4. Foliage respects regional climates (arid scrubs in Alik'r, lush ferns in Glenumbra).



### Phase 3: Spatial Streaming & Kitbash Prefab Engine

* **Goal:** Deterministically stream modular 3D micro-landmarks.
* **Files:**
* `Scripts/Streaming/SpatialHashStreamer.cs`.
* `Scripts/Grammar/KitbashPrefabManager.cs`.
* `Scripts/Grammar/KitbashComponent.cs`.
* 15 base JSON prefabs in `StreamingAssets/WildernessEmergence/Prefabs/`.


* **Acceptance Criteria:**
1. Micro-POIs appear consistently based on spatial coordinates across reloads.
2. Prefabs never spawn inside vanilla cities, dungeons, or temples ($80\text{m}$ buffer verified).
3. Object pooling manages all spawned meshes to eliminate memory allocations and garbage collection stutter during movement.



### Phase 4: Encounters, Audio & Persistence

* **Goal:** Populate the world with interactive camps and reliable save states.
* **Files:**
* `Scripts/Encounter/CampfireEncounterController.cs`.
* `Scripts/Audio/WildernessAudioEmitter.cs`.
* `Scripts/Save/WildernessSaveExtension.cs` (Implements `SaveDataExtension`).


* **Acceptance Criteria:**
1. Approaching an inhabited campsite triggers a staged warning state before combat ensues.
2. Sheathing weapons near neutral camps permits resting and grants a warmth bonus.
3. Opening loot containers or clearing bandit camps persists accurately in DFU save files without altering raw terrain data.



---

For a visual breakdown of modern projects revitalizing the game's systems and world, see [Daggerfall Unity Modding in 2026](https://www.youtube.com/watch?v=uYupNYlx8Xw).

This video highlights recent community achievements in pushing Daggerfall Unity's modding capabilities far beyond its classic 1996 limits.