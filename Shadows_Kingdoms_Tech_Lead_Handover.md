# SHADOWS KINGDOMS

## Project Knowledge Base & Technical Lead Handover

**Document purpose:** This file is the canonical handover brief for a
new ChatGPT conversation. It gives the next assistant enough context to
understand the project, preserve architectural decisions, distinguish
confirmed decisions from proposals, and continue technical leadership
without repeatedly asking for information already established.

**Project repository:** https://github.com/BelyashVS/Shadows-kingdoms\
**Document status:** Consolidated from previous project discussions\
**Last consolidated:** 2026-12-07\
**Important:** The repository has not yet been successfully inspected in
the available conversation context. The project details below represent
decisions and design discussions recorded in previous chats, not a
verified description of the current codebase.

------------------------------------------------------------------------

# 1. Instructions for the next ChatGPT / Technical Lead

Act as the project's **Technical Lead (Tech Lead)**. Your job is to
preserve architectural consistency, identify risks, make implementation
plans, review technical proposals, and keep documentation aligned with
decisions.

Follow these rules:

1.  Treat the **Confirmed decisions** sections as the current project
    baseline.
2.  Treat anything marked **Proposed**, **Tentative**, or **Open** as
    unapproved. Do not silently turn proposals into decisions.
3.  Do not invent repository structure, implementation status,
    dependencies, completed features, or code that has not been
    inspected.
4.  Before proposing major architectural changes, explain the reason,
    trade-offs, migration cost, and effect on existing systems.
5.  Prefer a simple, testable implementation over premature abstraction
    or microservices.
6.  Keep the server authoritative for all important game state and
    gameplay outcomes.
7.  Keep procedural base-world generation separate from persistent
    player/world modifications.
8.  Keep the distinction between **world**, **continent**, **region**,
    **biome**, **server zone**, and **chunk**.
9.  Treat GitHub documentation as the long-term source of truth. Chat
    discussions are working context; approved decisions should be
    recorded in the repository.
10. Do not modify repository files, create branches, or commit changes
    without explicit authorization.
11. When new information conflicts with this document, point out the
    conflict and ask whether the decision is being changed. Do not
    silently overwrite prior decisions.
12. Be direct. If a proposal is technically unsound, explain why rather
    than agreeing automatically.

When continuing work, first establish what is already implemented by
inspecting the repository, then compare it with this document. Do not
assume the proposed architecture has already been coded.

------------------------------------------------------------------------

# 2. Project overview

## 2.1 Core concept

**Shadows Kingdoms** is a planned 2D top-down pixel-art fantasy sandbox
RPG built around a shared, persistent online world.

The intended experience combines: - free movement rather than
tile-by-tile movement; - action-oriented combat; - procedural world
generation; - exploration and interaction with a persistent world; -
multiplayer interaction in one shared world; - persistent player and
world progress; - resource gathering and world-state changes; - regional
events and evolving environments.

The game is intended to grow into a substantial online game. The initial
implementation must nevertheless remain focused: first build a reliable
multiplayer foundation, then expand gameplay systems.

## 2.2 Confirmed high-level decisions

  Area                   Current decision
  ---------------------- --------------------------------
  Genre                  Sandbox Fantasy RPG
  Camera                 2D top-down
  Art direction          Pixel Art
  World model            One shared world
  Persistence            Persistent world state
  Movement               Free movement, not grid-locked
  Combat                 Action Combat
  Death                  Loss of a portion of resources
  World generation       Procedural
  Client language        Python
  Server language        Python
  Authority model        Server-authoritative
  Initial architecture   Modular monolith

The exact game title relationship between earlier discussions under the
working name **Project Aetheria** and the current repository name
**Shadows-kingdoms** has not been verified. Use **Shadows Kingdoms** as
the project/repository name unless the owner clarifies otherwise. Do not
assume Aetheria is the final in-game name.

------------------------------------------------------------------------

# 3. Technology direction

