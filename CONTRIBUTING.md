# Contributing to `workbench`

Thank you for contributing to `workbench`. This repository uses a **law-first** engineering workflow so every behavioral guarantee remains explicit, deterministic, and verified against both an independent model and TypeScript AST mutation testing.

---

## Prerequisites

- **Node.js `>=22.18.0`** (required for `node:sqlite`, `node:http`, and `--env-file-if-exists`)
- **npm**

Verify your local toolchain before making changes:

```bash
node -v
npm install
npm run verify
```

---

## Law-First Development Workflow

1. **Start with the behavioral law:** Before altering state machine or domain rules, add or update the law statement, constructed reachability history, and negative calibration in `src/verifier/` (for example, [`src/verifier/router-laws.ts`](src/verifier/router-laws.ts)). Confirm the calibration fails under the exact expected law ID.
2. **Keep pure domain logic isolated:** Place deterministic rules in `src/<domain>/` with zero filesystem I/O, network calls, timers, or global mutable state. Pure modules let [`src/verifier/gaps.ts`](src/verifier/gaps.ts) evaluate dozens of AST mutants in milliseconds.
3. **Update the declarative blueprint when topology changes:** Keep [`blueprint/blueprint.json`](blueprint/blueprint.json) and the role guides under `blueprint/roles/` synchronized with any new tracks, stages, channels, or gates, then verify with `npm run blueprint:validate`.
4. **Keep Board & UI changes safe and idempotent:**
   - Wire board labels, watchers, or lease behaviors in [`src/board/engine.ts`](src/board/engine.ts) and [`src/board/server.ts`](src/board/server.ts), preserving deterministic IDs and idempotent writes.
   - In [`src/board/ui.ts`](src/board/ui.ts), construct dynamic DOM elements exclusively with `document.createElement` and `textContent` — never inject untrusted text with `innerHTML`. Preserve native `<dialog>`, `<label for>`, and `:focus-visible` keyboard accessibility patterns.
5. **Run the full verification suite:**

```bash
npm run verify
```

Every stage (`build`, `typecheck`, `lint`, `test`, `blueprint:validate`, `verify:gaps`, `workflow:demo`) must exit `0` with **0 surviving AST mutants**.

---

## Non-Negotiable Repository Standards

- **Zero runtime dependencies:** Do not add a `"dependencies"` block to `package.json`. Keep tooling strictly in `"devDependencies"` and avoid adding unnecessary third-party packages.
- **100% self-owned assets and documentation:** Never reference external image or badge hosts (such as `shields.io` or external CDNs). All visual assets live in `assets/` as pure inline-attribute SVGs (`<style>`, `<script>`, `<foreignObject>`, and external URLs are forbidden).
- **Zero external template vendor references:** `tests/blueprint.validation.test.ts` and `.github/workflows/ci.yml` enforce that the repository remains completely independent and free of prohibited vendor references across all committed files.
- **Never weaken checks:** Do not skip tests, disable ESLint rules, relax `tsconfig.json` strictness, or suppress `verify:gaps` mutant failures.

---

## Pull Request Checklist

Before opening a pull request, confirm every item below:

- [ ] `npm run verify` passes locally with exit code `0` and `0 surviving mutants`
- [ ] New or changed domain behavior includes an independent model update, constructed reachability check, and negative calibration
- [ ] UI changes use safe DOM APIs (`createElement`, `textContent`) and remain keyboard-accessible
- [ ] Documentation links, `#heading-anchor` targets, and any modified `assets/*.svg` files are valid and self-contained
- [ ] All contributors agree to abide by our [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md); security issues are reported privately per [`SECURITY.md`](SECURITY.md)
