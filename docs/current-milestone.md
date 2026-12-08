# Current milestone: M0 Foundations

Part of the [prototype implementation plan](prototype-implementation-plan.md). M0 sets up the repository, toolchain and first networked round trip, so every later milestone builds on a working base.

## Done when

- One command builds the server and the client, and CI is green.
- A Godot client connects to the Go server over ENet and completes a ping/pong round trip, with both a reliable and an unreliable channel working.

The second point goes slightly beyond the original M0 definition. It proves the riskiest part of the stack, the Go-to-Godot ENet link, before M1 depends on it.

## Decisions this milestone builds on

| Area | Decision |
| --- | --- |
| Server | Go, one process, fixed tick at 30 Hz (33 ms step), snapshots at 20–30 Hz, all configurable |
| Client | Godot 4, .NET version (C#), thin client: no game rules beyond prediction |
| Transport | UDP via ENet; Godot's built-in `ENetConnection` on the client |
| Messages | Protocol Buffers, generated for Go and C# from one `.proto` set |
| Content | JSON files, validated in CI |
| Dependencies | Pure Go wherever possible, so ARM builds stay easy for early access; ENet is the one cgo exception. ARM builds aren't required for the prototype |

## Tasks

### 1. Repository and tooling

- [ ] Create the folder layout from the plan: `proto/`, `content/`, `server/`, `client/`, `tools/`
- [ ] Add a `.gitignore` for Go, Godot .NET (`.godot/`, `bin/`, `obj/`) and generated code
- [ ] Choose a task runner (Taskfile is easier than Make on Windows) and add tasks: `build`, `gen`, `test`, `validate`
- [ ] Write a short README with build steps

### 2. Networking spike (do this early)

- [ ] Evaluate [codecat/go-enet](https://github.com/codecat/go-enet), cgo bindings to the C ENet library: builds on Windows, recent activity, license
- [ ] Note the cgo impact on the "one binary for self-hosting" goal: a C toolchain is needed to build, and cross-compiling gets harder
- [ ] Spike: a Go server that answers ping with pong over ENet
- [ ] Spike: a Godot client that connects with `ENetConnection`, sends ping and shows the pong
- [ ] Confirm a reliable and an unreliable channel both work across Go and Godot
- [ ] If go-enet doesn't hold up, write down the fallback (another binding, a pure-Go ENet port, or a small custom UDP layer)

### 3. Go server skeleton

- [ ] `go mod init` and pin the Go version
- [ ] `server/cmd/arrowhead-server`: main with flags for port, tick rate (default 30 Hz (33 ms step)) and snapshot rate
- [ ] Fixed-step tick loop that logs ticks and shuts down cleanly
- [ ] Empty packages: `sim/`, `world/` (with `Partition`, `Persistence` and `Bus` interfaces as stubs), `net/`, `store/`
- [ ] Unit test for tick-loop timing
- [ ] Keep the server container-friendly: all configuration through flags or environment variables
- [ ] Add a health-check endpoint
- [ ] Clean shutdown that saves state
- [ ] No disk use outside the `Persistence` interface

### 4. Protocol Buffers

- [ ] Install `protoc` (or `buf`) and `protoc-gen-go`; add the Google.Protobuf NuGet package to the Godot project
- [ ] First messages: an envelope with a message type, Hello/Welcome, Ping/Pong
- [ ] `gen` task writes generated code to `server/gen/` and `client/gen/`
- [ ] Round-trip test: Go encodes and C# decodes, and the reverse

### 5. Godot client skeleton

- [ ] Create a Godot 4 .NET project in `client/`
- [ ] Minimal scene that connects to the server and shows the ping time
- [ ] Note the thin-client rule in the client README

### 6. Content pipeline

- [ ] First content file: `content/stats.json` with the five stats
- [ ] JSON Schema for content files
- [ ] `tools/validate`: a Go program that checks content against the schemas

### 7. Continuous integration

- [ ] GitHub Actions workflow: Go build and tests, content validation, and a check that generated Protobuf code is up to date
- [ ] Godot headless export in CI (optional for M0; can wait until M1)

## Open questions

- What Go module path and repository name should the project use?
- Which exact Godot 4 version should the project pin?