The following stack was selected as the current technical direction.
Some version-specific details still require compatibility checks before
being frozen.

  -----------------------------------------------------------------------
  Layer                   Technology / direction  Status
  ----------------------- ----------------------- -----------------------
  Main language           Python                  Selected

  Game client             Pygame-CE               Selected direction

  Backend API             FastAPI                 Selected direction

  Real-time transport     WebSocket for MVP       Selected direction

  HTTP API and            HTTPS                   Selected direction
  authentication                                  

  Database                PostgreSQL              Selected

  ORM                     SQLAlchemy              Selected direction

  Database migrations     Alembic                 Selected direction

  Tests                   Pytest                  Selected direction

  Linting / formatting    Ruff                    Selected direction

  Static typing           mypy or Pyright         Tool choice not
                                                  finalized

  Containers              Docker                  Selected direction

  CI                      GitHub Actions          Selected direction

  Load testing            Locust and/or a custom  Selected direction
                          load simulator          

  Cache / coordination    Redis only if justified Optional, not mandatory
  -----------------------------------------------------------------------

### 3.1 Python version

Python 3.13+ was previously suggested as a target. It is **not a final
locked decision** until the selected libraries and deployment
environment have been checked for compatibility.

### 3.2 WebSocket and future transport

WebSocket over TCP is the chosen MVP starting point because it
simplifies implementation and infrastructure.

However, real-time action combat can be sensitive to latency and TCP
head-of-line blocking. Therefore: - do not assume WebSocket will be the
final transport for every gameplay message; - measure latency, update
rates, packet sizes, and server load; - preserve a transport abstraction
where it is useful and not overengineered; - investigate UDP or another
transport only when profiling demonstrates a real need.

### 3.3 Redis

Redis is not a mandatory MVP dependency. Add it only when a concrete
need appears, such as cross-process coordination, distributed presence,
caching, or transient shared state that PostgreSQL is not suited to
handle efficiently.

------------------------------------------------------------------------

# 4. Architecture principles

## 4.1 Modular monolith

**Confirmed decision:** Start with a modular monolith, not
microservices.

The codebase should have clear internal boundaries so that modules can
later be separated into processes or services if actual scale and
operational needs justify it.

Logical layers:

-   **Domain:** game rules and domain entities; should not depend on web
    frameworks, rendering, or ORM implementation.
-   **Application:** use cases and orchestration of domain operations.
-   **Infrastructure:** database, persistence, network adapters,
    caching, scheduling, external integrations.
-   **Presentation / interfaces:** client rendering and input, API
    endpoints, WebSocket handlers, DTOs.

Do not create a large number of empty modules or files before there is a
concrete implementation need. Establish boundaries incrementally.

## 4.2 Server authority

The server is the source of truth for important gameplay state.

The client: - captures player input; - renders the world; - provides
responsive local feedback; - may predict local movement where
appropriate; - interpolates remote entities; - sends action requests or
intentions.

The server: - validates movement and actions; - decides combat
outcomes; - validates interactions; - owns authoritative inventory and
resource changes; - determines rewards and persistence; - rejects
invalid, stale, duplicated, or unauthorized actions.

Client-side prediction and reconciliation may be used for local
movement, while interpolation is suitable for remote players. These are
implementation directions, not a claim that the systems already exist.

## 4.3 Separation of concerns

Keep these responsibilities separate: - world generation; - chunk
lifecycle and loading; - server simulation; - network transport; -
persistence; - rendering; - gameplay rules.

For example, `ChunkManager` must not become the place where biome rules,
tree placement, combat, and database details are all implemented.

------------------------------------------------------------------------

# 5. World model and geography

## 5.1 Confirmed world decisions

  Property           Decision
  ------------------ ------------------------
  Topology           Multiple continents
  Separation         Oceans and seas
  World model        One shared world
  World size         Finite
  World seed         One global world seed
  Regions            Variable size
  Region shapes      Irregular boundaries
  Resource respawn   Mixed policies
  Regional events    Mixed event categories

The exact number and dimensions of continents, oceans, chunks, and tiles
have not been approved.

## 5.2 World hierarchy

The following concepts must remain distinct:

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  **World**                           The entire persistent game world,
                                      including seed, generator metadata,
                                      and global configuration.

  **Continent**                       A major geographic landmass
                                      containing regions.

  **Ocean / Sea**                     A geographic water body separating
                                      or surrounding landmasses.

  **Region**                          A geographic and gameplay area with
                                      its own biomes, resources, NPCs,
                                      events, and regional state.

  **Biome**                           An environmental classification
                                      determined by terrain and climate.
                                      A region can contain several
                                      biomes.

  **Zone**                            A server-side simulation and
                                      ownership unit. It is not the same
                                      thing as a geographic region.

  **Chunk**                           A technical unit for generation,
                                      loading, caching, and persistence
                                      overlays.

  **Tile**                            A small terrain/rendering unit.

  **Object / Entity**                 An instance in the world, such as a
                                      tree, resource node, structure,
                                      NPC, or dropped loot.
  -----------------------------------------------------------------------

