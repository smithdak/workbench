# Getting Started with `workbench`

This walkthrough takes you from a fresh clone to running the full Proof Engine verification suite, launching the interactive Coordination Board over SQLite and SSE, and driving workflow transitions through the REST API.

---

## 1. Prerequisites & Installation

`workbench` requires **Node.js `>=22.18.0`** (for built-in `node:sqlite`, `node:http`, and `--env-file-if-exists`) and `npm`. There are **0 runtime dependencies**.

```bash
git clone https://github.com/smithdak/workbench.git
cd workbench
node -v
npm install
```

---

## 2. Run the Full Verification Gate

Before starting the server, verify the entire repository with a single command:

```bash
npm run verify
```

`npm run verify` runs seven sequential stages:

| Step | Script | What It Checks |
| --- | --- | --- |
| 1 | `npm run build` | Compiles `src/` to `dist/` via `tsconfig.build.json`. |
| 2 | `npm run typecheck` | Runs strict `tsc --noEmit` across `src/`, `tests/`, and `vitest.config.ts`. |
| 3 | `npm run lint` | Runs `eslint .` across TypeScript sources, tests, and `scripts/*.mjs`. |
| 4 | `npm test` | Runs Vitest (`4` test files, `11` tests) covering laws, board SQLite/HTTP/SSE integration, verifier calibration, blueprint validation, and self-ownership scans. |
| 5 | `npm run blueprint:validate` | Validates `blueprint/blueprint.json`, role files under `blueprint/roles/`, and stage transitions. |
| 6 | `npm run verify:gaps` | Mutates `src/blueprint/router.ts` via the TypeScript Compiler API and asserts `0` surviving mutants (`92/92` killed). |
| 7 | `npm run workflow:demo` | Executes an end-to-end in-memory research + feature lifecycle (`136` proof checks passed, `2` gate rejections enforced) with zero disk artifacts. |

---

## 3. Configure Environment (Optional)

Copy [`.env.example`](../.env.example) to `.env` if you want to customize defaults:

```env
PORT=4100
HOST=127.0.0.1
WORKBENCH_STORAGE=sqlite
WORKBENCH_DATA_DIR=.workbench
VERIFY_SEED=20261212
```

- `WORKBENCH_STORAGE=sqlite` persists threads, messages, tasks, and events into `${WORKBENCH_DATA_DIR}/board.sqlite` using SQLite WAL mode.
- `WORKBENCH_STORAGE=memory` keeps all state in memory (automatically enabled when `NODE_ENV=test` or `VITEST` is set).

---

## 4. Start the Interactive Web Board Server

Start the server with one command:

```bash
npm run board:start
```

This runs `npm run build` and then launches `node --env-file-if-exists=.env dist/board/server.js`, listening at `http://127.0.0.1:4100`. Press `Ctrl+C` to stop the server gracefully (closing active SSE connections and flushing SQLite WAL state).

Open `http://127.0.0.1:4100` in your browser:

1. Click **Seed Demo** to create `demo-research-1` (a bounded question) and `demo-feature-1` (a feature with `scoping` open and `needs_spec: true`).
2. Switch between **#inbox**, **#research**, **#work**, and **#proofs** channels.
3. Open `demo-feature-1` and inspect its state transitions:
   - Resolve the `scoping` gate (`resolve_scoping`).
   - Submit the spec (`submit_spec`) and approve it (`approve_spec`) to enter `implement`.
   - Try clicking `Finish Implement -> Review` before recording proof: `router.ts` rejects the transition with `proof_required`.
   - Click **Run Proof Check** to run `createRouterLawSuite()` (`150` fuzzed runs + fixed/constructed/calibration checks) and record `proofStatus: passed` with `survivingMutants: 0`.
   - Complete `implement -> review`, record `review_verdict`, and resolve `handoff` (`human_merge` or `human_close`) to reach `end`.

---

## 5. Drive the Workflow via REST & SSE

With `npm run board:start` running in another terminal, you can inspect and mutate board state with `curl`:

```bash
# 1. Check health and active storage mode
curl -s http://127.0.0.1:4100/health

# 2. Stream live board events over Server-Sent Events (Ctrl+C to disconnect)
curl -N http://127.0.0.1:4100/api/events

# 3. Post a new request to #inbox (inbox_router classifies it and creates task-req-201)
curl -s -X POST http://127.0.0.1:4100/api/threads \
  -H "content-type: application/json" \
  -d '{
    "id": "req-201",
    "channel": "inbox",
    "title": "Add webhook signature check",
    "body": "Verify HMAC headers on inbound webhooks.",
    "author": "cli-user",
    "labels": {
      "request.kind": "feature",
      "request.needs_spec": "false",
      "request.has_open_scoping": "false"
    }
  }'

# 4. Inspect thread state and linked task
curl -s http://127.0.0.1:4100/api/threads/req-201

# 5. Advance triage -> implement
curl -s -X POST http://127.0.0.1:4100/api/threads/req-201/events \
  -H "content-type: application/json" \
  -d '{"actor":"builder","event":{"type":"triage_complete","needsSpec":false}}'

# 6. Run the Proof Engine and apply record_proof directly to req-201
curl -s -X POST http://127.0.0.1:4100/api/proofs/run \
  -H "content-type: application/json" \
  -d '{"seed":20261212,"threadId":"req-201"}'

# 7. Now finish_implement succeeds
curl -s -X POST http://127.0.0.1:4100/api/threads/req-201/events \
  -H "content-type: application/json" \
  -d '{"actor":"builder","event":{"type":"finish_implement","skipReview":false}}'
```

---

## 6. Inspecting Local SQLite State

When running in `sqlite` mode, `SqliteBoardStore` ([`src/board/store.ts`](../src/board/store.ts)) creates `.workbench/board.sqlite` with four tables:

- `threads` (`id`, `channel`, `title`, `body`, `author`, `labels_json`, `created_at`, `updated_at`)
- `messages` (`id`, `thread_id`, `author`, `body`, `created_at`)
- `tasks` (`id`, `channel`, `thread_id`, `title`, `status`, `assignee`, `lease_token`, `lease_expires_at`, `block_kind`, `block_reason`, `result`, `labels_json`, `created_at`, `updated_at`)
- `events` (`seq`, `type`, `channel`, `thread_id`, `task_id`, `payload_json`, `created_at`)

You can inspect it with Node's built-in `node:sqlite`:

```bash
node -e "import { DatabaseSync } from 'node:sqlite'; const db = new DatabaseSync('.workbench/board.sqlite'); console.log(db.prepare('SELECT id, channel, title FROM threads').all());"
```

---

## 7. Next Steps

- **Customize tracks, laws & mutation checks:** Read [`CUSTOMIZING.md`](CUSTOMIZING.md)
- **Understand internal contracts:** Read [`../ARCHITECTURE.md`](../ARCHITECTURE.md)
- **Explore domain-specific starters:** Visit **[smithdak/workbench-examples](https://github.com/smithdak/workbench-examples)** (`default-blueprint`, `incident-response`, and `release-train`)
