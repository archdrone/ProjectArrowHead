# Project ArrowHead — Prototype Implementation Plan

Nov 16, 2026 · @Jason

## Goal

The prototype is a pitch-ready build: a small settlement with trainers and crafting, plus a wilderness area for combat, running on a single-process Go server with a few connected players. It proves the ideas in the [game design document](https://claude.ai/artifact/S5ZMPi9YTwmh6y6mPFNrzz) that set ArrowHead apart, built solo, with audio outsourced.

The prototype is done when all of these work together:

- Action combat against a few corrupted creatures, with server-checked hits
- The stat system: 2–3 skills that raise stats and risk lowering one
- One gather-to-craft chain: mining → smelting → smithing
- One trainer quest with a stat challenge (an Intellect puzzle)
- Client–server multiplayer with a few players, including death, the ghost run and durability

Out of scope: other kingdoms, PvP, guilds, dungeons, regional markets, the scaling layer and most lore.

## Tech stack

The server is Go and the client is Godot, chosen in the design doc; everything shared between them is a schema or data file, never code.

| Layer | Choice | Notes |
| --- | --- | --- |
| Server | Go, one process | Fixed-rate simulation tick (start at 20 Hz); one binary for self-hosting |
| Client | Godot 4 (Unity as fallback) | GDScript or C# on the client; no game rules that the server does not also check |
| Network transport | UDP with a reliability layer, or WebSocket/TCP to start | Start simple (TCP or WebSocket) to reach multiplayer fast; move movement and combat to UDP when latency matters |
| Message format | Protocol Buffers | One `.proto` set generates Go and client code |
| Content data | YAML or JSON files | Skills, stats, items, recipes, creatures, quests; read by the server, mirrored to the client; mod-friendly |
| Storage | SQLite | Characters, inventory, skill progress, world state |
| Tooling | Git, Makefile or Taskfile, GitHub Actions | Build server and client, regenerate protobuf code, run tests |

## Architecture

The prototype runs the self-hosted shape of the game: one Go process owns the whole map, and the simulation core reaches storage, world layout and shared services only through interfaces.

&#91;embedded content: prototype architecture · client, single-process server, three interfaces\]

The client sends input and renders the state the server sends back; game rules live in `sim/` and its content files, so the official scaling layer can replace the three interfaces later without touching game code.

## Repository layout

One repository with four top-level areas, so schemas and content stay the single source of truth for both sides.

```
arrowhead/
  proto/            # .proto message definitions (source of truth)
  content/          # YAML/JSON game data: stats, skills, items, recipes, creatures, quests
  server/           # Go module
    cmd/arrowhead-server/   # main: wires the single-process implementations
    sim/            # simulation core: tick loop, entities, combat, skills, quests
    world/          # interfaces: Partition, Persistence, Bus (+ single-process impls)
    net/            # sessions, transport, message handling
    store/          # SQLite persistence
    gen/            # generated protobuf code
  client/           # Godot project
    scenes/  scripts/  assets/  gen/
  tools/            # content validator, codegen scripts, test bots
```

`sim/` never imports `world/` implementations directly, only its interfaces. That keeps the door open for the official scaling layer later.

## Implementation milestones

Eight milestones take the prototype from an empty repository to a pitch-ready build. Each ends with something playable, and the riskiest systems (networked movement, action combat, the stat system) come early. Dates are open.

| # | Milestone | Deliverables | Done when |
| --- | --- | --- | --- |
| M0 | Foundations | Repository layout; Go module; Godot project; first `.proto` messages with codegen for both sides; build scripts; CI running tests | One command builds server and client, and CI is green |
| M1 | Connect and move | Server tick loop; client connects with a stub login; server-authoritative movement; client prediction and reconciliation; other players visible | Three clients move around a greybox level together without rubber-banding on a local network |
| M2 | World and persistence | Greybox settlement and wilderness; `Partition`, `Persistence` and `Bus` interfaces with single-process implementations; SQLite saves character and position | A player logs out, the server restarts, and they log back in where they left off |
| M3 | Action combat | Melee attacks and dodge; server-side hit checks with lag compensation; 2–3 corrupted creature types with simple AI and respawns; health; death, ghost run and durability loss | Two players can fight creatures together, die, ghost-run back and revive, with hits that feel fair at 100 ms of added latency |
| M4 | Stats and skills | Five stats; skill definitions loaded from content files; training raises stats with a per-skill chance to lower one; skills: melee weapons, mining, smithing | Training a skill changes stats as its content file says, and the UI shows the gain and the risk |
| M5 | Gather-to-craft chain | Inventory and items; respawning ore nodes; mining → smelting → smithing recipes; durability; player repair using materials | A player mines ore, smelts it, smiths a weapon, and another player repairs it with materials |
| M6 | Trainers and the stat challenge | Trainer NPCs; data-driven quest system; one trainer quest with an Intellect word or shape puzzle; quest rewards grant skill progress | A new player can talk to a trainer, solve the puzzle and gain skill progress, with no developer help |
| M7 | Pitch polish | Art pass on the settlement and wilderness; outsourced audio and music integrated; UI pass; onboarding; a playtest with outside players; gameplay capture for the pitch | Outside players complete the whole loop unaided, and the build is stable for a recorded session |

## Testing and playtesting

The simulation core is tested headless in Go; the network is tested with bots and simulated latency; the fun is tested with people.

- **Unit tests (Go):** combat math, stat gains and losses, recipes, quest steps. Content files are validated in CI so a typo in a skill file fails the build.
- **Headless simulation tests:** run the `sim` package without network or client for scripted scenarios, e.g. a player trains a skill 100 times and the stat changes match the content file.
- **Bot clients:** small Go programs that connect, move and attack, to load-test the single-process server toward the 10–15 player cap.
- **Latency testing:** play with 50–200 ms of added latency and packet loss from M1 onward, since action combat must feel fair at real-world pings.
- **Playtests:** from M3, short sessions with friends at the end of each milestone; at M7, outside players who match the target audience.

## Open technical questions

- [ ] Godot or Unity for the client? Decide before M1, since prediction and networking code depend on it.
- [ ] Transport: start on TCP/WebSocket and move to UDP later, or use UDP from M1?
- [ ] Tick rate: is 20 Hz enough for action combat, or does combat need 30 Hz or more?
- [ ] How is a character's "level" measured for group scaling (total stat points, skill tiers)? Not needed until after the prototype.
- [ ] Content format: YAML (easier to write) or JSON (simpler to parse on both sides)?