A region is not a biome, zone, or chunk. Do not use these terms
interchangeably.

Oceans and seas should be represented as geographic features/entities in
the world model, rather than only as a biome label.

## 5.3 Open geography decisions

These are not approved yet:

-   exact number of continents;
-   exact number and layout of major oceans;
-   exact world dimensions;
-   how players travel between continents;
-   whether geographic region boundaries are fixed or can change.

Previously suggested values of **3--5 continents** and **1--2 major
oceans** are only planning examples.

------------------------------------------------------------------------

# 6. Procedural world generation

## 6.1 Confirmed principles

1.  World generation is procedural.
2.  The world is based on one global World Seed.
3.  Generation must be deterministic.
4.  Given the same seed, generator version, configuration, and rules,
    generation should reproduce the same base result.
5.  Generation must not depend on chunk loading order.
6.  Generation must be independent of client rendering.
7.  Player actions must not modify the original World Seed.
8.  Existing worlds must not be silently regenerated when generator
    algorithms change.
9.  Generator version and relevant configuration must be stored.

## 6.2 Proposed generation pipeline

The following pipeline was developed as the intended design:

1.  Continental layout.
2.  Coastline generation.
3.  Elevation generation.
4.  Hydrology: rivers and lakes.
5.  Climate: temperature and moisture.
6.  Region partitioning.
7.  Biome assignment.
8.  Chunk terrain generation.
9.  Object placement.
10. Population and points of interest.

This is a design pipeline, not evidence that each stage has already been
implemented.

## 6.3 Derived seeds

Use independent deterministic random streams for separate generation
subsystems, for example: - terrain; - vegetation; - resource
placement; - landmarks; - points of interest.

A subsystem seed should be derived from stable inputs such as: - world
seed; - subsystem identifier; - coordinates or stable object identity.

Do **not** rely on Python's built-in `hash()` for persistent
deterministic generation, because its output is not guaranteed to remain
stable across processes and runs.

Use a stable hashing/seed derivation method with a documented format.

## 6.4 Generator versioning

Store enough metadata to reproduce or interpret the base world: - world
seed; - generator version; - generation configuration version or
snapshot; - versions of relevant rule tables / definitions.

Changing the generator must not automatically rewrite an existing
persistent world. Any world migration or regeneration needs an explicit
strategy.

------------------------------------------------------------------------

# 7. Biome system

## 7.1 Confirmed design principles

-   A biome is not a region.
-   A region may contain multiple biomes and transition areas.
-   Biome definitions should describe environmental rules.
-   Biome transitions should be handled by blending/rules rather than
    creating a new biome for every parameter combination.
-   Biome logic should be independent of rendering.

## 7.2 Proposed biome data model

Separate: - `BiomeDefinition`: immutable template describing the
biome; - biome map / biome instance: where and how the biome occurs in
the generated world.

Potential definition parameters: - climate ranges; - allowed terrain
types; - vegetation and resource tables; - creature tables; - danger
level; - movement modifiers; - building restrictions/modifiers; -
weather rules.

## 7.3 Proposed initial biome set

Common candidates: - Grasslands; - Ancient Forest; - Highlands; -
Marshlands; - Wastelands.

Rare/future candidates: - Crystal Caverns; - Frozen Reach; - Corrupted
Lands.

These names are a proposed content set, not a finalized game design
catalogue.

------------------------------------------------------------------------

# 8. Region system

## 8.1 Confirmed requirements

-   Regions have variable sizes.
-   Region boundaries should be irregular, not a uniform grid of
    same-sized squares.
-   One region may contain multiple biomes.
-   Regions can own regional gameplay state.
-   Resources, NPC populations, events, danger, and environmental
    conditions may be region-dependent.
-   Each chunk needs stable region membership.
-   Region boundary changes must be versioned and must not silently
    rewrite an already released world map.

## 8.2 Proposed partitioning method

A Voronoi-style partition is the proposed starting point, with
boundaries adjusted to account for geography such as: - mountain
ranges; - rivers; - coastlines; - oceans and other natural barriers.

