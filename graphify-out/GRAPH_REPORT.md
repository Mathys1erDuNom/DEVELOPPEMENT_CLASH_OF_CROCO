# Graph Report - DEVELOPPEMENT_CLASH_OF_CROCO  (2026-12-28)

## Corpus Check
- 48 files · ~81,986 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 181 file(s) not represented in the graph (top: .glb 171, (none) 10)
- WARNING: 181 of 229 files seen (79%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 542 nodes · 1744 edges · 22 communities (19 shown, 3 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 16 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Game Actions & Validation
- Guide Generator
- 3D Building Models
- Panel Icons
- Package Dependencies
- Audio
- Server Action Checks
- Database Storage
- Discord Auth
- Village Panel
- 3D Engine & Camera
- TypeScript Config
- Lock & Tests
- Save Schema
- Attack Mode
- Combat Animation
- Model Asset Loader
- Railway Config
- Client Store
- UI Panel
- Mode Base Class
- View & Bar

## God Nodes (most connected - your core abstractions)
1. `villageMode()` - 69 edges
2. `box()` - 45 edges
3. `svg()` - 42 edges
4. `cyl()` - 41 edges
5. `attackMode()` - 37 edges
6. `ball()` - 36 edges
7. `cone()` - 33 edges
8. `shadow()` - 32 edges
9. `rot()` - 25 edges
10. `mesh()` - 24 edges

## Surprising Connections (you probably didn't know these)
- `freeSpot()` --calls--> `canPlace()`  [EXTRACTED]
  server/actions.test.ts → src/economy.ts
- `troopRows` --calls--> `fmtCost()`  [EXTRACTED]
  guide/generate.ts → src/data.ts
- `troopRows` --calls--> `troopMaxLevel()`  [EXTRACTED]
  guide/generate.ts → src/data.ts
- `rich()` --calls--> `newSave()`  [EXTRACTED]
  server/actions.test.ts → src/economy.ts
- `runAction()` --calls--> `migrate()`  [EXTRACTED]
  server/index.ts → src/economy.ts

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Client-server shared rules** — src_economy, src_data, server_index [EXTRACTED 1.00]

## Communities (22 total, 3 thin omitted)

### Community 0 - "Game Actions & Validation"
Cohesion: 0.08
Nodes (91): applyAction(), playerTroop(), centred(), fmtCost(), GOBLIN_BASES, SEARCH_BASES, Trainer, troopMaxLevel() (+83 more)

### Community 1 - "Guide Generator"
Cohesion: 0.05
Nodes (44): buildings, esc(), hutSections, row(), troopRows, Clash of Croco (game), Chief Hut level unlocks buildings, Laboratory troop research (+36 more)

### Community 2 - "3D Building Models"
Cohesion: 0.17
Nodes (61): scaffolding(), scene, aerialBarracks(), airDefense(), BABY_SKIN, babyCroco(), ball(), barracks() (+53 more)

### Community 3 - "Panel Icons"
Cohesion: 0.12
Nodes (46): aerialBarracksIcon(), airDefenseIcon(), babyCroco(), barracks(), bombTowerIcon(), campIcon(), cannon(), cattails() (+38 more)

### Community 4 - "Package Dependencies"
Cohesion: 0.07
Nodes (36): dependencies, fastify@^5.12.8, @fastify/rate-limit@^11.3.1, @fastify/static@^10.1.11, pg@^8.23.1, devDependencies, javascript-obfuscator@^5.12.2, @types/node@^26.6.6 (+28 more)

### Community 5 - "Audio"
Cohesion: 0.11
Nodes (34): applyVolume(), audioCtx(), buffers, COMBAT, music, persist(), playEffect(), saved (+26 more)

### Community 6 - "Server Action Checks"
Cohesion: 0.12
Nodes (14): battleTooFast(), onGrid(), parseAction(), troopKind(), ACTION_LIMIT, app, attacks, BATTLE_LIMIT (+6 more)

### Community 7 - "Database Storage"
Cohesion: 0.17
Nodes (11): Discord login (one save per player), Railway deployment, CHILD_TABLES, joinSave(), Parts, postgresStore(), splitSave(), STATE_KEYS (+3 more)

### Community 8 - "Discord Auth"
Cohesion: 0.22
Nodes (13): avatarUrl(), b64(), cookie(), DiscordUser, discordUser(), newState(), parseCookies(), Session (+5 more)

### Community 9 - "Village Panel"
Cohesion: 0.21
Nodes (14): resColor(), cancel(), loadPlayers(), onAction(), openBase(), openScouted(), search(), select() (+6 more)

### Community 10 - "3D Engine & Camera"
Cohesion: 0.14
Nodes (12): anims, camera, clock, controls, floats, ground, hemi, ray (+4 more)

### Community 11 - "TypeScript Config"
Cohesion: 0.14
Nodes (13): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleResolution, noEmit, skipLibCheck (+5 more)

### Community 12 - "Lock & Tests"
Cohesion: 0.22
Nodes (6): tails, withLock(), isOnline(), lastSeen, ONLINE_MS, touch()

### Community 13 - "Save Schema"
Cohesion: 0.27
Nodes (10): rich(), createSave(), isValidSave(), keepServerFields(), obj(), opt(), fresh(), withoutSecrets() (+2 more)

### Community 14 - "Attack Mode"
Cohesion: 0.23
Nodes (10): three@^0.187.0, three, HEART_MAT, LABEL, reportRaid(), save, world, flap() (+2 more)

### Community 15 - "Combat Animation"
Cohesion: 0.27
Nodes (11): attackMode(), shake(), spawnUnit(), bombBlast(), heart(), levelTag(), projectile(), puff() (+3 more)

### Community 16 - "Model Asset Loader"
Cohesion: 0.44
Nodes (7): building(), cache, get(), loadModels(), troop(), buildingPath(), troopPath()

### Community 17 - "Railway Config"
Cohesion: 0.25
Nodes (7): build, buildCommand, deploy, healthcheckPath, restartPolicyType, startCommand, $schema

### Community 19 - "UI Panel"
Cohesion: 0.48
Nodes (5): refresh(), release(), render(), setPanel(), updateBars()

## Knowledge Gaps
- **2 isolated node(s):** `Stack: Three.js + Vite + Fastify + PostgreSQL`, `Buildings allowed per Chief Hut level`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 118 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `three` connect `Attack Mode` to `Game Actions & Validation`, `Guide Generator`, `3D Building Models`, `Package Dependencies`, `3D Engine & Camera`, `Model Asset Loader`?**
  _High betweenness centrality (0.090) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `villageMode()` (e.g. with `onAction()` and `openBase()`) actually correct?**
  _`villageMode()` has 4 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Stack: Three.js + Vite + Fastify + PostgreSQL`, `Buildings allowed per Chief Hut level` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Game Actions & Validation` be split into smaller, more focused modules?**
  _Cohesion score 0.08101422387136673 - nodes in this community are weakly interconnected._
- **Why does `villageMode()` connect `Game Actions & Validation` to `3D Building Models`, `Audio`, `Village Panel`, `Attack Mode`, `Combat Animation`, `Model Asset Loader`, `UI Panel`?**
  _High betweenness centrality (0.040) - this node is a cross-community bridge._
- **Should `Guide Generator` be split into smaller, more focused modules?**
  _Cohesion score 0.05086071987480438 - nodes in this community are weakly interconnected._
- **Why does `box()` connect `3D Building Models` to `Game Actions & Validation`, `Attack Mode`, `Combat Animation`?**
  _High betweenness centrality (0.034) - this node is a cross-community bridge._