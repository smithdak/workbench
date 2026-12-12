<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/workbench-hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/workbench-hero-light.svg">
    <img alt="workbench — Blueprint, Coordination Board, and Behavioral Law + AST Mutation Proof Engine" src="assets/workbench-hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <img src="assets/badges/node-22.svg" alt="Node.js >=22.18.0" height="22">
  <img src="assets/badges/zero-deps.svg" alt="0 runtime dependencies" height="22">
  <img src="assets/badges/zero-mutants.svg" alt="0 surviving AST mutants" height="22">
  <img src="assets/badges/self-owned.svg" alt="100% self-owned architecture" height="22">
  <img src="assets/badges/license-mit.svg" alt="MIT license" height="22">
</p>

<p align="center">
  A 100% self-owned, zero-runtime-dependency TypeScript starter uniting a <strong>declarative Blueprint</strong>, a <strong>SQLite/in-memory Coordination Board with a live Web UI</strong>, and a <strong>Behavioral Law + AST Mutation Proof Engine</strong>.
</p>

<p align="center">
  <a href="#60-second-quickstart">Quickstart</a> &middot;
  <a href="#architecture-at-a-glance">Architecture</a> &middot;
  <a href="#web-board-ui--rest-api">Web Board UI</a> &middot;
  <a href="#how-the-proof-engine-works">Proof Engine</a> &middot;
  <a href="#companion-examples">Examples Repo</a> &middot;
  <a href="#customize-for-your-project">Customizing</a>
</p>