The goal is irregular, geographically plausible regions with stable IDs
and stable chunk-to-region mapping.

The final algorithm and tuning parameters remain open until tested
against generated maps.

------------------------------------------------------------------------

# 9. Chunk system and lifecycle

## 9.1 Responsibilities

A chunk is a technical unit for: - deterministic terrain generation; -
loading and unloading; - caching; - sending relevant world data to
clients; - storing and applying modifications.

`ChunkManager` is responsible for: - coordinating chunk requests; -
loading or generating chunks; - managing lifecycle state; - tracking
active users/references; - caching and eviction; - saving modifications
before unload.

It must not own biome-generation algorithms, object placement rules, or
unrelated gameplay systems.

## 9.2 Proposed lifecycle

`UNLOADED → LOADING → READY → ACTIVE → SAVING → UNLOADED`

An error during loading must not mark the chunk as `READY`.

Unloading must not discard persistent modifications.

## 9.3 Concurrency and cache

Design requirements: - concurrent requests for the same chunk should
share one in-flight load/generation operation (single-flight); - use an
in-memory cache; - control memory use with a bounded cache / LRU-like
policy where appropriate; - prioritize chunks near active players; -
distinguish loaded chunks from actively simulated chunks.

## 9.4 Large objects crossing chunk borders

A large object should have one canonical owner, normally determined by
its anchor coordinates.

Neighboring chunks may contain references or renderable portions, but
should not create duplicate independent object instances.

Stable object IDs should be derived from deterministic inputs where
appropriate, or use persistent UUIDs for player-created objects.

## 9.5 Chunk dimensions --- not approved

A chunk size of **32×32 tiles** and tile size of **16×16 pixels** were
proposed as starting values. They are not confirmed decisions and must
be validated through rendering, memory, networking, and generation
tests.

A sample world size of **256×256 chunks** was also mentioned as an
example test configuration only. It is not an approved final world size.

------------------------------------------------------------------------

# 10. Object placement and world objects

## 10.1 Object categories

Keep separate categories for: - terrain tiles; - vegetation; - resource
nodes; - landmarks / points of interest; - spawn points; - loot
objects; - dynamic entities; - player structures.

## 10.2 Definitions and instances

Separate: - `ObjectDefinition`: reusable template / rules; -
`ObjectInstance`: a concrete world object with identity and state.

Definition data may include: - allowed biomes; - spawn weights; -
terrain restrictions; - minimum distances; - placement constraints; -
resource or interaction properties.

Spawn weights are relative weights, not percentages unless a specific
normalized probability model is explicitly defined.

## 10.3 Proposed placement methods

  -----------------------------------------------------------------------
  Object type                         Candidate method
  ----------------------------------- -----------------------------------
  Small decoration                    Independent deterministic placement

  Trees and resource nodes            Poisson Disk Sampling or another
                                      spacing-aware method

  Ruins / buildings                   Rule-based placement

  Unique landmarks / rare POIs        Region-level placement
  -----------------------------------------------------------------------

The exact algorithm should be chosen based on object type and map tests.

## 10.4 Base objects and player modifications

Base generation should create the original deterministic world.

Player changes should be stored as a separate persistence overlay.
Example: - base generation places a tree; - player cuts it down; -
persistence records `object_removed`; - on later chunk load, base
generation is reproduced and the removal overlay is applied.

Do not mutate the world seed or rewrite the base generator output to
represent player actions.

------------------------------------------------------------------------

# 11. Persistence and database design

## 11.1 Core persistence model

**Confirmed conceptual model:**

`Final Chunk = Base Generation + World Changes`

The database should primarily store persistent changes and mutable
state, rather than duplicating every immutable piece of generated
terrain.

Persist where necessary: - player-created structures; - removed or
modified generated objects; - resource-node state; - world and regional
state; - active/completed events and their outcomes; - player progress
and inventory; - other state that must survive restart.

Do not write every player movement to PostgreSQL.

## 11.2 Transactional integrity

Critical operations must be safe under concurrency and retries.

Use appropriate combinations of: - database transactions; - idempotency
keys; - optimistic locking; - row-level locks where justified; - a
single authoritative owner for mutable state.

Examples of critical operations: - inventory changes; - trading; -
consuming a resource node; - collecting loot; - applying death
penalties; - granting event rewards; - creating persistent structures.

