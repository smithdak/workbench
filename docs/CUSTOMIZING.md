# Customizing `workbench`

`workbench` follows a **Functional Core / Imperative Shell** architecture so you can adapt its tracks, stages, gates, and pure domain logic while preserving machine-checked behavioral proofs and `0` surviving AST mutants.

---

## 1. Architecture Boundaries

| Layer | Directory | Responsibility | Purity Rule |
| --- | --- | --- | --- |
| **Blueprint Config** | [`blueprint/`](../blueprint/blueprint.json) | Tracks, stages, transition edges, gates, roles, and verification policy | Declarative JSON + role Markdown |
| **Functional Core** | [`src/blueprint/`](../src/blueprint/router.ts) | `classifyRequest`, `transitionState`, `canComplete`, `projectLabels` | Pure & deterministic: zero I/O, timers, or random state |
| **Imperative Shell** | [`src/board/`](../src/board/engine.ts) | SQLite/memory storage, `inbox_router`, `ClaimedTask` leases, HTTP/SSE server, Web UI | Side effects live here only |
| **Proof Engine** | [`src/verifier/`](../src/verifier/laws.ts) | `LawSuite` runner, Mulberry32 PRNG, independent specification models, AST mutator | Owns pure core modules |

---

## 2. Updating Tracks, Stages, Gates, and Role Guides

1. Edit [`blueprint/blueprint.json`](../blueprint/blueprint.json):
   - Add or update `channels`, `roles`, `tracks`, `stages`, or `gates`.
   - Note that [`src/blueprint/validator.ts`](../src/blueprint/validator.ts) requires:
     - Channels `inbox`, `research`, `work`, `proofs`
     - Gates `scoping`, `approval`, `handoff` (plus any custom gates you add)
     - Tracks `research` and `work` (each with a valid `initialStage`, `ownerRole` pointing to an existing role Markdown file, and an `end` stage)
     - `verificationPolicy.requireProofBeforeReview: true` and a non-negative integer `maxSurvivingMutants`
2. Add or update role guides under `blueprint/roles/*.md`.
3. Validate the blueprint immediately:

```bash
npm run blueprint:validate
```

4. Keep `src/blueprint/types.ts` and `src/blueprint/router.ts` aligned with any new stages, gates, or transition events.

---

## 3. Writing or Extending Pure Domain Logic

Keep domain state machines and classifiers in pure TypeScript modules under `src/<domain>/`:

- Accept plain immutable inputs and return new state objects (`{ accepted: true, state }` or `{ accepted: false, reason, state }`).
- Avoid `Date.now()`, `Math.random()`, `node:fs`, `process.env`, or module-level mutable caches inside pure modules.
- Why this matters: `src/verifier/gaps.ts` transpiles each AST mutant into an isolated `.mjs` file and runs hundreds of generated histories against it. Pure modules execute in milliseconds and behave identically under every seed.

---

## 4. Authoring an Independent `LawSuite`

Every owned pure module should have a dedicated law suite in `src/verifier/<domain>-laws.ts` built with `defineLawSuite` from [`src/verifier/laws.ts`](../src/verifier/laws.ts).

A complete `LawSuite<H, O>` has five parts:

1. **`laws` (`LawDefinition[]`):** Human-readable IDs and statements of every invariant (e.g., `terminal-immutability`, `gate-lock`, `proof-gate`).
2. **`fixed` (`FixedHistory<H>[]`):** Explicit edge cases that might occur infrequently under random generation.
3. **`constructed` (`ConstructedHistory<H>[]`):** Scenario histories with `enters: string[]` asserting that every critical stage, gate, verdict, and rejection path is reached.
4. **`generate` + `model` + `compare`:**
   - `generate(rng)` uses [`SeededRng`](../src/verifier/prng.ts) (`createRng(seed)`) to build valid and adversarial event sequences.
   - `model(history)` computes expected outputs independently of the production module under test.
   - `compare(observed, expected)` returns `passComparison()` or `failComparison(lawId, message, diff)`.