> **Companion Examples Repository:** Looking for domain-specific copy-and-go reference apps (`default-blueprint`, `incident-response`, and `release-train`)? Explore **[smithdak/workbench-examples](https://github.com/smithdak/workbench-examples)** — 3 standalone workspaces with `0` runtime dependencies and `303/303` AST mutants killed.

---

## Why Workbench

Every request enters through the Coordination Board's `#inbox` channel, follows the Blueprint's explicit stages and human gates (`scoping`, `approval`, `handoff`), and cannot leave `implement` until the Proof Engine passes its behavioral law suite and AST mutation-gap check with **zero surviving mutants**.

| Capability | How Workbench Delivers It |
| --- | --- |
| **Zero runtime dependencies** | Built exclusively on Node.js built-ins (`node:http`, `node:sqlite`, `node:crypto`, `node:fs`) with no `dependencies` block in `package.json`. |
| **Deterministic Proof Engine + AST Mutation Gate** | Combines fixed edge cases, constructed reachability histories, seeded Mulberry32 fuzzing against an independent model, negative calibrations, and TypeScript Compiler AST mutation (`92/92` mutants killed). |
| **Crash-safe `node:sqlite` + `ClaimedTask` leases** | Persists threads, messages, tasks, and events in SQLite WAL mode (`.workbench/board.sqlite`) or in-memory during tests, with lease tokens, expirations, and idempotent writes. |
| **Live accessible Web UI over SSE** | Streams board mutations in real time via `GET /api/events` (`text/event-stream`) using safe DOM APIs (`createElement`, `textContent`), native `<dialog>`, and keyboard-accessible controls. |

---

## Architecture at a Glance

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-flow-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-flow-light.svg">
    <img alt="workbench request-to-proof lifecycle from #inbox through #research and #work tracks, human gates, and the Proof Engine gate" src="assets/architecture-flow-light.svg" width="100%">
  </picture>
</p>

### How the Three Pillars Fit Together

| Pillar | Location | Role |
| --- | --- | --- |
| **1. Blueprint** | [`blueprint/blueprint.json`](blueprint/blueprint.json), [`src/blueprint/router.ts`](src/blueprint/router.ts) | Declarative workflow tracks (`research`, `work`), stages (`triage -> spec -> implement -> review -> end`), human gates (`scoping`, `approval`, `handoff`), role guides, offline structural validator, and pure deterministic state machine. |
| **2. Coordination Board** | [`src/board/engine.ts`](src/board/engine.ts), [`src/board/store.ts`](src/board/store.ts) | Zero-dependency durable store (`SqliteBoardStore` on `node:sqlite` WAL or `MemoryBoardStore`), channels (`inbox`, `research`, `work`, `proofs`), idempotent posts/replies, `inbox_router` watcher, leased `ClaimedTask` queues, REST + SSE server, and interactive Web Board UI. |
| **3. Proof Engine** | [`src/verifier/laws.ts`](src/verifier/laws.ts), [`src/verifier/gaps.ts`](src/verifier/gaps.ts) | Deterministic Mulberry32 PRNG, declarative `LawSuite` checked against an independent model, constructed state-reachability checks, negative calibrations, and a TypeScript AST mutation-gap analyzer (`verify:gaps`). |

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for full module contracts, state invariants, and SQLite schema details.

---

## 60-Second Quickstart

### Prerequisites

- **Node.js `>=22.18.0`** (provides built-in `node:sqlite`, `node:http`, and `--env-file-if-exists`)
- **npm** (or another Node package manager)

No cloud accounts, API keys, or external services are required. Production runtime dependencies: **0**.

### 1. Install and Run the Full Verification Suite

```bash
# Install dev tooling (TypeScript, ESLint, Vitest)
npm install

# Build + typecheck + lint + test + blueprint check + mutation gaps + demo
npm run verify
```

### 2. Start the Interactive Web Board UI

```bash
npm run board:start
```

`board:start` compiles TypeScript to `dist/` and launches `board:serve` on `http://127.0.0.1:4100` (if `dist/` is already up to date, you can run `npm run board:serve` directly).

### 3. Interact Over HTTP / REST

```bash
# Check server health and storage mode
curl -s http://127.0.0.1:4100/health

# Post a new feature request into #inbox (auto-routed by inbox_router)
curl -s -X POST http://127.0.0.1:4100/api/threads \
  -H "content-type: application/json" \
  -d '{"id":"req-101","title":"Add retry backoff","labels":{"request.kind":"feature","request.needs_spec":"true","request.has_open_scoping":"true"}}'

# Execute the behavioral LawSuite and post evidence to #proofs
curl -s -X POST http://127.0.0.1:4100/api/proofs/run \
  -H "content-type: application/json" \
  -d '{"seed":20261212}'
```

For a complete step-by-step walkthrough (including `.env` configuration, SSE streaming, and SQLite inspection), read [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md).

---

## Web Board UI & REST API

Open `http://127.0.0.1:4100` while the server is running to:

- Switch between **#inbox**, **#work**, **#research**, and **#proofs** channels
- Click **Seed Demo** (`POST /api/demo/seed`) or **New Request** (`POST /api/threads`) and watch `inbox_router` classify threads live over SSE (`GET /api/events`)
- Inspect any thread's stage pipeline and test gate enforcement (for example, clicking `Finish Implement -> Review` before proof is recorded returns `proof_required`)
- Click **Run Proof Check** (`POST /api/proofs/run`) directly from the UI and inspect leased tasks (`ClaimedTask`)

| Endpoint | Purpose |
| --- | --- |
| `GET /` | Interactive Web Board UI ([`src/board/ui.ts`](src/board/ui.ts)) |
| `GET /health` | Server status, active storage mode (`sqlite` or `memory`), and item counts |
| `GET /api/snapshot` | Full board snapshot plus live `blueprint/` validation status |
| `GET /api/blueprint` | Blueprint configuration and structural validation summary |
| `GET /api/threads`, `POST /api/threads`, `GET /api/threads/:id` | List, create, or inspect threads, messages, and derived workflow state |
| `POST /api/threads/:id/replies`, `POST /api/threads/:id/events` | Post replies or apply Blueprint transition events (`TransitionEvent`) |
| `GET /api/tasks`, `POST /api/tasks`, `POST /api/tasks/:id/{claim,release,block,unblock,complete,fail}` | Create and manage leased `BoardTask` records |
| `POST /api/proofs/run`, `POST /api/demo/seed`, `GET /api/events` | Run the Proof Engine, seed demo threads, or subscribe to live SSE events |

---

## How the Proof Engine Works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/proof-loop-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/proof-loop-light.svg">
    <img alt="workbench 4-layer LawSuite verification and TypeScript Compiler AST Mutation Gate achieving 0 surviving mutants" src="assets/proof-loop-light.svg" width="100%">
  </picture>
</p>

Every `LawSuite` defined in [`src/verifier/laws.ts`](src/verifier/laws.ts) verifies an owned pure module across four deterministic layers before feeding into the AST mutation gate:

1. **Fixed Edge Cases (`fixed`):** Explicit regression histories targeting boundary classification and transition inputs.
2. **Constructed Reachability (`constructed`):** Scenario histories that must not only match the independent model, but also prove (`enters`) that every critical stage, gate, verdict, and rejection path is genuinely exercised.
3. **Seeded Fuzzing vs. Independent Model (`generate` + `model`):** Uses a deterministic Mulberry32 PRNG (`VERIFY_SEED`, default `20261212`) to execute hundreds of randomized event histories and compare every step's output, labels, and completion predicate against an independent specification model (`src/verifier/router-laws.ts`).
4. **Negative Calibrations (`calibrations`):** Injects deliberate faults into observed outputs and confirms `compare()` rejects each one under the exact named law ID.
5. **TS Compiler AST Mutator (`verify:gaps`):** [`src/verifier/mutator.ts`](src/verifier/mutator.ts) and [`src/verifier/gaps.ts`](src/verifier/gaps.ts) parse `src/blueprint/router.ts` via the TypeScript Compiler API, mutate operators (`===`/`!==`, `<`/`<=`, `>`/`>=`, `&&`/`||`, unary `!` removal, `true`/`false`, `0`/`1` boundaries, and forced `if` conditions), transpile each mutant into an isolated temp directory, and fail the build if any mutant survives (`92/92` killed, `0` surviving).

---

## Available Scripts

| Script | Command | Purpose |
| --- | --- | --- |
| `board:start` | `npm run build && npm run board:serve` | Build `dist/` and start the local Board HTTP + SSE + UI server on `:4100`. |
| `board:serve` | `node --env-file-if-exists=.env dist/board/server.js` | Launch an already-built Board HTTP + SSE + UI server. |
| `build` | `tsc -p tsconfig.build.json` | Compile TypeScript in `src/` to `dist/`. |
| `typecheck` | `tsc -p tsconfig.json --noEmit` | Strict typecheck across `src/`, `tests/`, and `vitest.config.ts`. |
| `lint` | `eslint .` | Lint TypeScript sources, tests, and `scripts/*.mjs`. |
| `test` | `vitest run` | Run all behavioral law, verifier, board, and self-ownership tests (`4` files, `11` tests). |
| `blueprint:validate` | `node --env-file-if-exists=.env scripts/validate-blueprint.mjs` | Validate `blueprint/blueprint.json`, role files, and stage transitions. |
| `verify:gaps` | `node --env-file-if-exists=.env scripts/check-gaps.mjs` | Mutate `src/blueprint/router.ts` AST and assert `0` surviving mutants (`92/92` killed). |
| `workflow:demo` | `node --env-file-if-exists=.env scripts/demo-workflow.mjs` | Run an end-to-end in-memory research + feature lifecycle demo (`136` checks, `2` gate rejections). |
| `verify` | *(runs `build`, `typecheck`, `lint`, `test`, `blueprint:validate`, `verify:gaps`, `workflow:demo`)* | Single end-to-end verification command. |

---

## Repository Structure

```text
workbench/
├── .github/
│   ├── ISSUE_TEMPLATE/              # Bug, feature, and question issue forms + config
│   ├── PULL_REQUEST_TEMPLATE.md     # Law-first PR checklist
│   └── workflows/ci.yml             # Verification + self-owned/SVG hygiene CI
├── assets/
│   ├── badges/                      # Self-owned static SVG pill badges (height="22")
│   ├── workbench-hero-{light,dark}.svg
│   ├── architecture-flow-{light,dark}.svg
│   └── proof-loop-{light,dark}.svg
├── blueprint/
│   ├── blueprint.json               # Declarative tracks, stages, gates, channels, and policy
│   └── roles/                       # coordinator.md, builder.md, researcher.md
├── docs/
│   ├── GETTING_STARTED.md           # Hands-on install, server, REST/SSE, and SQLite guide
│   └── CUSTOMIZING.md               # Guide to tracks, pure modules, LawSuites, and verify:gaps
├── scripts/
│   ├── check-gaps.mjs               # Runs AST mutation gap check on router.ts
│   ├── demo-workflow.mjs            # Zero-disk-artifact end-to-end demo
│   └── validate-blueprint.mjs       # Validates blueprint/ config and role files
├── src/
│   ├── index.ts                     # Public library exports
│   ├── blueprint/                   # types.ts, router.ts, validator.ts
│   ├── board/                       # types.ts, store.ts, engine.ts, runner.ts, ui.ts, server.ts
│   └── verifier/                    # prng.ts, laws.ts, router-laws.ts, mutator.ts, gaps.ts
├── tests/
│   ├── blueprint.laws.test.ts       # Executes router behavioral law suite
│   ├── blueprint.validation.test.ts # Validates blueprint/ & repository self-ownership
│   ├── board.integration.test.ts    # Memory/SQLite stores, leases, HTTP & SSE tests
│   └── verifier.test.ts             # Tests PRNG, calibration failures, and gap detection
├── .env.example                     # Optional PORT, HOST, storage mode, data dir, and seed
├── AGENTS.md                        # Working rules for coding agents
├── ARCHITECTURE.md                  # Deep module contracts, invariants, and API reference
├── CODE_OF_CONDUCT.md               # Community standards (Contributor Covenant v2.1)
├── CONTRIBUTING.md                  # Law-first contribution workflow and PR checklist
├── LICENSE                          # MIT License
├── SECURITY.md                      # Threat model and private vulnerability reporting
├── SUPPORT.md                       # Troubleshooting and support channels
└── package.json                     # Zero runtime dependencies; TypeScript + Vitest + ESLint
```

---

## Customize for Your Project

1. **Add or modify workflow stages/roles:** Update [`blueprint/blueprint.json`](blueprint/blueprint.json) and role guides under `blueprint/roles/`, then run `npm run blueprint:validate`.
2. **Add pure domain logic:** Keep business rules pure (zero I/O or timers) under `src/<domain>/`.
3. **Write an independent law suite:** Add `src/verifier/<domain>-laws.ts` using `defineLawSuite`, covering `fixed` edge cases, `constructed` reachability histories, seeded `generate` sequences against an independent `model`, and negative `calibrations`.
4. **Gate with mutation analysis:** Wire the new file into [`scripts/check-gaps.mjs`](scripts/check-gaps.mjs) and run `npm run verify` to confirm `0` surviving mutants.

Follow the full walkthrough in [`docs/CUSTOMIZING.md`](docs/CUSTOMIZING.md).

---

## Companion Examples

Ready-to-copy standalone applications live in **[smithdak/workbench-examples](https://github.com/smithdak/workbench-examples)**:

| Example | Domain | Default Port | Mutants Killed | Link |
| --- | --- | --- | --- | --- |
| **`default-blueprint`** | Software delivery (`research` + `work`, `scoping`/`approval`/`handoff` gates) | `4100` | `92/92` | [View in `workbench-examples`](https://github.com/smithdak/workbench-examples/tree/main/examples/default-blueprint) |
| **`incident-response`** | Production SEV triage (`investigate` -> `mitigate` -> `postmortem`, `commander_ack`/`all_clear`/`postmortem_signoff` gates) | `4101` | `90/90` | [View in `workbench-examples`](https://github.com/smithdak/workbench-examples/tree/main/examples/incident-response) |
| **`release-train`** | Canary release trains (`candidate` -> `staging` -> `canary` -> `prod` + `hotfix` + `rollback_review`) | `4102` | `121/121` | [View in `workbench-examples`](https://github.com/smithdak/workbench-examples/tree/main/examples/release-train) |

---

## Documentation & Community

- [`ARCHITECTURE.md`](ARCHITECTURE.md) — Core invariants, storage backends, task leases, and HTTP/SSE API contracts
- [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md) — First-run setup, Board UI tour, REST/SSE `curl` recipes, and SQLite inspection
- [`docs/CUSTOMIZING.md`](docs/CUSTOMIZING.md) — Adding tracks, pure modules, independent `LawSuite`s, and AST mutation gates
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — Law-first contribution workflow and review checklist
- [`SECURITY.md`](SECURITY.md) — Local-first threat model and private vulnerability disclosure
- [`SUPPORT.md`](SUPPORT.md) — Common setup issues, port overrides, and state resets
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — Contributor Covenant v2.1
- [`LICENSE`](LICENSE) — MIT License