## 11.3 Suggested table groups

The following names are design suggestions, not a finalized SQL schema:

**World geography** - `worlds` - `continents` - `regions` -
`region_chunk_map`

**Chunks and modifications** - `chunks` - `chunk_modifications`

**World objects and resources** - `world_objects` - `resource_nodes` -
`world_structures`

**Events** - `world_event_definitions` - `world_events` -
`world_event_participants` - `world_event_rewards` -
`world_event_history`

**Optional snapshots** - `world_snapshots`

Immutable definitions may be better stored as version-controlled
YAML/configuration files in the repository rather than duplicated as
mutable database records. Runtime state and player changes belong in
persistent storage as appropriate.

Use JSONB for extensible payloads, not as a substitute for proper
columns for frequently queried or indexed fields.

Snapshots are an optional optimization, not a mandatory first-MVP
feature.

## 11.4 Domain / ORM / DTO separation

Keep separate: - domain entities and rules; - ORM persistence models; -
API and network DTOs.

Avoid leaking SQLAlchemy objects into game-domain logic or sending
database models directly over the network.

------------------------------------------------------------------------

# 12. Resource system and ecology

## 12.1 Confirmed decision: mixed respawn model

Different resources may use different recovery policies.

  -----------------------------------------------------------------------
  Policy                              Meaning
  ----------------------------------- -----------------------------------
  `TIMED`                             Resource returns after a
                                      timer/delay.

  `REGENERATION`                      Resource stock gradually
                                      replenishes.

  `ECOLOGICAL`                        Recovery depends on
                                      regional/environmental conditions.

  `NONE`                              Resource is non-renewable or
                                      unique.
  -----------------------------------------------------------------------

## 12.2 Suggested resource state

Potential fields: - resource definition ID; - respawn policy; - current
amount; - maximum amount; - respawn delay; - regeneration rate; - policy
conditions; - `last_updated_at`; - `next_respawn_at`.

The final schema should be driven by actual resource behavior.

## 12.3 Lazy updates

Do not update every resource node every frame or continuously write
timers to the database.

Instead: - store the last relevant update time; - calculate elapsed time
when the node is accessed or loaded; - apply the appropriate recovery
rule; - persist the resulting state when needed.

## 12.4 Ecological state

Regional ecological aggregates may include: - `forest_health`; -
`water_quality`; - `corruption`.

Example: extensive logging can reduce forest health and slow vegetation
recovery; improved conditions can allow recovery.

Ecological values should update periodically or in discrete simulation
steps, not every rendered frame.

------------------------------------------------------------------------

# 13. World event system

## 13.1 Confirmed direction

The world uses a mixed set of regional events, including: - combat
events; - exploration events; - resource events; - world-state events.

The event system is separate from the procedural world generator.

## 13.2 Event definitions and instances

Separate: - `EventDefinition`: template, requirements, rules, possible
outcomes; - `EventInstance`: one occurrence in the live world.

A possible event instance contains: - event ID; - definition ID; -
region ID; - deterministic seed; - start and end times; - lifecycle
state; - participants; - progress; - spawned objects; - rewards; - final
result.

## 13.3 Proposed lifecycle

`SCHEDULED → ANNOUNCED → ACTIVE → COMPLETED / EXPIRED → RESOLVED`

Exact transition rules should be defined per event type.

## 13.4 Scheduling and reliability

The system should: - consider region, biome, regional state, cooldowns,
and currently active events; - enforce limits on simultaneous events; -
enforce minimum intervals where needed; - restore event state after
server restart; - avoid duplicate event creation; - make completion and
reward distribution idempotent.

If multiple server processes can schedule events, ensure one scheduler
owner per region or use database locks/leases/another explicit
coordination mechanism.

## 13.5 Event consequences --- open decision

It has not yet been decided whether event effects should be: -
temporary; - persistent; - mixed.

The architecture should be able to represent both temporary spawned
content and durable world-state changes, but the game-design policy is
still open.

------------------------------------------------------------------------

# 14. Server simulation zones and scaling

A **Zone** is a server-side simulation ownership unit, not a synonym for
a region or chunk.

Design direction: - define clear ownership for mutable world state; -
avoid multiple server workers independently simulating the same
entity/state; - use one owner for a simulation zone where practical; -
make handoff and persistence boundaries explicit before introducing
multi-process simulation; - begin with a single modular server process
unless measured needs justify splitting.

