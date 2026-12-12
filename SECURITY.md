# Security Policy

## Supported Versions

Security fixes are applied to the active `main` branch (`1.x` release line):

| Version / Branch | Supported |
| --- | --- |
| `main` (`1.x`) | Yes |
| Older commits / forks | No |

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Report suspected vulnerabilities privately using GitHub Security Advisories:

- **Submit a private report:** [https://github.com/smithdak/workbench/security/advisories/new](https://github.com/smithdak/workbench/security/advisories/new)

Include as much of the following as possible:

1. A clear description of the vulnerability and affected file(s) (e.g., `src/board/server.ts`, `src/board/ui.ts`, `src/board/store.ts`, `src/verifier/gaps.ts`).
2. Step-by-step reproduction instructions or a minimal test script.
3. Expected vs. actual impact (such as XSS, path traversal, SQLite query manipulation, or AST mutator code-loading boundaries).

You can expect an initial acknowledgment within **72 hours** and a remediation plan or status update once reproduced.

---

## Local-First Threat Model & Security Design

`workbench` is designed as a self-owned local coordination and verification tool:

- **Loopback binding by default:** `startBoardServer` in [`src/board/server.ts`](src/board/server.ts) binds to `127.0.0.1` on port `4100`. Exposing `HOST=0.0.0.0` on an untrusted network is unsupported without placing an authenticated reverse proxy in front of the server, as the built-in REST API has no authentication layer.
- **Zero runtime dependencies:** `package.json` contains no runtime `dependencies`, eliminating third-party transitive runtime supply-chain exposure.
- **Safe Web Board DOM rendering:** [`src/board/ui.ts`](src/board/ui.ts) constructs dynamic content via `document.createElement` and `textContent`, avoiding `innerHTML` with thread titles, bodies, or labels.
- **Parameterized SQLite queries:** [`src/board/store.ts`](src/board/store.ts) uses Node's built-in `node:sqlite` (`DatabaseSync`) with bound `?` parameters for every read and write.
- **Static inline-only SVG assets:** All visuals under `assets/` use pure SVG primitives with inline presentation attributes and contain zero `<script>`, `<foreignObject>`, `<style>`, or external network references.
