# Project ArrowHead — Prototype Implementation Plan

Nov 16, 2026 · @Jason

## Goal

The prototype is a pitch-ready build: a small settlement with trainers and crafting, plus a wilderness area for combat, running on a single-process Go server with a few connected players. It proves the ideas in the [game design document](game-design-document.md) that set ArrowHead apart, built solo, with audio outsourced.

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
| Server | Go, one process | Fixed-rate simulation tick at 30 Hz (33 ms step); snapshots sent to clients at 20–30 Hz. Both rates are configurable and get tuned in M3. One binary for self-hosting. Prefer pure-Go dependencies so x86-64 and ARM64 builds stay easy for early access; ENet (cgo) is the one exception, reviewed in the M0 networking spike. ARM builds are not required for the prototype |
| Client | Godot 4, .NET version (C#) | C# carries over from Unity experience and has mature Protobuf support. Chosen over Unity because its MIT license can't change under a new owner, while Unity's ownership is uncertain (buyout talks reported in November 2026) |
| Network transport | UDP from M1, via ENet | ENet provides reliable and unreliable channels over UDP: movement and combat go unreliable, while chat, inventory and quests go reliable. Godot 4 has ENet built in on the client; the Go server needs ENet bindings (check how well maintained they are). Avoids TCP's stall on a lost packet, which hurts action combat |
| Message format | Protocol Buffers | One `.proto` set generates Go and client code |
| Content data | JSON files | Skills, stats, items, recipes, creatures, quests; read by the server, mirrored to the client; mod-friendly. A YAML-to-JSON converter may be added later for easier hand-authoring |
| Storage | SQLite | Characters, inventory, skill progress, world state. Use a pure-Go driver (e.g. modernc.org/sqlite) to avoid cgo |
| Hosting | One machine for the prototype | The server runs on the same box as development and test clients; no orchestration. The server stays container-friendly so official hosting can be chosen later: all configuration through flags or environment variables, a health-check endpoint, clean shutdown that saves state, and no disk use outside the Persistence interface |
| Tooling | Git, Makefile or Taskfile, GitHub Actions | Build server and client, regenerate protobuf code, run tests |

## Architecture

The prototype runs the self-hosted shape of the game: one Go process owns the whole map, and the simulation core reaches storage, world layout and shared services only through interfaces.

![Prototype architecture: client, single-process server, three interfaces](images/prototype-architecture.png)

The client sends input and renders the state the server sends back; game rules live in `sim/` and its content files, so the official scaling layer can replace the three interfaces later without touching game code.

**Thin-client rule:** the client holds no game rules beyond prediction. It renders, takes input, and predicts movement and combat; the server decides everything. This keeps the client replaceable: switching engines later would mean rewriting the presentation, not the game.

## Repository layout

One repository with four top-level areas, so schemas and content stay the single source of truth for both sides.

```
arrowhead/
  proto/            # .proto message definitions (source of truth)
  content/          # JSON game data: stats, skills, items, recipes, creatures, quests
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
| M1 | Connect and move | Server tick loop at 30 Hz (33 ms step), with configurable tick and snapshot rates; client connects with a stub login; server-authoritative movement; client prediction and reconciliation; other players visible | Three clients move around a greybox level together without rubber-banding on a local network |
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

- [ ] How is a character's "level" measured for group scaling (total stat points, skill tiers)? Not needed until after the prototype.
- [ ] Official server hosting, decided at early access with real player numbers: plain virtual machines with a process supervisor, a managed game-server host, or Kubernetes with Agones. Kubernetes suits the stateless services (login, chat, markets) well; long-lived region servers with seamless handoff are a weaker fit, since Agones is built mainly around short-lived match servers.