The architecture should be ready for future zone/process separation, but
the initial implementation should not pay the operational cost of
distributed services prematurely.

------------------------------------------------------------------------

# 15. Networking and gameplay synchronization

## 15.1 Message protocol

The protocol should support: - protocol version; - message type; -
message ID; - payload; - sequence numbers where relevant.

Validate message shape, authorization, ranges, and gameplay
preconditions server-side.

Handle: - stale messages; - repeated messages; - disconnect/reconnect; -
malformed payloads; - rate limits; - message ordering where relevant.

JSON is the proposed initial encoding. Consider MessagePack only after
profiling demonstrates a benefit.

## 15.2 Interest management

Do not broadcast all world entities to all players.

Send relevant nearby/visible entities and updates based on the player's
current interest area. The exact visibility radius and update policy
require measurement and gameplay testing.

## 15.3 Movement and combat

The server validates movement and combat results.

Potential client-side techniques: - local prediction for the player's
own movement; - reconciliation against server state; - interpolation of
remote players.

The tick rate and update rate below are starting hypotheses, not locked
technical requirements.

------------------------------------------------------------------------

# 16. Gameplay integrity and anti-duplication

The following principles were established:

1.  Client input is not proof that an action succeeded.
2.  Server validation is required for movement, combat, gathering,
    trading, and interaction.
3.  Inventory and trading operations must be atomic.
4.  A critical action must not grant rewards twice if a message is
    retried.
5.  Death handling and loot-container creation should be atomic.
6.  A loot container must not be collectable repeatedly for duplicate
    rewards.
7.  Resource consumption must be protected against concurrent
    collection.
8.  Server-side rate limiting and input validation are required.

For every important action, define: - who owns the state; -
preconditions; - atomic state transition; - idempotency behavior; -
persistence behavior; - response sent to the client.

------------------------------------------------------------------------

# 17. Death and loot

**Confirmed high-level game-design decision:** death causes the player
to lose a portion of resources.

The detailed death rules are not finalized in this record.

Previously discussed technical requirement: - if death creates a loot
container, creation and the corresponding inventory/resource deduction
must be atomic; - the same death event must not create duplicate loot; -
a loot container must not grant the same contents more than once; -
persistence must survive disconnects and server restarts.

Do not invent the percentage lost, item selection rules, container
lifetime, or PvP-specific death rules. These require explicit
game-design decisions.

------------------------------------------------------------------------

# 18. Performance targets and testing assumptions

The following values were discussed as **initial test targets**, not
guaranteed capacity or final production settings:

  Metric                        Initial target / hypothesis
  --------------------------- -----------------------------
  Early multiplayer test                     20--50 players
  Next scale test                          100--500 players
  Longer-term investigation                  1,000+ players
  Server simulation                              20 ticks/s
  Network updates                          10--20 updates/s
  Client rendering                                   60 FPS

Actual capacity depends on profiling and workload: - number of active
entities; - combat frequency; - AI complexity; - number of active
chunks; - network update size and frequency; - database write
patterns; - hardware and deployment topology.

Testing should include: - unit tests for domain rules; - integration
tests for persistence and network flows; - deterministic generation
tests; - concurrency/idempotency tests; - reconnect and restart recovery
tests; - load tests with simulated players; - profiling of CPU, memory,
network, and database behavior.

Do not advertise the proposed player counts as achieved performance
until load tests demonstrate them.

------------------------------------------------------------------------

# 19. Proposed logical project structure

This is a logical architecture sketch, **not a verified current
repository tree**. Create directories and modules when implementation
needs them; do not generate empty scaffolding indiscriminately.

``` text
server/
  src/
    <project_package>/
      domain/
        world/
          geography/
            world.py
            continent.py
            region.py
            ocean.py
            boundaries.py
          biomes/
            definitions.py
            biome_rules.py
            transitions.py
          resources/
            definitions.py
            respawn_policy.py
            regeneration.py
            ecology.py
          events/
            definitions.py
            instances.py
            lifecycle.py
            consequences.py
          chunks/
            chunk.py
            coordinates.py
            modifications.py
      application/
        world/
          generation/
          chunk_management/
          region_management/
          resource_management/
          event_management/
      infrastructure/
        world/
          generation/
          persistence/
          caching/
          scheduling/
          repositories/
```