5. **`calibrations` (`CalibrationCase<H, O>[]`):** Deliberately corrupts an observed output and verifies `compare()` fails under the **exact** expected `law` ID. This proves your test oracle actually detects violations instead of passing vacuously.

Example skeleton:

```ts
import { defineLawSuite, failComparison, passComparison } from './laws.js'

export function createDomainLawSuite(impl = defaultImpl) {
  return defineLawSuite({
    id: 'my-domain-laws',
    owns: ['src/domain/rules.ts'],
    laws: [
      { id: 'monotonic-seq', statement: 'Sequence numbers never decrease.' },
    ],
    fixed: [/* edge cases */],
    constructed: [
      { name: 'reaches-terminal', history: /* ... */, enters: ['stage:end'] },
    ],
    calibrations: [
      {
        name: 'detects-regression',
        law: 'monotonic-seq',
        history: /* ... */,
        corrupt(observed) {
          return { ...observed, seq: -1 }
        },
      },
    ],
    generate(rng) {
      /* deterministic seeded history */
    },
    run(history) {
      /* execute impl and record visited states */
    },
    model(history) {
      /* independent reference calculation */
    },
    compare(observed, expected) {
      if (observed.seq !== expected.seq) {
        return failComparison('monotonic-seq', 'Sequence mismatch')
      }
      return passComparison()
    },
  })
}
```

Add a Vitest spec in `tests/` calling `assertLawSuite(runLawSuite(createDomainLawSuite()))`.

---

## 5. Gating Pure Modules with AST Mutation Analysis (`verify:gaps`)

[`src/verifier/mutator.ts`](../src/verifier/mutator.ts) uses the TypeScript Compiler API to generate syntactic mutants across executable code (skipping type-only nodes and imports/exports):

- Binary operators: `===` <-> `!==`, `<` <-> `<=`, `>` <-> `>=`, `&&` <-> `||`
- Unary `!` removal (`!cond` -> `(cond)`)
- Boolean literals (`true` <-> `false`)
- Boundary numeric literals (`0` <-> `1`)
- Conditional branches (`if (expr)` forced to `true` and `false`)

Wire your pure module into [`scripts/check-gaps.mjs`](../scripts/check-gaps.mjs) using `runMutationGapCheck`:

```js
const report = await runMutationGapCheck({
  filePath: resolve(process.cwd(), 'src/domain/rules.ts'),
  createSuite: (mod) => createDomainLawSuite(mod),
  runs: 60,
  seed,
})
```

Run `npm run verify:gaps`. If any mutant survives, `check-gaps.mjs` prints its exact file, line, column, kind, and token diff (`original` -> `replacement`). Strengthen your `fixed`, `constructed`, or `generate` coverage in the law suite until `survived === 0`.

---

## 6. Wiring Board Integration & Safe Web UI Controls

Once the pure module and its law suite pass with `0` surviving mutants:

1. **Board engine & server ([`src/board/engine.ts`](../src/board/engine.ts), [`src/board/server.ts`](../src/board/server.ts)):**
   - Map incoming thread labels in `parseWorkRequestFromThread` / `parseStateFromLabels`.
   - Keep `postThread`, `reply`, and `createTask` calls idempotent with deterministic IDs (`route-${id}`, `task-${id}`).
2. **Web Board UI ([`src/board/ui.ts`](../src/board/ui.ts)):**
   - Update stage pipeline controls and badge rendering using `document.createElement` and `textContent` (never `innerHTML` with user-controlled strings).
   - Keep `<dialog>`, `<label for>`, and `:focus-visible` accessibility intact.
3. **Final check:** Run `npm run verify` to confirm build, typecheck, lint, unit/integration tests, blueprint validation, mutation gaps, and the workflow demo all pass together.