Earlier discussions used `aetheria` as a possible Python package name.
This is not approved and should not be assumed to match the actual
repository package. Inspect the repository before choosing or changing
package names.

A complete project will also need client, networking, API, character,
inventory, combat, authentication, and test modules. Their exact
structure should follow actual implementation needs.

------------------------------------------------------------------------

# 20. Documentation plan

GitHub is intended to be the long-term source of truth for code,
architecture, and decisions.

The following documentation files were proposed:

  File                     Purpose
  ------------------------ -------------------------------------------
  `GDD.md`                 Game Design Document
  `TDD.md`                 Technical Design Document
  `ARCHITECTURE.md`        System architecture and module boundaries
  `DATABASE_SCHEMA.md`     Database design
  `NETWORK_PROTOCOL.md`    Client/server protocol
  `WORLD_GENERATION.md`    Procedural generation
  `WORLD_PERSISTENCE.md`   Persistent world state and modifications
  `WORLD_EVENTS.md`        Regional/world event system
  `COMBAT_SYSTEM.md`       Combat rules and implementation
  `GAME_SYSTEMS.md`        Other gameplay systems
  `CODING_STANDARDS.md`    Code conventions
  `TESTING_STRATEGY.md`    Test plan and quality gates
  `DECISIONS.md`           Approved architecture/product decisions
  `ROADMAP.md`             Development milestones

Keep `DECISIONS.md` concise and authoritative. Put detailed explanations
in the relevant design documents and link back to decision IDs where
practical.

A decision record should ideally include: - ID; - title; - status
(`Proposed`, `Accepted`, `Deprecated`, `Superseded`); - date; -
context/problem; - decision; - consequences/trade-offs.

------------------------------------------------------------------------

# 21. Collaboration and role boundaries

Separate AI-assisted work can be organized around roles such as: - Tech
Lead; - Client Developer; - Backend Developer; - Gameplay Developer; -
Database Engineer; - QA Engineer; - Technical Writer.

These are working roles, not automatically coordinated agents. Multiple
chats do not share reliable real-time coordination by default.

Therefore: - the Tech Lead owns cross-system architectural
consistency; - shared interfaces and contracts must be documented
centrally; - contributors should not independently redefine protocol,
database, or domain contracts; - changes affecting other modules should
be communicated and recorded; - the repository, not a chat transcript,
is the final source of truth.

------------------------------------------------------------------------

# 22. MVP scope

The initial playable technical milestone should support this complete
end-to-end loop:

1.  Start the game client.
2.  Connect to the server.
3.  Create or select a character.
4.  Receive generated world/chunk data.
5.  Move freely in the world.
6.  See another connected player.
7.  Interact with a world object.
8.  Perform a basic attack.
9.  Persist relevant progress and restore it after reconnect/restart.

The first milestone is about proving the multiplayer foundation and
persistence. It is not necessary to implement every planned biome,
event, resource policy, economy feature, or large-scale world system
before this loop works.

------------------------------------------------------------------------

# 23. Open decisions --- do not treat as approved

These questions were explicitly left unanswered in the previous
discussions.

## 23.1 Travel between continents

Options: - **Seamless:** players can travel freely through continuous
world space. - **Ports:** travel is routed through ports or dedicated
transition points. - **Hybrid:** a combination of ordinary travel and
special sea routes.

A hybrid model was recommended previously, but not approved.

## 23.2 Region boundaries

Options: - **Fixed:** geographic region boundaries remain permanent. -
**Dynamic:** region boundaries can change. - **Hybrid:** geographic
boundaries remain stable, while political/control territories can
change.

A hybrid model was recommended previously, but not approved.

## 23.3 Consequences of regional events

Options: - **Temporary:** all event effects expire. - **Persistent:**
event consequences remain in the world. - **Mixed:** some effects are
temporary and others persist.

A mixed model was recommended previously, but not approved.

## 23.4 Other unresolved technical choices

-   exact world dimensions;
-   number of continents and major oceans;
-   chunk and tile dimensions;
-   final world partitioning algorithm and parameters;
-   exact generator seed-derivation implementation;
-   final Python version after dependency checks;
-   mypy vs Pyright;
-   whether/when Redis is needed;
-   final transport strategy after latency and load testing;
-   exact simulation ownership and zone handoff model;
-   exact persistence schema and indexes;
-   snapshot policy;
-   exact event consequence policy;
-   detailed death penalty and loot rules.

------------------------------------------------------------------------

# 24. Proposed next steps for the Tech Lead

These are recommended actions, not previously approved product
decisions.

1.  **Inspect the repository.** Verify access, default branch, current
    directory tree, dependencies, existing documentation, and
    implementation status.
2.  **Create a reality check.** Compare actual code with this handover
    document. Mark each system as `Implemented`, `Partial`, `Planned`,
    or `Missing`.
3.  **Establish the source of truth.** Add or update `DECISIONS.md` and
    the relevant architecture documents in the repository, after owner
    approval.
4.  **Resolve the three open world-design questions.** Do not silently
    choose defaults.
5.  **Lock the smallest viable technical foundation.** Confirm
    Python/runtime dependencies, client/server startup, configuration,
    logging, testing, migrations, and local development workflow.
6.  **Build the end-to-end MVP loop.** Connection, character selection,
    generated chunk, movement, player visibility, interaction, basic
    attack, persistence.
7.  **Add complexity only when needed.** Expand resource ecology,
    regional events, advanced world generation, and scaling after the
    core loop is stable.

------------------------------------------------------------------------

# 25. Compact decision register

This section is intended for quick orientation.

## Accepted / established

-   Sandbox Fantasy RPG.
-   2D top-down Pixel Art.
-   Shared persistent world.
-   Finite world.
-   Multiple continents separated by oceans/seas.
-   One global world seed.
-   Procedural, deterministic generation.
-   Variable-sized irregular regions.
-   Regions, biomes, zones, and chunks are distinct concepts.
-   Mixed resource respawn model.
-   Mixed categories of regional events.
-   Python client and Python server direction.
-   Pygame-CE client direction.
-   FastAPI backend direction.
-   WebSocket for MVP; HTTPS for API/authentication.
-   PostgreSQL persistence.
-   Modular monolith; no premature microservices.
-   Server-authoritative gameplay.
-   Base generation plus persistent world-change overlay.
-   Do not persist every player movement.
-   Critical operations must be transactional and idempotent.
-   GitHub documentation is the long-term source of truth.
-   MVP: connect, select/create character, load generated chunk, move,
    see another player, interact, attack, save progress.

## Proposed / not yet approved

-   3--5 continents.
-   1--2 major oceans.
-   32×32 tiles per chunk.
-   16×16 pixels per tile.
-   256×256 chunks as a sample test world.
-   Voronoi region partitioning with geographic correction.
-   Hybrid intercontinental travel.
-   Hybrid geographic/political territory model.
-   Mixed temporary/persistent event consequences.
-   Python 3.13+.
-   Specific package name such as `aetheria`.
-   Redis.
-   Final tick rate and network update frequency.
-   Final player capacity.

------------------------------------------------------------------------

# 26. Glossary

  -----------------------------------------------------------------------
  Term                                Definition
  ----------------------------------- -----------------------------------
  World Seed                          Stable root seed used to generate
                                      the base world.

  Generator Version                   Version identifier for the
                                      algorithms/rules that produce the
                                      base world.

  Deterministic Generation            Generation that produces the same
                                      result from the same stable inputs.

  Region                              Geographic/gameplay area that can
                                      contain multiple biomes.

  Biome                               Environmental type determined by
                                      climate and terrain.

  Zone                                Server simulation ownership unit.

  Chunk                               Technical unit for world
                                      generation, loading, caching, and
                                      modifications.

  Base Generation                     Original deterministic content
                                      generated from seed and generator
                                      rules.

  World Modification                  Persistent change layered over base
                                      generation.

  Object Definition                   Reusable template for an object
                                      type.

  Object Instance                     A particular object placed in the
                                      world.

  Event Definition                    Reusable template describing an
                                      event.

  Event Instance                      One occurrence of an event in the
                                      persistent world.

  Server-authoritative                Server validates and owns the
                                      canonical gameplay state.

  Single-flight                       Concurrent requests for the same
                                      resource share one in-progress
                                      operation.

  Idempotency                         Repeating the same request does not
                                      repeat its critical effect.

  Interest Management                 Sending each client only relevant
                                      entities and updates.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

**End of handover document.**

The next conversation should use this file as the initial project
context, verify the live repository before making claims about
implementation, and keep all unapproved proposals clearly marked until
the project owner confirms them.
