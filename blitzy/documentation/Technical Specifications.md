# Technical Specification

# 1. Introduction

## 1.1 Executive Summary

`hello-service` is a private (unpublished) Node.js package, version 1.0.0, that implements one small, fully specified HTTP service. It answers `GET /` with the plain-text body `Hello, world!` and `GET /?name=Ada` with `Hello, Ada!`. The entire service is a single 365-line CommonJS module, `src/server.js`, built on Node's built-in `node:http` module, with no third-party package in either `dependencies` or `devDependencies` (`package.json:10-11`). Its behaviour is pinned by a 20-test `node:test` suite (`test/server.test.js`, 1,813 lines) and documented in a 362-line `README.md`.

| Attribute | Value | Evidence |
| --- | --- | --- |
| Package identity | `hello-service` 1.0.0, `private: true`, not publishable | `package.json:2-5` |
| Runtime | Node.js `>=20`, CommonJS (`"type": "commonjs"`) | `package.json:6-8` |
| Dependencies | 0 runtime, 0 development; lockfile resolves only the root package | `package.json:10-11`, `package-lock.json:6-15` |
| Implementation | One module, `src/server.js` (365 lines); single import, `node:http` | `src/server.js:32` |
| Verification | 20 tests, 20 pass, 0 fail, 881 ms on Node v22.23.5 (measured in this checkout) | `npm test`; `test/server.test.js` |
| Documentation | `README.md` (nine sections) plus the project-status guide under `blitzy/documentation/` | `README.md`, `blitzy/documentation/Project Guide.md` |

**Core business problem.** The repository contains no business case, market analysis, ROI model or customer-facing product description; the requirement baseline it cites (the "AAP") is not present in the checkout and appears only as clause references inside `blitzy/documentation/Project Guide.md`. What the code, README and guide jointly assert is narrower and entirely verifiable: teams need a greeting endpoint whose contract is exhaustive, whose behaviour is deterministic, and whose operational footprint is a single Node process with nothing to install, migrate, configure beyond a port, or protect. `hello-service` answers that need by fixing every response — status, headers, exact body, and the precedence between competing rules — in code and in tests, so a consumer can rely on the response without reading the implementation. The README states the same intent: a "tiny stateless web service that returns a plain-text greeting, with no dependencies beyond Node.js" (`README.md:3`, `package.json:4`).

**Key stakeholders and users.**

| Stakeholder | Interest | How the system serves them |
| --- | --- | --- |
| Developers installing and extending the service | Get it running with no setup debt | `npm install` downloads nothing; `npm start` runs `node src/server.js`; `require('./src/server.js')` exposes `createServer` and `greet` without listening (`README.md:22-46`, `src/server.js:361-365`) |
| QA engineers and reviewers | Exact, checkable expectations | A twelve-row request-to-response matrix in `README.md:277-289` and 20 tests that assert literal bodies, statuses and headers (`test/server.test.js:871-1813`) |
| Operators and host owners | Predictable start-up, clear failure modes | Optional `PORT` (default 3000), exact start-up and failure messages, and exit code 1 with no listening socket on invalid configuration (`src/server.js:307-357`, `README.md:327-357`) |
| Security and privacy reviewers | No data at rest, no echo-based rendering risk, no supply chain | Stateless module scope of constants only, plain-text responses with `X-Content-Type-Options: nosniff`, and diagnostics built from fixed literals (`src/server.js:28-29`, `src/server.js:46-86`, `src/server.js:152-183`) |

**Expected business impact and value proposition.** The value is concentrated in four properties that the repository demonstrates rather than asserts:

- **No dependency supply chain.** Both dependency maps are empty and `package-lock.json` holds only the root entry, so `npm ci --offline` downloads nothing and leaves the lockfile byte-identical (verified as the "package gate" in `blitzy/documentation/Project Guide.md` §3). There is no third-party package to audit, patch or licence-review.
- **No data-handling obligations.** The service stores nothing between requests, writes nothing to disk, and logs no request data; log lines contain only a stage label, a fixed error-class label and an allow-listed Node error code (`src/server.js:152-183`). The greeted name is echoed to the caller and then forgotten.
- **No rendering surface for echoed input.** Every generated response is `text/plain; charset=utf-8` with `nosniff`, and nothing is escaped because nothing is rendered: `?name=%3Cb%3EAda%3C%2Fb%3E` returns `Hello, <b>Ada</b>!` as literal text (`README.md:306`, `src/server.js:126-135`).
- **Cheap, repeatable verification.** The whole suite passes in under one second on loopback-only, OS-assigned ports, so it can gate every change without a fixed port, DNS, network access or a running server (`README.md:115-131`).

Measured in this checkout, `npm test` reports 20 tests, 20 pass, 0 fail and exits 0 in 881 ms; statement coverage of `src/server.js` is 97.26% lines, 92.86% branches and 82.35% functions. The project guide records 71 of 80 planned hours complete (88.8%), with the remaining 9 hours spent on verification and decisions rather than construction (`blitzy/documentation/Project Guide.md` §2). The repository defines no revenue, cost-saving or adoption KPI, so no such figure is claimed here.


## 1.2 System Overview

`hello-service` is deliberately small: one process, one module, one route, one environment variable, and no outbound calls. The three sub-sections below place that design in its organisational and technical context, enumerate the components that implement it, and state the criteria by which the delivered system is judged.

### 1.2.1 Project Context

**Business context and market positioning.** The package is marked `"private": true`, so it cannot be published to a registry (`package.json:5`). Its stated purpose is a "tiny stateless web service that returns a plain-text greeting" (`package.json:4`), documented for developers who "install, run and test it locally" (`blitzy/documentation/Project Guide.md` §1.1). Its position is therefore a contract-complete reference implementation rather than a product line: the differentiator the repository actually demonstrates is rigour, not features — every request shape is specified in `README.md:277-289` and asserted by a test, and the implementation adds no library that would blur the boundary. The project guide summarises the intended deployment as "a local, single-user service started with `npm start`" (§8). No market segment, customer, competitor or pricing statement exists anywhere in the checkout.

**Current system limitations — does it replace anything?** No. Repository history shows the checkout began as an unrelated Python scaffold: commit `0ccc3f3` added only `submod.py`, commit `38cfbd5` created a one-line placeholder `README.md`, and the Node service arrived greenfield in `f017f32` (`package.json` and lockfile), `017506a` (`src/server.js`) and `e109560` (`test/server.test.js`). Commit `1befeba` then replaced the placeholder README with the current documentation. Consequences:

- There is no predecessor system, no migration path, no data conversion and no decommissioning obligation.
- Three unrelated artifacts remain in the tree and are not part of the service: `submod.py` (a Python `print_hi` demo), `test/main.py` (an IDE-generated sample printing `Hello Blitzy`), `test/README.md` (the seven-byte heading `# sub_1`), and the one-byte root file `SubMod121426` containing `1`. The project guide records the owner's open question about whether `submod.py` belongs in this repository (§5.2 row 4); none of these files is loaded by `npm start` or `npm test`.
- The only "limitation" the project records against the delivered system is verification coverage rather than capability: cross-platform parity is the single partially completed requirement (about 60%), because only a macOS arm64 host was available (`blitzy/documentation/Project Guide.md` §5.1, §5.2 row 7).

**Integration with the existing enterprise landscape.** The service integrates at exactly two points, and the checkout contains no other integration.

| Touchpoint | Direction and shape | Evidence |
| --- | --- | --- |
| HTTP/1.1 listener | Inbound only. Binds every network interface on `PORT` (default 3000, `0` lets the OS choose), serves one route `/`, and makes no outbound connection of any kind | `src/server.js:351-356`, `README.md:48-49` |
| Toolchain | npm scripts are the only build/run/test interface: `npm start` runs `node src/server.js`, `npm test` runs `node --test test/server.test.js`; there is no build, bundler, lint or type-check step | `package.json:9`, `blitzy/documentation/Project Guide.md` §9 |
| Runtime baseline | Node.js `>=20` with its bundled npm is the sole prerequisite; no database, cache, container, credential, API key or network access is required | `package.json:8`, `README.md:6-14` |
| Upstream infrastructure | None in code. The project explicitly defers TLS termination, authentication, body-size capping and rate limiting to a fronting proxy if the service is ever exposed beyond a trusted network | `blitzy/documentation/Project Guide.md` §6 risks 3 and 6 |

Two environmental constraints bear on that landscape. First, Node.js 20 reached end of life on 2026-04-30 while `engines.node` is still `>=20`, so a maintained LTS (22, supported to 2027-04-30, or 24, to 2028-04-30) is the recommended runtime (`README.md:12-14`, `blitzy/documentation/Project Guide.md` §6 risk 1). Second, because `listen()` is called without a host argument, the unauthenticated service is reachable from the local network by design; the project accepts that exposure as a risk requiring trusted networks or host-firewall rules (§6 risks 3 and 4).

### 1.2.2 High-Level Description

**Primary system capabilities.**

| Capability | Behaviour | Implementation |
| --- | --- | --- |
| Greeting resolution | `GET /` returns `200 Hello, world!`; `GET /?name=Ada` returns `200 Hello, Ada!`; a blank or absent name falls back to the default | `greet`, `src/server.js:109-124` |
| Name handling | Surrounding Unicode whitespace trimmed, interior whitespace kept, length counted in code points (50 maximum, exactly 50 accepted), no normalisation and no escaping | `src/server.js:109-124`, `README.md:296-307` |
| Exact-path routing | Only `/` is routed; every other path returns `404 Not found.` for every recognised method, checked before method and name | `src/server.js:260-267` |
| Method policy | Any method Node's parser recognises other than `GET`, including `HEAD`, `OPTIONS` and WebDAV verbs, returns `405 Method not allowed.` with `Allow: GET` | `src/server.js:269-275` |
| `HEAD` semantics | The status and headers of the body the route selects, including its `Content-Length` (19 or 10), with no body sent | `src/server.js:137-141`, `README.md:314-317` |
| CONNECT containment | Raw `405` on `/` or `404` elsewhere with `Connection: close`, never a tunnel, socket bounded at 5 seconds from hand-off | `rejectConnect`, `src/server.js:196-232` |
| Error boundary | Unexpected errors yield `500 Something went wrong.` while a replacement response can still be written, otherwise the connection is destroyed; the server keeps serving either way | `src/server.js:285-298` |
| Literal-only diagnostics | One stderr line per fault carrying a stage label, a fixed error-class label and an allow-listed Node error code — never a message, stack, `err.name` or request data | `src/server.js:152-183` |
| Configuration and start-up | `PORT` read once, trimmed, digits only in 0–65535; exact messages for invalid, in-use and other bind failures, each exiting with code 1 | `src/server.js:307-357` |
| Programmatic surface | Exports `{ createServer, greet }`; requiring the module never listens, and `createServer({ greet })` substitutes the policy to force the error paths | `src/server.js:248-249`, `src/server.js:361-365` |

**Major system components.**

| Component | Location | Responsibility | Notes |
| --- | --- | --- | --- |
| Request handler | `handleRequest`, `src/server.js:252-299` | Drains the request body, splits the target, applies the 404 → 405 → 400 → 200 precedence, writes the reply | Synchronous `try/catch` covers routing, greeting and writes so a throw can still become a 500 |
| Greeting policy | `greet`, `src/server.js:109-124` | Pure decision function: input name to `{ statusCode, body }` | No I/O and no shared state, which is what makes it directly unit-testable |
| Response formatting | `textHeaders`, `send`, `rawResponse`, `src/server.js:126-193` | One place for the common headers, byte-accurate `Content-Length`, and raw HTTP/1.1 framing for sockets Node no longer owns | `Content-Length` uses `Buffer.byteLength(body, 'utf8')`, not character count |
| CONNECT listener | `rejectConnect`, `src/server.js:196-232` | Answers `CONNECT` on the raw socket, owns the socket's lifetime, half-closes instead of resetting | Fixed 5-second lifetime timer, unref'd and cleared on `close` |
| Diagnostics | `describeError`, `logSafely`, `src/server.js:152-183` | Reduces any thrown value to a fixed label plus allow-listed code, and writes one stderr line inside its own `try/catch` | Frozen `ERROR_LABELS` and a 14-entry `KNOWN_ERROR_CODES` allowlist |
| Server factory | `createServer`, `src/server.js:248-304` | Returns a fresh, not-yet-listening `http.Server` with both listeners attached | The only injection seam: `options.greet` when it is a function |
| Start-up lifecycle | `parsePort`, `start`, `src/server.js:307-357` | Validates `PORT`, creates the server, attaches the `error` listener, listens on all interfaces, prints the bound port | Failures set `process.exitCode = 1` rather than calling `process.exit` |
| Test suite | `test/server.test.js` | 20 top-level tests T1–T20 covering every contract row, both sides of the length boundary, CONNECT, parser boundary, error paths and the real start-up lifecycle | Loopback-only on OS-assigned ports, 10-second per-test timeouts, literal expectations |

```mermaid
flowchart TD
    Client["HTTP client: curl, browser, node:test"]
    Scripts["npm scripts: start / test"]

    subgraph ServiceProcess["hello-service process"]
        StartFn["start: parse PORT, listen, print bound port"]
        Factory["createServer: fresh http.Server"]
        ReqHandler["handleRequest: route, method, greet, respond"]
        ConnHandler["rejectConnect: raw 405 or 404"]
        PolicyFn["greet: pure greeting policy"]
        Format["textHeaders / send / rawResponse"]
        Diag["describeError / logSafely: literal-only stderr"]
    end

    Scripts --> StartFn
    StartFn --> Factory
    Client --> Factory
    Factory --> ReqHandler
    Factory --> ConnHandler
    ReqHandler --> PolicyFn
    ReqHandler --> Format
    ConnHandler --> Format
    ReqHandler --> Diag
    ConnHandler --> Diag
    Format --> Client
```

**Core technical approach.**

- **Standard library only.** The single import is `require('node:http')` (`src/server.js:32`); the tests add `node:test`, `node:assert`, `node:net`, `node:path` and `node:child_process` (`test/server.test.js:22-27`). No framework, middleware, templating, validation or database library is involved.
- **Policy separated from I/O.** `greet` is pure and returns a decision object; `send` performs every write. That split is what allows the full contract to be asserted in-process and the error boundary to be exercised through `createServer({ greet })` instead of module patching.
- **Statelessness by construction.** Module scope holds only constants, frozen lookup tables and function declarations (`src/server.js:28-29`); no request data — including the greeted name — is stored, written to disk or logged.
- **An explicit, ordered contract.** Precedence when several checks fail is path, then method, then name — 404, 405, 400, 200 — and the same order is applied to `CONNECT` through its own listener (`src/server.js:20-22`, `src/server.js:262`).

```mermaid
flowchart TD
    Start["Request reaches handleRequest"] --> Drain["req.resume: drain and discard any body"]
    Drain --> Split["splitTarget: split req.url at the first ?"]
    Split --> PathQ{"path equals / ?"}
    PathQ -- "no" --> R404["404 Not found."]
    PathQ -- "yes" --> MethodQ{"method equals GET ?"}
    MethodQ -- "no" --> R405["405 Method not allowed. + Allow: GET"]
    MethodQ -- "yes" --> NameQ{"trimmed name blank or absent ?"}
    NameQ -- "yes" --> R200D["200 Hello, world!"]
    NameQ -- "no" --> LenQ{"more than 50 code points ?"}
    LenQ -- "yes" --> R400["400 Name must be 50 characters or fewer."]
    LenQ -- "no" --> R200N["200 Hello, name!"]
```

- **Framing decisions made explicitly.** The request target is split on the first `?` by hand rather than with `new URL`, because `new URL` throws on `//` and would read `//about` as `/` (`src/server.js:143-150`); query decoding uses `URLSearchParams`, whose WHATWG leniency never throws on a malformed escape (`src/server.js:278-281`).
- **Header guarantees in one function.** Every generated response — including the raw `CONNECT` replies — carries `Content-Type: text/plain; charset=utf-8`, `X-Content-Type-Options: nosniff` and a byte-exact `Content-Length`, and no body ends with a newline (`src/server.js:126-135`, `README.md:266-275`).
- **Error containment without data leakage.** A single synchronous `try/catch` converts a throw into a 500 only while a replacement response is still writable, and destroys the connection otherwise; recovery failures are themselves caught and logged (`src/server.js:285-298`, `src/server.js:220-231`).
- **Testability as a design constraint.** `require.main === module` keeps requiring the module side-effect free (`src/server.js:359-363`), and the start-up path is exercised as a real child process so exit codes and exact messages are asserted end to end (`test/server.test.js:1378-1425`).
- **No build, no transpile.** `node --check` per file is the only static check the project prescribes (`blitzy/documentation/Project Guide.md` §9).

### 1.2.3 Success Criteria

**Measurable objectives.** Every figure below is either measured in this checkout or quoted from the project guide's evidence tables; the repository defines no performance SLA.

| Objective | Measure | Target | Current status |
| --- | --- | --- | --- |
| Full contract coverage | Documented request-to-response rows with at least one passing test | Every row of the twelve-row matrix | Met: T1–T20 assert bodies, statuses and headers (`README.md:277-289`) |
| Green automated suite | `npm test` summary | 20 tests, 20 pass, 0 fail, exit 0 | Met: 20/20 in 881 ms on Node v22.23.5 here; also 20/20 on Node 20.20.2 and 22.23.3 per the guide §3 |
| Reproducible, offline install | `npm ci --offline` plus unchanged lockfile | Downloads nothing, writes no `node_modules`, lockfile byte-identical | Met: dependency maps empty, lockfile holds only the root entry (guide §3 package gate) |
| Statement coverage | `--experimental-test-coverage` over `src/server.js` | No formal target is defined | 97.26% lines, 92.86% branches, 82.35% functions (reproduced here) |
| Open defects | Defect count | 0 | Met: the guide records no open defect (§1.4) |
| Documented walkthrough | Success criteria 1–7 executed on macOS, Linux and Windows | All pass on all three | Partial: all pass on macOS; Linux and Windows not run (guide §5.1, 90%) |
| Cross-platform parity | Identical behaviour on all three operating systems | Verified on each host | Partial: 60%, macOS arm64 only (guide §5.2 row 7) |
| Stability under load | Sustained requests with unique names | Zero errors, file descriptors returning to baseline | Met: 1.63 million requests with zero errors (guide §4) |
| Body draining without buffering | Uploads from 128 MiB to 4 GiB | Memory plateaus instead of growing with body size | Met: plateau near 136 MiB, bounded by Node's 300 s `requestTimeout` (guide §4, §6 risk 6) |
| CONNECT containment | Lifetime of rejected sockets | Closes within the 5-second cap | Met by manual probe at about 5.0 s; no automated timing assertion exists (guide §6 risk 5) |

**Critical success factors.**

- The zero-dependency posture holds: both dependency maps stay empty and the lockfile keeps resolving nothing.
- The five response bodies stay literal and exact; the tests write expectations out independently so any drift fails the suite (`test/server.test.js:17-19`).
- Precedence remains 404 → 405 → 400 → 200, since consumers distinguish `404 Not found.` from `405 Method not allowed.` by status alone.
- Statelessness and log hygiene are preserved — no request data in state, on disk or in diagnostics.
- The runtime baseline is moved to a maintained LTS, because Node 20 no longer receives security fixes while `engines` still admits it (`README.md:12-14`).
- Windows and Linux parity is proven before the service is described as portable (`blitzy/documentation/Project Guide.md` §2.2 High tasks, 4.5 hours).

**Key performance indicators.**

| KPI | Definition | Target | Current value |
| --- | --- | --- | --- |
| Test pass rate | Passing ÷ total tests from `npm test` | 100% | 100% (20 of 20, exit 0) |
| Suite wall-clock duration | Elapsed time of `npm test` | Under one second (project expectation) | 881 ms measured; about 0.97 s on macOS arm64 per guide §3 |
| Runtime dependency count | Entries in `dependencies` and `devDependencies` | 0 | 0 (`package.json:10-11`) |
| Line coverage of `src/server.js` | In-process `--experimental-test-coverage` | No formal target | 97.26% |
| Cross-platform verification coverage | Operating systems verified ÷ 3 | 3 of 3 | 1 of 3 (macOS arm64) |
| Defect count | Open defects | 0 | 0 |
| Startup and failure message fidelity | Start-up and error lines matching the documented text | Exact match | Exact on macOS; T14–T16 assert the message and exit code for `PORT` overrides, port-in-use and invalid `PORT` |


## 1.3 Scope

The scope below is stated at the granularity of what the checked-in code actually does. Where a capability is absent, that absence is asserted from a text search of every tracked file, not inferred from the README.

### 1.3.1 In-Scope

**Core features and functionalities.** These are the must-have capabilities, each delivered and asserted.

| Requirement class | Delivered capability | Verified by |
| --- | --- | --- |
| Greeting contract | `GET /` → `200 Hello, world!`; `GET /?name=Ada` → `200 Hello, Ada!`; blank or absent name → default greeting; a trimmed name over 50 code points → `400 Name must be 50 characters or fewer.` | T1–T7, T10–T12; `src/server.js:109-124` |
| Routing and method policy | Exact `/` match only; every other path → `404 Not found.` for all recognised methods; every recognised non-GET method on `/` → `405 Method not allowed.` with `Allow: GET`; `HEAD` returns status and headers with the selected body's `Content-Length` and no body | T8, T9; `src/server.js:260-275` |
| CONNECT containment | Raw `405` on `/` and `404` elsewhere with `Connection: close`, no tunnel ever opened, socket destroyed at 5 seconds from hand-off | T17; `src/server.js:196-232` |
| Error boundary | `500 Something went wrong.` while a replacement response can still be written; connection destroyed otherwise; the listener keeps serving in both cases | T13, T19, T20; `src/server.js:285-298` |
| Privacy-safe diagnostics | One stderr line per fault, built from a stage label, a fixed error-class label and an allow-listed Node error code only | T13, T20; `src/server.js:152-183` |
| Configuration and lifecycle | `PORT` read once (unset/blank → 3000, `0` → OS-chosen, trimmed digits 0–65535); exact start-up, invalid-`PORT`, port-in-use and bind-failure messages; exit code 1 without listening on failure | T14–T16; `src/server.js:307-357` |
| Programmatic surface | `module.exports = { createServer, greet }`; requiring the module never listens; `createServer({ greet })` substitutes the policy | Guide §10.F; `src/server.js:248-249`, `src/server.js:361-365` |
| Automated suite | Exactly 20 top-level `node:test` tests, loopback-only, OS-assigned ports, self-exiting in about one second | `npm test`; `test/server.test.js` |
| Operator documentation | `README.md` in nine sections: requirements, install, run, port selection per shell, test, examples, behaviour matrix, troubleshooting | `README.md` |

**Primary user workflows.** Five workflows account for every documented usage; nothing else is exposed.

| Workflow | Steps | Where it is documented |
| --- | --- | --- |
| Install and start | `npm install` (downloads nothing), `npm start` → prints `Listening on http://localhost:3000` | `README.md:22-49` |
| Consume the endpoint | Request `/` or `/?name=Ada` from a browser or `curl`; add `-i` to inspect the status line and headers | `README.md:151-264` |
| Verify a change | `npm test` → `tests 20`, `pass 20`, `fail 0`, exit 0; optionally add `--experimental-test-coverage` | `README.md:115-149`, guide §9 |
| Reconfigure the port | Set `PORT` in the shell before starting (`PORT=4000 npm start`, `set "PORT=4000" && npm start`, `$env:PORT = "4000"; npm start`) | `README.md:51-113` |
| Embed or override | `require('./src/server.js')` returns `{ createServer, greet }`; pass `{ greet }` to force the error paths | Guide §10.F, §5.2 row 3 |

**Essential integrations.** The system has no external dependency, so its integrations are protocol and toolchain surfaces.

| Integration surface | Contract | Evidence |
| --- | --- | --- |
| Inbound HTTP/1.1 | One route `/` on `PORT`, plain HTTP, all interfaces; keep-alive supported with Node's default 5-second keep-alive timeout | `src/server.js:351-356`, `README.md:271-275` |
| npm scripts | `start` and `test` are the only entry points; neither requires a build step | `package.json:9` |
| Node standard library | `node:http` at runtime; `node:test`, `node:assert`, `node:net`, `node:path`, `node:child_process` in tests | `src/server.js:32`, `test/server.test.js:22-27` |
| Outbound calls | None. No HTTP client, database driver, queue, cache or external API is referenced anywhere | Search of all tracked files |

**Key technical requirements.**

| Requirement | Statement | Evidence |
| --- | --- | --- |
| Runtime baseline | Node.js 20 or later with its bundled npm; CommonJS modules under `'use strict'` | `package.json:6-8`, `src/server.js:1` |
| Dependency posture | Zero runtime and zero development dependencies; the lockfile resolves only the root package | `package.json:10-11`, `package-lock.json` |
| Response contract | Every generated response is `text/plain; charset=utf-8` with `X-Content-Type-Options: nosniff` and a byte-accurate `Content-Length`; no body ends with a newline | `src/server.js:126-135`, `README.md:266-275` |
| Statelessness and privacy | No request data stored, written to disk or logged; module scope holds only constants, frozen tables and functions | `src/server.js:28-29` |
| Test isolation | Tests bind only `127.0.0.1` on OS-assigned ports, need no network or DNS, and never depend on port 3000 being free | `README.md:121-126`, `test/server.test.js:10-11` |
| Portability | Shell-neutral scripts, `path.join` for paths, `process.execPath` for child processes; documented cmd and PowerShell forms | Guide §5.2 row 7 |

**Implementation boundaries.**

- **System boundary.** Inside: `src/server.js` (all behaviour), `test/server.test.js` (verification), `package.json` and `package-lock.json` (identity and scripts), `README.md` (operator documentation). Outside: the Node runtime, npm, the operating system's socket stack, and any HTTP client such as `curl` or a browser.
- **Process boundary.** One process per server instance; `createServer()` returns an independent, not-yet-listening `http.Server` and shares no mutable state with any other instance (`src/server.js:234-246`).
- **Trust boundary.** None is implemented inside the service. Every request is served identically regardless of origin, so the boundary must be supplied by the host network or a fronting proxy (guide §6 risk 3).
- **Persistence boundary.** There is no data store, no file write and no cache; `fs` is never imported (verified by search). Nothing survives a restart.
- **User groups covered.** Developers running the service locally or embedding `createServer`; QA engineers and reviewers verifying the contract; operators who start the process and read its start-up or failure messages. All are single-user, single-host roles; there is no end-user account model.
- **Geographic and market coverage.** None. There is no localization, region logic, timezone handling or per-market variation; response text is fixed English, with UTF-8 names echoed byte-for-byte from the request.
- **Data domains included.** Only two: the transient `name` query parameter, held in memory for the life of one request and never retained; and the five fixed response bodies in the frozen `MESSAGES` table (`src/server.js:46-52`). Configuration is limited to the single `PORT` value, read once at start-up.

### 1.3.2 Out-of-Scope

**Explicitly excluded capabilities.** Each row is an absent implementation, confirmed by searching `src/` for the relevant vocabulary and module names.

| Excluded capability | Status in the codebase | Consequence |
| --- | --- | --- |
| Authentication and authorization | No credential, token, session or `Authorization` handling anywhere in `src/` | Any client that can reach the port is served; access control must come from the network or a proxy |
| TLS/HTTPS | `http.createServer` only; no certificate or key material, no `https` import | Traffic is plaintext; TLS must be terminated upstream |
| Persistence, database, cache | No storage driver, no `fs` usage, no schema or migration artifact | Nothing is recorded; no audit trail or history exists |
| Session or per-client state | Module scope holds only constants and frozen tables (`src/server.js:28-29`) | The service cannot distinguish callers across requests |
| Request-body processing | `req.resume()` drains and discards the body without buffering (`src/server.js:258`) | Uploads have no meaning, and no body size limit is enforced — only Node's 300 s `requestTimeout` bounds them (guide §6 risk 6) |
| Additional routes, JSON or HTML output | The only route comparison is `path === '/'` (`src/server.js:212`, `src/server.js:263`) | Any other path returns `404`; responses are always plain text |
| Static assets and templating | No template engine, no file serving | The service cannot host pages or assets |
| CORS and preflight | No `Access-Control-*` header is emitted; `OPTIONS /` returns `405` | Browser cross-origin callers are not supported |
| Responses for unsupported requests | Node's native `400` for unrecognised method tokens, and `417` for an unsupported `Expect` header, sit outside the service's header contract | Clients see bare `Connection: close` responses for those cases (guide §5.2 row 6, §6 risk 8) |
| Metrics, tracing, structured logs | One stdout line at start-up; at most one literal-only stderr line per fault | No counters, latency data or request identifiers exist to observe |
| Health and readiness endpoints | No route other than `/`; a probe to `/healthz` would receive `404 Not found.` | Liveness checks must accept `GET /` or tolerate a `404` |
| Graceful shutdown and signal handling | No `process.on` handler for `SIGTERM` or `SIGINT` (verified by search) | Stopping the server relies on the default signal behaviour or Ctrl+C |
| Compression, HTTP/2, WebSocket | No `zlib`, `http2` or upgrade handling in `src/` | Only plain HTTP/1.1 is served |
| CONNECT tunnelling | Deliberately refused with a raw `405` or `404` and no tunnel | The service cannot act as a proxy |
| Build, lint, type-check, CI, containers | No Dockerfile, `.github`, YAML, `tsconfig`, bundler or `.env` file exists in the tree | Verification is `node --check` plus `npm test`; nothing runs on commit |
| Publishing and release automation | `"private": true` | The package cannot be published; consumption is by checkout or by copying the module |

**Future phase considerations.** The repository defines no feature roadmap. All work the project guide lists as remaining is verification and decision-making, totalling 9 hours (`blitzy/documentation/Project Guide.md` §2.2): Windows 10/11 verification in cmd and PowerShell (3.0 h, High), Linux verification including the network-isolated criterion (1.5 h, High), review and sign-off of the documented divergences and merge (2.0 h, Medium), a runtime-baseline decision for the Node 20 end of life (1.0 h, Medium), and a decision on automated coverage for the 5-second CONNECT lifetime cap (1.5 h, Low). None of these adds a capability; each closes a verification gap or records an accepted departure from the original requirement text.

**Integration points not covered.** By design, the service does not integrate with: a reverse proxy or TLS terminator; an identity provider or API-key service; an observability backend (log aggregation, metrics, tracing); an API gateway, service mesh or rate limiter; a CI/CD pipeline or artefact registry; or any downstream system requiring a callback. The project guide names the first, the rate limiter and the body-size cap as the reasonable fronting layer if the service is exposed beyond a trusted network (§6 risks 3 and 6).

**Unsupported use cases.**

| Use case | Why it is unsupported | Evidence |
| --- | --- | --- |
| Internet-facing or multi-tenant deployment | No authentication, no TLS, no rate limiting, and the listener binds every interface | `src/server.js:351-356`, guide §6 risk 3 |
| Acting as a general-purpose API for many consumers | One route with one response shape; every other path is `404` | `src/server.js:260-267` |
| Clients expecting JSON, HTML, CORS headers or compressed bodies | Every generated response is uncompressed plain text; no CORS header exists | `src/server.js:126-135` |
| Clients using unrecognised method tokens or unsupported `Expect` headers | Node's parser answers before the service's handlers run, without the service's headers | `README.md:287`, `README.md:320-322` |
| Proxy clients issuing `CONNECT` | Requests are refused rather than tunnelled | `src/server.js:196-232` |
| Audit, retention or reporting obligations | No storage and no request logging | `src/server.js:28-29` |
| Localized or region-specific greetings | Fixed English bodies, no locale input | `src/server.js:46-52` |
| Long-lived or bidirectional connections | No WebSocket, upgrade or streaming-response support | Search of `src/` for `WebSocket` and `http2` |


## 1.4 References

- `package.json` - established the package identity (`hello-service` 1.0.0, `private: true`), the Node `>=20` baseline, CommonJS modules, the `start`/`test` scripts, and the empty `dependencies`/`devDependencies` maps.
- `package-lock.json` - established that the lockfile (`lockfileVersion` 3) resolves only the root package, so no third-party code is installed.
- `src/` - the entire service implementation; contains exactly one file.
- `src/server.js` - established the full HTTP contract, the 404 → 405 → 400 → 200 precedence, `greet`'s trimming and 50-code-point limit, the shared `textHeaders`/`send`/`rawResponse` formatting, the `rejectConnect` listener with its 5-second lifetime cap, the literal-only diagnostics in `describeError`/`logSafely`, `createServer({ greet })`, `parsePort`/`start`, the `require.main` guard and the `{ createServer, greet }` exports.
- `test/` - the verification branch; holds the suite plus two non-test placeholder files.
- `test/server.test.js` - established the 20 top-level tests T1–T20, the loopback-only/OS-assigned-port design, the literal expectation policy, and the design principles quoted in section 1.2.3.
- `test/main.py` - established that the folder also contains an IDE-generated Python sample that defines no tests and is unrelated to the service.
- `test/README.md` - established that the placeholder holds only the seven-byte heading `# sub_1`.
- `README.md` - established the documented requirements, install/run/test commands, per-shell `PORT` forms, the twelve-row request-to-response matrix, the name, path and method rules, the troubleshooting messages, and the "no dependencies beyond Node.js" positioning.
- `blitzy/` - the documentation-only branch; contains no code, build or configuration files.
- `blitzy/documentation/Project Guide.md` - established completion status (88.8%, 71 of 80 hours), the recorded test evidence (20/20 on Node 20.20.2 and 22.23.3), coverage figures, the compliance matrix, the seven AAP divergences, the eight-risk register, the remaining-work breakdown used in section 1.3.2, and the developer guidance on the injection seam.
- `submod.py` - established the pre-existing, unrelated Python demo retained at the repository root.
- `SubMod121426` - established the one-byte tracked placeholder (`1`) at the repository root that is unrelated to the service.
- Repository git history (commits `0ccc3f3` through `fd249c3`) - established that the service was built greenfield into a checkout that began as an unrelated Python scaffold, so no predecessor system or migration path exists.
- No web sources were consulted; every statement in this section rests on the repository files listed above and on live execution of `npm test`, `node --test --experimental-test-coverage`, and `PORT=0 node src/server.js` in this checkout.


# 2. Product Requirements

## 2.1 Feature Catalog

Every feature below is one capability the checked-in code actually delivers and the test suite actually asserts. The catalog is derived from `src/server.js`, the 20 tests in `test/server.test.js`, the eight documented sections of `README.md`, and the compliance matrix in `blitzy/documentation/Project Guide.md:145-158`; no capability is listed that the repository does not implement. Because the service is a single HTTP endpoint, the feature boundaries follow the code's own seams: a pure greeting policy (`greet`), a routing and method gate (`handleRequest`), one response formatter (`textHeaders`/`send`/`rawResponse`), a CONNECT listener (`rejectConnect`), a diagnostics pair (`describeError`/`logSafely`), and the start-up lifecycle (`parsePort`/`start`).

### 2.1.1 Catalog Summary

| Feature ID | Feature Name | Category | Priority |
| --- | --- | --- | --- |
| F-001 | Greeting Resolution | Core Greeting | Critical |
| F-002 | Name Validation and Unicode Handling | Core Greeting | Critical |
| F-003 | Exact-Path Routing | Request Routing | Critical |
| F-004 | HTTP Method Policy and HEAD Semantics | Request Routing | Critical |
| F-005 | Response Framing and Header Contract | Response Contract | Critical |
| F-006 | CONNECT Rejection and Socket Containment | Protocol Boundary | High |
| F-007 | Error Boundary, Connection Recovery and Privacy-Safe Diagnostics | Resilience | High |
| F-008 | Port Configuration and Start-up Lifecycle | Operations | High |
| F-009 | Programmatic Embedding and Policy Injection | Extensibility | Medium |
| F-010 | Stateless Request Handling and Body Draining | Runtime Behaviour | High |
| F-011 | Automated Contract Test Suite | Verification | High |
| F-012 | Operator Documentation | Documentation | Medium |
| F-013 | Zero-Dependency Packaging and Reproducible Install | Packaging | Critical |
| F-014 | Cross-Platform Portability Parity | Portability | High |

| Feature ID | Status | Primary Evidence | Verified By |
| --- | --- | --- | --- |
| F-001 | Completed | `src/server.js:109-124`, `:277-284` | T1, T2, T11 |
| F-002 | Completed | `src/server.js:109-124` | T3, T4, T5, T6, T7, T10, T12 |
| F-003 | Completed | `src/server.js:144-150`, `:260-267` | T8 |
| F-004 | Completed | `src/server.js:269-275`, `:137-141` | T8, T9, T18 |
| F-005 | Completed | `src/server.js:126-141`, `:186-193` | T1, T3, T7, T12, T17 |
| F-006 | Completed | `src/server.js:196-232`, `:302` | T17 |
| F-007 | Completed | `src/server.js:152-183`, `:285-298` | T13, T17, T19, T20 |
| F-008 | Completed | `src/server.js:307-357` | T14, T15, T16 |
| F-009 | Completed | `src/server.js:248-249`, `:361-365` | T13, T17, T19, T20 (injection); suite import at `test/server.test.js:28` |
| F-010 | Completed | `src/server.js:28-29`, `:258` | T2, T9; load run in guide §4 |
| F-011 | Completed | `test/server.test.js` (1,814 lines, T1-T20) | `npm test`: 20 tests, 20 pass, 0 fail, exit 0 |
| F-012 | Completed | `README.md` (362 lines, eight sections) | Guide §5.1 README row; commands executed in this checkout |
| F-013 | Completed | `package.json:10-11`, `package-lock.json:6-15` | Guide §3 package gate; `npm test` runs with no install |
| F-014 | In Development | `package.json:9`, `test/server.test.js:32`, `README.md:56-113` | macOS arm64 only; guide §5.2 row 7 records ~60% |

Status vocabulary follows the requirement baseline: `Completed` where the capability is implemented and asserted by at least one passing test, `In Development` where work the repository itself schedules remains open. F-014 is the only feature carrying the latter status — the guide's remaining-work table lists Windows and Linux verification as 4.5 of the 9 outstanding hours (`blitzy/documentation/Project Guide.md:82-83`).

### 2.1.2 Feature Descriptions

#### 2.1.2.1 F-001 — Greeting Resolution

- **Category:** Core Greeting · **Priority:** Critical · **Status:** Completed
- **Overview:** The product's reason to exist. `GET /` returns `200` with the body `Hello, world!`; `GET /?name=Ada` returns `200` with `Hello, Ada!`. Name resolution is the pure function `greet(rawName)`, which maps a decoded query value to `{ statusCode, body }` and performs no I/O (`src/server.js:109-124`).
- **Business value:** The repository's only customer-visible output is this response. Its value comes from being completely specified: five fixed bodies in a frozen `MESSAGES` table (`src/server.js:46-52`), one precedence order, and no response the documentation does not predict.
- **User benefits:** A caller gets a greeting with no setup, no credential and no payload, and can predict the exact status, headers and bytes before sending the request. Only the first `name` parameter is read, and the key is case-sensitive, so a stray parameter cannot change the answer (`src/server.js:281`, T11).
- **Technical context:** `handleRequest` decodes the query with `new URLSearchParams(query).get('name')` — WHATWG-lenient, so it never throws on a malformed escape — and passes the result to the resolved greeting function (`src/server.js:278-284`). `greet` is exported directly, so the policy is unit-testable without a socket (`test/server.test.js:25` asserts `greet('Ada')`).
- **Dependencies:** Prerequisite features: none. System dependencies: Node.js `>=20` (`package.json:8`), `String.prototype.trim`, `URLSearchParams`. External dependencies: none. Integration requirements: the routing and method gates (F-003, F-004) must pass before `greet` is reached; the result is rendered only through F-005's formatter; the request path is wrapped by F-007's error boundary.

#### 2.1.2.2 F-002 — Name Validation and Unicode Handling

- **Category:** Core Greeting · **Priority:** Critical · **Status:** Completed
- **Overview:** Defines what a name is. Surrounding Unicode whitespace is trimmed and interior whitespace kept; an absent or blank name falls back to the default greeting; the trimmed name may be at most 50 Unicode code points, with exactly 50 accepted; nothing is normalised, escaped or rejected (`src/server.js:109-124`).
- **Business value:** Turns an unbounded, attacker-influenced string into a bounded, predictable one using only the standard library — no validation dependency, no schema, no configuration. The rule is stated once in code and repeated independently in the tests.
- **User benefits:** `?name=%20Ada%20` greets `Ada`; `?name=%3Cb%3EAda%3C%2Fb%3E` is echoed literally as `Hello, <b>Ada</b>!`; a 51-code-point name gets a clear `400` rather than a silent truncation; an emoji counts as one character on every Node build because counting uses `Array.from(name).length`, not `name.length` (`src/server.js:116-121`).
- **Technical context:** Whitespace removal uses `String.prototype.trim()`, which also strips NBSP, the BOM and the Unicode line and paragraph separators; U+200B is not whitespace to `trim()` and therefore survives (T3 asserts both directions). No `normalize()` call exists, so a combining accent counts as two code points and is echoed exactly as sent (T7). Decoding is delegated to `URLSearchParams`, so `%ZZ` stays literal and `%FF` becomes U+FFFD (T12).
- **User benefits tie to data validation only — no name is ever persisted (F-010).**
- **Dependencies:** Prerequisite features: F-001. System dependencies: `String.prototype.trim`, `Array.from`, WHATWG `URLSearchParams`. External dependencies: none. Integration requirements: consumes the decoded value produced in F-001's call site; its `400` output is framed by F-005 and carries `Content-Length: 36`.

#### 2.1.2.3 F-003 — Exact-Path Routing

- **Category:** Request Routing · **Priority:** Critical · **Status:** Completed
- **Overview:** Exactly one path is served. Anything else returns `404` with `Not found.`, for every method the parser recognises, including `HEAD` and `CONNECT` (`src/server.js:260-267`, `:210-214`).
- **Business value:** A single-route contract cannot be widened by accident: there is no router table to extend, no prefix matching, and no fallback handler. Path checking runs first, so `POST /about` is a `404`, not a `405` — the documented precedence `404 → 405 → 400 → 200` (`src/server.js:20`, `:262`).
- **User benefits:** Operators and clients know that an unexpected path always means "not this service". `404` precedence over `405` makes the failure unambiguous for typo'd URLs.
- **Technical context:** `splitTarget` splits `req.url` at the first `?` by hand rather than calling `new URL`, because `new URL` throws on `//` and would read `//about` as `/` (`src/server.js:143-150`). T8 exercises `/about`, `/about/`, `//`, `/index.html`, `/%2F` and `POST /about`, each asserted to return `Content-Length: 10`.
- **Dependencies:** Prerequisite features: none. System dependencies: Node's HTTP parser populating `req.url`. External dependencies: none. Integration requirements: determines whether F-004 is evaluated at all; its `404` body is framed by F-005; the same path rule is applied inside F-006 for `CONNECT`.

#### 2.1.2.4 F-004 — HTTP Method Policy and HEAD Semantics

- **Category:** Request Routing · **Priority:** Critical · **Status:** Completed
- **Overview:** On `/`, every method Node's parser recognises other than `GET` returns `405 Method not allowed.` with `Allow: GET`, including `HEAD`, `OPTIONS` and WebDAV verbs — 35 method tokens in the running Node build. `HEAD` returns the status and headers of the body the route selects, with that body's `Content-Length` (19 or 10) and no body (`src/server.js:137-141`, `:269-275`).
- **Business value:** Makes the service read-only by construction: there is no write path, no upload path and no idempotency question to reason about. `Allow: GET` is an explicit, machine-readable statement of that policy.
- **User benefits:** A client using the wrong verb learns the right one from the header. Health probes and `curl -I` work: `HEAD /` returns `405` with `Content-Length: 19`, and `HEAD /about` returns `404` with `Content-Length: 10`, the size of the body that would have been sent.
- **Technical context:** The `405` is written immediately, before any request body is read: `req.resume()` drains the body chunk by chunk (`src/server.js:256-258`), and T9 sends a partial `POST` body, receives the `405` with `Connection: keep-alive`, then reuses the same connection for a correct `GET`. Method tokens the parser does not recognise (`FOO`, lower-case `get`) never reach this code; Node answers them natively with `400` and only `Connection: close` (T18).
- **Dependencies:** Prerequisite features: F-003. System dependencies: Node's `http` parser and its 35-entry `http.METHODS` list. External dependencies: none. Integration requirements: shares the path rule with F-006, which applies the same `405`/`404` decision to `CONNECT`; the `Allow` header is passed through F-005's `extraHeaders` parameter.

#### 2.1.2.5 F-005 — Response Framing and Header Contract

- **Category:** Response Contract · **Priority:** Critical · **Status:** Completed
- **Overview:** One code path builds every generated response. `textHeaders` emits `Content-Type: text/plain; charset=utf-8`, a byte-accurate `Content-Length` computed with `Buffer.byteLength(body, 'utf8')`, and `X-Content-Type-Options: nosniff`; `send` writes head and body together; `rawResponse` frames the same headers as raw HTTP/1.1 text with `Connection: close` for sockets Node's response machinery no longer owns (`src/server.js:126-141`, `:186-193`).
- **Business value:** Header correctness is the part of an HTTP contract most easily broken by refactoring. Funnelling all writes through one function makes the guarantee auditable at three call sites instead of scattered across handlers.
- **User benefits:** Clients get a length they can trust — `Hello, Zoë!` is 11 characters but 12 bytes, and the header says 12 (T12) — plus `nosniff`, so a browser never renders an echoed name as markup. No body ends with a newline, so `curl` output is exactly the documented text (T1).
- **Technical context:** `Content-Length` is derived from the body rather than hard-coded, which is what makes the `HEAD` semantics of F-004 automatic: Node keeps the declared length of the selected body and sends none of it (`src/server.js:137`). `rawResponse` reuses `textHeaders` and derives the reason phrase from `http.STATUS_CODES` (`src/server.js:187-188`).
- **Dependencies:** Prerequisite features: none. System dependencies: `Buffer.byteLength`, `http.STATUS_CODES`. External dependencies: none. Integration requirements: consumed by F-001, F-003, F-004, F-006 and F-007; the only writes that bypass it are Node's own parser-error responses (`400`, `431`), which are outside the guarantee by design (`README.md:273-275`).

#### 2.1.2.6 F-006 — CONNECT Rejection and Socket Containment

- **Category:** Protocol Boundary · **Priority:** High · **Status:** Completed
- **Overview:** `CONNECT` never reaches the request listener and never opens a tunnel. `rejectConnect` writes a raw `405` (on `/`, with `Allow: GET`) or a raw `404` (elsewhere) directly to the socket with `Connection: close`, then half-closes; a fixed 5-second timer armed at hand-off destroys the socket if it still lives (`src/server.js:196-232`, `:302`).
- **Business value:** Removes the proxy role from the product's threat surface. A service that cannot tunnel cannot be used as an open relay, and the failure is an ordinary HTTP status the caller can read.
- **User benefits:** A misconfigured proxy client gets a clear `405`/`404` instead of a hanging socket. Clients that keep sending after the response are not reset, because the listener half-closes with `socket.end()` rather than destroying with unread input (`src/server.js:217-219`).
- **Technical context:** A fixed lifetime timer is used instead of `socket.setTimeout`, whose idle timer restarts on every byte, so a client trickling input could otherwise hold the socket open indefinitely; the timer is `unref()`'d so it never keeps the process alive, and cleared on `close` (`src/server.js:200-206`). Answering failures produce a raw `500` only while nothing has been committed, otherwise the socket is destroyed (`src/server.js:220-231`).
- **Dependencies:** Prerequisite features: F-003 (path rule), F-005 (`rawResponse`, `textHeaders`), F-007 (diagnostics on the failure path). System dependencies: the `connect` event on `http.Server`, raw `net.Socket` writes. External dependencies: none. Integration requirements: attached in `createServer` alongside the request listener, so both are always present together (`src/server.js:301-303`).

#### 2.1.2.7 F-007 — Error Boundary, Connection Recovery and Privacy-Safe Diagnostics

- **Category:** Resilience · **Priority:** High · **Status:** Completed
- **Overview:** A single synchronous `try/catch` in `handleRequest` converts any throw into `500 Something went wrong.` while a replacement response can still be written, and destroys the connection otherwise; the server keeps listening in both cases (`src/server.js:285-298`). Diagnostics are literal-only: a stage label, a built-in error-class label and an allow-listed Node error code, never a message, stack, `err.name` or request data (`src/server.js:152-183`).
- **Business value:** The service degrades predictably and cannot leak the greeted name through a log line. Fault handling is bounded work: one log write, one recovery attempt, and a connection decision.
- **User benefits:** A caller either receives a `500` with a documented body and `Content-Length: 21`, or observes a closed connection — never a mislabelled partial response. T19 asserts the connection is destroyed (`ECONNRESET`) once headers were already sent, because ending the connection is the only signal that does not lie (`src/server.js:295-297`).
- **Technical context:** `describeError` walks a frozen 8-entry `ERROR_LABELS` table, with `Error` last because the other classes inherit from it, then matches `err.code` strictly against a 14-entry `KNOWN_ERROR_CODES` allowlist, and falls back to fixed strings such as `non-Error value thrown` without ever throwing (`src/server.js:153-176`). `logSafely` guards the `console.error` call so a failing console cannot block recovery (`src/server.js:179-183`); T20 proves both an unreadable thrown value and a throwing console still yield the `500`.
- **Dependencies:** Prerequisite features: F-005 (`send`, `rawResponse`). System dependencies: `console.error`, `AggregateError` and the built-in error classes. External dependencies: none. Integration requirements: wraps F-001, F-003 and F-004 inside `handleRequest`, and F-006 inside `rejectConnect`; the post-listen `error` listener reuses `logSafely` (`src/server.js:346-348`).

#### 2.1.2.8 F-008 — Port Configuration and Start-up Lifecycle

- **Category:** Operations · **Priority:** High · **Status:** Completed
- **Overview:** `PORT` is read once at start-up: unset or blank means 3000, surrounding whitespace is trimmed, only digits are accepted, `0` asks the OS for a free port, and the bound port is reported. Invalid values, a port already in use, and any other bind failure each print one exact message and exit with code 1 without listening (`src/server.js:307-357`).
- **Business value:** Start-up is the whole of the operational configuration surface — one optional variable — and every failure mode has a message an operator can act on.
- **User benefits:** `PORT=4000 npm start` prints `Listening on http://localhost:4000`; `PORT=abc` prints `Invalid PORT "abc": expected a whole number from 0 to 65535.` and exits 1; a second start on a busy port prints `Port 3000 is already in use. Stop the other process or set PORT to a free port.` and exits 1, with nothing on stdout (T14, T15, T16).
- **Technical context:** `parsePort` rejects `70000`, `-1` and `3000.5` because it requires `/^[0-9]+$/` and a maximum of 65535, and it trims so that cmd's `set PORT=4000 && npm start` trailing space is harmless (`src/server.js:307-319`). Failures set `process.exitCode = 1` rather than calling `process.exit`, so pending stderr is never truncated (`src/server.js:321`). The listener is bound without a host argument, so `localhost` answers over IPv4 and IPv6 (`src/server.js:351-354`). An error arriving after listening is logged and the server keeps serving (`src/server.js:346-348`).
- **Dependencies:** Prerequisite features: F-009 (`createServer`). System dependencies: `process.env`, `process.exitCode`, `server.listen`, `server.address()`. External dependencies: the operating system's socket stack and port bindings. Integration requirements: reached only under `require.main === module`, so `npm start` and `node src/server.js` are the only entry points; messages are documented verbatim in F-012.

#### 2.1.2.9 F-009 — Programmatic Embedding and Policy Injection

- **Category:** Extensibility · **Priority:** Medium · **Status:** Completed
- **Overview:** `module.exports = { createServer, greet }`; requiring the module never listens, because start-up is gated behind `if (require.main === module)`. `createServer()` returns a fresh, not-yet-listening `http.Server`, and `createServer({ greet })` substitutes the policy when `options.greet` is a function (`src/server.js:248-249`, `:361-365`).
- **Business value:** The same module is both a runnable service and an embeddable component, without a second entry point or a build step. The injection seam is what makes the error boundary testable through the real `handleRequest` instead of by patching module internals.
- **User benefits:** A caller chooses the port and host; a test can force failures with `createServer({ greet: () => { throw new Error() } })`; each server instance is independent, because module scope holds only constants, frozen tables and functions (`src/server.js:234-246`).
- **Technical context:** The factory resolves `options.greet` once at construction (`src/server.js:249`), so no per-request branch inspects options. The `require.main === module` comparison is used instead of comparing paths, which is unaffected by Windows separators, drive-letter case or symlinks (`src/server.js:359-361`). The test suite relies on both: it imports `{ createServer, greet }` at `test/server.test.js:28`, and T13, T17, T19 and T20 inject a throwing greeting function.
- **Dependencies:** Prerequisite features: none. System dependencies: CommonJS `require.main`, `module.exports`. External dependencies: none. Integration requirements: consumed by F-008 (which builds the production server) and by F-011 (which builds in-process test servers on OS-assigned loopback ports).

#### 2.1.2.10 F-010 — Stateless Request Handling and Body Draining

- **Category:** Runtime Behaviour · **Priority:** High · **Status:** Completed
- **Overview:** The service stores nothing between requests and reads nothing from a request body. `handleRequest` calls `req.resume()` to drain and discard any body chunk by chunk without buffering it (`src/server.js:256-258`), and module scope holds only constants, frozen lookup tables and function declarations (`src/server.js:28-29`).
- **Business value:** Removes the entire data-protection and retention question. With no storage, no session and no request log, there is nothing to migrate, back up, delete on request, or disclose.
- **User benefits:** A caller can send a body of any size and still get its `405` or `404` promptly — the reply does not wait for the upload to finish. T2 proves no memory between requests: after a name is greeted, every later unnamed request on the same server still returns `Hello, world!`.
- **Technical context:** Draining also keeps keep-alive connections in step: T9 sends a partial body, reads the `405`, sends the rest, then reuses the connection for a `GET` that succeeds. There is no body-size limit of the service's own; uploads are bounded only by Node's 300-second `requestTimeout` (`blitzy/documentation/Project Guide.md:197`). No `fs` module is imported anywhere in `src/`.
- **Dependencies:** Prerequisite features: F-004 (the drain exists so a `405` is not stalled by an unread body). System dependencies: `IncomingMessage.resume()`. External dependencies: none. Integration requirements: applies to every request served by F-001, F-003 and F-004; the greeted name is echoed and then forgotten, which is what keeps F-007's diagnostics free of request data.

#### 2.1.2.11 F-011 — Automated Contract Test Suite

- **Category:** Verification · **Priority:** High · **Status:** Completed
- **Overview:** `npm test` runs `node --test test/server.test.js`: 20 top-level tests, T1-T20, over 1,814 lines, covering every behaviour-matrix row, both sides of the 50/51 length boundary, CONNECT, the parser boundary, the `500` and failed-recovery paths, and the real start-up lifecycle.
- **Business value:** The contract is only as good as its gate. The suite makes "no dependency" affordable, because there is no framework's test tooling to install, and it can run in about a second on every change.
- **User benefits:** A reviewer can trust the documented matrix; a developer changing a response string is told immediately, because expectations are written out as literals in the test file rather than imported from the module under test (`test/server.test.js:17-19`).
- **Technical context:** Every server and client binds `127.0.0.1` on an OS-assigned port, so no run depends on DNS, IPv6 ordering or port 3000 being free. Cleanup runs through a per-test registry, `onCleanup`, drained newest-first under a 10-second deadline per step (`test/server.test.js:88-160`), so every socket, server and child process closes inside the test that opened it. Measured in this checkout: 20 tests, 20 pass, 0 fail, exit 0 in 828 ms; in-process coverage of `src/server.js` is 97.26% lines, 92.86% branches and 82.35% functions.
- **Dependencies:** Prerequisite features: F-001 to F-010 (the suite asserts their behaviour). System dependencies: `node:test`, `node:assert`, `node:http`, `node:net`, `node:path`, `node:child_process`. External dependencies: none. Integration requirements: F-009's exports are the import surface; F-008 is exercised as a real child process through `process.execPath`.

#### 2.1.2.12 F-012 — Operator Documentation

- **Category:** Documentation · **Priority:** Medium · **Status:** Completed
- **Overview:** `README.md` (362 lines) documents the prerequisites, install, run, per-shell port selection, the test command and its expected summary, example requests with their exact output, the full behaviour matrix with header guarantees, and every start-up failure message.
- **Business value:** For a contract-complete service, the documentation is part of the deliverable: the response matrix in `README.md:277-289` is the readable form of what the tests assert, so a consumer can integrate without reading the implementation.
- **User benefits:** An operator can start the service, choose a port in bash/zsh, cmd or PowerShell, and diagnose an occupied or invalid port from the message alone. Each documented response was checked against the running service, including that response bodies end without a newline (`README.md:156-163`).
- **Technical context:** The README carries eight `##` sections — Requirements, Install, Run, Choose a port, Test, Example requests, Behaviour and Troubleshooting — with three troubleshooting sub-sections for occupied port, invalid `PORT` and other bind failures, plus a note on the Windows firewall prompt (`README.md:329-362`). It also states the runtime baseline position: Node.js 20 reached end-of-life on 2026-04-30 and a maintained LTS (22 or 24) is recommended (`README.md:12-14`).
- **Dependencies:** Prerequisite features: F-001 to F-010 (the documented behaviour must be the delivered behaviour). System dependencies: none at runtime. External dependencies: `curl` (or `curl.exe`) only for the documented examples. Integration requirements: the messages quoted in the README are the literals printed by F-008 (`src/server.js:326`, `:337-339`, `:341`), so a change to either must change both.

#### 2.1.2.13 F-013 — Zero-Dependency Packaging and Reproducible Install

- **Category:** Packaging · **Priority:** Critical · **Status:** Completed
- **Overview:** `package.json` declares an empty `dependencies` object and an empty `devDependencies` object (`package.json:10-11`), and `package-lock.json` resolves nothing beyond the root package. `npm install` therefore downloads nothing and creates no `node_modules`; the package is `private: true`, CommonJS, `main` `src/server.js`, with `engines.node: ">=20"` and exactly two scripts (`package.json:2-9`).
- **Business value:** There is no supply chain to audit, patch or licence-review, and no install step that can fail differently on two hosts. The lockfile is reproducible offline, which is what makes the contract gate cheap enough to run everywhere.
- **User benefits:** A developer runs `npm install` followed by `npm start` with no network access and no waiting; a reviewer can confirm the posture with three commands (`npm ci --offline`, `git diff --exit-code package-lock.json`, `npm pkg get engines.node type dependencies devDependencies`) and expect no output from the diff.
- **Technical context:** The single runtime import is `require('node:http')` (`src/server.js:32`); the tests add only `node:` built-ins (`test/server.test.js:24-30`). No bundler, transpiler, linter, type checker or container artifact exists in the repository, and `node --check` per file is the only static check the project prescribes (`blitzy/documentation/Project Guide.md:285-290`).
- **Dependencies:** Prerequisite features: none. System dependencies: npm bundled with Node.js `>=20`. External dependencies: none at runtime; `npm ci` and `npm install` are the only npm subcommands used. Integration requirements: `scripts.start` and `scripts.test` are the sole entry points for F-008 and F-011.

#### 2.1.2.14 F-014 — Cross-Platform Portability Parity

- **Category:** Portability · **Priority:** High · **Status:** In Development
- **Overview:** The service is specified to behave identically on macOS, Linux and Windows (`README.md:10`). The design supports that — shell-neutral npm scripts, `path.join` and `process.execPath` in the tests, per-shell `PORT` forms in the README — and it is verified on macOS arm64 only.
- **Business value:** A contract-complete reference service is only portable if the same assertions pass on each host. Parity is what lets a team standardise on it across mixed developer machines.
- **User benefits:** On any documented shell, `PORT=4000 npm start`, `set "PORT=4000" && npm start` and `$env:PORT = "4000"; npm start` are given as working forms, with `curl.exe` guidance for PowerShell (`README.md:56-113`, `:158-160`).
- **Technical context:** Nothing in the code path is platform-specific: no shell invocation, no hard-coded separator, no path string comparison, and the child-process tests spawn `process.execPath` directly (`test/server.test.js:32`, `:545`). The guide records parity at about 60% with 4.5 hours of Windows and Linux verification outstanding, and macOS-specific port-aliasing behaviour as a separate operational risk (`blitzy/documentation/Project Guide.md:82-83`, `:195`).
- **Dependencies:** Prerequisite features: F-001 to F-013. System dependencies: Node.js `>=20` on each host; `curl` or `curl.exe` for the manual criteria. External dependencies: Windows 10/11 and Linux test hosts, which the guide records as unavailable (`blitzy/documentation/Project Guide.md:46-52`). Integration requirements: `npm test` plus the documented criteria must be executed on each host; until then, no feature in this catalog may be called portable.

## 2.2 Functional Requirements

Each requirement carries a stable identifier, `F-<feature>-RQ-<sequence>`, an acceptance criterion that a test or an executable command can decide, a MoSCoW priority and a complexity estimate. Complexity reflects the delivered implementation and the evidence the repository supplies — the hours recorded per component in `blitzy/documentation/Project Guide.md:63-76` — not a forecast. Acceptance is stated as delivered behaviour, so a requirement is met only while the cited test passes.

Priority values are `Must-Have` (the documented contract cannot hold without it), `Should-Have` (required for the service to be operable or verifiable but not part of the response contract) and `Could-Have` (work the repository itself leaves open). No performance SLA is defined anywhere in the repository; performance criteria below therefore state the bounded-work property each requirement must preserve and, where a measurement exists, the measured figure.

### 2.2.1 F-001 Greeting Resolution

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-001-RQ-001 | `GET /` returns `200` with body `Hello, world!` and `Content-Length: 13`. Accepted when T1 passes and the body carries no trailing newline. | Must-Have | Low |
| F-001-RQ-002 | `GET /?name=Ada` returns `200` with body `Hello, Ada!`. Accepted when T2 passes, including its later unnamed requests on the same server, which must still return `Hello, world!`. | Must-Have | Low |
| F-001-RQ-003 | Only the first `name` parameter is read, the key is case-sensitive, and other parameters are ignored (`?name=Ada&name=Bob&lang=fr` greets `Ada`; `?Name=Ada` greets the world). Accepted when T4 and T11 pass. | Must-Have | Low |
| F-001-RQ-004 | `greet(rawName)` is a pure function returning `{ statusCode, body }` with no I/O and no shared state, and is exported for direct assertion. Accepted when `greet('Ada')` deep-equals `{ statusCode: 200, body: 'Hello, Ada!' }` without a socket (`test/server.test.js:25`). | Should-Have | Low |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-001-RQ-001 | Request target `/` or `/?` or any query without a `name` key; method `GET` | `200` + `Hello, world!`, `Content-Length: 13` | One synchronous pass, no I/O; reads nothing from disk or network; no state retained after the response |
| F-001-RQ-002 | `?name=<value>` where the trimmed value is 1-50 code points | `200` + `Hello, <value>!`; `Content-Length` = 8 + UTF-8 bytes of the name | Body built by one string concatenation (`src/server.js:123`); the name is not stored after the write |
| F-001-RQ-003 | Query string after the first `?`, decoded by `URLSearchParams` (`src/server.js:281`) | Same as F-001-RQ-001 or 002 | Decoding is linear in query length and never throws; extra parameters are discarded, not buffered |
| F-001-RQ-004 | `string`, `null` or `undefined` | `{ statusCode: 200 \| 400, body: string }` | Constant work; a fresh object per call, so no caller can mutate shared state (`src/server.js:88-108`) |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-001-RQ-001 | The default greeting is the fallback for every unnamed request | No input to validate on this path | Response is `text/plain` with `nosniff` (F-005); nothing is logged |
| F-001-RQ-002 | A named greeting is echoed exactly as received after trimming | Length and whitespace rules belong to F-002 | The name is echoed, not rendered: no escaping is needed and no markup is interpreted (`README.md:306`) |
| F-001-RQ-003 | Precedence among parameters is positional and case-sensitive, so the answer is deterministic | Malformed escapes are tolerated, never rejected (F-002-RQ-005) | Parameter keys and values never reach a log line (F-007-RQ-003) |
| F-001-RQ-004 | Policy is separated from I/O so the contract can be asserted without a server | The function must not mutate its argument or any module state | The export surface is limited to `{ createServer, greet }` (F-009-RQ-001) |

### 2.2.2 F-002 Name Validation and Unicode Handling

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-002-RQ-001 | Surrounding Unicode whitespace is trimmed and interior whitespace kept. Accepted when T3 passes for NBSP, BOM, U+1680, U+2000, U+200A, U+202F, U+205F, U+3000, U+2028, U+2029, CR, VT and FF, and when a surrounding U+200B is retained because it is not whitespace. | Must-Have | Medium |
| F-002-RQ-002 | An absent, empty or whitespace-only name falls back to `Hello, world!`. Accepted when T4 passes for `?name=`, `?name=%20%20`, absent `name` and `?Name=Ada`. | Must-Have | Low |
| F-002-RQ-003 | A trimmed name of exactly 50 code points is greeted; 51 or more returns `400` with `Name must be 50 characters or fewer.` and `Content-Length: 36`. Accepted when T5 and T6 pass. | Must-Have | Low |
| F-002-RQ-004 | Length is counted in Unicode code points after trimming, with no normalisation. Accepted when T7 passes: 50 emoji (100 UTF-16 units) are greeted with `Content-Length: 208`, 10 family sequences (50 code points) are greeted, 26 decomposed `e`+acute are rejected. | Must-Have | Medium |
| F-002-RQ-005 | Values are decoded as UTF-8 leniently and echoed byte-for-byte with a byte-accurate length. Accepted when T10 and T12 pass: `%3Cb%3EAda%3C%2Fb%3E` returns `Hello, <b>Ada</b>!`, `%ZZ` stays literal, `%FF` becomes U+FFFD, `Zo%C3%AB` declares `Content-Length: 12`. | Must-Have | Medium |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-002-RQ-001 | Raw `name` query value as decoded | Greeting with the trimmed name | Two linear scans (decode, trim); no allocation of the untrimmed remainder is retained |
| F-002-RQ-002 | `null`, `''` or whitespace-only value | `200` + `Hello, world!` | Constant work after the trim |
| F-002-RQ-003 | Trimmed value of 0-50 or 51+ code points | `200` greeting or `400` + the fixed message | Comparison performed on `Array.from(name).length`, computed once per request |
| F-002-RQ-004 | Any valid UTF-8 sequence, combining marks and ZWJ sequences included | Echo of the exact code points received, minus surrounding whitespace | `Array.from` builds one array per request, bounded by the request head size Node enforces (16 KiB) |
| F-002-RQ-005 | Percent-encoded query value, including malformed escapes | Decoded text, or U+FFFD for invalid UTF-8 | `URLSearchParams` decoding is lenient by specification and never throws |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-002-RQ-001 | Only surrounding whitespace is removed; the caller's text is otherwise preserved | Whitespace set is exactly that of `String.prototype.trim()` | No transformation of user text beyond trimming, so no injection surface is introduced |
| F-002-RQ-002 | Blank input means "no name requested" rather than an error | Whitespace-only input validated as absent | Nothing from the request is logged or retained |
| F-002-RQ-003 | 50 is inclusive; the limit is applied after trimming, so padding cannot consume it | Over-limit input is rejected with a fixed body, never truncated | Rejection reveals no length breakdown of the input |
| F-002-RQ-004 | Character count means code points, chosen because `Intl.Segmenter` results vary with the ICU build (`src/server.js:116-121`) | No `normalize()` call exists; no case folding | Deterministic across Node builds, so the same input is accepted or rejected identically everywhere |
| F-002-RQ-005 | Invalid encodings are tolerated, not rejected, so the response contract stays a function of the input alone | Malformed escapes pass through verbatim | Echoed markup stays inert because the response is `text/plain; charset=utf-8` with `X-Content-Type-Options: nosniff` (F-005-RQ-001) |

### 2.2.3 F-003 Exact-Path Routing

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-003-RQ-001 | Only `/` is routed. Any other path returns `404` with `Not found.` and `Content-Length: 10` for every recognised method. Accepted when T8 passes for `/about`, `/about/`, `//`, `/index.html`, `/%2F` and `POST /about`. | Must-Have | Low |
| F-003-RQ-002 | Path evaluation precedes method and name evaluation, so `POST /about` is `404`, not `405`. Accepted when T8's non-GET case passes. | Must-Have | Low |
| F-003-RQ-003 | The request target is split at the first `?` without `new URL`, so `//about` is not read as `/`. Accepted when T8's `//` case returns `404`. | Must-Have | Low |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-003-RQ-001 | `req.url` as sent by the client | `404` + `Not found.`; nothing else is served | One string comparison per request; no routing table lookup |
| F-003-RQ-002 | Any method on a non-`/` path | `404`, never `405` | Same single comparison; no method inspection on the 404 branch |
| F-003-RQ-003 | Absolute-form, authority-form or path with `//` | Exact path compared verbatim | `indexOf` plus one `slice`, so memory use is bounded by the request line |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-003-RQ-001 | The service exposes exactly one route; there is no prefix, wildcard or trailing-slash matching | Percent-encoded paths are not decoded before comparison, so `/%2F` is not `/` | Unknown paths reveal only the fixed `404` body, never a route list |
| F-003-RQ-002 | Precedence order `404 → 405 → 400 → 200` is fixed (`src/server.js:20`, `:262`) | n/a | A single, predictable failure mode per request reduces the surface a caller can probe |
| F-003-RQ-003 | Path parsing is done on the raw target because `new URL` normalises `//` and throws on some targets | No decoding or canonicalisation of the path | Avoids a parser-differential between the service and a fronting proxy |

### 2.2.4 F-004 HTTP Method Policy and HEAD Semantics

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-004-RQ-001 | Every recognised non-`GET` method on `/` returns `405` with `Method not allowed.`, `Allow: GET` and `Content-Length: 19`. Accepted when T9 passes for `POST`, `PUT` and the other verbs it exercises, and when the running Node's 35-entry `http.METHODS` list is covered by the same code path. | Must-Have | Low |
| F-004-RQ-002 | The `405` is written without waiting for a request body, and the connection stays in step. Accepted when T9 receives the `405` mid-body with `Connection: keep-alive` and then gets a correct `GET` on the same connection. | Must-Have | Medium |
| F-004-RQ-003 | `HEAD` returns the status and headers of the body the route selects, with that body's declared length and no body: `HEAD /` → `405`, `Content-Length: 19`; `HEAD /about` → `404`, `Content-Length: 10`. Accepted when T8 and T9 pass their `assertHead` assertions. | Must-Have | Low |
| F-004-RQ-004 | Method tokens Node's parser does not recognise are answered natively with `400` and only `Connection: close`; the service does not intercept them. Accepted when T18 passes, and documented as outside the contract (`README.md:287`, `:320-322`). | Should-Have | Low |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-004-RQ-001 | `req.method` other than `GET` on `/` | `405` + fixed body + `Allow: GET` | Constant work; no body read before the write |
| F-004-RQ-002 | Any method with a `Content-Length` or chunked body | Prompt `405`, connection reusable | `req.resume()` discards chunk by chunk without buffering (`src/server.js:258`) |
| F-004-RQ-003 | `HEAD` on any path | Status and headers only | Length supplied by the selected body; no body buffer is created for `HEAD` |
| F-004-RQ-004 | Unrecognised token (e.g. `FOO`, `get`) | Node's `400`, empty body, `Connection: close` | Handled by Node before any listener runs, so no work is done by the service |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-004-RQ-001 | Only `GET` is permitted; the service is read-only | Method compared case-sensitively after Node's parser has tokenised it | `Allow: GET` states the policy machine-readably |
| F-004-RQ-002 | A reply never waits for an upload to finish | Body contents are never inspected or validated | An unbounded body cannot delay or change a response, but no body-size cap exists (guide §6 risk 6) |
| F-004-RQ-003 | `HEAD` declares the length it would have sent, not `0` | n/a | Prevents a `HEAD`/`GET` length disagreement that a cache or proxy could exploit |
| F-004-RQ-004 | Requests rejected by Node's parser are outside the service's header guarantee | n/a | Documented as a known boundary, including the native `417` for an unsupported `Expect` (guide §6 risk 8) |

### 2.2.5 F-005 Response Framing and Header Contract

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-005-RQ-001 | Every generated response carries `Content-Type: text/plain; charset=utf-8` and `X-Content-Type-Options: nosniff`. Accepted when `assertText` passes on every test that asserts a body. | Must-Have | Low |
| F-005-RQ-002 | `Content-Length` is the UTF-8 byte length of the exact body sent. Accepted when T3, T7 and T12 pass their per-case length assertions, including `Hello, Zoë!` = 12, 50 emoji = 208 and `Content-Length: 36` for the over-long message. | Must-Have | Low |
| F-005-RQ-003 | No response body ends with a newline. Accepted when T1's body comparison passes character for character and each documented `curl` output matches. | Must-Have | Low |
| F-005-RQ-004 | Sockets Node no longer owns receive a complete raw HTTP/1.1 response built from the same headers plus `Connection: close`. Accepted when T17 parses `CONNECT /` raw and finds `Content-Length: 19`, `Allow: GET` and `Connection: close`. | Must-Have | Medium |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-005-RQ-001 | Status code, body and optional extra headers | Header object written by one `writeHead` call plus `end(body)` | One allocation per response; no streaming or compression |
| F-005-RQ-002 | The body string | Byte count computed with `Buffer.byteLength(body, 'utf8')` | One extra pass over the body, bounded by the 50-code-point name limit |
| F-005-RQ-003 | The fixed five bodies and the greeting template | Text with no terminator | Bodies are literals from the frozen `MESSAGES` table or one concatenation |
| F-005-RQ-004 | Status, body and extras for a raw socket | Full response text including status line and CRLF framing | Reason phrase from `http.STATUS_CODES` (`src/server.js:187`) |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-005-RQ-001 | The three headers are mandatory on every generated response, `CONNECT` replies included | Header values are literals or derived from the body; none comes from the request | `nosniff` prevents content-type sniffing from turning echoed text into markup |
| F-005-RQ-002 | The declared length must equal the bytes sent, including for `HEAD` | Length derived from the body, never hard-coded per branch | A wrong length would split or hang keep-alive connections, so it is asserted per case |
| F-005-RQ-003 | Bodies are exact and stable, so clients can compare them literally | n/a | No trailing newline keeps shell captures and log parsers from seeing a stray byte |
| F-005-RQ-004 | Raw framing is used only where Node's response object is unavailable | Reason phrase resolved from Node's status table | Raw replies never omit `nosniff`, so the guarantee holds on the CONNECT path too |

### 2.2.6 F-006 CONNECT Rejection and Socket Containment

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-006-RQ-001 | `CONNECT /` returns a raw `405` with `Method not allowed.`, `Allow: GET`, `Content-Length: 19` and `Connection: close`, and no tunnel is opened. Accepted when T17 asserts the status line and headers. | Must-Have | Medium |
| F-006-RQ-002 | `CONNECT` to any other target returns a raw `404` with `Not found.` and `Content-Length: 10`. Accepted when T17's `example.com:443` case passes. | Must-Have | Low |
| F-006-RQ-003 | A handed-off socket lives at most 5 seconds from hand-off, and the reply half-closes rather than resetting. Accepted when T17's half-open probe sees the server's own `end` and no reset; the 5-second cap itself is verified manually at about 5.0 s (guide §4, §6 risk 5). | Must-Have | High |
| F-006-RQ-004 | If answering throws, a raw `500` is attempted only while nothing was committed and the socket is writable; otherwise the socket is destroyed, and the server keeps serving. Accepted when T17's failure variants pass and a later `CONNECT /` still returns `405`. | Must-Have | High |
| F-006-RQ-005 | An automated assertion of the 5-second lifetime cap. Open: the guide records 1.5 hours for the decision (`blitzy/documentation/Project Guide.md:86`). | Could-Have | Medium |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-006-RQ-001 | `req.url` on the `connect` event, socket | Raw `405` response, half-close | One timer per socket, `unref()`'d and cleared on `close` |
| F-006-RQ-002 | `CONNECT` to an authority-form target | Raw `404` response, half-close | Same path rule as F-003, no tunnel and no DNS lookup |
| F-006-RQ-003 | Any client input before or after the response | Response followed by a bounded socket lifetime | Timer armed at hand-off (`src/server.js:203`); input discarded via `resume()`, not buffered |
| F-006-RQ-004 | A throw inside the listener | Raw `500`, or a destroyed socket | At most one diagnostic line and one recovery attempt per socket |
| F-006-RQ-005 | A trickling client | Assertion that the socket closes near 5 s | Would add about 5 seconds to the suite, which is why it is deferred |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-006-RQ-001 | `CONNECT` follows the same `405`/`404` precedence as every other method | No authority target is parsed or resolved | No tunnel is ever created, so the service cannot act as a proxy or open relay |
| F-006-RQ-002 | An unknown target is a path failure, so `404` wins over `405` | n/a | The reply reveals nothing about network topology |
| F-006-RQ-003 | The lifetime is measured from hand-off, not from the last byte | n/a | Bounds resource use by a client that never stops sending; half-close avoids the RST a destroy with unread input would send |
| F-006-RQ-004 | Every `CONNECT` failure ends with a closed socket, never a silently dropped one | Error reduction follows F-007-RQ-003 | Diagnostics never include the requested authority |
| F-006-RQ-005 | n/a | n/a | Closes the only known coverage gap on the CONNECT path |

### 2.2.7 F-007 Error Boundary, Connection Recovery and Privacy-Safe Diagnostics

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-007-RQ-001 | Any throw before headers are sent yields `500` with `Something went wrong.` and `Content-Length: 21`. Accepted when T13 passes, including its request-derived error variants. | Must-Have | Medium |
| F-007-RQ-002 | Once headers are sent, or when the `500` itself cannot be written, the connection is destroyed and no further response is attempted. Accepted when T19 observes `ECONNRESET` and an empty body on the cut-short case. | Must-Have | Medium |
| F-007-RQ-003 | Each fault writes at most one stderr line built only from a stage label, a built-in class label and an allow-listed code — never a message, stack, `err.name` or request data. Accepted when T13, T17 and T20 assert the exact line text against literal expectations. | Must-Have | High |
| F-007-RQ-004 | Diagnostics never throw: a non-Error thrown value, an unreadable error and a failing `console.error` all still produce the `500`. Accepted when T20 passes. | Must-Have | Medium |
| F-007-RQ-005 | The server keeps serving after every failure path. Accepted when T13, T17, T18, T19 and T20 each issue a later successful request. | Must-Have | Low |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-007-RQ-001 | Any thrown value from routing, greeting or the write calls | `500` + fixed body | One recovery attempt, bounded by a single `send` call |
| F-007-RQ-002 | A throw after `writeHead` | Destroyed socket, no partial 500 | Ends the connection rather than emitting a second status line |
| F-007-RQ-003 | The thrown value | One line of the form `Unexpected error while handling a request (stage: greeting): TypeError` | Constant work: 8-entry label table, 14-entry code allowlist, no stringification of the error |
| F-007-RQ-004 | Non-Error values, hostile getters, a throwing console | Fallback label such as `non-Error value thrown`, then the `500` | `try/catch` around both reduction and logging so neither can block recovery |
| F-007-RQ-005 | Repeated failures | Server remains listening | No leaked timers or listeners; the CONNECT path clears its timer on `close` |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-007-RQ-001 | A recoverable failure is reported, not hidden | Only built-in error classes are recognised | The body is a fixed literal, so it cannot carry fault detail |
| F-007-RQ-002 | When the protocol state cannot be corrected, the connection is closed rather than mislabelled | n/a | A truncated response cannot be mistaken for a complete one |
| F-007-RQ-003 | Stage labels are limited to `routing`, `greeting`, `responding` and `connect` (`src/server.js:254`, `:221`) | Labels come from frozen literals, so a caller-set `err.name` can never be printed | Keeps the greeted name and any other request data out of logs; the guide accepts the diagnostic cost as a documented trade-off (guide §6 risk 7) |
| F-007-RQ-004 | Logging is best-effort and must never change the response | Unreadable values reduce to fixed strings | A failing or instrumented console cannot escalate a fault into a crash |
| F-007-RQ-005 | Fault isolation per request, not per process | n/a | No process-wide restart is needed to recover from a bad request |

### 2.2.8 F-008 Port Configuration and Start-up Lifecycle

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-008-RQ-001 | `PORT` is optional: unset or blank means 3000; surrounding whitespace is trimmed; digits `0`-`65535` are accepted; `0` lets the OS choose and the start-up line reports the bound port. Accepted when T14 passes for plain, space-padded, zero-padded and `0` values. | Must-Have | Medium |
| F-008-RQ-002 | An invalid `PORT` prints `Invalid PORT "<value>": expected a whole number from 0 to 65535.` and exits 1 without listening. Accepted when T16 passes for `abc`, `70000`, `-1` and `3000.5`, with empty stdout. | Must-Have | Low |
| F-008-RQ-003 | A port already in use prints `Port <port> is already in use. Stop the other process or set PORT to a free port.` and exits 1. Accepted when T15 passes, with empty stdout. | Must-Have | Low |
| F-008-RQ-004 | Any other bind failure prints `Could not start the server on port <port>: <message>` and exits 1. Implemented at `src/server.js:341-342`; not covered by a test (those lines are in the uncovered set). | Should-Have | Low |
| F-008-RQ-005 | A successful start prints exactly one stdout line, `Listening on http://localhost:<boundPort>`. Accepted when T14's readiness assertion matches the line for each `PORT` form. | Must-Have | Low |
| F-008-RQ-006 | An error after listening is logged as `Server error: <diagnostic>` and the server keeps serving. Implemented at `src/server.js:346-348`; not covered by a test. | Should-Have | Medium |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-008-RQ-001 | `process.env.PORT` (string, empty or undefined) | Bound port; one stdout line naming it | Read once at start-up (`src/server.js:323`); no re-read while serving |
| F-008-RQ-002 | Non-numeric, negative, out-of-range or fractional value | Message on stderr, exit code 1, no socket opened | Validation is a regex test plus a numeric bound |
| F-008-RQ-003 | A port already held by another process | Message on stderr naming the port, exit code 1 | Reached through the server `error` listener before listening completes |
| F-008-RQ-004 | Any other bind error | Message including the operating system's reason, exit code 1 | Same listener branch, distinguished by `err.code` |
| F-008-RQ-005 | A successful `listen` callback | Single stdout line | Prints `server.address().port`, which matters when `PORT=0` |
| F-008-RQ-006 | A listener-level error after start-up | One literal-only stderr line, no exit | Logging is wrapped by `logSafely` (F-007-RQ-004) |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-008-RQ-001 | `PORT` is the only configuration input; there is no file, flag or secret | Digits only, trimmed, maximum 65535, so `65536` and above are rejected rather than treated as a pipe path | No credential, key or environment value other than `PORT` is read (guide §10.E) |
| F-008-RQ-002 | Failure is a non-zero exit with a message, never a silent fallback to 3000 | Rejection happens before any socket is created | `process.exitCode = 1` is used instead of `process.exit`, so pending stderr is not truncated (`src/server.js:321`) |
| F-008-RQ-003 | The occupied port is named so the operator can act | n/a | The message carries no path, user or process detail |
| F-008-RQ-004 | The reason is surfaced verbatim from the operating system | n/a | This is the only message that includes a system-provided string, and it contains no request data because none exists yet (`src/server.js:335`) |
| F-008-RQ-005 | The line reports the port actually bound, not the value requested | n/a | Reveals nothing beyond the listener's own address |
| F-008-RQ-006 | A runtime listener error is not fatal | n/a | The listener binds every interface by design, which the guide records as an accepted exposure requiring trusted networks (guide §6 risk 3) |


### 2.2.9 F-009 Programmatic Embedding and Policy Injection

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-009-RQ-001 | The module exports exactly `{ createServer, greet }` and nothing else. Accepted when the suite's import at `test/server.test.js:28` resolves both functions and no other key is used anywhere in `test/`. | Must-Have | Low |
| F-009-RQ-002 | Requiring the module never listens; only running it directly starts a server. Accepted because the whole in-process suite boots servers through `createServer` without spurious listeners, and `require.main === module` gates `start()` at `src/server.js:361-363`. | Must-Have | Low |
| F-009-RQ-003 | `createServer()` returns a fresh, not-yet-listening `http.Server`; `createServer({ greet })` substitutes the greeting policy when `options.greet` is a function. Accepted when T13, T17, T19 and T20 force failures through the real `handleRequest` without patching module internals. | Must-Have | Medium |
| F-009-RQ-004 | Two servers created by the factory share no mutable state. Accepted when T2's later unnamed requests are unaffected by an earlier greeted name, and when every test's server is independent of every other test's server under `node:test`'s sequential execution. | Should-Have | Low |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-009-RQ-001 | `require('./src/server.js')` | Object holding the two function references | No side effects on require, so importing costs nothing at run time |
| F-009-RQ-002 | `require.main` versus `module` | `start()` invoked or skipped | One comparison per process |
| F-009-RQ-003 | Optional `options` object; `options.greet` when it is a function | A server with the request and `connect` listeners attached | The policy is resolved once per factory call (`src/server.js:249`), never per request |
| F-009-RQ-004 | Two calls to `createServer` | Two independent servers | Module scope holds only frozen constants and function declarations (`src/server.js:28-29`) |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-009-RQ-001 | The export surface is the API; every other helper stays private | n/a | Keeps the auditable surface to two functions |
| F-009-RQ-002 | Start-up is an explicit act by the operator, never a side effect of import | n/a | Embedding the module cannot open a port unintentionally |
| F-009-RQ-003 | A non-function `options.greet` is ignored rather than rejected, so production passes no options at all | Type-checked with `typeof` before use | Substitution exists for tests; production never swaps the policy |
| F-009-RQ-004 | Instance isolation belongs to the statelessness guarantee | n/a | There is no shared counter, cache or connection pool to corrupt across instances |

### 2.2.10 F-010 Stateless Request Handling and Body Draining

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-010-RQ-001 | Any request body is drained and discarded without buffering, so a reply is never stalled by an unread body. Accepted when T9's partial-body `POST` receives its `405` promptly and the trailing bytes do not desynchronise the connection; the guide records uploads from 128 MiB to 4 GiB drained with memory levelling off near 136 MiB (guide §4). | Must-Have | Medium |
| F-010-RQ-002 | No request data is stored between requests, written to disk, or logged. Accepted when T2 shows no memory of a previously greeted name and T13, T17 and T20 show no request data in any log line. | Must-Have | Medium |
| F-010-RQ-003 | The service imports no persistence module and writes no file. Accepted by inspection: the only import is `require('node:http')` at `src/server.js:32`, and no `fs`, database or cache usage appears in `src/`. | Must-Have | Low |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-010-RQ-001 | `Content-Length` or chunked request bodies of any size | A reply decided from the request line, written independently of the body | Memory stays flat as body size grows; the only bound is Node's 300-second `requestTimeout` (guide §6 risk 6) |
| F-010-RQ-002 | Every request that carries a name | Response only; no persistence | Zero retained bytes per request once the response is written |
| F-010-RQ-003 | n/a | n/a | No filesystem handle, outbound socket or database connection is ever opened |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-010-RQ-001 | A reply is decided from the request line alone | Body contents are never parsed or validated | Removes body-based injection vectors; no body-size cap exists, so a fronting proxy is the documented control |
| F-010-RQ-002 | The greeted name is echoed and then forgotten | n/a | No retention obligation arises, because there is nothing to delete, export or disclose (guide §6 risk 7 records the diagnostic trade-off) |
| F-010-RQ-003 | Statelessness is structural, not a policy the code must remember | n/a | A failed instance loses nothing, so restart is always safe |

### 2.2.11 F-011 Automated Contract Test Suite

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-011-RQ-001 | `npm test` runs `node --test test/server.test.js` and reports `tests 20`, `pass 20`, `fail 0`, exit 0. Accepted when executed: measured in this checkout at 20 pass, 0 fail, 828 ms, exit 0. | Must-Have | High |
| F-011-RQ-002 | Every server and client binds `127.0.0.1` on an OS-assigned port, so the run needs no DNS, no network access and no free port 3000. Accepted by the `HOST` constant and `listen(0)` usage (`test/server.test.js:38`, `:162-220`) and by running the suite while another server holds 3000. | Must-Have | Medium |
| F-011-RQ-003 | Expected texts are literals in the test file, not imported from the module under test, and the file stays ASCII. Accepted by inspection of the five body constants at `test/server.test.js:43-47` and the escaped non-ASCII expectations in T3, T7 and T12. | Must-Have | Medium |
| F-011-RQ-004 | Every resource a test opens is released inside that test, newest-first, each step under a 10-second deadline. Accepted by the `onCleanup`/`withCleanupDeadline` design (`test/server.test.js:88-160`) and by runs that leave no lingering process or socket. | Should-Have | High |
| F-011-RQ-005 | Every documented behaviour-matrix row is asserted by at least one passing test. Accepted when the row-to-test mapping holds for all eleven rows of `README.md:277-289`, with in-process coverage of `src/server.js` at 97.26% lines, 92.86% branches and 82.35% functions. | Must-Have | High |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-011-RQ-001 | `npm test`, optionally with `--experimental-test-coverage` | TAP-style output with `# tests`, `# pass`, `# fail` and an exit code | Whole suite under one second; a 10-second per-test timeout bounds any stall |
| F-011-RQ-002 | OS-assigned loopback ports | One isolated server per test | No fixed port, no DNS lookup and no IPv6-ordering dependency |
| F-011-RQ-003 | Literal expectations and fixtures held in the test file | Assertion failures that quote both expected and received values | Fixtures are bounded: the longest is 51 code points |
| F-011-RQ-004 | Cleanup steps registered per test | Every step executed even after a failure | Each step bounded at 10 s, so a hung socket fails the test instead of stalling the run |
| F-011-RQ-005 | The contract under test | Coverage report per file | Five uncovered lines, all inside `parsePort` and `start()` in spawned child processes (guide §3) |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-011-RQ-001 | The suite is the gate for any change to the contract | A failing assertion blocks the change | No third-party runner or assertion library to audit |
| F-011-RQ-002 | Tests never interfere with a running instance or with each other | n/a | The suite opens no outbound connection, so it can run on an isolated host |
| F-011-RQ-003 | Literal expectations turn contract drift into a failure instead of a silent change | Assertions never derive expectations from the implementation under test | Reviewers can read the contract from the suite alone |
| F-011-RQ-004 | Every socket, server and child process is closed by the test that opened it | n/a | Prevents the port and process leakage that could mask a resource bug |
| F-011-RQ-005 | The count is fixed at 20 top-level tests, deliberately extended beyond the prescribed case texts (guide §5.2 row 3) | n/a | The suite is the evidence base for every acceptance criterion in this section |

### 2.2.12 F-012 Operator Documentation

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-012-RQ-001 | The README documents prerequisites, install, run, port selection for bash/zsh, cmd and PowerShell, and the test command with its expected summary. Accepted when each command, executed as written, produces the documented output. | Must-Have | Medium |
| F-012-RQ-002 | The README documents the complete request-to-response matrix, the common header guarantee, and the name, path and method rules. Accepted when each of the eleven rows of `README.md:277-289` matches the behaviour asserted by the corresponding test. | Must-Have | Medium |
| F-012-RQ-003 | The README documents each start-up failure message verbatim, with its exit code. Accepted when the three troubleshooting entries match the literals at `src/server.js:326`, `:337-339` and `:341`. | Must-Have | Low |
| F-012-RQ-004 | The README states the runtime baseline position: Node.js 20 is past end-of-life on 2026-04-30 and a maintained LTS is recommended. Accepted by `README.md:12-14`. | Should-Have | Low |
| F-012-RQ-005 | Documented behaviour matches observed behaviour, including the exceptions the README itself calls out: bodies with no trailing newline, `curl.exe` in PowerShell, and Node-native parser responses outside the header guarantee. Accepted by the runtime walkthrough in guide §4 and the header note at `README.md:268-275`. | Must-Have | Medium |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-012-RQ-001 | A reader on macOS, Linux or Windows | Commands with their expected output | Documents the zero-install posture, so no download is expected |
| F-012-RQ-002 | A consumer deciding whether to integrate | Response matrix and header rules | Documents `Content-Length` per row, so a client can assert it |
| F-012-RQ-003 | An operator whose start fails | Diagnostic text plus the remedy | States `exit 1` for each failure case |
| F-012-RQ-004 | A host owner choosing a runtime | Version guidance with support dates | None |
| F-012-RQ-005 | A reviewer of the contract | Behaviour section with known exceptions | Names Node's native `400` and `431` responses as outside the guarantee |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-012-RQ-001 | Documentation is part of the deliverable, not a follow-up | Every documented command is expected to have been executed | No credential or secret appears in any example |
| F-012-RQ-002 | The matrix is the readable contract, so a response change requires a documentation change | Lengths and bodies must match the tests | Documents plain-text delivery and `nosniff`, so consumers do not assume markup |
| F-012-RQ-003 | Failure messages are part of the operator interface | Messages quoted exactly, including the invalid value in quotes | Advises the quoted cmd form so shell quoting cannot leak into the value |
| F-012-RQ-004 | Runtime guidance is stated rather than implied | n/a | Names the security consequence of running an unsupported runtime |
| F-012-RQ-005 | Known divergences are documented, not hidden | n/a | Discloses that the server listens on every interface, so local-network reachability is explicit (`README.md:48-49`) |

### 2.2.13 F-013 Zero-Dependency Packaging and Reproducible Install

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-013-RQ-001 | `dependencies` and `devDependencies` are both empty, and the lockfile resolves nothing beyond the root package. Accepted when `package.json:10-11` shows `{}` for both and `package-lock.json` holds exactly one `packages` entry. | Must-Have | Low |
| F-013-RQ-002 | `npm ci --offline` succeeds, downloads nothing, creates no `node_modules`, and leaves `package-lock.json` byte-identical. Accepted by the package gate recorded in guide §3 and re-runnable with `git diff --exit-code package-lock.json`. | Must-Have | Low |
| F-013-RQ-003 | The manifest identifies a private CommonJS package with `main` `src/server.js`, `engines.node` `>=20`, and exactly the `start` and `test` scripts. Accepted when `npm pkg get engines.node type dependencies devDependencies` returns `">=20"`, `"commonjs"`, `{}` and `{}`. | Must-Have | Low |
| F-013-RQ-004 | No build, bundling, lint, type-check or container step exists; `node --check` per file is the only static check. Accepted by inspection of the ten tracked files, none of which configures such a tool. | Should-Have | Low |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-013-RQ-001 | `package.json` and `package-lock.json` | Two empty dependency maps and one lockfile root entry | No package payload to download, store or verify |
| F-013-RQ-002 | `npm ci --offline --no-audit --no-fund` | Exit 0, no `node_modules`, unchanged lockfile | Install completes with no network access |
| F-013-RQ-003 | `npm start`, `npm test` | `node src/server.js`, `node --test test/server.test.js` | Scripts contain no shell syntax, which is what keeps them portable |
| F-013-RQ-004 | `node --check src/server.js`, `node --check test/server.test.js` | Syntax verdict per file | Two files checked; no artefact is produced |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-013-RQ-001 | The zero-dependency posture is a deliverable: both maps must stay empty | Adding a dependency is a contract change, not maintenance | Removes third-party code from the supply chain, so no dependency advisory can reach the service |
| F-013-RQ-002 | The lockfile is the reproducibility anchor and must not drift | Lockfile content checked by a git diff gate | A reproducible offline install keeps hermetic build hosts viable |
| F-013-RQ-003 | `private: true` makes the package unpublishable by construction | npm enforces the flag at publish time | Prevents accidental publication of the service |
| F-013-RQ-004 | Verification is a one-command gate | n/a | Nothing to keep current beyond Node itself |

### 2.2.14 F-014 Cross-Platform Portability Parity

| Requirement ID | Description and acceptance criteria | Priority | Complexity |
| --- | --- | --- | --- |
| F-014-RQ-001 | The service behaves identically on macOS, Linux and Windows, as stated in `README.md:10`. Accepted when `npm test` and the documented criteria pass on all three. Currently met on macOS arm64 only, which is why the feature is `In Development`. | Must-Have | High |
| F-014-RQ-002 | The design is shell-neutral: no shell syntax in the npm scripts, `path.join` for paths, `process.execPath` for child processes, and module-object comparison rather than path comparison for the entry-point guard. Accepted by inspection of `package.json:9`, `test/server.test.js:32` and `src/server.js:359-361`. | Must-Have | Medium |
| F-014-RQ-003 | The README gives working `PORT` forms for bash/zsh, cmd and PowerShell, plus a `curl.exe` note for PowerShell. Accepted by execution in each shell; executed in bash/zsh, not yet in cmd or PowerShell (guide §3 "Not Covered"). | Must-Have | Low |
| F-014-RQ-004 | Windows 10/11 and Linux verification is completed and recorded, covering the 4.5 hours scheduled in guide §2.2. Open. | Should-Have | High |

| Requirement ID | Input parameters | Output / response | Performance and data requirements |
| --- | --- | --- | --- |
| F-014-RQ-001 | A host with Node.js `>=20` on any of the three platforms | Identical statuses, headers and bodies | Suite duration expected to stay near one second per host |
| F-014-RQ-002 | Path separators, drive-letter case, symlinks, missing file extensions | One start-up path on every host | No path string is parsed, so no separator assumption exists |
| F-014-RQ-003 | `PORT` set in the operator's shell | Bound port and one start-up line naming it | Shell-specific syntax confined to documentation, never to code |
| F-014-RQ-004 | Windows and Linux hosts | Recorded run output for the suite and the documented criteria | Requires two hosts the guide records as unavailable (`Project Guide.md:46-52`) |

| Requirement ID | Business rules | Data validation | Security and compliance |
| --- | --- | --- | --- |
| F-014-RQ-001 | Parity is claimed only where it has been executed | n/a | Unverified platforms are documented as unverified rather than implied to work |
| F-014-RQ-002 | Portability is a reviewable design property before it is a testable one | n/a | Shell-neutral scripts remove a class of quoting mistakes from the toolchain |
| F-014-RQ-003 | Documented shell forms must not leak quoting into the value, hence the quoted cmd form | `parsePort` also trims, so a trailing space is harmless (`src/server.js:311`) | Guidance keeps unrelated environment values out of the child process |
| F-014-RQ-004 | Outstanding verification is tracked, not assumed | n/a | Windows firewall behaviour is disclosed to operators (`README.md:359-362`) |

## 2.3 Feature Relationships

The relationships below are the ones the code makes explicit: a function called from another function, a header object built by one helper and used by every writer, a listener attached in one place. Nothing here is inferred from naming or from the documentation alone, and no relationship is recorded that a caller could not verify in `src/server.js`.

### 2.3.1 Feature Dependency Map

An edge from A to B means A must work for B to work. The map has two hubs: `createServer` (F-009), which wires the listeners that every request feature runs inside, and the response formatter (F-005), which every writer of a response uses.

```mermaid
flowchart TD
    F009["F-009 Programmatic Embedding"]
    F003["F-003 Exact-Path Routing"]
    F004["F-004 Method Policy and HEAD"]
    F001["F-001 Greeting Resolution"]
    F002["F-002 Name Validation"]
    F005["F-005 Response Framing"]
    F007["F-007 Error Boundary and Diagnostics"]
    F006["F-006 CONNECT Rejection"]
    F010["F-010 Statelessness and Body Draining"]
    F008["F-008 Port Configuration and Start-up"]
    F013["F-013 Zero-Dependency Packaging"]
    F011["F-011 Contract Test Suite"]
    F012["F-012 Operator Documentation"]
    F014["F-014 Portability Parity"]

    F009 --> F003
    F009 --> F006
    F009 --> F008
    F003 --> F004
    F003 --> F006
    F003 --> F005
    F004 --> F001
    F004 --> F010
    F001 --> F002
    F001 --> F005
    F005 --> F006
    F005 --> F007
    F007 --> F006
    F013 --> F011
    F013 --> F008
    F003 --> F011
    F004 --> F011
    F001 --> F011
    F005 --> F011
    F006 --> F011
    F007 --> F011
    F008 --> F011
    F010 --> F011
    F008 --> F012
    F007 --> F012
    F001 --> F014
    F011 --> F014
    F012 --> F014
```

| Feature | Prerequisite features | Consumed by | Evidence for the relationship |
| --- | --- | --- | --- |
| F-001 | F-003, F-004 (gates must pass first) | F-011, F-014 | `handleRequest` reaches `greetFn` only after the path and method checks (`src/server.js:263-281`) |
| F-002 | F-001 (same policy function) | F-011 | Trimming and the 50-code-point test live inside `greet` (`src/server.js:110-121`) |
| F-003 | F-009 (listener attachment) | F-004, F-005, F-006, F-011 | Path check precedes every other decision (`src/server.js:263-267`); the same comparison is used by `rejectConnect` (`:211-214`) |
| F-004 | F-003 | F-001, F-010, F-011 | `req.method` is compared only after the path passes (`src/server.js:271`) |
| F-005 | none | F-001, F-003, F-004, F-006, F-007, F-011 | `send` and `rawResponse` are the only writers (`src/server.js:138-141`, `:186-193`) |
| F-006 | F-003, F-005, F-007 | F-011 | `rejectConnect` reuses `splitTarget`, `rawResponse` and `logSafely` (`src/server.js:210-231`) |
| F-007 | F-005 | F-006, F-011, F-012 | `logSafely` is called from both listeners (`src/server.js:221`, `:286`, `:348`) |
| F-008 | F-009 | F-011, F-012 | `start()` calls `createServer()` (`src/server.js:331`) and its messages are quoted in the README (`README.md:331-357`) |
| F-009 | none | F-003, F-006, F-008, F-011 | `createServer` attaches both listeners (`src/server.js:301-303`); the suite imports it (`test/server.test.js:28`) |
| F-010 | F-004 | F-011 | The drain runs on every request before routing (`src/server.js:258`) |
| F-011 | F-001 to F-010 | F-014 | The suite imports only `{ createServer, greet }` (`test/server.test.js:28`) |
| F-012 | F-007, F-008 | F-014 | The README quotes the exact start-up and failure messages |
| F-013 | none | F-008, F-011 | `scripts.start` and `scripts.test` are the only entry points (`package.json:9`) |
| F-014 | F-001 to F-013 | — | Parity is asserted only by running the suite and the criteria on each host |

### 2.3.2 Integration Points

| Integration point | Features involved | Contract | Evidence |
| --- | --- | --- | --- |
| Inbound HTTP/1.1 listener | F-003, F-004, F-001, F-005, F-010 | One route `/` on `PORT`, plain HTTP, all interfaces; `Connection: keep-alive` with `Keep-Alive: timeout=5` unless the client asks to close | `src/server.js:301`, `:351-356`; `README.md:271-275` |
| `connect` event on the server | F-006, F-005, F-007 | Raw `405` or `404` with `Connection: close`, no tunnel, socket bounded at 5 s | `src/server.js:302`, `:196-232` |
| Programmatic module boundary | F-009, F-011 | `require('./src/server.js')` yields `{ createServer, greet }` and never listens | `src/server.js:361-365`; `test/server.test.js:28` |
| Policy injection seam | F-009, F-007, F-011 | `createServer({ greet })` replaces the greeting function when it is a function | `src/server.js:243-249` |
| npm script surface | F-013, F-008, F-011 | `npm start` → `node src/server.js`; `npm test` → `node --test test/server.test.js` | `package.json:9` |
| Process environment | F-008 | The only variable read is `PORT`, once at start-up | `src/server.js:323`; guide §10.E |
| Process streams | F-008, F-007, F-012 | Start-up line on stdout; at most one literal-only line per fault on stderr | `src/server.js:355`, `:179-183` |
| Filesystem and outbound network | none | No file is read or written and no outbound connection is made | Single import at `src/server.js:32`; search of `src/` |

### 2.3.3 Shared Components

| Shared component | Defined at | Used by features | Responsibility |
| --- | --- | --- | --- |
| `MESSAGES` (frozen table of five bodies) | `src/server.js:46-52` | F-001, F-003, F-004, F-006, F-007 | Single source of the literal response text, so no branch invents a body |
| `textHeaders(body, extraHeaders)` | `src/server.js:127-135` | F-005 consumers: F-001, F-003, F-004, F-005, F-006, F-007 | Emits `Content-Type`, byte-accurate `Content-Length` and `nosniff`, plus extras such as `Allow` |
| `send(res, statusCode, body, extraHeaders)` | `src/server.js:138-141` | F-001, F-003, F-004, F-007 | The only path that writes a response through Node's response object |
| `rawResponse(status, body, extraHeaders)` | `src/server.js:186-193` | F-005, F-006, F-007 | Frames a complete HTTP/1.1 response for a socket Node no longer owns |
| `splitTarget(target)` | `src/server.js:144-150` | F-003, F-004, F-006 | Splits `req.url` at the first `?`, giving the exact path and the raw query |
| `describeError(err)` | `src/server.js:153-176` | F-007, F-006, F-008 | Reduces any thrown value to a class label plus an allow-listed code |
| `logSafely(line)` | `src/server.js:179-183` | F-007, F-006, F-008 | Writes one stderr line inside its own `try/catch` |
| `ERROR_LABELS` and `KNOWN_ERROR_CODES` (frozen tables) | `src/server.js:59-86` | F-007 | The allowlists that keep diagnostics literal-only |
| Constants `MAX_NAME_LENGTH`, `DEFAULT_PORT`, `CONTENT_TYPE`, `CONNECT_SOCKET_TIMEOUT_MS` | `src/server.js:35-43` | F-002, F-005, F-006, F-008 | The four tunable values, all fixed at module load |

### 2.3.4 Common Services

| Common service | Provided by | Features relying on it | Notes |
| --- | --- | --- | --- |
| HTTP/1.1 parsing and framing | Node's `node:http` | F-001, F-003, F-004, F-005, F-006, F-010 | The service adds no parser of its own; unrecognised method tokens and oversized heads are answered by Node before any listener runs |
| Query decoding | WHATWG `URLSearchParams` | F-001, F-002 | Lenient by specification — `+` becomes a space, a malformed `%` stays literal, invalid UTF-8 becomes U+FFFD — so decoding never throws (`src/server.js:278-281`) |
| Timers | Node's event loop | F-006 | One `setTimeout` per rejected CONNECT socket, `unref()`'d and cleared on `close` (`src/server.js:203-206`) |
| Process lifecycle | Node's `process` object | F-008 | `process.env.PORT`, `process.exitCode` and `require.main` are the only process surfaces used |
| Console streams | Node's `console` | F-007, F-008 | One stdout line at start-up; fault lines on stderr, written defensively |
| Test runner and assertions | `node:test`, `node:assert` | F-011 | No third-party framework; the suite also uses `node:net`, `node:path` and `node:child_process` to reach raw sockets and real child processes |
| Package scripts | npm | F-008, F-011, F-013 | `start` and `test` are the only commands; neither requires a build step |

## 2.4 Implementation Considerations

The considerations below are the constraints the delivered design actually carries. Where a limit is unmeasured, that is stated; where the repository records a measurement or a risk, the figure and the source are given. The repository defines no service-level objective for latency, throughput or availability, so none is asserted here.

### 2.4.1 Feature-by-Feature Considerations

| Feature | Technical constraints | Performance and scalability | Security and maintenance implications |
| --- | --- | --- | --- |
| F-001 Greeting Resolution | One route, one synchronous code path, no I/O; response decided from the request line alone | Constant work per request; scales to any number of concurrent connections because nothing is shared | Body is a fixed literal or one concatenation, so no injection surface; the response text exists in code, tests and README and must change in all three together |
| F-002 Name Validation | `String.prototype.trim()` semantics, code-point counting with `Array.from`, no normalisation, no ICU dependency | Two linear scans of a value bounded by Node's 16 KiB request-head limit | No normalisation means byte-exact echo, which keeps the output predictable across platforms; the 50-code-point rule is the only input bound and is not configurable |
| F-003 Exact-Path Routing | Manual split at the first `?`; `new URL` deliberately avoided; no decoding of the path | One string comparison per request, no routing table | Path forms that a proxy might canonicalise are treated verbatim, which avoids parser differentials; adding a route would be a contract change |
| F-004 Method Policy and HEAD | Every recognised non-`GET` verb is refused; Node's parser handles unrecognised tokens before the service sees them | Reply written before the body is read, so an upload cannot delay it | Read-only by construction; the parser boundary (`400`, `431`, and the native `417` for an unsupported `Expect`) lies outside the response guarantees and is documented as such |
| F-005 Response Framing | Three writers only (`send`, `rawResponse`, and Node's own error responses); headers built in one function | One extra pass over the body for `Buffer.byteLength`, bounded by the 50-code-point limit | `nosniff` plus plain text removes the rendering risk of echoed input; a byte-accurate length is asserted per case because a wrong one breaks keep-alive |
| F-006 CONNECT Rejection | Hand-written HTTP/1.1 framing on a raw socket; fixed lifetime timer instead of an idle timer; half-close instead of destroy | One timer and one small write per CONNECT socket; no tunnel means no long-lived relay capacity | Cannot act as a proxy or open relay; the 5-second cap has no automated regression test, which the guide records as an open low-severity risk |
| F-007 Error Boundary and Diagnostics | Single synchronous `try/catch` per listener; diagnostics limited to frozen labels and a 14-code allowlist; logging wrapped in its own `try/catch` | Bounded recovery work: at most one log line and one recovery attempt per fault | Literal-only logs keep request data out of stderr, at the cost of needing a local reproduction to diagnose a real fault; the server keeps serving in every case |
| F-008 Port Configuration and Start-up | `PORT` is the only configuration input, validated by regex and range, read once; failures set `process.exitCode` | Start-up work is a few comparisons and one `listen` call; no retry loop, so a failed start exits immediately | Binds every interface with no authentication, so exposure is a network-layer responsibility; two error branches (`341-342`, `346-348`) have no automated coverage |
| F-009 Programmatic Embedding | CommonJS exports limited to two functions; `require.main` guard; `options.greet` resolved once at construction | Zero cost when the module is required and not started; independent server instances share nothing | The injection seam is a test facility — production code passes no options; the export surface is small enough to audit in full |
| F-010 Statelessness and Body Draining | Bodies drained with `req.resume()`, never buffered; module scope holds only frozen constants and functions | Memory stays flat as body size grows (plateau near 136 MiB under multi-gigabyte uploads, guide §4); no storage to scale | No data at rest and no request logging, so no retention obligation; there is also no body-size cap, bounded only by Node's 300-second `requestTimeout`, so a fronting proxy is the documented control |
| F-011 Contract Test Suite | `node:test` only; 20 top-level tests; loopback-only, OS-assigned ports; literal expectations; per-test cleanup with 10-second deadlines | 828 ms measured for the whole suite; runs alongside other work without a fixed port | The suite is the regression barrier for every documented response; five uncovered lines are all in the start-up path executed in child processes |
| F-012 Operator Documentation | Commands must match the implementation, including the exact failure messages | None at run time | Discloses the every-interface binding and the Node 20 end-of-life; a message change requires a documentation change in the same commit |
| F-013 Zero-Dependency Packaging | Empty dependency maps, root-only lockfile, `private: true`, two scripts, no build step | Install completes with no download; nothing to keep patched | Removes the third-party supply chain entirely; any added dependency becomes a contract change rather than routine maintenance |
| F-014 Portability Parity | Shell-neutral scripts, `path.join`, `process.execPath`, module-object comparison rather than path comparison | Suite expected to stay near one second per host | Parity is verified on macOS arm64 only, so portability claims are limited to what has been executed |

### 2.4.2 Cross-Cutting Technical Constraints

| Constraint | Statement | Evidence |
| --- | --- | --- |
| Single module, standard library only | The entire service is one CommonJS file whose only import is `node:http` | `src/server.js:32`; `src/` contains one file |
| No build, transpile or bundle | `node --check` per file is the only static check; there is no configuration for any build or lint tool | Guide §9; ten tracked files |
| Runtime baseline | Node.js `>=20` declared, though Node 20 reached end-of-life on 2026-04-30; Node 22 or 24 is recommended | `package.json:8`; `README.md:12-14` |
| Single process, single port | One `http.Server` per process; no clustering, worker threads or child processes in `src/` | `src/server.js:301-356` |
| Plain HTTP only | No `https`, `http2`, `zlib`, upgrade or WebSocket handling exists in `src/` | Search of `src/` |
| Every-interface binding | `listen()` is called without a host argument, so the unauthenticated service is reachable on the local network | `src/server.js:351-354`; `README.md:48-49` |
| Framing limits imposed by Node | Request heads are capped at 16 KiB, `requestTimeout` is 300 s, and keep-alive idles out at 5 s | `README.md:273-275`; guide §6 risk 6 |
| No persistence | No `fs`, database, cache or outbound connection anywhere in the service | Single import; search of `src/` |

### 2.4.3 Performance Requirements and Measurements

| Measure | Requirement in force | Observed value | Source |
| --- | --- | --- | --- |
| Suite wall-clock duration | Whole suite under one second, self-exiting | 828 ms for 20 tests | `npm test` in this checkout; guide §3 records about 0.97 s on macOS arm64 |
| Per-request work | Constant time and allocation independent of body size | No latency SLO is defined; the handling path is one comparison chain plus one write | `src/server.js:252-299` |
| Sustained requests | Zero errors under sustained load with unique names | 1.63 million requests, zero errors, file descriptors returning to baseline | Guide §4 |
| Body drain memory | Memory must not grow with body size | Plateau near 136 MiB for uploads from 128 MiB to 4 GiB | Guide §4, §6 risk 6 |
| CONNECT socket lifetime | At most 5 seconds from hand-off | About 5.0 s by manual probe; no automated timing assertion | `src/server.js:203`; guide §6 risk 5 |
| Statement coverage | No formal target defined | 97.26% lines, 92.86% branches, 82.35% functions | `node --test --experimental-test-coverage` in this checkout |

### 2.4.4 Scalability Considerations

- **Horizontal scaling is a deployment choice, not a code path.** Because no state is shared and nothing is persisted (`src/server.js:28-29`), several instances can run side by side as long as each uses a different `PORT`; the code contains no discovery, coordination or shared-cache logic to configure.
- **Vertical scaling is bounded by Node's single event loop.** All request handling is synchronous and non-blocking, with no CPU-bound work beyond a trim, a code-point count and a string concatenation, so a single instance is limited by connection count rather than by computation.
- **No backpressure surface exists for request bodies.** Bodies are drained and discarded rather than buffered (`src/server.js:258`), which keeps memory flat but also means a large upload occupies a connection for its full duration, bounded only by Node's 300-second `requestTimeout` (guide §6 risk 6).
- **CONNECT sockets cannot accumulate.** Each hand-off arms a fixed 5-second lifetime timer, so rejected sockets are reclaimed regardless of client behaviour (`src/server.js:200-206`).
- **Keep-alive is Node's default.** Reusable connections idle out after 5 seconds (`Keep-Alive: timeout=5`, `README.md:271-275`), which bounds the number of idle descriptors a client can hold.
- **No load-balancer, gateway or rate-limiter integration exists in the code.** The guide names a fronting proxy as the place to add body-size caps, rate limiting and TLS if the service is ever exposed beyond a trusted network (§6 risks 3 and 6).

### 2.4.5 Security Implications

| Control or gap | Implemented behaviour | Residual risk |
| --- | --- | --- |
| Echoed input cannot execute | Every generated response is `text/plain; charset=utf-8` with `X-Content-Type-Options: nosniff`; names are echoed without escaping because nothing renders them | None observed: T10 asserts `?name=%3Cb%3EAda%3C%2Fb%3E` returns `Hello, <b>Ada</b>!` literally |
| No authentication or authorization | Every request that reaches the port is served identically | Access control must come from the network or a fronting proxy (guide §6 risk 3) |
| No transport security | `http.createServer` only; no certificate or key material anywhere | Traffic is plaintext and TLS must be terminated upstream |
| Every-interface listener | `listen()` binds the unspecified address | Reachable from the local network; requires trusted networks or host firewall rules |
| No request body limit | Bodies are drained, never buffered, bounded only by Node's 300-second `requestTimeout` | A large upload occupies a connection for its duration (guide §6 risk 6) |
| No rate limiting | Absent from the codebase | A proxy must supply it if the service is exposed |
| CONNECT cannot tunnel | Raw `405`/`404` with `Connection: close`; no tunnel is ever opened | The service cannot be used as an open relay |
| Log hygiene | Fault lines contain a stage label, a built-in class label and an allow-listed code only | No request data can leak through stderr; the counterweight is weaker diagnostics (guide §6 risk 7) |
| No data at rest | Nothing is stored, written or cached | No retention, deletion or disclosure obligation arises |
| No supply chain | Both dependency maps are empty and the lockfile resolves nothing | No third-party advisory can affect the service; `private: true` prevents publication |
| Unsupported runtime | `engines.node` still admits Node 20, which no longer receives fixes | Hosts on the final v20 release receive no later advisories (guide §6 risk 1) |

### 2.4.6 Maintenance Requirements

| Maintenance area | Requirement | Trigger and evidence |
| --- | --- | --- |
| Response text changes | A change to any of the five bodies must update `MESSAGES`, the independent literals in the test file, and the README matrix in the same change | `src/server.js:46-52`; `test/server.test.js:43-47`; `README.md:277-289` |
| Failure message changes | Start-up messages are quoted verbatim in the README, so code and documentation must move together | `src/server.js:326`, `:337-341`; `README.md:331-357` |
| Test count discipline | The suite is fixed at 20 top-level tests; new coverage is added inside existing tests rather than by adding top-level ones | Guide §5.2 row 3; `npm test` reports 20 |
| Runtime baseline | Adopt a maintained Node LTS and re-run the gate; the decision is a scheduled 1.0-hour task | Guide §2.2; risk 1 |
| Portability verification | Run `npm test` and the documented criteria on Windows 10/11 and Linux (4.5 scheduled hours) before the service is described as portable | Guide §2.2; risk 2 |
| CONNECT lifetime coverage | Decide whether to add an automated timing probe for the 5-second cap (1.5 scheduled hours, Low priority) | Guide §2.2; risk 5 |
| Divergence sign-off | Rows 1-6 of the guide's divergence table need review and sign-off before merge (2.0 scheduled hours) | Guide §2.2, §5.2 |
| Code changes | No lint or type checker enforces style; `node --check` per file plus `npm test` is the whole gate | Guide §9 |
| Unrelated files | `submod.py`, `test/main.py`, `test/README.md` and `SubMod121426` are tracked but unused by the service; the owner's decision on whether `submod.py` belongs here is still open | Guide §5.2 row 4 |

## 2.5 Requirement Traceability Matrix

Traceability runs in both directions: every requirement names the test or command that decides it, and every test names the requirements it protects. Verification status uses three values — `Automated` (a passing test in `npm test` decides it), `Manual` (decided by an executable command or probe recorded in `blitzy/documentation/Project Guide.md`), and `Uncovered` (implemented but not asserted by any test).

The process flow this contract implements is the request pipeline in section 1.2.2; the feature dependency map in section 2.3.1 shows which feature must hold for which, and the capability boundaries that make several requirements `Out` of the service's control are listed in section 1.3.2.

### 2.5.1 Feature Coverage Summary

| Feature | Requirement IDs | Deciding tests or commands | Status |
| --- | --- | --- | --- |
| F-001 Greeting Resolution | F-001-RQ-001..004 | T1, T2, T11, T4; unit assertion `greet('Ada')` in T2 | Automated |
| F-002 Name Validation and Unicode Handling | F-002-RQ-001..005 | T3, T4, T5, T6, T7, T10, T12 | Automated |
| F-003 Exact-Path Routing | F-003-RQ-001..003 | T8 (including `//`, `/%2F`, `POST /about`) | Automated |
| F-004 Method Policy and HEAD | F-004-RQ-001..004 | T9 (`405` + `Allow: GET`, mid-body), T8/T9 (`assertHead`), T18 (parser boundary) | Automated |
| F-005 Response Framing and Headers | F-005-RQ-001..004 | `assertText` in T1-T13, `assertRawText` in T17, length assertions in T3, T7, T12 | Automated |
| F-006 CONNECT Rejection | F-006-RQ-001..005 | T17 for RQ-001 to RQ-004; manual probe at about 5.0 s (guide §4) for the lifetime; RQ-005 open | Mixed: 4 Automated, 1 Uncovered |
| F-007 Error Boundary and Diagnostics | F-007-RQ-001..005 | T13, T17, T19, T20 (exact log-line assertions and `ECONNRESET`) | Automated |
| F-008 Port Configuration and Start-up | F-008-RQ-001..006 | T14, T15, T16 for RQ-001 to RQ-003 and RQ-005; RQ-004 and RQ-006 uncovered (`src/server.js:341-342`, `:346-348`) | Mixed: 4 Automated, 2 Uncovered |
| F-009 Programmatic Embedding | F-009-RQ-001..004 | T13, T17, T19, T20 exercise injection; suite import at `test/server.test.js:28`; T2 shows instance isolation | Automated |
| F-010 Statelessness and Body Draining | F-010-RQ-001..003 | T9 (prompt `405`, connection stays in step), T2 (no memory between requests); guide §4 load run for the drain at scale | Automated |
| F-011 Contract Test Suite | F-011-RQ-001..005 | `npm test` (20/20, exit 0), coverage run, absence of fixed ports in `test/server.test.js` | Automated |
| F-012 Operator Documentation | F-012-RQ-001..005 | Documented commands executed in this checkout; guide §4 runtime walkthrough; literal cross-check against `src/server.js` | Manual |
| F-013 Zero-Dependency Packaging | F-013-RQ-001..004 | `package.json:10-11`, `package-lock.json`; guide §3 package gate (`npm ci --offline`, `git diff --exit-code package-lock.json`) | Manual |
| F-014 Portability Parity | F-014-RQ-001..004 | `npm test` on macOS arm64 only; guide §5.2 row 7 records Windows and Linux as not run | Mixed: RQ-002 and RQ-003 by inspection, RQ-001 and RQ-004 Uncovered |

### 2.5.2 Test-to-Requirement Map

| Test | Requirements verified | Contract row asserted (`README.md:277-289`) |
| --- | --- | --- |
| T1 | F-001-RQ-001, F-005-RQ-001, F-005-RQ-003 | `GET /` → `200`, `Content-Length: 13`, `Hello, world!` |
| T2 | F-001-RQ-002, F-001-RQ-004, F-010-RQ-002 | `GET /?name=Ada` → `200`, `Content-Length: 11`, `Hello, Ada!`; later unnamed requests unaffected |
| T3 | F-002-RQ-001, F-005-RQ-002 | Named greeting after Unicode trimming, with per-case byte lengths |
| T4 | F-001-RQ-003, F-002-RQ-002 | `GET /?name=` (empty or whitespace) → `200`, `Content-Length: 13` |
| T5 | F-002-RQ-003 | Exactly 50 code points accepted |
| T6 | F-002-RQ-003 | 51 code points → `400`, `Content-Length: 36` |
| T7 | F-002-RQ-004, F-005-RQ-002 | Code-point counting and no normalisation, with byte lengths 208, 188, 83, 36 |
| T8 | F-003-RQ-001, F-003-RQ-002, F-003-RQ-003, F-004-RQ-003 | Any other path → `404`, `Content-Length: 10`; `HEAD` declares 10 |
| T9 | F-004-RQ-001, F-004-RQ-002, F-004-RQ-003, F-010-RQ-001 | Non-`GET` on `/` → `405`, `Allow: GET`, `Content-Length: 19` |
| T10 | F-002-RQ-005, F-005-RQ-001 | Name bearing markup echoed as plain text |
| T11 | F-001-RQ-003 | Repeated and extra query parameters ignored |
| T12 | F-002-RQ-005, F-005-RQ-002 | Lenient UTF-8 decoding with byte-accurate length (`Content-Length: 12`) |
| T13 | F-007-RQ-001, F-007-RQ-003, F-007-RQ-005, F-009-RQ-003 | Unexpected error → `500`, `Content-Length: 21`, then served again |
| T14 | F-008-RQ-001, F-008-RQ-005 | `PORT` selects the listening port; start-up line names it |
| T15 | F-008-RQ-003 | Port in use → message naming the port, exit 1 |
| T16 | F-008-RQ-002 | Invalid `PORT` → message, exit 1, no listening socket |
| T17 | F-005-RQ-004, F-006-RQ-001..004, F-007-RQ-003 | `CONNECT /` → raw `405`; other target → raw `404`; no tunnel |
| T18 | F-004-RQ-004, F-007-RQ-005 | Unrecognised method token → Node's native `400`, then served again |
| T19 | F-007-RQ-002, F-007-RQ-005 | Error after the response started → destroyed connection |
| T20 | F-007-RQ-004, F-005-RQ-001, F-009-RQ-003 | Unreadable error and failing console still yield `500` |

### 2.5.3 Open Verification Gaps

| Gap | Affected requirements | Evidence of the gap | Scheduled action |
| --- | --- | --- | --- |
| No automated assertion of the 5-second CONNECT lifetime | F-006-RQ-003, F-006-RQ-005 | T17 runs the code path but asserts no timing; manual probe measured about 5.0 s | Decide whether to add a timing probe (1.5 h, Low) |
| Non-`EADDRINUSE` bind failure message unexecuted | F-008-RQ-004 | `src/server.js:341-342` are in the uncovered set reported by the coverage run | Optionally cover in a lifecycle test |
| Post-listen `Server error:` branch unexecuted | F-008-RQ-006 | `src/server.js:346-348` are in the uncovered set | Optionally cover, or record as accepted |
| Windows and Linux behaviour unproven | F-014-RQ-001, F-014-RQ-004 | Guide §5.2 row 7: macOS arm64 only, about 60% | Windows 3.0 h and Linux 1.5 h (both High) |
| Default port 3000 with `PORT` unset has no automated test | F-008-RQ-001 (partly) | Guide §3 "Not Covered": checked by hand | Optional: assert the default in a lifecycle test |
| Body drain observable only indirectly | F-010-RQ-001 | Guide §3: `req.resume()` cannot be distinguished from Node's own discard from outside; T9 asserts the observable effect | Accepted |
| Offline package gate not part of `npm test` | F-013-RQ-002 | Recorded as a separate three-command gate in guide §3 | Keep gate in the release checklist |

## 2.6 Assumptions, Constraints and Requirement Versions

The requirements above rest on assumptions the repository states or implies, on constraints the implementation fixes, and on a requirement baseline that is cited but not present in the checkout. Recording all three makes the requirements auditable: an assumption that fails invalidates the requirements that depend on it, and a constraint that is relaxed changes the contract rather than the code alone.

### 2.6.1 Assumptions

| ID | Assumption | Basis | Consequence if it fails |
| --- | --- | --- | --- |
| A-01 | Consumers treat responses as plain text and do not re-interpret them as markup | `Content-Type: text/plain; charset=utf-8` with `nosniff` on every generated response (`src/server.js:126-135`); T10 | If a consumer re-serves the body as HTML, names echoed without escaping become a rendering risk; F-002-RQ-005 and F-005-RQ-001 would need revisiting |
| A-02 | The runtime is a maintained Node.js release, in practice 22 or 24 LTS | `README.md:12-14` recommends a maintained LTS while `engines.node` still admits Node 20, which reached end-of-life on 2026-04-30 | Hosts on Node 20 receive no fixes for later advisories; F-013-RQ-003 and F-014-RQ-001 would need a stricter `engines` range |
| A-03 | The service is deployed on a trusted network, or behind a fronting proxy | It binds every interface and implements no authentication (`src/server.js:351-354`; guide §6 risk 3) | An unauthenticated plaintext endpoint becomes reachable by any host that can route to it |
| A-04 | TLS termination, authentication, rate limiting and body-size caps, if needed, are supplied upstream | No such capability exists in the codebase; the guide names a fronting proxy as the place for them (guide §6 risks 3 and 6) | The service would have to grow features that section 1.3.2 records as deliberately out of scope |
| A-05 | Callers speak HTTP/1.1 and tolerate keep-alive or close | The only protocol surface implemented is `http.createServer` plus the `connect` listener (`src/server.js:301-303`) | HTTP/2 or WebSocket callers cannot be served without new capability |
| A-06 | The AAP requirement baseline cited throughout the project guide is the authoritative requirement set | The guide tracks 27 requirements by AAP identifiers and records seven divergences (`Project Guide.md:145-186`); the AAP itself is not present in the checkout | If the baseline differs, the guide's divergence table is the record of record and this section must be re-derived from it |
| A-07 | Windows and Linux hosts are available for verification | The guide's remaining-work table budgets 4.5 hours for that verification, and its access-issue table names the missing hosts (`Project Guide.md:46-52`, `:82-83`) | F-014-RQ-001 and F-014-RQ-004 remain open, and no feature may be called portable |
| A-08 | Verification is run locally or by a reviewer, because no CI pipeline exists | Ten tracked files include no workflow, pipeline or container configuration | The suite and the package gate depend on a human or an external system running them |
| A-09 | Node's own framing limits are acceptable bounds | The README documents Node's native `400`/`431` responses and a 16 KiB head limit as outside the service's guarantees (`README.md:273-275`), and the guide records the 300 s `requestTimeout` as the only body bound | Tighter framing limits would have to be implemented in the service, changing F-004 and F-010 |

### 2.6.2 Constraints

| ID | Constraint | Type | Source |
| --- | --- | --- | --- |
| C-01 | The service is one CommonJS module using only Node built-ins | Technical | `src/server.js:32`; `src/` contains one file |
| C-02 | Zero runtime and zero development dependencies; the lockfile resolves nothing | Technical and commercial | `package.json:10-11`; `package-lock.json` |
| C-03 | Node.js `>=20` with `'use strict'` CommonJS; no ESM, no transpile | Technical | `package.json:6-8`; `src/server.js:1` |
| C-04 | No build, lint, type-check or container step; `node --check` plus `npm test` is the gate | Technical process | Guide §9 |
| C-05 | Stateless: nothing stored, cached or written; module scope holds only constants and functions | Technical and compliance | `src/server.js:28-29` |
| C-06 | Exactly one route, read-only: `GET /` only, everything else `404` or `405` | Product scope | `src/server.js:263-275` |
| C-07 | Plain HTTP/1.1 only; no TLS, HTTP/2, compression, WebSocket or proxy capability | Technical | Search of `src/` |
| C-08 | Fixed English response text; no localization, locale input or timezone logic | Product scope | `src/server.js:46-52` |
| C-09 | The suite is fixed at 20 top-level tests, and expectations are written as literals in the test file | Verification | `test/server.test.js:43-47`; guide §5.2 row 3 |
| C-10 | The package is private and cannot be published; consumption is by checkout or module copy | Distribution | `package.json:5` |
| C-11 | `PORT` is the only configuration input, read once at start-up | Operational | `src/server.js:323`; guide §10.E |

### 2.6.3 Requirement Baseline and Version Tracking

| Version | Basis | Contents | Status |
| --- | --- | --- | --- |
| Requirement baseline v1.0 | The AAP cited by the project guide, tracked by `FR`/`D` identifiers (`Project Guide.md:145-158`) | 27 requirements; the compliance matrix maps each deliverable to its references | Not present in the checkout; treated as authoritative through the guide |
| Delivered baseline v1.0.0 | `package.json:3` and the guide's test evidence at commit `ab16e17` | 26 of 27 requirements complete, cross-platform parity partial at about 60% | Delivered; seven divergences recorded in guide §5.2 |
| Section 2 revision 1.0 | This section, derived from the files above and a live run of `npm test` in this checkout | 14 features, 56 requirements (`F-001-RQ-001` to `F-014-RQ-004`), the test map and the open gaps | Current |

Change control for these requirements:

- A requirement row changes only with the evidence that decides it: the test, the command or the code line cited in its row. A row whose evidence disappears is retired rather than reworded.
- A change to a response body, status or header updates four places in one change: the code literal in `MESSAGES` (`src/server.js:46-52`), the expectation literals in the suite (`test/server.test.js:43-47`), the README matrix (`README.md:277-289`), and the requirement row in section 2.2.
- A change to a start-up message updates the code (`src/server.js:326`, `:337-341`), the lifecycle test expectations (T15, T16) and the README troubleshooting section together.
- A new capability is a new feature with a new `F-0NN` block, not an extension of an existing requirement, because the catalog's IDs are referenced by the traceability matrix in section 2.5.
- Divergences from the baseline are recorded in the project guide's divergence table (`Project Guide.md:164-172`) and reflected here as delivered behaviour, never as aspiration.

### 2.6.4 Related Specifications and Diagram References

| Reference | What it supplies to these requirements |
| --- | --- |
| Section 1.1 Executive Summary | The measured baseline these requirements are stated against: package identity, zero dependencies, 20 passing tests |
| Section 1.2 System Overview, especially the request-pipeline flowchart in 1.2.2 | The ordered decision path that F-003, F-004, F-001 and F-005 each occupy a stage of, and the component inventory behind F-009 |
| Section 1.2.3 Success Criteria | The measurable objectives that F-011 and F-014 share — suite pass rate, offline install, coverage and parity |
| Section 1.3 Scope, especially 1.3.2 | The capability boundaries that make A-03, A-04 and A-05 assumptions rather than requirements |
| Section 2.3.1 Feature Dependency Map | The feature-to-feature prerequisite graph referenced by every dependency row in section 2.1 |
| Section 2.5 Requirement Traceability Matrix | The requirement-to-test and test-to-requirement mappings that make each acceptance criterion decidable |
| `README.md` Behaviour section | The consumer-facing form of F-001 to F-007, including the eleven-row request-to-response matrix |
| `blitzy/documentation/Project Guide.md` | The verification record, divergence table and risk register behind the status and gap values in this section |

### 2.6.5 Requirement Inventory

The revision row in section 2.6.3 records the requirement inventory as 56; the enumerated count is 61. The per-feature breakdown below is authoritative, and the identifiers it lists are the complete set defined in section 2.2.

| Feature | Requirement ID range | Count |
| --- | --- | --- |
| F-001 Greeting Resolution | F-001-RQ-001 to F-001-RQ-004 | 4 |
| F-002 Name Validation and Unicode Handling | F-002-RQ-001 to F-002-RQ-005 | 5 |
| F-003 Exact-Path Routing | F-003-RQ-001 to F-003-RQ-003 | 3 |
| F-004 HTTP Method Policy and HEAD Semantics | F-004-RQ-001 to F-004-RQ-004 | 4 |
| F-005 Response Framing and Header Contract | F-005-RQ-001 to F-005-RQ-004 | 4 |
| F-006 CONNECT Rejection and Socket Containment | F-006-RQ-001 to F-006-RQ-005 | 5 |
| F-007 Error Boundary and Diagnostics | F-007-RQ-001 to F-007-RQ-005 | 5 |
| F-008 Port Configuration and Start-up Lifecycle | F-008-RQ-001 to F-008-RQ-006 | 6 |
| F-009 Programmatic Embedding and Policy Injection | F-009-RQ-001 to F-009-RQ-004 | 4 |
| F-010 Stateless Request Handling and Body Draining | F-010-RQ-001 to F-010-RQ-003 | 3 |
| F-011 Automated Contract Test Suite | F-011-RQ-001 to F-011-RQ-005 | 5 |
| F-012 Operator Documentation | F-012-RQ-001 to F-012-RQ-005 | 5 |
| F-013 Zero-Dependency Packaging and Reproducible Install | F-013-RQ-001 to F-013-RQ-004 | 4 |
| F-014 Cross-Platform Portability Parity | F-014-RQ-001 to F-014-RQ-004 | 4 |

| Priority | Requirements | Interpretation |
| --- | --- | --- |
| Must-Have | 47 | The documented contract cannot hold without them |
| Should-Have | 13 | Required for operability, verification or disclosure, but not part of the response contract |
| Could-Have | 1 | F-006-RQ-005, the deferred automated assertion of the 5-second CONNECT lifetime |

### 2.6.6 Priority Distribution

The priority line in section 2.6.5 is indicative only; this enumeration is authoritative and supersedes it. Recounted from the requirement rows in sections 2.2.9 to 2.2.14 and 2.2.1 to 2.2.8, the distribution is 51 Must-Have, 9 Should-Have and 1 Could-Have, totalling the 61 requirements listed in section 2.6.5.

| Priority | Requirements | Count |
| --- | --- | --- |
| Must-Have | F-001-RQ-001, F-001-RQ-002, F-001-RQ-003, F-002-RQ-001 to F-002-RQ-005, F-003-RQ-001 to F-003-RQ-003, F-004-RQ-001 to F-004-RQ-003, F-005-RQ-001 to F-005-RQ-004, F-006-RQ-001 to F-006-RQ-004, F-007-RQ-001 to F-007-RQ-005, F-008-RQ-001, F-008-RQ-002, F-008-RQ-003, F-008-RQ-005, F-009-RQ-001 to F-009-RQ-003, F-010-RQ-001 to F-010-RQ-003, F-011-RQ-001, F-011-RQ-002, F-011-RQ-003, F-011-RQ-005, F-012-RQ-001, F-012-RQ-002, F-012-RQ-003, F-012-RQ-005, F-013-RQ-001 to F-013-RQ-003, F-014-RQ-001 to F-014-RQ-003 | 51 |
| Should-Have | F-001-RQ-004, F-004-RQ-004, F-008-RQ-004, F-008-RQ-006, F-009-RQ-004, F-011-RQ-004, F-012-RQ-004, F-013-RQ-004, F-014-RQ-004 | 9 |
| Could-Have | F-006-RQ-005 (the deferred automated assertion of the 5-second CONNECT socket lifetime) | 1 |

Every `Must-Have` requirement is either asserted by a passing test in `npm test` or identified as an open gap in section 2.5.3; no `Must-Have` requirement is both unimplemented and untracked.

## 2.7 References

- `src/server.js` - the sole implementation file; established every feature boundary in section 2.1, the frozen `MESSAGES` table (`:46-52`), `ERROR_LABELS` and `KNOWN_ERROR_CODES` (`:59-86`), `greet`'s trimming and 50-code-point limit (`:109-124`), `textHeaders`/`send` (`:127-141`), `splitTarget` (`:144-150`), `describeError`/`logSafely` (`:153-183`), `rawResponse` (`:186-193`), `rejectConnect` and its 5-second lifetime timer (`:196-232`), `createServer` with the `options.greet` seam (`:248-249`), `handleRequest` and the 404 → 405 → 400 → 200 precedence (`:252-299`), `parsePort` and `start` (`:307-357`), the `require.main` guard (`:361-363`) and the exports (`:365`).
- `src/` - the whole service implementation; contains exactly one file, which is what makes F-013's single-module constraint verifiable.
- `test/server.test.js` - established the 20 top-level tests T1-T20 and the assertions behind every `Automated` traceability row, the literal body constants (`:43-47`), the loopback-only design (`:38`), `onCleanup` and `withCleanupDeadline` (`:88-160`), `startServer` (`:162`), `request` (`:195`), `assertText` (`:236`), `assertHead` (`:262`), `rawExchange` (`:317`), `keepAliveExchange` (`:470`), `spawnServer` (`:545`), `holdPort` (`:658`) and the suite import of `{ createServer, greet }` (`:28`).
- `test/` - contains the suite plus two non-test placeholders; established that only `server.test.js` participates in verification.
- `test/main.py` - established that the folder holds an IDE-generated Python sample unrelated to the service, cited in section 2.4.6.
- `test/README.md` - established that the placeholder holds only the seven-byte heading `# sub_1`, cited in section 2.4.6.
- `package.json` - established the package identity and version (`:2-3`), `private: true` (`:5`), CommonJS (`:6`), `main` `src/server.js` (`:7`), `engines.node` `>=20` (`:8`), the `start` and `test` scripts (`:9`) and the empty dependency maps (`:10-11`) behind F-013 and the A-02 assumption.
- `package-lock.json` - established that the lockfile resolves only the root package, so F-013-RQ-002's offline-install requirement holds.
- `README.md` - established the documented requirements (`:6-14`), install (`:22-31`), run (`:33-49`), per-shell `PORT` forms (`:51-113`), test guidance (`:115-149`), the example requests (`:151-264`), the header guarantee and eleven-row request-to-response matrix (`:266-289`), the name, path and method rules (`:296-322`), and the troubleshooting messages (`:327-362`) that F-012 requirements trace to.
- `blitzy/documentation/Project Guide.md` - established the AAP requirement references and compliance matrix (`:145-158`), the seven divergences (`:160-186`), the eight-risk register (`:188-199`), the hours breakdown and remaining work (`:61-96`), the test and coverage evidence (`:98-123`), the runtime validation measurements (`:125-140`), the development guide (`:253-351`) and the appendices (`:352-420`), including the environment-variable reference at `:399-403`.
- `submod.py` - established the pre-existing Python demo at the repository root that no feature depends on, cited in section 2.4.6.
- Repository file inventory (`git ls-files`, ten tracked files) - established that no build, CI, container or lint configuration exists, supporting constraints C-01, C-04 and assumption A-08.
- No web sources were consulted. Measurements quoted in sections 2.4.3 and 2.5 were produced in this checkout by running `npm test` (20 tests, 20 pass, 0 fail, exit 0, 828 ms), `node --test --experimental-test-coverage test/server.test.js` (97.26% lines, 92.86% branches, 82.35% functions, uncovered lines 309-310, 313-314, 341-342, 346-348, 355) and `node -e "require('node:http').METHODS"` (35 method tokens).

# 3. Technology Stack

## 3.1 Programming Languages

The repository uses one programming language for everything it executes: JavaScript, run by Node.js. That single choice covers the service, its tests and the scripts that drive both. Two Python files exist in the tree and no entry point loads either one. No frontend, mobile, desktop or data-processing language appears anywhere, because the system has no such components.

### 3.1.1 Languages by Platform and Component

| Component | Language and dialect | Loaded by | Evidence |
| --- | --- | --- | --- |
| Service implementation (`src/server.js`, 365 lines) | JavaScript, ECMAScript as implemented by Node.js 20+, CommonJS modules with `'use strict'` | `node src/server.js` (via `npm start`) | `src/server.js:1`, `src/server.js:32`, `src/server.js:361-365` |
| Contract test suite (`test/server.test.js`, 1,814 lines) | JavaScript, CommonJS, same runtime and dialect | `node --test test/server.test.js` (via `npm test`) | `test/server.test.js:1`, `test/server.test.js:22-29` |
| Runtime configuration surface | A single environment variable, `PORT`, parsed as text and validated as an integer in 0–65535 | `process.env.PORT` read once at start-up | `src/server.js:307-329` |
| Operator commands (documented, not stored) | POSIX shell (bash/zsh), Windows Command Prompt, Windows PowerShell | Typed by the operator from `README.md` | `README.md:56-81`, `README.md:133-149`, `README.md:167-264` |
| Operator documentation | Markdown with `sh`, `bat`, `powershell` and `text` code fences | Rendered, never executed | `README.md` |
| Project status guide | Markdown with Mermaid diagrams | Rendered, never executed | `blitzy/documentation/Project Guide.md` |
| Non-service artifacts | Python 3 (`print_hi` demo functions) | Nothing. Neither `npm start` nor `npm test` references them | `submod.py:1-5`, `test/main.py:1-5`; `test/README.md` and `SubMod121426` hold no code |

**Platforms.** The service targets server-side Node.js only. The documented operating systems are macOS, Linux and Windows 10/11, all running the same JavaScript source unchanged (`README.md:10`, `blitzy/documentation/Project Guide.md` §9). Only macOS arm64 has actually been exercised; the guide records Windows and Linux runtime parity as the project's single partially completed requirement (about 60%, §5.2 row 7).

**The Python files are not part of the product.** `submod.py` and `test/main.py` each declare a `print_hi(name)` function that prints a hard-coded literal and ignore the parameter. The project guide lists `submod.py` as a "pre-existing, unrelated Python file; not part of the service" and records an open owner decision on whether it belongs in the repository. No Python interpreter, virtual environment, `requirements.txt` or `pyproject.toml` exists in the tree, so nothing in the documented workflow can execute them.

### 3.1.2 Selection Criteria

Each criterion below is observable in the checked-in code rather than asserted as a preference.

- **Standard library before any language ecosystem.** The service's only import is `require('node:http')` (`src/server.js:32`), and the test suite adds only other `node:` built-ins plus the module under test (`test/server.test.js:22-29`). Node's built-in HTTP server and test runner were judged sufficient, which removed the reason to adopt a framework stack in any language.
- **A language that runs without a build step.** `package.json:9` maps both scripts directly to `node`; the project prescribes `node --check` per file as its only static gate (`blitzy/documentation/Project Guide.md` §9). JavaScript was therefore required to run as written, ruling out TypeScript, JSX, or any transpiled or bundled dialect — and no `tsconfig.json`, bundler configuration or Babel configuration exists to contradict that.
- **The contract is observable at the HTTP boundary, not in types.** The suite asserts literal status codes, headers and bodies written independently of the module (`test/server.test.js:17-19`), which is what actually protects the contract. Static typing would add a dependency and a compile step without strengthening those assertions.
- **Semantics that do not vary by runtime build.** Name length is counted in Unicode code points with `Array.from(name).length` rather than `Intl.Segmenter`, explicitly because grapheme segmentation depends on the ICU build while code points give the same answer on every Node build (`src/server.js:116-119`). Portability across hosts was treated as a language-level decision, not a deployment detail.
- **One language for implementation and verification.** The tests import the service directly and also spawn it as a real child process using the same interpreter (`test/server.test.js:29`, `test/server.test.js:546`), so a single runtime version verifies what it will run.
- **Explicit module semantics.** `"type": "commonjs"` in `package.json:6` and `require(...)` throughout make load order synchronous and let `require.main === module` gate start-up (`src/server.js:359-363`), so requiring the module is side-effect free — the property the suite depends on to run servers in-process.
- **Typed contracts without a compiler.** Where an interface benefits from documentation, it is expressed as JSDoc including `import('node:http').Server` types (`src/server.js:100-108`, `src/server.js:234-247`, `test/server.test.js:77`), which editors read with no toolchain added.

### 3.1.3 Language Constraints and Dependencies

**Runtime floor.** `package.json:8` declares `"engines": { "node": ">=20" }`, repeated in the lockfile root entry (`package-lock.json:11-13`). The floor is what the code and its verification actually require:

| Capability the code relies on | Where it is used |
| --- | --- |
| `node:`-prefixed core module specifiers | `require('node:http')` (`src/server.js:32`); six `node:` requires in the suite (`test/server.test.js:22-27`) |
| Built-in `AggregateError` in the error-label table (ES2021) | `src/server.js:60` |
| `node:test` runner with per-test `timeout` options, `t.after` hooks and `t.mock.method` | `test/server.test.js:60-63`, `test/server.test.js:86-93`, mock usage around `test/server.test.js:748-752` |
| `--experimental-test-coverage` for the recorded coverage figures | `blitzy/documentation/Project Guide.md` §9 |
| `node --check` as the per-file syntax gate | `blitzy/documentation/Project Guide.md` §9 |

**End-of-life constraint.** Node.js 20 reached end of life on 2026-04-30, yet `engines.node` still admits it (`README.md:12-14`). The README recommends a maintained LTS instead — Node.js 22 (supported to 2027-04-30) or Node.js 24 (to 2028-04-30) — and the guide's risk register carries the same item as its top security risk. Because `>=20` is an open range, the code must remain valid on every later release line; the guide records a full 20/20 pass on Node 22.23.3 and on Node 20.20.2, and this checkout passes on Node v22.23.5 with npm 11.21.3.

**Dialect constraints.**

- CommonJS only. There is no `import`/`export` statement or `.mjs` file in the tree, so the source cannot be loaded as an ES module without a change to `package.json`.
- Both files open with `'use strict'` (`src/server.js:1`, `test/server.test.js:1`), so undeclared assignments and silent-write failures throw.
- No transpilation. The checked-in source is the deployed artifact, so any syntax unsupported by the declared floor would fail at parse time on the target host, detected only by `node --check` or by running the suite.
- No static type checking. Mistakes in the JSDoc types are not caught by any tool; the tests are the only automated check of behaviour.
- The test source is deliberately ASCII-only, with non-ASCII expectations written as JavaScript escapes (`test/server.test.js:19`), so file encoding cannot change what a test asserts. The service source is also plain ASCII apart from nothing required — response bodies are fixed literals.

**Portability constraints on the language usage.** The design is shell-neutral by construction: scripts contain no shell syntax, child processes are spawned with `process.execPath` and no shell (`test/server.test.js:546`), and paths are built with `path.join` (`test/server.test.js:32`). Module identity is compared as `require.main === module` rather than by path, which sidesteps Windows separator case and symlink differences (`src/server.js:359-361`). What remains unproven is execution on Windows and Linux, not the language choice.

**Concurrency model carried by the language.** All request handling is synchronous JavaScript on a single event loop, with no worker threads, clustering or child processes in `src/` (`src/server.js:252-304`). Nothing in the language usage requires native addons, `node-gyp`, or a build toolchain on the host.

```js
'use strict';
const http = require('node:http');   // the service's only import
if (require.main === module) start(); // requiring the module never listens
```


## 3.2 Frameworks &amp; Libraries

The system has no application framework and no library dependency. Its "framework" is the Node.js runtime itself: the HTTP server, the module loader, the test runner and the assertion library are all platform built-ins that ship with the interpreter declared in `package.json:8`. Both dependency maps are empty (`package.json:10-11`) and the lockfile resolves nothing beyond the root package (`package-lock.json:6-15`), so there is no framework version to upgrade and no compatibility matrix to maintain between libraries.

### 3.2.1 Core Framework: Node.js HTTP Server (`node:http`)

| Attribute | Value | Evidence |
| --- | --- | --- |
| Framework | Node.js built-in `node:http` module — not an npm package | `src/server.js:32` |
| Version | Bound to the Node.js runtime: declared `>=20`, verified on 20.20.2 and 22.23.3, passing on 22.23.5 in this checkout | `package.json:8`; `blitzy/documentation/Project Guide.md` §3, §9 |
| Entry points used | `http.createServer(requestListener)` for the request path; `server.on('connect', handler)` for `CONNECT`; `http.STATUS_CODES` for raw reason phrases | `src/server.js:301-303`, `src/server.js:187` |
| Configuration | None beyond the listen port; no framework config file, middleware chain or plugin registration exists | `src/server.js:354` |
| Role | Parses HTTP/1.1 requests, supplies keep-alive, suppresses the body on `HEAD`, and owns the socket until a handler hands `CONNECT` off | `README.md:271-275` |

Why the built-in server is sufficient here is visible in what the service needs from it and what it gets:

- **Request parsing and framing.** Node parses the request line and headers, enforces the 16 KiB request-head limit, and answers method tokens it does not recognise with its own `400` before any listener runs (`README.md:273-275`, `README.md:320-322`). The service only has to decide status and body.
- **`HEAD` semantics.** Writing a body through `res.end` on a `HEAD` request leaves the declared `Content-Length` intact and sends no body, which is exactly the documented behaviour (`src/server.js:137-141`, `README.md:314-317`).
- **`CONNECT` interception.** The `'connect'` event delivers the raw socket instead of a request/response pair, which is what lets `rejectConnect` answer `CONNECT` without ever opening a tunnel (`src/server.js:196-232`, `src/server.js:302`).
- **Keep-alive.** Node's default keep-alive with a 5-second idle timeout provides connection reuse without service code (`README.md:271-275`).
- **Raw framing for detached sockets.** `http.STATUS_CODES` supplies the reason phrase when the service must write an HTTP/1.1 response to a socket its response machinery no longer owns (`src/server.js:186-193`).

The module is used as a plain library, not as a framework in the inversion-of-control sense: there is no router, no middleware stack, no plugin lifecycle and no request/response wrapper type. `createServer(options)` returns an `http.Server` whose listeners are the two functions defined in the file (`src/server.js:248-304`).

### 3.2.2 Runtime Built-in Modules

Every library the system uses is a Node.js core module; the table lists each one, its version provenance (the runtime) and its role.

| Module | Consumer | Role in the system | Evidence |
| --- | --- | --- | --- |
| `node:http` | Service and tests | HTTP/1.1 server, `'connect'` event, `STATUS_CODES`; tests also use it as the client | `src/server.js:32`, `test/server.test.js:24` |
| `node:test` | Tests only | Test runner: `test(name, options, fn)` with a 10-second per-test timeout, `t.after` cleanup hooks, `t.mock.method` for scoped overrides | `test/server.test.js:22`, `test/server.test.js:60-93`, `test/server.test.js:748-752` |
| `node:assert` | Tests only | Assertions: `strictEqual`, `deepStrictEqual`, `ok`, `match`, `doesNotMatch`, `throws`, `rejects` | `test/server.test.js:23` |
| `node:net` | Tests only | Raw sockets for exact response framing, keep-alive continuity and the half-open `CONNECT` probe | `test/server.test.js:25` |
| `node:path` | Tests only | Platform-correct path to the entry point for the child-process lifecycle tests | `test/server.test.js:26`, `test/server.test.js:32` |
| `node:child_process` | Tests only | `spawn(process.execPath, [SERVER_PATH], ...)` to run the real start-up path and assert exit codes and messages | `test/server.test.js:27`, `test/server.test.js:546` |

Language built-ins that act as libraries without being imported:

| Built-in | Role | Evidence |
| --- | --- | --- |
| `Buffer.byteLength(body, 'utf8')` | Byte-accurate `Content-Length`, distinct from character count | `src/server.js:131` |
| `URLSearchParams` | WHATWG query decoding that never throws on a malformed escape | `src/server.js:281` |
| `Object.freeze` | Immutable `MESSAGES`, `ERROR_LABELS` and `KNOWN_ERROR_CODES` tables | `src/server.js:46-86` |
| `Array.from(name).length` | Unicode code-point counting independent of the ICU build | `src/server.js:119` |
| `String.prototype.trim()` | Surrounding-whitespace removal for the `name` value | `src/server.js:110` |

```mermaid
flowchart LR
    subgraph RuntimeLibs["Node.js core modules, provided by the runtime"]
        HTTPM["node:http"]
        TESTM["node:test"]
        ASSERTM["node:assert"]
        NETM["node:net"]
        PATHM["node:path"]
        CPM["node:child_process"]
    end

    subgraph Modules["Project modules"]
        SRVFILE["src/server.js"]
        TESTFILE["test/server.test.js"]
    end

    SRVFILE --> HTTPM
    TESTFILE --> TESTM
    TESTFILE --> ASSERTM
    TESTFILE --> HTTPM
    TESTFILE --> NETM
    TESTFILE --> PATHM
    TESTFILE --> CPM
    TESTFILE --> SRVFILE
```

### 3.2.3 Supporting Libraries Deliberately Absent

Each capability a typical service would satisfy with a library is satisfied here by core code or by the runtime, and no library for it exists:

| Common library category | Status | Evidence |
| --- | --- | --- |
| HTTP framework or router (Express, Fastify, Koa) | Absent; routing is one comparison, `path !== '/'` | `src/server.js:263-267` |
| Middleware, body parsing, cookies, sessions | Absent; bodies are drained and discarded with `req.resume()` | `src/server.js:258` |
| Validation / schema library | Absent; the only validation is a trim, a code-point count and a port regex | `src/server.js:109-124`, `src/server.js:315` |
| Logging library | Absent; two hand-written functions write to `console.error` | `src/server.js:179-183` |
| Serialization / templating | Absent; every body is a fixed literal or one string concatenation | `src/server.js:46-52`, `src/server.js:123` |
| Test framework or assertion library (Jest, Mocha, Chai) | Absent; `node:test` and `node:assert` are used | `test/server.test.js:22-23` |
| Env-var loader (dotenv) | Absent; `process.env.PORT` is read directly | `src/server.js:323` |
| Lint, format, or type tools (ESLint, Prettier, TypeScript) | Absent; no configuration file for any of them exists | Search of the ten tracked files |
| Build or bundler toolchain (webpack, Babel, Rollup, `tsconfig.json`) | Absent; no build step exists | `blitzy/documentation/Project Guide.md` §9 |

### 3.2.4 Compatibility Requirements

| Requirement | Constraint | Evidence |
| --- | --- | --- |
| Node.js runtime | `>=20`. Below 20 the declared engines range fails and the suite's runner features are unsupported | `package.json:8`, `package-lock.json:11-13` |
| Node.js tested releases | 20.20.2 and 22.23.3 verified by the project; 22.23.5 verified in this checkout | `blitzy/documentation/Project Guide.md` §3, §9 |
| Recommended release | A maintained LTS (22, supported to 2027-04-30, or 24, to 2028-04-30), because Node 20 reached end of life on 2026-04-30 | `README.md:12-14` |
| npm | The npm bundled with Node.js; it must read and preserve `lockfileVersion` 3, which npm 9 and later write by default and npm 7 and later read. The verified toolchain used npm 10.8.2; this checkout uses npm 11.21.3 | `package-lock.json:4`, `package.json:8`, `blitzy/documentation/Project Guide.md` §3 |
| Native addons / compiler toolchain | None. No module compiles C++, so no `node-gyp`, Python build dependency or C++ compiler is needed on a host | Single `node:` import in `src/server.js:32` |
| Install-time side effects | None. No `postinstall` script, no peer dependencies and nothing to download, so `npm ci --offline` succeeds and creates no `node_modules` | `package.json:9-11`, `blitzy/documentation/Project Guide.md` §9 |
| Operating systems | macOS, Linux, Windows 10/11 by design; only macOS arm64 executed | `README.md:10`, `blitzy/documentation/Project Guide.md` §5.2 row 7 |
| TCP/IP stack and runtime limits | The service inherits the 16 KiB request-head limit, the 300-second `requestTimeout` and the 5-second keep-alive timeout from Node defaults | `README.md:271-275`, `blitzy/documentation/Project Guide.md` §6 risk 6 |

Because every library is a runtime built-in, there is no version-skew surface between libraries: the only compatibility axis is the Node.js release line, and the only documented break risk is the end-of-life status of the declared minimum (`blitzy/documentation/Project Guide.md` §6 risk 1).

### 3.2.5 Justification for the Framework Choice

- **The required contract is small enough to write directly.** One route, five fixed bodies, six status outcomes and a fixed header set (`src/server.js:46-52`, `src/server.js:126-135`). A framework would add a middleware lifecycle and a response abstraction without removing any of that logic.
- **Zero dependencies is a stated property, not an accident.** The project's package gate asserts that `npm ci --offline` downloads nothing, that the lockfile is byte-identical afterwards, and that `npm pkg get` prints empty dependency maps (`blitzy/documentation/Project Guide.md` §9). Adopting Express or any other package would break a verified requirement, so a framework would be a contract change rather than routine maintenance.
- **The framework-level behaviours the service needs are the ones Node already provides.** `HEAD` body suppression, keep-alive, request-head limits, `CONNECT` socket hand-off and native parser rejections are all runtime features a framework would either re-expose or override (`README.md:271-275`, `README.md:314-322`, `src/server.js:302`).
- **Failure modes stay in one file.** With no framework, the complete request path spans 48 lines (`src/server.js:252-299`) and the complete socket path 37 lines (`src/server.js:196-232`), which is what makes the 97.26% line-coverage figure meaningful and a full security review of the surface feasible.
- **No framework means no framework upgrade obligation.** The only maintenance trigger in the dependency dimension is the Node.js release line (`blitzy/documentation/Project Guide.md` §6 risk 1); there is no third-party advisory, breaking-change or plugin-compatibility burden.


## 3.3 Open Source Dependencies

The system declares zero open-source package dependencies at both the runtime and development level. Both dependency maps are literally empty objects, and the lockfile contains no resolved package — a fact that is verifiable structure by structure rather than inferred from a manifest field.

### 3.3.1 Package Registry and Manifests

| Attribute | Value | Evidence |
| --- | --- | --- |
| Package identity | `hello-service`, version `1.0.0`, private | `package.json:2-5` |
| Registry | The npm public registry, as the default for npm — but no package is ever fetched from it, because no dependency exists | `package.json:10-11`, `package-lock.json:6-15` |
| Publishable | No. `"private": true` makes npm refuse to publish the package | `package.json:5` |
| Manifest | `package.json`, 12 lines: identity, `type`, `main`, `engines`, two `scripts`, two empty dependency maps | `package.json` |
| Lockfile | `package-lock.json`, 16 lines: `lockfileVersion` 3, `requires: true`, exactly one `packages` entry | `package-lock.json` |
| Lockfile format provenance | `lockfileVersion` 3 is the format npm 9 and later write by default and npm 7 and later read; the verified toolchain used npm 10.8.2, this checkout npm 11.21.3 | `package-lock.json:4`, `blitzy/documentation/Project Guide.md` §3 |
| Other dependency manifests | None. There is no `requirements.txt`, `pyproject.toml`, `Gemfile`, `pom.xml`, `go.mod`, `Cargo.toml` or equivalent anywhere in the tree | Search of the ten tracked files |

### 3.3.2 Direct Dependencies: Zero

```json
"dependencies": {},
"devDependencies": {}
```

Both maps are present as empty objects (`package.json:10-11`), which is stronger than omission: an empty map states that the package intentionally has no dependencies. The lockfile confirms it from the resolver's side:

- The only key in `packages` is `""`, the root package itself, repeating `name`, `version`, an empty `devDependencies` object and `engines.node` (`package-lock.json:6-15`).
- There is no `node_modules/...` key of any kind, so nothing is installed.
- There is no `resolved` URL, `version` range or `integrity` hash for any entry, because there is no entry to resolve.

Consequences that the project verifies rather than assumes:

| Property | Verified behaviour | Evidence |
| --- | --- | --- |
| Offline, side-effect-free install | `npm ci --offline` exits 0 and creates no `node_modules` directory | `README.md:30-31`, `blitzy/documentation/Project Guide.md` §9 |
| Lockfile stability | `git diff --exit-code package-lock.json` exits 0 after install, so the lockfile is byte-identical | `blitzy/documentation/Project Guide.md` §9 |
| Manifest readability | `npm pkg get engines.node type dependencies devDependencies` prints `">=20"`, `"commonjs"`, `{}` and `{}` | `blitzy/documentation/Project Guide.md` §9 |

### 3.3.3 Transitive Dependency Tree: Empty

The transitive set is empty by construction, and the lockfile proves it: a tree with any transitive package would carry a `node_modules/<name>` entry with a resolved URL and integrity hash, and this lockfile carries none. Two further properties follow, each testable from the checkout alone:

- **No install scripts run.** No package means no `postinstall`, `preinstall` or `install` lifecycle script can execute on a developer or build machine.
- **No peer or optional dependency resolution.** Nothing to resolve, so a fresh install produces the same result on every host and every npm version that reads `lockfileVersion` 3.

The project's own package gate treats this as a requirement rather than a side effect: the empty dependency maps are asserted with `npm pkg get`, and the guide lists "no third-party packages" among the system prerequisites (`blitzy/documentation/Project Guide.md` §9).

### 3.3.4 Open-Source Components Actually Retained

Nothing is vendored into the repository, and no package is installed into it. The open-source components the running system relies on are supplied by the host environment:

| Component | Licence and supplier | How the system depends on it | Evidence |
| --- | --- | --- | --- |
| Node.js runtime (20+) | MIT, OpenJS Foundation | Supplies the HTTP server, module loader, globals and the test runner and assertions the suite uses | `package.json:8`, `src/server.js:32`, `test/server.test.js:22-27` |
| npm CLI | Artistic License 2.0, ships with Node.js | The only tool the two scripts are invoked through; performs no network fetch for this package | `package.json:9`, `README.md:8` |
| `curl` (or `curl.exe` on Windows) | Host-provided | Documented for manual verification only; never called by any code | `README.md:96-113`, `blitzy/documentation/Project Guide.md` §9 |
| `nc` (optional) | Host-provided | Documented for raw `CONNECT` probes only | `blitzy/documentation/Project Guide.md` §9 |
| Mermaid | Rendered by the document viewer | Renders the status charts in the project guide; no runtime dependency | `blitzy/documentation/Project Guide.md` |

Two tracked Python files exist (`submod.py`, `test/main.py`) but import nothing and are loaded by nothing, so they introduce no dependency and no interpreter requirement. `SubMod121426` (one byte) and `test/README.md` (seven bytes, a single heading) carry no code.

### 3.3.5 Supply-Chain Security and Maintenance Implications

- **No third-party advisory surface.** With no installed package, no CVE in an npm dependency can affect the service. The project guide's risk register contains no third-party package risk; its top security risk is the runtime line itself — Node.js 20 reached end of life on 2026-04-30 while `engines` still admits it (`blitzy/documentation/Project Guide.md` §6 risk 1, `README.md:12-14`).
- **No licence-review burden.** No third-party licence text, NOTICE file or attribution obligation is created by the dependencies, because there are none.
- **Publication is blocked by design.** `"private": true` prevents an accidental `npm publish`, so the package cannot enter a registry and cannot be consumed as a transitive dependency by another project (`package.json:5`).
- **An added dependency would be a contract change.** The zero-dependency posture is asserted by the package gate, so introducing any package turns routine maintenance into a requirement change that must update `package.json`, the lockfile, the gate and the README together (`blitzy/documentation/Project Guide.md` §9, `README.md:8-9`).
- **The residual risk sits in the host runtime.** Because the dependency dimension is empty, patching obligation shifts entirely to keeping the Node.js installation on a maintained release — the decision the guide schedules as a one-hour task (§2.2).


## 3.4 Third-Party Services

The system integrates with no third-party service. It makes no outbound network call of any kind, holds no credential, and emits no telemetry to an external collector. Its only integration surface is inbound plain HTTP/1.1 on one port. The default-stack services — Auth0 for authentication, AWS for cloud hosting, LangChain for AI — have no counterpart anywhere in the checkout, which a text search of all ten tracked files confirms.

### 3.4.1 External APIs and Integrations

| Candidate integration | Status | Evidence |
| --- | --- | --- |
| Outbound HTTP/HTTPS client calls | None. `node:http` is imported only for `createServer` and `STATUS_CODES`; no `http.request`, `https.request`, `fetch` or agent usage exists | `src/server.js:32`, `src/server.js:187`, `src/server.js:301` |
| DNS or service discovery | None. The tests address `127.0.0.1` explicitly to avoid DNS entirely | `test/server.test.js:34-38` |
| Webhooks, callbacks, queues, event buses | None | Search of `src/` and `test/` for outbound or broker vocabulary |
| Cloud provider SDK (AWS or other) | None. "AWS" appears in the repository only inside a negative sentence in the project guide: "No database, cache, Docker, credentials or network access is needed" | `blitzy/documentation/Project Guide.md` §9 |
| AI or LLM service (LangChain or other) | None | Search of the ten tracked files |
| npm registry | Consulted only by npm itself, and only in the sense that no package is requested: `npm ci --offline` completes without network access | `README.md:30-31`, `blitzy/documentation/Project Guide.md` §9 |

```mermaid
flowchart LR
    Client["HTTP client<br/>curl, browser, node:test"] -->|"inbound plain HTTP/1.1 on PORT"| Svc["hello-service process<br/>src/server.js"]
    Svc -. "no outbound call is made" .-> Absent["No identity provider<br/>No cloud API<br/>No monitoring backend<br/>No datastore<br/>No downstream service"]
```

### 3.4.2 Authentication and Identity Services

No authentication or authorization mechanism exists, and no identity provider is integrated:

- No `Authorization` header is read, no token, session, cookie, API key or credential is handled anywhere in `src/` (`src/server.js` has one import and no credential reference).
- No Auth0, OIDC, OAuth, SAML or JWT library or endpoint appears in the tree; `Auth0`, `OIDC`, `OAuth` and `JWT` match no file.
- Every request that reaches the port is served identically, regardless of origin — the service cannot distinguish callers (`src/server.js:252-299`).

Access control is therefore explicitly a network-layer responsibility. The project guide records this as an accepted risk: if the service is ever exposed beyond a trusted network, a fronting proxy must supply authentication, TLS termination and rate limiting (§6 risks 3 and 6).

### 3.4.3 Monitoring and Observability Services

No monitoring, logging or tracing service is integrated, and no agent or SDK for one exists:

| Observability capability | What exists instead | Evidence |
| --- | --- | --- |
| Application performance monitoring / tracing | Nothing. No `trace`, `span`, `metrics` or instrumentation import | Search of `src/` and `test/` |
| Log aggregation or shipping | Nothing. Diagnostics go to the process's own `stderr` via `console.error` | `src/server.js:179-183` |
| Structured logging | Nothing. One line per fault, built from a stage label, a fixed error-class label and an allow-listed Node error code | `src/server.js:286`, `src/server.js:152-183` |
| Metrics or counters | Nothing. No counter, histogram or exporter exists | Search of `src/` |
| Health or readiness endpoint | Nothing. The only route is `/`; a probe to `/healthz` would receive `404 Not found.` | `src/server.js:263-267` |
| Alerting | Nothing; no integration of any kind | — |

The operator's only runtime signal is one stdout line at start-up — `Listening on http://localhost:<port>` — and, on a fault, at most one stderr line that deliberately carries no request data (`src/server.js:355`, `src/server.js:178-183`). The guide notes this trade-off explicitly: literal-only logs keep request data out of `stderr` at the cost of needing a local reproduction to diagnose a real fault (§6 risk 7).

### 3.4.4 Cloud Services and Hosting

No cloud service, infrastructure provider or hosting platform is referenced in code or configuration:

- No Terraform, CloudFormation, Pulumi, CDK or Kubernetes manifest exists; `Terraform` matches no file in the tree.
- No Dockerfile, container image reference or compose file exists; `Docker` appears only inside the project guide's negative prerequisites sentence.
- No environment-specific configuration file, secret store reference or `.env` file exists; the only configuration input is the `PORT` environment variable (`src/server.js:323`).
- No serverless handler, platform adapter or managed-runtime descriptor exists.

The deployment unit is therefore a single operating-system process started with `npm start`, which runs `node src/server.js` and listens on every network interface (`package.json:9`, `src/server.js:351-356`). The guide states the intended target as a local, single-user service and lists only a host with Node.js and its bundled npm as prerequisite (§9); anywhere TLS, authentication, body-size caps or rate limiting are needed, the guide points to a fronting proxy the repository does not contain (§6 risks 3 and 6).

### 3.4.5 Integration Requirements Imposed on Operators

| Requirement | Detail | Evidence |
| --- | --- | --- |
| Inbound TCP port | One port, from `PORT`, default 3000; `0` lets the operating system choose, and the bound port is printed at start-up | `src/server.js:307-329`, `src/server.js:354-356` |
| Bind address | The unspecified address — dual-stack `::` or `0.0.0.0` — because `listen()` is called without a host argument, so the service is reachable from the local network and Windows may show a firewall prompt | `src/server.js:351-354`, `README.md:48-49`, `README.md:359-362` |
| Protocol | Plain HTTP/1.1 only. No TLS, HTTP/2, WebSocket or upgrade handling exists | `README.md:268-275`, search of `src/` for `https`, `http2`, `zlib` |
| Client allowance | Any client that can open a TCP connection: `curl`, a browser, or another Node process | `README.md:96-113`, `test/server.test.js:34-38` |
| Outbound egress | None required. The service and its suite work with no network access at all | `README.md:8-9`, `blitzy/documentation/Project Guide.md` §9 |
| Credentials | None to provision, rotate or store | `src/server.js:323` is the only environment read |
| Runtime prerequisites | Node.js 20 or later with its bundled npm; nothing else | `README.md:8-9`, `package.json:8` |


## 3.5 Databases &amp; Storage

The system has no database, no cache, no file store and no persistence layer of any kind. Its entire runtime data set consists of immutable constants compiled into one module and a single environment variable read once at start-up. Nothing the service handles is written to disk, and no state survives a restart or crosses a request boundary.

### 3.5.1 Primary and Secondary Databases

None. Both categories are empty:

| Database category | Status | Evidence |
| --- | --- | --- |
| Relational database (PostgreSQL, MySQL, SQLite) | None. No driver import, no connection string, no SQL text, no schema or migration file | Single import in `src/server.js:32`; no other file in `src/` |
| Document database (MongoDB or other) | None. `MongoDB` matches no file in the tree | Search of the ten tracked files |
| Key-value store (Redis, Memcached) | None | Search of the ten tracked files |
| Embedded or in-process store | None. No `node:fs`, no LevelDB, no SQLite binding | `src/server.js` has exactly one import |
| ORM, query builder or migration tool | None. No Prisma, Sequelize, Knex or equivalent | No configuration file and no dependency entry |
| Connection pooling / retry logic | None, because there is no connection | Search of `src/` |

The absence is structural rather than incidental: the service's only import is `node:http`, so no code path can reach a data store even in principle (`src/server.js:32`).

### 3.5.2 Data Persistence Strategy

There is no persistence strategy. Every datum has a bounded lifetime inside a single process:

| Data element | Where it lives | Lifetime | Persisted? |
| --- | --- | --- | --- |
| The `name` query value | A local variable in `greet` and the request handler | The duration of one request, then eligible for garbage collection | No — never buffered to disk, never logged (`src/server.js:109-124`, `src/server.js:281`) |
| Request body content | Discarded chunk by chunk via `req.resume()` | Until the socket finishes sending it | No — never buffered, never inspected (`src/server.js:258`) |
| The five response bodies | A frozen module-level `MESSAGES` table | The life of the process, re-created on each start | No — they are source literals (`src/server.js:46-52`) |
| Error-label and error-code tables | Frozen module-level arrays | The life of the process | No — source literals (`src/server.js:59-86`) |
| Configuration (`PORT`) | `process.env.PORT`, read once into a numeric constant | The life of the process | No — supplied by the caller's environment (`src/server.js:323-329`) |
| Listening state | The `http.Server` instance | The life of the process | No — re-created by each `createServer()` call (`src/server.js:248-304`) |

```mermaid
flowchart LR
    Req["Request<br/>GET /?name=Ada"] --> Parse["splitTarget + URLSearchParams<br/>value held in memory"]
    Parse --> Policy["greet: trim, count, choose body"]
    Policy --> Write["send: headers + body to socket"]
    Write --> Gone["No store, no file write,<br/>no log line, no cache entry"]
    Body["Request body"] --> Drain["req.resume: drained and discarded"]
    Drain --> Gone
```

Three consequences follow directly, and the project relies on each:

- **No retention, deletion or disclosure obligation.** Nothing to export, purge or back up, because nothing is recorded. The README states the guarantee plainly: the service "stores nothing between requests and records nothing about who is greeted" (`README.md:324-325`).
- **No migration, schema-evolution or seed step.** Install is `npm install`, which downloads nothing, and run is `npm start`; a fresh host needs no data preparation (`README.md:22-31`).
- **Restart safety.** Any number of instances can run side by side with no coordination, since they share no state; only the port must differ (`src/server.js:234-246`, `blitzy/documentation/Project Guide.md` §8).

### 3.5.3 Caching

No caching layer, client cache directive or response cache is implemented:

| Caching mechanism | Status | Evidence |
| --- | --- | --- |
| In-memory cache (LRU, Map store, TTL store) | None. Module scope holds only frozen constants and function declarations | `src/server.js:28-29`, `src/server.js:34-86` |
| External cache (Redis, Memcached, CDN) | None | Search of the ten tracked files |
| HTTP caching headers (`Cache-Control`, `ETag`, `Last-Modified`, `Expires`) | None emitted. The generated header set is exactly `Content-Type`, `Content-Length`, `X-Content-Type-Options`, plus `Allow` on 405 and `Connection: close` on raw `CONNECT` replies | `src/server.js:126-135`, `src/server.js:186-193` |
| Client-side caching semantics | Undefined by the service; behaviour is whatever the client chooses in the absence of directives | `src/server.js:126-135` |

The only reuse in the system is not caching in the data sense: Node's module cache keeps the single loaded module in memory, and HTTP keep-alive reuses sockets with a 5-second idle timeout (`README.md:271-275`). Because the response for a given query is deterministic and constant, the absence of cache headers costs nothing in correctness — the same request always yields the same body, which clients may cache at their own discretion.

### 3.5.4 Storage Services and File Artifacts

No object storage, block storage, shared filesystem or backup target is used, and the service never opens a file:

- No `node:fs` import exists in either source file, so no code path can read or write a path (`src/server.js:32`, `test/server.test.js:22-29`).
- No S3, GCS, Azure Blob, NFS or volume mount is referenced anywhere.
- The files in the checkout are source, configuration and documentation only: `src/server.js`, `test/server.test.js`, `package.json`, `package-lock.json`, `README.md`, `blitzy/documentation/Project Guide.md`, plus the four unused artifacts (`submod.py`, `test/main.py`, `test/README.md`, `SubMod121426`).
- The one file npm may rewrite is `package-lock.json`, and the project verifies that it does not change: `git diff --exit-code package-lock.json` exits 0 after install (`blitzy/documentation/Project Guide.md` §9). That write is npm's, not the service's.

The only documented file interaction belongs to the operator, not the code: the guide suggests starting the service in the background with `npm start > server.log 2>&1 &`, which redirects the process's own stdout and stderr to a file the shell creates (`blitzy/documentation/Project Guide.md` §9). Log retention in that arrangement is a host-level concern with no support in the codebase, and the log lines contain no request data by design (`src/server.js:152-183`).

### 3.5.5 Configuration as the Only Durable Input

`PORT` is the single configuration value and the single piece of state supplied from outside the process:

- Read exactly once at start-up from `process.env.PORT` (`src/server.js:323`).
- Trimmed, then accepted only when it is a run of digits whose numeric value is at most 65535; unset or blank means 3000, and `0` means the operating system chooses (`src/server.js:307-319`).
- An invalid value writes a message to `stderr`, sets `process.exitCode = 1` and returns without listening, so a misconfigured process fails rather than falling back silently (`src/server.js:325-329`).
- It is never written back or persisted; each start reads whatever the environment provides (`README.md:83-86`).

### 3.5.6 Operational Implications of the No-Storage Design

| Operational concern | Consequence | Evidence |
| --- | --- | --- |
| Backup and restore | Not applicable; there is no data to back up | No persistence path in `src/` |
| Disaster recovery | A restart is the whole recovery procedure | `README.md:33-46` |
| Data retention / privacy review | No request data at rest, so no retention schedule or deletion workflow is required | `src/server.js:28-29`, `README.md:324-325` |
| Horizontal scaling | Unconstrained by shared state; independent instances only need distinct ports | `src/server.js:234-246` |
| Storage capacity planning | Only the host's memory, holding one 365-line module and per-request strings | `src/server.js` is the whole runtime image of the service |
| Body-size exposure | Bodies are drained rather than stored, so memory plateaus instead of growing with upload size; the project measured a plateau near 136 MiB under multi-gigabyte uploads | `src/server.js:258`, `blitzy/documentation/Project Guide.md` §4, §6 risk 6 |
| Audit trail | None exists; the service keeps no record of requests served | Search of `src/` for logging beyond `stderr` faults |


## 3.6 Development &amp; Deployment

Development and deployment are deliberately minimal: one runtime, two npm scripts, no build step, no container, no pipeline configuration. Every command that constitutes the development workflow is written in `blitzy/documentation/Project Guide.md` §9 and mirrored in `README.md`; nothing runs automatically on commit, and the deployment procedure is starting one process.

### 3.6.1 Development Tools

| Tool | Version | Role | Evidence |
| --- | --- | --- | --- |
| Node.js | `>=20` declared; 20.20.2, 22.23.3 and 22.23.5 exercised; 22 or 24 LTS recommended | Runs the service, the test suite, the syntax check and the coverage run | `package.json:8`, `README.md:12-14`, `blitzy/documentation/Project Guide.md` §3, §9 |
| npm (bundled with Node.js) | 10.8.2 in the recorded verification, 11.21.3 in this checkout | The install and script interface; writes `lockfileVersion` 3 | `package.json:9`, `package-lock.json:4`, `blitzy/documentation/Project Guide.md` §9 |
| `node --test` | Part of the runtime | The entire test runner; no test framework is installed | `package.json:9`, `test/server.test.js:22` |
| `node --check` | Part of the runtime | Per-file syntax gate; the only static check the project prescribes, and it must be run once per file because it reads only its first argument | `blitzy/documentation/Project Guide.md` §9 |
| `--experimental-test-coverage` | Part of the runtime | In-process coverage, which produced 97.26% lines, 92.86% branches, 82.35% functions for `src/server.js` | `blitzy/documentation/Project Guide.md` §3, §9 |
| `curl` / `curl.exe` | Host-provided | Manual request verification, including the README's `-i` header checks | `README.md:96-113`, `README.md:151-264` |
| `nc` (optional) | Host-provided | Raw-socket probes, including the manual `CONNECT` lifetime check | `blitzy/documentation/Project Guide.md` §3, §9 |
| A browser | Host-provided | Rendering check for the header guarantee; Chrome was used in the recorded walkthrough | `blitzy/documentation/Project Guide.md` §4 |

Deliberately absent from the toolchain: no linter, formatter, type checker, bundler, transpiler, test framework, coverage service, pre-commit hook, editor configuration or container runtime configuration file exists in the tree. Style is held by convention plus `node --check` and `npm test` (`blitzy/documentation/Project Guide.md` §5.2 row 16 area — maintenance requirements).

### 3.6.2 Build System

There is no build. The npm script interface is the whole build system:

| Script | Command | Effect | Evidence |
| --- | --- | --- | --- |
| `start` | `node src/server.js` | Runs the service; prints `Listening on http://localhost:<port>` | `package.json:9`, `src/server.js:354-356` |
| `test` | `node --test test/server.test.js` | Runs the 20-test suite; expects `tests 20`, `pass 20`, `fail 0`, exit 0 in about one second | `package.json:9`, `README.md:121-131` |

Installation is part of the build gate even though it downloads nothing: `npm ci --offline --no-audit --no-fund` must exit 0, create no `node_modules` directory and leave `package-lock.json` byte-identical (`git diff --exit-code package-lock.json`), and `npm pkg get engines.node type dependencies devDependencies` must print `">=20"`, `"commonjs"`, `{}` and `{}` (`blitzy/documentation/Project Guide.md` §9). The checked-in JavaScript is the deployed artifact, so a build step could add nothing but risk.

### 3.6.3 Containerization

No containerization exists: there is no `Dockerfile`, `.dockerignore`, `docker-compose.yml`, Kubernetes manifest or image reference anywhere in the repository, and `Docker` appears in the tree only inside the project guide's statement that no Docker is needed (`blitzy/documentation/Project Guide.md` §9). The deployment unit is an operating-system process, and the runtime requirement is satisfied by installing Node.js 20 or later on the host (`README.md:8-9`).

The design is nonetheless container-friendly without modification, because it carries no state, writes no files, opens no outbound connections and reads a single environment variable (`PORT`). Any image would need only a Node.js base and the four service files; the repository supplies no such image definition.

### 3.6.4 Continuous Integration and Delivery

No CI/CD configuration exists: no `.github/` directory, no workflow YAML, and no other pipeline descriptor anywhere in the tree, so nothing runs on push, pull request or tag. The quality gate is the documented manual sequence, which is exactly the set of checks a pipeline would run:

```mermaid
flowchart TD
    A["Checkout"] --> B["npm ci --offline --no-audit --no-fund<br/>downloads nothing, no node_modules"]
    B --> C["git diff --exit-code package-lock.json<br/>lockfile byte-identical"]
    C --> D["npm pkg get engines.node type dependencies devDependencies<br/>&gt;=20, commonjs, empty maps"]
    D --> E["node --check src/server.js<br/>node --check test/server.test.js"]
    E --> F["npm test<br/>tests 20, pass 20, fail 0, exit 0"]
    F --> G["Optional: node --test --experimental-test-coverage"]
    G --> H["npm start<br/>node src/server.js on PORT"]
```

`CI=true` is recommended when scripting npm so nothing prompts (`blitzy/documentation/Project Guide.md` §9) — the only CI-related setting the repository mentions. Because the suite binds only OS-assigned ports on `127.0.0.1`, needs no network, DNS or free fixed port, and exits on its own in about a second (`README.md:121-131`, `test/server.test.js:10-11`), it can run as a gate in any environment without special preparation. The project guide records no artefact registry, release pipeline or deployment automation, and `"private": true` rules out publishing to a registry (`package.json:5`).

### 3.6.5 Deployment Model and Runtime Configuration

| Aspect | Delivered behaviour | Evidence |
| --- | --- | --- |
| Deployment unit | One process, produced by `npm start` → `node src/server.js` | `package.json:9`, `src/server.js:361-363` |
| Process lifecycle | Foreground until interrupted (Ctrl+C); the guide also documents backgrounding with `npm start > server.log 2>&1 &`, noting the pid and stopping it with `kill` | `README.md:46`, `blitzy/documentation/Project Guide.md` §9 |
| Signal handling | None. No `process.on` handler for `SIGTERM` or `SIGINT` exists, so shutdown relies on default behaviour; a `SIGTERM` sent to npm also stops its Node child | Search of `src/`; `blitzy/documentation/Project Guide.md` §9 |
| Network binding | `listen(port)` with no host argument, so the unspecified address (dual-stack `::` or `0.0.0.0`); reachable from the local network and may trigger a Windows firewall prompt | `src/server.js:351-356`, `README.md:48-49`, `README.md:359-362` |
| Port selection | `PORT` default 3000, `0` for an OS-assigned port, printed once bound | `src/server.js:307-329`, `src/server.js:354-356` |
| Failure behaviour | Invalid `PORT`, port in use, or another bind failure: exact message on `stderr` and exit code 1 without listening. Failures set `process.exitCode = 1` rather than calling `process.exit`, so pending `stderr` is not truncated | `src/server.js:325-345`, `README.md:327-357` |
| Post-start errors | Logged and the server keeps serving; the `error` listener exists so an event without a handler cannot end the process | `src/server.js:333-349` |
| Transport security | None. Plain HTTP/1.1 only; TLS must be terminated upstream | `README.md:268-275`, search of `src/` for `https` |
| Configuration management | One environment variable, no config file, no secret, no feature flag | `src/server.js:323` |
| Scaling | Independent instances, each with its own port and no shared state | `src/server.js:234-246` |
| Pre-release verification | `npm test` plus the README's seven success criteria on each target OS; Windows and Linux remain unexecuted | `blitzy/documentation/Project Guide.md` §2.2, §5.2 row 7 |

### 3.6.6 Environment Requirements

| Requirement | Value | Evidence |
| --- | --- | --- |
| Runtime | Node.js 20 or later with its bundled npm | `package.json:8`, `README.md:8-9` |
| Recommended runtime for long-lived hosts | A maintained LTS: Node.js 22 (supported to 2027-04-30) or 24 (to 2028-04-30) | `README.md:12-14` |
| Operating systems | macOS, Linux, Windows 10/11; macOS arm64 verified, Windows and Linux unverified | `README.md:10`, `blitzy/documentation/Project Guide.md` §5.2 row 7 |
| Network access | None needed for install, test or run; only a free inbound port | `README.md:8-9`, `README.md:121-126` |
| Credentials, database, cache, container runtime | None | `blitzy/documentation/Project Guide.md` §9 |
| Disk | The repository files only; the service writes nothing | `src/server.js:32` is the only import |
| Shell | Any; the scripts contain no shell syntax and the README gives bash/zsh, cmd and PowerShell forms for the one variable it uses | `package.json:9`, `README.md:56-81` |

### 3.6.7 Deployment Tooling Explicitly Not Present

| Tool category | Status in the repository | Evidence |
| --- | --- | --- |
| Container build / orchestration (Docker, Compose, Kubernetes) | Absent | No `Dockerfile`, `*.yml`, or manifest; `Docker` only in the guide's negative prerequisites |
| Infrastructure as code (Terraform, CloudFormation, Pulumi, CDK) | Absent | `Terraform` matches no file; no `*.tf` exists |
| CI/CD platform configuration (GitHub Actions, GitLab CI, Jenkins, CircleCI) | Absent | No `.github/`, no `.gitlab-ci.yml`, no `Jenkinsfile` |
| Artefact registry or release automation | Absent, and publication is blocked by `"private": true` | `package.json:5` |
| Process supervisor or service descriptor (systemd unit, Procfile, Supervisord) | Absent | Ten tracked files; none is a service descriptor |
| Secret management | Absent and unnecessary; no credential exists | `src/server.js:323` is the only environment read |
| Monitoring or logging agent | Absent | `src/server.js:179-183` writes to the local `stderr` only |


## 3.7 References

All evidence below is drawn from the checked-out repository, with external sources listed separately for the two facts that cannot be established from the tree.

**Repository files**

- `package.json` — package identity (`hello-service` 1.0.0, `private: true`), CommonJS module type, `main` entry point, `engines.node` `>=20`, the `start` and `test` scripts, and both empty dependency maps.
- `package-lock.json` — `lockfileVersion` 3, `requires: true`, and a single root-only `packages` entry proving the dependency tree resolves nothing (no `node_modules` keys, no resolved URLs, versions or integrity hashes).
- `src/server.js` — the entire service: sole import `node:http`; frozen `MESSAGES`, `ERROR_LABELS` and `KNOWN_ERROR_CODES` tables; `greet`, `textHeaders`, `send`, `splitTarget`, `describeError`, `logSafely`, `rawResponse`, `rejectConnect`, `createServer`, `parsePort`, `start`; the `require.main === module` guard and the two-function export surface. Supplied every language, library and runtime claim in 3.1–3.6.
- `test/server.test.js` — the complete verification stack: `node:test`, `node:assert`, `node:http`, `node:net`, `node:path`, `node:child_process`; 20 top-level tests with 10-second timeouts; `t.after` cleanup; `t.mock.method` overrides; `spawn(process.execPath, ...)`; ASCII-only literal expectations; loopback-only, OS-assigned ports.
- `README.md` — Node.js 20+ requirement with bundled npm; Node 20 end of life 2026-04-30, Node 22 to 2027-04-30, Node 24 to 2028-04-30; macOS/Linux/Windows support claim; dependency-free install; per-shell `PORT` syntax; `npm test` expectations; the twelve-row response contract and header guarantees; troubleshooting messages.
- `blitzy/documentation/Project Guide.md` — technology versions (Appendix D), system prerequisites and toolchain commands (§9 and Appendix A), the package gate, `node --check` as the only static check, coverage figures (97.26% lines, 92.86% branches, 82.35% functions), verified Node/npm versions (20.20.2 with npm 10.8.2, and 22.23.3), port reference (Appendix B), environment variable reference (Appendix E), developer tools guide (Appendix F), the risk register (§6), cross-platform parity status (§5.2 row 7), and the statement that no database, cache, Docker, credentials or network access is needed.
- `submod.py` — five-line Python demo whose `print_hi` prints a hard-coded literal and ignores its parameter; not loaded by any entry point.
- `test/main.py` — five-line Python sample printing `Hello Blitzy`; not loaded by any entry point.
- `test/README.md` — seven-byte Markdown file whose only content is the heading `# sub_1`; no tooling or instructions.
- `SubMod121426` — one-byte root file containing `1`; carries no code or configuration.

**Repository folders**

- `src/` — a single child, `server.js`; no framework configuration, build file, manifest or dependency exists in the folder.
- `test/` — the suite plus the two non-test placeholder files above and no fixture or configuration data.
- `blitzy/` — documentation only, containing `blitzy/documentation/Project Guide.md`.

**External sources**

- [web] npm Docs, *package-lock.json — lockfileVersion* (CLI v9 and v12) — confirmed that `lockfileVersion` 3 is the format npm 9 and above write by default and that it is backwards compatible to npm 7, which underpins the npm compatibility requirement in 3.2.4 and 3.3.1. https://docs.npmjs.com/cli/v9/configuring-npm/package-lock-json
- [web] npm RFC 0043, *Add lockfile-version Config Flag* — established that npm 7 reads lockfile versions 1, 2 and 3, and that explicit v3 writing arrived with the `--lockfile-version` flag. https://github.com/npm/rfcs/blob/main/implemented/0043-lockfile-version-config.md
- [web] npm CLI CHANGELOG at v9.0.0 — confirmed "use v3 lockfiles by default" as an npm 9.0.0 change. https://raw.githubusercontent.com/npm/cli/v9.0.0/CHANGELOG.md
- [web] Node.js Release Working Group, *release schedule* — confirmed Node.js 20.x end of life 2026-04-30, 22.x to 2027-04-30 and 24.x to 2028-04-30, corroborating `README.md:12-14`. https://github.com/nodejs/release
- [web] endoflife.date, *Node.js end-of-life dates* — independent confirmation of the same Node.js support windows. https://endoflife.date/nodejs


# 4. Process Flowchart

## 4.1 System Workflows

`hello-service` executes exactly two runtime workflows — a request/response workflow on the `request` event and a socket-rejection workflow on the `connect` event — plus one process start-up workflow and one offline verification workflow. There is no scheduler, queue, worker, message broker, database or outbound client in the tree: `src/server.js:32` is the only import (`require('node:http')`), and no file in `src/` opens a filesystem handle, a socket to another host or a timer that outlives a socket. Every workflow below is therefore synchronous end-to-end inside one Node.js event-loop turn, and the only asynchrony in the service is the operating system's own I/O completion for the sockets it already owns.

### 4.1.1 Core Business Processes

Four end-to-end journeys exist in the delivered system. Each is fully determined by the request line (path, method, query) and the process environment variable `PORT`; nothing in a journey depends on an earlier request (`src/server.js:28-29`, `README.md:324-325`).

| Journey | Entry trigger | Terminal outcomes | Definition |
| --- | --- | --- | --- |
| J-1 Serve a greeting | `GET /` or `GET /?name=<value>` arrives on the listening socket | `200 Hello, world!`, `200 Hello, <name>!`, or `400 Name must be 50 characters or fewer.` | `handleRequest` → `greet` → `send` (`src/server.js:252-284`) |
| J-2 Reject an unsupported request | Any recognised method on another path, any non-`GET` on `/`, or any `CONNECT` target | `404 Not found.`, `405 Method not allowed.` with `Allow: GET`, or the raw `CONNECT` equivalents | Path check `src/server.js:263-267`, method check `:271-275`, `rejectConnect` `:196-232` |
| J-3 Start and stop the process | Operator runs `npm start` and later `Ctrl+C` | One stdout readiness line, then exit; or a stderr diagnostic and exit code 1 | `parsePort` and `start` (`src/server.js:307-357`), `package.json:9` |
| J-4 Verify the contract | Developer or CI runs `npm test` | `tests 20`, `pass 20`, `fail 0`, exit code 0 | `test/server.test.js`, `package.json:9` |

**J-1, the greeting journey, step by step.** The request head is parsed by Node's HTTP parser before any service code runs; the service then (1) drains any request body with `req.resume()` without buffering it (`src/server.js:258`), (2) splits the target at the first `?` into path and query with `splitTarget` (`:144-150`, called at `:260`), (3) rejects a path that is not exactly `/` with 404 (`:263-267`), (4) rejects any method other than `GET` with 405 and `Allow: GET` (`:271-275`), (5) reads the first `name` value with `new URLSearchParams(query).get('name')` (`:281`), (6) resolves the status and body through the pure `greet` function (`:109-124`), and (7) writes the response through `send`, which builds the three mandatory headers in `textHeaders` and performs one `writeHead` plus one `end` (`:127-141`). Decision points are exactly the 404, 405 and 400 checks plus the blank-name fallback; the precedence among them is fixed at 404 → 405 → 400 → 200 (`src/server.js:20`, `:262`).

**J-2, the rejection journey.** Three entry shapes converge on it. An unknown path is answered by `handleRequest` before the method is even inspected, so `POST /about` is 404 rather than 405 (`src/server.js:263-267`, `test/server.test.js:1053`). A non-`GET` on `/` is answered with 405 and the machine-readable `Allow: GET` header (`src/server.js:271-275`). `CONNECT` never reaches `handleRequest` at all: Node emits `connect` instead of `request`, and the dedicated `rejectConnect` listener answers 405 on `/` or 404 elsewhere from a hand-built raw HTTP/1.1 string, then half-closes the socket (`src/server.js:196-232`, `:302`). No journey in this shape ever opens a tunnel, so the service cannot act as a proxy or open relay (`test/server.test.js:1426-1442`).

**J-3, the lifecycle journey.** `npm start` runs `node src/server.js`, so `require.main === module` is true and `start()` runs (`src/server.js:361-363`). `parsePort` maps unset or blank `PORT` to 3000, trims surrounding whitespace, accepts digits only in the range 0–65535, and returns `null` for anything else (`:307-319`). A `null` result prints `Invalid PORT "<value>": expected a whole number from 0 to 65535.` and sets `process.exitCode = 1` without ever creating a socket (`:325-329`). Otherwise `createServer()` builds a fresh server, the `error` listener is attached, and `listen(port)` is called with no host argument so the unspecified address is bound on both IPv4 and IPv6 (`:351-356`). Success prints exactly one stdout line, `Listening on http://localhost:<boundPort>`; a bind failure prints one of two diagnostics and sets exit code 1 (`:333-349`). Shutdown is the operating system's default `SIGINT` termination — the service installs no signal handler and no graceful-drain routine, which is why `README.md:46` documents `Ctrl+C` as the stop action.

**J-4, the verification journey.** `npm test` runs `node --test test/server.test.js`. The 20 top-level tests execute one at a time, each booting its own in-process server through `createServer()` on `127.0.0.1` with an OS-assigned port, asserting literal expectations that are written out independently of the module under test, and releasing every resource through a per-test cleanup registry (`test/server.test.js:13-19`, `:88-96`, `:162-176`). Three lifecycle tests spawn the real entry point as a child process so exit codes and start-up messages are observed end to end (`:1378-1424`). A measured run in this checkout reported `tests 20`, `pass 20`, `fail 0` in 827.68 ms.

**High-level system workflow.** The diagram shows the two event lanes the process serves, the four journeys above, and where each error branch leaves the happy path.

```mermaid
flowchart TD
    subgraph Actors["Actors and toolchain"]
        A1(["Operator runs npm start"])
        A2(["Client sends an HTTP/1.1 request"])
        A3(["Developer runs npm test"])
    end

    subgraph Startup["Start-up workflow (J-3)"]
        S1["parsePort: read PORT once"]
        S2{"PORT is blank,<br/>unset or 0-65535?"}
        S3["stderr: Invalid PORT ...<br/>exit code 1"]
        S4["createServer: attach request<br/>and connect listeners"]
        S5{"listen(port) succeeded?"}
        S6["stderr: port in use or<br/>Could not start the server<br/>exit code 1"]
        S7["stdout: Listening on<br/>http://localhost:port"]
    end

    subgraph HttpLayer["Node.js http layer (node:http)"]
        H1["Parse request head<br/>max 16 KiB"]
        H2{"Parser error?"}
        H3["Native 400 or 431<br/>Connection: close only"]
        H4{"Event kind raised"}
    end

    subgraph ServiceHandlers["hello-service handlers"]
        P1["handleRequest: drain body,<br/>split target, 404, 405, greet"]
        P2["rejectConnect: raw 405 on /,<br/>404 elsewhere, half-close"]
        P3{"Handler threw?"}
        P4["500 Something went wrong.<br/>or destroy the connection"]
    end

    subgraph Observability["Operator console"]
        O1["stdout: one readiness line"]
        O2["stderr: one literal-only<br/>diagnostic per fault"]
    end

    A1 --> S1
    S1 --> S2
    S2 -- "no" --> S3
    S2 -- "yes" --> S4
    S4 --> S5
    S5 -- "no" --> S6
    S5 -- "yes" --> S7
    S7 --> O1
    S3 --> O2
    S6 --> O2
    A2 --> H1
    H1 --> H2
    H2 -- "yes" --> H3
    H2 -- "no" --> H4
    H4 -- "request" --> P1
    H4 -- "connect" --> P2
    P1 --> P3
    P2 --> P3
    P3 -- "no" --> A2
    P3 -- "yes" --> P4
    P4 --> O2
    P4 --> A2
    A3 --> H1
```

### 4.1.2 Integration Workflows

The service is an inbound-only HTTP endpoint. It makes no outbound connection, resolves no DNS name, and holds no integration credential, so the "integration" surface is the HTTP/1.1 wire protocol plus the three local streams the process already owns (`src/server.js:32`, `blitzy/documentation/Project Guide.md` §6 risk 3).

| Integration | Direction | Protocol and shape | Evidence |
| --- | --- | --- | --- |
| Client → service | Inbound | HTTP/1.1 over TCP on every interface at `PORT` (default 3000); one route `/`, one allowed method `GET`; no TLS, no authentication, no content negotiation | `src/server.js:351-356`, `README.md:48-49` |
| Service → client | Outbound (response only) | `text/plain; charset=utf-8`, `nosniff`, byte-exact `Content-Length`, no trailing newline; `Date`, `Connection`, `Keep-Alive` added by Node on every path except `CONNECT` | `src/server.js:127-141`, live probe of `GET /` |
| Service → operator console | Local streams | One stdout readiness line at start-up; one stderr diagnostic line per fault; no other output, ever | `src/server.js:179-183`, `:355`, `test/server.test.js:1200-1209` |
| npm → Node.js entry point | Toolchain | `npm start` → `node src/server.js`; `npm test` → `node --test test/server.test.js`; no shell syntax in either script | `package.json:9`, `test/server.test.js:546-549` |
| Test suite → service | Loopback, in-process and as a child process | `http.request` with `agent: false`, raw `node:net` sockets, and `spawn(process.execPath, [SERVER_PATH])` for the lifecycle cases | `test/server.test.js:195-219`, `:317-330`, `:545-616` |

**Data flow between systems.** For a greeting the data flow is a single hop in each direction and nothing is retained: bytes of the request head → Node's parser → `req.url`/`req.method` → `splitTarget` → `URLSearchParams` decoding → `greet` → a body string → `Buffer.byteLength` for the length → one `writeHead`/`end` pair → bytes on the socket. A request body flows the other way and is discarded chunk by chunk without ever being buffered (`src/server.js:258`). There is no second system to forward to, no queue to publish to, and no store to write to — the project guide records the same conclusion in its runtime validation section ("The service has no external integrations, no authentication and no UI beyond plain-text bodies").

**API interaction contract.** Consumers see exactly one endpoint and eleven documented request shapes (`README.md:277-289`). Versioning is absent by design: the package is `"private": true` at version `1.0.0`, there is no `/v1` prefix, no `Accept` handling and no content negotiation (`package.json:2-5`). Cache semantics are absent too — no `Cache-Control`, `ETag` or `Last-Modified` header is ever written, and the header set is limited to `textHeaders`' three plus `Allow` and the `Connection: close` used by the raw `CONNECT` replies.

**Event processing flows.** All integration is event-driven through Node's `EventEmitter`, and the service attaches a deliberately small set of listeners.

| Event | Registered by | Handler behaviour |
| --- | --- | --- |
| `request` | `http.createServer(handleRequest)` (`src/server.js:301`) | Drain, route, validate, respond; every throw is caught inside the handler |
| `connect` | `server.on('connect', rejectConnect)` (`:302`) | Raw 405/404, half-close, 5-second socket lifetime cap |
| `error` | `server.on('error', …)` in `start()` (`:333-349`) | Pre-listen: documented message plus exit code 1; post-listen: one `Server error:` line and the server keeps serving |
| socket `error`, `close` | Inside `rejectConnect` (`:199`, `:206`) | Destroy the socket on error; clear the lifetime timer on close |
| `clientError` | Not registered | Node's default handling answers the parser-level failures documented at `README.md:287` (native `400`, `431` with only `Connection: close`), which `test/server.test.js:1682-1688` observes |

**Batch processing sequences.** The service contains no batch job, scheduler or periodic task. The only batch-shaped sequences in the repository are the two npm commands, and both are short and offline:

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer or CI host
    participant Npm as npm CLI
    participant Node as Node.js runtime
    participant Child as Child process (node src/server.js)
    participant Svc as In-process server (createServer)

    Dev->>Npm: npm test
    Npm->>Node: node --test test/server.test.js
    Node->>Svc: createServer() then listen(0, 127.0.0.1) per test (T1-T13, T17-T20)
    Svc-->>Node: responses asserted against literal expectations
    Node->>Child: spawn(process.execPath, [SERVER_PATH], env PORT=...)
    Child-->>Node: stdout "Listening on http://localhost:port" (readiness line)
    Child-->>Node: exit code 1 with the documented stderr message (T15, T16)
    Node-->>Dev: tests 20, pass 20, fail 0, exit 0 (827.68 ms measured)
    Dev->>Npm: npm ci --offline
    Npm-->>Dev: no downloads, no node_modules, lockfile unchanged
```

The install step is genuinely empty — `dependencies` and `devDependencies` are both `{}` and `package-lock.json` holds one root entry — so the batch sequence has no network leg at all (`blitzy/documentation/Project Guide.md` §3 package gate).

### 4.1.3 Actors, System Boundaries and Touchpoints

| Actor or boundary | What it does in a workflow | What crosses the boundary | Evidence |
| --- | --- | --- | --- |
| Operator | Starts and stops the process, sets `PORT`, reads the console | `PORT` in, one stdout line and zero or more stderr lines out | `src/server.js:322-357`, `README.md:51-92` |
| HTTP client (curl, browser, test suite) | Sends the request and consumes the plain-text reply | Request head in; status line, headers and fixed body out | `README.md:151-264` |
| Node.js `http` server | Parses the head, raises `request`/`connect`, adds `Date`/`Connection`/`Keep-Alive`, suppresses the body for `HEAD` | Raw bytes ↔ `http.IncomingMessage` and `http.ServerResponse` | `src/server.js:301-303`, live probe |
| hello-service handlers | Apply routing, method, validation and framing policy | Only the values the handler computes; no shared state is read or written | `src/server.js:252-299`, `:196-232` |
| Console streams | Carry the readiness line and the literal-only diagnostics | Stage label plus error-class label plus allow-listed code | `src/server.js:179-183`, `:286` |
| Operating system | Assigns the port when `PORT=0`, enforces file-descriptor limits and delivers `SIGINT` | Socket handles; no file or database access exists | `src/server.js:354-356`, `README.md:83-86` |

Three boundaries are worth stating explicitly because no flowchart can show their absence. First, there is no data-store boundary: the only import is `node:http`, and `grunt`-free module scope holds constants, two frozen tables and function declarations (`src/server.js:28-29`). Second, there is no authentication or authorization boundary: every request that passes the path and method checks is served, and no credential, session, token or role concept appears anywhere in the checkout. Third, there is no build or deployment boundary inside the repository: no workflow file, container definition or bundler exists, so the workflows above run from source exactly as committed.

User touchpoints are equally narrow. A browser or curl sees only a plain-text body with no markup and no styling, and an echoed name is rendered as text because the response declares `text/plain; charset=utf-8` with `X-Content-Type-Options: nosniff` (`src/server.js:127-135`, `README.md:306-307`). An operator's only long-lived touchpoint is the console, which the service keeps deliberately poor in detail: diagnostics carry a stage label, a built-in class label and an allow-listed Node error code, and never a message, stack, `err.name` or request-derived value (`src/server.js:59-86`, `:152-176`).


## 4.2 Process Flowcharts

The seven flows below are the complete set of process flows in the delivered system: two process-level flows (`start`, and the offline verification run) and five request-or-connection-level flows that together cover every branch in `src/server.js`. Every diagram marks a start node, end nodes, process rectangles and decision diamonds, and every decision names the code line that implements it and the test that observes it. Where a decision has no error branch, the table says so rather than implying one.

### 4.2.1 Start-up and Port Selection Flow

Start point: the operator runs `npm start`, which executes `node src/server.js`. End points: a process listening on exactly one port, or a process that has printed one diagnostic and exited with code 1 without ever binding a socket.

```mermaid
flowchart TD
    Start([npm start]) --> ReadPort["start(): read process.env.PORT once"]
    ReadPort --> P1{"undefined, or blank<br/>after trim?"}
    P1 -- "yes" --> UseDefault["port = DEFAULT_PORT = 3000"]
    P1 -- "no" --> P2{"matches ^[0-9]+$ and<br/>value <= 65535?"}
    P2 -- "yes" --> UseParsed["port = Number(value)<br/>0 means the OS chooses"]
    P2 -- "no" --> Invalid["stderr: Invalid PORT with the raw<br/>value: expected a whole number<br/>from 0 to 65535."]
    Invalid --> ExitOne([Set process.exitCode = 1 and return<br/>no socket created])
    UseDefault --> Factory
    UseParsed --> Factory["createServer(): fresh http.Server<br/>request listener + connect listener"]
    Factory --> ErrHook["server.on('error') registered"]
    ErrHook --> Listen["server.listen(port) with no host<br/>binds every interface"]
    Listen --> Bind{"error event raised<br/>before listening?"}
    Bind -- "yes" --> Kind{"err.code equals<br/>EADDRINUSE?"}
    Kind -- "yes" --> InUse["stderr: Port port is already in use.<br/>Stop the other process or set PORT<br/>to a free port."]
    Kind -- "no" --> OtherFail["stderr: Could not start the server<br/>on port port: OS message"]
    InUse --> ExitTwo([Set process.exitCode = 1<br/>no listener])
    OtherFail --> ExitTwo
    Bind -- "no" --> Ready["stdout: Listening on<br/>http://localhost:boundPort"]
    Ready --> Serve["Serve request and connect events"]
    Serve --> RuntimeErr{"error event after<br/>listening began?"}
    RuntimeErr -- "yes" --> LogLine["stderr: Server error: class label<br/>plus allow-listed code"]
    LogLine --> Serve
    RuntimeErr -- "no" --> Serve
    Serve --> Stop([Ctrl+C: default SIGINT termination])
```

| Step | Implementation | Observable outcome |
| --- | --- | --- |
| Read `PORT` once | `process.env.PORT` at `src/server.js:323` | The value is never re-read while serving, so a shell change cannot affect a running process |
| Validate | `parsePort` `src/server.js:307-319`: `undefined` and `''` map to 3000; `trim()` then `/^[0-9]+$/` plus `Number(value) <= 65535` | `" 4000 "`, `"04000"` and `"0"` are accepted; `"abc"`, `"70000"`, `"-1"` and `"3000.5"` are rejected |
| Reject invalid input | `src/server.js:325-329` | Message `Invalid PORT "<value>": expected a whole number from 0 to 65535.`, empty stdout, exit code 1 (`test/server.test.js:1409-1424`) |
| Build the server | `createServer()` `src/server.js:248-304` | A fresh, not-yet-listening server with both listeners attached; no state is shared with any earlier instance |
| Bind | `server.listen(port, cb)` with no host argument `src/server.js:354` | Dual-stack bind, so `localhost` answers over IPv4 and IPv6 (`README.md:48-49`) |
| Pre-listen failure | `src/server.js:333-345` | `EADDRINUSE` message naming the port, or `Could not start the server on port <port>: <message>`; empty stdout, exit code 1 (`test/server.test.js:1393-1407`) |
| Readiness | `console.log` in the listen callback `src/server.js:355` | Exactly one line, `Listening on http://localhost:<boundPort>`; for `PORT=0` it names the port the OS assigned (`test/server.test.js:709-746`) |
| Post-listen failure | `src/server.js:346-349` | One `Server error: <label>` line, no exit: the listener keeps serving. No test covers this branch; it is in the uncovered set `341-342`, `346-348` recorded in `blitzy/documentation/Project Guide.md` §3 |
| Shutdown | No handler installed | `Ctrl+C` terminates the process; there is no graceful drain, so in-flight responses are abandoned with the process |

System boundary: the flow crosses from the shell into the Node.js process once, at `spawn`, and touches the operating system only through `listen()`. User touchpoint: the console, and for `PORT` the operator's shell environment. Related requirements: F-008-RQ-001 … F-008-RQ-006, F-009-RQ-002.

### 4.2.2 Request Ingestion and Body-Drain Flow

Start point: bytes arrive on a bound socket. End point: the handler has the path, query and method in hand and has begun discarding any request body, before any routing decision is taken. This ordering matters — draining precedes routing so that a 405 or 404 can be written while the client is still uploading (`src/server.js:256-260`).

```mermaid
flowchart TD
    subgraph ClientLane["Client lane"]
        CL1(["Send request head,<br/>then optional body"])
    end

    subgraph NodeLane["Node.js http parser lane"]
        N1["Read the head, bounded by<br/>http.maxHeaderSize = 16384 bytes"]
        N2{"Head complete and valid?"}
        N3["Native 400 or 431 reply with<br/>only Connection: close"]
        N4["Raise the request event<br/>with req and res"]
    end

    subgraph HandlerLane["hello-service handler lane"]
        H0["stage = 'routing'"]
        H1["req.resume(): discard body bytes<br/>chunk by chunk, never buffered"]
        H2["splitTarget(req.url): indexOf '?'<br/>then slice into path and query"]
        H3{"Routing decisions<br/>(see 4.2.3)"}
        H4(["Response written even while<br/>body bytes are still arriving"])
    end

    CL1 --> N1
    N1 --> N2
    N2 -- "no" --> N3
    N3 --> END1([Node closes the connection])
    N2 -- "yes" --> N4
    N4 --> H0
    H0 --> H1
    H1 --> H2
    H2 --> H3
    H3 --> H4
```

| Aspect | Behaviour | Evidence |
| --- | --- | --- |
| Head size limit | 16 384 bytes, enforced by Node before any listener runs; an oversized head gets Node's native `431` with only `Connection: close` | `http.maxHeaderSize` = 16384 (probed on Node v22.23.5), `README.md:273-274` |
| Unrecognised method token | Node's parser rejects it before the handler, so `FOO /` and lower-case `get /` get a native `400` with an empty body and no `textHeaders` | `test/server.test.js:1671-1691`, `README.md:287` |
| Body handling | `req.resume()` discards input without buffering; body contents are never parsed, validated or stored | `src/server.js:258`, F-010-RQ-001 |
| Target splitting | First `?` only, so `//about` stays a path and is not normalised to `/` as `new URL` would do | `src/server.js:143-150`, `test/server.test.js:1053` |
| Query decoding | `new URLSearchParams(query).get('name')` — lenient WHATWG decoding: `+` is a space, a malformed `%` stays literal, invalid UTF-8 becomes U+FFFD, and decoding never throws | `src/server.js:278-281`, `test/server.test.js:1144-1158` |
| Time bound | No body-size cap exists; the drain is bounded only by Node's `requestTimeout` default of 300 000 ms, and the guide records 128 MiB–4 GiB uploads drained with memory levelling near 136 MiB | `blitzy/documentation/Project Guide.md` §4 and §6 risk 6 |

System boundary: the Node.js parser owns the wire format; the service only ever sees `req.url`, `req.method` and the request body stream. User touchpoint: none — this flow is invisible to the client except for the promptness of the eventual reply.

### 4.2.3 Routing, Method and Greeting Resolution Flow

This is the decision lattice that determines every response. The precedence is fixed: path, then method, then name — 404, 405, 400, 200 (`src/server.js:20`, `:262`). A request that fails more than one check receives the first failure in that order, so `POST /about` is 404 and `POST /?name=<51 characters>` is 405, never 400.

```mermaid
flowchart TD
    R0(["handleRequest: path, query, method known"]) --> D1{"path !== '/' ?"}
    D1 -- "yes" --> N404["404 Not found.<br/>Content-Length: 10"]
    D1 -- "no" --> D2{"req.method !== 'GET' ?"}
    D2 -- "yes" --> N405["405 Method not allowed.<br/>Allow: GET, Content-Length: 19"]
    D2 -- "no" --> D3["greetFn(new URLSearchParams(query).get('name'))"]
    D3 --> D4{"trimmed name === '' ?"}
    D4 -- "yes" --> N200A["200 Hello, world!<br/>Content-Length: 13"]
    D4 -- "no" --> D5{"code points > 50 ?"}
    D5 -- "yes" --> N400["400 Name must be 50 characters or fewer.<br/>Content-Length: 36"]
    D5 -- "no" --> N200B["200 Hello, name!<br/>Content-Length: 8 plus UTF-8 bytes"]
    N404 --> Send["send(): headers, writeHead, end"]
    N405 --> Send
    N400 --> Send
    N200A --> Send
    N200B --> Send
    Send --> Done(["Response complete; connection reused or closed"])
```

| Decision | Rule applied | Response | Test |
| --- | --- | --- | --- |
| Path | Exactly `/`; no prefix, wildcard or trailing-slash matching, and no percent-decoding before comparison, so `/%2F` is not `/` | `404 Not found.` for every recognised method, `HEAD` and `CONNECT` included | T8 (`test/server.test.js:1053-1074`) |
| Method | `req.method !== 'GET'`, compared after Node's parser has tokenised it; covers all 35 entries of `http.METHODS` other than `GET` | `405 Method not allowed.` with `Allow: GET` | T9 (`:1076-1128`), T8's `HEAD` cases |
| Name presence | Absent (`null`), empty, or whitespace-only after `trim()` | `200 Hello, world!` | T4 (`:938-966`) |
| Name length | `Array.from(name).length > 50`, counted in code points after trimming | `400 Name must be 50 characters or fewer.` | T5, T6, T7 (`:967-1052`) |
| Otherwise | Echo the trimmed name verbatim | `200 Hello, <name>!` | T1, T2, T10, T11, T12 |

Two properties of this lattice deserve emphasis. First, the greeting policy is injected, not hard-coded: `createServer({ greet })` substitutes the function when `options.greet` is a function, which is how the tests force the error paths through the real handler (`src/server.js:249`, F-009-RQ-003). Second, `HEAD` is not special-cased anywhere in this lattice. `HEAD /` reaches the 405 branch and `HEAD /about` reaches the 404 branch, so the declared `Content-Length` is that of the body the route selects — 19 or 10 — and never `0` (`README.md:314-317`, `test/server.test.js:1097-1100`). Related requirements: F-001, F-002, F-003, F-004, F-009-RQ-003.

### 4.2.4 Name Validation and Unicode Handling Flow

Start point: the decoded first `name` value, or `null`. End point: a decision object `{ statusCode, body }` returned by the pure `greet` function. No I/O occurs in this flow, and no value is stored, logged or normalised (`src/server.js:109-124`).

```mermaid
flowchart TD
    V0(["rawName from URLSearchParams.get('name')"]) --> V1{"typeof rawName === 'string' ?"}
    V1 -- "no: null" --> V2["name = ''"]
    V1 -- "yes" --> V3["name = rawName.trim()<br/>Unicode whitespace and line terminators removed"]
    V3 --> V4{"name === '' ?"}
    V2 --> V4
    V4 -- "yes" --> V5["200 Hello, world!"]
    V4 -- "no" --> V6{"Array.from(name).length > 50 ?"}
    V6 -- "yes" --> V7["400 Name must be 50 characters or fewer."]
    V6 -- "no" --> V8["200 Hello, name!<br/>no escaping, no normalisation"]
    V5 --> V9(["Return a fresh { statusCode, body }"])
    V7 --> V9
    V8 --> V9
```

| Validation rule | Detail | Evidence |
| --- | --- | --- |
| Trimming | `String.prototype.trim()` removes leading and trailing space, tab, CR, LF, VT, FF, NBSP, BOM, U+1680, the U+2000-block separators, U+2028/U+2029 and U+3000; interior whitespace is preserved, so `Ada Lovelace` keeps its space | `src/server.js:92-95`, T3 (`test/server.test.js:898-937`) |
| Blank input | Treated as "no name requested", not an error | `src/server.js:112-114`, T4 |
| Length unit | Unicode code points via `Array.from(name).length`, chosen because `Intl.Segmenter` results vary with the ICU build; exactly 50 is accepted, 51 rejected | `src/server.js:116-121`, T5, T6, T7 |
| No normalisation | A letter plus a combining accent counts as two code points and is echoed exactly as sent | `test/server.test.js:990-1052` |
| No escaping | `<b>` stays `<b>`; the response is plain text with `nosniff`, so a browser never renders it as markup | `src/server.js:97-98`, T10 (`:1130-1137`) |
| Parameter selection | Only the first `name` value is read, the key is case-sensitive, other parameters are ignored | `src/server.js:278-281`, T11 (`:1138-1143`) |
| Encoding tolerance | Malformed percent escapes stay literal and invalid UTF-8 becomes U+FFFD; validation never rejects on encoding grounds | `test/server.test.js:1144-1158` |
| Error state | The only rejection is over-length, and its body is one fixed literal with no echo of the input | `src/server.js:48`, `README.md:282` |

Related requirements: F-002-RQ-001 … F-002-RQ-005, F-001-RQ-004.

### 4.2.5 Response Framing and HEAD Flow

Start point: a status code, a body string and optional extra headers, produced by the routing lattice. End point: `end()` has been called and the response is complete on the wire — or the socket has been destroyed because a throw occurred at or after the commit point (`src/server.js:127-141`, `:285-298`).

```mermaid
flowchart LR
    subgraph Decide["Decision lane"]
        S1["statusCode and body selected"]
    end

    subgraph Frame["textHeaders(body, extras)"]
        F1["Content-Type:<br/>text/plain; charset=utf-8"]
        F2["Content-Length =<br/>Buffer.byteLength(body, 'utf8')"]
        F3["X-Content-Type-Options: nosniff"]
        F4["extras: Allow: GET where the<br/>405 branch applies"]
    end

    subgraph Deliver["send(): one writeHead, one end"]
        W1{"Request method is HEAD?"}
        W2["Node sends the head only:<br/>declared length retained, no body bytes"]
        W3["Head and body bytes written"]
    end

    subgraph Raw["rawResponse() for CONNECT sockets"]
        R1["Hand-built HTTP/1.1 status line<br/>plus the same three headers<br/>plus Connection: close"]
    end

    S1 --> F1
    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> W1
    W1 -- "yes" --> W2
    W1 -- "no" --> W3
    S1 -. "CONNECT path" .-> R1
    W2 --> Done(["Response complete"])
    W3 --> Done
    R1 --> Done
```

| Framing rule | Value | Evidence |
| --- | --- | --- |
| Content type | `text/plain; charset=utf-8` on every generated response, `CONNECT` replies included | `src/server.js:40`, `:129`, live probe of `GET /` |
| Sniffing | `X-Content-Type-Options: nosniff` on every generated response | `src/server.js:132`, T10 |
| Length | UTF-8 **byte** count of the exact body, so `Hello, Zoë!` declares 12 while the 50-emoji greeting declares 208 | `src/server.js:130-131`, T7, T12 |
| Body terminator | No body ends with a newline | `src/server.js:45`, T1 |
| Node-added headers | `Date`, `Connection: keep-alive` with `Keep-Alive: timeout=5`, or `Connection: close` when the client asks for it; `CONNECT` replies carry none of these because they bypass Node's response machinery | Live probe, `README.md:271-272`, `test/server.test.js:352-360` |
| `HEAD` | The body string is written unconditionally by `send`; Node's `ServerResponse` suppresses the body for `HEAD` while keeping the declared `Content-Length` | `src/server.js:137-141`, probe: `HEAD /` → `405`, `Content-Length: 19`, empty body |
| Commit point | `res.writeHead(...)` is the transaction boundary; after it, `res.headersSent` is true and no replacement status line is possible | `src/server.js:139`, `:287` |

### 4.2.6 CONNECT Handling Flow

`CONNECT` never reaches the request handler. Node emits `connect` with the raw socket, and `rejectConnect` owns that socket from hand-off until either the peer sends its FIN or the 5-second lifetime timer fires (`src/server.js:196-232`, `:302`).

```mermaid
flowchart TD
    C0(["connect event: rejectConnect(req, socket)"]) --> C1["socket.on('error') registered:<br/>a socket error destroys the socket"]
    C1 --> C2["Arm a fixed 5000 ms lifetime timer, unref'd<br/>so it never keeps the process alive"]
    C2 --> C3["socket.once('close'): clear the timer"]
    C3 --> C4["socket.resume(): discard every byte<br/>the client sends from now on"]
    C4 --> C5["splitTarget(req.url)"]
    C5 --> C6{"path === '/' ?"}
    C6 -- "yes" --> C7["rawResponse(405, Allow: GET)"]
    C6 -- "no" --> C8["rawResponse(404)"]
    C7 --> C9["committed = true"]
    C8 --> C9
    C9 --> C10["socket.end(response): half-close,<br/>never a destroy, so no RST is sent"]
    C5 -. "throw inside the try block" .-> E1{"committed is false and<br/>socket still writable?"}
    E1 -- "yes" --> E2["socket.end(rawResponse(500))"]
    E1 -- "no" --> E3["socket.destroy()"]
    C10 --> C11{"Peer FIN or 5 s lifetime<br/>elapsed first?"}
    E2 --> C11
    E3 --> C12([Socket closed; no tunnel was ever opened])
    C11 --> C12
```

| Step | Detail | Evidence |
| --- | --- | --- |
| No tunnel | The listener replies with text and never calls `socket.pipe`, connects upstream or parses the authority target, so the service can never act as a proxy | `src/server.js:196-219`, F-006-RQ-001, F-006-RQ-002 |
| Precedence | The same path-then-method order applies: `CONNECT /` is 405 with `Allow: GET`; `CONNECT example.com:443` is 404 | `test/server.test.js:1429-1442` |
| Lifetime cap | A fixed 5-second timer armed at hand-off, not `socket.setTimeout`, because an idle timer restarts on every byte and a trickling client could hold the socket open indefinitely; the divergence from the original idle-timeout wording is recorded in `blitzy/documentation/Project Guide.md` §5.2 row 1 | `src/server.js:43`, `:200-206` |
| Half-close | `socket.end(response)` sends the FIN without resetting the peer, so a client may keep sending input; the peer's FIN or the cap closes the connection | `test/server.test.js:1444-1470` |
| Recovery | A throw yields a raw 500 only while nothing was committed and the socket is writable; otherwise the socket is destroyed, and the server keeps listening | `src/server.js:220-231`, T17 (`:1426-1670`) |
| Diagnostic label | The failure logs with `stage: connect` | `src/server.js:221` |

Related requirements: F-006-RQ-001 … F-006-RQ-005, F-005-RQ-004, F-007-RQ-004. No automated test asserts the 5-second cap itself — `F-006-RQ-005` remains open, and the guide records a manual probe at about 5.0 s.

### 4.2.7 Automated Verification (Batch) Flow

Start point: `npm test`. End point: a summary line reporting the totals and an exit code. The suite is the executable form of the contract, so its flow is documented as a workflow rather than as a test inventory.

```mermaid
flowchart TD
    T0(["npm test"]) --> T1["node --test test/server.test.js<br/>20 top-level tests, run one at a time"]
    T1 --> T2{"Test kind"}
    T2 -- "in-process: T1-T13, T17-T20" --> T3["startServer(t): createServer().listen(0, '127.0.0.1')"]
    T2 -- "lifecycle: T14-T16" --> T4["spawnServer: spawn(process.execPath, [SERVER_PATH], env)<br/>no shell involved"]
    T3 --> T5["Drive with http.request agent:false,<br/>raw node:net sockets, keep-alive and half-open probes"]
    T4 --> T6["Await the readiness line, or the exit code and stderr"]
    T5 --> T7{"All assertions pass?"}
    T6 --> T7
    T7 -- "no" --> T8["Record the failure, continue the test's remaining work"]
    T7 -- "yes" --> T9["Register cleanup steps: server, socket, child"]
    T8 --> T9
    T9 --> T10["t.after: run steps newest-first,<br/>each bounded at 10 000 ms"]
    T10 --> T11{"Every cleanup step succeeded?"}
    T11 -- "no" --> T12["AggregateError naming each failed step"]
    T11 -- "yes" --> T13["Next test"]
    T12 --> T13
    T13 --> T14(["Summary: tests 20, pass, fail, exit code"])
```

| Aspect | Behaviour | Evidence |
| --- | --- | --- |
| Isolation | Every client connection and in-process server uses `127.0.0.1` and an OS-assigned port, so the run needs no DNS, no network access and no free port 3000 | `test/server.test.js:34-38`, `:162-176` |
| Independent expectations | The five bodies are literals in the test file, not imported from the module under test, so response drift fails the suite | `test/server.test.js:17-19`, `:42-47` |
| Cleanup discipline | One `t.after` per test runs all steps newest-first, each under its own 10-second deadline, so a failing step cannot strand a server, socket or child | `test/server.test.js:74-129` |
| Time bounds | 10 000 ms per test, 5 000 ms socket inactivity on every client exchange, 10 000 ms per cleanup step | `test/server.test.js:58`, `:60-70` |
| Lifecycle observation | `assertServesWithPort` waits for the readiness line, matches `^Listening on http://localhost:(\d+)\n$` against the whole of stdout, and for `PORT=0` requires an assigned port in 1–65535 | `test/server.test.js:709-746` |
| Failure diagnosis | A child that exits before printing readiness rejects with its exit code, stdout and stderr quoted | `test/server.test.js:573-603` |
| Measured result | `tests 20`, `pass 20`, `fail 0`, 827.68 ms, exit 0 in this checkout | `npm test` at Node v22.23.5 |

Related requirements: F-011-RQ-001 … F-011-RQ-005, F-014-RQ-002. The suite's own flow has one boundary cost worth noting: the three lifecycle tests exercise `parsePort` and `start()` only inside child processes, which the coverage tool does not instrument — hence the five uncovered lines recorded in `blitzy/documentation/Project Guide.md` §3.


## 4.3 Flowchart Requirements

The eight elements the flowcharts must carry — start and end points, process steps, decision diamonds, system boundaries, user touchpoints, error states and recovery paths, and timing and SLA considerations — are complete only when each is locatable for each flow. The matrix below states where each element lives; the sub-sections that follow cover the decision register, the error states, the timing limits and the validation rules in full.

| Flow | Start and end points | System boundaries and touchpoints | Error states and recovery |
| --- | --- | --- | --- |
| 4.2.1 Start-up | 4.2.1 diagram start node and two end nodes | 4.2.1 closing note; 4.1.3 table | 4.2.1 table rows 3, 6, 8; 4.3.2 |
| 4.2.2 Ingestion and drain | 4.2.2 diagram start and end nodes | 4.2.2 closing note | 4.2.2 table row 2; 4.3.2 |
| 4.2.3 Routing and greeting | 4.2.3 diagram start and end nodes | 4.1.3 table; 4.2.2 (parser boundary) | 4.2.3 table rows 1–3; 4.3.2 |
| 4.2.4 Name validation | 4.2.4 diagram start and end nodes | 4.2.4 opening sentence (no I/O) | 4.2.4 table row "Error state" |
| 4.2.5 Framing and HEAD | 4.2.5 diagram start and end nodes | 4.2.5 table row "Node-added headers" | 4.3.2 (commit point) |
| 4.2.6 CONNECT | 4.2.6 diagram start and end nodes | 4.2.6 table rows 1–2 | 4.2.6 table row "Recovery"; 4.3.2 |
| 4.2.7 Verification | 4.2.7 diagram start and end nodes | 4.2.7 table row "Isolation" | 4.2.7 table rows "Cleanup discipline" and "Failure diagnosis" |

### 4.3.1 Start and End Points, Process Steps and Decision Points

Every flow above begins at a single named trigger and ends at a node whose state is externally observable — a response on the wire, a console line with an exit code, or a closed socket. No flow has an implicit terminus, and no flow has a retry loop, so each traversal of a flowchart is one pass.

The complete decision register follows. Every conditional branch in `src/server.js` appears exactly once, with the values it compares and the outcome it selects.

| Decision | Rule and branches | Outcome | Evidence |
| --- | --- | --- | --- |
| `PORT` blank or unset? | `raw === undefined` or `String(raw).trim() === ''` | Default 3000 | `src/server.js:308-314` |
| `PORT` well formed? | `/^[0-9]+$/.test(value) && Number(value) <= 65535` | Numeric port, including `0` for OS-assigned; otherwise `null` → invalid-`PORT` path | `src/server.js:315-318` |
| Bind error before listening? | `!server.listening` inside the `error` listener | Start-up diagnostic and exit code 1 | `src/server.js:334-345` |
| Which bind failure? | `err.code === 'EADDRINUSE'` | Port-in-use message; otherwise the OS message is quoted | `src/server.js:336-342` |
| Bind error after listening? | `server.listening` is true | One `Server error:` line, process continues | `src/server.js:346-349` |
| Request path is `/`? | `path !== '/'` after splitting at the first `?` | 404 for everything else | `src/server.js:263-267` |
| Request method is `GET`? | `req.method !== 'GET'` | 405 with `Allow: GET` for the other 34 recognised methods | `src/server.js:271-275` |
| Name is a string? | `typeof rawName === 'string'` | `null` is treated as blank | `src/server.js:110` |
| Trimmed name blank? | `name === ''` | `200 Hello, world!` | `src/server.js:112-114` |
| Name over 50 code points? | `Array.from(name).length > MAX_NAME_LENGTH` | `400 Name must be 50 characters or fewer.` | `src/server.js:119-121` |
| `CONNECT` target is `/`? | `path === '/'` in `rejectConnect` | Raw 405 with `Allow: GET`; otherwise raw 404 | `src/server.js:211-214` |
| Nothing committed when answering threw? | `!committed && socket.writable` | Raw 500 attempt; otherwise `socket.destroy()` | `src/server.js:222-230` |
| Headers already sent when handling threw? | `!res.headersSent` | `500 Something went wrong.`; otherwise `res.destroy()` | `src/server.js:287-297` |
| Diagnostic code printable? | `err instanceof` one of the eight frozen classes, then strict equality against the 14-entry code allowlist | `Label`, `Label [CODE]`, `non-Error value thrown` or `error details unavailable` | `src/server.js:153-176` |
| Injected greeting policy usable? | `options && typeof options.greet === 'function'` | Injected function, otherwise the built-in `greet` | `src/server.js:249` |
| Module run directly? | `require.main === module` | `start()` runs, or requiring exposes the two exports only | `src/server.js:361-365` |

Two decision points are *not* in the service because the platform owns them. Node's parser decides whether a method token is valid — that produces the native `400` for `FOO /` and `get /` (`test/server.test.js:1682-1688`). Node's parser also decides whether the head fits in 16 384 bytes, producing the native `431`. Both are outside the response-header guarantee and are documented as such (`README.md:273-274`, `:320-322`).

### 4.3.2 Error States and Recovery Paths

The service has no retry, no circuit breaker and no compensating action, because every operation it performs is a single in-memory computation followed by one write. Its error handling therefore has one shape: detect the throw locally, write the best response still possible, log one line, and keep the listener alive. Recovery is per request, never per process.

```mermaid
flowchart TD
    E0(["Throw inside handleRequest:<br/>routing, greeting or a write call"]) --> E1["logSafely: one stderr line<br/>'Unexpected error while handling a request<br/>(stage: X): label'"]
    E1 --> E2{"res.headersSent?"}
    E2 -- "no" --> E3["send(500, 'Something went wrong.')<br/>Content-Length: 21"]
    E3 --> E4{"That write threw too?"}
    E4 -- "no" --> E5(["Client receives the 500;<br/>keep-alive connection stays usable"])
    E4 -- "yes" --> E6["logSafely: 'Could not send the 500 response: label'"]
    E6 --> E7["res.destroy()"]
    E2 -- "yes" --> E7
    E7 --> E8(["Connection ends mid-response:<br/>client sees a reset or a truncated body"])
    E5 --> E9(["Server keeps listening:<br/>the next request is served normally"])
    E8 --> E9
```

| Error state | Detection | Signal to the client | Signal to the operator | Recovery |
| --- | --- | --- | --- | --- |
| Invalid `PORT` | `parsePort` returns `null` | None; no socket was created | `Invalid PORT "<value>": expected a whole number from 0 to 65535.` | Exit code 1; the operator corrects or clears `PORT` |
| Port occupied | `EADDRINUSE` before listening | None | `Port <port> is already in use. Stop the other process or set PORT to a free port.` | Exit code 1; stop the other process or choose another port |
| Other bind failure | Any other pre-listen `error` | None | `Could not start the server on port <port>: <message>` | Exit code 1; choose another port |
| Runtime listener error | `error` after listening | Unaffected in-flight requests continue | `Server error: <label>` | None needed; the server keeps serving |
| Unrecognised method token | Node's parser | Native `400 Bad Request`, empty body, `Connection: close` | Nothing — the service never sees the request | Client reconnects with a valid token |
| Oversized request head | Node's parser | Native `431` with `Connection: close` | Nothing | Client sends a smaller head |
| Throw before headers are sent | `catch` in `handleRequest` with `!res.headersSent` | `500 Something went wrong.` | One `Unexpected error … (stage: X): label` line | Server keeps listening; the connection stays usable (`test/server.test.js:1796-1807`) |
| Throw after headers are sent | `catch` with `res.headersSent` true | Head delivered, body cut short, connection destroyed | One `Unexpected error … (stage: responding): label` line | Server keeps listening (`test/server.test.js:1719-1754`) |
| The 500 itself cannot be written | Inner `catch` around the recovery `send` | `ECONNRESET` | `Could not send the 500 response: <label>` | Server keeps listening (`test/server.test.js:1693-1717`) |
| Unreadable error value | Getters on `code`/`stack` throw inside `describeError` | `500 Something went wrong.` | `error details unavailable` | Server keeps listening (`test/server.test.js:1757-1795`) |
| Failing console | `console.error` throws inside `logSafely` | `500` is still written | No line is emitted; the throw is swallowed | Server keeps listening (`test/server.test.js:1783-1787`) |
| `CONNECT` handling throws | `catch` in `rejectConnect` | Raw `500`, or a closed socket when nothing can be written | One line with `stage: connect`, plus `Could not send the 500 response` if recovery failed | Server keeps listening; no tunnel was ever opened (`test/server.test.js:1426-1670`) |
| Rejected `CONNECT` socket lingers | 5-second lifetime timer | None; the socket is destroyed | Nothing | Timer cleared on `close`, `unref`'d so it never keeps the process alive |

Three properties hold across every row. The stage label is always one of four literals — `routing`, `greeting`, `responding`, `connect` — so no request-derived text can enter the log (`src/server.js:221`, `:254`, `:286`). Logging is wrapped so a failing console cannot block recovery (`src/server.js:179-183`). And no path exits the process after listening has begun: an `error` event without a listener would end Node's process, which is why one is always registered (`src/server.js:346-348`).

### 4.3.3 Timing Constraints and SLA Considerations

The repository defines no availability, latency or throughput SLA anywhere. What it does define, and what the platform underneath imposes, is a small set of hard time limits that bound every flow. Only one of them is set by service code.

| Constraint | Value | Set by | Effect on a flow |
| --- | --- | --- | --- |
| Rejected `CONNECT` socket lifetime | 5 000 ms from hand-off | `CONNECT_SOCKET_TIMEOUT_MS` (`src/server.js:43`, armed at `:203`) | A trickling or idle `CONNECT` client is disconnected about 5.0 s after hand-off, whatever it sends |
| Keep-alive idle timeout | 5 000 ms | Node's `keepAliveTimeout` default, not configured in code | An idle persistent connection closes after 5 s; advertised as `Keep-Alive: timeout=5` on the wire |
| Headers timeout | 60 000 ms | Node's `headersTimeout` default | A client that never completes a request head is dropped by the platform |
| Whole-request timeout | 300 000 ms | Node's `requestTimeout` default | The only bound on body draining, since no body-size cap exists |
| Request head size | 16 384 bytes | `http.maxHeaderSize` | An oversized head becomes Node's native `431` |
| Start-up readiness | No explicit bound | — | The single stdout line is the only readiness signal; the lifecycle tests treat it as such (`test/server.test.js:714-741`) |
| Per-request work | No SLA | — | One `indexOf` scan of the target, one query decode, one code-point array build bounded by the head size, one byte-length pass over a body of at most 8 + 3 × 50 bytes, one write |
| Suite wall clock | Measured 827.68 ms | `npm test` | The suite bounds itself at 10 000 ms per test, 5 000 ms of socket inactivity and 10 000 ms per cleanup step |

The 5-second `CONNECT` cap is the only timer the service arms, and it deliberately does not restart on traffic: an idle timeout would let a client sending one byte every two seconds hold the socket open indefinitely (`src/server.js:200-206`). Its cost is that an actively used rejected socket is also cut at 5 s, which is acceptable because no `CONNECT` request is ever honoured. The values above were read from a created server instance on Node v22.23.5 and are the platform defaults, not project configuration, so a future release of Node.js could change them without any change to this repository (`blitzy/documentation/Project Guide.md` §6 risk 6 records the 300-second bound).

### 4.3.4 Validation Rules

**Business rules at each step.** Each step of the routing lattice enforces exactly one rule, and the order of the rules is itself a business rule: 404 before 405 before 400 before 200.

| Step | Business rule | Consequence if violated |
| --- | --- | --- |
| Path | The service exposes exactly one route, matched verbatim; no prefix, wildcard, trailing-slash or percent-decoded matching | 404 with the fixed body, revealing no route list |
| Method | Read-only service: only `GET` is permitted, and `Allow: GET` states the policy machine-readably | 405 with `Allow: GET` for the other 34 `http.METHODS` entries, `CONNECT` included |
| Name presence | A blank name means "no name requested", not an error | 200 with the default greeting |
| Name length | 50 code points is inclusive and measured after trimming, so padding cannot consume the limit | 400 with a fixed message; input is never truncated |
| Name handling | The caller's text is echoed exactly, minus surrounding whitespace; nothing is escaped, normalised or reinterpreted | Plain-text delivery plus `nosniff` keeps the echo inert |
| Framing | The declared `Content-Length` must equal the bytes sent, including for `HEAD` | A wrong length would desynchronise keep-alive connections, so each case is asserted |
| Statelessness | Nothing about a request is retained, written or logged | No retention obligation can arise |

**Data validation requirements.** The service validates exactly two inputs and tolerates everything else. `PORT` is validated strictly — digits only, trimmed, maximum 65535 — because an out-of-range or non-numeric value must fail loudly rather than silently fall back (`src/server.js:315-318`). The `name` value is validated only for length after trimming; encoding faults are tolerated by design, so `%ZZ` stays literal and invalid UTF-8 becomes U+FFFD rather than producing a rejection (`test/server.test.js:1144-1158`). Everything else is out of scope: request bodies are never inspected, request headers are validated only by Node's parser, and paths are never decoded. Data *validation*, in the sense of schema or type checking, does not exist beyond the `typeof rawName === 'string'` guard at `src/server.js:110`.

**Authorization checkpoints.** There are none. No credential, session, token, role, IP allow-list or rate limit appears anywhere in the checkout, and the service answers any peer that can open a TCP connection on the bound port. The only checks that could be mistaken for authorization are the path and method checks, and both are routing policy rather than access control: they decide which fixed text a caller receives, never whether the caller may have it. The project guide records the resulting exposure as an accepted design risk requiring trusted networks or host-firewall rules (`blitzy/documentation/Project Guide.md` §6 risks 3 and 4), and defers TLS termination, authentication, body-size capping and rate limiting to a fronting proxy if the service is ever exposed beyond a trusted network.

**Regulatory compliance checks.** No compliance regime, audit logging, retention policy or data-subject obligation is implemented, and none is claimed. The properties that would matter to such a regime are nevertheless structurally present and are worth stating precisely, because they are enforced by code rather than by policy: no personal data is persisted (no filesystem, database or cache access exists in `src/`), no request-derived value reaches a log line (labels and codes are frozen literals), every generated response is fixed plain text with `nosniff` (so an echoed name cannot become executable markup), and error bodies are fixed literals that cannot leak fault detail (`src/server.js:46-52`, `:59-86`, `:179-183`). The deliberate cost of that last property is diagnostic poverty: a real fault leaves only a stage label and an error-class label, which the guide records as an accepted trade-off (`blitzy/documentation/Project Guide.md` §6 risk 7). Related requirements: F-002, F-003, F-004, F-005, F-007-RQ-003, F-010-RQ-002, F-010-RQ-003.


## 4.4 Technical Implementation

### 4.4.1 State Management

**State transitions.** The service is stateless at the application level and stateful only for the lifetime of a single connection. Module scope holds constants, two frozen lookup tables and function declarations — `MESSAGES`, `ERROR_LABELS`, `KNOWN_ERROR_CODES` are all `Object.freeze`d, and a fresh `{ statusCode, body }` object is returned by every `greet` call so no caller can mutate shared state (`src/server.js:28-29`, `:46-86`, `:109-124`). The only mutable values in a request's life are local to its handler or to a handed-off `CONNECT` socket.

| State | Type and lifetime | Transitions | Where it lives |
| --- | --- | --- | --- |
| Connection phase | `http.Server` internals plus the client's framing | head parsing → request dispatched → response committed → keep-alive idle → closed (or destroyed) | `node:http`, described by the diagram below |
| Response commit flag | `res.headersSent`, read once per fault | false → true at `writeHead` | `src/server.js:139`, `:287` |
| Diagnostic stage label | Local string per request, one of four literals | `routing` → `greeting` → `responding` | `src/server.js:254`, `:264`, `:272`, `:277`, `:283` |
| `CONNECT` commit flag | Local boolean per socket, set before the reply is written | false → true after the response string is built | `src/server.js:197`, `:216`, `:222` |
| `CONNECT` lifetime timer | One `Timeout` per handed-off socket | armed at hand-off → cleared on `close` → fires at 5 s if the peer has not closed | `src/server.js:203-206` |
| Injected policy | One function reference per server instance, resolved at construction | set once in `createServer` | `src/server.js:249` |
| Body drain | Node's readable stream for the request | flowing (discarded) → ended | `src/server.js:258` |

```mermaid
stateDiagram-v2
    [*] --> Listening: listen() reports success
    Listening --> ParsingHead: bytes arrive on the socket
    ParsingHead --> Uncommitted: request event raised with req and res
    ParsingHead --> NativeRejected: parser error (400, 431)
    Uncommitted --> Committed: writeHead succeeds
    Uncommitted --> Destroyed: writeHead throws
    Committed --> Completed: end flushes the body
    Committed --> Destroyed: a write throws after the head was sent
    Completed --> Listening: keep-alive, next request on the same socket
    Completed --> Closed: Connection close honoured
    Listening --> Closed: keep-alive idle timeout of 5 s
    NativeRejected --> Closed: Node sends Connection close
    Destroyed --> Closed: socket destroyed
    Closed --> [*]
```

The diagram has one deliberate omission: a `CONNECT` request never enters the `Uncommitted` state, because Node routes it to the `connect` event instead of the request handler. Its socket follows the separate machine shown in 4.5.2.

**Data persistence points.** There are none. The only import is `node:http`; no `fs`, database driver, cache client or `node:sqlite`-style API appears in `src/`; no file is written or read at any point of any flow (F-010-RQ-003). Nothing about a request survives it, including the greeted name, which is echoed and then forgotten (`src/server.js:123`, `test/server.test.js:880-897`). The consequences are worth naming because they shape the error flows: restart is always safe, no recovery procedure has to repair state, and a lost instance loses nothing that a client would notice beyond the connection itself.

**Caching requirements.** None exist at any layer the service controls. No response carries `Cache-Control`, `ETag`, `Last-Modified` or `Vary`; the header set is `textHeaders`' three plus `Allow` and the raw `Connection: close` (`src/server.js:127-141`, `:186-193`). No memoisation, lookup table or connection pool is built, and no routing table is consulted — the path test is a single string comparison, so there is nothing to warm and nothing to invalidate. Intermediary caches are likewise not addressed, which means a proxy in front of the service is free to apply its own heuristics; the fixed, byte-exact bodies make any such caching harmless, since the response for a given target never varies.

**Transaction boundaries.** One response is the unit of work, and its boundary is the `writeHead` call inside `send`: before it, the outcome can still be replaced by a `500`; at or after it, the only truthful signal left is to end the connection (`src/server.js:137-141`, `:285-298`). The `CONNECT` path uses its own `committed` boolean for the same purpose, set immediately before `socket.end(response)` (`src/server.js:216-219`). There is no multi-step transaction to roll back: no second write, no downstream call, no store to compensate. `end()` completes the unit, and the request's only durable side effects are the bytes on the socket and, in a fault, one console line.

### 4.4.2 Error Handling

**Retry mechanisms.** The service has no retry of any kind, and does not need one. Every request is answered from memory in one pass, so there is no downstream failure that a second attempt could cure; there is no queue to re-enqueue into, no backoff timer, no circuit breaker and no idempotency key. The one place the project deliberately declines to retry is the `500` itself: if writing the replacement response throws, the connection is destroyed rather than attempted again, because a second status line on the same connection cannot be framed validly (`src/server.js:287-297`, `test/server.test.js:1693-1717`). Where retry is a *client* decision — a connection destroyed mid-response, a native `400`, a native `431` — the contract tells the client to reconnect (`README.md:291-294`).

**Fallback processes.** Each fallback is a fixed, ordered choice with no ambiguity, which is what keeps a flowchart a single pass.

| Fault | First fallback | Second fallback | Final state |
| --- | --- | --- | --- |
| `name` absent, empty or whitespace-only | Default greeting `Hello, world!` | — | `200`, no error recorded |
| `PORT` unset or blank | Default 3000 | — | Server listens on 3000 |
| `PORT` invalid | Diagnostic plus exit code 1 — never a silent fallback to 3000 | — | Process exits, no socket opened |
| Request path not `/` | `404 Not found.` | — | Response complete |
| Recognised non-`GET` method on `/` | `405 Method not allowed.` with `Allow: GET` | — | Response complete |
| Name over 50 code points | `400 Name must be 50 characters or fewer.` | — | Response complete |
| Injected policy not a function | Built-in `greet` (the option is ignored, not rejected) | — | Normal request flow |
| Throw before the response is committed | `500 Something went wrong.` | If that write throws, destroy the connection | Response complete, or connection destroyed |
| Throw after the response is committed | `res.destroy()` — no second status line | — | Client must reconnect |
| `CONNECT` handling throws before commit | Raw `500` on the socket | If that write throws, `socket.destroy()` | Socket closed, no tunnel |
| Diagnostic reduction throws | `error details unavailable` | — | The `500` is still written |
| Console throws | The throw is swallowed by `logSafely` | — | The `500` is still written |

**Error notification flows.** Notification has exactly one channel — `process.stderr` — and one line per fault, built only from frozen literals: a stage label, a built-in error-class label and, when a thrown `code` strictly equals one of fourteen allow-listed Node codes, that code (`src/server.js:59-86`, `:153-176`). No message, stack, `err.name`, header, path or query value can enter the line, which is why `test/server.test.js:1204-1209` can assert that the payload name it injected appears nowhere in the captured output.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant H as handleRequest
    participant G as greet or injected policy
    participant L as logSafely then console.error
    participant R as ServerResponse

    C->>H: GET /?name=Zelda7f3k
    H->>G: greet("Zelda7f3k")
    G-->>H: throws TypeError
    H->>L: "Unexpected error while handling a request (stage: greeting): TypeError"
    L-->>H: returns, or its own throw is swallowed
    H->>R: writeHead(500) then end("Something went wrong.")
    R-->>C: 500, Content-Length 21, nosniff
    C->>H: GET /about on the same keep-alive connection
    H-->>C: 404 Not found.
```

**Recovery procedures.** Recovery is per request and needs no operator action: the listener never stops, and the tests assert that a later request succeeds after every failure variant, including after a destroyed connection (`test/server.test.js:1712-1717`, `:1789`, `:1690`). Operator action is confined to the three start-up states, where the process has already exited and the remedy is stated in the message itself.

| Symptom | Operator action | Source |
| --- | --- | --- |
| `Port <port> is already in use. Stop the other process or set PORT to a free port.` | Stop the process holding the port, or start this one on a different `PORT` | `README.md:329-337` |
| `Invalid PORT "<value>": expected a whole number from 0 to 65535.` | Correct or clear `PORT`; in cmd use the quoted form `set "PORT=4000"` so no trailing space enters the value | `README.md:339-347` |
| `Could not start the server on port <port>: <message>` | Choose a different port; the message quotes the operating system's reason | `README.md:349-357` |
| One `Unexpected error …` line in a running process | No action: the server kept serving. Reproduce the fault locally through `createServer({ greet })` to obtain detail, because the log carries none | `blitzy/documentation/Project Guide.md` §6 risk 7 |
| Rejected `CONNECT` socket not closed | Confirm connectivity rather than the socket: the 5-second cap is code-enforced but has no automated timing assertion | `blitzy/documentation/Project Guide.md` §6 risk 5 |

Related requirements: F-007-RQ-001 … F-007-RQ-005, F-008-RQ-002 … F-008-RQ-006, F-009-RQ-003, F-010-RQ-002.


## 4.5 Required Diagrams

The five diagram categories the specification requires are all present in this section. Three of them are embedded where the flow they describe is explained — the detailed per-feature flows in 4.2.1–4.2.7, the error handling flowcharts in 4.3.2 and 4.2.6, and the batch and error-notification sequences in 4.1.2 and 4.4.2 — so they are listed rather than repeated here. The three sub-sections below add the diagrams that belong at this level: the boundary view of the whole system, the two integration sequences, and the `CONNECT` socket state machine.

### 4.5.1 High-Level System Workflow

4.1.1 shows the workflow as the actors experience it, journey by journey. This view shows the same workflow as a boundary map: what sits outside the process, what sits inside it, and which host facilities the process uses. Every arrow that leaves the process box is a write to a socket or to a console stream; there is no arrow to a database, a queue, a remote API or a file.

```mermaid
flowchart LR
    subgraph Outside["Outside the process"]
        U1(["HTTP client:<br/>curl, browser, test suite"])
        U2(["Operator shell:<br/>npm start, PORT"])
        U3(["Console reader:<br/>terminal, CI log"])
    end

    subgraph Inside["hello-service process"]
        B1["node:http server<br/>parser, socket framing,<br/>Date / Connection headers"]
        B2["handleRequest<br/>drain, route, validate, frame"]
        B3["rejectConnect<br/>raw 405 / 404 / 500,<br/>5 s socket cap"]
        B4["logSafely<br/>one literal-only line"]
    end

    subgraph Host["Host operating system"]
        O1["TCP sockets,<br/>dual-stack bind at PORT"]
        O2["stdout and stderr"]
        O3["SIGINT from Ctrl+C"]
    end

    U2 -->|"PORT plus node src/server.js"| B1
    U1 -->|"HTTP/1.1 request"| O1
    O1 --> B1
    B1 --> B2
    B1 --> B3
    B2 -->|"status line, headers, text body"| O1
    B3 -->|"raw reply then half-close"| O1
    O1 -->|"bytes"| U1
    B2 --> B4
    B3 --> B4
    B4 --> O2
    O2 --> U3
    O3 --> B1
    B1 -->|"readiness line"| O2
```

Read from left to right the diagram is the whole operating life of the service: one start-up line out, one event loop serving two event kinds, one diagnostic channel, and an exit only when the operator signals it. There is no steady-state output at all — a served request writes nothing to the console.

### 4.5.2 Integration Sequence Diagrams

**Request and response integration.** This is the message order of the service's only successful integration. It includes the header set the client actually observes, captured from a live exchange rather than inferred.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant N as Node http layer
    participant H as handleRequest
    participant P as greet policy
    participant R as ServerResponse

    C->>N: GET /?name=%20Ada%20 HTTP/1.1
    N->>N: parse head, cap 16 KiB, raise request
    N->>H: req, res
    H->>H: req.resume() then splitTarget(req.url)
    H->>P: greet(" Ada ")
    P-->>H: statusCode 200, body "Hello, Ada!"
    H->>R: writeHead(200, textHeaders) then end(body)
    R->>N: head plus body bytes
    N-->>C: 200 OK, Content-Type text/plain, Content-Length 11, nosniff, Date, keep-alive
    Note over C,N: Connection reused for later requests until Connection close or 5 s idle
    C->>N: GET /about HTTP/1.1
    N->>H: req, res
    H->>R: writeHead(404, textHeaders) then end("Not found.")
    R-->>C: 404 Not Found, Content-Length 10
```

**`CONNECT` integration.** The rejection path never reaches the request handler, so it is a separate sequence with its own failure branch. Note the response carries no `Date` header: the raw reply is written directly to the socket, bypassing Node's response machinery, as `test/server.test.js:352-360` asserts.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant N as Node http layer
    participant K as rejectConnect
    participant S as Raw socket
    participant L as logSafely

    C->>N: CONNECT example.com:443 HTTP/1.1
    N->>K: req, socket (connect event)
    K->>S: arm 5000 ms lifetime timer, unref, clear on close
    K->>S: resume: discard every byte from now on
    K->>K: splitTarget(req.url) shows a non-/ path
    K->>S: end(raw 404 Not found., Connection close)
    S-->>C: HTTP/1.1 404 Not Found, no Date header
    Note over S,C: Half-close only: no tunnel, no upstream connection,<br/>socket destroyed on the peer FIN or at the 5 s cap
    alt answering threw before the reply was committed
        K->>L: "Unexpected error while handling a request (stage: connect): label"
        K->>S: end(raw 500) or destroy() when the write also fails
    end
```

### 4.5.3 State Transition Diagrams

The request path's connection state machine is in 4.4.1. The second machine below governs the sockets Node hands to `rejectConnect`; it is the only place in the service where a timer, a commit flag and a socket outcome interact.

```mermaid
stateDiagram-v2
    [*] --> HandedOff: connect event raised
    HandedOff --> Armed: 5000 ms lifetime timer armed and unref'd
    Armed --> Discarding: resume begins, input is discarded
    Discarding --> Responded: socket.end(raw 405 or 404)
    Responded --> HalfClosed: FIN sent by the service
    HalfClosed --> Destroyed: peer FIN, socket error, or 5 s cap
    Discarding --> Failed: throw inside the try block
    Failed --> Recovered: committed false and socket writable
    Failed --> Destroyed: committed true, not writable, or the 500 threw
    Recovered --> Destroyed: peer FIN, socket error, or 5 s cap
    Destroyed --> [*]
```

Two transitions carry the design intent. `Responded → HalfClosed` is a half-close rather than a destroy because destroying with unread input would send a reset to a client that is still typing. `HalfClosed → Destroyed` is reached by whichever comes first — the peer's FIN or the 5-second cap — which is why the cap is a fixed lifetime from hand-off rather than an idle timeout (`src/server.js:200-206`).

### 4.5.4 Diagram Register

| Diagram | Type | Sub-section | Workflow depicted |
| --- | --- | --- | --- |
| High-level system workflow, journey view | Flowchart with swim lanes | 4.1.1 | Start-up, request and `CONNECT` journeys plus every error exit |
| Batch and verification sequence | Sequence diagram | 4.1.2 | `npm test` and `npm ci` toolchain run |
| Start-up and port selection | Flowchart | 4.2.1 | Process start-up with four failure exits |
| Request ingestion and body drain | Flowchart with swim lanes | 4.2.2 | Client, parser and handler lanes up to the routing decision |
| Routing, method and greeting resolution | Flowchart | 4.2.3 | The 404 → 405 → 400 → 200 decision lattice |
| Name validation and Unicode handling | Flowchart | 4.2.4 | Trim, blank fallback, code-point limit, echo |
| Response framing and `HEAD` | Flowchart | 4.2.5 | Header construction, `HEAD` suppression, raw `CONNECT` framing |
| `CONNECT` handling | Flowchart | 4.2.6 | Reply construction, half-close, 5-second cap, recovery |
| Automated verification | Flowchart | 4.2.7 | Suite setup, assertion, cleanup and summary |
| Request error handling | Flowchart | 4.3.2 | Throw, diagnostic, `500` or destroy, server keeps serving |
| Request and response integration | Sequence diagram | 4.5.2 | One 200 exchange and one 404 exchange on one connection |
| `CONNECT` integration | Sequence diagram | 4.5.2 | Raw 404 reply with its failure branch |
| Request connection states | State diagram | 4.4.1 | Listening, parsing, uncommitted, committed, completed, closed |
| `CONNECT` socket states | State diagram | 4.5.3 | Handed off, armed, discarding, responded, recovered, destroyed |
| System boundary map | Flowchart with subgraphs | 4.5.1 | Process, host and external lanes with no outbound edge |


## 4.6 References

- `src/server.js` — the sole implementation of every flow in this section: `greet` (`:109-124`), `textHeaders`/`send` (`:127-141`), `splitTarget` (`:144-150`), `describeError`/`logSafely` (`:153-183`), `rawResponse` (`:186-193`), `rejectConnect` (`:196-232`), `createServer`/`handleRequest` (`:248-304`), `parsePort`/`start` (`:307-357`), the `require.main` guard and exports (`:361-365`), and the constants `MAX_NAME_LENGTH`, `DEFAULT_PORT`, `CONNECT_SOCKET_TIMEOUT_MS`, `MESSAGES`, `ERROR_LABELS` and `KNOWN_ERROR_CODES` (`:34-86`)
- `src/` — contains exactly one file, and that file's single import is `node:http`; established the absence of filesystem, database, cache and outbound-network access in every flow
- `test/server.test.js` — the verification flow and the observable behaviour of every branch: helpers `onCleanup`/`runCleanup` (`:88-129`), `startServer` (`:162-176`), `request` (`:195-219`), `rawExchange`/`rawRequest` (`:317-349`), `spawnServer` (`:545-616`), `holdPort`/`findFreePort` (`:658-694`), `assertServesWithPort` (`:709-746`), `keepAliveRequests` (`:785-800`), the timeout constants (`:58-70`), and tests T1–T20 (`:871-1813`)
- `test/` — holds the suite plus two unrelated placeholder files that contain no tests
- `README.md` — the documented request-to-response matrix (`:277-289`), the header guarantee and `CONNECT` note (`:268-275`), name, path and method rules (`:296-325`), the eleven documented exchanges (`:151-264`), the `PORT` forms (`:51-92`), the test command and expected summary (`:115-149`), and the troubleshooting remedies (`:327-362`)
- `package.json` — the `start` and `test` scripts, `"private": true`, `"type": "commonjs"`, `main`, `engines.node ">=20"` and the two empty dependency maps (`:1-12`)
- `package-lock.json` — lockfile v3 with a single root entry and no resolved packages, which establishes that the install leg of the batch flow downloads nothing
- `blitzy/documentation/Project Guide.md` — measured runtime behaviour (1.63 M requests, 128 MiB–4 GiB bodies drained, `CONNECT` sockets closing at about 5.0 s, §4), coverage and the five uncovered lines (§3), the `CONNECT` lifetime-cap divergence (§5.2 row 1), the risks governing timing and diagnostics (§6 risks 3–8), and the remaining verification work (§2.2)
- `blitzy/documentation/` — contains only the project guide, so no additional design record exists for these flows
- repository root — ten tracked files with no CI workflow, container definition, bundler or environment file, which establishes that the start-up and verification flows are the complete process-level workflows

No web source was consulted for this section. The platform limits in 4.3.3 (`keepAliveTimeout` 5 000 ms, `headersTimeout` 60 000 ms, `requestTimeout` 300 000 ms, `maxHeaderSize` 16 384 bytes, `http.METHODS` length 35) and the observed header sets in 4.2.5 and 4.5.2 were read from a server instance created by `createServer()` and probed over a raw socket on Node v22.23.5, not taken from documentation. Cross-references: requirement identifiers `F-001`…`F-014` and their `F-XXX-RQ-YYY` items are defined in Section 2.2, and component and capability descriptions are in Section 1.2.


# 5. System Architecture

## 5.1 High-Level Architecture

`hello-service` is one Node.js process running one CommonJS module. Its architecture is therefore small enough to state completely: a single-file layered pipeline inside the Node.js HTTP server, with a pure policy function at its centre, no persistence, no outbound calls and no third-party code. The sub-sections below describe that style and its rationale, enumerate the components, trace the data flows, and record every point at which the system touches something outside itself.

### 5.1.1 System Overview

**Architecture style.** The service is a *single-process, single-module, layered request pipeline hosted by the Node.js built-in HTTP server*. The layers are ordered and one-directional:

1. **Process layer** — `parsePort` and `start` validate configuration, create the server, attach the error listener and bind the port (`src/server.js:307-357`).
2. **Transport layer** — the Node.js HTTP parser, the `'request'` listener `handleRequest` and the `'connect'` listener `rejectConnect`, which form the only two entry points into application code (`src/server.js:252-299`, `src/server.js:196-232`, `src/server.js:301-303`).
3. **Routing and policy layer** — `splitTarget` performs exact-path matching, then `greet` decides status and body as a pure function of the decoded `name` value (`src/server.js:144-150`, `src/server.js:109-124`).
4. **Presentation layer** — `textHeaders`, `send` and `rawResponse` are the only code that writes a response, and they own the header set, the byte-exact `Content-Length` and the raw HTTP/1.1 framing (`src/server.js:126-193`).
5. **Diagnostics layer** — `describeError` and `logSafely` reduce any thrown value to a fixed label plus allow-listed code and write one stderr line without ever throwing (`src/server.js:152-183`).

No layer calls upward, and only the presentation and diagnostics layers touch I/O. Because the whole service is a single module with one import (`require('node:http')`, `src/server.js:32`), the layers are function boundaries rather than packages — a deliberate choice that keeps the complete request path inside 48 lines and the complete socket path inside 37.

**Key architectural principles and patterns.**

- **Standard library only.** The service and its tests use nothing but Node.js built-ins; both dependency maps are empty (`package.json:10-11`) and the lockfile resolves only the root package (`package-lock.json:6-15`).
- **Policy separated from I/O.** `greet` returns `{ statusCode, body }` and performs no writes; `send` writes and decides nothing (`src/server.js:109-124`, `src/server.js:138-141`). This is the seam that makes the contract testable in-process.
- **Statelessness by construction.** Module scope holds only constants, frozen lookup tables and function declarations (`src/server.js:28-29`); no request data, including the greeted name, is retained, written to disk or logged.
- **Ordered guard chain.** Routing is a fixed precedence of guards — path, then method, then name — yielding 404 → 405 → 400 → 200, and `CONNECT` applies the same order through its own listener (`src/server.js:262-284`, `src/server.js:210-214`).
- **Error boundary (fail-safe containment).** Each listener wraps its whole synchronous body in `try/catch`; a throw becomes a 500 while a replacement response is still writable, and a destroyed connection once it is not, so a fault can never take the process down (`src/server.js:255-298`, `src/server.js:198-231`).
- **Immutable configuration.** `MESSAGES`, `ERROR_LABELS` and `KNOWN_ERROR_CODES` are frozen at definition, so no request can alter a response body or a log label (`src/server.js:46-86`).
- **Strategy injection for fault testing.** `createServer({ greet })` accepts a replacement policy function, which is the only injection point in the system (`src/server.js:248-249`).
- **Side-effect-free import.** `require.main === module` gates start-up, so requiring the module for tests never binds a port (`src/server.js:361-363`).

**System boundaries and major interfaces.**

| Interface | Direction and mechanism | What crosses it | Evidence |
| --- | --- | --- | --- |
| HTTP/1.1 over TCP | Inbound; `server.listen(port)` with no host argument binds the unspecified address (`::` or `0.0.0.0`) | Request line, headers, optional body in; plain-text status line, headers, body out | `src/server.js:351-356`, `README.md:48-49` |
| Node.js HTTP parser | In-process boundary inside the runtime | Parsed `method`/`url` to the listener; native 400/417/431 replies generated by Node before any listener runs | `src/server.js:301`, `README.md:273-275`, `README.md:320-322` |
| `CONNECT` socket hand-off | In-process boundary; Node delivers the raw `net.Socket` instead of a request/response pair | Raw socket handed to `rejectConnect`, which owns it until it closes | `src/server.js:302`, `src/server.js:196-232` |
| Module interface (CommonJS) | Programmatic; `module.exports = { createServer, greet }` | Factory and pure policy function, used by the test suite | `src/server.js:365`, `test/server.test.js:29` |
| Process environment | Inbound, once at start-up; `process.env.PORT` | Port number (unset, blank, digits 0–65535) | `src/server.js:323-329` |
| Process I/O | Outbound; `stdout` readiness line, `stderr` diagnostics, exit code 1 on start-up failure | One `Listening on http://localhost:<port>` line; literal-only fault lines; exit status | `src/server.js:326`, `src/server.js:355`, `src/server.js:343` |

```mermaid
flowchart LR
    subgraph Actors["External actors"]
        Browser["Browser / curl<br/>HTTP/1.1 client"]
        TestRun["node:test suite<br/>in-process and child process"]
        Operator["Operator shell<br/>npm start, PORT"]
    end

    subgraph Runtime["hello-service: one Node.js process, one module"]
        Startup["Start-up lifecycle<br/>parsePort, start"]
        Factory["Server factory<br/>createServer"]
        ReqListener["Request listener<br/>handleRequest"]
        ConnListener["CONNECT listener<br/>rejectConnect"]
        Policy["Greeting policy<br/>greet"]
        Format["Response formatting<br/>textHeaders, send, rawResponse"]
        Diag["Diagnostics<br/>describeError, logSafely"]
    end

    Operator --> Startup
    Startup --> Factory
    Browser -->|"TCP, HTTP/1.1"| Factory
    TestRun -->|"require, createServer"| Factory
    Factory --> ReqListener
    Factory --> ConnListener
    ReqListener --> Policy
    ReqListener --> Format
    ConnListener --> Format
    Format -->|"response bytes"| Browser
    ReqListener --> Diag
    ConnListener --> Diag
    Diag -->|"one stderr line"| Operator
```

### 5.1.2 Core Components Table

| Component Name | Primary Responsibility | Key Dependencies | Integration Points |
| --- | --- | --- | --- |
| Start-up lifecycle (`parsePort`, `start`) | Validate `PORT`, create the server, attach the error listener, bind the port, print the bound port, set exit code 1 on failure | `process.env`, `process.exitCode`, `console` | `createServer`; `server.listen`; operator shell via stdout/stderr |
| Server factory (`createServer`) | Build a fresh, not-yet-listening `http.Server` with both listeners attached; resolve the optional `greet` override | `node:http`, `greet`, `rejectConnect` | `start`, the test suite through `require` |
| Request listener (`handleRequest`) | Drain the body, split the target, apply 404 → 405 → 400 → 200, call the policy, write the reply, contain throws | `req`/`res` objects, `splitTarget`, policy function, `send`, `logSafely` | Node HTTP parser; presentation and diagnostics layers |
| Greeting policy (`greet`) | Pure decision: decoded name to `{ statusCode, body }` using trim, blank fallback and a 50-code-point limit | `MESSAGES`, `MAX_NAME_LENGTH` only | Called by `handleRequest`; unit-testable via `module.exports` |
| Response formatting (`textHeaders`, `send`, `splitTarget`, `rawResponse`) | Single owner of headers, byte-exact `Content-Length`, `nosniff`, HEAD behaviour and raw HTTP/1.1 framing | `Buffer.byteLength`, `http.STATUS_CODES` | Both listeners; the client socket |
| CONNECT listener (`rejectConnect`) | Answer `CONNECT` raw with 405/404, never tunnel, bound the socket lifetime at 5 s, half-close, recover or destroy | Raw `net.Socket`, `CONNECT_SOCKET_TIMEOUT_MS`, `rawResponse` | Node `'connect'` event; diagnostics layer |
| Diagnostics (`describeError`, `logSafely`) | Reduce any thrown value to a built-in class label plus allow-listed code; write one stderr line that cannot throw | Frozen `ERROR_LABELS`, frozen `KNOWN_ERROR_CODES`, `console.error` | Both listeners; `start` error handler; operator stderr |
| Test suite (`test/server.test.js`) | Assert every contract row, both sides of the boundary values, CONNECT, parser boundary, error paths and the real start-up lifecycle | `node:test`, `node:assert`, `node:http`, `node:net`, `node:path`, `node:child_process` | Module exports; loopback sockets; spawned child processes |

Critical considerations, component by component:

- **Start-up lifecycle** — failures never call `process.exit`, because that can truncate pending stderr; they set `process.exitCode = 1` instead (`src/server.js:321-329`, `src/server.js:343`). A post-listen `'error'` event would terminate the process if it had no listener, so the same handler logs and keeps serving (`src/server.js:346-349`).
- **Server factory** — it is the only place a server is created, so a second instance shares no mutable state; each call yields an independent server (`src/server.js:234-246`).
- **Request listener** — its whole body is synchronous, which is why the `catch` sees throws from routing, greeting and the write calls, but not later I/O errors (`src/server.js:251`). Request bodies are drained with `req.resume()`, never buffered (`src/server.js:258`).
- **Greeting policy** — length is counted with `Array.from(name).length`, i.e. Unicode code points, rather than `name.length` (UTF-16 units) or `Intl.Segmenter` (ICU-dependent), so the limit answers identically on every Node build (`src/server.js:116-121`).
- **Response formatting** — `splitTarget` avoids `new URL`, which throws on `//` and would read `//about` as `/`; decoding uses `URLSearchParams`, which never throws on a malformed escape (`src/server.js:143-150`, `src/server.js:278-281`).
- **CONNECT listener** — it uses a fixed 5-second lifetime timer rather than `socket.setTimeout`, whose idle timer restarts on every byte and would let a trickling client hold the socket open (`src/server.js:200-206`).
- **Diagnostics** — labels are literal strings and codes come from a 14-entry allowlist, so a subclass name or error message derived from request data can never reach the console (`src/server.js:54-86`, `src/server.js:152-176`).
- **Test suite** — expectations are written out independently of the module so a change to any response string fails the suite rather than silently changing what is checked (`test/server.test.js:17-19`).

### 5.1.3 Data Flow Description

**Primary flow: a `GET` request.** The client's bytes reach Node's HTTP parser, which produces an `IncomingMessage` carrying `method`, `url` and headers. `handleRequest` first calls `req.resume()` so any body is read and discarded chunk by chunk instead of being buffered — this is what lets a 405 answer a `POST` with a body without stalling the connection on unread input (`src/server.js:256-258`). `splitTarget` then splits `req.url` at the first `?` into `{ path, query }` (`src/server.js:144-150`, `src/server.js:260`). The path guard runs first: anything other than `/` yields `404 Not found.`. The method guard runs second: anything other than `GET` yields `405 Method not allowed.` with `Allow: GET`. Only then is the query decoded once, with `new URLSearchParams(query).get('name')`, which returns the first `name` value or `null` (`src/server.js:262-281`). `greet` transforms that value into a status and body, and `send` writes the head and body from the single header-building function.

**Transformation points.** Each stage narrows the data and none of them retains it:

| Stage | Input | Output | Transformation |
| --- | --- | --- | --- |
| Parser | Raw TCP bytes | `req.method`, `req.url`, headers | Framing removed; method token validated by Node |
| `splitTarget` | `req.url` (e.g. `/?name=%20Ada%20`) | `path`, `query` | Split at the first `?`; no interpretation |
| `URLSearchParams.get('name')` | Query string | `string` or `null` | Percent-decoding, `+` as space, malformed `%` literal, invalid UTF-8 as U+FFFD |
| `greet` | Decoded name | `{ statusCode, body }` | `String.prototype.trim()`, blank fallback, code-point length test, string concatenation |
| `textHeaders` | Body string | Header object | `Buffer.byteLength(body, 'utf8')` becomes `Content-Length` |
| `send` | Status, body, headers | Response bytes | `res.writeHead` then `res.end`; HEAD bodies are suppressed by Node while the declared length stands |

**`CONNECT` flow.** Node routes `CONNECT` past the request listener and hands the raw socket to `rejectConnect` (`src/server.js:302`). That listener arms an unref'd 5-second destroy timer cleared on `close`, attaches an `error` handler that destroys the socket, drains input with `socket.resume()`, builds a complete raw response with `Connection: close`, sets a `committed` flag and half-closes with `socket.end(response)` rather than destroying, because a destroy with input unread would send RST and could cost the client the response (`src/server.js:198-219`).

**Start-up flow.** `start` reads `process.env.PORT` once through `parsePort` (trimmed, digits only, ≤ 65535; unset or blank means 3000), creates the server, attaches the `'error'` listener and calls `server.listen(port)` without a host argument, then prints the port actually bound — which matters when `PORT=0` (`src/server.js:322-356`).

**Key data stores and caches.** There are none. The only data that outlives a request is the frozen constant set compiled into the module: `MESSAGES` (five bodies), `ERROR_LABELS` (eight class labels) and `KNOWN_ERROR_CODES` (fourteen codes) (`src/server.js:46-86`). The only reuse in the system is socket-level: HTTP keep-alive with Node's 5-second idle timeout, and the module cache that keeps the single module loaded (`README.md:271-275`). No per-request value is written to disk, to a cache or to a log — `README.md:324-325` states the guarantee, and `src/server.js:28-29` states the mechanism.

```mermaid
flowchart TD
    Bytes["TCP bytes on the bound port"] --> Parser["Node HTTP parser<br/>validates method token and head"]
    Parser --> ReqObj["IncomingMessage<br/>method, url, headers"]
    ReqObj --> Drain["req.resume<br/>body drained, never buffered"]
    ReqObj --> Split["splitTarget<br/>path + query"]
    Split --> RouteQ{"path equals / ?"}
    RouteQ -- "no" --> R404["404 Not found."]
    RouteQ -- "yes" --> MethodQ{"method equals GET ?"}
    MethodQ -- "no" --> R405["405 Method not allowed.<br/>Allow: GET"]
    MethodQ -- "yes" --> Decode["URLSearchParams.get name<br/>lenient WHATWG decoding"]
    Decode --> Policy["greet<br/>trim, code-point count, choose body"]
    Policy --> Headers["textHeaders<br/>Content-Type, byte Content-Length, nosniff"]
    R404 --> Headers
    R405 --> Headers
    Headers --> Write["res.writeHead + res.end"]
    Write --> Client["Client socket"]
    Policy -.->|"nothing retained"| Retain["No store, no cache, no log of request data"]
```

### 5.1.4 External Integration Points

The service has no outbound integration of any kind: no database, cache, message broker, identity provider, telemetry backend or third-party API appears in the source or in the dependency maps. Every integration point below is either inbound or a boundary with the runtime and the operator's shell.

| System Name | Integration Type | Protocol / Format | Data Exchange Pattern |
| --- | --- | --- | --- |
| HTTP clients (browser, `curl`, `node:http` test client) | Inbound synchronous request/response | HTTP/1.1 over TCP; `text/plain; charset=utf-8` bodies with `nosniff` | One request in, one response out; keep-alive reuse or `Connection: close`; no callbacks, no streaming application protocol |
| `CONNECT` clients (proxies, raw sockets) | Inbound, intercepted before the request listener | HTTP/1.1 `CONNECT`; raw socket hand-off | Raw 405 or 404 with `Connection: close`, then a half-close; a tunnel is never opened |
| Node.js HTTP parser / server runtime | In-process platform boundary | HTTP/1.1 wire format; 16 KiB request-head limit | Node parses and frames; application code receives objects and writes through `res` |
| Operating system TCP stack | Inbound socket binding on the unspecified address | TCP over IPv4 and IPv6 | `listen` on all interfaces; ephemeral port when `PORT=0`; connection accepted, answered, closed |
| npm CLI and the Node.js runtime | Toolchain invocation (`npm install`, `npm start`, `npm test`) | `package.json` scripts, `lockfileVersion` 3 | Declarative invocation; no build, bundler, lint or transpile step exists |
| Operator shell (stdout/stderr) | Outbound one-way output | Plain text lines | Exactly one readiness line on stdout; literal-only fault lines on stderr; exit code 1 on start-up failure |
| Host firewall / local network | Implicit network exposure created by binding all interfaces | TCP | Inbound connections from other hosts on the same network are accepted unless the host denies them |

SLA requirements for those points, as far as the repository defines them — the service declares no contractual SLA, so each guarantee below is the one the code and documentation actually establish:

| System Name | SLA / Guarantee | Evidence |
| --- | --- | --- |
| HTTP clients | Deterministic response: identical request target and method always yield the same status, headers and body; every generated response carries the three common headers and a byte-exact `Content-Length` with no trailing newline | `src/server.js:126-141`, `README.md:266-289` |
| HTTP clients (connection reuse) | Keep-alive idle timeout of 5 seconds (`Keep-Alive: timeout=5`); `Connection: close` honoured on request | `README.md:271-275` |
| HTTP clients (latency) | No stated target. Measured: 1.63 million sequential requests with unique names answered with zero errors | `blitzy/documentation/Project Guide.md` §4 |
| `CONNECT` clients | Rejected socket closes at most 5 seconds after hand-off, whether idle or trickling; measured at about 5.0 s | `src/server.js:200-206`, `blitzy/documentation/Project Guide.md` §4 |
| Node.js parser and native rejections | Native 400 for unrecognised method tokens and 431 for heads over 16 KiB, each with only `Connection: close`, outside the application header guarantee | `README.md:273-275` |
| Operating system TCP stack | No availability commitment; a bind failure is reported and the process exits with code 1 rather than retrying | `src/server.js:333-345` |
| Operator shell | Exit code 1 for invalid `PORT`, port already in use, and other bind failures, each with an exact message; the same cases never leave a half-started listener | `src/server.js:325-345`, `README.md:329-357` |
| Host firewall / local network | None. The listener is unauthenticated and reachable from the local network by design; exposure is an accepted risk requiring trusted networks or host firewall rules | `README.md:48-49`, `blitzy/documentation/Project Guide.md` §6 risk 3 |


## 5.2 Component Details

Every component below lives in `src/server.js` except the test harness, which lives in `test/server.test.js`. Each entry states the component's purpose and responsibilities, the technologies it uses, its key interfaces, its data-persistence requirements and its scaling behaviour. Because the service is stateless, "data persistence" is uniformly "none" — the entries record what the component *does* with data instead.

### 5.2.1 Request Listener (`handleRequest`)

**Purpose and responsibilities.** The single entry point for every request other than `CONNECT`. It drains the request body, splits the target, applies the fixed guard order (404 → 405 → 400 → 200), delegates the greeting decision, writes the response, and contains any throw so the process keeps serving (`src/server.js:252-299`).

- Guard 1 — path: `path !== '/'` returns `404 Not found.` before any method or name check (`src/server.js:263-267`).
- Guard 2 — method: any `req.method` other than `GET` returns `405 Method not allowed.` with `Allow: GET`, which covers `HEAD`, `OPTIONS`, `POST` and the 30 other tokens in `http.METHODS` (`src/server.js:269-275`).
- Guard 3 — name: `new URLSearchParams(query).get('name')` is passed to the policy function; the first `name` value wins, the key is case-sensitive and other parameters are ignored (`src/server.js:277-281`).
- Body handling: `req.resume()` drains and discards any body instead of buffering it, so a 405 to a `POST` with a body never stalls on unread input (`src/server.js:256-258`).

**Technologies and frameworks.** Node.js `http.IncomingMessage` and `http.ServerResponse`; no framework, router, middleware or body parser. The function is entirely synchronous, so its `catch` sees throws from routing, greeting and the write calls, but not from later I/O.

**Key interfaces.**

| Interface | Direction | Contract |
| --- | --- | --- |
| `handleRequest(req, res)` | Inbound from `http.Server` | Returns `void`; every outcome is a written response, a `500`, or `res.destroy()` |
| `options.greet` | Inbound, injected via `createServer` | Function `(rawName) => { statusCode, body }`; defaults to the real `greet` (`src/server.js:249`) |
| `send(res, statusCode, body, extraHeaders)` | Outbound | Only writer of a generated response |
| `logSafely(line)` | Outbound | One stderr line, never throws |
| `stage` | Internal diagnostic state | One of the literals `routing`, `greeting`, `responding` (`src/server.js:254`, `src/server.js:277`, `src/server.js:283`) |

**Data persistence.** None. The decoded name lives in a local variable for the duration of the call and is never stored, logged or written; the body is drained rather than retained.

**Scaling considerations.** Work per request is O(1) in the request size apart from query decoding, which is O(length of the target). The handler awaits nothing, so it never yields the event loop mid-request and interleaving between concurrent requests is limited to Node's own I/O scheduling. Because it holds no state, instances scale horizontally without coordination; the only constraint is Node's single thread per process, so additional concurrency comes from running more processes on distinct ports.

### 5.2.2 Greeting Policy (`greet`)

**Purpose and responsibilities.** The pure decision function at the centre of the service: it converts the decoded `name` value into the status code and exact body, applying ASCII and Unicode whitespace trimming, the blank fallback and a 50-code-point limit (`src/server.js:109-124`).

| Input | Status | Body |
| --- | --- | --- |
| `null` / `undefined` / `''` / whitespace only | 200 | `Hello, world!` |
| 1–50 code points after trimming | 200 | `Hello, <name>!` |
| More than 50 code points after trimming | 400 | `Name must be 50 characters or fewer.` |

**Technologies and frameworks.** Language built-ins only: `String.prototype.trim()` for surrounding whitespace (space, tab, CR, LF, VT, FF, NBSP, BOM, Unicode separators), `Array.from(name).length` for code-point counting, and string concatenation for the body. No escaping, no Unicode normalisation, no `Intl` dependency.

**Key interfaces.** `greet(rawName)` takes a `string`, `null` or `undefined` and returns a fresh `{ statusCode, body }` object on every call — `statusCode` is only ever `200` or `400` (`src/server.js:105-107`). It is exported through `module.exports` so the test suite can call it directly (`src/server.js:365`), and it is the seam replaced by `options.greet`.

**Data persistence.** None, and no side effects: the same argument always yields the same result.

**Scaling considerations.** O(n) in the length of the name, bounded in practice by Node's 16 KiB request-head limit; allocation is one result object plus one concatenated string. Being pure, it is trivially safe across any number of concurrent requests and directly unit-testable.

### 5.2.3 Response Formatting (`textHeaders`, `send`, `splitTarget`, `rawResponse`)

**Purpose and responsibilities.** The only code that produces response bytes. `textHeaders` builds the common header set with a byte-exact `Content-Length` (`src/server.js:126-135`); `send` is the single write path for a managed `ServerResponse` (`src/server.js:138-141`); `splitTarget` splits the request target at the first `?` (`src/server.js:143-150`); `rawResponse` frames a complete HTTP/1.1 response, reason phrase included, for a socket Node's response machinery no longer owns (`src/server.js:185-193`).

| Header | Value | Applies to |
| --- | --- | --- |
| `Content-Type` | `text/plain; charset=utf-8` | Every generated response, including raw `CONNECT` replies |
| `Content-Length` | `Buffer.byteLength(body, 'utf8')` | Every generated response; for `HEAD` it declares the selected body's size although no body is sent |
| `X-Content-Type-Options` | `nosniff` | Every generated response |
| `Allow` / `Connection` | `GET` on 405; `close` on raw `CONNECT` replies | Method rejection and the detached-socket path only |

**Technologies and frameworks.** `Buffer.byteLength` for byte counting (not character count: `Hello, Zoë!` is 11 characters but 12 bytes) and `http.STATUS_CODES` for the raw reason phrase. `Date` and `Connection` on managed responses are added by Node, not by this component.

**Key interfaces.** All four functions are internal to the module; `send` and `rawResponse` are the only functions that write. `splitTarget` returns `{ path, query }` and deliberately avoids `new URL`, which throws on `//` and would misread `//about` as `/` (`src/server.js:143-150`).

**Data persistence.** None; header objects and response strings are constructed per call and discarded.

**Scaling considerations.** O(body bytes) per response, with the body at most 36 bytes. The header set is fixed, so there is no per-request negotiation cost and no format-dependent branching beyond `HEAD`, which Node handles by suppressing the body while preserving the declared `Content-Length` (`README.md:314-317`).

### 5.2.4 CONNECT Listener (`rejectConnect`)

**Purpose and responsibilities.** `CONNECT` never reaches the request listener; Node delivers the raw socket instead (`src/server.js:302`). `rejectConnect` answers it with a raw `405 Method not allowed.` (with `Allow: GET`) when the target is `/`, or a raw `404 Not found.` otherwise, opens no tunnel, bounds the socket's lifetime and closes it (`src/server.js:196-232`).

- **Lifetime bound.** A single `setTimeout(() => socket.destroy(), 5000)` is armed at hand-off, `unref()`d so it never keeps the process alive on its own, and cleared on `close`. `socket.setTimeout` was rejected because its idle timer restarts on every byte, letting a trickling client hold the socket forever through `socket.resume()` (`src/server.js:200-208`).
- **Input handling.** Anything sent after the request head is discarded with `socket.resume()`; the listener never buffers client data.
- **Close discipline.** The reply is delivered with `socket.end(response)` — a half-close — rather than `destroy()`, because a destroy with input unread sends RST and could cost the client the response (`src/server.js:216-219`).
- **Recovery.** On a failure before the reply is committed and while the socket is still writable, a raw 500 is attempted; if that write also fails, both failures are logged and the socket is destroyed (`src/server.js:220-231`).

| Interface | Direction | Contract |
| --- | --- | --- |
| `rejectConnect(req, socket)` | Inbound from the server's `'connect'` event | Owns the socket until it closes; returns `void` |
| `req.url` | Inbound | Read only to choose between the 405 and 404 replies |
| `rawResponse(status, body, extraHeaders)` | Outbound | Builds the complete response with `Connection: close` and no `Date` |
| `logSafely(line)` | Outbound | Emits `(stage: connect)` diagnostics |

**Data persistence.** None; client input is read and discarded, and nothing about the peer is recorded.

**Scaling considerations.** One timer and a small `committed` flag per `CONNECT` socket, with a hard 5-second ceiling on each socket's life, which caps the resources an abusive client can hold. Each socket is O(1) in memory and work.

### 5.2.5 Diagnostics (`describeError`, `logSafely`)

**Purpose and responsibilities.** Turn any thrown value into one stderr line carrying no request data. `describeError` maps the value to a built-in error-class label plus an allow-listed code (`src/server.js:152-176`); `logSafely` writes the line inside its own `try/catch` so a failing console cannot block the recovery that follows (`src/server.js:178-183`).

| Input | Output |
| --- | --- |
| Instance of a built-in error class with an allow-listed `code` | `<Label> [<CODE>]`, e.g. `TypeError [ERR_INVALID_ARG_TYPE]` |
| Instance of a built-in error class with any other code | `<Label>`, e.g. `TypeError` |
| A thrown non-`Error` value | `non-Error value thrown` |
| A value whose `code` or class test throws | `error details unavailable` |

**Technologies and frameworks.** Frozen tables only: `ERROR_LABELS` pairs eight built-in classes with literal labels, with `Error` last because every other class inherits from it (`src/server.js:54-68`); `KNOWN_ERROR_CODES` is a 14-entry allowlist of Node and stream codes such as `ERR_HTTP_HEADERS_SENT`, `ERR_STREAM_DESTROYED`, `ECONNRESET` and `EPIPE` (`src/server.js:70-86`). Messages, stack traces, `err.name` and subclass names are deliberately excluded, since any of them can be built from request data.

**Key interfaces.** `describeError(err) => string` never throws; `logSafely(line) => void` never throws. Three log shapes exist: `Unexpected error while handling a request (stage: <stage>): <label>`, `Could not send the 500 response: <label>` and `Server error: <label>` (`src/server.js:221`, `src/server.js:286`, `src/server.js:348`).

**Data persistence.** None. Lines are written to stderr and not retained by the service; retention is a host-level concern if the operator redirects output to a file.

**Scaling considerations.** Constant work and one write per fault. The bounded label vocabulary makes the output aggregable without a parser and keeps log volume proportional to faults rather than to traffic.

### 5.2.6 Server Factory (`createServer`)

**Purpose and responsibilities.** Build a fresh, independent, not-yet-listening `http.Server` with both listeners attached, so the caller decides where it listens (`src/server.js:234-304`). It is the only place a server is constructed and the only injection seam in the system.

| Option | Type | Default | Purpose |
| --- | --- | --- | --- |
| `options.greet` | function | `greet` | Replacement greeting policy; used when it is a function, otherwise ignored (`src/server.js:249`) |

**Technologies and frameworks.** `http.createServer(requestListener)` plus `server.on('connect', rejectConnect)`. No plugins, no lifecycle hooks, no middleware registration.

**Key interfaces.** `createServer(options?) => http.Server`, exported at `src/server.js:365`. The returned server is inert until the caller calls `listen`. `start()` is one such caller; the test suite is another, binding `127.0.0.1` on an OS-assigned port (`test/server.test.js:162-178`).

**Data persistence.** None. Each call creates a new server; module scope holds no mutable state, so two servers in one process cannot observe each other's requests (`src/server.js:234-246`).

**Scaling considerations.** Because the factory is stateless, a single process can host several independent servers (as the suite does) and several processes can host one each on distinct ports. Scaling is therefore horizontal by process, with no coordination, discovery or shared cache to contend with.

### 5.2.7 Start-up Lifecycle (`parsePort`, `start`, module guard)

**Purpose and responsibilities.** Turn the process environment into a listening server, or fail visibly. `parsePort` validates `PORT` (`src/server.js:306-319`); `start` creates the server, owns the `'error'` handler, binds the port and prints the bound port (`src/server.js:321-357`); the `require.main === module` guard keeps import side-effect free (`src/server.js:359-363`).

| `PORT` value | Result |
| --- | --- |
| Unset, empty, or whitespace only | Defaults to 3000 (`src/server.js:35-38`, `src/server.js:308-313`) |
| Digits only, value ≤ 65535 (leading zeros and padding accepted) | That port; `0` asks the OS to choose (`src/server.js:315-317`, `README.md:83-86`) |
| Anything else (sign, decimal point, letters, out of range) | `Invalid PORT "<value>": expected a whole number from 0 to 65535.`, `process.exitCode = 1`, no listen (`src/server.js:325-329`) |
| Valid but already in use (`EADDRINUSE` before listening) | `Port <port> is already in use. Stop the other process or set PORT to a free port.`, exit code 1 (`src/server.js:336-339`) |
| Valid but unbindable for another reason | `Could not start the server on port <port>: <message>`, exit code 1 (`src/server.js:340-342`) |

**Technologies and frameworks.** `process.env`, `process.exitCode`, `server.listen(port, callback)` and `server.address().port`. `process.exit()` is deliberately avoided because it can truncate pending stderr; failures set the exit code and let the process end naturally (`src/server.js:321`).

**Key interfaces.** The operator-visible contract is one stdout line, `Listening on http://localhost:<port>`, naming the port actually bound — which is how `PORT=0` becomes observable (`src/server.js:354-356`). Binding without a host argument uses the unspecified address, so `localhost` resolves over IPv4 or IPv6, and the service is reachable from the local network (`src/server.js:351-353`, `README.md:48-49`).

**Data persistence.** `PORT` is the only external input and is read once; no configuration file, secret store or environment loader is involved.

**Scaling considerations.** Bind failures fail fast rather than retrying, so orchestration must supply a free port. A post-listen `'error'` event is logged and serving continues; without that listener the event would terminate the process, so one handler serves both the fail-fast and the stay-alive cases (`src/server.js:333-349`).

### 5.2.8 Test Harness (`test/server.test.js`)

**Purpose and responsibilities.** Prove the contract at the byte level rather than through the module's own abstractions. The suite holds 20 top-level tests (T1–T20) in 1,813 lines, runs on `node --test`, and asserts bodies, statuses and headers by hand so a change to any response string fails the suite (`test/server.test.js:17-19`).

| Harness element | Location | Role |
| --- | --- | --- |
| Cleanup registry (`onCleanup`, `runCleanup`, `withCleanupDeadline`) | `test/server.test.js:75-160` | One `t.after` per test runs all registered steps newest first, each under a 10-second deadline; `node:test` skips later hooks once one fails, so a single hook prevents leaks |
| In-process server starter (`startServer`) | `test/server.test.js:160-178` | `createServer(options)`, `listen(0, '127.0.0.1')`, and a cleanup step that calls `closeAllConnections()` before the awaited `close()` |
| HTTP and raw clients (`request`, `rawExchange`, `rawRequest`, `parseRawResponse`, `takeFramedResponse`, keep-alive helpers) | `test/server.test.js:195-544`, `test/server.test.js:785-870` | `agent: false` per request; raw sockets where `http.request` would rewrite the request or hide the framing |
| Child-process lifecycle (`spawnServer`, `stopChild`, `stopChildAfter`, `holdPort`, `findFreePort`, `assertServesWithPort`) | `test/server.test.js:545-746` | Runs the real entry point to assert the readiness line, exit codes and port-in-use behaviour |
| Mocks (`t.mock.method`, `callArguments`) | `test/server.test.js:748-751` | Scoped overrides of `console.error`, `http.STATUS_CODES`, `ServerResponse.prototype.writeHead` and `net.Socket.prototype.end` |

**Technologies and frameworks.** `node:test` with 10-second per-test timeouts, `node:assert`, `node:http` as the client, `node:net` for raw sockets, `node:path` for a platform-correct entry-point path and `node:child_process` to spawn `process.execPath` without a shell (`test/server.test.js:22-32`).

**Key interfaces.** The suite consumes only `{ createServer, greet }` plus the HTTP wire format; it starts and stops its own servers on OS-assigned loopback ports, so no fixed port such as 3000 must be free and no DNS or external network is needed (`test/server.test.js:9-11`).

**Data persistence.** None; fixtures are inline literals, including non-ASCII expectations written as escapes so the file stays ASCII.

**Scaling considerations.** Tests run sequentially, which is what allows process-wide built-ins to be overridden briefly and restored before the next test. Measured wall clock is 844 ms for the full suite on Node v22.23.5 with 20 of 20 passing.

### 5.2.9 Component Interaction Diagram

The diagram shows the two entry paths and the single write path they share. Every arrow into the diagnostics component leaves the request path and produces one stderr line.

```mermaid
flowchart TD
    Client["HTTP client"]
    Socket["TCP socket on the bound port"]

    Client --> Socket

    Socket --> ParserNode["Node HTTP parser"]
    ParserNode -->|"request event"| Handler["handleRequest<br/>routing, method, greet"]
    ParserNode -->|"connect event"| ConnectHandler["rejectConnect<br/>raw reply only"]

    Handler --> Split["splitTarget<br/>path and query"]
    Split --> PolicyFn["greet<br/>pure decision"]
    Handler --> Format["textHeaders and send"]
    ConnectHandler --> RawFmt["rawResponse<br/>Connection: close"]
    PolicyFn --> Format

    Format --> Socket
    RawFmt --> Socket

    Handler --> Diag["describeError and logSafely"]
    ConnectHandler --> Diag
    Diag --> Stderr["stderr: one literal-only line"]

    subgraph Startup["Start-up, once per process"]
        PortFn["parsePort<br/>PORT validation"]
        StartFn["start<br/>listen and print bound port"]
        PortFn --> StartFn
        StartFn --> FactoryFn["createServer<br/>fresh http.Server"]
        FactoryFn --> Handler
        FactoryFn --> ConnectHandler
        StartFn --> ErrListener["server error listener<br/>exit code 1 or keep serving"]
    end

    subgraph Tests["Test harness, separate process or in-process"]
        Harness["test/server.test.js<br/>20 tests"]
        Harness -->|"createServer, greet"| FactoryFn
    end
```

### 5.2.10 State Transition Diagrams

**Request response lifecycle.** A managed response moves from *received* to *completed* or, if a fault occurs after the status line is committed, to *destroyed*. The `headersSent` check is what decides between a 500 and a destroyed connection (`src/server.js:287-298`).

```mermaid
stateDiagram-v2
    [*] --> Received: request event
    Received --> Draining: req.resume
    Draining --> Routed: splitTarget
    Routed --> NotFound: path is not /
    Routed --> MethodChecked: path is /
    NotFound --> HeadWritten: send 404
    MethodChecked --> NotAllowed: method is not GET
    MethodChecked --> Greeting: method is GET
    NotAllowed --> HeadWritten: send 405 with Allow
    Greeting --> HeadWritten: send 200 or 400
    HeadWritten --> Completed: res.end body
    Greeting --> FailedBeforeHead: policy throws
    NotFound --> FailedBeforeHead: write throws
    NotAllowed --> FailedBeforeHead: write throws
    FailedBeforeHead --> Completed: send 500 while headersSent is false
    FailedBeforeHead --> Destroyed: 500 write also throws
    HeadWritten --> Destroyed: throw after headers sent
    Completed --> [*]
    Destroyed --> [*]
```

**`CONNECT` socket lifecycle.** The socket is owned by `rejectConnect` from hand-off, lives at most 5 seconds, and always ends closed. The `committed` flag distinguishes a fault that can still be answered from one that cannot (`src/server.js:198-231`).

```mermaid
stateDiagram-v2
    [*] --> HandedOff: connect event with raw socket
    HandedOff --> TimerArmed: unref 5 second destroy timer
    TimerArmed --> Responding: splitTarget of req.url
    Responding --> Committed: raw 405 or 404 written to socket
    Committed --> HalfClosed: socket.end response
    HalfClosed --> Closed: peer FIN or lifetime timer
    TimerArmed --> Closed: lifetime timer fires while idle or trickling
    Responding --> FailedBeforeCommit: reply construction throws
    FailedBeforeCommit --> Recovered: raw 500 while writable
    Recovered --> HalfClosed
    FailedBeforeCommit --> Closed: socket.destroy when 500 fails
    Committed --> Closed: socket.destroy on later failure
    Closed --> [*]
```

### 5.2.11 Sequence Diagrams for Key Flows

**Named greeting over a managed response.** The happy path touches the parser, the handler, the splitter, the policy and the formatter, and retains nothing.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Node HTTP parser
    participant H as handleRequest
    participant S as splitTarget
    participant G as greet
    participant F as textHeaders and send

    C->>P: GET /?name=Ada HTTP/1.1
    P->>H: request event with req and res
    H->>H: req.resume drains the body
    H->>S: splitTarget of req.url
    S-->>H: path "/" and query "name=Ada"
    H->>G: greet("Ada")
    G-->>H: statusCode 200, body "Hello, Ada!"
    H->>F: send 200 with body
    F-->>C: 200, text/plain, nosniff, Content-Length 11, Hello, Ada!
```

**`CONNECT` rejection.** The raw socket path bypasses the response machinery, so the reply is framed by hand and carries `Connection: close` with no `Date`.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Node HTTP server
    participant R as rejectConnect
    participant T as Lifetime timer
    participant D as logSafely

    C->>P: CONNECT / HTTP/1.1
    P->>R: connect event with req and socket
    R->>T: arm 5000 ms destroy timer, unref
    R->>R: socket.resume discards further input
    R->>R: splitTarget picks 405 for "/"
    R-->>C: HTTP/1.1 405 Method Not Allowed, Allow GET, Connection close
    R->>R: socket.end half-closes
    C-->>R: FIN
    R->>T: clearTimeout on close
    Note over R,D: A throw before commit logs one line and attempts a raw 500, then destroys the socket
```

**Fault after the response is committed.** This path proves the boundary's rule: a 500 is sent only while a replacement response is still possible, and the connection is destroyed otherwise (`src/server.js:285-298`).

```mermaid
sequenceDiagram
    participant C as Client
    participant H as handleRequest
    participant W as res.writeHead
    participant D as logSafely

    C->>H: GET / HTTP/1.1
    H->>W: writeHead 200 and end body
    W-->>C: status line and headers flushed
    W-->>H: throws after the head was sent
    H->>D: Unexpected error while handling a request (stage: responding): Error
    H->>H: headersSent is true, so no 500 is attempted
    H->>C: res.destroy, connection ends before the declared body
    Note over H: The server keeps listening and answers the next request normally
```


## 5.3 Technical Decisions

The decisions below are recorded as the code and documentation settle them, not as an aspiration. Each was made once, applied consistently, and in most cases is asserted by a test, which is why the alternatives can be named precisely.

### 5.3.1 Architecture Style Decisions and Tradeoffs

| Decision | Alternatives Considered | Rationale | Tradeoff Accepted |
| --- | --- | --- | --- |
| One module with function-level layers rather than packages | Separate modules, folders or services per concern | The complete request path is 48 lines and the socket path 37, so package boundaries would add indirection without isolating risk (`src/server.js:196-299`) | No enforced layering: nothing prevents a future change from calling `send` from the policy function |
| Node.js built-in `http` instead of a framework (Express, Fastify) | Any web framework or router package | The contract needs one route, five fixed bodies, six outcomes and a fixed header set; a framework would add a middleware lifecycle without removing logic, and would break the verified zero-dependency gate (`package.json:10-11`) | Routing, header handling and error mapping are hand-written and must be maintained here |
| Fully synchronous request handler | `async` handler with `await`, streaming pipeline | A synchronous body makes the single `try/catch` cover routing, policy and writes, so every throw becomes a 500 or a destroy (`src/server.js:251-298`) | Work longer than an event-loop tick would block other requests; the largest per-request job is bounded by the 16 KiB head limit |
| Exact path equality (`path !== '/'`) with a manual `?` split | `new URL(req.url)`, a router table, prefix matching | `new URL` throws on `//` and would read `//about` as `/`, silently widening the only route (`src/server.js:143-150`) | No trailing-slash tolerance, no path parameters, no case folding; `/About` is a 404 |
| Stateless service with no store | Session store, database, in-memory cache | The response is a pure function of one query value; state would create retention, privacy and coordination obligations with no benefit (`src/server.js:28-29`) | No personalisation, history or rate accounting across requests |
| `CONNECT` answered on the raw socket, never tunnelled | Proxy behaviour, silently accepting and closing, letting Node's default reject | A tunnel would turn an unauthenticated service into an open relay; answering raw keeps the documented contract on every interface (`src/server.js:196-232`) | The reply must be framed by hand, including the reason phrase, and carries no `Date` |
| Bind the unspecified address (all interfaces) | Binding `127.0.0.1` or `::1` only | `localhost` then works over IPv4 and IPv6 and the service is reachable from other hosts on a developer's network (`src/server.js:351-356`, `README.md:48-49`) | The unauthenticated service is exposed to the local network; accepted risk requiring trusted networks or host firewall rules |
| Fail fast at start-up rather than retry | Bind retry loop, exponential backoff | A start-up fault is a configuration error whose exact message and exit code 1 make it diagnosable (`src/server.js:333-345`) | Orchestration must supply a free port; two instances cannot share one |
| Error boundary that answers 500 or destroys the connection | Always answer 500; crash on unexpected error; swallow and close silently | A 500 is truthful only while a replacement response can be written; after the status line is committed, destroying the connection is the only signal that does not lie (`src/server.js:285-298`) | Clients see a truncated response rather than a status code in that case and must reconnect |
| Literal-only diagnostics | Structured logging with messages, stack traces, request data | Messages, stacks, `err.name` and subclass names can all be built from request data; a frozen label vocabulary cannot leak any of it (`src/server.js:54-86`, `src/server.js:152-176`) | Diagnosing a real fault needs a local reproduction, which is why `createServer({ greet })` exists |

### 5.3.2 Communication Pattern Choices

The service uses exactly three communication patterns, and no others appear in the codebase.

| Pattern | Where it is used | Why it was chosen | Constraint it imposes |
| --- | --- | --- | --- |
| HTTP/1.1 request/response over a managed `ServerResponse` | Every method except `CONNECT` | Node frames the response, supplies `Date` and `Connection`, suppresses the body on `HEAD` and adds keep-alive with a 5-second idle timeout for free (`README.md:271-275`) | The service cannot control framing once the status line is committed |
| Raw HTTP/1.1 bytes on a detached socket | `CONNECT` replies and the raw 500 fallback | After the `'connect'` event the response machinery no longer owns the socket, so `rawResponse` frames the message itself with `Connection: close` (`src/server.js:185-193`) | No `Date`, no keep-alive, and the listener must manage half-close and lifetime itself |
| In-process function call | Every layer boundary: handler to policy, handlers to formatting and diagnostics | One process, no IPC, no queue, no RPC; behaviour is directly testable | A fault in any function is a fault in the request path, which is why each listener is wrapped |
| One-way stderr line | Diagnostics to the operator | The only observability channel the service has; plain text keeps it usable with shell redirection (`src/server.js:178-183`) | No acknowledgement, no batching, no remote shipping — and no request data by design |

Not used, and deliberately so: streaming or chunked responses, WebSocket or server-sent events, gRPC, message queues, webhooks and any outbound HTTP client. Request bodies are read and discarded rather than consumed as input, so there is no body-parsing pattern to choose between (`src/server.js:258`).

### 5.3.3 Data Storage Solution Rationale

No data storage solution exists, and the absence is architectural rather than provisional. The runtime data set is one environment variable plus three frozen constant tables (`src/server.js:34-86`).

| Option | Status | Why it is not used |
| --- | --- | --- |
| Relational, document or key-value database | Absent | There is nothing to persist: the response is derived from a single query value and the request is forgotten immediately (`README.md:324-325`) |
| File or object storage | Absent | No `node:fs` import exists next to the single `node:http` import, so no code path can open a path (`src/server.js:32`) |
| In-memory store or module-level mutable state | Absent | Module scope holds only constants, frozen lookup tables and function declarations, so instances share nothing (`src/server.js:28-29`) |
| Session, cookie or token store | Absent | The service has no notion of identity; every request is independent and the `name` value is the only input (`src/server.js:281`) |
| Migration, schema or seed tooling | Absent | A fresh host needs only `npm install`, which downloads nothing and creates no `node_modules` (`README.md:22-31`) |

The consequences are directly observable: any number of instances can run side by side because they share no state, restart is the entire recovery procedure, and there is no retention, deletion or backup obligation to satisfy.

### 5.3.4 Caching Strategy Justification

There is no cache and no cache directive. The header set is exactly `Content-Type`, `Content-Length` and `X-Content-Type-Options`, plus `Allow` on a 405 and `Connection: close` on raw replies; `Cache-Control`, `ETag`, `Last-Modified` and `Expires` are never emitted (`src/server.js:126-135`, `src/server.js:186-193`).

- **No server-side cache is needed.** Each response is O(1) work over a body of at most 36 bytes, so a cache would cost more than the computation it replaced.
- **No HTTP cache directives are emitted.** Because a given request target and method always yield the same body, clients may cache at their own discretion; the service neither encourages nor forbids it.
- **The only reuse is at the socket layer.** HTTP keep-alive reuses connections with a 5-second idle timeout, and Node's module cache keeps the single module loaded; neither is a data cache (`README.md:271-275`).
- **Nothing is invalidated, therefore nothing can be stale.** The frozen `MESSAGES` table is compiled in, so a response can change only by deploying new code (`src/server.js:46-52`).

### 5.3.5 Security Mechanism Selection

| Threat | Mechanism in the code | Evidence | Residual risk |
| --- | --- | --- | --- |
| Cross-site scripting through an echoed name | Plain-text content type plus `X-Content-Type-Options: nosniff`, so `?name=<b>Ada</b>` renders literally; nothing is escaped because nothing is rendered as markup | `src/server.js:126-135`, `README.md:306-307` | None in a browser; a client that reinterprets the body is outside the service's control |
| Log injection or leakage of request data through diagnostics | Frozen class labels, a 14-entry code allowlist and no message, stack or `err.name`; `logSafely` swallows console failures | `src/server.js:54-86`, `src/server.js:152-183` | Fault diagnosis needs a local reproduction |
| Open proxy or tunnel abuse through `CONNECT` | `CONNECT` is answered with a raw 405 or 404, never a tunnel, and the socket is capped at 5 seconds from hand-off | `src/server.js:196-232` | None; no tunnel can be established |
| Resource exhaustion through idle or trickling `CONNECT` sockets | A fixed lifetime timer instead of an idle timer, `unref`'d and cleared on `close` | `src/server.js:200-208` | A socket still lives up to 5 seconds by design |
| Resource exhaustion through unread request bodies | `req.resume()` drains each body chunk by chunk without buffering; memory plateaus rather than growing with upload size | `src/server.js:258`, `blitzy/documentation/Project Guide.md` §4 | Bodies are unbounded in size; Node's 300-second `requestTimeout` is the only ceiling (`Project Guide` §6 risk 6) |
| Oversized response from a hostile name | The 50-code-point limit rejects long names with a 400 before any echo | `src/server.js:116-121` | None |
| Process termination through an unexpected error | A `try/catch` in each listener, plus a `'error'` listener that keeps serving after listening begins | `src/server.js:285-298`, `src/server.js:346-349` | A crash in native code remains outside any application boundary |
| Truncated or ambiguous response framing | One header builder for every generated response and raw replies that carry `Connection: close` | `src/server.js:126-141`, `src/server.js:185-193` | Node's native parser responses (400, 417, 431) sit outside the guarantee (`README.md:273-275`) |

Deliberately absent security mechanisms, each an accepted risk rather than an oversight: **no authentication or authorization** (the service has no principals and no protected resource), **no TLS** (it speaks plain HTTP and expects a fronting proxy if encryption is required), **no rate limiting**, **no CORS headers**, **no request-body size cap**, and **no security headers beyond `nosniff`**. Binding every interface means an unauthenticated instance is reachable from the local network; the project records this exposure as an accepted design risk mitigated by trusted networks or host firewall rules (`blitzy/documentation/Project Guide.md` §6 risks 3 and 4).

### 5.3.6 Decision Tree Diagrams

**Response selection.** One tree governs every managed request. The order of the questions is the contract's precedence rule, so a request that fails two checks is answered by the earlier one (`src/server.js:262-284`).

```mermaid
flowchart TD
    Start["Request reaches handleRequest"] --> HostQ{"Target parses as HTTP/1.1?"}
    HostQ -- "no: unrecognised method token" --> Native400["Node native 400, empty body, Connection close"]
    HostQ -- "yes" --> PathQ{"path equals / ?"}
    PathQ -- "no" --> R404["404 Not found."]
    PathQ -- "yes" --> MethodQ{"method equals GET ?"}
    MethodQ -- "no" --> R405["405 Method not allowed. with Allow GET"]
    MethodQ -- "yes" --> BlankQ{"trimmed name blank or absent ?"}
    BlankQ -- "yes" --> R200W["200 Hello, world!"]
    BlankQ -- "no" --> LenQ{"more than 50 code points ?"}
    LenQ -- "yes" --> R400["400 Name must be 50 characters or fewer."]
    LenQ -- "no" --> R200N["200 Hello, name!"]
    R404 --> Headers["textHeaders: plain text, nosniff, byte Content-Length"]
    R405 --> Headers
    R400 --> Headers
    R200W --> Headers
    R200N --> Headers
```

**Error recovery.** The recovery tree differs between the two listeners only in how "already committed" is detected: `res.headersSent` for a managed response, an explicit `committed` flag for a raw socket (`src/server.js:287`, `src/server.js:216`).

```mermaid
flowchart TD
    Throw["A throw reaches the catch block"] --> LogLine["logSafely one diagnostic with stage label"]
    LogLine --> CommittedQ{"Reply already committed?"}
    CommittedQ -- "yes" --> Destroy["Destroy the connection, keep serving"]
    CommittedQ -- "no" --> WriteQ{"Can a 500 still be written?"}
    WriteQ -- "no" --> Destroy
    WriteQ -- "yes" --> TryWrite["Attempt the 500 response"]
    TryWrite --> OkQ{"Did the write succeed?"}
    OkQ -- "yes" --> Done["Client receives 500 Something went wrong."]
    OkQ -- "no" --> LogRecovery["logSafely: Could not send the 500 response"]
    LogRecovery --> Destroy
```

### 5.3.7 Architecture Decision Records

| ID | Decision | Status | Consequence |
| --- | --- | --- | --- |
| ADR-1 | Runtime and HTTP layer are Node.js built-ins (`node:http`) with zero third-party dependencies | Accepted; verified by the package gate | No dependency upgrade or advisory surface; the HTTP layer's behaviour is the runtime's, e.g. native 400/417/431 replies |
| ADR-2 | Single-file, function-level layered module with a pure policy core | Accepted | Complete path auditable in one file and unit-testable; layering enforced by convention only |
| ADR-3 | Every generated response is plain text with `nosniff` and a byte-exact `Content-Length` | Accepted; asserted by T1–T20 | No HTML, templating or content negotiation; echoed names are inert |
| ADR-4 | Routing is exact-path equality with a manual `?` split, order 404 → 405 → 400 → 200 | Accepted; asserted by T8, T9, T18 | No trailing-slash tolerance, path parameters or prefixes; precedence is part of the public contract |
| ADR-5 | Name length is measured in Unicode code points after trimming, with no normalisation | Accepted; asserted by T5–T7 | Identical results on every Node build; a grapheme cluster such as a multi-person emoji counts as several code points |
| ADR-6 | `CONNECT` is answered raw with 405 or 404, never tunnelled, and its socket is bounded by a fixed 5-second lifetime timer | Accepted; the mechanism deviates from the original "idle timeout" wording and awaits sign-off (`Project Guide` §5.2 row 1) | No open-proxy exposure and no unbounded socket; the reply carries no `Date` and always closes the connection |
| ADR-7 | Error containment answers 500 only while a replacement response can be written, and destroys the connection otherwise | Accepted; asserted by T13, T19, T20 | Clients must reconnect after a post-commit fault; the process keeps serving |
| ADR-8 | Diagnostics emit a class label from a frozen table plus an allow-listed error code, never messages or request data | Accepted; asserted by T13, T20 | No data leakage through logs; real faults require local reproduction |
| ADR-9 | `PORT` is read once, trimmed, and validated as digits in 0–65535, with exit code 1 and exact messages on failure | Accepted; asserted by T14–T16 | No configuration file, no hot reload, no retry loop |
| ADR-10 | The server binds the unspecified address and runs without authentication, TLS or rate limiting | Accepted by design (`Project Guide` §6 risk 3) | Reachable from the local network over IPv4 and IPv6; a fronting proxy is required for any wider exposure |
| ADR-11 | Request bodies are drained and discarded rather than parsed, with no size cap in application code | Accepted (`Project Guide` §6 risk 6) | Prompt responses even mid-upload; memory plateaus, and the only ceiling is Node's 300-second `requestTimeout` |
| ADR-12 | Start-up is gated by `require.main === module` and the module exports `{ createServer, greet }`, with an injectable policy | Accepted; used by every test | Importing the module never binds a port, and the 500 path is testable without patching process built-ins |


## 5.4 Cross-Cutting Concerns

The concerns in this sub-section are the ones every request depends on. In this service they are deliberately minimal and each absence is a recorded decision rather than an unfinished feature: there is no metrics endpoint, no tracing, no authentication and no backup. What remains is a fixed response contract, one stderr channel, an explicit error boundary and a restart-based recovery story.

### 5.4.1 Monitoring and Observability

No observability backend, agent, metrics endpoint or health probe exists in the repository. The service's total output is one readiness line on stdout, literal-only fault lines on stderr, and its exit code.

| Signal | Where it appears | What it establishes | Limitation |
| --- | --- | --- | --- |
| Readiness line | stdout, once per start: `Listening on http://localhost:<port>` | The process parsed `PORT` and bound a port; it names the port actually bound, including an OS-assigned one | Printed before any request; says nothing about later health |
| Start-up failure message | stderr, then exit code 1 (`src/server.js:326`, `src/server.js:337-342`) | Misconfiguration or an unbindable port, with the port named | No retry, so the operator must correct the cause |
| Fault line | stderr, one per fault, carrying stage and label (`src/server.js:221`, `src/server.js:286`, `src/server.js:348`) | That a request failed and where in the pipeline | No counts, timestamps, request identity or stack trace by design |
| Exit code | Process status | 1 for start-up failure, 0 after a normal stop | No distinction between fault kinds beyond the message |
| TCP reachability | The listening socket | That the process accepts connections | A reachable listener does not prove the contract still holds |

Practical probing therefore rests on the contract itself rather than on an instrumentation surface: `curl -i http://localhost:<port>/` returning `200 OK` with `Hello, world!` and `Content-Length: 13` is the strongest available liveness and correctness check (`README.md:165-209`). The project records that `lsof -i :<port>` is the tool for diagnosing a port that appears free but is not, because a port held on only one address family may not raise `EADDRINUSE` on macOS (`blitzy/documentation/Project Guide.md` §6 risk 4). There is no `/health`, `/metrics` or `/ready` route, and any such path returns `404 Not found.` like every other non-`/` target (`src/server.js:263-267`).

### 5.4.2 Logging and Tracing Strategy

The service has two log channels and no tracing. Neither channel has levels, timestamps, request identifiers or correlation fields, because none of those can be emitted without carrying information about the request.

| Channel | Format | Emitted when | Data deliberately excluded |
| --- | --- | --- | --- |
| stdout | `Listening on http://localhost:<port>` | Once, after a successful bind (`src/server.js:355`) | Everything except the bound port |
| stderr | `Unexpected error while handling a request (stage: <stage>): <label>` | A request or `CONNECT` failure, before recovery (`src/server.js:221`, `src/server.js:286`) | Message, stack, `err.name`, subclass name, request target, headers, body, remote address |
| stderr | `Could not send the 500 response: <label>` | The 500 write itself failed (`src/server.js:227`, `src/server.js:292`) | Same as above |
| stderr | `Server error: <label>` | A server `'error'` event after listening began (`src/server.js:348`) | Same as above |

`<stage>` is always one of four literals — `routing`, `greeting`, `responding` on the request path and `connect` on the socket path — so a line localises a fault without describing the request (`src/server.js:254`, `src/server.js:277`, `src/server.js:283`, `src/server.js:221`). `<label>` comes from the frozen `ERROR_LABELS` table and, when the code matches the allowlist, an allow-listed code in brackets (`src/server.js:152-176`). Every write goes through `logSafely`, which wraps `console.error` in `try/catch`, so a console that throws (for example because its stream closed) cannot prevent the client's recovery response (`src/server.js:178-183`, `test/server.test.js:1757-1813`).

**Tracing.** Absent: no trace or span identifiers, no context propagation, no correlation between a fault line and a request, and no access log. A fault line cannot be tied back to a specific request even by an operator with full log access — the tradeoff recorded as ADR-8. Log volume is proportional to faults, never to traffic, and retention is whatever the host does with the stream if the operator redirects it.

### 5.4.3 Error Handling Patterns

Error handling is uniform and stated in three rules: every listener body is wrapped; a 500 is written only while a replacement response can still be written; the process keeps serving in every case short of a start-up failure.

| Failure class | Detection point | Handling | What the client sees |
| --- | --- | --- | --- |
| Request parsing (unrecognised method token, oversized head, unsupported `Expect`) | Node's parser, before any listener | Node's own reply; the service is never invoked | 400, 431 or 417 with only `Connection: close` |
| Policy or routing throw before the head is written | `catch` in `handleRequest`, `headersSent` false | One log line, then `500 Something went wrong.` through the normal `send` path | `500` with the three common headers and `Content-Length: 21` |
| Write failure after the head is committed | `catch` in `handleRequest`, `headersSent` true | One log line, then `res.destroy()`; no 500 is attempted | Status line and headers only, connection closed before the declared body |
| The 500 itself cannot be written | Nested `catch` around `send(res, 500, ...)` | Second log line, then `res.destroy()` | Connection closed with nothing further |
| `CONNECT` failure before commit | `catch` in `rejectConnect`, `committed` false, socket writable | One log line, raw 500 with `Connection: close` | `500 Something went wrong.` as raw bytes |
| `CONNECT` failure after commit or with the 500 unwritable | Same `catch` | Log line(s), then `socket.destroy()` | Nothing, or the partial raw reply, then close |
| Server `'error'` after listening | `server.on('error')` with `listening` true | One log line; serving continues; this listener also prevents the unhandled `'error'` event from ending the process | Nothing; subsequent requests are served normally |
| Start-up failure | `server.on('error')` with `listening` false, or `parsePort` returning `null` | Exact message on stderr, `process.exitCode = 1`, no listen | Connection refused; the process exits |

Two structural choices make the boundary work. First, the request handler is fully synchronous, so the `catch` sees throws from routing, the policy call and the write calls rather than only the first tick of an asynchronous operation (`src/server.js:251`). Second, both handlers test the committed state before attempting a recovery response — `res.headersSent` on a managed response, an explicit `committed` boolean on a raw socket — because a second status line on a committed connection is worse than a closed connection (`src/server.js:216-230`, `src/server.js:287-294`).

**Request-path error flow.**

```mermaid
flowchart TD
    ReqIn["Request enters handleRequest"] --> TryBlock["try: drain, split, route, greet, send"]
    TryBlock --> OkQ{"Anything thrown?"}
    OkQ -- "no" --> Answered["Response written, stage responding"]
    OkQ -- "yes" --> LogOne["logSafely: stage label plus error label"]
    LogOne --> SentQ{"res.headersSent ?"}
    SentQ -- "true" --> DestroyMgr["res.destroy, connection ends"]
    SentQ -- "false" --> Try500["send 500 Something went wrong."]
    Try500 --> WriteOkQ{"Write succeeded?"}
    WriteOkQ -- "yes" --> Answered500["Client receives 500 with Content-Length 21"]
    WriteOkQ -- "no" --> LogTwo["logSafely: Could not send the 500 response"]
    LogTwo --> DestroyMgr
    DestroyMgr --> KeepServing["Process keeps listening"]
    Answered500 --> KeepServing
    Answered --> KeepServing
```

**`CONNECT` error flow.** The socket path mirrors the request path but owns the socket outright, so every branch ends in `socket.end` or `socket.destroy`, and the lifetime timer guarantees closure even when nothing throws.

```mermaid
flowchart TD
    HandOff["connect event: raw socket handed to rejectConnect"] --> TryConn["try: arm 5 s timer, resume, splitTarget, rawResponse"]
    TryConn --> ConnOkQ{"Anything thrown?"}
    ConnOkQ -- "no" --> HalfClose["socket.end raw 405 or 404, Connection close"]
    ConnOkQ -- "yes" --> LogConn["logSafely: stage connect"]
    LogConn --> CommittedQ{"committed ?"}
    CommittedQ -- "true" --> DestroyConn["socket.destroy"]
    CommittedQ -- "false" --> WritableQ{"socket.writable ?"}
    WritableQ -- "false" --> DestroyConn
    WritableQ -- "true" --> Raw500["socket.end raw 500"]
    Raw500 --> RawOkQ{"Write succeeded?"}
    RawOkQ -- "yes" --> Closed["Socket half-closed and closed"]
    RawOkQ -- "no" --> LogRecovery["logSafely: Could not send the 500 response"]
    LogRecovery --> DestroyConn
    HalfClose --> Closed
    Closed --> KeepListening["Process keeps listening"]
    DestroyConn --> KeepListening
```

### 5.4.4 Authentication and Authorization Framework

There is no authentication, no authorization and no identity of any kind. The service has no users, no credentials, no tokens, no sessions, no cookies, no roles and no protected resource: every request that reaches the listener has identical authority and the only input it can influence is the greeting text (`src/server.js:109-124`, `src/server.js:281`).

| Control | Status | Consequence |
| --- | --- | --- |
| Authentication (Basic, bearer, API key, mTLS) | Absent; no header is inspected anywhere in the source | Anyone who can reach the port can use the service |
| Authorization / roles | Absent; there is one route and every caller is treated the same | No privilege model to misconfigure |
| Sessions, cookies, CSRF tokens | Absent; no `Set-Cookie` is emitted and no cookie is read | Nothing to hijack; no cross-site request forgeries with side effects, because no request has a side effect |
| Rate limiting or quotas | Absent in application code | Throughput is bounded only by the process and the network; a fronting proxy must enforce limits |
| Transport security (TLS/HTTPS) | Absent; `node:http` only, no certificate or key handling | Traffic is plaintext; encryption requires a proxy or tunnel in front |
| Network restriction | Absent; the listener binds every interface (`src/server.js:351-356`) | The instance is reachable from the local network unless the host firewall denies it |

The design consequence is explicit in the project's risk register: exposure is accepted because the service returns only fixed plain-text content, echoes names as inert text with `nosniff`, never tunnels `CONNECT`, and stores nothing; anything wider than a trusted network requires a proxy that terminates TLS and authenticates callers (`blitzy/documentation/Project Guide.md` §6 risk 3).

### 5.4.5 Performance Requirements and SLAs

The repository defines no contractual SLA, no latency target and no throughput target. The figures below are the ones it does establish — either as hard limits inherited from the runtime, or as measurements recorded during runtime validation.

| Dimension | Limit or requirement | Measured or declared | Evidence |
| --- | --- | --- | --- |
| Response determinism | Same request target and method always yields the same status, headers and body | Asserted for every interface row by T1–T20 | `README.md:277-289`, `test/server.test.js:871-1813` |
| Per-request work | Constant, except O(length of the target); body at most 36 bytes | One route, five bodies, no I/O per request | `src/server.js:109-141` |
| Sustained load | No stated target | 1.63 million sequential requests with unique names, zero errors, file descriptors returning to baseline | `blitzy/documentation/Project Guide.md` §4 |
| Upload handling | Bodies drained without buffering | Uploads from 128 MiB to 4 GiB, memory levelling off near 136 MiB | `blitzy/documentation/Project Guide.md` §4, §6 risk 6 |
| Request head size | 16 KiB, enforced by Node | Larger heads get Node's native 431 | `README.md:273-275` |
| Request timeout | 300 seconds, Node's default `requestTimeout` | The only ceiling on a slow or unbounded body | `blitzy/documentation/Project Guide.md` §6 risk 6 |
| Keep-alive idle timeout | 5 seconds | Advertised as `Keep-Alive: timeout=5` | `README.md:271-275` |
| Rejected `CONNECT` socket lifetime | At most 5 seconds from hand-off | About 5.0 s in probes, idle, trickling and post-500 alike | `src/server.js:200-206`, `blitzy/documentation/Project Guide.md` §4 |
| Suite wall clock | Project expectation: under one second | 844 ms on Node v22.23.5 (20 of 20 passing); about 0.97 s on macOS arm64 | `npm test` in this checkout, `blitzy/documentation/Project Guide.md` §3 |
| Concurrency model | One event loop per process, no worker threads, no cluster module | Concurrency comes from running additional processes; no shared state to coordinate | `src/server.js` contains no `async`, no `cluster`, no `worker_threads` |

**Scalability implications.** Because the service holds no state, scale-out is horizontal and needs no coordination: additional instances require only distinct ports (`src/server.js:234-246`). Scale-up within a process is bounded by Node's single thread, and the synchronous handler means a single request's work blocks others for its duration — safe here because the work is bounded by the 16 KiB head and a 36-byte body, but a constraint any added I/O would break.

### 5.4.6 Disaster Recovery Procedures

Recovery in this service is a restart, because there is nothing to restore.

| Property | Value | Reason |
| --- | --- | --- |
| Recovery point objective (RPO) | Zero data loss, trivially | No datum is ever persisted; the service's entire state is its source code plus `PORT` (`src/server.js:28-29`) |
| Recovery time objective (RTO) | The time to run `npm start` and print one line | No migration, seed, cache warm-up or dependency install is required (`README.md:22-46`) |
| Backup and restore | Not applicable | Nothing to back up; the deployment artifact is the source tree |
| Replication and failover | Not implemented | Instances are interchangeable but independent; traffic routing is outside the service |
| Data corruption exposure | None | No store exists to corrupt |
| Configuration recovery | Re-supply `PORT` | The only external input, read once per start (`src/server.js:323`) |

| Failure | Detection | Recovery procedure |
| --- | --- | --- |
| Process stopped (deploy, crash, host restart) | Connection refused; no readiness line | Start it again with `npm start`; confirm the `Listening on http://localhost:<port>` line and a `200` for `GET /` |
| Port already in use | `Port <port> is already in use. Stop the other process or set PORT to a free port.` and exit 1 | Stop the other process, or start with a free `PORT` (`README.md:329-337`) |
| Invalid `PORT` | `Invalid PORT "<value>": expected a whole number from 0 to 65535.` and exit 1 | Correct or clear the variable; the server never listens with a bad value (`README.md:339-347`) |
| Other bind failure | `Could not start the server on port <port>: <message>` and exit 1 | Choose a different port, or correct the permission the message names (`README.md:349-357`) |
| Runtime fault during a request | One stderr line; connection 500 or destroyed | No action: the server keeps serving, because each listener contains its own failure (`README.md:291-294`) |
| Server `'error'` event after listening | `Server error: <label>` on stderr | Investigate with a local reproduction; serving continues meanwhile (`src/server.js:346-349`) |
| Unbounded request body | Rising memory under sustained large uploads | Restart the process; front it with a proxy that caps body size if it is ever exposed (`Project Guide` §6 risk 6) |
| Loss of the runtime baseline | Host upgraded past the declared engine range, or security advisories against Node 20 | Reinstall on a maintained LTS (22 or 24) and rerun `npm test`; the suite passes on 20 and 22 (`Project Guide` §3, §6 risk 1) |

Two limits of this story belong in any operational plan: rejected `CONNECT` sockets are bounded by a 5-second lifetime timer that no automated test asserts, so a regression would go unnoticed (`Project Guide` §6 risk 5), and cross-platform behaviour has been verified only on macOS arm64, so a restored instance on Windows or Linux is unproven (`Project Guide` §5.2 row 7).


## 5.5 References

- `src/server.js` — the entire service (365 lines): constants and frozen tables (34–86), `greet` (109–124), `textHeaders`/`send` (127–141), `splitTarget` (144–150), `describeError`/`logSafely` (152–183), `rawResponse` (186–193), `rejectConnect` (196–232), `createServer` with `handleRequest` (248–304), `parsePort`/`start` (307–357), module guard and exports (361–365)
- `src/` — folder containing the single source file, confirming one module and no framework code
- `test/server.test.js` — the 20-test suite and its harness: cleanup registry (75–160), `startServer` (160–178), HTTP and raw clients (195–544), keep-alive probes (785–870), child-process lifecycle helpers (545–746), mocks (748–751), tests T1–T20 (871–1813)
- `test/` — folder containing the suite plus two non-executed placeholder files (`test/main.py`, `test/README.md`)
- `package.json` — name, version, `private`, `type: commonjs`, `main`, `engines.node >=20`, `start`/`test` scripts, empty dependency maps
- `package-lock.json` — `lockfileVersion` 3 with only the root entry, establishing the zero-dependency posture
- `README.md` — requirements and runtime baseline (6–14), install and run (22–49), `PORT` rules (51–113), test instructions (115–149), example requests (151–264), response-header guarantee and twelve-row behaviour matrix (266–289), error and statelessness statements (291–325), troubleshooting (327–362)
- `blitzy/documentation/Project Guide.md` — measured evidence: coverage figures and suite results (§3), runtime validation including the 1.63-million-request load run, body-drain plateau and 5.0 s CONNECT probes (§4), compliance matrix and seven documented divergences (§5), risk register (§6), remaining work (§2)
- `blitzy/` and `blitzy/documentation/` — folders holding the project guide, the only non-code documentation branch in the repository

No external or web sources were consulted: every statement in this section rests on the repository files listed above, and the runtime facts (Node v22.23.5, 35 entries in `http.METHODS`, 20 of 20 tests passing in 844 ms) were observed by running the project's own commands in this checkout.


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Applicability Determination

**Core Services Architecture is not applicable for this system.**

The repository deploys one thing: a single Node.js process running one CommonJS module. Every pattern this section would otherwise describe — service boundaries negotiated across a network, discovery, load balancing between services, circuit breaking, retries between services — presumes at least two independently deployable components. This system has one, so those mechanisms have no subject. The evidence is direct and complete:

| Evidence | What it establishes | Source |
| --- | --- | --- |
| One production entry point, `start: node src/server.js` | The deployment unit is a single process started by one script | `package.json:9` |
| Zero declared dependencies; lockfile resolves only the root package | No framework, RPC runtime, broker client or registry client exists to build a second component with | `package.json:10-11`, `package-lock.json:6-15` |
| Ten tracked files, none of them infrastructure | No container, orchestration, IaC, service descriptor or pipeline definition exists | Whole-tree search; cross-referenced in 3.6.3 and 3.6.7 |
| One import in the entire source (`node:http`) and no outbound client | The service never calls another process, service, database or API | `src/server.js:32`, `src/server.js:109-322` |
| One route, five frozen response bodies, no store | The whole service is a pure function of one query value, so there is no contract to divide between services | `src/server.js:46-52`, `src/server.js:263-284` |

The remaining areas of the section prompt are still answered below, at the scale the system actually has. A single process still has a boundary, a communication surface, a scale-out story and a failure story; what it does not have is a distributed one. Table 6.1-1 records which requested area applies.

**Table 6.1-1 — Applicability of the requested core-services areas**

| Requested area | Applicability to `hello-service` | Addressed in |
| --- | --- | --- |
| Service boundaries and responsibilities | Applicable, with exactly one boundary: the listening socket | 6.1.2.1 |
| Inter-service communication patterns | Not applicable; the only traffic is inbound HTTP/1.1 from clients | 6.1.2.2 |
| Service discovery mechanisms | Not applicable; addressing is static host and port, with no registry | 6.1.2.3 |
| Load balancing strategy | Not implemented in the process; external balancing is enabled by statelessness | 6.1.2.4 |
| Circuit breaker patterns | Not applicable; the service has no outbound dependency to protect against | 6.1.2.5 |
| Retry and fallback mechanisms | Retry absent by design; fallback exists as a three-rung response ladder | 6.1.2.6 |
| Scalability design | Applicable in single-process form: horizontal by process count, no vertical concurrency gain | 6.1.3 |
| Resilience patterns | Applicable: containment, restart recovery and a degradation ladder; redundancy and failover are not | 6.1.4 |
| Required diagrams | Three figures covering interaction, scale-out and resilience | 6.1.5 |

The architectural rationale behind the single-unit design — one module with function-level layers, built-in HTTP, no framework, no store, fail-fast start-up — is recorded decision by decision in 5.3.1 and as ADR-1 through ADR-12 in 5.3.7.


### 6.1.2 Service Components

#### 6.1.2.1 Service boundary and responsibility

The service boundary is one listening TCP socket bound to every interface on a single port. Inside it, the responsibility is single and complete: turn one HTTP request into one of five fixed plain-text bodies, or into a fixed rejection, using nothing but the request target and method.

Table 6.1-2 states the properties that define the boundary as it is actually configured.

**Table 6.1-2 — Boundary properties of the single service component**

| Property | Value as implemented | Evidence |
| --- | --- | --- |
| Unit of deployment | One OS process, started by `npm start` → `node src/server.js`, which listens only when run directly | `package.json:9`, `src/server.js:361-363` |
| Exposed surface | HTTP/1.1 on one port, unspecified address (dual-stack `::` or `0.0.0.0`); only `/` serves content | `src/server.js:351-356`, `src/server.js:263-267` |
| State carried across requests | None; module scope holds constants, frozen lookup tables and function declarations only | `src/server.js:28-29`, `src/server.js:34-86` |
| Outbound dependencies | None; the file's only import is `node:http` | `src/server.js:32` |
| Configuration input | `PORT` environment variable, read once at start-up | `src/server.js:307-329`, `src/server.js:323` |
| Internal decomposition | Function-level layers inside one module, not services (see 5.1.1 and 5.1.2) | `src/server.js:109-322` |

**Responsibilities inside the boundary.** The service-level components are functions, and each owns one stage of the request or socket path. Table 6.1-3 groups them by the responsibility each carries at the service level; the per-function component table with all critical considerations is in 5.1.2.

**Table 6.1-3 — Service-level responsibilities and their owners**

| Responsibility | Owner | Evidence |
| --- | --- | --- |
| Accept and answer managed HTTP requests; apply 404 → 405 → 400 → 200 precedence | `handleRequest`, reached through `createServer` | `src/server.js:248-304` |
| Own `CONNECT` sockets outright; answer raw 405/404, never tunnel, bound socket lifetime at 5 s | `rejectConnect`, attached to the server's `'connect'` event | `src/server.js:196-232`, `src/server.js:302` |
| Validate configuration, bind the port, report it, exit 1 on start-up failure | `parsePort` and `start` | `src/server.js:307-357` |
| Frame every response with the fixed header set and a byte-exact `Content-Length` | `textHeaders`, `send`, `rawResponse` | `src/server.js:126-193` |
| Reduce a fault to a literal label plus allow-listed code and write it to `stderr` without throwing | `describeError`, `logSafely` | `src/server.js:152-183` |

**Responsibilities deliberately outside the boundary.** Authentication, authorization, sessions, TLS, rate limiting, caching directives, persistence and request-body parsing are all absent; each absence is a recorded decision rather than an unfinished component (5.3.5, 5.4.4, and ADR-10 in 5.3.7). Anything that needs those capabilities — encryption, caller identity, traffic limits — must be supplied by infrastructure in front of the process, because the process itself offers no seam for them.

#### 6.1.2.2 Inter-service communication patterns

There are no inter-service communication patterns, because there is no second service. What exists is a small set of inbound and operator-facing channels, each with a fixed framing rule. Table 6.1-4 lists every channel in the system, and no other channel appears in the source.

**Table 6.1-4 — Every communication channel present in the system**

| Channel | Direction and mechanism | What crosses it | Evidence |
| --- | --- | --- | --- |
| Managed HTTP/1.1 response | Inbound request to outbound reply through Node's `ServerResponse`; Node adds `Date` and keep-alive headers | Method, target and headers in; status line, three fixed headers and a body of at most 36 bytes out | `src/server.js:252-299`, `README.md:266-289` |
| Raw HTTP/1.1 on a detached socket | Inbound `CONNECT`, answered by hand-framed bytes with `Connection: close`; no tunnel is opened | A raw 405 or 404 reply, then a half-close | `src/server.js:186-232` |
| In-process synchronous function call | Internal; handler to policy, handlers to formatting and diagnostics | Plain values (`req`, `res`, `{ statusCode, body }`) | `src/server.js:281-284`, `src/server.js:138-141` |
| One-way `stderr` line | Outbound to the operator's shell | Literal label, stage and allow-listed code; never request data | `src/server.js:179-183`, `src/server.js:221`, `src/server.js:286` |
| One-way `stdout` line | Outbound to the operator's shell, once per start | `Listening on http://localhost:<port>` | `src/server.js:355` |

Absent, and verifiable by name in `src/server.js`: RPC or gRPC, message queues, event buses, webhooks, shared databases, cache clients, streaming or chunked responses, WebSocket, and any outbound HTTP client. The reasons behind the three patterns that were chosen over their alternatives are recorded in 5.3.2.

#### 6.1.2.3 Service discovery mechanisms

No service discovery mechanism exists. There is no registry, no self-registration, no heartbeat, no DNS-based discovery, no sidecar and no service metadata endpoint. A caller reaches the service only by being configured with a host and port.

**Table 6.1-5 — Discovery capabilities and what stands in for each**

| Capability | Present? | What stands in for it |
| --- | --- | --- |
| Registry or directory lookup | No | Static host and port supplied by the operator; documentation uses `http://localhost:3000` | 
| Address advertisement | Partial | The one `stdout` line naming the bound port is the only machine-parseable address publication, and it is printed once per start | 
| Liveness or health endpoint | No | Any path other than `/` returns `404 Not found.`; a probe must use `GET /` and check for `200` with `Hello, world!` | 
| Instance identity or metadata | No | Instances are indistinguishable; they share no state and hold no identity | 
| Ephemeral port support | Yes | `PORT=0` lets the operating system choose a port, which the readiness line then reports | 

Evidence for each row: `README.md:96-113` (documented static URLs), `src/server.js:355` (readiness line), `src/server.js:263-267` (404 for every non-`/` path), `src/server.js:234-246` (no shared state between servers), `src/server.js:315-318` and `README.md:83-86` (`PORT=0` and the reported bound port).

The operational consequence is that adding, moving or replacing an instance requires a change on the caller side or in a proxy configuration, neither of which this repository supplies.

#### 6.1.2.4 Load balancing strategy

The service contains no balancer, and needs none of its own: it is built so that any external balancer works without coordination. Table 6.1-6 states the property a balancer depends on for each balancing concern.

**Table 6.1-6 — What the service provides to an external balancer**

| Balancing concern | What the service provides | Evidence |
| --- | --- | --- |
| Session affinity | Not needed — no session, cookie or per-client state exists, so any instance can answer any request | `src/server.js:28-29`, `src/server.js:234-246` |
| Response equivalence | Identical target and method always produce identical bytes, so balancing cannot change the answer | `src/server.js:109-141`, `README.md:277-289` |
| Reachability from a balancer | Binds the unspecified address, so the port is reachable over IPv4 and IPv6 on every interface | `src/server.js:351-356`, `README.md:48-49` |
| Original-client information | None — no `X-Forwarded-For`, `Forwarded` or `X-Real-*` handling exists, and no response depends on the caller | Search of `src/server.js` for those header names returns no match |
| Balancing granularity | HTTP keep-alive is on with a 5-second idle timeout, so a balancer balances per connection, not per request | `README.md:271-275` |
| Health signal for the balancer | Only `GET /` returning `200 Hello, world!`; there is no dedicated health path | `src/server.js:263-284`, `README.md:165-173` |

Two constraints follow from that table. First, because keep-alive is enabled, requests pipelined on one connection all reach the same instance; a balancer that needs per-request distribution must not reuse upstream connections. Second, because there is no health endpoint, a balancer's health check consumes the same route as real traffic and must assert both status and body to distinguish a working instance from a reachable one — a bare TCP check cannot tell the two apart (see 5.4.1).

#### 6.1.2.5 Circuit breaker patterns

No circuit breaker exists, in any form: no failure counter, no open/half-open/closed state, no threshold, no probe, no fallback dependency. The pattern is not applicable because the service has no outbound dependency whose failure could cascade — no database, cache, broker, identity provider or remote API is contacted at any point (`src/server.js:32` is the only import).

The two mechanisms that occupy the same design role at request scale are:

| Role a circuit breaker would play | What the service does instead | Evidence |
| --- | --- | --- |
| Stop calling a failing dependency | There is no dependency to stop calling; each request is answered from in-process constants | `src/server.js:109-141` |
| Isolate one failure from the next caller | Each listener wraps its whole body in `try/catch`, so a fault costs one response, never the process | `src/server.js:251-298`, `src/server.js:198-231` |
| Bound time spent on a failing path | The `CONNECT` socket carries a fixed 5-second lifetime cap from hand-off, and Node's own timeouts bound request handling | `src/server.js:200-206`, 5.4.5 |

If an outbound dependency is ever added, nothing in this repository would protect it: there is no timeout configuration, no retry budget and no breaker state to extend.

#### 6.1.2.6 Retry and fallback mechanisms

**Retry.** The service never retries. Start-up failure is terminal: an invalid `PORT`, a port already in use, or any other bind error prints one exact message, sets `process.exitCode = 1` and stops (`src/server.js:325-345`). There is no bind retry loop, no exponential backoff and no `Retry-After` header on any response. The decision and its rationale — a start-up fault is a configuration error, and an exact message plus exit code 1 makes it diagnosable — are recorded in 5.3.1 and as ADR-9 in 5.3.7.

**Fallback.** Fallback exists inside a single response, as a ladder that never lies to the client. Table 6.1-7 states each rung, its guard and what the client observes.

**Table 6.1-7 — The response fallback ladder**

| Rung | Guard that selects it | What the client observes | Evidence |
| --- | --- | --- | --- |
| 1. Selected response | No throw during routing, policy or write | The route's own `200`, `400`, `404` or `405` with the three fixed headers | `src/server.js:262-284` |
| 2. Request-scoped 500 | A throw before the head was written (`!res.headersSent`) | `500 Something went wrong.` with `Content-Length: 21` | `src/server.js:287-293` |
| 3. Connection destroyed | Head already committed, or the 500 write itself threw | Status line and headers only, then a closed connection; the client must reconnect | `src/server.js:291-297` |
| 2′. Raw 500 on a `CONNECT` socket | `!committed && socket.writable` on the socket path | A hand-framed `500` with `Connection: close` | `src/server.js:222-229` |
| 3′. Socket destroyed | `CONNECT` reply committed, or the raw 500 failed | Nothing further; the socket is destroyed | `src/server.js:230` |

Two configuration fallbacks sit outside the response path and are worth naming because they are the only defaults in the system: a `PORT` that is unset or blank falls back to 3000 (`src/server.js:307-313`), and a `createServer` option whose `greet` is not a function falls back to the built-in policy (`src/server.js:249`). Node's own native replies — the 400 for an unrecognised method token, the 417 for an unsupported `Expect`, the 431 for a head over 16 KiB — occur before any listener runs and are outside this ladder entirely (`README.md:273-275`, `README.md:320-322`).


### 6.1.3 Scalability Design

#### 6.1.3.1 Horizontal and vertical scaling approach

Scaling in this system is horizontal by process replication and nothing else. Table 6.1-8 states each direction, the mechanism available, and the measured or structural limit.

**Table 6.1-8 — Scaling directions and their limits**

| Direction | Mechanism available | Limit imposed by the code | Evidence |
| --- | --- | --- | --- |
| Horizontal (out) | Start additional `node src/server.js` processes, each with its own `PORT` | None from the code: instances share no mutable state, so they need no coordination | `src/server.js:234-246`, `src/server.js:307-329` |
| Vertical (up) | None inside a process | No `cluster` module, no `worker_threads`, no asynchronous work: one event loop serves every connection, so extra cores help only as additional processes | `src/server.js:251-299` (single synchronous handler); no `cluster` or `worker_threads` match in `src/server.js` |
| Port allocation | One port per process | Two processes on one host cannot share a port; the second exits 1 with `Port <port> is already in use…` | `src/server.js:333-345`, `README.md:329-337` |
| Ephemeral assignment | `PORT=0` lets the operating system choose | The chosen port is discoverable only from the `stdout` readiness line | `src/server.js:315-318`, `src/server.js:354-356` |
| Scale to zero / from zero | Stop or start the process | No state to load, no cache to warm, no dependency to install | `README.md:22-46`, 5.4.6 |

The consequence for capacity work is that "adding capacity" and "adding processes" are the same operation, and the second is bounded only by the host's ports, memory and CPU. Because each process is stateless, out-of-order starts and stops are safe: no instance is more authoritative than another, and none holds a lock, a lease or a queue position.

#### 6.1.3.2 Auto-scaling triggers and rules

No auto-scaling trigger, threshold or rule is defined anywhere in the repository, and none can be inferred from the process, because the process publishes no signal a controller could act on. Table 6.1-9 lists the signals an external autoscaler could use and confirms what the system supplies for each.

**Table 6.1-9 — Signals available for an external autoscaler**

| Signal | Available from this service? | Basis |
| --- | --- | --- |
| Request rate, latency or error counters | No | No metrics endpoint, counter or access log exists; `/metrics` and `/health` both return `404 Not found.` (`src/server.js:263-267`) |
| Queue depth or backlog | No | There is no application queue; the only backlog is the kernel's accept queue for the listening socket |
| Per-fault signal | Yes, uncounted | One `stderr` line per fault, carrying a stage label and error label but no timestamps or totals (`src/server.js:221`, `src/server.js:286`, `src/server.js:348`) |
| Liveness or readiness probe | No dedicated route | A probe must use `GET /` and assert `200` with `Hello, world!` (`README.md:165-173`) |
| Readiness line | Yes, once per start | `Listening on http://localhost:<port>` on `stdout` (`src/server.js:355`) |
| Process resource use | Externally | CPU and resident memory are observable only from the host's process accounting, since 5.4.1 records no instrumentation surface |

An autoscaler therefore has to be configured outside this repository, driven by host CPU or by external probe latency, and must health-check on `GET /`. Because log volume is proportional to faults rather than to traffic (5.4.2), log rate is not a usable scaling signal either.

#### 6.1.3.3 Resource allocation strategy

Each process allocates one event loop and takes only what a request needs for as long as it needs it. Table 6.1-10 records how each resource is allocated and what ceiling applies.

**Table 6.1-10 — Per-process resource allocation**

| Resource | Allocation strategy | Ceiling or measured behaviour | Evidence |
| --- | --- | --- | --- |
| CPU / concurrency | One thread per process; each request handled synchronously to completion | Bounded by the 16 KiB request head and a response body of at most 36 bytes, so no single request can hold the loop for long | `src/server.js:251-298`, `README.md:273-275` |
| Memory | No per-request retention; request bodies drained chunk by chunk with `req.resume()` instead of buffered | Plateaus near 136 MiB under uploads from 128 MiB to 4 GiB | `src/server.js:258`, `blitzy/documentation/Project Guide.md` §4, §6 risk 6 |
| File descriptors | One per connection, released when the response ends or the socket closes | Return to baseline after 1.63 million sequential requests with no leak | `blitzy/documentation/Project Guide.md` §4 |
| Timers | One per `CONNECT` socket, `unref`'d so a timer alone can never keep the process alive | Fixed 5-second lifetime, cleared on `close` | `src/server.js:203-206` |
| Response buffers | Strings held in the frozen `MESSAGES` table, shared by every response | Five bodies, the longest 36 bytes | `src/server.js:46-52` |
| Ports | One per process, from `PORT` | `0`–`65535`, validated at start-up | `src/server.js:307-319` |
| Configuration | One environment variable, read once | No pool sizes, no worker counts, no timeouts to tune | `src/server.js:323` |

No container resource request or limit exists anywhere in the tree (3.6.3), so the actual allocation of CPU shares and memory caps is the operator's decision, and the figures above are the ones the process will use on its own.

#### 6.1.3.4 Performance optimization techniques

The optimizations below are the ones the code actually implements. Each removes work from the request path rather than tuning it.

- **No I/O on the request path.** A response is derived from frozen constants, so no request awaits a disk, a network call or a lock (`src/server.js:46-52`, `src/server.js:109-141`).
- **Bodies drained, never buffered.** `req.resume()` discards each chunk as it arrives, which keeps resident memory flat under multi-gigabyte uploads and lets a 405 be answered while a body is still arriving (`src/server.js:256-258`, asserted by T9 at `test/server.test.js:1076`).
- **Manual target split instead of URL parsing.** `splitTarget` cut at the first `?` and compares the path by strict equality, avoiding the exceptions `new URL` raises on `//` and the allocation of a URL object per request (`src/server.js:143-150`, `src/server.js:263-267`).
- **One header builder for every response.** `textHeaders` computes `Content-Length` once from the body's UTF-8 byte length, and `rawResponse` reuses it for hand-framed replies, so framing logic exists in one place (`src/server.js:126-135`, `src/server.js:186-193`).
- **Connection reuse left to the runtime.** HTTP keep-alive with a 5-second idle timeout removes per-request connection setup without application work (`README.md:271-275`).
- **Timers that cannot hold the process open.** The `CONNECT` lifetime timer is `unref`'d, so an idle socket, not the timer, is what keeps the process alive (`src/server.js:204-206`).
- **Nothing logged on the success path.** Log volume is proportional to faults, so steady-state logging costs nothing (`src/server.js:179-183`, 5.4.2).
- **Single synchronous pass.** One pass from parser callback to `res.end` avoids an event-loop turn per request, at the cost that any added I/O would block the loop (5.3.1).

#### 6.1.3.5 Capacity planning guidelines

The repository declares no throughput target, latency target or service-level objective (5.4.5), so capacity planning here starts from measured behaviour and structural limits rather than from a stated requirement. The guidelines below follow directly from what the code and the recorded measurements show.

| Planning input | Value available | How to use it |
| --- | --- | --- |
| Unit of capacity | One process = one event loop | Add processes, not resources, to raise capacity; a larger host helps only through more processes |
| Measured endurance | 1.63 million sequential requests with unique names, zero errors, descriptors back to baseline (`Project Guide` §4) | Treat as a leak-free soak result, not as a throughput rating: the repository records no requests-per-second or latency figure |
| Resident memory per process | Plateau near 136 MiB under sustained large uploads (`Project Guide` §4, §6 risk 6) | Size hosts for the plateau plus the Node runtime baseline, and cap uploads at a proxy if the port is exposed |
| Descriptor budget | Approximately one per concurrent connection; idle keep-alive connections hold one for up to 5 seconds | Plan descriptor limits and balancer connection pools against concurrent connections, not request rate |
| Port budget | One port per process | Reserve a port range per host, or use `PORT=0` and read the port from the readiness line |
| Shared-resource sizing | None to do | No database pool, cache, broker or lock exists to size |
| Health monitoring | `GET /` only | Alert on probe failure per instance, since no counter or metric can be aggregated instead |
| Timeout ceilings | Node's 300-second `requestTimeout` is the only bound on a slow body; keep-alive idle 5 s; request head 16 KiB | Treat any client that can hold a connection open as bounded only by those inherited limits |


### 6.1.4 Resilience Patterns

#### 6.1.4.1 Fault tolerance mechanisms

Fault tolerance operates at three levels: inside a request, inside the process, and at start-up. Table 6.1-11 maps each failure mode to the mechanism that contains it and to what the client observes.

**Table 6.1-11 — Failure modes and their containment**

| Failure mode | Containment mechanism | Client-visible outcome | Evidence |
| --- | --- | --- | --- |
| Throw in routing, policy or the write calls before the head is sent | `try/catch` around the whole synchronous handler body | `500 Something went wrong.`, one `stderr` line, process keeps serving | `src/server.js:251-298` |
| Write failure after the head is committed | Committed-state check, then `res.destroy()` | Truncated response, connection closed, no false status | `src/server.js:287-297` |
| Throw inside the `CONNECT` listener | `try/catch` with a `committed` flag and a `socket.writable` check | Raw 500, or a destroyed socket | `src/server.js:198-231` |
| A `console` that throws while logging | `logSafely` wraps every `console.error` call | Recovery proceeds unaffected | `src/server.js:178-183`, `test/server.test.js:1757-1813` |
| Method token the parser rejects, head over 16 KiB, unsupported `Expect` | Node's parser answers before any listener runs | Native 400, 431 or 417 with `Connection: close` | `README.md:273-275`, `README.md:320-322` |
| Client sends a body while the request is rejected | `req.resume()` drains input so a 405 neither stalls nor buffers | Prompt 405 with the connection staying in step | `src/server.js:258`, `test/server.test.js:1076` |
| `CONNECT` client that idles or trickles bytes | Fixed 5-second lifetime timer armed at hand-off, `unref`'d and cleared on `close` | Socket closed at about 5 s | `src/server.js:200-206`, `Project Guide` §4 |
| Server `'error'` event after listening began | A listener that logs and keeps serving; without it the event would end the process | Nothing; later requests are answered normally | `src/server.js:346-349` |
| Start-up misconfiguration or bind failure | Exact message on `stderr`, `process.exitCode = 1`, no listener left half-started | Connection refused; process exits | `src/server.js:325-345` |

Two structural choices make this table work, and both are recorded in 5.3.1: the request handler is fully synchronous, so the single `catch` sees throws from routing, the policy call and the writes rather than only the first tick of an asynchronous operation; and both listeners test committed state before attempting a replacement response, because a second status line on a committed connection is worse than a closed one. The per-failure-class view of the same boundary, including both recovery flowcharts, is in 5.4.3.

#### 6.1.4.2 Disaster recovery procedures

Recovery is a restart, because there is nothing to restore. Table 6.1-12 states the properties of that story.

**Table 6.1-12 — Recovery properties**

| Property | Value | Reason |
| --- | --- | --- |
| Recovery point objective | No data can be lost | The service persists nothing; its entire state is the source tree plus `PORT` (`src/server.js:28-29`, `src/server.js:323`) |
| Recovery time objective | The time to run `npm start` and see one line on `stdout` | No install, migration, seed, cache warm-up or dependency check is required (`README.md:22-46`) |
| Restore procedure | Re-run the process from the same tree | There is no backup artefact to restore (5.4.6) |
| Configuration recovery | Re-supply `PORT`, or accept the default 3000 | The only external input, read once per start (`src/server.js:307-329`) |
| Verification after restart | `GET /` returns `200` with `Content-Length: 13` and `Hello, world!` | The only liveness signal available; no health route exists (5.4.1) |

The recovery runbook is five steps, all of them documented behaviour: start the process with `npm start` or `PORT=<free port> npm start`; read the bound port from the `Listening on http://localhost:<port>` line; probe `GET /` and compare status, `Content-Length: 13` and body; if `stderr` reported `Invalid PORT` or `Port <port> is already in use…` and the exit status was 1, correct the cause and start again; otherwise treat the instance as recovered, since there is no state to reconcile (`README.md:33-86`, `README.md:327-357`).

Two limits belong in any recovery plan. Shutdown is ungraceful — no `SIGTERM` or `SIGINT` handler and no `server.close()` exists — so a stop, restart or deploy drops keep-alive connections and any in-flight response instead of draining them. And rejected `CONNECT` sockets are bounded by a 5-second timer that no automated test asserts, so a regression in that bound would go unnoticed (`Project Guide` §6 risk 5).

#### 6.1.4.3 Data redundancy approach

Data redundancy is not applicable for this system. There is no datastore to replicate, no file to snapshot and no cache to rebuild: the only durable artefacts are the ten tracked files, and the only runtime data are the constants compiled into the module — `MESSAGES`, `ERROR_LABELS` and `KNOWN_ERROR_CODES`, all frozen (`src/server.js:46-86`). No `node:fs` import exists next to the single `node:http` import, so no code path can open, write or copy a path (`src/server.js:32`); the storage rationale is recorded in 5.3.3.

Table 6.1-13 states what redundancy would otherwise protect and what serves that purpose here.

**Table 6.1-13 — Redundancy concerns and their disposition**

| Concern | Disposition |
| --- | --- |
| Replication of stored data | Not applicable — nothing is stored between requests |
| Backup and point-in-time restore | Not applicable — the deployment artefact is the source tree in version control |
| Consistency between instances | Trivially satisfied — instances are identical and hold no state that could diverge (`src/server.js:234-246`) |
| Corrupted or partial state after a crash | Impossible by construction — a restart begins from the same frozen constants |
| Configuration divergence across instances | The only variable, `PORT`, is per-instance by necessity and changes nothing a client can observe (`src/server.js:323`) |

#### 6.1.4.4 Failover configurations

No failover configuration exists in the repository: no second process, no supervisor or service descriptor, no container restart policy, no leader election, no health-check-driven replacement and no proxy upstream group (3.6.5, 3.6.7). Table 6.1-14 records each element of a failover configuration and what, if anything, stands in for it.

**Table 6.1-14 — Failover elements**

| Element | Present? | Stand-in or consequence |
| --- | --- | --- |
| Redundant instance | Not provided | Can be started by hand on a different `PORT`; nothing starts it automatically |
| Automatic restart on exit | No | The operator or an external supervisor restarts the process; the exit code distinguishes configuration failure from a clean stop (`src/server.js:343`) |
| Traffic switch to a healthy instance | No | Requires an external balancer or DNS change; the service offers no upstream group and no redirect |
| Failover readiness signal | No dedicated route | A standby is "ready" when its readiness line is printed and `GET /` answers (`src/server.js:355`, 5.4.1) |
| State hand-over during failover | Not needed | No session, lease or lock exists to transfer, so any instance can take over any request immediately |

The property that makes failover safe is worth stating plainly: because instances are stateless and structurally identical, failover needs no coordination, no quorum and no state transfer. The repository nonetheless supplies no automation, so a failover event costs the requests in flight on the failed process and the keep-alive connections it held.

#### 6.1.4.5 Service degradation policies

Degradation is explicit, ordered and recorded in the response contract rather than negotiated at runtime. Table 6.1-15 states the ladder from a full response down to a refused start.

**Table 6.1-15 — Degradation ladder**

| Level | Trigger | Policy applied | Effect the client sees |
| --- | --- | --- | --- |
| Full service | Request within every limit | Normal response from the frozen `MESSAGES` table | `200` with the greeting |
| Protocol rejection | Oversized name, unknown path, non-`GET` method, `CONNECT` | Reject rather than serve a reduced answer | `400`, `404` or `405` with `Allow: GET`; `CONNECT` never tunnelled (`src/server.js:196-232`) |
| Request-scoped failure | Unexpected throw before the head is written | Answer truthfully with a generic body; log without request data | `500 Something went wrong.` (`src/server.js:285-293`) |
| Connection-level failure | Head already committed, or the 500 unwritable | Abandon the response rather than mislabel it | Connection closed mid-response; client reconnects (`src/server.js:295-297`) |
| Refusal to run | Invalid `PORT`, port in use, other bind failure | Fail fast with an exact message and exit code 1; no partial listener | Connection refused (`src/server.js:325-345`) |

What the service deliberately does not do, and what it therefore cannot do under load:

- **No load shedding or admission control.** No `429`, `503` or `Retry-After` is ever emitted; a search of `src/server.js` for those tokens returns no match. Requests are accepted until the kernel's accept queue, descriptors or CPU say otherwise.
- **No rate limiting, quota or priority class.** Every caller has identical weight (5.4.4).
- **No partial or reduced-content responses.** Each response is one of five fixed bodies, so there is no degraded page, no cached fallback and no stale-while-revalidate path.
- **No graceful drain.** Shutdown terminates the process without closing listeners or finishing in-flight responses, since no signal handler or `server.close()` call exists.
- **No circuit-breaker open state.** There is no dependency whose failure could trip one (6.1.2.5).

The one degradation policy the service does enforce beyond the response ladder is the `CONNECT` socket cap: because Node's request timeouts no longer cover a socket handed to the `'connect'` listener, the listener bounds its life itself at 5 seconds from hand-off, whether the client is idle, trickling or already answered (`src/server.js:200-206`, recorded as ADR-6 in 5.3.7).


### 6.1.5 Required Diagrams

All four figures below describe the same single service unit from different angles. Each is labelled, each states what it establishes, and each cites the code the structure comes from.

**Figure 6.1-1 — Service interaction graph: one bound socket, two listeners, no outbound edge**

```mermaid
flowchart LR
    subgraph Outside["Outside the service boundary"]
        Browser["HTTP client<br/>browser or curl"]
        ConnectClient["CONNECT client<br/>proxy or raw socket"]
        Operator["Operator shell<br/>npm start with PORT"]
    end
    subgraph Unit["hello-service: one process, one port, one module"]
        Socket["Listening socket<br/>listen(port), unspecified address"]
        ReqListener["Request listener<br/>handleRequest"]
        ConnListener["CONNECT listener<br/>rejectConnect"]
        Policy["Greeting policy<br/>greet"]
        Format["Response formatting<br/>textHeaders, send, rawResponse"]
        Diag["Diagnostics<br/>describeError, logSafely"]
    end
    Operator -->|"PORT, read once at start"| Socket
    Browser -->|"HTTP/1.1 request"| Socket
    ConnectClient -->|"CONNECT"| Socket
    Socket --> ReqListener
    Socket --> ConnListener
    ReqListener --> Policy
    ReqListener --> Format
    ConnListener --> Format
    Format -->|"managed response"| Browser
    Format -->|"raw bytes, Connection close"| ConnectClient
    ReqListener --> Diag
    ConnListener --> Diag
    Diag -->|"one stderr line per fault"| Operator
```

*What it establishes:* exactly two entry points into application code and no edge leaving the boundary outward — the service has no downstream node to draw, because `src/server.js` contains no outbound client (`src/server.js:32`, `src/server.js:196-304`). The layered version of the same pipeline, with data transformations, is Figure 5.1 in 5.1.3.

**Figure 6.1-2 — Interaction per connection type: managed response versus raw `CONNECT`**

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant N as Node.js HTTP parser
    participant L as handleRequest
    participant K as rejectConnect
    participant S as Client socket

    C->>N: request line, headers, optional body
    alt Method is CONNECT
        N->>K: raw socket hand-off, 5 s timer armed
        K->>S: raw 405 on / or 404 otherwise, Connection close
        K->>S: half-close with end, timer cleared on close
    else Any other recognised method
        N->>L: method, url, headers
        L->>L: drain body, split target, apply 404 then 405 then 400
        L->>S: 200, 400, 404 or 405 with the fixed header set
        Note over L,S: A throw yields 500 while the head is unwritten,<br/>otherwise the connection is destroyed
    end
```

*What it establishes:* the two listeners share one framing function but not one control path — a `CONNECT` socket is owned outright by `rejectConnect`, which frames the reply by hand and bounds its life, while a managed request flows through `handleRequest` and Node's response machinery (`src/server.js:186-232`, `src/server.js:252-303`). The full response matrix per interface row is in `README.md:277-289`.

**Figure 6.1-3 — Scalability architecture: process-level scale-out, single event loop inside**

```mermaid
flowchart TB
    subgraph Fleet["Scale out across processes: no shared state"]
        Balancer["External balancer or DNS<br/>not supplied by this repository"]
        P1["Process 1<br/>PORT=3000"]
        P2["Process 2<br/>PORT=3001"]
        PN["Process N<br/>PORT=0, OS-assigned"]
        Balancer --> P1
        Balancer --> P2
        Balancer --> PN
    end
    subgraph Inside["Scale up inside one process: bounded by one event loop"]
        Accepted["Concurrent connections<br/>accepted by the kernel"]
        Loop["Single thread<br/>synchronous handleRequest"]
        Answer["Constant-work answer<br/>no I/O, no await"]
        Accepted --> Loop
        Loop --> Answer
    end
    NoState["Nothing to coordinate<br/>frozen constants only, no store, no session"]
    P1 -.-> NoState
    P2 -.-> NoState
    PN -.-> NoState
```

*What it establishes:* capacity is added by starting processes, not by enlarging one, because a process has one event loop and no `cluster` or `worker_threads` usage; and any balancing layer is external, enabled by the absence of mutable state (`src/server.js:234-246`, `src/server.js:251-299`, `src/server.js:307-329`). Port allocation and the `EADDRINUSE` failure are in 6.1.3.1.

**Figure 6.1-4 — Resilience pattern implementation: the containment ladder**

```mermaid
flowchart TD
    Entry["Request or CONNECT hand-off reaches a listener"]
    Try["try: drain input, split target, decide, write"]
    ThrewQ{"Anything thrown?"}
    RungOne["Rung 1: selected response<br/>200, 400, 404 or 405"]
    LogLine["logSafely: one stderr line<br/>stage plus error label"]
    CommittedQ{"Reply already committed?"}
    RungTwo["Rung 2: 500 Something went wrong."]
    RungThree["Rung 3: destroy the connection"]
    Serving["Process keeps listening"]
    Cap["CONNECT sockets only<br/>unref'd 5 s lifetime timer"]
    Entry --> Try
    Try --> ThrewQ
    ThrewQ -- "no" --> RungOne
    RungOne --> Serving
    ThrewQ -- "yes" --> LogLine
    LogLine --> CommittedQ
    CommittedQ -- "no, and writable" --> RungTwo
    RungTwo --> Serving
    CommittedQ -- "yes, or the 500 failed" --> RungThree
    RungThree --> Serving
    Entry -.-> Cap
    Cap -.-> Serving
```

*What it establishes:* every fault ends in one of three states — a truthful status, a truthful generic 500, or a closed connection — and never in a stopped process (`src/server.js:198-231`, `src/server.js:285-298`, `src/server.js:346-349`). The ladder's conditions, guards and client-visible effects are tabulated in 6.1.4.5, and the two recovery flowcharts that separate the request path from the socket path are in 5.4.3.


### 6.1.6 References

- `src/server.js` — the entire service: constants and frozen tables (lines 34–86), `greet` (109–124), `textHeaders`/`send`/`splitTarget` (127–150), `describeError`/`logSafely`/`rawResponse` (153–193), `rejectConnect` with the 5-second socket lifetime (196–232), `createServer` (248–304), `parsePort`/`start` and the `require.main` guard (307–363), and the two exports (365). Established every boundary, communication channel, containment mechanism, fallback rung and single-process scaling limit documented in 6.1.2 through 6.1.5, and confirmed the absence of outbound calls, `cluster`, `worker_threads`, signal handlers, `server.close()` and any health or metrics route.
- `package.json` — the single production entry point (`start: node src/server.js`), the test script, `main`, `type`, `engines.node >=20` and both empty dependency maps, which establish that the deployment unit is one file and one process.
- `package-lock.json` — `lockfileVersion` 3 with the root package as the only entry, confirming that no dependency could supply a second component.
- `README.md` — the documented contract at lines 266–289 (headers, keep-alive `timeout=5`, 16 KiB head limit, per-row response matrix), the static `localhost:3000` addressing examples (96–113), `PORT` rules and `PORT=0` (51–93), the run and stop instructions (33–46), the `GET /` probe expectation (165–173), and the troubleshooting messages used in the recovery runbook (327–357).
- `test/server.test.js` — the 20-test suite that evidences connection-level behaviour: `keepAliveExchange` (470) and `keepAliveRequests` (785) over raw sockets, `rawExchange` (317), `spawnServer`/`stopChild` lifecycle helpers (545, 626), `holdPort` (658), the 5 s `IO_TIMEOUT_MS` (58), and T9's mid-body 405 assertion (1076); also T13, T19 and T20 for the 500-or-destroy boundary and log privacy.
- `blitzy/documentation/Project Guide.md` — the recorded measurements used for capacity and recovery statements: 1.63 million sequential requests with zero errors and descriptors returning to baseline, memory plateau near 136 MiB under 128 MiB–4 GiB uploads, `CONNECT` sockets closing about 5.0 s after hand-off (§4); the risk register entries for unbounded bodies (§6 risk 6), untested `CONNECT` lifetime cap (§6 risk 5) and network exposure (§6 risk 3); and the unverified Windows/Linux parity row (§5.2 row 7).
- `src/` — contains `src/server.js` and nothing else: no modules, build configuration or dependency manifest in the folder.
- `test/` — contains the suite plus two non-test placeholders (`README.md`, `main.py`), confirming that no integration, contract or load test infrastructure exists beyond the single suite file.
- `blitzy/documentation/` — contains only `Project Guide.md`, the source of the measured figures above.
- No web sources were used: every statement in this section rests on the repository, and no external fact was required. No attachments were supplied with this project.


## 6.2 Database Design

### 6.2.1 Applicability Determination

**Database Design is not applicable to this system.**

`hello-service` contains no database, no datastore client, no schema, no migration and no code path that can reach a persistent store. Its entire runtime data set is a handful of frozen constants compiled into `src/server.js` plus one environment variable read once at start-up. Nothing a request carries is retained, written, indexed or replicated, so every area this section would otherwise specify — entities, indexes, partitions, replicas, backups, migrations, retention, query plans, pools — has no subject in the repository.

The determination is structural rather than a matter of unfinished work. The service's single import is `node:http` (`src/server.js:32`), so no module exists that could open a socket to a data store, and absence of `node:fs` in the same file means no code path can read or write a file either.

**Table 6.2-1 — Evidence for the non-applicability finding**

| Evidence | What it establishes | Source |
| --- | --- | --- |
| `dependencies: {}` and `devDependencies: {}`; lockfile resolves only the root package | No driver, ORM, query builder, migration tool or embedded engine is installed, so none can be loaded | `package.json:10-11`, `package-lock.json:1-16` |
| The only `require` in the product source is `node:http` | No data-access module is reachable from the request path | `src/server.js:32` |
| Module scope holds only `const` bindings and function declarations | No mutable store, registry, session table or cache map exists between requests | `src/server.js:28-29`, `src/server.js:34-86` |
| Request bodies are discarded chunk by chunk with `req.resume()` | Payload data is never buffered, let alone persisted | `src/server.js:256-258` |
| The README states the guarantee for operators | The absence of storage is a documented contract, not an oversight | `README.md:3`, `README.md:324-325` |
| The project guide requires no data service to run or test | Provisioning a host needs Node only — no database, cache, credentials or network access | `blitzy/documentation/Project Guide.md:260` |

A whole-tree text search for persistence vocabulary (`sqlite`, `postgres`, `mysql`, `mongo`, `redis`, `database`, `fs.write`, `writeFile`, `migration`, `schema`, and the common ORM names) returns two matches, and both are denials: `README.md:9` ("no third-party packages, databases, external services or API keys") and `blitzy/documentation/Project Guide.md:260`. No configuration file, SQL file, migration directory or environment binding for a data store exists.

The sections below therefore answer the prompt at the scale the system actually has: for each requested database concern they record what is absent, what occupies the same design role in memory, and the consequence an operator or reviewer must plan around. Table 6.2-2 maps the requested areas to their disposition, all within the scope this repository covers; the wider technology inventory behind the finding is in 3.5 Databases & Storage, and the single-process architecture that makes storage unnecessary is in 6.1 Core Services Architecture.

**Table 6.2-2 — Disposition of every requested database area**

| Requested area | Disposition for `hello-service` | Addressed in |
| --- | --- | --- |
| Schema design (entities, models, indexes, partitions, replication, backup) | Not applicable as a database schema; the logical data model consists of five modules-level constant tables and two scalars | 6.2.2 |
| Data management (migration, versioning, archival, storage/retrieval, caching) | Not applicable; the schema evolves through source control and process restart only | 6.2.3 |
| Compliance (retention, backup and fault tolerance, privacy, audit, access control) | Partly applicable in the negative: no retention surface, no audit trail, no in-process access control | 6.2.4 |
| Performance optimization (query optimization, caching, pooling, read/write splitting, batching) | Not applicable; there is no query, pool or split to optimize, and the measured memory plateau is the only data-side limit | 6.2.5 |
| Required diagrams (schema, data flow, replication architecture) | Delivered as a logical data model, an in-memory data flow and an explicit no-replication figure | 6.2.6 |


### 6.2.2 Schema Design

#### 6.2.2.1 Entity Relationships

No persistent entity model exists. The only "entities" in the system live for the duration of one request or for the life of the process, and the only relationship between them is derivation: a request is turned into exactly one response, and both are discarded or re-derived independently on the next request.

```mermaid
erDiagram
    REQUEST ||--|| DECISION : "derives"
    DECISION ||--|| RESPONSE : "selects body"
    DECISION }o--|| MESSAGE_LITERAL : "reads one of five"
    RESPONSE }o--|| HEADER_SET : "framed by"
    FAULT ||--|| ERROR_LABEL : "reduced to one of eight"
    FAULT ||--|| ERROR_CODE : "may match one of fourteen"
    REQUEST {
        string method "transient, never stored"
        string target "transient, split at first ?"
        string name "first name value, transient"
    }
    RESPONSE {
        int statusCode "200, 400, 404, 405 or 500"
        string body "one of five literals"
        int contentLength "UTF-8 byte count"
    }
    MESSAGE_LITERAL {
        string key "helloWorld, nameTooLong, notFound"
        string text "immutable source literal"
    }
    HEADER_SET {
        string contentType "text/plain; charset=utf-8"
        string nosniff "X-Content-Type-Options"
    }
    ERROR_LABEL {
        string classLabel "one of eight Error classes"
    }
    FAULT {
        string stage "routing, greeting, responding, connect"
    }
```

*What it establishes:* cardinality is one-to-one along the whole path and there is no second endpoint that survives the request — no user row, no greeting row, no audit row. A client looking for a "greeting history" entity will not find one, because the design deliberately keeps none (`src/server.js:28-29`, `src/server.js:109-141`, `README.md:324-325`).

The four relationships that matter operationally:

| Relationship | Cardinality | Lifetime | Evidence |
| --- | --- | --- | --- |
| Request → name value | 0 or 1 per request; only the first `name` parameter counts | One request | `src/server.js:281`, `README.md:304-305` |
| Name → response | Exactly 1 (deterministic: same input, same output) | One request | `src/server.js:109-124` |
| Response → body literal | Exactly 1 of 5 frozen strings | Process life | `src/server.js:46-52` |
| Fault → diagnostic line | Exactly 1 line per handled fault, plus possibly 1 recovery line | Written to `stderr`, never retained | `src/server.js:178-183`, `src/server.js:285-293` |

Because the name→response relationship is a pure function, there is no referential integrity to enforce: nothing can dangle, because nothing is stored. The state-checked equivalent of a foreign-key violation is the precedence rule that decides which of the five bodies a request earns — path first, then method, then name length (`src/server.js:262-284`), also recorded in `README.md:318-319`.

#### 6.2.2.2 Data Models and Structures

The complete logical data model is eight module-scope constants plus two transient records created per request. Every persistent-in-intent structure is frozen, so the module behaves like a read-only schema that is re-created identically at every start.

**Table 6.2-3 — The complete logical data model of `hello-service`**

| Structure | Type and shape | Constraint as implemented | Source |
| --- | --- | --- | --- |
| `MESSAGES` | Frozen object, 5 string fields: `helloWorld`, `nameTooLong`, `notFound`, `methodNotAllowed`, `serverError` | Fixed set; no trailing newline; longest is 36 bytes | `src/server.js:46-52` |
| `ERROR_LABELS` | Frozen array of 8 frozen `[class, label]` pairs, `Error` last | Ordered most-derived first; labels are source literals | `src/server.js:59-68` |
| `KNOWN_ERROR_CODES` | Frozen array of 14 string codes | Membership by strict equality only; a code off the list is never printed | `src/server.js:71-86` |
| `MAX_NAME_LENGTH` | Integer scalar, 50 | Measured in Unicode code points after trimming | `src/server.js:34-35` |
| `DEFAULT_PORT` | Integer scalar, 3000 | Used when `PORT` is unset or blank | `src/server.js:37-38` |
| `CONTENT_TYPE` | String scalar, `text/plain; charset=utf-8` | Applied to every generated response | `src/server.js:40` |
| `CONNECT_SOCKET_TIMEOUT_MS` | Integer scalar, 5000 | Fixed lifetime cap for a rejected `CONNECT` socket | `src/server.js:42-43` |
| Greeting decision | `{ statusCode: 200 \| 400, body: string }` | Fresh object per call; `greet` is pure | `src/server.js:107-124` |
| Configuration record | `port: number`, read once from `process.env.PORT` | Whole number 0–65535 after trimming; `null` rejects | `src/server.js:307-329` |

Three properties of that model carry the guarantees other sections rely on:

- **Immutability by construction.** `Object.freeze` wraps `MESSAGES`, `ERROR_LABELS`, `KNOWN_ERROR_CODES` and each inner pair (`src/server.js:46-86`), and module scope contains no `let` or mutable container, so a request cannot alter what a later request reads.
- **Byte-exact body sizing.** Every body is a source literal whose UTF-8 length is computed at send time by `Buffer.byteLength` (`src/server.js:131`), which is why the documented `Content-Length` values (13, 11, 36, 10, 19, 21) are constants of the model rather than estimates (`README.md:279-289`).
- **Fixed vocabulary for diagnostics.** A fault is reduced to a class label from a closed set of eight and, optionally, a code from a closed set of fourteen (`src/server.js:153-176`), so no value derived from a request can enter the model — the property test T13 verifies by throwing an error whose message, code and stack all contain the requested name and asserting that none of them reaches the log (`test/server.test.js:1159-1200`).

#### 6.2.2.3 Indexing Strategy

There are no indexes, because there is no stored collection to index. The lookups that replace them are constant-time or bounded-scan operations over frozen tables:

**Table 6.2-4 — Lookup mechanisms standing in for indexes**

| Lookup | Mechanism | Cost bound | Source |
| --- | --- | --- | --- |
| Route selection | Split the target at the first `?`, then strict string equality against `'/'` | One comparison per request | `src/server.js:143-150`, `src/server.js:263` |
| Response body selection | Direct property read from the frozen `MESSAGES` object | Constant time | `src/server.js:46-52`, `src/server.js:113` |
| Query parameter selection | `new URLSearchParams(query).get('name')` — first match wins, case-sensitive key | Linear in query length, no allocation of a URL object | `src/server.js:278-281` |
| Error-classification | Linear scan of the 8 frozen `ERROR_LABELS` pairs, most-derived first | At most 8 instance checks | `src/server.js:153-171` |
| Error-code allowlisting | Linear scan of the 14 frozen `KNOWN_ERROR_CODES` strings | At most 14 comparisons | `src/server.js:166-172` |

The design notes behind the first two rows are deliberate: `splitTarget` exists instead of `new URL` because `new URL` throws on `//` and normalises `//about` to `/` (`src/server.js:143-150`), and the route check is an equality test rather than a pattern match so that no path can be interpreted as a prefix of `/`.

Because all five tables are five to fourteen entries long and compiled into the module, no lookup structure could improve on them; a hash map or an index would add allocation to a path that currently performs no I/O at all.

#### 6.2.2.4 Partitioning Approach

No table partitioning, sharding or data partitioning scheme exists. The system partitions only work and lifetime, never data:

| Partition dimension | How the system partitions it | Evidence |
| --- | --- | --- |
| By request | One request is answered from start to finish on one event loop; no cross-request buffer exists | `src/server.js:252-299` |
| By connection | Managed HTTP requests use Node's `ServerResponse`; `CONNECT` sockets are handed to a separate listener that owns them outright | `src/server.js:196-232`, `src/server.js:302` |
| By process | Instances share no state, so each process is an independent partition with no shared key to route on | `src/server.js:234-246`, `src/server.js:307-329` |
| By data age | Nothing ages: there is no hot/cold split because nothing is retained beyond the request | `src/server.js:28-29` |

The consequence for capacity work is recorded in 6.1.3.1: adding capacity means starting another process on another `PORT`, and because processes hold no data, no rebalancing, resharding or data migration accompanies a scale-out event.

#### 6.2.2.5 Replication Configuration

No data replication exists. What replicates is the program, not any state: every instance runs the identical module from the same source tree, and the frozen constants inside it are byte-identical across instances by construction (`src/server.js:34-86`).

| Replication concern | Configuration present | Consequence |
| --- | --- | --- |
| Primary/replica topology | None — no database endpoint, credential or replication role exists | Nothing to promote on failure; any instance can answer any request |
| Consistency model | Total by identity: instances are the same code, so no divergence is possible | No read-your-writes problem, since there are no writes |
| Replication lag | Not applicable — nothing is transferred between instances | No stale-read window |
| Replica count | Unspecified in the repository; the operator starts as many processes as needed | No registration, heartbeat or membership protocol exists (`6.1.2.3`) |

The only value that distinguishes two instances is `PORT`, read once from the environment (`src/server.js:323`), and it changes nothing a client can observe beyond which socket answers.

#### 6.2.2.6 Backup Architecture

There is no backup tier, no snapshot, no dump and no restore artefact, because there is no data to protect. The recoverable assets are the source tree in version control and the `PORT` value supplied by the operator.

| Asset class | Backup mechanism available | Recovery procedure | Evidence |
| --- | --- | --- | --- |
| Program code | Git history of the repository; ten tracked files | Clone or check out the tree | Whole-tree inventory (`git ls-files`) |
| Dependency tree | None needed: zero dependencies; lockfile reproduces offline | `npm ci --offline` | `package.json:10-11`, `blitzy/documentation/Project Guide.md:276-281` |
| Configuration | The environment supplies `PORT`; the default 3000 needs nothing | Re-supply the variable | `src/server.js:307-329`, `README.md:51-93` |
| Request data | Not applicable — no request data is stored | Nothing to restore | `src/server.js:28-29`, `README.md:324-325` |
| Runtime artefacts | Only an operator-chosen log file, if `stdout` is redirected | Recreate on the next start; it holds no request data | `blitzy/documentation/Project Guide.md:318` |

Because the deployment artefact *is* the source tree, disaster recovery reduces to re-running `npm start`; 6.1.4.2 states the recovery point and recovery time objectives that follow, and 5.4.6 covers the same ground at the operational level. Anything a database backup would normally protect — a point-in-time state a reviewer could replay — has no equivalent here, and the design intends that: a restart begins from the same frozen constants regardless of what traffic preceded it.


### 6.2.3 Data Management

#### 6.2.3.1 Migration Procedures

No migration framework, script, file or step exists. A change to the "schema" — which here means the constants and the response contract in `src/server.js` — is a source edit that takes effect the next time the process starts, because the process holds nothing that could need back-filling.

**Table 6.2-5 — Schema-change analogues and what each requires**

| Change type | What it would touch | Procedure in this repository | Evidence |
| --- | --- | --- | --- |
| Body wording or new response literal | `MESSAGES` and the README matrix | Edit source, restart, update `README.md:277-289` | `src/server.js:46-52` |
| Name-length limit | `MAX_NAME_LENGTH` | Edit the one constant; the 50-code-point rule and both boundary tests move with it | `src/server.js:34-35`, `test/server.test.js:967-1051` |
| Default port or accepted range | `DEFAULT_PORT`, `parsePort` | Edit source; no stored state refers to a port | `src/server.js:307-319` |
| Dependency introduction | `package.json` | Would break the zero-dependency guarantee and the offline install proof | `package.json:10-11`, `blitzy/documentation/Project Guide.md:276-281` |

Two properties make every one of those changes safe: install is a no-op (`npm install` downloads nothing and creates no `node_modules`, `README.md:26-31`), and the start procedure needs no data preparation step before the listener opens (`README.md:33-46`). There is consequently no migration ordering to get wrong, no partially-migrated instance, and no rollback script — rolling back is checking out the previous revision and restarting.

#### 6.2.3.2 Versioning Strategy

The repository versions the program, not a data schema. Three version signals exist, and none of them describes persisted records:

**Table 6.2-6 — Versioning signals present in the repository**

| Signal | Value | What it governs | Source |
| --- | --- | --- | --- |
| Package version | `1.0.0`, `"private": true` | The distributable identity of the service; nothing is published | `package.json:2-5` |
| Lockfile format | `lockfileVersion: 3`, `requires: true` | Reproducibility of the (empty) dependency tree | `package-lock.json:2-4` |
| Runtime floor | `engines: { "node": ">=20" }` | Minimum Node.js for the APIs and test runner in use | `package.json:8`, `README.md:8-14` |

No data-format version, schema-version column, migration watermark or compatibility window exists, and none is needed: the service reads no stored record whose shape could have changed. The response contract itself is versioned only by the documentation — the twelve-row matrix in `README.md:277-289` is the authoritative statement of what a given revision returns, and the twelve-row compliance matrix in `blitzy/documentation/Project Guide.md` §5 records which behaviours are verified. Runtime-version risk is tracked separately as a risk item, since Node 20 reached end of life on 2026-04-30 (`blitzy/documentation/Project Guide.md:192`).

#### 6.2.3.3 Archival Policies

Nothing is archived, because nothing accumulates. Archival in this system can only refer to the two diagnostic channels the process writes to the operator's shell:

**Table 6.2-7 — The only outbound records the process produces**

| Record | Trigger and frequency | Content | Retention in code |
| --- | --- | --- | --- |
| Readiness line | Once per successful start, on `stdout` | `Listening on http://localhost:<port>` | None — the shell or supervisor decides |
| Fault line | One per handled fault, on `stderr` | Stage literal plus error class label and, if allowlisted, a code | None — no rotation, no file, no size cap |
| Start-up failure line | Once per failed start, on `stderr` | Exact configuration or bind message, then exit code 1 | None |

Evidence: `src/server.js:179-183` (the `logSafely` wrapper), `src/server.js:221`, `src/server.js:286`, `src/server.js:326-348`, `src/server.js:355`. Because the success path logs nothing, log volume is proportional to faults rather than to traffic, so an operator who redirects output to a file (`npm start > server.log 2>&1 &`, `blitzy/documentation/Project Guide.md:318`) is archiving a file that grows only when something goes wrong, and that contains no request data by design (`README.md:291-294`, `test/server.test.js:1159-1200`).

Request-level history is not merely unarchived; it is never created. `README.md:324-325` states that the service "stores nothing between requests and records nothing about who is greeted", and there is no access log, no counter and no metrics endpoint that could be archived instead (`/metrics` and `/health` both return `404 Not found.`, `src/server.js:263-267`).

#### 6.2.3.4 Data Storage and Retrieval Mechanisms

The storage mechanism is process memory holding immutable constants; the retrieval mechanism is a single synchronous pass from parsed request to written response. There is no read-modify-write cycle anywhere, which is why no locking, transaction or isolation level appears in the codebase.

**Table 6.2-8 — Storage and retrieval path for every value the service handles**

| Value | Stored where | Retrieved by | Disposed when |
| --- | --- | --- | --- |
| Method and target | Node's parsed request object, per request | `handleRequest` reads `req.method` and `req.url` | Response ends or the socket closes |
| `name` value | Local variable inside `greet` | `new URLSearchParams(query).get('name')` | `greet` returns; nothing outlives it |
| Response body | Frozen `MESSAGES` literals | Direct property read selected by route and policy | Reusable indefinitely; the literal is never mutated |
| Response headers | A fresh object built per response | `textHeaders(body, extraHeaders)` | With the response |
| Request body bytes | Never stored — drained by `req.resume()` | Not read at all | Discarded chunk by chunk as it arrives |
| Fault detail | Passed to `describeError`, printed once | Frozen label and code tables | After the single `stderr` line |

Two retrieval details are worth stating because they are contract, not implementation noise. First, decoding is lenient and never throws: `URLSearchParams` treats `+` as a space, leaves a malformed `%` literal and replaces invalid UTF-8 with U+FFFD (`src/server.js:278-281`, `README.md:304-307`). Second, the value is echoed as text with no escaping and no normalisation, so `<b>` stays `<b>` and a decomposed `ë` stays decomposed — safe because the response is `text/plain` with `X-Content-Type-Options: nosniff` (`src/server.js:126-135`, `test/server.test.js:1040-1051`, `test/server.test.js:1130`).

#### 6.2.3.5 Caching Policies

No cache layer, cache entry, TTL or cache directive exists. The request path performs no I/O, so there is nothing a cache could save it from.

**Table 6.2-9 — Caching mechanisms and their status**

| Mechanism | Status | Evidence |
| --- | --- | --- |
| In-memory data cache (LRU, `Map` store, TTL store) | None; module scope holds only frozen constants and functions | `src/server.js:28-29`, `src/server.js:34-86` |
| HTTP caching headers (`Cache-Control`, `ETag`, `Last-Modified`, `Expires`) | None emitted; the generated header set is `Content-Type`, `Content-Length`, `X-Content-Type-Options`, plus `Allow` on 405 and `Connection: close` on raw `CONNECT` replies | `src/server.js:126-135`, `src/server.js:186-193` |
| External cache (Redis, Memcached, CDN) | None; no client or endpoint is referenced anywhere | Whole-tree search (`3.5.3`) |
| Reuse the runtime does provide | Node's module cache keeps the single module resident; HTTP keep-alive reuses sockets with a 5-second idle timeout | `README.md:271-275` |

The absence costs nothing in correctness because every response is a deterministic function of method, path and name: the same request always yields the same bytes, so a client or intermediary is free to cache at its own discretion without the service stating a policy (`3.5.3`). What is not cacheable is anything per-caller, because no per-caller data exists — there is no session, cookie or identity in any response (`6.1.2.4`).


### 6.2.4 Compliance Considerations

#### 6.2.4.1 Data Retention Rules

No retention rule, schedule, TTL or deletion workflow exists, because the system creates no record subject to one. The complete inventory of data the service touches, and its disposition, is short enough to state exhaustively:

**Table 6.2-10 — Retention disposition of every data element**

| Data element | Nature | Retention applied | Evidence |
| --- | --- | --- | --- |
| `name` query value | Transient local string | None — released when `greet` returns | `src/server.js:109-124`, `src/server.js:281` |
| Request body bytes | Drained and discarded | None — never buffered | `src/server.js:256-258` |
| Addresses, headers, cookies | Never read beyond `method` and `url` | None — not inspected | `src/server.js:260-281` |
| Fault diagnostics | One `stderr` line per fault | No retention in code; the shell or supervisor decides | `src/server.js:178-183` |
| Readiness line | One `stdout` line per start | Same as above | `src/server.js:355` |

The contract is documented for operators rather than implied by the code: the service "stores nothing between requests and records nothing about who is greeted" (`README.md:324-325`), and the project guide repeats that it "stores and logs nothing about who is greeted" (`blitzy/documentation/Project Guide.md:5`). A reader who needs a retention schedule for request data has none to write, since no request data leaves the request.

#### 6.2.4.2 Backup and Fault Tolerance Policies

There is no backup policy, because there is no mutable data set. Fault tolerance operates entirely inside a request or at start-up, and the only "restore" is a restart:

**Table 6.2-11 — Fault tolerance policy per failure class**

| Failure class | Policy applied | Client-visible effect | Evidence |
| --- | --- | --- | --- |
| Fault before the response head is written | Answer truthfully; log one literal-only line | `500 Something went wrong.` and the process keeps serving | `src/server.js:285-293` |
| Fault after the head is committed | Abandon the response rather than mislabel it | Connection destroyed; the client reconnects | `src/server.js:295-297` |
| `CONNECT` socket handed off | Fixed 5-second lifetime, `unref`'d timer, no tunnel opened | Raw 405/404 then half-close, or a destroyed socket | `src/server.js:196-232` |
| Configuration or bind failure at start-up | Fail fast with an exact message and exit code 1 | Connection refused; no partial listener | `src/server.js:325-345` |
| `error` event after listening began | Log and continue serving | Nothing; later requests are answered normally | `src/server.js:346-349` |

Durability and recoverability follow from the absence of storage: recovery point objective is "no data can be lost" because none exists, and recovery time is the time to run `npm start` and read one line, with no migration, seed or cache warm-up in between (`6.1.4.2`). The most useful policy statement for a reviewer is the negative one: because a restart always begins from the same frozen constants, no crash, kill or deploy can leave the service in a state that needs reconciling (`src/server.js:28-29`, `src/server.js:46-86`).

#### 6.2.4.3 Privacy Controls

Privacy is enforced structurally: request-derived values are excluded from everything the process emits, so there is no personal data at rest and none in diagnostics.

| Control | Implementation | Verified by |
| --- | --- | --- |
| No persistence of personal data | The `name` value lives in one local variable and is never written, buffered or cached | `src/server.js:109-124`, T2 (`test/server.test.js:880-895`) |
| No request data in logs | `describeError` prints only a class label from a closed set of eight plus an allow-listed code from fourteen; `err.message`, `err.name` and `err.stack` are never printed | `src/server.js:152-176`, T13 (`test/server.test.js:1159-1200`) |
| Logging cannot leak through a failure | `logSafely` swallows a throwing `console`, so the recovery path still runs and prints nothing derived from the request | `src/server.js:178-183`, T20 (`test/server.test.js:1757-1813`) |
| No caller identity collected | No cookie, header, address or session is read; responses never vary by caller | `src/server.js:252-284` |
| Injected content cannot become markup | Plain-text content type with `nosniff`; names are echoed unescaped but never rendered as HTML | `src/server.js:126-135`, T10 (`test/server.test.js:1130`), `README.md:306-307` |

Two limits belong in any privacy review, and the repository records both. First, the greeted name travels in the request target as a query string (`GET /?name=Ada`, `README.md:4`, `README.md:277-289`), so any proxy, load balancer or access log in front of the process may record it even though the service does not; the mitigation is to keep such logging outside the trust boundary or avoid putting real personal names in URLs. Second, the port binds every interface and the service is unauthenticated, so it is reachable from the local network unless the host firewall or a proxy restricts it — recorded as risk 3 with severity Low in `blitzy/documentation/Project Guide.md:194`.

#### 6.2.4.4 Audit Mechanisms

No audit mechanism exists. The service keeps no record of requests served: no access log, no request counter, no timing histogram, no `/metrics` or `/health` route, and no event stream (`src/server.js:263-267` returns `404` for every path except `/`).

**Table 6.2-12 — Audit capabilities and their status**

| Capability | Present? | What exists instead |
| --- | --- | --- |
| Request or access log | No | Nothing; the success path writes no line at all (`5.4.2`) |
| Fault trail | Partial | One `stderr` line per handled fault, carrying a stage literal and an error label but no timestamp, request identity or count |
| Change audit | Outside the service | Git history of the source tree; the process records nothing about its own version |
| Data-access audit | Not applicable | No data store exists to audit access to |
| Operational counters | No | Host-level CPU and memory observation only (`6.1.3.2`) |

The practical consequence for an auditor is that attribution, counting and timeline reconstruction must come from outside this process — a reverse proxy's access log, a supervisor's restart records or the host's accounting. Intra-process forensic value is deliberately limited: fault lines are literal-only by design so that diagnosing a real fault requires a local reproduction (`blitzy/documentation/Project Guide.md:198`).

#### 6.2.4.5 Access Controls

No access control is implemented in the process: no authentication, no authorization, no session, no API key, no role, no TLS, no rate limit or quota. Authentication and traffic control are absent by recorded decision rather than omission (`5.3.5`, `5.4.4`), which means every caller reaching the port is treated identically and no request is attributable to an identity.

| Access-control layer | Implemented in process? | Where it must be supplied |
| --- | --- | --- |
| Network admission | No — `listen(port)` binds the unspecified address, so every interface accepts | Host firewall, network policy or container network rules |
| Transport encryption | No — plain HTTP only, no TLS listener or certificate handling | A TLS-terminating proxy in front of the port |
| Caller authentication | No — no credential, header, token or client certificate is read | The same proxy, or an internal-only binding |
| Authorization and quota | No — no rule differentiates callers; no `429`, `503` or `Retry-After` is ever emitted | Proxy rate limiting and admission control |

Evidence: `src/server.js:351-356` (bind address and no host argument), `src/server.js:252-284` (handler reads only method and target), and the explicit list of absent capabilities in `6.1.2.1` and `6.1.4.5`. Data-level access control has no analogue here because there is no data store: the only "rows" are compiled constants that every process, and every caller, reads identically.


### 6.2.5 Performance Optimization

#### 6.2.5.1 Query Optimization Patterns

There are no queries to optimize — no SQL, no query builder, no index scan and no result set. The request path's work is bounded by construction: one string split, two comparisons, one lookup in a five-entry frozen object, one array scan of at most eight entries, and one header build.

**Table 6.2-13 — The optimizations the code actually implements**

| Optimization | Mechanism | Effect | Source |
| --- | --- | --- | --- |
| No I/O on the request path | Answers come from frozen constants; nothing is awaited | No disk, network or lock latency per request | `src/server.js:46-52`, `src/server.js:109-141` |
| Bodies drained, never buffered | `req.resume()` discards chunks as they arrive | Resident memory plateaus instead of growing with upload size; a 405 is answered mid-body | `src/server.js:256-258`, T9 (`test/server.test.js:1076-1128`) |
| Manual target split | Cut at the first `?` and compare the path by strict equality | Avoids `new URL` allocation and its throws on `//` | `src/server.js:143-150`, `src/server.js:263-267` |
| Single header builder | `textHeaders` computes `Content-Length` once; `rawResponse` reuses it for hand-framed replies | Framing logic exists in one place, so header cost is one call per response | `src/server.js:126-135`, `src/server.js:186-193` |
| One synchronous pass | The handler runs to completion without yielding | No event-loop turn per request, at the cost that added I/O would block the loop | `src/server.js:251-299` |
| Nothing logged on success | Only faults write a line | Log volume tracks faults, not traffic | `src/server.js:179-183` |

Measured behaviour recorded by the project: 1.63 million sequential requests carrying unique names were each answered with their own name, with zero errors and descriptors returning to baseline (`blitzy/documentation/Project Guide.md:136`); the suite of 20 tests runs in under one second on Node 20.20.2 and 22.23.3 with 97.26% line coverage of `src/server.js` (`blitzy/documentation/Project Guide.md:235-249`). No throughput or latency objective is declared anywhere, so these are endurance results rather than service-level commitments (`6.1.3.5`).

#### 6.2.5.2 Caching Strategy

No application cache exists (6.2.3.5). The strategy is instead determinism plus runtime-level reuse, and both are properties of the design rather than configuration:

| Layer | Behaviour | Why it is safe or sufficient | Evidence |
| --- | --- | --- | --- |
| Application cache | Absent | Each answer is derived from immutable constants with no I/O, so a cache could save nothing measurable | `src/server.js:109-141` |
| Response determinism | Identical method, path and name always produce identical bytes | Permits any client or intermediary to cache independently of the service | `src/server.js:109-124`, `README.md:277-289` |
| HTTP cache headers | None emitted | The service states no freshness policy; caching is entirely the caller's decision | `src/server.js:126-135` |
| Socket reuse | Keep-alive with `Keep-Alive: timeout=5`; `Connection: close` only when the client asks or on raw `CONNECT` replies | Removes per-request connection setup without application work | `README.md:271-275`, `src/server.js:186-193` |
| Module residency | Node's module cache keeps the single module in memory | Constants are never re-read or re-parsed while the process lives | `src/server.js:1-32` |

The one place a cache *would* matter — a per-name memo table for `greet` — is deliberately absent, because keeping it would introduce memory that grows with distinct names and would contradict the statelessness guarantee that T2 verifies (`test/server.test.js:880-895`).

#### 6.2.5.3 Connection Pooling

No connection pool exists, in either direction. The service opens no outbound connection, so there is no pool to size, warm, drain or leak; what it holds is inbound sockets, one file descriptor per client connection, released when the response ends or the socket closes.

| Pooling concern | Status | Consequence for operators |
| --- | --- | --- |
| Database or cache pool | None — no client library, no endpoint, no credentials | Nothing to size; no pool exhaustion failure mode exists |
| Outbound HTTP client pool | None — the file's only import is `node:http`, used as a server; no agent or fetch call exists | The service never waits on another process |
| Inbound socket handling | Node's default HTTP server behaviour: keep-alive on, idle timeout 5 s, request head capped at 16 KiB | Size descriptor limits and balancer pools against concurrent connections, not request rate |
| Server-side concurrency | One event loop per process; no `cluster`, no `worker_threads` | Concurrency scale comes from process count, not from a pool (`6.1.3.1`) |
| Test-side connection use | Suite issues ordinary requests with `agent: false` and probes keep-alive over raw sockets | Confirms no hidden pooling layer is required to pass the contract |

Evidence: `src/server.js:32` (single import), `src/server.js:351-356` (inbound listen only), `README.md:271-275` (keep-alive and head limits), `blitzy/documentation/Project Guide.md:136` (descriptors return to baseline after 1.63 million requests, so no descriptor leak substitutes for a pool's discipline) and `blitzy/documentation/Project Guide.md:178` (`agent: false` and raw-socket keep-alive probes).

#### 6.2.5.4 Read/Write Splitting

Read/write splitting is not applicable: the system has no writes and no store. Every request is a pure read of in-memory constants, and no code path mutates state that a later request can observe.

| Role in a split topology | Present? | What exists instead |
| --- | --- | --- |
| Primary (writable) node | No | Nothing is written anywhere; the only file npm may touch is `package-lock.json`, and the project proves it stays byte-identical |
| Replica (read-only) node | No, in the database sense only | Every process is effectively a read-only replica of the same frozen constants (`src/server.js:34-86`) |
| Replication lag, routing rule, failover promotion | No | Not applicable — no data crosses instances, so no routing decision exists |

Evidence: the module contains no assignment to module-scope state after definition, `Object.freeze` guards the three lookup tables (`src/server.js:46-86`), and install reproducibility is verified with `npm ci --offline --no-audit --no-fund` leaving `package-lock.json` unchanged (`blitzy/documentation/Project Guide.md:276-281`). Because the workload is entirely read-only, any number of instances can serve in parallel with no coordination (`6.1.2.5`, `6.1.4.3`).

#### 6.2.5.5 Batch Processing

No batch, queue, buffer, aggregation window or background job exists. Each request is answered individually and immediately, and the only "streaming" behaviour is the deliberate discarding of an inbound body.

| Batch concern | Status | Evidence |
| --- | --- | --- |
| Request batching or coalescing | None — each request gets its own response, and there is no way to submit several at once | `src/server.js:252-299` |
| Queued or deferred work | None — handler is synchronous to completion; no `setImmediate`, promise or timer on the request path | `src/server.js:251-299` |
| Bulk import or export | None — no data set exists to move | `src/server.js:28-29` |
| Streaming responses | None — bodies are at most 36 bytes and written with a single `res.end(body)` | `src/server.js:138-141`, `src/server.js:46-52` |
| Aggregate memory exposure | Uploads are drained rather than accumulated; measured plateau near 136 MiB under bodies from 128 MiB to 4 GiB | `src/server.js:258`, `blitzy/documentation/Project Guide.md:136`, `:197` |

The one performance limit a reviewer should carry forward is that last row: because bodies are drained without a size cap, resident memory is bounded only by Node's 300-second `requestTimeout` and the plateau the project measured. The recorded mitigation is to front the service with a proxy that caps body size if the port is ever exposed (`blitzy/documentation/Project Guide.md:197`, risk 6).


### 6.2.6 Required Diagrams

#### 6.2.6.1 Logical Data Model (schema diagram substitute)

Because no relational schema exists, Figure 6.2-1 documents the model that does exist: the three frozen tables, the two transient records built per request, and the derivation edges between them. Every box names a real structure in `src/server.js`.

**Figure 6.2-1 — Logical data model: frozen tables and transient records**

```mermaid
classDiagram
    class MESSAGES {
        +string helloWorld
        +string nameTooLong
        +string notFound
        +string methodNotAllowed
        +string serverError
        +frozen()
    }
    class ERROR_LABELS {
        +pair[8] classAndLabel
        +frozen()
    }
    class KNOWN_ERROR_CODES {
        +string[14] allowlisted
        +frozen()
    }
    class GreetingDecision {
        +int statusCode
        +string body
        +freshPerCall()
    }
    class FaultDiagnostic {
        +string stage
        +string classLabel
        +string code
        +stderrOnly()
    }
    class Configuration {
        +int port
        +readOnceAtStartup()
    }
    MESSAGES --> GreetingDecision : supplies body
    ERROR_LABELS --> FaultDiagnostic : supplies classLabel
    KNOWN_ERROR_CODES --> FaultDiagnostic : may supply code
    Configuration --> MESSAGES : selects listening socket only
```

*What it establishes:* the only durable-looking structures (`MESSAGES`, `ERROR_LABELS`, `KNOWN_ERROR_CODES`) are frozen and read-only; the only values that vary per request (`GreetingDecision`, `FaultDiagnostic`) are created fresh and never stored; and `Configuration` influences the socket, not the data (`src/server.js:34-86`, `src/server.js:107-124`, `src/server.js:153-176`, `src/server.js:307-329`).

#### 6.2.6.2 Data Flow Diagram

**Figure 6.2-2 — In-memory data flow for one request, with every value's disposal point**

```mermaid
flowchart LR
    subgraph ClientSide["Client"]
        Caller["HTTP client<br/>curl, browser or probe"]
    end
    subgraph ProcessMemory["Process memory: no store, no disk"]
        Parser["Node HTTP parser<br/>method + target in request object"]
        Split["splitTarget<br/>path and query stings"]
        Decode["URLSearchParams.get name<br/>lenient decode, first value only"]
        Policy["greet: trim, count code points<br/>choose status and body"]
        Frame["textHeaders + send<br/>Content-Type, Content-Length, nosniff"]
        Literals["MESSAGES frozen literals<br/>five strings, longest 36 bytes"]
    end
    subgraph Disposal["Disposed without retention"]
        Drain["req.resume<br/>body chunks discarded"]
        LogLine["describeError and logSafely<br/>literal-only stderr line"]
        End["Socket closed or reused<br/>no cache entry, no row, no file"]
    end
    Caller -->|"GET /?name=Ada"| Parser
    Parser --> Split
    Split --> Decode
    Decode --> Policy
    Literals --> Policy
    Policy --> Frame
    Frame -->|"200 Hello, Ada!"| Caller
    Caller -.->|"request body bytes"| Drain
    Drain -.-> End
    Policy -.->|"only on fault"| LogLine
    LogLine -.-> End
    Frame -.-> End
```

*What it establishes:* every path through the system ends at a disposal node, not a storage node. The name value never crosses a process boundary; the body is discarded rather than parsed; the only outbound artefact on a fault is one line that contains no request data (`src/server.js:152-183`, `src/server.js:252-299`, `README.md:324-325`). The equivalent figure for the `CONNECT` socket path is Figure 6.1-2.

#### 6.2.6.3 Replication Architecture

**Figure 6.2-3 — Replication architecture: program identity, no data replication**

```mermaid
flowchart TB
    subgraph SourceOfTruth["Single source of truth: version control"]
        Tree["Source tree<br/>src/server.js plus manifest and lockfile"]
    end
    subgraph Instances["Independent stateless instances"]
        P1["Process 1<br/>PORT=3000"]
        P2["Process 2<br/>PORT=3001"]
        PN["Process N<br/>PORT=0, OS assigned"]
    end
    subgraph Absent["Deliberately absent"]
        NoStore["No data store<br/>nothing to replicate"]
        NoPrimary["No primary or replica role<br/>no promotion on failure"]
        NoLag["No replication lag<br/>no consistency window"]
    end
    Tree -->|"checked out, then npm start"| P1
    Tree -->|"checked out, then npm start"| P2
    Tree -->|"checked out, then npm start"| PN
    P1 -.->|"no data exchanged"| P2
    P2 -.->|"no data exchanged"| PN
    P1 -.-> NoStore
    P2 -.-> NoPrimary
    PN -.-> NoLag
```

*What it establishes:* replication in this system is deployment-time identity, not runtime data transfer. Each instance is created from the same tree, holds the same frozen constants, and shares nothing with its peers, so no replication topology, consistency model or failover promotion exists to configure (`src/server.js:234-246`, `src/server.js:307-329`, `6.1.4.4`).

#### 6.2.6.4 Documented Indexes and Constraints

**Indexes.** There are none, and there is nothing to index: no table, collection, file or key space is stored by any process (`6.2.2.3`). The lookups that replace indexes are strict-equality route comparison (`src/server.js:263`), a direct property read from the frozen `MESSAGES` object (`src/server.js:113`), and bounded linear scans of the 8-entry error-label and 14-entry error-code arrays (`src/server.js:153-172`).

**Constraints.** Every rule that a schema would express as a `NOT NULL`, `CHECK`, `UNIQUE`, `VARCHAR(50)` or enum is instead enforced in code at one specific point. Table 6.2-14 is the complete list, with the enforcement site for each.

**Table 6.2-14 — Complete constraint inventory and enforcement points**

| Constraint | Rule as implemented | Enforcement point | Source |
| --- | --- | --- | --- |
| Name length | At most 50 Unicode code points after trimming; 51 is rejected with 400 | `Array.from(name).length > MAX_NAME_LENGTH` | `src/server.js:116-121` |
| Name nullability | Absent or blank falls back to the default greeting rather than failing | `name === ''` branch chosen after `trim()` | `src/server.js:110-114` |
| Name single-valuedness | Only the first `name` parameter is used; the key is case-sensitive | `URLSearchParams.get('name')` | `src/server.js:278-281` |
| Name character set | Unconstrained and unescaped; no normalisation applied | Echoed verbatim into the body | `src/server.js:123`, `README.md:296-307` |
| Path identity | Exactly `/` serves content; every other path is 404 | Strict `path === '/'` after the split | `src/server.js:143-150`, `src/server.js:263-267` |
| Method enum | Only `GET` is allowed on `/`; every other recognised method is 405 with `Allow: GET` | `req.method !== 'GET'` | `src/server.js:271-275` |
| Precedence | Path, then method, then name: 404 → 405 → 400 → 200 | Sequential early returns in the handler | `src/server.js:262-284` |
| Response body enum | Five fixed bodies; no other body can be produced | Frozen `MESSAGES` table only | `src/server.js:46-52` |
| Content length | Byte-accurate UTF-8 length of the selected body, never a character count | `Buffer.byteLength(body, 'utf8')` | `src/server.js:126-135` |
| Content type and sniffing | Every generated response is `text/plain; charset=utf-8` with `nosniff` | Built into `textHeaders` | `src/server.js:40`, `src/server.js:126-135` |
| Port range and format | Whole number 0–65535 after trimming; blank means 3000; anything else is rejected with exit code 1 | `parsePort` regular expression and range test | `src/server.js:307-329` |
| Diagnostic vocabulary | Class label from a closed set of eight; code printed only if it strictly equals one of fourteen | `ERROR_LABELS`, `KNOWN_ERROR_CODES` scans | `src/server.js:59-86`, `src/server.js:153-176` |
| `CONNECT` socket lifetime | At most 5 seconds from hand-off, regardless of client behaviour | `unref`'d timer cleared on `close` | `src/server.js:200-206` |
| Immutability | The three lookup tables and their inner pairs cannot be modified at runtime | `Object.freeze` on each | `src/server.js:46-86` |

The scheme is verified rather than asserted: all 20 tests exercise these constraints at their boundaries — 50 versus 51 code points (T5, T6, T7), first-parameter and case sensitivity (T11), unescaped echo under `nosniff` (T10), precedence of 404 over 405 over 400 (T8, T9), byte-exact lengths for multi-byte names (T12), and the log vocabulary against request-derived payloads (T13, T20) — in `test/server.test.js`. Standalone index definitions do not exist and nothing equivalent is required.


### 6.2.7 References

- `src/server.js` — the entire service and the whole of the system's data model: the four scalar constants (lines 34–43), the frozen `MESSAGES` table (46–52), `ERROR_LABELS` (59–68), `KNOWN_ERROR_CODES` (71–86), the pure `greet` function (107–124), the header builder `textHeaders` (126–135), `send` (138–141), `splitTarget` (143–150), `describeError`/`logSafely` (152–183), `rawResponse`/`rejectConnect` (186–232), `createServer` with `handleRequest` and the body drain at line 258 (248–304), `parsePort` (307–319), `start` with the single `process.env.PORT` read at line 323 (322–357), and the `require.main` guard with the two exports (361–365). Established the absence of any store: `node:http` at line 32 is the sole import, so no file, socket or driver path exists.
- `package.json` — `hello-service` 1.0.0, `private`, `type: commonjs`, `engines.node >=20`, the `start` and `test` scripts, and the empty `dependencies` and `devDependencies` maps (lines 10–11) that rule out a database driver, ORM or migration tool.
- `package-lock.json` — `lockfileVersion: 3` with the root package as the only `packages` entry, confirming nothing resolves that could touch a data store.
- `README.md` — the documented contract and the statelessness guarantee: "no third-party packages, databases, external services or API keys" (8–9), install that downloads nothing (22–31), the twelve-row response matrix with exact `Content-Length` values (277–289), error logging without request data (291–294), name handling and case-sensitivity rules (296–307), path and method rules (309–322), and "stores nothing between requests and records nothing about who is greeted" (324–325).
- `test/server.test.js` — the 20-test suite that evidences the data-handling constraints: T2 no memory of a previous name across five requests on one server (880–895), T9 body drained mid-request while the 405 is answered (1076–1128), T10 unescaped echo under `nosniff` (1130), T11 first `name` parameter and case sensitivity (1138), T12 lenient UTF-8 decode with byte-accurate length (1144), T13 literal-only diagnostics against a request-derived payload (1159–1200), T20 failing console still yields the 500 (1757–1813), plus the boundary cases T5–T7 for the 50-code-point limit (967–1051).
- `blitzy/documentation/Project Guide.md` — the recorded operational evidence: "no database, cache, Docker, credentials or network access is needed" (260), the body-drain and statelessness compliance row (152), 1.63 million requests with descriptors returning to baseline and bodies from 128 MiB to 4 GiB drained (136), the ~136 MiB memory plateau under unbounded bodies as risk 6 (197), literal-only logging as risk 7 (198), unbind/unauthenticated exposure as risk 3 (194), Node 20 end-of-life as risk 1 (192), the offline `npm ci` and `package-lock.json` reproducibility checks (276–281), the log-redirection command (318), and the coverage and dependency metrics (235–249).
- `src/` — contains `src/server.js` and nothing else: no module, configuration or data file exists beside the single source file.
- `test/` — contains the suite plus two non-test placeholders (`README.md`, `main.py`), confirming there is no fixture, seed data, migration test or integration harness anywhere.
- `blitzy/documentation/` — contains only `Project Guide.md`, the source of the measured figures cited above.
- Repository working tree (`git ls-files`) — established the complete ten-file inventory (README.md, package.json, package-lock.json, submod.py, SubMod121426, src/server.js, test/server.test.js, test/README.md, test/main.py, blitzy/documentation/Project Guide.md), which bounds the "no database anywhere" finding: there is no schema, SQL, migration directory, environment file or infrastructure manifest to hold one.
- Cross-referenced specification sections: 3.5 Databases & Storage (the technology-level absence), 5.3 Technical Decisions (ADR record behind the no-store design), 5.4 Cross-Cutting Concerns (logging, performance, disaster recovery), and 6.1 Core Services Architecture and 6.3 through 6.5 for the single-process deployment, scaling and recovery context this section's findings feed.
- No web sources were used: every statement rests on the repository, and no external fact was required. No attachments were supplied with this project.


## 6.3 Integration Architecture

### 6.3.1 Integration Scope and Applicability Determination

**Integration Architecture is not applicable for this system** in the sense this section normally takes: `hello-service` integrates with no external system, service, broker, datastore or identity provider, and it makes no outbound network call of any kind. The determination rests on five independently verifiable facts rather than on the project's intent.

| Evidence | What it establishes | Source |
| --- | --- | --- |
| One import in the entire runtime source, `node:http`, used only for `createServer` and `STATUS_CODES` | No HTTP client, no driver, no SDK and no broker client can exist in the process | `src/server.js:32`, `src/server.js:187`, `src/server.js:301` |
| `dependencies` and `devDependencies` both empty; the lockfile resolves only the root package | No third-party component could supply an integration, because none is installed | `package.json:10-11`, `package-lock.json:6-15` |
| No `req.headers` read anywhere in the source | The service cannot observe credentials, forwarding headers, content negotiation or correlation identifiers | `src/server.js:252-299` |
| Ten tracked files, none of them infrastructure — no container, IaC, gateway, ingress, proxy or pipeline definition | No deployment artefact exists that could carry integration configuration | Whole-tree inventory; see 3.6 |
| Recovery, scaling and configuration are complete without any peer: one process, one port, one environment variable | There is no counterpart system whose contract would have to be honoured | `src/server.js:307-357`, 6.1.2.1 |

What the system does have is one **inbound** integration surface, and it is the subject of the rest of this section: an HTTP/1.1 origin API that any TCP client — `curl`, a browser, another Node process, a reverse proxy or a monitoring probe — can call. Integrators consume this service; the service consumes nothing. Table 6.3-1 makes that asymmetry explicit, and Table 6.3-2 records how each area the section prompt requests is answered.

**Table 6.3-1 — Integration surfaces by direction**

| Direction | Present? | What exists at that surface | Source |
| --- | --- | --- | --- |
| Inbound: client to service | Yes, the only surface | HTTP/1.1 requests on one TCP port; five fixed plain-text bodies; 200, 400, 404, 405 or 500 | `src/server.js:252-299`, `README.md:277-289` |
| Outbound: service to anything | No | No client object, no outbound socket, no DNS lookup, zero egress expected or performed | `src/server.js:32`, `README.md:8-9`, 3.4.1 |
| Service to broker, queue or event bus | No | No producer, consumer, topic, subscription or acknowledgement path | Search of `src/` for broker vocabulary returns no match |
| Service to datastore or cache | No | No `node:fs`, no driver, no connection string, no migration | `src/server.js:32` is the only import |
| Service to identity provider | No | No token, key, session or introspection exchange exists | `src/server.js:252-299`, 5.4.4 |
| Operator to service, out of band | Yes | One environment variable read once, one readiness line, one fault line per fault | `src/server.js:323`, `src/server.js:355`, `src/server.js:178-183` |

**Table 6.3-2 — Applicability of the requested areas**

| Requested area | Applicability to `hello-service` | Addressed in |
| --- | --- | --- |
| API Design | Applicable, as a provider-side contract: protocol, auth, authorization, rate limiting, versioning and documentation standards all resolve, six of them to an explicit absence | 6.3.2 |
| Message Processing | Not applicable as a messaging architecture; the only flows are one request in, one response out, and one raw `CONNECT` reply | 6.3.3 |
| External Systems | Not applicable; no third-party, legacy, gateway or partner contract exists in the tree | 6.3.4 |
| Required diagrams | Applicable; four figures cover the integration flow, the API pipeline, the message flows and the failure path | 6.3.5 |
| External dependency documentation | Applicable and empty: an inventory of what the process does depend on at run time | 6.3.6 |

Two consequences follow immediately for anyone planning an integration. First, there is no partner onboarding: no credential is issued, no schema is agreed, no client is registered and no quota is allocated, because the code path that would need any of them does not exist (`src/server.js:252-299`). Second, every compatibility guarantee this section can state is a statement about **bytes**: the exact status line, header set and body a client receives for a given method and target, as tabulated in 6.3.2.7 and in `README.md:277-289`. Nothing is negotiated at runtime, so nothing about the contract can vary between calls, instances or versions of the process.

The architectural decisions behind the single-unit, no-downstream design are recorded in 5.3.1 and as ADR-1 through ADR-12 in 5.3.7; the channel-by-channel inventory of the same boundary is Table 6.1-4 in 6.1.2.2, and this section does not repeat it.


### 6.3.2 API Design

The API is small enough to be specified completely. It offers one route, five fixed bodies and a fixed header set, and it interprets only three things from a request: the method, the raw path, and the first `name` query parameter. Everything else a client sends — every other header, the body, the HTTP version, the source address — is accepted and then ignored (`src/server.js:252-299`). Table 6.3-3 records the disposition of each requested API-design area.

**Table 6.3-3 — API design areas and their disposition**

| Area | Disposition | Basis |
| --- | --- | --- |
| Protocol specification | Specified: HTTP/1.1 over plaintext TCP, one route, no negotiation | 6.3.2.1, `src/server.js:187` |
| Authentication methods | Absent by design; no credential is inspected | 6.3.2.2, 5.4.4 |
| Authorization framework | Absent by design; every caller has identical authority | 6.3.2.3, 5.4.4 |
| Rate limiting strategy | Absent in the process; ceilings are inherited from the runtime | 6.3.2.4, 5.4.5 |
| Versioning approach | Absent at the interface; the version exists only as an npm artefact field | 6.3.2.5, `package.json:3` |
| Documentation standards | Prose contract in `README.md`, JSDoc in source, and the test suite as executable specification; no machine-readable schema | 6.3.2.6, `README.md:266-325` |

#### 6.3.2.1 Protocol specifications

The service is a plaintext HTTP/1.1 origin server. There is no TLS, no HTTP/2, no HTTP/3, no WebSocket protocol and no content negotiation: `node:http` is the only protocol module imported, and no `node:tls`, `node:https` or `node:http2` import exists anywhere in the tree (`src/server.js:32`).

**Table 6.3-4 — Protocol behaviour as implemented**

| Aspect | As implemented | Evidence |
| --- | --- | --- |
| Transport | Plaintext TCP on the unspecified address (dual-stack `::` or `0.0.0.0`), one port from `PORT`; no TLS handshake, no certificate, no ALPN | `src/server.js:351-356`, `README.md:48-49` |
| Protocol version served | Always HTTP/1.1; even the hand-framed `CONNECT` reply begins `HTTP/1.1 <status> <reason>` | `src/server.js:187` |
| Protocol version accepted | HTTP/1.1 and HTTP/1.0; an HTTP/1.0 request is answered with an HTTP/1.1 status line and `Connection: close` | Verified against a live instance; Node's parser accepts both |
| Methods | `GET` on `/` only; every other method Node recognises gets `405` with `Allow: GET`; unrecognised tokens never reach the listener | `src/server.js:271-275`, `README.md:309-322` |
| Request-target forms | Origin-form only (`/`, `/?query`); absolute-form (`GET http://host/`) yields `404`; asterisk-form (`OPTIONS *`) yields `404`; authority-form exists only as `CONNECT`, which is rejected | `src/server.js:144-150`, `src/server.js:263-267` |
| Request headers consumed by the application | None. No `req.headers` access exists; only Node's parser acts, requiring `Host` and honouring `Connection` for framing | `src/server.js:252-299` |
| Request body handling | Read and discarded chunk by chunk with `req.resume()`; never parsed, never buffered, never size-limited by the application | `src/server.js:256-258` |
| `Expect: 100-continue` | Node answers `100 Continue` automatically, then the route's normal response follows | Verified against a live instance |
| Response media type | `text/plain; charset=utf-8` for every application-generated response, managed or raw; `Accept` is never consulted | `src/server.js:40`, `src/server.js:127-135` |
| Response framing | Byte-exact `Content-Length`; no chunked application responses; no trailing newline; longest body is 36 bytes | `src/server.js:131`, `src/server.js:46-52` |
| Compression | None; `Accept-Encoding` is ignored and no `Content-Encoding` is ever set | Verified against a live instance |
| Connection management | Keep-alive by default with `Keep-Alive: timeout=5`; client `Connection: close` honoured; raw `CONNECT` replies always `Connection: close` | `README.md:271-275`, `src/server.js:188` |
| Protocol upgrade | No `101 Switching Protocols` is ever sent: an `Upgrade: websocket` request receives the ordinary `200` text response | `src/server.js:301-303` (only a `connect` listener is attached) |
| Caching directives | None: no `Cache-Control`, `ETag`, `Last-Modified` or `Vary`; only Node's `Date` is present | `src/server.js:127-135` |
| Intermediary headers | Neither read nor emitted; no `X-Forwarded-For`, `Forwarded`, `X-Real-IP` or `Via` handling exists | Search of `src/server.js` for those names returns no match |

Three consequences matter to an integrator. First, the service is invisible to any client that requires TLS or HTTP/2, so a terminating proxy is the only way to serve `https://` or multiplexed traffic (3.4.5). Second, because the request is never inspected beyond method, path and one query value, no header-based feature — content negotiation, conditional requests, correlation identifiers, caller identity — can affect the answer. Third, a proxy or balancer must forward in origin-form: because `splitTarget` compares the raw target against `/` by strict equality (`src/server.js:144-150`, `src/server.js:263-267`), an absolute-form request line that a forward proxy might produce is answered `404`, not served.

#### 6.3.2.2 Authentication methods

There are no authentication methods. No header, cookie, certificate, signature or query credential is inspected anywhere in the request path — the source contains no `req.headers` access at all, and the only request-derived values used are `req.method`, `req.url` and, through `URLSearchParams`, the first `name` parameter (`src/server.js:260-281`).

**Table 6.3-5 — Authentication schemes and their status**

| Scheme | Supported? | What actually happens |
| --- | --- | --- |
| HTTP Basic | No | No `Authorization` header is read; the header is accepted and has no effect on the response |
| Bearer token / JWT | No | No token is parsed, decoded, validated or introspected; no JWKS fetch exists |
| API key in header or query | No | No key is read; an extra query parameter is simply ignored, since only `name` is consulted |
| Mutual TLS | Impossible | The listener is `node:http` with no TLS layer, so no client certificate can be presented or requested |
| Signed requests (HMAC, SigV4 style) | No | No canonicalisation or signature verification exists |
| IP allow-list or network ACL | No | The remote address is never read; the listener binds every interface, so every reachable caller is served |
| Session cookie | No | No cookie is read and no `Set-Cookie` is emitted |

Because nothing authenticates, no credential ever needs provisioning, rotating or storing, and the project records the resulting exposure as an accepted design decision: the unauthenticated service is reachable from the local network while it runs, mitigated by the facts that responses are fixed plain text with `nosniff` and `CONNECT` never tunnels (`blitzy/documentation/Project Guide.md` §6 risk 3, 5.4.4). For an integration, the practical statement is that **caller identity is a property of the network path, not of the request**: any control that exists must sit in front of the process.

#### 6.3.2.3 Authorization framework

No authorization framework exists, in any form: no roles, scopes, policies, ownership checks, entitlements, tenants or permission lookups. The service has one operation — read a greeting for a supplied name — and every caller that can open a TCP connection may perform it. The five status codes the interface can produce are `200`, `400`, `404`, `405` and `500`; `401 Unauthorized` and `403 Forbidden` appear nowhere in the code or the documented contract (`src/server.js:46-52`, `README.md:277-289`).

| Authorization concern | Status | Consequence for an integrating client |
| --- | --- | --- |
| Identity to authorize against | None exists | A client cannot present, and the service cannot check, "who" is calling |
| Roles, scopes or entitlements | None | There is no privileged operation to protect; the whole surface is one public read |
| Resource ownership or tenancy | None | Any caller may greet any name; no data belongs to anyone (the service stores nothing) |
| Capability advertisement | Partial and incidental | `Allow: GET` on a `405` is the only signal about which operation is legal, and it is a protocol hint rather than an authorization decision (`src/server.js:273`) |
| Denial responses | Not implemented | A misconfigured or unrecognised caller is not refused; it is served exactly like any other |

The one access rule the interface does enforce is methodological, and it is enforced for every caller identically: only `GET` may reach the greeting, and only on `/` (`src/server.js:263-275`). That is a protocol constraint on the route, not an access-control decision about the caller.

#### 6.3.2.4 Rate limiting strategy

No rate limiting, quota, throttle, admission control or backpressure exists. The service never emits `429 Too Many Requests`, never sets `Retry-After`, and holds no counter, token bucket, leaky bucket or per-caller state — which it could not hold anyway, since it is stateless between requests (`src/server.js:28-29`).

| Bound on traffic | Value | Imposed by |
| --- | --- | --- |
| Concurrent connections | Host limits: file descriptors and the kernel's accept queue | The operating system, not the application |
| Request head size | 16 KiB, above which Node answers `431` before the listener runs | Node's HTTP parser (`README.md:273-275`) |
| Slow or unbounded request body | 300 s `requestTimeout`, the only ceiling on a body the application drains | Node's default, not configured in this code (`blitzy/documentation/Project Guide.md` §6 risk 6) |
| Idle keep-alive connection | 5 s, advertised as `Keep-Alive: timeout=5` | Node's default; no timeout is assigned in this code |
| Rejected `CONNECT` socket | 5 s from hand-off, unref'd timer | `src/server.js:203-206` |
| Per-request CPU and memory | Constant; no I/O, body at most 36 bytes, no retention | `src/server.js:109-141` |

Two integration facts follow. The process publishes no metric a limiter could act on — no counters, no access log, no `/metrics` route (5.4.1) — so any threshold must be measured outside the process, by a proxy or by host resource accounting. And the only capacity lever inside the design is process count: each `node src/server.js` is an independent, stateless unit, so an external balancer may spread traffic across any number of them without coordination (6.1.2.4). The project's own mitigation for the missing limits is to front the service with a proxy that caps rate and body size if it is ever exposed beyond a trusted network (`blitzy/documentation/Project Guide.md` §6 risks 3 and 6, 3.4.5).

#### 6.3.2.5 Versioning approach

No interface versioning mechanism exists. The API has no version in its URI (`/` only — `/v1`, `/v2` and every other path return `404 Not found.`), no version header, no media-type version parameter, no deprecation or sunset headers, and no version identifier in any response: no `Server` header, and no route that reports a build or version.

| Versioning mechanism | Present? | What stands in for it |
| --- | --- | --- |
| URI path versioning (`/v1/...`) | No | Every non-`/` path is `404`, so a version prefix would simply not resolve (`src/server.js:263-267`) |
| Header or media-type versioning | No | No request header is read; the response media type is fixed (`src/server.js:40`) |
| Response version disclosure | No | No `Server`, `X-Version` or equivalent header is emitted; no version route exists |
| Deprecation signalling | No | No `Deprecation`, `Sunset` or `Warning` header is ever set |
| Artefact version | Yes, npm only | `version: "1.0.0"` in the manifest and lockfile, `private: true`, so the package is never published for consumers to pin (`package.json:3`, `package.json:5`, `package-lock.json:3`) |
| Contract-change detection | Yes, by tests | The suite holds every expected status, header and body as independent literals, so any change to the contract fails the run rather than silently shipping (`test/server.test.js:17-19`, `test/server.test.js:871-1813`) |

The integration consequence is that a client pins **the documented contract, not a version number**: the twelve-row table in `README.md:277-289` plus the rules around it are the effective interface definition, and 6.3.2.7 restates them as a specification. A breaking change — a changed body, status, or header — would be observable only as a change to that document and to the test expectations; there is no negotiation, no content-type switch and no version header by which a client could opt into an older shape.

#### 6.3.2.6 Documentation standards

The documentation of this API is prose-first and deliberately small: one normative README, source-level JSDoc, and a test suite that pins the contract. There is no machine-readable specification — no OpenAPI, Swagger, JSON Schema, AsyncAPI or generated reference — and no changelog or versioned documentation set.

| Artefact | Role in the documentation standard | Source |
| --- | --- | --- |
| `README.md` contract section | Normative: a twelve-row request-to-status/headers/body table, plus the name, path and method rules and the precedence order | `README.md:266-325` |
| README examples and troubleshooting | Illustrative but exact: each `curl` invocation is paired with its real output, and each start-up failure with its message and exit code | `README.md:151-264`, `README.md:327-363` |
| Interface summary comment | Declarative: the file's header comment restates the whole interface, including precedence and the `CONNECT` rule | `src/server.js:3-30` |
| JSDoc on the public functions | Behavioural: `greet` documents trimming, the code-point limit, escaping policy and return shape; `createServer` documents the test seam and the no-listen guarantee | `src/server.js:88-108`, `src/server.js:234-247` |
| `test/server.test.js` | Executable: 20 tests whose expected strings are written out independently of the code under test, so the suite is the machine-checked form of the contract | `test/server.test.js:3-20`, `test/server.test.js:871-1813` |
| `node --check` | Mechanical: both source files are kept syntax-clean as a gate, with no linter or formatter configuration in the tree | `blitzy/documentation/Project Guide.md` Appendix A |

Two documentation couplings are worth knowing before changing the API. The five response bodies exist as code literals only in the frozen `MESSAGES` table, but they are also quoted in the header comment and the `greet` JSDoc, so a message change must touch three places (`src/server.js:9-18`, `src/server.js:100-102`, `src/server.js:46-52`; recorded as divergence 5 in `blitzy/documentation/Project Guide.md` §5.2). And because the tests duplicate every expected literal, a well-intentioned change to the contract cannot pass `npm test` without also being written into the suite — which is what makes the suite the practical gate for any integration-facing change.

#### 6.3.2.7 Published request and response specification

The tables below are the complete interface specification, restated from the code and from `README.md:277-289`, with the byte counts that a client can assert on. Every one of them was verified against a running instance on Node v22.23.5.

**Table 6.3-6 — Request specification**

| Request target | Methods accepted | Query keys read | Outcome |
| --- | --- | --- | --- |
| `/` (also `/?`, or any query without `name`) | `GET` | none effective | `200 Hello, world!`, `Content-Length: 13` |
| `/?name=<value>` | `GET` | first `name`, case-sensitive | `200 Hello, <value>!` (`Content-Length` 8 + UTF-8 bytes of the trimmed value) |
| `/?name=` blank, or whitespace only after trimming | `GET` | first `name` | `200 Hello, world!`, `Content-Length: 13` |
| `/?name=<more than 50 code points after trimming>` | `GET` | first `name` | `400 Name must be 50 characters or fewer.`, `Content-Length: 36` |
| `/` | every recognised method except `GET` (including `HEAD`, `OPTIONS`, `POST`, `TRACE`, WebDAV verbs) | — | `405 Method not allowed.`, `Allow: GET`, `Content-Length: 19` |
| any path other than `/` (including `*` and absolute-form targets) | any recognised method | — | `404 Not found.`, `Content-Length: 10` |
| any path | a token the parser does not recognise (`FOO`, `get`) | — | Node's native `400 Bad Request`, empty body, only `Connection: close` |
| `CONNECT /` | `CONNECT` | — | raw `405` with the three common headers, `Allow: GET`, `Content-Length: 19`, `Connection: close`, no `Date` |
| `CONNECT <host>:<port>` | `CONNECT` | — | raw `404` with the three common headers, `Content-Length: 10`, `Connection: close`, no `Date`, never a tunnel |

**Table 6.3-7 — Response header set**

| Header | Value | Emitted on |
| --- | --- | --- |
| `Content-Type` | `text/plain; charset=utf-8` | Every application-generated response, managed and raw |
| `Content-Length` | Exact UTF-8 byte count of the body: 13, 10, 19, 21, 36, or 8 plus the name's bytes | Every application-generated response |
| `X-Content-Type-Options` | `nosniff` | Every application-generated response |
| `Allow` | `GET` | `405` responses only |
| `Date`, `Connection`, `Keep-Alive` | Set by Node: `Connection: keep-alive` with `Keep-Alive: timeout=5`, or `Connection: close` when requested | Managed responses; absent from raw `CONNECT` replies, which carry `Connection: close` set by the application |

Headers a client must **not** expect, because no code path emits them: `Server`, `Cache-Control`, `ETag`, `Last-Modified`, `Vary`, `Content-Encoding`, `Access-Control-*`, `Set-Cookie`, `WWW-Authenticate`, `Retry-After`, `Location` (5.4.4, `src/server.js:127-135`).

**Table 6.3-8 — Status-code semantics and client handling**

| Status | Meaning at this API | Client handling |
| --- | --- | --- |
| `200` | The route's greeting was produced | Body is the greeting; no parsing needed, it is plain text |
| `400` | Two distinct causes: the name exceeded 50 code points (application), or the request was malformed (Node: bad method token, missing `Host`) | Distinguish by body: `Name must be 50 characters or fewer.` is the application's; an empty body is Node's |
| `404` | The path is not `/`, or a `CONNECT` target is not `/` | Treat as "no such resource"; there are no other routes |
| `405` | A recognised method other than `GET` was used on `/` | Retry with `GET`; `Allow: GET` states the only legal method |
| `417`, `431` | Node's own rejections of an unsupported `Expect` or a head over 16 KiB | Out of the documented contract; no application headers accompany them |
| `500` | An unexpected fault occurred before the response was committed | Safe to retry: the greeting has no side effect and every instance is identical |
| no response | The response was committed before the fault, so the connection was destroyed | The client sees a truncated or closed connection and must reconnect |

A complete exchange, as a client sees it:

```sh
curl -i "http://localhost:3000/?name=Ada"
# HTTP/1.1 200 OK · Content-Type: text/plain; charset=utf-8 · Content-Length: 11 · Hello, Ada!
```


### 6.3.3 Message Processing

No messaging architecture exists. There is no message broker, no queue, no topic, no stream processor, no consumer group, no scheduler and no batch job; there are exactly two message flows in the system, and both are synchronous, single-message, request-initiated and answered inside one function call on one event loop (`src/server.js:196-232`, `src/server.js:252-299`).

**Table 6.3-9 — Message-processing areas and their disposition**

| Area | Disposition | Basis |
| --- | --- | --- |
| Event processing patterns | Absent as an application concern; the only events are the four Node server events, of which two are attached | 6.3.3.2 |
| Message queue architecture | Absent: no broker client, no producer or consumer, no acknowledgement or retry path | 6.3.3.3 |
| Stream processing design | Absent as a pipeline; the sole streaming behaviour is an inbound body drained and discarded | 6.3.3.3 |
| Batch processing flows | Absent: every request is an independent, synchronous unit with no batching, windowing or aggregation | 6.3.3.4 |
| Error handling strategy | Present and specific: a three-rung response ladder plus Node-native rejections that occur before the service runs | 6.3.3.5 |

#### 6.3.3.1 The two message flows

Every message the service ever processes belongs to one of two flows, and they differ in who owns the socket after Node hands it over.

| Flow | Trigger and path through the code | What crosses the boundary | Evidence |
| --- | --- | --- | --- |
| Managed request/response | Node's parser emits the request; `handleRequest` drains the body, splits the target, applies `404` → `405` → `400` → `200`, and `send` writes status, headers and body | Method, raw target and (from it) the first `name` value in; one of five fixed bodies out, with three fixed headers | `src/server.js:252-299`, `src/server.js:138-141` |
| Raw `CONNECT` reply | Node hands the raw socket to the `connect` listener; `rejectConnect` frames the reply by hand, half-closes and bounds the socket at 5 s | `CONNECT` target in; a hand-framed `405` or `404` with `Connection: close` out; no tunnel is ever established | `src/server.js:186-232`, `src/server.js:302` |

A single request is processed completely and synchronously: there is no `await`, no deferred callback, no queued continuation and no second event-loop turn between parsing and `res.end` (`src/server.js:251-298`). That is what makes the single `try/catch` in each listener able to observe failures from routing, from the greeting policy and from the write calls alike, and it is why per-message latency carries no queueing component.

An inbound message body, when a client sends one, is not a message the service reads: `req.resume()` drains it chunk by chunk and discards it, so a `POST` carrying a body still receives its `405` promptly instead of stalling on unread input (`src/server.js:256-258`; asserted by T9 at `test/server.test.js:1076`; confirmed with a chunked `POST` against a live instance).

#### 6.3.3.2 Event processing patterns

The service neither publishes nor subscribes to any application event. It defines no event names, emits nothing for a consumer to observe, and holds no listener registry beyond the four events Node's `http.Server` itself emits. Table 6.3-10 lists them, and the fourth row is the only one with an integration consequence.

**Table 6.3-10 — The complete event surface**

| Server event | Listener attached by this code | Where | Consequence |
| --- | --- | --- | --- |
| `request` | Yes, implicitly, as the callback to `http.createServer(handleRequest)` | `src/server.js:301` | Every non-`CONNECT` request is routed through `handleRequest` |
| `connect` | Yes, `server.on('connect', rejectConnect)` | `src/server.js:302` | `CONNECT` is answered on the raw socket and never tunnelled |
| `error` | Yes, but only inside `start()`, i.e. only when the file is the entry point | `src/server.js:333-349` | A start-up failure prints one message and sets exit code 1; a post-listen error is logged and serving continues. **A server created through `createServer()` and started by an embedding caller has no `error` listener**, so such a caller must attach its own or an emitted error will throw |
| `listening` | Yes, as the callback to `server.listen` inside `start()` | `src/server.js:354-356` | The one readiness line, `Listening on http://localhost:<port>` |

`upgrade` is deliberately not attached, which is why an `Upgrade: websocket` request receives the ordinary `200` text response rather than a `101` — verified against a live instance. Beyond the socket, the service's only outbound signals are one `stdout` line per start and at most one `stderr` line per fault (`src/server.js:355`, `src/server.js:178-183`); nothing is emitted to a webhook, a log shipper, a metrics collector or an event bus (3.4.3). Nor are any process signals handled: no `SIGTERM` or `SIGINT` handler exists, so shutdown is the process ending rather than a drain (5.4.6, 6.1.4.2).

#### 6.3.3.3 Message queue and stream processing design

Neither a queue nor a stream pipeline exists. Table 6.3-11 lists the constructs such a design would consist of and what, if anything, occupies that role.

**Table 6.3-11 — Queue and stream constructs**

| Construct | Present? | What occupies that role, if anything |
| --- | --- | --- |
| Broker client, connection or channel | No | Nothing; no broker vocabulary appears in the source, and no dependency could supply a client (`package.json:10-11`) |
| Producer, consumer, consumer group | No | Nothing; the service never reads from or writes to a topic, subscription or partition |
| Acknowledgement, redelivery, dead-letter path | No | Nothing; a failed request is answered `500` or the connection is destroyed, with no record kept (`src/server.js:285-298`) |
| Application-level in-memory queue | No | Nothing; there is no array, buffer or pending list at module scope, only frozen constants (`src/server.js:34-86`) |
| Backlog or backlog metric | No | Only the kernel's accept queue for the listening socket, which the process cannot observe (6.1.3.2) |
| Streaming response (chunked, SSE, WebSocket) | No | `send` calls `res.end(body)` with a complete string once; no `pipe`, no chunk writes, no `101` upgrade |
| Streaming request consumption | Yes, in one narrow sense | `req.resume()` reads the inbound body chunk by chunk and discards it, which is a drain rather than a processing pipeline (`src/server.js:258`) |
| Backpressure signalling to a producer | No | Nothing; the service produces one small response per request and has no upstream producer to signal |

The practical integration reading is that **delivery semantics are the client's, not the broker's**: there is no acknowledgement, no at-least-once or exactly-once guarantee, no ordering guarantee across requests, and no retry on the service side. A client that needs durable delivery, ordering or fan-out must build it outside this service, because the service's only durable behaviour is producing a deterministic answer to a synchronous question.

#### 6.3.3.4 Batch processing flows

No batch flow exists. Every request is a discrete, immediately answered unit, and no mechanism groups them: there is no scheduler, no `cron`, no job table, no window, no aggregation endpoint, no bulk or multi-name operation and no import or export path. The only timer anywhere in the runtime source is the 5-second `CONNECT` socket lifetime, and it is `unref`'d so it can never keep the process alive on its own (`src/server.js:203-206`).

| Batch concern | Present? | Consequence |
| --- | --- | --- |
| Scheduled or periodic work | No | The process does nothing when idle; no cache is warmed and no state is refreshed |
| Bulk endpoint (many names per call) | No | N greetings require N requests; parameters other than the first `name` are ignored (`src/server.js:281`) |
| Aggregation, windowing, fan-in | No | Each response depends on exactly one request and on nothing that happened before it |
| Chunked or resumable ingestion | No | A body is discarded, never accumulated, so there is nothing to ingest |
| Load-test evidence of the per-request model | Yes | 1.63 million sequential requests with unique names each received their own greeting, with zero errors and descriptors returning to baseline (`blitzy/documentation/Project Guide.md` §4) |

The consequence for an integrating system is throughput-shaped rather than correctness-shaped: high-volume use means many concurrent connections or many processes, not a batch interface. Because every instance is stateless and every answer deterministic, distributing those calls across instances changes nothing the caller can observe (6.1.2.4).

#### 6.3.3.5 Error handling strategy

The strategy has three rules, and the same three apply to every flow: wrap the whole listener body so a fault costs one response rather than the process; attempt a replacement response only while one can still truthfully be written; and keep serving afterwards (`src/server.js:198-231`, `src/server.js:251-298`). The per-failure-class mechanics and the two recovery flowcharts are in 5.4.3 and are not repeated here; Table 6.3-12 states what an integrator observes and whether a retry is safe.

**Table 6.3-12 — Failure classes as an integrating client sees them**

| Failure class | What the client observes | Safe to retry? | Source |
| --- | --- | --- | --- |
| Fault before the response head is written | `500 Internal Server Error`, `Content-Length: 21`, body `Something went wrong.`; the process keeps serving | Yes — the greeting has no side effect and instances are identical | `src/server.js:285-293` |
| Fault after the head is committed, or the `500` itself cannot be written | The status line and headers, then a closed connection with no or partial body | Yes, on a new connection — the outcome carries no state to corrupt | `src/server.js:291-297` |
| `CONNECT` fault before commit | A hand-framed `500` with `Connection: close`; otherwise the socket is destroyed | Yes, but expect the same treatment: `CONNECT` is never tunnelled | `src/server.js:220-231` |
| Malformed request rejected by Node | Node's native `400`, empty body, only `Connection: close`; no application headers | Not without fixing the request | `README.md:287`, verified live |
| Request head over 16 KiB | Node's native `431`, `Connection: close` | Not without shrinking the head (no headers the service needs are large) | `README.md:273-275`, verified live |
| Unsupported `Expect` value | Node's native `417`; with `Expect: 100-continue`, a `100 Continue` interim reply precedes the route's answer | Not without changing `Expect` | Verified live; `blitzy/documentation/Project Guide.md` §5.2 row 6 |
| `CONNECT` client that idles or trickles | The socket closes about 5 s after hand-off, whether or not a reply was already written | Yes; keep the socket short-lived | `src/server.js:200-206`, `Project Guide` §4 |
| Start-up failure (invalid `PORT`, port in use) | Connection refused; one exact `stderr` message; exit status 1 | Not until the operator fixes the cause | `src/server.js:325-345` |

Three properties of this strategy shape an integration more than the individual rows do. First, **failures are never silent to the client** — a status or a closed connection, never a fabricated `200`. Second, **failures are opaque by design**: the `stderr` line carries only a stage literal and an error class label plus an allow-listed code, with no message, stack, request target or correlation identifier, so a client that needs to report a failure to the operator must supply its own time, target and identifier, since the service records none (`src/server.js:152-183`, 5.4.2). Third, **there is no automatic recovery of the client's request**: no retry, no `Retry-After` hint and no idempotency key mechanism, because the only operation is a side-effect-free read (6.1.2.6).


### 6.3.4 External Systems

There are no external systems on either side of this service. It calls none, and none calls it except a client that opens a TCP connection and speaks HTTP/1.1. Table 6.3-13 records the disposition of each requested area; the subsections that follow state the evidence and the operational consequences.

**Table 6.3-13 — External-system areas and their disposition**

| Area | Disposition | Basis |
| --- | --- | --- |
| Third-party integration patterns | Absent: no outbound call of any kind, and no inbound callback path beyond the one route | 6.3.4.1 |
| Legacy system interfaces | Absent: no SOAP, EDI, file, fixed-width, socket or cross-language interface exists; the two Python files in the tree are unrelated samples | 6.3.4.2 |
| API gateway configuration | Absent from the repository; the process performs no gateway function, so every fronting concern is the operator's | 6.3.4.3 |
| External service contracts | None held; the service publishes an inbound contract and consumes nothing | 6.3.4.4 |
| Client compatibility | Constrained but well-defined; tabulated per client class | 6.3.4.5 |

#### 6.3.4.1 Third-party integration patterns

No third-party integration pattern is implemented. The process makes no outbound connection at any point in its life: the single import is `node:http`, used for `createServer` and `STATUS_CODES` only, and there is no `http.request`, `https.request`, `fetch`, agent, socket or DNS lookup in the source (`src/server.js:32`, `src/server.js:187`, `src/server.js:301`). The test suite addresses `127.0.0.1` explicitly so that not even DNS resolution occurs (`test/server.test.js:34-38`).

**Table 6.3-14 — Third-party integration patterns**

| Pattern | Present? | What would be required, and why it is not there |
| --- | --- | --- |
| Outbound REST or RPC call | No | No client, no base URL, no credential, no timeout, no retry, no circuit breaker — nothing to protect or configure (6.1.2.5) |
| Outbound webhook or event emission | No | No reserved event names, no payload builder, no delivery path; the only outbound signals are two stdio channels |
| Inbound webhook or callback endpoint | No | Any such call is simply a `GET` on a path other than `/`, answered `404 Not found.` (`src/server.js:263-267`) |
| OAuth 2.0 / OIDC token exchange | No | No token handling, no client registration, no JWKS fetch (5.4.4, 3.4.2) |
| Mutual TLS or certificate trust store | No | No TLS layer exists, so no certificate is presented, validated or required |
| Message broker or stream platform | No | No client library, no broker address, no serialisation format (6.3.3.3) |
| Shared database or cache | No | No driver, no connection string, no schema, no migration; the service stores nothing (5.3.3) |
| File exchange (SFTP, S3, mounted volume) | No | No `node:fs` import exists, so no path can be read or written at runtime |
| Notification service (email, SMS, chat) | No | No provider, key or template |
| Observability exporter (APM, metrics, logs) | No | No agent, SDK, endpoint or exporter; diagnostics go to the process's own `stderr` (3.4.3) |
| npm registry | Not at runtime | Consulted only by npm itself, and only in the sense that `npm install` requests nothing (`README.md:30-31`) |

Adding any of these would be a design change rather than a configuration change, because no seam exists for it: the handler is synchronous, has no timeout configuration, no retry budget, no credential store and no place to record outbound state (`src/server.js:251-298`).

#### 6.3.4.2 Legacy system interfaces

No legacy interface exists in any form: no SOAP envelope, no XML, no EDI document, no fixed-width record, no CSV interchange, no FTP or SFTP drop, no raw socket protocol, no ASN.1 or binary framing, and no cross-language boundary such as a native addon, FFI binding or spawned process.

Three files in the tree are easy to mistake for legacy interfaces, and none of them is one:

| Path | What it actually is | Relationship to the service |
| --- | --- | --- |
| `submod.py` | A five-line Python 3 sample declaring `print_hi(name)`, which prints a hard-coded string and never interpolates its argument | Unrelated; nothing imports it, nothing executes it, and the Node service cannot call it (no `child_process`, no FFI) |
| `test/main.py` | A five-line Python sample printing `Hello Blitzy` | Unrelated placeholder beside the real suite; `npm test` never runs it (`package.json:9`) |
| `SubMod121426` | A one-byte tracked file containing only a newline | No content, no code, no configuration |

The project records the first of these as an open ownership question rather than an interface: the README was replaced wholesale, `submod.py` was kept unchanged, and nothing in the service depends on it (`blitzy/documentation/Project Guide.md` §5.2 row 4). For integration purposes the statement is simply that the repository interchanges nothing with any other runtime.

#### 6.3.4.3 API gateway configuration

The repository contains no gateway, proxy, ingress, load-balancer or route configuration of any kind — no `nginx.conf`, no Envoy or Traefik file, no Kubernetes `Ingress`, no serverless route table, no Dockerfile and no compose file. Equally, the process performs no gateway function itself: it has one route, no path rewrite, no upstream selection, no header manipulation, no authentication, no quota, no transformation, no retry and no circuit breaking.

Table 6.3-15 therefore states, function by function, what the service provides and what any deployment that needs the function must supply in front of it.

**Table 6.3-15 — Gateway functions: supplied versus required externally**

| Gateway function | Provided by the service | Required from an external front end |
| --- | --- | --- |
| TLS termination and certificate management | No; plaintext HTTP/1.1 only (`src/server.js:32`) | Yes, for any `https://` endpoint or any traffic crossing an untrusted network |
| Authentication and authorization | No; every caller is identical (6.3.2.2, 6.3.2.3) | Yes, if callers must be identified or restricted |
| Rate limiting, quotas, load shedding | No; no `429` or `Retry-After` exists (6.3.2.4) | Yes, if the service is exposed beyond a trusted network |
| Request body size cap | No; bodies are drained without a limit (`src/server.js:256-258`) | Yes, if large uploads are possible (`Project Guide` §6 risk 6) |
| Health checking | Only `GET /` answering `200 Hello, world!`; no `/health` route (`src/server.js:263-267`) | A probe configured against `GET /` that asserts the body, not just the status |
| Path routing across services | No; one route, every other path `404` (`src/server.js:263-267`) | Any multi-service routing must live in the gateway |
| Client-address propagation | No; no `X-Forwarded-For`, `Forwarded` or `X-Real-IP` is read | Nothing to configure; the service cannot use it, and access logs must be kept at the proxy |

Four properties of the service constrain how a front end must be configured, and each follows from the code rather than from preference. A proxy must forward in **origin-form**, because `splitTarget` compares the raw target to `/` by strict equality and an absolute-form request line is answered `404` (`src/server.js:144-150`). A proxy must not expect the service to enforce **connection lifetime**: keep-alive idles out after 5 s, so upstream pool idle timeouts longer than that will occasionally reuse a socket the origin has just closed (`README.md:271-275`). A proxy that forwards `CONNECT` will receive the raw `405` or `404` with `Connection: close` and no tunnel, which is the intended behaviour rather than a failure (`src/server.js:196-232`). And a proxy that adds correlation or tracing headers will find them ignored and absent from any service log, so request identity must be recorded on the proxy side (`src/server.js:152-183`, 5.4.2).

#### 6.3.4.4 External service contracts

The service holds no external service contract, in either direction of obligation: it consumes no API, subscribes to no feed, and participates in no partner agreement, schema registry, certificate rotation schedule or credential lifecycle. There is no credential in the repository to rotate, and no third-party dependency whose version could drift, because the dependency set is empty and the lockfile resolves only the root package (`package.json:10-11`, `package-lock.json:6-15`).

What it does have is a **published inbound contract** — the twelve-row response matrix and its rules (`README.md:277-289`, `README.md:296-325`), restated as a specification in 6.3.2.7. Table 6.3-16 records which elements a client integrator would normally expect from a service contract and what this one actually offers.

| Contract element | Offered here | Evidence |
| --- | --- | --- |
| Response schema | Five fixed plain-text bodies, byte-exact, with a declared `Content-Length` | `src/server.js:46-52`, Table 6.3-7 |
| Error semantics | `400` for an over-long name, `404` for an unknown path, `405` for a wrong method, `500` for an internal fault, plus Node-native `400`/`417`/`431` before the service runs | Table 6.3-8 |
| Availability or latency commitment | None declared; the repository states no SLA, latency or throughput target | 5.4.5 |
| Change notification or deprecation window | None; no version header, no changelog, no `Deprecation`/`Sunset` signalling | 6.3.2.5 |
| Request identity or tracing | None; no correlation identifier is accepted, echoed or logged | 5.4.2 |
| Support and escalation path | None recorded in the repository beyond the README's troubleshooting section | `README.md:327-363` |

An integrating team should therefore treat the contract as **narrow and stable rather than guaranteed**: deterministic bytes per method and target, no negotiated features, and no notification mechanism if those bytes ever change.

#### 6.3.4.5 Client compatibility

Because the interface is a fixed byte contract, whether a given client class can integrate is a matter of what that client requires, not of what the service offers.

**Table 6.3-17 — Client compatibility by class**

| Client class | Compatible? | Constraint the client will meet |
| --- | --- | --- |
| `curl`, `wget`, CLI HTTP clients | Yes | Documented examples and expected output exist for each call (`README.md:151-264`) |
| Server-side HTTP clients (Node, Python, Java, Go) | Yes | Nothing beyond a TCP connection and HTTP/1.1 framing is required |
| Browser same-origin navigation or `fetch` | Yes | Plain text renders unescaped as text, guaranteed by `nosniff` (`README.md:306-307`) |
| Browser cross-origin `fetch` | No, for reading the body | No `Access-Control-Allow-Origin` or other CORS header is emitted, so a browser blocks the response from being read |
| Client requiring TLS, HTTP/2 or HTTP/3 | No | Plaintext HTTP/1.1 only; a terminating proxy must be added |
| WebSocket or SSE client | No | No `101` upgrade and no streaming response exists (6.3.2.1, 6.3.3.3) |
| Client that probes with `HEAD` | Partly | `HEAD` is answered `405` with `Allow: GET` and a declared `Content-Length` of 19, not a `200` (`README.md:284`) |
| Monitoring probe against `/health` or `/healthz` | No | Every non-`/` path returns `404`; the probe must target `GET /` and assert the body (5.4.1) |
| Reverse proxy or load balancer | Yes | Must forward in origin-form and treat keep-alive idle as 5 s (6.3.4.3) |
| `CONNECT`-issuing forward proxy | No | `CONNECT` is rejected with a raw `405` or `404` and never tunnelled (`src/server.js:196-232`) |
| Message-broker or gRPC client | Not applicable | No such protocol is served |

For any integration, the compatibility question reduces to five checks that the published contract already answers: the client must speak HTTP/1.1 in origin-form, must accept a plain-text body with no compression and no caching directives, must use `GET` on `/`, must not depend on authentication or CORS, and must tolerate a `500` or a closed connection as a possible answer.


### 6.3.5 Integration Diagrams

The five figures below cover the integration view: where messages enter and stop, how the API pipeline decides an answer, what each client class observes, how a fault is reported, and where an operator-supplied front end sits. They are integration-specific; the service-interaction, scalability and resilience figures are in 6.1.5, and the per-failure recovery flowcharts are in 5.4.3.

**Figure 6.3-1 — Integration flow: inbound clients, one boundary, no outbound edge**

```mermaid
flowchart LR
    subgraph ClientSide["Integrating clients"]
        Curl["curl or CLI HTTP client"]
        Browser["Browser, same origin"]
        SrvClient["Server-side HTTP client"]
        Probe["Monitoring probe using GET /"]
        Front["Reverse proxy or balancer<br/>operator-supplied, not in this repository"]
    end
    subgraph Service_["hello-service: one process, one port, one module"]
        Listen["Listening socket<br/>PORT, unspecified address, plaintext"]
        Req["handleRequest<br/>drain, split, decide"]
        Greet["greet<br/>trim and 50 code points"]
        Frame["textHeaders and send<br/>plain text plus nosniff"]
        Conn["rejectConnect<br/>raw 405 or 404, 5 second cap"]
        Signals["stdout readiness line<br/>stderr fault line"]
    end
    TerminalNode["Terminal node: no outbound call<br/>no client, no broker, no datastore, no identity provider"]
    Curl --> Listen
    Browser --> Listen
    SrvClient --> Front
    Probe --> Listen
    Front --> Listen
    Listen --> Req
    Listen --> Conn
    Req --> Greet
    Req --> Frame
    Conn --> Frame
    Frame -.->|"flows stop here"| TerminalNode
    Signals -.->|"one line each way"| TerminalNode
```

*What it establishes:* every edge into the process is inbound TCP, and no edge leaves it — the diagram has no downstream node because `src/server.js` contains no client (`src/server.js:32`, `src/server.js:196-304`). The proxy and the probe are shown as clients, not as components of this repository.

**Figure 6.3-2 — API architecture: one synchronous pipeline with fixed precedence**

```mermaid
flowchart TB
    subgraph Ingest["Node.js HTTP/1.1 parser"]
        ParseHead["Parse request head<br/>16 KiB limit, Host required"]
        NativeReply["Native reply before any listener<br/>400, 417 or 431 with Connection close"]
        DrainBody["Body drained with resume<br/>never parsed, never buffered"]
    end
    subgraph Decision["Application decision: 404 then 405 then 400 then 200"]
        SplitTarget["splitTarget<br/>raw target cut at the first question mark"]
        PathCheck{"path equals slash?"}
        MethodCheck{"method is GET?"}
        LengthCheck{"trimmed name over 50 code points?"}
        R404["404 Not found.<br/>Content-Length 10"]
        R405["405 Method not allowed.<br/>Allow GET, Content-Length 19"]
        R400["400 Name must be 50 characters or fewer.<br/>Content-Length 36"]
        R200["200 greeting<br/>Content-Length 13 or 8 plus name bytes"]
    end
    subgraph Framing["Fixed framing shared by every response"]
        FixedHeaders["Content-Type text/plain with charset utf-8<br/>Content-Length byte exact<br/>X-Content-Type-Options nosniff"]
        NodeAdded["Node adds Date, Connection keep-alive<br/>and Keep-Alive timeout 5"]
    end
    ParseHead --> NativeReply
    ParseHead --> DrainBody
    DrainBody --> SplitTarget
    SplitTarget --> PathCheck
    PathCheck -->|"no"| R404
    PathCheck -->|"yes"| MethodCheck
    MethodCheck -->|"no"| R405
    MethodCheck -->|"yes"| LengthCheck
    LengthCheck -->|"yes"| R400
    LengthCheck -->|"no"| R200
    R404 --> FixedHeaders
    R405 --> FixedHeaders
    R400 --> FixedHeaders
    R200 --> FixedHeaders
    FixedHeaders --> NodeAdded
```

*What it establishes:* the whole API is one pass with no negotiation, no middleware and no header inspection — the parser may answer before the application runs, and after that only three request properties (`method`, raw target, first `name` parameter) can change the outcome (`src/server.js:252-299`, `src/server.js:127-141`).

**Figure 6.3-3 — Message flow for each client class**

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant P as Node.js parser
    participant H as handleRequest
    participant K as rejectConnect
    participant S as Connection

    alt GET on the greeting route
        C->>P: GET /?name=Ada HTTP/1.1 with Host
        P->>H: request event, body drained
        H->>H: splitTarget, URLSearchParams get name, greet
        H->>S: 200 with three fixed headers, Content-Length 11
        S-->>C: Hello, Ada!
    else Recognised method other than GET on slash
        C->>P: POST / HTTP/1.1 with a body
        P->>H: request event, body drained with resume
        H->>S: 405 with Allow GET, Content-Length 19
        S-->>C: Method not allowed.
    else Unrecognised method token
        C->>P: FOO / HTTP/1.1
        P-->>C: native 400, Connection close, empty body
    else CONNECT, never tunnelled
        C->>P: CONNECT example.com:443 HTTP/1.1
        P->>K: connect event, raw socket handed over
        K->>S: hand-framed 404, Connection close, no Date
        K->>S: half-close, socket bounded at 5 seconds
    end
```

*What it establishes:* each client class receives a different framing path but the same fixed bodies and header set, and only the `CONNECT` branch bypasses Node's response machinery entirely (`src/server.js:186-232`, `src/server.js:252-303`; confirmed against a live instance).

**Figure 6.3-4 — Message-processing error flow as a client observes it**

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant H as Listener
    participant L as stderr log
    participant S as Connection

    Note over H: Every listener body is wrapped in try/catch
    H->>H: fault in routing, greeting or the write call
    H->>L: one line with a stage literal and an error class label
    alt Reply not yet committed
        H->>S: 500 Something went wrong. with Content-Length 21
        S-->>C: truthful status, connection stays in step
    else Reply committed or the 500 unwritable
        H->>S: destroy the connection
        S-->>C: truncated or closed response, reconnect to retry
    end
    Note over H,L: No message, stack, target or caller data reaches the log
```

*What it establishes:* a fault ends in one of two client-visible states — a truthful `500` or a closed connection — never in a fabricated success and never in a stopped process, while the diagnostic line stays free of request data (`src/server.js:285-298`, `src/server.js:152-183`).

**Figure 6.3-5 — Deployed integration path with an operator-supplied front end**

```mermaid
sequenceDiagram
    autonumber
    participant C as External client
    participant G as Front end: TLS, auth, limits
    participant S as hello-service process

    C->>G: HTTPS request
    G->>G: terminate TLS, authenticate, apply quota and body cap
    G->>S: plain HTTP/1.1 in origin-form on PORT
    alt Path is slash
        S-->>G: 200 plain text, nosniff, keep-alive 5 seconds
        G-->>C: HTTPS response
    else Any other path, including health paths
        S-->>G: 404 Not found.
        G-->>C: 404
    end
    Note over G,S: Health checks must call GET / and assert the body<br/>Forwarding headers are ignored by the service
```

*What it establishes:* every capability the API lacks — encryption, identity, quota, body cap, path routing — must exist in a component this repository does not contain, and the contract across that boundary stays plain HTTP/1.1 in origin-form (6.3.4.3, `blitzy/documentation/Project Guide.md` §6 risks 3 and 6).


### 6.3.6 External Dependency Inventory

Every dependency this system has is either part of the Node.js runtime or the operator's host. There are no declared packages, no transitive packages, no services and no credentials. Table 6.3-18 is the complete inventory; nothing outside it is required to build, start, serve or test the service.

**Table 6.3-18 — Complete external dependency inventory**

| Dependency | Type | Version constraint | Evidence |
| --- | --- | --- | --- |
| Node.js runtime | Platform | `>=20` declared; 20.20.2 verified for the project, 22.23.5 in this checkout; 20 reached end of life on 2026-04-30 | `package.json:8`, `README.md:8-14`, `blitzy/documentation/Project Guide.md` Appendix D |
| `node:http` | Runtime built-in | Bundled with the runtime; the only module the service imports | `src/server.js:32` |
| npm | Toolchain | The npm bundled with Node.js; `npm install` and `npm start` only | `package.json:9`, `README.md:22-31` |
| `node:test`, `node:assert`, `node:net`, `node:path`, `node:child_process`, `node:http` | Test-time built-ins | Bundled; used only by the suite, never by the service | `test/server.test.js:22-29` |
| npm packages (runtime or development) | Package | None declared, none resolved — the lockfile's only entry is the root package | `package.json:10-11`, `package-lock.json:6-15` |
| Outbound network access | Service | Not required at any point; the suite is loopback-only | `README.md:8-9`, `test/server.test.js:34-38` |
| Credentials, keys, certificates, or a secret store | Service | None exist and none can be supplied, because nothing reads one | `src/server.js:323` is the only environment read |
| Broker, database, cache or queue service | Service | None; no client library exists to reach one | `src/server.js:32` |
| Build system, bundler, transpiler, linter, formatter | Toolchain | None; both files are run and checked as written with `node --check` | `blitzy/documentation/Project Guide.md` Appendix A |
| CI/CD pipeline, container or IaC definition | Delivery | None tracked in the repository | Whole-tree inventory, 3.6 |
| Host operating system and a free TCP port | Operator | macOS, Linux or Windows with Node.js 20+; `PORT` from 0 to 65535, default 3000 | `README.md:8-10`, `README.md:51-93` |
| Reverse proxy or balancer, if one is used | Operator, outside the repository | Not specified, not shipped; must forward in origin-form and health-check `GET /` | 6.3.4.3, `blitzy/documentation/Project Guide.md` §6 risks 3 and 6 |

Two entries deserve emphasis because they are the only dependencies that can actually change under the system. The runtime is one: the `engines` field admits Node.js 20, which reached end of life on 2026-04-30, so the platform itself is the only component with a lifecycle the project must manage, and the suite passes on both Node 20 and Node 22 (`README.md:12-14`, `blitzy/documentation/Project Guide.md` §3). The host is the other: with no TLS, no authentication and no rate limiting in the process, the network path is where all three are supplied, and the project records that fact as accepted risk rather than as a code gap (`blitzy/documentation/Project Guide.md` §6 risks 3 and 6).

Dependency risk in the conventional sense is absent: with an empty dependency set and a lockfile that resolves nothing, `npm ci --offline` completes without network access, there is no transitive supply chain to audit and no version of any package that could drift (`README.md:30-31`, `blitzy/documentation/Project Guide.md` §1.3).


### 6.3.7 References

- `src/server.js` — the whole service and therefore the whole integration surface: the interface summary and statelessness statement (3–30), `CONTENT_TYPE` and the frozen `MESSAGES` table (40, 46–52), `greet` and the 50-code-point rule (109–124), `textHeaders`/`send` (127–141), `splitTarget` (144–150), `describeError`/`logSafely`/`rawResponse` (153–193), `rejectConnect` with the 5-second socket lifetime (196–232), `createServer` with the synchronous `handleRequest` and the `connect` listener (248–304), `parsePort`/`start`/`require.main` guard (307–363), and the exports (365). Established the protocol behaviour, the absence of any header or credential inspection, the exact response bytes, the event surface, the error ladder and the zero-outbound-call finding.
- `README.md` — the normative published contract: requirements and the statement that no packages, databases, external services or API keys are needed (8–14), install and run behaviour (22–49), `PORT` handling (51–93), the twelve-row request-to-status/headers/body matrix and header guarantee (266–289), name, path and method rules (296–325), troubleshooting messages (327–363), and the `curl` examples whose outputs were reproduced here.
- `package.json` — the single entry point and script set (`start`, `test`), `main`, `type`, `engines.node >=20`, `private: true`, `version: 1.0.0` and the two empty dependency maps that make the integration footprint empty and the artefact version unpublishable.
- `package-lock.json` — `lockfileVersion` 3 with the root package as the only resolved entry, confirming that no dependency could supply a client, a broker library, a schema validator or a TLS terminator.
- `test/server.test.js` — the executable form of the contract: the literals held independently of the code (17–19, 40–47), the loopback-only `HOST` (34–38), the 5-second `IO_TIMEOUT_MS` (58), `request`/`rawExchange`/`rawRequest` (195, 317, 347), `keepAliveExchange` and `keepAliveRequests` (470, 785), the lifecycle helpers `spawnServer`/`holdPort` (545, 658), and tests T1–T20 (871–1813) covering every interface row, the `CONNECT` path, Node's parser boundary and the `500`-or-destroy rule.
- `blitzy/documentation/Project Guide.md` — runtime validation and recorded caveats: the drive-through results including `CONNECT` and parser-boundary checks (§4), the statement that the service has no external integrations or authentication (§4), the divergence rows on Node's native 400/417 responses and on response bodies quoted in comments (§5.2 rows 5–6), the risk register entries for network exposure, unbounded bodies, literal-only logs and the untested `CONNECT` cap (§6 risks 3, 5, 6, 7), and the command, port, environment-variable and technology-version appendices (A–E).
- `submod.py`, `test/main.py`, `test/README.md`, `SubMod121426` — inspected and ruled out as interfaces: two unrelated Python samples, a one-line Markdown placeholder and a one-byte file containing only a newline.
- `src/` — contains `src/server.js` alone: no module, router, middleware, client or build configuration exists in the folder.
- `test/` — contains the single suite plus the two non-test placeholders above, confirming that no contract, integration or load-test infrastructure exists beyond it.
- `blitzy/` — contains only `documentation/Project Guide.md`, the source of the measured figures quoted here.
- [web] No web sources were used. Every statement in this section rests on the repository, on live protocol probes against a locally started instance (Node v22.23.5) and on the project's own recorded results; no external fact was required. No attachments were supplied with this project.


## 6.4 Security Architecture

### 6.4.1 Security Applicability Determination

**Detailed Security Architecture is not applicable for this system.**

The repository contains no authentication, authorization, session, credential, cryptographic or transport-security code or configuration of any kind. A search of every tracked file for `auth`, `token`, `session`, `cookie`, `password`, `credential`, `secret`, `jwt`, `oauth`, `rbac`, `permission`, `privilege`, `login` and `logout` returns only false positives — HTTP *method tokens* in parser-boundary prose (`src/server.js:21`, `src/server.js:78`), a shell *session* in `README.md:69`, and an operating-system *permission* in `README.md:355`. A search for `node:crypto`, `node:tls`, `node:https`, `createSecureServer`, `strict-transport-security`, `content-security-policy`, `cors`, `access-control` and the common hashing and cipher APIs returns nothing at all.

The reason is structural rather than unfinished. The service is one 365-line CommonJS file whose only import is `node:http` (`src/server.js:32`), with empty `dependencies` and `devDependencies` objects in `package.json` and a lockfile that resolves no package. It has no users, no identity, no roles, no datastore, no outbound connection, no file write and no secret: the sole environment variable read is `PORT` (`src/server.js:323`), and the project guide records that "No credentials, API keys, registries or external services are involved" (`blitzy/documentation/Project Guide.md:52`). There is nothing for an authentication framework to authenticate and nothing for an authorization system to protect.

What follows therefore documents two things: the standard security practices this service does implement in place of a security architecture (this sub-section and 6.4.6), and each absent area the specification asks about, recorded with the evidence for its absence and the operational consequence (6.4.2 through 6.4.5). Section 5.4.4 states the same absence in the cross-cutting-concerns context; this section is the authoritative security reference.

**Standard practices implemented instead**

| Standard practice | How this service applies it | Evidence |
| --- | --- | --- |
| Response hardening | Every generated response is `text/plain; charset=utf-8` with `X-Content-Type-Options: nosniff` and an exact byte `Content-Length`; no other security header is set | `src/server.js:127-135` |
| Least functionality | One route, one method; every other path is `404`, every other method is `405`, and `CONNECT` never opens a tunnel | `src/server.js:263-275`, `src/server.js:196-232` |
| Least input surface | The only accepted input is the first `name` query value, decoded leniently and bounded at 50 Unicode code points | `src/server.js:109-124`, `src/server.js:281` |
| Diagnostic data minimisation | Fault lines carry a class label and an allow-listed code only — never a message, stack, `err.name`, URL, header or peer address | `src/server.js:152-176`, `test/server.test.js:1159-1375` |
| No secrets in the artifact | The deployed artifact is source with no credential; configuration is one validated integer | `src/server.js:307-319`, `package.json:10-11` |
| Zero-dependency supply chain | Nothing to install, audit or pin; `npm ci --offline` must exit 0 and leave the lockfile byte-identical | `package.json:10-11`, `package-lock.json:6-15`, `blitzy/documentation/Project Guide.md` §9 |
| Fail-closed framing | A response is either written whole or its connection is destroyed; no partial or substituted status line is ever sent | `src/server.js:285-298`, `test/server.test.js:1693-1755` |
| Stateless operation | No request data is stored, persisted, cached or logged between requests | `src/server.js:28-29`, `README.md:322-325` |

**Where security responsibility actually sits.** Because the application contributes no identity, no transport encryption and no rate limiting, those three controls must be supplied by the deployment envelope — a TLS-terminating reverse proxy that authenticates callers, and a host firewall that restricts reachability. The listener accepts a host argument of `undefined` (`server.listen(port)`, `src/server.js:354`), so it binds every interface, dual-stack `::` or `0.0.0.0`; the README states plainly that "it listens on all network interfaces" and that Windows may raise a firewall prompt on first start (`README.md:359-362`). The project's risk register accepts that exposure by design on the grounds that responses are fixed plain text with `nosniff`, `CONNECT` never tunnels and nothing is stored, with the mitigation "run only on trusted networks, or deny inbound access with the host firewall" (`blitzy/documentation/Project Guide.md:194`).


### 6.4.2 Authentication Framework

No authentication exists at any layer. The request handler touches exactly three properties of the incoming request — `req.url`, `req.method` and `req.resume()` (`src/server.js:258-281`) — and never reads `req.headers`, a cookie, an authorization scheme or the peer address. The `CONNECT` listener reads only `req.url` (`src/server.js:210`). Every connection that completes the TCP handshake therefore enters the application with full, identical authority; there is no principal to identify and no credential to verify.

| Area | Status | What the code shows | Operational consequence |
| --- | --- | --- | --- |
| Identity management | Absent | No principal, user, tenant or client identifier exists; nothing about the caller is read or retained, and module state holds only frozen constants | No request can be attributed to a caller, by design or after the fact |
| Multi-factor authentication | Not applicable | There is no first factor to supplement and no credential store to draw a second from | Exposure is a network-perimeter question, never an identity question |
| Session management | Absent | No `Set-Cookie` is ever emitted; no session store, cookie parse or session identifier exists. Node adds `Connection: keep-alive` and `Keep-Alive: timeout=5`, which are transport reuse only | Nothing to fixate, steal or expire; every request stands alone |
| Token handling | Absent | No `Authorization`, `X-API-Key`, bearer, basic or JWT parsing anywhere. The only "token" in the codebase is the HTTP *method* token, and `ERR_INVALID_HTTP_TOKEN` is a Node parser-error allowlist entry (`src/server.js:71-86`) | The service cannot accept, validate, rotate or revoke a token because it never looks for one |
| Password policies | Absent | No password field, credential store, hash or salt; `node:crypto` is never imported and no hashing or KDF API appears in the repository | No password can be weak, reused or leaked, and no policy needs documenting |

**Request admission without an identity gate.** The flow below traces the full path a request takes up to the greeting policy. The authentication step is drawn where a reader would expect it, marked absent, so the absence is unambiguous rather than merely unmentioned.

```mermaid
flowchart TD
    A["Client completes the TCP handshake"] --> B["No TLS handshake:<br/>node:http only, plaintext"]
    B --> C["Node HTTP parser reads the request head"]
    C --> D{"Method token recognised<br/>by http.METHODS?"}
    D -- "no" --> E["Node native 400, empty body,<br/>Connection close"]
    D -- "yes" --> F["Authentication gate<br/>absent: no header, cookie,<br/>credential or peer identity is read"]
    F --> G["handleRequest:<br/>req.resume, req.url, req.method"]
    G --> H["One shared authority for every caller:<br/>splitTarget, then 404 / 405 / greet"]
    H --> I["Fixed plain-text body,<br/>nosniff, exact Content-Length"]
    E -.-> J["Connection ends, service keeps listening"]
    I -.-> J
```

Because no step in that flow can fail for want of a credential, the service has no authentication-failure path to log, no lockout state to maintain and no credential-rotation procedure. Its only pre-policy rejection is Node's own parser error, which the service never sees and which carries none of its headers (`README.md:273-275`, `test/server.test.js:1671-1691`).

**Required operational substitute.** Authentication must be supplied in front of the process, for example by a reverse proxy that terminates TLS and validates a client certificate, bearer token or gateway session. Nothing in this repository configures such a proxy; section 3.6.5 records that no container, sidecar or service descriptor exists to carry it. If the service is ever exposed beyond a trusted network, that frontier is the only place identity can be established, because the application offers no hook for it.


### 6.4.3 Authorization System

There is no authorization model in the sense of roles, permissions or protected resources, but the service does contain a real, ordered set of access decisions: four gates that every connection must pass, each of which denies by default. Those gates are the service's entire policy-enforcement surface, and they are documented below as such.

| Area | Status | What the code shows | Operational consequence |
| --- | --- | --- | --- |
| Role-based access control | Absent | No role, group, scope or claim concept exists; module scope holds only constants, the frozen `MESSAGES` table and frozen error tables (`src/server.js:34-86`) | No privilege model exists to misconfigure or over-grant |
| Permission management | Absent | No ACL, policy file, configuration flag or grant is read; the only configuration is `PORT` (`src/server.js:323`) | Access policy cannot drift from deployment configuration, because none is stored |
| Resource authorization | Absent, by collapse | The single resource is the greeting, and it is identical for every caller; nothing identifies a resource owner or a per-caller view | Horizontal and vertical privilege boundaries are structurally impossible |
| Policy enforcement points | Present, four | Path gate, method gate, `CONNECT` gate and Node's parser bound, applied in a fixed order (below) | Uniform, auditable behaviour: the same request always yields the same decision |
| Audit logging | Not implemented | Fault lines only, with no request identity, target, header or address (`src/server.js:152-183`) | No access record exists; the log cannot name who was refused or served |

**Policy enforcement points, in order**

| Order | Enforcement point | Decision | Evidence |
| --- | --- | --- | --- |
| 1 | Node's HTTP parser, before any listener | Unrecognised method token → native `400`; head over 16 KiB → native `431`; unsupported `Expect` → native `417`. The service's code never runs | `README.md:273-275`, `test/server.test.js:1671-1691` |
| 2 | Path gate in `handleRequest` | Target path other than exactly `/` → `404 Not found.`, for every method including `HEAD` and `CONNECT` | `src/server.js:263-267`, `test/server.test.js:1053-1074` |
| 3 | Method gate in `handleRequest` | Any recognised method other than `GET` on `/` → `405 Method not allowed.` with `Allow: GET` | `src/server.js:271-275`, `test/server.test.js:1076-1128` |
| 4 | `CONNECT` gate in `rejectConnect` | `CONNECT /` → raw `405`; `CONNECT` to any other target → raw `404`. No tunnel is opened in either case | `src/server.js:196-232`, `test/server.test.js:1426-1500` |

**Authorization decision flow.** The order is itself a policy decision: the path is checked before the method and the method before the name, so an unknown target always answers `404` and never discloses which methods it would have accepted, and a denied method never reaches the greeting policy.

```mermaid
flowchart TD
    Req["Request reaches a listener"] --> Parser{"Gate 1: Node parser accepts<br/>method token and head size?"}
    Parser -- "no" --> Native["Native 400, 417 or 431<br/>Connection close, no service headers"]
    Parser -- "yes" --> ConnectQ{"Tunnel request on the<br/>connect event?"}
    ConnectQ -- "yes" --> CPath{"Gate 4: target path equals / ?"}
    CPath -- "yes" --> C405["Raw 405, Allow: GET,<br/>Connection close, no tunnel"]
    CPath -- "no" --> C404["Raw 404, Connection close,<br/>no tunnel"]
    ConnectQ -- "no" --> PathQ{"Gate 2: path equals / ?"}
    PathQ -- "no" --> R404["404 Not found."]
    PathQ -- "yes" --> MethodQ{"Gate 3: method is GET ?"}
    MethodQ -- "no" --> R405["405 Method not allowed., Allow: GET"]
    MethodQ -- "yes" --> Policy["greet: first name value only,<br/>trim, 50 code point cap"]
    Policy --> Allow["200 Hello, ... or 400 Name too long"]
    R404 -.-> End["Response written, connection kept<br/>or half-closed; process keeps serving"]
    R405 -.-> End
    Allow -.-> End
    Native -.-> End
    C405 -.-> End
    C404 -.-> End
```

**Resource authorization in practice.** The one input whose value a caller controls is the greeted name, and the only authorization applied to it is a length bound: a trimmed name over 50 Unicode code points is refused with `400` before any greeting is built (`src/server.js:119-121`). The name is otherwise echoed verbatim with no escaping, no normalisation and no allow-list of characters (`src/server.js:97-98`, `src/server.js:123`). That is safe only because of the response contract, not because of input filtering: the body is declared `text/plain; charset=utf-8` with `nosniff` (`src/server.js:127-135`), so a browser cannot promote it to HTML. Test T10 pins the behaviour by requesting `?name=%3Cb%3EAda%3C%2Fb%3E` and expecting the literal body `Hello, <b>Ada</b>!` (`test/server.test.js:1130-1136`). Any change that let a response be interpreted as HTML would turn this reflection into script injection; the absence of a content-sniffing header, or the addition of any HTML-producing route, would break the control.

**Refusal semantics as an authorization property.** Denials are answered uniformly and without internal detail. `404` and `405` bodies come from the frozen `MESSAGES` table (`src/server.js:46-52`), so no stack, path or method echo reaches the client. Every refusal still carries the same three headers and an exact `Content-Length`, and a failure after the status line has been committed destroys the connection rather than emitting an inconsistent reply (`src/server.js:285-298`, `test/server.test.js:1693-1755`).

**Audit logging.** There is no access log and no audit trail, and there cannot be an attributable one: no identity exists to record (6.4.2), and the design deliberately excludes request data from diagnostics.

| Log event | Emitted when | Content | Deliberately excluded |
| --- | --- | --- | --- |
| `Listening on http://localhost:<port>` | Once per successful start, on stdout | The bound port | Everything else — no build, host or configuration detail |
| `Unexpected error while handling a request (stage: <stage>): <label>` | A request or `CONNECT` fault, before recovery | One of four literal stages (`routing`, `greeting`, `responding`, `connect`) and an error label | URL, query, name, headers, body, peer address, message and stack |
| `Could not send the 500 response: <label>` | The recovery write itself failed | Error label only | Same as above |
| `Server error: <label>` | A server `error` event after listening began | Error label only | Same as above |
| `Port <port> is already in use. …` / `Invalid PORT …` / `Could not start the server on port <port>: <message>` | Start-up failure, before any request exists | The port, and the operating-system message for a non-`EADDRINUSE` bind failure | Any request data, because none can exist yet (`src/server.js:335`) |

The `<label>` is reduced by `describeError` to one of eight built-in class labels plus an error code only when it strictly equals one of fourteen allow-listed literals — never `err.message`, `err.name`, `err.stack` or a caller-set subclass name — with the fixed fallbacks `non-Error value thrown` and `error details unavailable` (`src/server.js:59-86`, `src/server.js:152-176`). Test T13 proves the property adversarially: it injects a greeting function whose thrown error embeds the requested name in its message, code, `name`, stack frame and subclass name, then asserts the two log lines are exactly `Unexpected error while handling a request (stage: greeting): Error` and that the joined log output matches neither `/zelda7f3k/i` nor `/\?name=/` (`test/server.test.js:1159-1375`). The project guide records the trade-off as risk 7 — a real fault needs a local reproduction to diagnose (`blitzy/documentation/Project Guide.md:198`).


### 6.4.4 Data Protection

**Encryption standards.** No cryptographic algorithm is implemented or configured anywhere in the repository: `node:crypto` is not imported, no cipher, hash, MAC, KDF or random-number call appears in any tracked file, and no protocol version, cipher suite or key length is set. Encryption at rest is not merely absent but unnecessary, because the service persists nothing — it opens no file for writing, holds no cache, keeps no session and stores no request data (`src/server.js:28-29`). Encryption in transit is absent: the server is created with plain `http.createServer` (`src/server.js:301`) and starts with `server.listen(port)` without any TLS option (`src/server.js:354`).

**Key management.** Not applicable. There is no key, certificate, trust store, salt, credential or secret to generate, distribute, rotate or revoke, and no secret-reading code path — `process.env.PORT` is the only environment variable read (`src/server.js:323`). Nothing in the deployment requires a registry token either: `npm ci --offline` must succeed with the lockfile byte-identical, which the project guide lists as a release gate (`blitzy/documentation/Project Guide.md` §9). The standard practice actually followed is therefore *secret elimination*: the safest key is one the artifact never holds, and this artifact holds none.

**Secure communication.** The service speaks cleartext HTTP/1.1 on every interface. The following are the transport facts a reader must plan around.

| Property | Delivered behaviour | Evidence |
| --- | --- | --- |
| Protocol and TLS | Plain HTTP/1.1 only, no TLS, no HTTP/2, no certificate or key handling; `https` appears nowhere in the source | `src/server.js:301`, `src/server.js:354` |
| Security headers | `X-Content-Type-Options: nosniff` only. No `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `Referrer-Policy` or CORS header is set | `src/server.js:127-135`, `README.md:268-270` |
| Reachability | Binds the unspecified address, so every interface on the host; Windows may prompt for a firewall exception on first start | `src/server.js:354`, `README.md:359-362` |
| Framing integrity | Exact byte `Content-Length` on every generated response; a failure after the head is committed destroys the connection instead of leaving an inconsistent reply | `src/server.js:127-141`, `src/server.js:285-298` |
| Parser bounds | Node rejects a request head over 16 KiB with a native `431` before application code runs | `README.md:273-275` |
| Body handling | Request bodies are drained and discarded chunk by chunk, never buffered, parsed or stored; bounded only by Node's 300 s `requestTimeout` | `src/server.js:256-258`, `blitzy/documentation/Project Guide.md:197` |
| Rejected `CONNECT` lifetime | At most 5 seconds from hand-off, enforced by a fixed timer chosen over an idle timeout so a client trickling input cannot hold the socket | `src/server.js:196-208`, `blitzy/documentation/Project Guide.md:196` |

The consequence is a deployment requirement rather than a code defect: any use beyond a trusted network needs a fronting proxy that terminates TLS and enforces body-size, rate and identity limits. The README and the project guide both state it, and the risk register accepts the cleartext-plus-all-interfaces posture explicitly (`blitzy/documentation/Project Guide.md:194`, `:197`).

**Data masking rules.** The service holds five fixed response bodies in a frozen table (`src/server.js:46-52`) and exactly one variable datum: the caller-supplied `name`. Masking is applied by controlling where each datum class may surface, never by transforming the value.

| Data class | Where it may surface | Control applied | Evidence |
| --- | --- | --- | --- |
| Greeted name | Response body only, echoed verbatim with no escaping or normalisation | Inert by construction: declared `text/plain; charset=utf-8` with `nosniff`, so no client renders it as markup; bounded at 50 code points first | `src/server.js:119-135`, `test/server.test.js:1130-1157` |
| Query string and URL | Nowhere — split at the first `?`, and the path segment is compared to the literal `/` | Never logged, never stored, never echoed back in an error body | `src/server.js:144-150`, `src/server.js:260` |
| Request headers, cookies, body, peer address | Nowhere | No header, cookie or socket-address property is read; the body is resumed and discarded | `src/server.js:258-281` |
| Error detail from any thrown value | Fault lines on stderr | Reduced to a built-in class label plus an allow-listed code; message, `name` and stack are structurally unreachable | `src/server.js:152-176`, `test/server.test.js:1159-1375` |
| Configuration (`PORT`) | One stderr line on failure, and the readiness line | Validated to `0`–`65535` before use; the bound port is the only value printed | `src/server.js:307-319`, `src/server.js:355` |

Recovery is also designed around masking: a pre-listening bind failure is the one place an operating-system message is printed (`err.message`, `src/server.js:341`), justified in the source by the fact that no request exists yet, whereas every post-listening fault goes through the label-only path (`src/server.js:348`).

**Compliance controls.** Because the only personal datum the service touches is transient — echoed in the response and never persisted, logged or cached — it performs no personal-data retention and needs no erasure, export or retention-limit mechanism. Section 6.4.7 records the resulting control posture and the gaps that remain, and section 5.4.6 records the recovery story that follows from holding no state.


### 6.4.5 Security Zones and Trust Boundaries

The service defines no zones of its own; its zone structure is inherited from the host and from where the operator places it. The diagram below maps the five zones a request crosses, marks the only boundary the repository itself enforces (the process edge), and marks the boundary it cannot enforce (the host edge), which a deployment must supply.

```mermaid
flowchart LR
    subgraph UnattendedZone["Zone A: untrusted network"]
        Peer["Any TCP peer<br/>holds no credential"]
        TunnelTarget["CONNECT request to<br/>example.com:443"]
    end
    subgraph BoundaryZone["Zone B: host network boundary"]
        Firewall["Host firewall or TLS<br/>fronting proxy"]
        Bind["listen(port), no host argument:<br/>all interfaces, plaintext"]
    end
    subgraph ProcessZone["Zone C: service process"]
        Parser["Node HTTP parser<br/>16 KiB head cap"]
        ConnectGate["rejectConnect<br/>no tunnel, 5 s lifetime"]
        Router["handleRequest<br/>path gate then method gate"]
        Policy["greet<br/>50 code point cap"]
        Emit["textHeaders and send<br/>nosniff, exact Content-Length"]
        Logger["logSafely<br/>class label and stage only"]
    end
    subgraph HostZone["Zone D: host runtime"]
        Runtime["node:http, no TLS, no crypto<br/>300 s requestTimeout"]
        StdoutStream["stdout: readiness line"]
        StderrStream["stderr: fault lines"]
    end
    subgraph StorageZone["Zone E: persistence"]
        NoStore["No datastore, no file write,<br/>no cache, no session store"]
    end
    Peer --> Bind
    TunnelTarget --> Bind
    Firewall -.->|"required, not provided"| Bind
    Bind --> Parser
    Parser --> ConnectGate
    Parser --> Router
    Router --> Policy
    Policy --> Emit
    Emit --> Peer
    Router --> Logger
    ConnectGate --> Logger
    Logger --> StderrStream
    Runtime --- Parser
    Emit -.->|"nothing retained"| NoStore
    Router -.->|"no identity to report"| StdoutStream
```

| Zone | Contents and trust level | Control that separates it | Evidence |
| --- | --- | --- | --- |
| A — untrusted network | Every TCP peer. Treated as hostile: no credential is presented or accepted, so the service grants no trust to any caller | Process edge only: parser bounds, path and method gates, `CONNECT` refusal | `src/server.js:196-303` |
| B — host network boundary | Binding and any firewall or TLS proxy. Not implemented in the repository | None in code. The listener has no host argument and no TLS option, so the host firewall or a fronting proxy is the sole boundary | `src/server.js:354`, `README.md:359-362` |
| C — service process | The one event loop, the frozen constant tables and the two listeners. Fully trusted; it holds no secret to protect | Input bounds, the greeting policy and the response-header contract | `src/server.js:34-304` |
| D — host runtime | `node:http`, the process streams and the two log channels. Trusted for framing and parsing, not for encryption — nothing encrypted exists | Label-only diagnostics; no request data crosses into the streams | `src/server.js:152-183` |
| E — persistence | Empty. No database, file, cache or session store is opened, so no data-store boundary exists to defend | Absence of state: nothing to encrypt, back up, erase or breach | `src/server.js:28-29`, `blitzy/documentation/Project Guide.md:260` |

**Boundary crossings and what controls each one**

| Crossing | What crosses | Control applied at the crossing | Residual exposure |
| --- | --- | --- | --- |
| A → B | An unauthenticated cleartext connection from any reachable peer | Host firewall or proxy placement (external); the application contributes nothing | Reachable from the local network unless the host denies it — accepted by design |
| B → C | The request head and a body that is drained and discarded | Node's 16 KiB head cap; `req.resume()` without buffering (`src/server.js:258`) | Body size bounded only by the 300 s `requestTimeout`; multi-gigabyte uploads raise resident memory to about 136 MiB |
| C → A | Five fixed plain-text bodies, optionally echoing a 50-code-point name | `nosniff` with `text/plain; charset=utf-8`; exact `Content-Length`; connection destroyed rather than left inconsistent | The echo is unescaped, so the control depends entirely on the response being treated as text |
| C → D | A readiness line, and fault lines bearing a class label and allow-listed code | Literal-only diagnostics that cannot carry request data (`src/server.js:152-176`) | Operators cannot attribute a fault to a request or a client |
| C → E | Nothing | No write path exists | None; also means no backup, erasure or retention duty |

**The tunnel boundary is the one the service deliberately closes.** An HTTP proxy would treat `CONNECT` as a request to open a bidirectional path to an arbitrary host, turning the process into an SSRF pivot or an open proxy. `rejectConnect` refuses it outright: it answers raw `405` on `/` and raw `404` for every other target, opens no socket to the requested authority, adds `Connection: close`, and bounds the socket's life at five seconds regardless of what the client sends (`src/server.js:196-232`). Test T17 asserts both branches, including that `CONNECT example.com:443` produces `404 Not Found` with `Content-Length: 10` and no `Allow` header, and that a client which keeps trickling bytes after its reply is still closed by the lifetime timer rather than held open (`test/server.test.js:1426-1500`). The timer's comment records why an idle `socket.setTimeout` was rejected: an idle timer restarts on every byte, so a trickling client could hold the socket indefinitely (`src/server.js:200-206`). That cap has no automated regression test — the project guide records it as open risk 5 (`blitzy/documentation/Project Guide.md:196`).


### 6.4.6 Security Control Matrix

The matrix records every control the service actually implements, the threat each one addresses, where it lives in the code, and the test or documented gate that holds it in place. Everything a maintainer might expect to find and not find appears in the second matrix with the decision that accepted it.

**Implemented controls**

| Control | Threat addressed | Implementation | Verification |
| --- | --- | --- | --- |
| Content-type pinning with `nosniff` | Markup injection through the reflected name; MIME confusion on any response | `textHeaders` sets `text/plain; charset=utf-8` and `X-Content-Type-Options: nosniff` on every generated response, including raw `CONNECT` replies (`src/server.js:127-135`, `:186-193`) | `assertText` and `assertRawText` assert the header on every response; T10 pins the literal `<b>Ada</b>` echo (`test/server.test.js:245`, `:266`, `:366`, `:1130-1136`) |
| Input length bound | Resource exhaustion and oversized echo via the query string | Trim, then refuse more than 50 Unicode code points with `400` before any body is built (`src/server.js:109-124`) | T5, T6 and T7 cover exactly 50, 51, and code-point versus UTF-16 counting (`test/server.test.js:967-1051`) |
| No escaping, no normalisation, no template | Escape-sequence confusion; divergence between counted and rendered characters | The name is concatenated into a fixed body shape; safety is delegated to the content type rather than to filtering (`src/server.js:97-98`, `:123`) | T10, T11, T12 (`test/server.test.js:1130-1157`) |
| Method and path gating | Undisclosed functionality; accidental route exposure; unauthenticated state change | Only `GET /` reaches the greeting policy; every other path is `404` and every other method `405` with `Allow: GET` (`src/server.js:263-275`) | T8 and T9, including `PROPFIND` and `HEAD` (`test/server.test.js:1053-1128`) |
| `CONNECT` refusal | Open-proxy abuse, SSRF pivot, unbounded tunnel sockets | `rejectConnect` answers raw `405`/`404`, opens no upstream socket, half-closes the connection (`src/server.js:196-232`) | T17 (`test/server.test.js:1426-1500`); the five-second cap is verified manually only |
| Fixed socket lifetime on rejected tunnels | Slow-drip or half-open socket exhaustion | An unref'd five-second timer armed at hand-off, cleared on `close`, chosen over an idle timeout (`src/server.js:200-208`) | Manual `nc` probe recorded in the project guide; no automated timer test |
| Body drain without buffering | Memory exhaustion and connection stalls on unread request bodies | `req.resume()` discards the body chunk by chunk; nothing is buffered, parsed or stored (`src/server.js:256-258`) | T9 posts a body and expects a prompt `405` and a reusable connection (`test/server.test.js:1076-1128`) |
| Diagnostic data minimisation | Secret or personal-data leakage through logs; log forging from request-derived strings | `describeError` emits only a built-in class label plus a strictly allow-listed code; `logSafely` cannot throw (`src/server.js:59-86`, `:152-183`) | T13 exercises seven leak variants plus a non-`Error` throw; T19 and T20 cover failing consoles (`test/server.test.js:1159-1375`, `:1693-1813`) |
| Fail-closed recovery framing | Response splitting or a second status line on a committed connection | A `500` is attempted only while nothing is committed; otherwise the connection is destroyed, on both the managed and the raw path (`src/server.js:285-298`, `:220-231`) | T19 asserts `ECONNRESET`, an empty body after a committed head, and continued service (`test/server.test.js:1693-1755`) |
| Target parsing without a URL parser | Parser-differential path confusion, such as `//about` resolving to `/` | `splitTarget` splits at the first `?` and compares the remainder to the literal `/`; `new URL` is deliberately avoided (`src/server.js:143-150`) | T8 asserts `404` for other paths; the source comment records the rationale |
| Configuration validation | Misbinding on a hostile value; text treated as a pipe path | `parsePort` accepts `^[0-9]+$` up to 65535 only and refuses otherwise with exit code 1 (`src/server.js:307-329`) | T14, T15, T16 cover the valid, busy and invalid cases (`test/server.test.js:1378-1424`) |
| Secret elimination | Credential leakage in the artifact or environment | The only environment read is `PORT`; no key, token or password exists (`src/server.js:323`) | Repository-wide search; the project guide records that no credential is involved |
| Zero third-party dependencies | Supply-chain compromise; transitive vulnerability exposure | Empty `dependencies` and `devDependencies`, a lockfile resolving nothing, and an offline install gate that must leave the lockfile byte-identical (`package.json:10-11`, `package-lock.json:6-15`) | `npm ci --offline` plus `git diff --exit-code package-lock.json` in the documented release sequence (`blitzy/documentation/Project Guide.md` §9) |
| Statelessness | Session hijacking, stored-data breach, replay of retained state | Module scope holds only constants and frozen tables; no request data is stored, written or logged (`src/server.js:28-29`, `:46-86`) | T2 and T13 show successive requests are independent; the README states the guarantee (`README.md:322-325`) |

**Accepted gaps and residual risk**

| Gap | Exposure | Accepted basis and required mitigation | Recorded decision |
| --- | --- | --- | --- |
| No authentication or authorization | Anyone who can reach the port is served | Accepted because responses are fixed plain text with `nosniff`, `CONNECT` never tunnels and nothing is stored; a fronting proxy must authenticate callers | Risk 3, accepted by design (`Project Guide.md:194`) |
| No transport encryption | Traffic, including the greeted name, is readable on the wire | Deploy behind a TLS-terminating proxy or restrict to a trusted network; TLS is never terminated in-process | `Project Guide.md:194`, section 3.6.5 |
| Listener binds every interface | The service is reachable from the local network | Host firewall denial, or network isolation; the deployment choice is documented in the README | `Project Guide.md:194`, `README.md:359-362` |
| No rate limiting or quota | Throughput is bounded only by the process and the network | A proxy must enforce request and body limits if the service is exposed; the recorded load test shows no in-process limit | Section 5.4.5, `Project Guide.md:197` |
| Request bodies drained without a size cap | Multi-gigabyte uploads raise resident memory to about 136 MiB, bounded only by the 300 s `requestTimeout` | Accept; front with a proxy that caps body size before the service is exposed | Risk 6, accepted (`Project Guide.md:197`) |
| Error logs carry no request identity | A real fault cannot be attributed or reconstructed from logs | Accept; diagnose by local reproduction through the `createServer({ greet })` seam | Risk 7, accepted (`Project Guide.md:198`) |
| `CONNECT` lifetime cap untested | A future change could reintroduce unbounded sockets unnoticed | Keep the manual probe in the release checklist, or add an opt-in timing test | Risk 5, open (`Project Guide.md:196`) |
| Node.js 20 is end-of-life | No fixes for later advisories on the declared minimum runtime | Run on a maintained LTS (22 or 24); the suite already passes on 22 | Risk 1, accepted under the recorded decision (`Project Guide.md:192`) |
| No static analysis or dependency scanning in the tree | A defect or advisory would be found only by review or test | The documented gate is `node --check` per file plus the 20-test suite; with no dependencies there is no SCA surface to scan | Section 3.6.1, section 3.6.4 |


### 6.4.7 Compliance Requirements

The repository mandates no regulatory or industry certification, and its documentation evidences none: there is no SOC 2, ISO/IEC 27001, PCI DSS, HIPAA or GDPR control mapping, no privacy policy, no data-processing record and no audit artefact anywhere in the ten tracked files. It is a demonstration service, marked `"private": true` with no `license` field in `package.json`, so it publishes nothing and carries no third-party licence obligation — a direct consequence of resolving zero dependencies.

What follows is therefore the compliance posture the code does establish, stated as properties a reviewer can verify rather than as certifications.

| Requirement area | Status | Basis in this repository | Gap to close before regulated use |
| --- | --- | --- | --- |
| Data minimisation | Satisfied in code | The only caller-supplied datum is the greeted name, echoed once and never stored, logged, cached or persisted (`src/server.js:28-29`, `:109-124`) | None; the property is structural, not configured |
| Retention and erasure | Not applicable | No store, no file write and no session exists, so there is nothing to retain or erase (`blitzy/documentation/Project Guide.md:260`) | None, unless a datastore is introduced, which would void the property |
| Access control | Not satisfied in application | No identity, role or permission check; the only gates are path and method (`src/server.js:263-275`) | A fronting proxy must authenticate and authorize callers |
| Encryption in transit | Not satisfied in application | Plain HTTP/1.1, no TLS, no HSTS (`src/server.js:301`, `:354`) | Terminate TLS at a proxy or enforce a loopback-only, trusted-network deployment |
| Auditability | Partially satisfied | Fault lines exist but carry no request identity, target or address; no access log exists (`src/server.js:152-183`) | Add an upstream access log at the proxy, which is the only layer that can see identity |
| Data-subject transparency | Not satisfied | No privacy notice, cookie banner or consent path exists in the tree | Supply at the deployment layer; the service sets no cookie and stores no profile, so the burden is small |
| Vulnerability management | Partially satisfied | Zero dependencies removes the SCA surface; the declared minimum runtime, Node.js 20, reached end of life on 2026-04-30 (`Project Guide.md:192`) | Standardise on a maintained LTS (22 or 24) and track advisories for it |
| Change control | Satisfied by documented gate | `npm ci --offline`, lockfile byte-identity, `node --check` per file, then the 20-test suite (`blitzy/documentation/Project Guide.md` §9) | Add signed releases and provenance if the artifact is distributed |

**Standards considered and their applicability**

| Standard or framework | Applicability here | Reason |
| --- | --- | --- |
| OWASP Top 10 (web application risks) | Largely inapplicable by construction | No authentication, session, deserialization, template, ORM, file upload or outbound request exists; the residual relevance is exactly reflected-content handling, which `nosniff` plus a plain-text content type addresses, and it is pinned by T10 |
| OWASP ASVS | Not claimed | No control-by-control assessment exists in the repository, and no level is asserted |
| OWASP API Security Top 10 | Partially relevant | Object-level authorization and rate limiting are absent by design; the single operation exposes no object and returns a fixed body |
| CIS Benchmarks for the host | Out of repository scope | The service ships no host, container or OS configuration |
| GDPR / UK GDPR | Reaches the deployment, not the code | The single personal datum (a name in the query string) is processed transiently and never retained, logged or shared; controller duties attach to whoever deploys it |

**Traceability.** Requirement-level compliance is tracked rather than asserted: the project guide records 26 of 27 planned requirements complete with one partial — cross-platform parity at roughly 60% — in a twelve-row compliance matrix that names the evidence for each row, with cross-platform parity the only `PARTIAL` and success criteria 1–7 at 90% (`blitzy/documentation/Project Guide.md` §2, §5). The same document lists seven deliberate divergences from the plan, each with its rationale and impact. Cross-platform behaviour is the one open compliance claim: behaviour on Windows and Linux is unproven because only a macOS arm64 host was available for verification (`blitzy/documentation/Project Guide.md:186`, `:193`).

**Reporting a security issue.** No security contact, disclosure policy or vulnerability-reporting channel exists in the repository — there is no `SECURITY.md`, no contact address and no advisory process. Any deployment that needs one must publish it, because the artifact supplies none.


### 6.4.8 References

- `src/server.js` — the entire service; every security-relevant control in this section is here: the `nosniff` and exact-`Content-Length` header set (`:127-135`), the 50-code-point name bound and unescaped echo (`:109-124`), the path and method gates (`:263-275`), `CONNECT` refusal with the five-second socket lifetime (`:196-232`), label-only diagnostics (`:59-86`, `:152-183`), fail-closed recovery framing (`:220-231`, `:285-298`), `PORT` validation (`:307-329`), the host-less `listen` call (`:354`), and the module-scope statelessness statement (`:28-29`)
- `src/` — confirmed the service is one file with no framework, middleware or configuration layer, and no second code path to audit
- `test/server.test.js` — the verification behind every control claimed: `nosniff` assertion in `assertText` (`:245`, `:266`, `:366`), T5–T7 length bound (`:967-1051`), T8–T9 path and method gating (`:1053-1128`), T10–T12 reflected-name handling (`:1130-1157`), T13 log privacy across thirteen adversarially built variants — a name-bearing `Error`, each of the seven inheritable built-in class labels, an allow-listed code, a prefixed code, a boxed-string code, a thrown string and a thrown plain object — over one keep-alive connection (`:1159-1376`), T14–T16 configuration validation (`:1378-1424`), T17 `CONNECT` refusal and lifetime (`:1426-1500`), T18 parser-boundary rejection (`:1671-1691`), T19–T20 fail-closed recovery and unreadable-error handling (`:1693-1813`)
- `test/` — confirmed the suite is the only verification asset and that `test/main.py` and `test/README.md` contain no tests and no security-relevant code
- `README.md` — the published response contract and header guarantee (`:268-275`), the full request-to-status table including `CONNECT` and native parser rejections (`:277-289`), name handling and path/method rules (`:296-325`), the statelessness statement (`:322-325`), and confirmation that the listener binds all network interfaces (`:359-362`)
- `package.json` — zero `dependencies` and `devDependencies`, `engines.node >=20`, `"private": true`, no `license` field, and the two scripts that form the release gate (`:1-12`)
- `package-lock.json` — `lockfileVersion` 3 with the root package as its only entry, proving no third-party component exists to patch, licence-check or scan
- `blitzy/documentation/Project Guide.md` — the recorded security decisions and residual risks: no credentials or external services (`:52`), no authentication and no integrations (`:139`), the accepted risk that the unauthenticated service binds every interface (`:194`), the unbounded body drain and its memory plateau (`:197`), literal-only diagnostics as an accepted trade-off (`:198`), the untested `CONNECT` lifetime cap (`:196`), the Node.js 20 end-of-life risk (`:192`), the twelve-row compliance matrix and the single cross-platform `PARTIAL` (`§5`), and the unverified Windows and Linux behaviour (`:186`, `:193`)
- `blitzy/documentation/` — confirmed the documentation branch holds only the project guide, so no separate security policy, threat model or disclosure document exists


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Determination and Signal Inventory

**Detailed Monitoring Architecture is not applicable for this system.**

The repository contains no metrics endpoint, no instrumentation, no agent, no collector, no dashboard, no alert rule and no tracing hook, and nothing in it could be instrumented into one without adding a component the design deliberately excludes. The service is a single 365-line CommonJS module whose only import is `node:http` (`src/server.js:32`), with empty `dependencies` and `devDependencies` maps and a lockfile that resolves no package, no outbound call, no datastore and no request state (`src/server.js:28-29`). A whole-tree listing returns exactly ten files — `README.md`, `package.json`, `package-lock.json`, `src/server.js`, `test/server.test.js`, `blitzy/documentation/Project Guide.md` and four unrelated placeholders — so no container, orchestration, pipeline, supervisor, log shipper, Prometheus scrape configuration, Grafana dashboard or tracing collector definition exists to describe. Section 5.4.1 records the same absence in the cross-cutting context and section 3.6.7 records the missing tooling category by category; this section is the authoritative monitoring and observability reference.

**The basic monitoring practices followed instead.** Four practices cover the whole operational surface, all of them artifacts the process already emits:

| Practice | Mechanism | What it establishes | Evidence |
| --- | --- | --- | --- |
| Start-up readiness record | One `stdout` line, `Listening on http://localhost:<port>`, printed once per start after a successful bind | `PORT` parsed and the socket bound, with the port actually bound including an OS-assigned one | `src/server.js:354-356`; asserted exactly by `test/server.test.js:721`, `:737-741` |
| Start-up refusal record | One fixed `stderr` message plus exit code 1, with empty `stdout` | Misconfiguration (`Invalid PORT`), port conflict (`Port <port> is already in use`), or another bind failure | `src/server.js:325-345`; `test/server.test.js:1403-1406`, `:1418-1422` |
| Fault record | One literal-only `stderr` line per fault, carrying a stage and an error label | That a request, `CONNECT` socket or post-listen `error` event failed, and where in the pipeline | `src/server.js:221`, `:227`, `:286`, `:292`, `:348` |
| Contract probe | `curl -i http://localhost:<port>/` compared against status, `Content-Length: 13` and body `Hello, world!` | Liveness **and** correctness, which a TCP check cannot separate | `README.md:165-173`, `README.md:277-289` |

Host-level observation completes the picture, because the process publishes nothing about its own resource use: CPU and resident memory come from the operating system's process accounting, and `lsof -i :<port>` is the documented tool for a port that looks free but is not, since a port held on only one address family may not raise `EADDRINUSE` on macOS (`blitzy/documentation/Project Guide.md:195`, `:343`, `:367`).

**Table 6.5-1 — How the requested monitoring areas apply to this system**

| Requested area | Applicability | What stands in for it | Addressed in |
| --- | --- | --- | --- |
| Metrics collection | Absent — no counter, gauge, timer or scrape surface | `stderr` fault-line counts, host process accounting | 6.5.2.1, 6.5.3.2 |
| Log aggregation | Minimal — two local streams, no shipper | Shell redirection to a single file | 6.5.2.2 |
| Distributed tracing | Not applicable — one process, one synchronous pass, no outbound call | The whole request path is one readable region of code | 6.5.2.3 |
| Alert management | Absent — no rule, channel, dedup or silencing | Operator-run external probe plus manual triage | 6.5.2.4, 6.5.4.1 |
| Dashboard design | Absent — no metrics source to chart | A proposed single-view panel set in 6.5.2.5 | 6.5.2.5 |
| Health checks | Indirect — the contract endpoint is the only probe target | `GET /` with status, length and body assertions | 6.5.3.1 |
| Performance metrics | Derivable externally only | Probe latency, host process accounting, load-generator results | 6.5.3.2 |
| Business metrics | Not collectable — no access log exists | Synthetic probe traffic only | 6.5.3.3 |
| SLA monitoring | No SLA, SLO or error budget is defined | Measured behaviour plus the documented release gates | 6.5.3.4 |
| Capacity tracking | Structural, not measured | One process equals one event loop; RSS plateau and descriptor budget | 6.5.3.5 |
| Incident response | Absent as a process; the material for runbooks exists | `README.md` and the project guide troubleshooting tables | 6.5.4 |

**Table 6.5-2 — Machine-parseable signals and their parse rules**

| Signal | Exact emitted form | Parse rule for a collector | Emitted at |
| --- | --- | --- | --- |
| Readiness | `Listening on http://localhost:<port>` on its own newline-terminated line | `/^Listening on http:\/\/localhost:(\d+)\n$/` over the whole of `stdout` | `src/server.js:355` |
| Request or socket fault | `Unexpected error while handling a request (stage: <stage>): <label>` | Match the literal prefix, then group `stage` as one of `routing`, `greeting`, `responding`, `connect` and take the remainder as the label; count per label | `src/server.js:221`, `:286` |
| Recovery-write failure | `Could not send the 500 response: <label>` | Literal prefix; the label follows | `src/server.js:227`, `:292` |
| Post-listen server error | `Server error: <label>` | Literal prefix; a `server` `'error'` event after listening began | `src/server.js:348` |
| Start-up refusal | One of three fixed messages on `stderr`, `stdout` empty, exit status 1 | Match the message prefix; treat absence of the readiness line as the discriminator | `src/server.js:326`, `:337-342` |
| Process exit status | `1` after a start-up refusal, otherwise the termination status | `echo $?` / `%ERRORLEVEL%` / `$LASTEXITCODE` straight after the run | `src/server.js:327`, `:343`; `README.md:131-149` |

`<label>` is not free text: `describeError` reduces any thrown value to one of eight built-in class labels, optionally followed by one bracketed code that strictly equals one of fourteen allow-listed literals, with the fixed fallbacks `non-Error value thrown` and `error details unavailable` (`src/server.js:59-86`, `:152-176`). The stage is one of four literals. Both properties are what make the lines countable at all, and both are asserted adversarially by T13 and T20 (`test/server.test.js:1159-1375`, `:1757-1813`).

The only exit code the service ever sets is `1`, and it sets it through `process.exitCode` rather than `process.exit` so pending `stderr` is not truncated (`src/server.js:321-327`, `:343`). Section 5.4.1 summarises this as "1 for start-up failure, 0 after a normal stop"; the code itself chooses no success code, and because no `SIGTERM` or `SIGINT` handler exists (3.6.5), a stop is a signal-driven termination observed through the shell's status rather than through a code the service selects.

**Figure 6.5-1 — Monitoring architecture: the whole instrumented surface, and what is absent**

```mermaid
flowchart LR
    subgraph Proc["hello-service process: the entire observable surface"]
        Req["Listening socket<br/>listen(port), unspecified address"]
        Handler["handleRequest<br/>one route, one synchronous pass"]
        Diag["describeError and logSafely<br/>class label, allow-listed code, stage"]
        Out["stdout: readiness line<br/>exactly one, at bind"]
        Err["stderr: fault lines<br/>one per fault, none per success"]
        Code["exit status<br/>1 set by the service on refusal"]
    end
    subgraph OperatorSide["Operator side: observation is external by necessity"]
        Probe["Contract probe<br/>curl -i GET / with body check"]
        Redirect["Shell redirect<br/>stdout and stderr to server.log"]
        HostAcct["Host accounting<br/>process CPU and RSS, lsof -i :port"]
    end
    subgraph Missing["Deliberately absent: no component to draw"]
        NoRoute["No /metrics, /health or /ready route<br/>every non-/ path returns 404"]
        NoAgent["No agent, exporter,<br/>collector or log shipper"]
        NoBackend["No metrics store, dashboard,<br/>alert rule or tracing backend"]
    end
    Req --> Handler
    Handler --> Out
    Handler --> Diag
    Diag --> Err
    Out --> Redirect
    Err --> Redirect
    Handler -->|"answers probe traffic"| Probe
    Handler --> Code
    Probe --> HostAcct
    NoRoute -.->|"404 Not found."| Handler
    NoAgent -.-> Err
    NoBackend -.-> Probe
```

*What it establishes:* the process has exactly one machine-readable publication (the readiness line), one counted-on-demand stream (fault lines) and one numeric status (the exit status). Everything an observability stack would normally hold — an endpoint to scrape, an agent to aggregate, a backend to store and chart — is outside this repository, so the operator's probe and shell are the monitoring tier. Section 6.1.2.3 records the same gap as the absence of a discovery or health advertisement, and 5.4.2 records the log channels in detail; both are prerequisites for reading the rest of this section.


### 6.5.2 Monitoring Infrastructure

Each requested infrastructure layer is described below as it exists: absent in the repository, with the exact mechanism that replaces it and the consequence for an operator. The five layers share one property — nothing in them is supplied by the code, so every one of them is assembled from the signals in Table 6.5-2.

#### 6.5.2.1 Metrics collection

No metric is collected, exposed or counted anywhere in the service. There is no counter, gauge, histogram or timer; no instrumentation library is imported (`src/server.js:32` is the only import); no success-path statement writes anything, so a served request leaves no trace at all; and `/metrics` is not a route — it is answered like every other non-`/` target with `404 Not found.` (`src/server.js:263-267`). A grep for `statsd`, `prom-client`, `opentelemetry`, `otel`, `traceparent`, `request-id` and `metrics` across `src/`, `test/` and `package.json` returns no instrumentation hit.

| Metric class | Emitted by the service | Closest obtainable substitute | Consequence |
| --- | --- | --- | --- |
| Request counters by status | None | Count fault lines only; success counts need an upstream access log | Traffic volume is unmeasurable from inside the system |
| Latency or duration | None | Probe round-trip time from an external client | No percentile, no per-request measurement |
| Error rate | Partial: one `stderr` line per fault, never a total | Count lines matching `Unexpected error while handling a request` in a window | Countable only if `stderr` is captured and retained |
| Resource use | None | Host process accounting for CPU, RSS and descriptor count | Must be gathered outside the process |
| Saturation | None | Kernel accept-queue behaviour, descriptor count | Visible only after it starts causing failures |

The single quantitative record the repository itself keeps is the runtime validation in `blitzy/documentation/Project Guide.md` §4: 1.63 million sequential requests with unique names answered with zero errors and descriptors returning to baseline, bodies from 128 MiB to 4 GiB drained with memory levelling near 136 MiB, and `CONNECT` sockets closing about 5.0 s after hand-off. That figure is a one-off measurement, not a metric series, and section 6.1.3.5 already frames it as a soak result rather than a throughput rating.

#### 6.5.2.2 Log aggregation

Two streams exist and nothing ships them. `stdout` receives exactly one line per successful start (`src/server.js:355`). `stderr` receives the fault families listed in Table 6.5-2 through a single sink, `logSafely`, which wraps `console.error` in `try/catch` so a console that throws cannot block the recovery response that follows (`src/server.js:179-183`, proven by T20 at `test/server.test.js:1784-1794`); `start()` writes the two start-up refusal families directly with `console.error` (`src/server.js:326`, `:337-342`). There is no log level, no timestamp, no request identifier, no host field and no structured encoding, so a line cannot be ordered against another host's or filtered by severity — properties section 5.4.2 already records, alongside the reason: any such field would carry request information the design forbids.

The only documented persistence is the guide's background recipe, `npm start > server.log 2>&1 &` (`blitzy/documentation/Project Guide.md:318`), which merges both streams into one file in the repository directory. That recipe loses the `stdout`/`stderr` distinction that separates "started fine" from "failed", and nothing in the tree rotates, compresses, truncates or forwards the file.

| Stream | Content and cardinality | Aggregation consequence | Evidence |
| --- | --- | --- | --- |
| `stdout` | One readiness line per start; never any other output | A restart appends one line, so restarts are countable by line count | `src/server.js:355`, `test/server.test.js:714` |
| `stderr` | One line per fault, line length bounded by fixed labels and allow-listed codes | Volume is proportional to faults, never to traffic, so log rate is not a traffic signal | `src/server.js:152-183`, `:221`, `:286` |
| `stderr` | Three fixed start-up refusal messages, one line each, before any request exists | Distinguishable from fault lines by prefix, and always paired with exit status 1 | `src/server.js:325-345` |

Aggregation is therefore a hand-operated activity: capture the redirection, keep the file, and count lines. Because fault lines carry no request identity and no request data (`test/server.test.js:1204-1209`), an aggregated log answers "how many faults and of which class" and never "which requests failed" — the trade-off recorded as risk 7 for diagnosis (`blitzy/documentation/Project Guide.md:198`) and in section 6.4.3 for auditability.

#### 6.5.2.3 Distributed tracing

Tracing is not applicable, and not merely unimplemented: there is no distribution to trace. One process answers each request in a single synchronous pass from the parser callback to `res.end` (`src/server.js:252-299`), makes no outbound call, publishes to no queue and awaits nothing, so a request's entire causal path is one readable code region and there is no second hop whose latency a span could attribute. The service emits no trace identifier, no span, no context header and no access record; there is no W3C `traceparent` handling and no correlation value on any line.

| Tracing element | Present | Reason or substitute |
| --- | --- | --- |
| Trace or span identifier | No | Nothing to correlate across processes; a fault line names only its stage and label |
| Context propagation (inbound or outbound) | No | No downstream service and no header is read anywhere in `src/server.js` |
| Span timing or sampling | No | Work per request is constant and bounded by a 16 KiB head and a 36-byte maximum body |
| Access or request log | No | Successes emit nothing; adding one would carry request data the design excludes |
| Failure attribution | Partial | The stage literal (`routing`, `greeting`, `responding`, `connect`) localises the failing step within one handler |

If a second component is ever introduced — a proxy that authenticates, or a check that calls out — tracing becomes meaningful at once, and it will have to be supplied entirely by that new component, because this process offers no hook to join a trace.

#### 6.5.2.4 Alert management

No alert manager, rule file, notification channel, deduplication, inhibition or silencing mechanism exists in the repository, and no monitoring platform is referenced anywhere in the ten tracked files. Alerting is therefore an operator-supplied layer evaluated against externally observed signals: the readiness line, the exit status, the probe result and the counted fault lines. The matrix below is the smallest set expressible entirely from those signals; every threshold is derived from behaviour the repository documents or measures, and none of it is implemented in the tree.

**Table 6.5-3 — Alert threshold matrix (operator-supplied; the repository defines no rules)**

| Alert | Observable condition | Suggested trigger | Basis for the threshold |
| --- | --- | --- | --- |
| Instance down | Probe connection refused, or no process for the expected `PORT` | Two consecutive failures, 5 s apart | No supervisor or restart policy exists (6.1.4.4), so any exit is a full outage |
| Readiness timeout | No `Listening on …` line on `stdout` after a start attempt | No complete line within 10 s of launch | The only work before the line is `parsePort` and the bind (`src/server.js:322-356`); the suite allots lifecycle tests 10 s (`test/server.test.js:60-63`) |
| Contract drift | Probe status, `Content-Length` or body differs from the documented row | Any single mismatch | Every response is deterministic, so one mismatch is a defect (`README.md:277-289`) |
| Fault-line rate — request path | Count of `Unexpected error while handling a request (stage: routing\|greeting\|responding)` lines | One or more in a 5-minute window | A 500 is never expected in normal operation; the stage localises the fault |
| Fault-line rate — socket path | Count of the same prefix with `stage: connect` | One or more in a 5-minute window | The `CONNECT` path should reject cleanly and never throw (`src/server.js:196-232`) |
| Post-listen server error | A `Server error: <label>` line | One or more, never suppressed | The listener exists so the event cannot end the process; the line is the only notice (`src/server.js:346-349`) |
| Start-up refusal | Exit status 1 with empty `stdout` | Any occurrence, notified immediately | Refusal is deterministic and self-describing, so it needs a human, not a retry (`src/server.js:325-345`) |
| Memory pressure | Host-reported RSS of the process | Sustained above 200 MiB, or rising without levelling | The measured plateau is about 136 MiB under uploads to 4 GiB (`Project Guide` §4, §6 risk 6) |
| `CONNECT` lifetime regression | Manual probe: socket still open after hand-off | Not closed by about 6 s | The cap is 5 s and has no automated test; recorded as open risk 5 (`Project Guide` §6) |

Two properties of this matrix follow from the design rather than from preference. First, thresholds are almost all "one occurrence", because the service is deterministic: a single contract mismatch or single 500 cannot be routine noise. Second, none of the alerts can be rate-based on traffic, because no traffic counter exists; only faults are countable (6.5.2.1).

#### 6.5.2.5 Dashboard design

No dashboard exists and none is defined in the repository — there is no dashboard JSON, no panel query, no metrics source for a panel to read, and no visualisation dependency in `package.json:10-11`. A dashboard for this system must be built by the operator in whatever tooling already watches the host, and it can only chart what the process or the host publishes.

**Figure 6.5-2 — Minimum viable dashboard layout (proposed; no dashboard definition exists in the repository)**

```mermaid
flowchart TB
    subgraph RowOne["Row 1: availability, the only questions that need an answer first"]
        Up["Instance state<br/>probe OK or refused, last change"]
        Ready["Readiness age<br/>minutes since the readiness line"]
        Contract["Contract conformance<br/>status, length and body match"]
    end
    subgraph RowTwo["Row 2: fault detail from counted stderr lines"]
        FaultRate["Fault lines per 15 min<br/>split by stage"]
        FaultLabel["Fault lines by class label<br/>eight built-in labels plus allow-listed code"]
        ServerErr["Server error lines<br/>post-listen events"]
    end
    subgraph RowThree["Row 3: host capacity, supplied by process accounting"]
        Rss["Resident memory<br/>against the 136 MiB plateau"]
        Fds["Open descriptors<br/>one per live connection"]
        Conn["Concurrent connections<br/>against host limits"]
    end
    ProbeSrc["External probe<br/>curl -i GET /"] --> Up
    ProbeSrc --> Contract
    StdoutSrc["Captured stdout<br/>readiness lines"] --> Ready
    StderrSrc["Captured stderr<br/>fault lines"] --> FaultRate
    StderrSrc --> FaultLabel
    StdoutSrc --> ServerErr
    HostSrc["Host process accounting"] --> Rss
    HostSrc --> Fds
    HostSrc --> Conn
```

| Panel | Source signal | Refresh guidance | What it cannot show |
| --- | --- | --- | --- |
| Instance state | Probe reachability plus process presence | 30 s or faster; the only alert-worthy panel | Whether requests are being served correctly |
| Contract conformance | Probe compared with `README.md:277-289` | With every probe | Latency distribution or throughput |
| Readiness age | Captured `stdout` line count and timestamps added at capture | Per start | Whether the instance restarted cleanly under a signal |
| Fault lines by stage and label | Captured `stderr` lines, matched on the Table 6.5-2 prefixes | 1–5 min | Which requests failed, or who made them |
| Resident memory, descriptors, connections | Host process accounting | 30–60 s | Per-request allocation, which is never retained |

The layout is deliberately three rows because the service's interrogation order is three questions: is it up and correct, what failed, and is the host running out of something. A fourth row of traffic or business panels is impossible without an upstream access log (6.5.3.3).


### 6.5.3 Observability Patterns

The patterns below are the ones an operator can actually practise against this service: a probe that doubles as a health check, metrics derived entirely from outside the process, and the service-level objectives the repository itself documents. Each is stated with the evidence that fixes its limits.

#### 6.5.3.1 Health checks

There is no health endpoint. `/health`, `/ready`, `/healthz` and `/metrics` are not routes: `splitTarget` yields a path other than exactly `/`, so each is answered `404 Not found.` with `Content-Length: 10` (`src/server.js:144-150`, `:263-267`). The health check is therefore the contract endpoint itself, and it is the *only* check that can distinguish a working instance from a merely reachable one — a distinction section 6.1.2.4 already draws for a load balancer.

| Check | Operation | Pass criterion | Blind spot |
| --- | --- | --- | --- |
| Socket reachability | TCP connect to the port | Connection accepted | A process that accepts and then fails every request looks healthy |
| Readiness | Read the captured `stdout` for the readiness line | The line names the expected port, matching `/^Listening on http:\/\/localhost:(\d+)\n$/` | Says nothing about behaviour after start |
| Correctness | `GET /` and compare status, `Content-Length: 13` and body `Hello, world!` | All three match, with `text/plain; charset=utf-8` and `X-Content-Type-Options: nosniff` | Does not exercise input validation or the error boundary |
| Named greeting | `GET /?name=Ada` | `200`, `Content-Length: 11`, `Hello, Ada!` | Adds query decoding to the check, still no failure path |
| Routing rejection | `GET /about` | `404` with `Content-Length: 10` and body `Not found.` | A probe asserting only "any 2xx" cannot use this row |
| Method rejection | `HEAD /` or `POST /` | `405` with `Allow: GET` and declared `Content-Length: 19`, no body for `HEAD` | Misreads as a failure if the probe expects success codes only |

Three operational rules follow from the response contract and belong in any probe configuration. First, the probe must assert the body and the declared length, not just the status, because a `404` is a valid answer to a wrong path and a `200` alone proves little (`README.md:277-289`). Second, a probe pointed at any path other than `/` reports permanent failure — it will receive `404`, which is the designed answer, so a "health URL" cannot be invented. Third, a `HEAD`-only probe will read `405` as unhealthy, because `HEAD /` is deliberately a method rejection with `Content-Length: 19` and no body (`README.md:314-317`).

No periodic in-process check, watchdog, heartbeat or self-report exists, and nothing restarts a failed probe target (6.1.4.4). The probe interval, its timeout and its failure threshold are operator decisions; 6.5.2.4 supplies the thresholds that are consistent with the design.

#### 6.5.3.2 Performance metrics

Every performance metric available for this service is measured from outside it. The service measures nothing on the success path and has no clock, counter or timer in its request flow; the only internal timing construct in the code is the unref'd 5-second `CONNECT` socket lifetime (`src/server.js:203-206`). The definitions below are therefore stated with their derivation, so two operators measure the same thing.

**Table 6.5-4 — Performance metric definitions and derivations**

| Metric | Definition and derivation | Where it is measured | Limit of the measurement |
| --- | --- | --- | --- |
| Probe availability | Fraction of scheduled probes that pass the full contract check over a window | External probe (6.5.3.1) | Reflects the probe path only, not the traffic mix |
| Probe round-trip latency | Wall time from request write to complete response read for `GET /` | External probe | Includes client, loopback and scheduling overhead; no per-request percentile is possible |
| Fault-line rate | Count of `Unexpected error while handling a request` lines per interval, split by stage | Captured `stderr` | Counts faults, not requests, so it cannot be expressed as a ratio without an upstream count |
| Recovery-write failures | Count of `Could not send the 500 response` lines | Captured `stderr` | Only occurs when the console or the write itself fails |
| Post-listen server errors | Count of `Server error: <label>` lines | Captured `stderr` | The service keeps serving, so the line is the sole notice (`src/server.js:346-349`) |
| Readiness duration | Time from process launch to the readiness line | Process launcher timestamps | One-shot per start; dominated by Node start-up, not by the bind |
| Resident memory | RSS of the process | Host process accounting | The measured plateau is about 136 MiB under large uploads (`Project Guide` §4) |
| Descriptor count | Open file descriptors of the process | Host accounting | Returns to baseline after 1.63 M requests (`Project Guide` §4) |
| Concurrent connections | Established connections to the port | Host accounting or socket listing | Keep-alive connections persist up to 5 s idle, so the count lags request rate |

The ceilings a latency or saturation metric would be read against are inherited, not configured: keep-alive idle 5 s, advertised as `Keep-Alive: timeout=5`; request head 16 KiB with Node's native `431` beyond it; and a 300-second `requestTimeout` as the only bound on a slow or unbounded body. Measured defaults on a server created by `createServer()` in this checkout are `keepAliveTimeout` 5000 ms, `headersTimeout` 60000 ms, `requestTimeout` 300000 ms, `timeout` 0, `maxRequestsPerSocket` 0 and `http.maxHeaderSize` 16384 bytes; none of these properties is assigned anywhere in `src/server.js`, so they move with the Node.js version. Section 5.4.5 tabulates the same ceilings as requirements; this table is the measurement view of them.

#### 6.5.3.3 Business metrics

The service's business is one greeting, and the only datum a caller controls is the `name` query value (`src/server.js:109-124`, `:281`). The business metrics that therefore exist conceptually are greeting volume, the named-versus-default split, and the rejection rates by class — `400` for a name over 50 code points, `404` for an unknown path, `405` for a non-`GET` method.

None of them is collectable, and none can be reconstructed after the fact. The success path emits no output at all; diagnostics fire only on faults; and every fault line is reduced to a class label plus a stage precisely so that no request data escapes (`src/server.js:152-176`, `test/server.test.js:1204-1209`). Counting greetings is therefore impossible from inside this system, by design.

| Business metric | Collectable from this system | Closest available signal | Consequence for reporting |
| --- | --- | --- | --- |
| Greetings served | No | Synthetic probe count only | Real usage volume is unknown; any figure is probe traffic |
| Named versus default greeting split | No | None — the name is never logged | No product-usage insight is possible |
| Rejection rate by class (`400`, `404`, `405`) | No | None; these paths are silent | Misuse and client bugs are invisible |
| Server-error rate (`500`) | Partial | Fault-line count per stage and label | The only in-process countable business-relevant event |
| Refused starts | Yes | Exit status 1 plus the fixed `stderr` message | Operationally complete, with no ambiguity |

An access log or a proxy that records request lines is the only way to obtain the first four rows, and it must live outside this repository — the same conclusion section 6.4.3 reaches for audit logging. Section 5.4.2 records the corresponding trade-off for diagnostics: log volume is proportional to faults, never to traffic.

#### 6.5.3.4 SLA monitoring

No service-level agreement, objective, indicator definition or error budget is defined anywhere in the repository, and section 5.4.5 states the same conclusion: no contractual SLA, no latency target and no throughput target. Nothing measures uptime, nothing counts requests, and no report or credit mechanism exists. What does exist is a small set of externally checkable commitments, each with a documented pass condition.

**Table 6.5-5 — Service-level indicators with their documented objectives**

| Indicator | How it is measured | Documented objective | Source |
| --- | --- | --- | --- |
| Contract conformance | Any probe or test comparing status, headers and body with the published matrix | 100% of the twelve documented request rows, every time | `README.md:277-289`, `test/server.test.js:871-1813` |
| Test-suite gate | `npm test` — `node --test test/server.test.js` | `tests 20`, `pass 20`, `fail 0`, exit 0, about one second | `README.md:121-131`, `package.json:9` |
| Residual defects at sign-off | Project guide success metrics | 0 open defects; current value 0 | `blitzy/documentation/Project Guide.md:249` |
| Runtime dependency count | Manifest and lockfile inspection | 0 in `dependencies` and `devDependencies` | `package.json:10-11`, `package-lock.json:6-15` |
| Line coverage of `src/server.js` | `node --test --experimental-test-coverage` | No formal target stated; current value 97.26% | `Project Guide:111`, `:248` |
| Availability | External probe only | No objective stated. One process, no supervisor, no failover | 6.1.4.4, `Project Guide` §6 |
| Latency and throughput | External probe, or a load generator | No objective stated and no figure recorded in requests per second | `Project Guide` §4 |
| Start-up time | Launch to readiness line | No objective stated; the observable is one `stdout` line | `src/server.js:354-356` |

Two consequences follow, and both belong in any agreement an operator writes. First, an error budget cannot be computed: a budget needs a request count and an error count over the same population, and this system supplies only the error count, so any budget must be derived from an upstream proxy's access log. Second, availability is the operator's to define, because the process provides no redundancy of its own and no restart supervision — a stopped process is a complete outage until someone starts it again (6.1.4.4, 5.4.6). The figures recorded in `Project Guide` §4 — 1.63 million sequential requests with zero errors and `CONNECT` sockets closing at about 5.0 s — are evidence a candidate objective is achievable, not an objective in themselves.

#### 6.5.3.5 Capacity tracking

Capacity here is structural rather than measured: one process is one event loop, so capacity is added by starting processes and never by enlarging one, and no auto-scaling signal exists to drive that decision automatically (section 6.1.3.2 tabulates which signals an external autoscaler could and could not use). What an operator can track, and the level at which each becomes interesting, is fixed by measured behaviour.

**Table 6.5-6 — Capacity dimensions and their tracking basis**

| Dimension | Tracked how | Level that warrants attention | Basis |
| --- | --- | --- | --- |
| Resident memory | Host process accounting | Sustained above about 136 MiB, or rising without levelling | Measured plateau under 128 MiB–4 GiB uploads (`Project Guide` §4, §6 risk 6) |
| Descriptors | Host accounting for the process | Approaching the host limit; one descriptor per live connection | Descriptors return to baseline after 1.63 M requests (`Project Guide` §4) |
| Connections | Established sockets to the port | Approaching host or descriptor limits | Keep-alive holds a connection up to 5 s idle (`README.md:271-275`) |
| Processes and ports | Count of `node src/server.js` instances and their `PORT` values | A port collision, which exits the newcomer with status 1 | One port per process (`src/server.js:333-345`) |
| Slow clients | Nothing directly; visible as a held descriptor | A connection open near 300 s | Node's default `requestTimeout` is the only ceiling on a slow body (`Project Guide` §6 risk 6) |
| Oversized heads | Node's native `431` responses, visible only in client errors | Any occurrence | 16 KiB head cap, enforced by Node before the handler runs (`README.md:273-275`) |

Because no autoscaler input exists, capacity planning is a periodic human exercise: read the host's process accounting, compare it with the plateau, and add processes if the host is saturated. Section 6.1.3.5 holds the corresponding planning guidelines — unit of capacity, descriptor budget, port budget and timeout ceilings — and 6.1.3.1 records why the number of processes, not the size of the host, is the variable that matters.


### 6.5.4 Incident Response

Incident response for this service is entirely human and entirely documented: the repository defines no alerting pipeline, no rotation and no severity model, but it does contain the diagnostic messages, troubleshooting tables and release gates an operator needs. The five areas below separate what exists from what an operator must supply.

#### 6.5.4.1 Alert routing

Nothing routes an alert. The service's signals all terminate in the shell that started the process — the readiness line and the fault lines on the two streams, plus the exit status — and there is no receiver, webhook, notification channel, ticketing integration or on-call tooling anywhere in the ten tracked files. Routing is therefore whatever the operator configures around the probe and the captured streams; 6.5.2.4 supplies the conditions and 6.5.2.5 the panels that would display them.

**Figure 6.5-3 — Alert flow: every path from signal to resolution passes through a human**

```mermaid
flowchart TD
    subgraph Signals["Signal generation inside or beside the process"]
        ReadyLine["Readiness line on stdout<br/>once per start"]
        FaultLine["Fault line on stderr<br/>stage plus class label"]
        Refusal["Start-up refusal<br/>message plus exit status 1"]
        ProbeFail["External probe failure<br/>status, length or body mismatch"]
        HostWarn["Host accounting warning<br/>RSS or descriptor pressure"]
    end
    Capture["Capture by the operator<br/>redirect, probe runner, host agent"]
    Dedup{"Human triage<br/>known message or new?"}
    Known["Runbook lookup<br/>README or project guide table"]
    Reproduce["Local reproduction through<br/>createServer with an injected greet"]
    Action["Action taken<br/>restart, port change, version change"]
    Escalate["Escalation to the owner<br/>no defined channel exists"]
    Record["Improvement recorded<br/>risk register or new open item"]
    Capture --> Dedup
    ReadyLine --> Capture
    FaultLine --> Capture
    Refusal --> Capture
    ProbeFail --> Capture
    HostWarn --> Capture
    Dedup -- "matches a documented symptom" --> Known
    Dedup -- "no matching symptom" --> Reproduce
    Known --> Action
    Reproduce --> Action
    Action --> Escalate
    Action --> Record
    Escalate --> Record
```

| Signal | Observation surface | Routing destination as implemented | Detection latency |
| --- | --- | --- | --- |
| Process refused to start | `stderr` message and exit status 1 in the launching shell | The person who ran the command | Immediate, and only for an attended start |
| Process stopped | Failed TCP connect from any client | Nobody, unless an external probe exists | Unbounded without a probe |
| Request or socket fault | One fault line on `stderr` | The captured log file, read by a person | Only when someone reads the file |
| Post-listen server error | One `Server error: <label>` line | The captured log file | Only when someone reads the file |
| Contract drift | Probe mismatch | Operator-defined alerting | As fast as the probe interval |

The single most important consequence is that detection of a stopped process depends on an external probe. With no probe, a `Ctrl+C`, a host restart or an out-of-memory kill produces no notification of any kind, because the readiness line was printed once at start and there is no periodic heartbeat (6.5.3.1).

#### 6.5.4.2 Escalation procedures

The repository defines no on-call rotation, no severity classification, no response-time commitment, no contact list and no security-disclosure channel; section 6.4.7 records the last of these explicitly. Escalation must therefore be supplied by whoever operates the instance. The ladder below is the one the system's own behaviour implies, and it is stated as such: each trigger is a real signal from Table 6.5-2, and the response follows from the fact that one process with no supervisor and no failover has no partial-failure state.

**Table 6.5-7 — Severity ladder implied by the system's failure modes**

| Severity | Trigger | Immediate response | Escalation |
| --- | --- | --- | --- |
| Outage | Probe refused, or no process listening on the expected port | Start the process again; confirm the readiness line and a `200` for `GET /`; find out why it stopped | Owner of the host, because nothing restarts it automatically (6.1.4.4) |
| Failed start | Exit status 1 with a fixed `stderr` message | Apply the matching runbook row (6.5.4.3); correct `PORT` or free the port | Only if the cause is a bind permission the operator cannot change |
| Contract drift | Any probe mismatch against the published rows | Treat as a defect: the response is deterministic, so a mismatch has one cause | Code owner; reproduce before changing anything |
| Degraded capacity | Resident memory or descriptors at their warning level | Restart if memory is unbounded; add processes if the host is saturated | Owner, with a body-size proxy if uploads are the cause (`Project Guide` §6 risk 6) |
| Single fault observed | One fault line, service still answering | Reproduce locally through `createServer({ greet })` injection; no immediate action needed | Code owner when the class label is unexpected |
| Notified only | Divergence sign-off, Node version drift, unverified platform | Schedule; the service is unaffected right now | Owner, through the improvement list in 6.5.4.5 |

Two factors make this ladder unusually simple and unusually brittle at the same time. Simple, because the service is stateless and restartable: recovery is a restart, the recovery point objective is trivially zero and the recovery time objective is the time to print one line (5.4.6, 6.1.4.2). Brittle, because there is no second instance, no drain and no graceful shutdown — a `SIGTERM` or `SIGINT` ends the process with in-flight requests and keep-alive connections dropped, since no signal handler and no `server.close()` call exist (3.6.5).

#### 6.5.4.3 Runbooks

The runbooks that exist are prose in `README.md` and `blitzy/documentation/Project Guide.md`, and they cover every message the service can emit. Nothing else is needed to resolve a start-up failure, because each message is exact and names its own cause.

**Table 6.5-8 — Documented runbooks and their verification status**

| Procedure | Documented in | Steps | Verified on |
| --- | --- | --- | --- |
| Restart after a stop or deploy | `README.md:33-46`, 6.1.4.2 | `npm start`; read the bound port from the readiness line; probe `GET /` for `200` with `Content-Length: 13` | macOS, recorded in `Project Guide` §4 |
| Port already in use | `README.md:329-337`, `Project Guide:343` | Identify the holder with `lsof -i :<port>`, stop it or choose another `PORT`, start again | macOS; `EADDRINUSE` path asserted by T15 |
| Invalid `PORT` | `README.md:339-347`, `Project Guide:344` | Correct or clear the variable; in cmd use the quoted `set "PORT=4000"` form | macOS; asserted by T16 |
| Other start-up failure | `README.md:349-357`, `Project Guide:345` | Read the operating-system reason appended to the message; choose another port or fix the permission | macOS only; lines 341–342 are uncovered by tests |
| Post-listen server error | `Project Guide:346` | Inspect the host — descriptor limits, network changes; the server keeps serving meanwhile | Not exercised by any test (risk: uncovered lines 346–348) |
| Wrong Node.js version | `Project Guide:348` | Put Node 20 or later first on `PATH`; prefer a maintained LTS (22 or 24) | Version rule verified on 20.20.2, 22.23.3, 22.23.5 |
| Windows firewall prompt | `README.md:359-362`, `Project Guide:350` | Allow for private networks, or deny; local requests still work | Not executed on Windows (`Project Guide` §5.2 row 7) |
| Rejected `CONNECT` lifetime check | `Project Guide:118` | Trickle bytes after `CONNECT` with `nc` and confirm the socket closes about 5 s after hand-off | Manual only; no automated timing test (risk 5) |
| Release gate | `Project Guide` §9, `:354-367` | `npm ci --offline`, lockfile diff, `npm pkg get`, `node --check` per file, `npm test` | Executed on macOS and Node 22 |

The two gaps worth naming in a runbook review are the ones the project guide itself records as open: the `CONNECT` lifetime bound has no regression test (`Project Guide` §6 risk 5), and the post-listen `Server error` path is not exercised at all — the coverage run leaves lines 346–348 uncovered (`Project Guide:113`). Both are procedures an operator performs by hand today.

#### 6.5.4.4 Post-mortem processes

No post-mortem process, template, incident record or review requirement exists in the repository, and no issue-tracker configuration is present to hold one. A post-mortem must therefore be run by the owning team using the evidence this system can actually supply — which is deliberately thin, and the thinness is a designed property rather than an oversight.

| Post-mortem question | Answerable from the service's output | Available evidence | Where the rest must come from |
| --- | --- | --- | --- |
| When did it fail? | Only if the capture added timestamps | Fault lines carry none; the readiness line carries none | The capturing agent's own timestamps, or the probe's history |
| What failed? | Yes, coarsely | Stage literal (`routing`, `greeting`, `responding`, `connect`) plus class label and allow-listed code | A local reproduction for the actual cause |
| Which requests were affected? | No | Nothing identifies a request | An upstream access log, which the service does not emit |
| Who was affected? | No | No identity, address or name is ever recorded | Proxy logs; the service stores nothing (`README.md:322-325`) |
| Was the contract honoured? | Yes | Probe history against the published matrix | — |
| Did it recover, and when? | Yes | The readiness line of the next start and the first passing probe | — |

The documented diagnostic route for a fault whose class label explains too little is reproduction, not log archaeology: `createServer({ greet })` accepts a replacement greeting function, so the failing path can be forced in-process without patching the module (`src/server.js:243-249`, `blitzy/documentation/Project Guide.md:407`). Test T13 uses exactly that seam to prove what a log can and cannot reveal (`test/server.test.js:1159-1375`), and it is the mitigation the risk register names for literal-only diagnostics (`Project Guide:198`). A post-mortem template for this service should therefore require three inputs: the fault-line excerpt, the probe timeline, and a reproduction through the injection seam.

#### 6.5.4.5 Improvement tracking

Nothing runs automatically on commit — there is no CI configuration and no pipeline descriptor anywhere in the tree (3.6.4) — so improvement tracking is documentary. Three artifacts carry it, all in `blitzy/documentation/Project Guide.md`, and they are specific enough to act on.

**Table 6.5-9 — Tracked improvement items**

| Item | Current status | Recommended action | Source |
| --- | --- | --- | --- |
| Automated coverage for the 5-second `CONNECT` lifetime | Open, Low severity, 1.5 h estimated | Add an opt-in timing probe, or keep the manual `nc` check in the release checklist | `Project Guide:196`, `:229` |
| Windows 10/11 and Linux verification | Open, Medium severity, 4.5 h estimated (3.0 Windows, 1.5 Linux) | Run `npm test` and success criteria 1–7 on both, including the cmd and PowerShell `PORT` forms | `Project Guide:193`, `:226`, `:228` |
| Node.js 20 end-of-life decision | Accepted, decision pending, 1.0 h estimated | Standardise on a maintained LTS (22 or 24); the suite already passes 20/20 on 22 | `Project Guide:192`, `:230` |
| Seven plan divergences awaiting sign-off | Documented, 2.0 h estimated | Review and accept each, chiefly the `CONNECT` lifetime timer replacing an idle timeout | `Project Guide` §5.2, `:227` |
| Literal-only diagnostics limit diagnosis | Accepted trade-off (risk 7) | No code change; make the reproduction seam part of every incident record | `Project Guide:198` |
| Body drain has no size cap | Accepted (risk 6) | Front with a proxy that caps body size if the service is ever exposed | `Project Guide:197` |
| Native `417` and missing-`Host` `400` outside the documented contract | Accepted (risk 8) | Document both in the Behaviour section if clients depend on exact statuses | `Project Guide:199` |
| Observability surface itself | Absent and unplanned | No item tracks it; adding metrics, tracing or a health route would be new scope, not a pending task | 6.5.1, 6.5.2 |

The honest summary of improvement tracking for this system is that the tracked items are verification and decision work, not observability work: the project guide lists 71 of 80 hours complete with the remaining 9 hours spent on platform verification, sign-off and the two open risks, and no item anywhere proposes adding instrumentation. Section 8 of the guide sets the sign-off metrics — 20/20 on Node 20 and 22, all seven success criteria, zero runtime dependencies, 97.26% line coverage and zero open defects — and those, not a monitoring platform, are the numbers the project holds itself to.


### 6.5.5 References

- `src/server.js` — the entire service, and the whole of its observable surface: the single import `node:http` (`:32`), module-scope statelessness statement (`:28-29`), frozen `MESSAGES`, `ERROR_LABELS` and `KNOWN_ERROR_CODES` (`:46-86`), `greet` (`:109-124`), `textHeaders`/`send`/`splitTarget` (`:127-150`), `describeError`/`logSafely`/`rawResponse` (`:152-193`), `rejectConnect` with the unref'd 5-second socket lifetime (`:196-232`), the injection seam in `createServer` (`:243-249`), `handleRequest` with the stage literals and the 404/405/400/200 precedence (`:252-299`), `parsePort`/`start` with the readiness line, the fixed refusal messages and `process.exitCode = 1` (`:307-357`)
- `src/` — confirmed the service is one file, so there is no second code path to instrument and nothing in the folder besides `src/server.js`
- `test/server.test.js` — the readiness-line parse and exactness assertions (`:714-741`), fault-line count and literal-only content assertions in T13 (`:1159-1220`) and T20 (`:1757-1813`), start-up refusal message and empty-`stdout` assertions (`:1403-1406`, `:1418-1422`), the 10-second lifecycle timeout and 5-second I/O timeout constants (`:58-63`, `:70`), and T9's mid-body 405 that evidences the body drain (`:1076-1128`)
- `test/` — confirmed the suite is the only verification asset, with `test/README.md` and `test/main.py` holding no tests and no instrumentation
- `README.md` — Requirements and supported Node lines with the end-of-life dates (`:8-14`), the test summary and exit-status checks (`:121-149`), the probe example and rendering checks (`:165-209`), the header guarantee and keep-alive `timeout=5` and 16 KiB head cap (`:268-275`), the twelve-row request-to-status matrix used as the probe contract (`:277-289`), the error and recovery statement (`:291-294`), name/path/method rules including `HEAD` semantics (`:296-322`), the statelessness guarantee (`:324-325`), and the operator troubleshooting runbooks (`:327-362`)
- `blitzy/documentation/Project Guide.md` — the recorded measurements and gates behind every threshold in this section: test results, coverage and uncovered lines (`:100-123`), runtime validation with 1.63 M requests, descriptor baseline, 128 MiB–4 GiB drains, ~136 MiB plateau and ~5.0 s `CONNECT` closes (`:125-139`), the manual `CONNECT` timing probe (`:118`), the eight-row risk register with risks 2 and 5 open (`:190-199`), the remaining-hours table (`:224-231`), sign-off success metrics (`:241-249`), the background-run redirect recipe `npm start > server.log 2>&1 &` (`:318`), the eight-symptom troubleshooting table (`:341-350`), the command reference (`:354-367`) and the developer-tools note on the `createServer({ greet })` reproduction seam (`:407`)
- `blitzy/documentation/` — confirmed the documentation branch holds only the project guide, so no separate monitoring, on-call or incident-report artifact exists
- `package.json` — `start` and `test` scripts as the whole operational interface (`:9`), `engines.node >=20` (`:8`), and empty `dependencies`/`devDependencies` (`:10-11`) proving no instrumentation library or agent could be present
- `package-lock.json` — `lockfileVersion` 3 with the root package as its only entry, confirming the dependency tree resolves nothing that could emit telemetry
- Repository root and whole-tree listing — established that exactly ten files are tracked and that no container, CI, orchestration, supervisor, log shipper, metrics store, dashboard or alerting configuration exists anywhere
- No web sources were used: every statement in this section rests on the repository, and no external fact was required. No attachments were supplied with this project.


## 6.6 Testing Strategy

### 6.6.1 Testing Approach

A detailed testing strategy **is** applicable to this system, and the repository already implements one. `test/server.test.js` holds an automated suite of 20 top-level tests that exercises every response row of the service interface, the error and CONNECT boundaries, and the start-up lifecycle of the real entry point. What is *not* applicable is the part of a standard testing strategy that presumes persistence, outbound integrations, or a user interface: this service has no database, no external service calls, and no HTML, so database integration testing, external-service mocking, UI automation and cross-browser testing have nothing to act on. Those gaps are stated explicitly below rather than left implied.

#### 6.6.1.1 Applicability Matrix

| Testing concern | Status in this repository | Evidence |
| --- | --- | --- |
| Unit testing | Implemented; pure `greet` and HTTP handlers asserted directly and over sockets | `test/server.test.js:871-1813` |
| Integration testing | Implemented at the HTTP protocol boundary against a real server on a real loopback port | `test/server.test.js:162-176` |
| End-to-end testing | Implemented for the start-up lifecycle by spawning the real entry point as a child process | `test/server.test.js:545-616`, `1378-1424` |
| Database, external services, UI, browsers | Not applicable; the service has no storage, no outbound calls and no markup | `package.json`, `src/server.js:32` |
| Performance testing | Manual probes only; no automated performance test exists | `blitzy/documentation/Project Guide.md` §4 |

The suite is the only automated verification in the system. Everything beyond it — load probes, browser rendering, raw `nc` socket checks, Windows and Linux runs — is recorded as manual validation in `blitzy/documentation/Project Guide.md` §4 and is not encoded in any executable test.

#### 6.6.1.2 Unit Testing

##### 6.6.1.2.1 Testing Frameworks and Tools

Every tool is a Node.js built-in. `package.json` declares `"dependencies": {}` and `"devDependencies": {}` (`package.json:10-11`), and `package-lock.json` resolves a single root entry, so no test framework, assertion library, mocking library or coverage package is downloaded at any point.

| Tool | Origin | Role in the suite |
| --- | --- | --- |
| `node:test` | Node.js ≥20 built-in | Test runner: `test()`, `t.after()`, `t.mock`, per-test `timeout` |
| `node:assert` | Node.js ≥20 built-in | All assertions, in strict form (`strictEqual`, `deepStrictEqual`, `throws`, `rejects`, `doesNotMatch`) |
| `node:net` | Node.js ≥20 built-in | Raw HTTP/1.1 clients, the port holder, socket-level spies |
| `node:http` | Node.js ≥20 built-in | Client for ordinary requests; `http.ServerResponse` and `http.STATUS_CODES` spies |
| `node:child_process` | Node.js ≥20 built-in | `spawn` of the real entry point for lifecycle tests |
| `node:path` | Node.js ≥20 built-in | Platform-correct path to `src/server.js` for the spawned child |
| `node --experimental-test-coverage` | Node.js CLI flag | Coverage measurement; not part of the `test` script |

The entry point is the `npm test` script alone: `"test": "node --test test/server.test.js"` (`package.json:9`). The runner is invoked with an explicit file path rather than a glob, so the two non-test files in `test/` (`test/README.md`, the Python sample `test/main.py`) are never collected. The only version constraint is `"engines": { "node": ">=20" }` (`package.json:8`), which the runner, `node:test`, and the WHATWG APIs the tests rely on all satisfy.

##### 6.6.1.2.2 Test Organization Structure

The suite is one flat file of 1,814 lines: a file-level JSDoc describing its scope, then the six `require` lines, then 23 module-level helpers (lines 88–869), then the 20 tests (lines 871–1813). There is no `describe()`, no `suite()` and no nesting of any kind — a count of `describe(` declarations in the file returns zero. Grouping is expressed by the numeric test identifiers and by proximity, not by structure.

| Area | Tests | Count |
| --- | --- | --- |
| Greeting policy and input validation | T1–T7, T10–T12 | 10 |
| Routing, methods, HEAD and precedence | T8, T9 | 2 |
| Error boundary and log privacy | T13, T19, T20 | 3 |
| Start-up lifecycle via the real entry point | T14–T16 | 3 |
| CONNECT listener and parser boundary | T17, T18 | 2 |

Helper layout follows the same order in which a test uses them: the cleanup registry (`onCleanup`, `runCleanup`, `withCleanupDeadline`), then server and client primitives (`startServer`, `request`), then assertion helpers (`assertText`, `assertHead`, `assertRawText`), then raw-protocol machinery (`parseRawResponse`, `rawExchange`, `rawRequest`, `parseResponseHead`, `takeFramedResponse`, `keepAliveExchange`, `keepAliveRequests`), then process control (`spawnServer`, `stopChild`, `stopChildAfter`, `holdPort`, `findFreePort`, `assertServesWithPort`) and one mock utility (`callArguments`). Helpers outnumber tests and account for roughly half the file; that ratio is deliberate, because the interesting assertions concern byte-level protocol framing that a stock HTTP client hides.

##### 6.6.1.2.3 Mocking Strategy

The suite mocks surgically and prefers a real dependency to a fake. Production code exposes exactly one seam for fault injection — `createServer(options)` uses `options.greet` when it is a function and the real `greet` otherwise (`src/server.js:249`) — and the tests use that seam to drive the 500 and connection-destroy paths through the genuine error boundary instead of stubbing the module. The comment on that parameter states the intent: "It lets tests force the 500 path through the real error boundary" (`src/server.js:245`).

Beyond the seam, every double is a `t.mock.method` spy created through the test runner, wrapped around a Node.js built-in, and restored deterministically.

| Mock target | Technique | Purpose |
| --- | --- | --- |
| `createServer({ greet })` | Injected function | Forces throws without patching module internals |
| `console.error` | `t.mock.method` | Captures diagnostics and asserts no request data leaks into logs |
| `http.ServerResponse.prototype.writeHead` | `t.mock.method` | Simulates a failed write, and a failure after the head was flushed |
| `net.Socket.prototype.end` | `t.mock.method`, scoped by `this.localPort` | Locates the server-side socket of a CONNECT exchange; fails all `end` calls |
| `http.STATUS_CODES['405']` | `Object.defineProperty` with a throwing getter | Fails before the response is committed, so the raw 500 path runs |

Two disciplines keep these overrides safe. First, restoration happens in a `finally` block around the exchange and again through `onCleanup`, so a failing assertion or a timeout cannot leave a patched built-in behind; `net.Socket.prototype.end` is restored in the test's `finally`, and the `STATUS_CODES` property descriptor is restored through `onCleanup(t, restore)` (`test/server.test.js:1576-1590`). Second, tests run one at a time, which the file header states as a dependency: "Top-level tests run one at a time (the `node:test` default). Tests that briefly override process-wide built-ins rely on that: each override is undone before the next test starts, so it never leaks into another test" (`test/server.test.js:13-15`). Spies that pass calls through re-invoke the captured original with `Function.prototype.apply`, so behaviour is unchanged for every call they do not target.

####### Example patterns

The four patterns below are the ones a new test should copy; each is a shortened excerpt of a pattern already in the suite.

Pure-function assertion, no server involved:

```js
assert.deepStrictEqual(greet('a'.repeat(51)), { statusCode: 400, body: NAME_TOO_LONG });
```

Behavioural assertion over a real socket, with a label that identifies the request in any failure message:

```js
assertText(await request(t, port, { path: '/?name=Ada' }), 200, 'Hello, Ada!', '/?name=Ada');
```

Fault injection through the production seam, plus a console spy:

```js
const log = t.mock.method(console, 'error', () => {});
const port = await startServer(t, { greet: () => { throw new Error('boom'); } });
```

Negative assertion on captured diagnostics:

```js
assert.doesNotMatch(callArguments(log).flat().join('\n'), /zelda7f3k/i);
```

##### 6.6.1.2.4 Code Coverage Requirements

No coverage threshold is declared or enforced anywhere in the repository. The `test` script does not pass a coverage flag, `package.json` has no coverage configuration, and the project's own success-metrics table records the line-coverage row as "No formal target" against a measured 97.26% (`blitzy/documentation/Project Guide.md`, §8).

| Metric (`src/server.js`) | Current | How it is measured |
| --- | --- | --- |
| Line coverage | 97.26% | `node --test --experimental-test-coverage test/server.test.js` |
| Branch coverage | 92.86% | Same command |
| Function coverage | 82.35% | Same command |
| Test-file coverage | 92.94% lines / 85.71% branches | Same command, reported for the suite itself |

The uncovered lines are `309-310`, `313-314`, `341-342`, `346-348` and `355` — the bodies of `parsePort` and `start()` plus the post-listen `Server error:` branch. They are unreachable from in-process tests because `parsePort` and `start()` execute only inside the spawned children of T14–T16, which the coverage instrument does not follow into; those behaviours are nonetheless asserted end-to-end through the child's stdout, stderr and exit code. The observable result of the gate that does exist is stated in the project guide: "Every interface row in AAP 0.4.3 has at least one passing test" (`blitzy/documentation/Project Guide.md`, §3).

##### 6.6.1.2.5 Test Naming Conventions

Every test is named `T<n>: <sentence describing the guaranteed behaviour>`, numbered from 1 without gaps, and the sentence is written in the third person about the HTTP contract rather than about the function under test — for example `T1: GET / returns 200 Hello, world! as plain text with no trailing newline` and `T7: the 50-character limit counts code points, not UTF-16 units or graphemes, with no normalisation`. Where a test pins a boundary or a precedence rule, the name says so (`T9` names "promptly even while a request body is still arriving"; `T8` names HEAD explicitly), so a failing identifier is intelligible without opening the file.

| Convention | Applied to | Example |
| --- | --- | --- |
| `T<n>: <behaviour sentence>` | Top-level tests | `T17: CONNECT gets a raw 405 on / and 404 elsewhere, …` |
| Verb-phrase helper names | Functions | `startServer`, `assertText`, `keepAliveRequests`, `holdPort` |
| `UPPER_SNAKE_CASE` constants | Fixed expectations and tunables | `HELLO_WORLD`, `IO_TIMEOUT_MS`, `CLEANUP_TIMEOUT_MS` |
| Optional `label` argument | Assertion helpers | `assertText(res, 200, body, 'port 0')` prefixes failures |

Assertion helpers thread an optional `label` through `prefix()` (`test/server.test.js:222-224`) so that every message in a multi-request test names the request that failed; no test relies on line numbers alone to identify which of a dozen requests broke.

##### 6.6.1.2.6 Test Data Management

Expected values are literals inside the test file and are never imported from the module under test. The file header gives the reason: "Expected texts are written out here rather than imported from the module under test, so a change to any response string fails the suite instead of silently changing what it checks" (`test/server.test.js:17-19`). The same duplication is applied to `Content-Length`, which is written as an explicit byte count (`'13'`, `'19'`, `'36'`, `'208'`, `'188'`, `'83'`, `'12'`, `'21'`, `'10'`) rather than derived from the expected body, so a body that is right but encoded differently still fails.

| Data family | Representation | What it pins |
| --- | --- | --- |
| Case tables | Inline arrays of `[target, expectedBody, contentLength]` | One loop, many equivalent requests, no fixture files |
| Non-ASCII names | Percent-encoded request targets plus `\uXXXX` expectations | `trim()`, `nosniff` and byte-count behaviour independent of editor encoding |
| Length boundaries | Generated strings: `'a'.repeat(50/51)`, emoji, ZWJ families, combining accents | The 50-code-point rule against UTF-16 and grapheme counting |
| Failure payloads | Inline factories keyed by the requested name (`leakyGreet`, `variantGreet`, `subclassError`) | That a diagnostic cannot echo request data |

The suite keeps the file ASCII: non-ASCII expectations are JavaScript escapes and request targets are percent-encoded, which is why Unicode cases such as NBSP, the BOM, U+2028 and a zero-width space can be asserted byte-exactly. There are no fixture directories, JSON payloads, environment files or database seeds; the only external input to any test is the `PORT` value handed to spawned children through `env: { ...process.env, ...env }` (`test/server.test.js:547`). Failure payloads are self-validating: before asserting that a name never reaches the log, the test first asserts that the thrown error really does carry the name in its message, `code` and stack, so a vacuous privacy assertion cannot pass (`test/server.test.js:1173-1182`).

#### 6.6.1.3 Integration Testing

##### 6.6.1.3.1 Service Integration Test Approach

Integration tests treat the service as a network endpoint, not as a set of functions. `startServer` creates a fresh server through the real `createServer()` factory, listens on port `0` bound explicitly to `127.0.0.1`, and returns the port the OS assigned (`test/server.test.js:162-176`). Clients are real: `node:http` with `agent: false` for ordinary exchanges, and `node:net` sockets for anything a well-behaved HTTP client would normalise away — CONNECT, unrecognised method tokens, keep-alive continuity, partial request bodies and truncated responses.

| Integration layer | Real component | Kept fake |
| --- | --- | --- |
| HTTP server | `createServer()` and the full request/CONNECT listeners | Nothing |
| Transport | Loopback TCP, OS-assigned port, real sockets | Nothing |
| Process boundary | Entry point spawned with `process.execPath` and no shell | Nothing |
| Clock and I/O | Real timers, bounded by explicit timeouts | Nothing |

The deliberate consequence is that no test needs the network, DNS, a fixed port, or port 3000 to be free: "Every client connection goes to `127.0.0.1` on a port the OS assigns at run time, so the run needs no network or DNS and never depends on a fixed port, such as 3000, being free" (`test/server.test.js:10-11`). Each test gets its own server, which the stateless design makes cheap, and T2 exploits that isolation in the other direction by sending five requests to a single server to prove no name is remembered between them.

##### 6.6.1.3.2 API Testing Strategy

API tests are black-box and assert the complete response contract, never merely a status code. `assertText` checks the status, the exact body, `content-type: text/plain; charset=utf-8`, `x-content-type-options: nosniff`, and a `content-length` equal to the UTF-8 byte length of the expected body (`test/server.test.js:236-251`). `assertHead` checks the same headers plus the declared length the route selects and an empty transferred body (`262-269`); `assertRawText` adds `connection: close` and the absence of `date` for the raw CONNECT responses (`361-374`).

| Interface row | Status | Body | Covering test |
| --- | --- | --- | --- |
| `GET /` and `GET /?name=` blank | 200 | `Hello, world!` | T1, T2, T4 |
| `GET /?name=Ada` | 200 | `Hello, Ada!` | T2, T11, T12 |
| Name over 50 code points | 400 | `Name must be 50 characters or fewer.` | T6, T7 |
| Any other path, any method | 404 | `Not found.` | T8 |
| Non-GET on `/` (incl. HEAD) | 405 + `Allow: GET` | `Method not allowed.` | T9 |
| `CONNECT /`, CONNECT elsewhere | 405 / 404 raw | `Method not allowed.` / `Not found.` | T17 |
| Unrecognised method token | 400 native | empty | T18 |
| Unexpected error | 500 or destroyed connection | `Something went wrong.` | T13, T19, T20 |
| Start-up, `PORT`, port in use | — | readiness line or stderr | T14, T15, T16 |

Three limits of that coverage are worth stating plainly. The suite exercises six non-GET methods plus HEAD (T8, T9) and does not enumerate all 35 entries of `http.METHODS`; the class is covered because routing tests one condition, `req.method !== 'GET'` (`src/server.js:271`). The default port 3000 with `PORT` unset is not asserted by any automated test and was checked by hand. Node's native `417` for an unsupported `Expect` header and its `400` for a missing `Host` are outside the tested contract (`blitzy/documentation/Project Guide.md`, §5.2 row 6).

##### 6.6.1.3.3 Database Integration Testing

Not applicable. The service holds no database, no file store, no cache and no session state; `src/server.js` imports only `node:http`, and `package-lock.json` resolves no packages. Module scope holds constants, frozen lookup tables and function declarations only (`src/server.js:28-29`), and nothing is written, logged or retained per request. There is no schema, migration, seed or transaction to test. The nearest equivalent assertion is the statelessness check in T2, which sends named and unnamed requests alternately to one server and requires each unnamed request to fall back to `Hello, world!`.

##### 6.6.1.3.4 External Service Mocking

Not applicable, and the suite is designed to keep it that way. The service makes no outbound HTTP, DNS, queue or mail calls, so there is no remote dependency to stub. The suite asserts the property rather than assuming it: every connection targets `127.0.0.1`, and the runner needs neither network access nor an install beyond `npm install`, which itself downloads nothing (`README.md:121-126`). The only "external" systems the tests touch are the operating system's port allocator, process spawner and signal delivery — and those are used for real precisely because a fake would prove nothing about a service whose contract includes start-up failure and exit codes.

##### 6.6.1.3.5 Test Environment Management

Each test owns its resources and releases them through one cleanup registry. `onCleanup(t, step)` records a release function and registers a single `t.after` hook per test on first use (`test/server.test.js:88-96`); `runCleanup` runs the steps newest-first with each step under a 10-second deadline, keeps going after a failure, and throws the collected failures as an `AggregateError` (`107-129`). One hook per test — rather than one per resource — is a correctness requirement, because `node:test` skips a test's remaining `after` hooks once one fails.

| Environment concern | Mechanism | Bound applied |
| --- | --- | --- |
| Port allocation | `listen(0, '127.0.0.1')`; `holdPort` binds the unspecified address to force `EADDRINUSE` | OS-assigned, never 3000 |
| Server shutdown | `closeAllConnections()` then awaited `close()` | `CLEANUP_TIMEOUT_MS` (10 s) |
| Client sockets | Destroyed in a cleanup step; idle timeout on every socket | `IO_TIMEOUT_MS` (5 s) |
| Child processes | `stopChild` kills if still running, then awaits `close` | `CLEANUP_TIMEOUT_MS` |
| Whole test | `{ timeout: 10000 }` passed as the runner's options object | `IN_PROCESS_TEST` / `LIFECYCLE_TEST` |

The registry ordering is not incidental: newest-first means a client closes before the server it talks to, and a spawned child is stopped before the port holder registered ahead of it. The port holder destroys every socket it accepts, so an incidental prober cannot delay shutdown past the deadline, and `findFreePort` releases its holder before returning, which leaves a small window in which another process could take the port — a clear test failure rather than a hang. Environment requirements for a run are correspondingly small: Node.js 20 or later, a loopback interface, and permission to bind ephemeral ports and spawn child processes. No service, container, credential or network route is needed. The one platform caveat comes from the host OS rather than the suite: on macOS a port held by another process only on a specific address may not raise `EADDRINUSE`, so two servers can share a port number (`blitzy/documentation/Project Guide.md`, §6 risk 4).

#### 6.6.1.4 End-to-End Testing

##### 6.6.1.4.1 E2E Test Scenarios

End-to-end coverage concentrates on the start-up path, where in-process tests cannot reach. `spawnServer` runs the real entry point as a child process via `process.execPath` with no shell (`test/server.test.js:545-549`), capturing live stdout and stderr, a promise for the exit code, and a `waitForStdout` that rejects if the child exits first.

| Scenario | Test | Assertion |
| --- | --- | --- |
| `PORT` selects the listening port (plain, padded, zero-padded, `0`) | T14 | Exactly one readiness line naming the port actually bound; `GET /` then returns the default greeting |
| Port already in use | T15 | Exit code 1, exact port-in-use message on stderr, empty stdout |
| Invalid `PORT` (`abc`, `70000`, `-1`, `3000.5`) | T16 | Exit code 1, exact invalid-`PORT` message, no listening |
| Serving after failure paths | T13, T19, T20 | A later `GET /` succeeds on a new connection and on a kept-alive one |

The readiness line is compared whole (`Listening on http://localhost:<port>\n`), so a line that repeated `PORT`'s padding or leading zeros fails, and a port of `0` must report the assigned port rather than `0` (`test/server.test.js:709-746`). Beyond the automated suite, the project records end-to-end runtime validation driven by hand — `curl` for every response row, raw `nc` for CONNECT and parser boundaries, and Chrome for rendering (`blitzy/documentation/Project Guide.md`, §4).

##### 6.6.1.4.2 UI Automation Approach

Not applicable. The service emits plain-text bodies only: there is no HTML, no static asset, no template and no client-side script, and every generated response carries `X-Content-Type-Options: nosniff`, so a browser cannot render a user-supplied name as markup. The one UI-observable property — that `?name=%3Cb%3EAda%3C%2Fb%3E` displays `Hello, <b>Ada</b>!` literally — is asserted at the protocol level by T10 and was additionally confirmed once in Chrome as a manual check (`blitzy/documentation/Project Guide.md`, §4). No browser driver, headless runner, screenshot comparison or accessibility tooling exists in the repository.

##### 6.6.1.4.3 Test Data Setup and Teardown

Setup is minimal by design: a test starts a server, holds a port, or spawns a child, and every request payload is a query string or a raw byte sequence written inside the test. There is no seeding step, no shared fixture loaded before a run and no cleanup of persisted data, because nothing persists.

| Phase | Action | Failure behaviour |
| --- | --- | --- |
| Setup | `startServer`, `holdPort`, `spawnServer`, spy installation | Rejects the test with the OS error |
| Exercise | Requests over real sockets; assertions on status, body, headers | Fails with the request's `label` prefix |
| Teardown | Registered steps run newest-first, each under its own deadline | All steps still run; failures aggregate |

Teardown is guaranteed even on failure: a test that fails or times out mid-exchange still destroys its client sockets, because the destroy was registered before the exchange began and a destroy of an already-closed socket is a no-op. The same idempotence is required of every step by the `onCleanup` contract, since a step also runs when the resource closed normally.

##### 6.6.1.4.4 Performance Testing Requirements

The repository contains no automated performance, load or soak test, and no performance threshold is asserted anywhere in executable code. The only timings in the suite are liveness bounds — a 5-second socket idle timeout, a 10-second per-test timeout and a 10-second cleanup deadline — which convert a stall into a failure rather than measuring throughput.

Manual probes are recorded as validation evidence, not as tests: 1.63 million requests carrying unique names were each answered with their own name and zero errors, file descriptors returned to baseline, request bodies from 128 MiB to 4 GiB were drained without buffering with resident memory levelling off at about 136 MiB, and trickling, idle and recovered-500 CONNECT sockets closed about 5.0 s after hand-off (`blitzy/documentation/Project Guide.md`, §4). Two related gaps are open: the 5-second CONNECT lifetime cap has no automated regression test (risk 5), and the absence of a body-size limit is an accepted design decision bounded only by Node's 300-second `requestTimeout` (risk 6). A future performance suite would need a load generator, a stable loopback host and thresholds derived from these manual observations; none of that is present today.

##### 6.6.1.4.5 Cross-Browser Testing Strategy

Not applicable in the browser sense: with plain-text bodies and `nosniff`, there is no rendering engine behaviour to compare, and no browser matrix exists. The analogous axis for this system is the operating system, and there the recorded state is incomplete — every automated and manual result comes from macOS arm64, while Windows (cmd and PowerShell) and Linux have never been exercised (`blitzy/documentation/Project Guide.md`, §5.1 "cross-platform parity" PARTIAL, §6 risk 2). The suite is written to be portable: it spawns `process.execPath` without a shell, builds the child's path with `path.join`, binds loopback explicitly, and compares `require.main` against `module` rather than comparing paths, so no Windows separator or drive-letter difference can change a result. The only Node-version-sensitive artifact is cosmetic: on Node.js 20 and 22 the reporter prefixes summary lines with `ℹ` in a terminal and `#` when piped, whereas Node.js 23 and later always use `ℹ` (`README.md:128-130`). The suite passes unmodified on Node.js 20.20.2, on Node.js 22.23.3 (both recorded in `blitzy/documentation/Project Guide.md`, §3) and on Node.js 22.23.5 (20 of 20 in 845 ms).


### 6.6.2 Test Automation

Test automation in this repository is a single npm script and the exit status it produces. There is no pipeline, no scheduled run, no hook and no reporting service: the suite is automated in the sense that one command runs it unattended and self-reports pass or fail, and nothing else trigger- or infrastructure-related exists yet.

#### 6.6.2.1 CI/CD Integration

No continuous-integration or continuous-delivery configuration exists in the checkout. A search of the repository for `.github/`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/`, `azure-pipelines*`, `.travis.yml`, `.npmrc`, `Makefile`, `Dockerfile*` and any `*.toml` or `*.config.js` returns nothing, and `.git` holds no custom hooks (only the sample files git ships). The project's history shows a pull request being merged (`d05a44e Merge pull request #1`) but carries no companion pipeline definition.

| Automation capability | Present | Evidence |
| --- | --- | --- |
| Test command | Yes | `package.json:9` — `node --test test/server.test.js` |
| CI pipeline definition | No | No `.github/`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/`, `azure-pipelines*` |
| Git hooks | No | `.git/hooks` holds only samples; no `.husky/` |
| Coverage step in any script | No | `test` script passes no coverage flag |
| Container or build artifact | No | No `Dockerfile`, no build step; `npm start` runs `node src/server.js` |

What the repository does provide is a suite that is ready to be called from any pipeline without adaptation: one command, no install beyond an `npm install` that downloads nothing, no network or DNS dependency, no credentials, no fixed port, OS-assigned ports only, self-exiting resources, and a run that completes in under a second (measured: 20 of 20 in 845 ms on Node.js 22.23.5; 0.97 s on Node.js 20.20.2 per `blitzy/documentation/Project Guide.md`, §3). Wiring it into a pipeline requires only executing `npm test` and honouring its exit status.

#### 6.6.2.2 Automated Test Triggers

The only trigger is a manual invocation of `npm test` from the repository root — by a developer, or by any external tool that chooses to call it. Success is read from the process exit status, which the README documents per shell because the runner itself prints no verdict other than its summary: `echo $?` on macOS and Linux, `echo %ERRORLEVEL%` in cmd, `$LASTEXITCODE` in PowerShell (`README.md:131-149`). Nothing in the repository triggers the suite on commit, on push, on a schedule, or on a dependency change.

| Trigger | Present | Notes |
| --- | --- | --- |
| Manual `npm test` | Yes | The documented and only route (`README.md:115-151`) |
| Pre-commit or pre-push hook | No | No hook manager, no custom hooks |
| Push or pull-request pipeline | No | No CI configuration |
| Scheduled or dependency-triggered run | No | No dependencies to watch; no scheduler |

#### 6.6.2.3 Parallel Test Execution

The suite is a single file, and its top-level tests run one at a time — the `node:test` default, which the file states it depends on because tests that override process-wide built-ins would otherwise race (`test/server.test.js:13-15`). No `concurrency` option is set anywhere, no `--test-concurrency` flag is passed, and no test is marked `{ concurrency: true }`. Should a second test file be added, `node --test` would run files in parallel by default, and the existing file is safe under that arrangement because every connection is loopback on an OS-assigned port and no test touches a fixed path, port or shared file.

| Parallelism axis | Behaviour | Consequence |
| --- | --- | --- |
| Tests within the file | Sequential (runner default) | Process-wide spies are safe; each test's overrides are undone before the next starts |
| Test files | One file only | No cross-file scheduling today |
| Suite versus other work on the host | Independent | Binds only ephemeral loopback ports, so it runs beside a live `npm start` on port 3000 |

#### 6.6.2.4 Test Reporting Requirements

Reporting is whatever `node:test` prints: a TAP-style record per test with its name, status, per-test duration, and a closing summary of `tests`, `pass`, `fail`, `cancelled`, `skipped`, `todo` and total duration. The documented acceptance signal is the summary triple `tests 20`, `pass 20`, `fail 0` with exit status 0 (`README.md:128-131`). No JUnit/XML artifact, coverage upload, HTML report, dashboard or notification is produced by any script.

| Report element | Produced | Source |
| --- | --- | --- |
| Per-test status and duration | Yes | `node:test` default reporter |
| Summary counts and total duration | Yes | `node:test` default reporter |
| Machine-readable artifact | No | No reporter flag, no `--test-reporter` usage |
| Coverage table | On demand only | `node --test --experimental-test-coverage test/server.test.js` |

Because the summary prefix differs by Node version (`ℹ` in a terminal, `#` when piped on Node.js 20 and 22; always `ℹ` from Node.js 23 on), any consumer that parses the summary must tolerate both, as `README.md:128-130` warns. Exit status, not text, is the reliable signal.

#### 6.6.2.5 Failed Test Handling

A failing assertion fails its test, which makes the run exit non-zero; the failure message names the request through the optional label rather than only a line. Failures are designed to be diagnosable without re-running: `assertText` prints the expected and received body as JSON, `spawnServer`'s `waitForStdout` includes the child's exit code, stdout and stderr in its rejection, and `keepAliveRequests` names the specific target whose response never completed (`test/server.test.js:573-603`, `856-864`).

| Failure mode | Handling | Where |
| --- | --- | --- |
| Assertion failure | Test fails, run exits non-zero, message carries the request label | `assertText`, `assertHead`, `assertRawText` |
| Hung exchange | Socket idle timeout (5 s) destroys the socket and rejects the exchange | `IO_TIMEOUT_MS`, every client helper |
| Hung test | Per-test timeout (10 s) cancels the test | `IN_PROCESS_TEST`, `LIFECYCLE_TEST` |
| Child process exits early | Wait rejects with exit code, stdout and stderr | `waitForStdout` |
| Cleanup failure | All remaining steps still run; failures aggregate into one `AggregateError` | `runCleanup` |

A cleanup step does not inherit the test's timeout, which is why each step carries its own 10-second deadline, and the registry uses one `t.after` hook per test because `node:test` skips a test's later `after` hooks once one fails — a per-resource hook could otherwise leave a spawned child or an open server behind (`test/server.test.js:77-96`). A leaked child would then hold the run open rather than fail it.

#### 6.6.2.6 Flaky Test Management

There is no retry count, no quarantine list and no rerun-on-failure logic anywhere: a failure is a failure. Flakiness is instead engineered out, and the commit history shows that being done as deliberate work — `a19b1d9 test/server.test.js: release every test resource in t.after and bound every wait`, `88c42ab … reject truncated raw heads, cover committed destroy paths and harden the port holder`, and `7be452c test/server.test.js: drop T14 stderr-empty check that host NODE_OPTIONS warnings could break` are all flake-elimination commits rather than feature commits. The techniques they introduced are the standing policy for new tests.

| Flake source | Mitigation in the suite |
| --- | --- |
| Port collisions | Every port is OS-assigned; the suite never binds 3000; `holdPort` binds the same unspecified address the service does |
| DNS and address ordering | Only literal `127.0.0.1`, never `localhost` |
| Unbounded waits | 5 s socket idle timeouts, 10 s per-test timeouts, 10 s cleanup deadlines |
| Environment noise | No assertion on unrelated stderr; `env` is merged over `process.env` rather than replacing it |
| Shared state between tests | One server per test, `agent: false` per request, spies restored in `finally` and `onCleanup` |

Two residual timing sensitivities remain and should be watched. T17's half-open CONNECT probe drives a real socket through a 20 ms trickle interval, a 2-second close deadline and the listener's 5-second lifetime cap, so it is the most timing-dependent test in the suite. And the 5-second lifetime cap itself is exercised but not asserted on timing; the project records that as an open risk with a manual `nc`-based check as the interim control (`blitzy/documentation/Project Guide.md`, §2.2, §6 risk 5).


### 6.6.3 Quality Metrics

The quality metrics that govern this system are count-based and binary — every test passes, the process exits 0, the lockfile is unchanged — rather than threshold-based. Coverage is measured and reported but not enforced, and no performance threshold exists in executable form.

#### 6.6.3.1 Code Coverage Targets

No coverage target is defined, enforced or documented as a requirement. The `test` script omits any coverage flag, so a normal `npm test` run reports no coverage, and the project's success-metrics table lists the line-coverage row as "No formal target" beside its measured value (`blitzy/documentation/Project Guide.md`, §8). Coverage is obtainable on demand with the built-in instrumenter.

| Metric | Current | Target |
| --- | --- | --- |
| `src/server.js` line coverage | 97.26% | No formal target |
| `src/server.js` branch coverage | 92.86% | No formal target |
| `src/server.js` function coverage | 82.35% | No formal target |
| Suite-wide (all files) | 93.66% lines / 87.14% branches | Not tracked |

The uninstrumented remainder is a structural property of the design, not untested behaviour: `parsePort` and `start()` (`src/server.js:307-357`, uncovered lines `309-310`, `313-314`, `341-342`, `346-348`, `355`) execute only inside the spawned children of T14–T16, which the instrumenter does not follow. If a coverage gate is later introduced, it should either exclude those functions or add in-process tests that call them directly; a blanket line threshold would otherwise report a regression for code that is covered end-to-end through the child process.

#### 6.6.3.2 Test Success Rate Requirements

The requirement is implicitly absolute: a passing run is defined as `tests 20`, `pass 20`, `fail 0` with exit status 0 (`README.md:128-131`), so any failure blocks a release claim. Results on record, all from `npm test`:

| Platform / runtime | Result | Date or source |
| --- | --- | --- |
| macOS arm64, Node.js 20.20.2 / npm 10.8.2 | 20 / 20, exit 0, 0.97 s | `blitzy/documentation/Project Guide.md`, §3 |
| macOS, Node.js 22.23.3 | 20 / 20, exit 0 | `blitzy/documentation/Project Guide.md`, §3 |
| Node.js 22.23.5 | 20 / 20, exit 0, 845 ms | Observed in this revision |
| Windows 10/11 (cmd, PowerShell) | Never run | Open high-priority task |
| Linux | Never run | Open high-priority task |

Zero open defects is tracked as a further success metric alongside the test result (`blitzy/documentation/Project Guide.md`, §8). The unrun Windows and Linux rows are the one place where the success-rate claim is weaker than the test count suggests, and the project records them as such.

#### 6.6.3.3 Performance Test Thresholds

No performance threshold is asserted by any executable test. The suite's timings are liveness bounds that turn a stall into a failure, not budgets: a 5-second idle timeout on every client socket, a 10-second per-test timeout, and a 10-second deadline per cleanup step. Nothing measures throughput, latency or memory, and no regression harness compares a run against a baseline.

| Metric | Observed value | Threshold enforced |
| --- | --- | --- |
| Suite wall-clock duration | 0.85–0.97 s for 20 tests | None (10 s per test) |
| Requests served in a manual load probe | 1.63 million, zero errors | None |
| Resident memory under 128 MiB–4 GiB bodies | Plateau at about 136 MiB | None |
| File descriptors after load | Returned to baseline | None |
| Rejected CONNECT socket lifetime | About 5.0 s | Not asserted |

Those figures come from manual validation recorded in `blitzy/documentation/Project Guide.md` §4 and are informative rather than contractual. Turning any of them into a threshold would require the load generator and stable host that do not currently exist in the repository.

#### 6.6.3.4 Quality Gates

The gates that exist are commands a developer runs, documented as a checklist in the project's development guide and command reference (`blitzy/documentation/Project Guide.md`, §9 and Appendix A). None is enforced by automation, so each depends on the person merging to run it.

| Gate | Command | Passing condition |
| --- | --- | --- |
| Syntax | `node --check src/server.js` and `node --check test/server.test.js` | Exit 0 for each, run separately because the flag reads only its first argument |
| Test suite | `npm test` | `tests 20`, `pass 20`, `fail 0`, exit 0 |
| Dependency-free install | `npm ci --offline --no-audit --no-fund` | Exit 0, no `node_modules` created |
| Lockfile reproducibility | `git diff --exit-code package-lock.json` | Exit 0 |
| Manifest shape | `npm pkg get engines.node type dependencies devDependencies` | `">=20"`, `"commonjs"`, `{}`, `{}` |
| Completion markers | Text search for `TODO`, `FIXME`, `XXX` | No matches in code or manifests |

Two further gates are manual by nature: the README's per-shell success criteria (curl, raw `nc`, browser) and the cross-platform run on Windows and Linux. The suite's own consistency requirement is the last quality gate of note — the necessarily identical `Content-Length` values and dry-run assertions mean a change to any response string or byte count fails the suite rather than silently redefining it.

#### 6.6.3.5 Documentation Requirements

The suite carries documentation obligations that are enforced by review and by the file's own conventions, not by a linter (no ESLint, Prettier or other static-analysis configuration exists in the repository).

| Documented artifact | Requirement | Example |
| --- | --- | --- |
| File header | State the suite's scope, ports, isolation and the sequencing the tests depend on | `test/server.test.js:3-20` |
| Helper JSDoc | Every helper carries a block comment with `@param` and `@returns` | `startServer`, `keepAliveExchange`, `assertServesWithPort` |
| Test name | `T<n>:` plus a sentence stating the guaranteed behaviour | `T9: any method other than GET on / returns 405 …` |
| Rationale comments | Explain why an assertion exists, not what it does | "a trim limited to ASCII whitespace … would greet all three" |
| Owned documentation | The README's Test section states the command and the expected summary | `README.md:115-151` |

Two conventions matter more than their formatting. Expected values are restated in the test rather than imported, so implementation and expectation cannot drift together (`test/server.test.js:17-19`); and each fixed response body has exactly one code literal, in the frozen `MESSAGES` object (`src/server.js:46-52`), with the header comment and JSDoc quoting it as documentation only — a deliberate divergence recorded in `blitzy/documentation/Project Guide.md` §5.2 row 5, and the reason a message change means updating the comment beside it.

#### 6.6.3.6 Security Testing Requirements

There is no authentication, authorization, session, secret or TLS surface to test, so security testing here targets the abuse paths a plain-text greeting service actually has: markup injection, log-based information disclosure, response spoofing after a failure, and tunnelling.

| Security property | Covering test | Assertion |
| --- | --- | --- |
| User input can never become markup | T10 | `<b>Ada</b>` echoed verbatim as `text/plain; charset=utf-8` with `nosniff` |
| Request data never reaches logs | T13, T20 | 12 error variants; each diagnostic compared exactly, then matched against `/zelda7f3k/i` and `/\?name=/` |
| Diagnostics survive hostile error objects | T20 | Throwing `code` and `stack` getters yield `error details unavailable`; a throwing `console.error` still yields the 500 |
| A committed response is never contradicted | T19 | Only the flushed 200 head is delivered, then the connection is destroyed — no trailing 500 |
| CONNECT never becomes a proxy tunnel | T17 | Raw 405 on `/`, raw 404 elsewhere, socket half-closed and bounded at 5 s |
| A request cannot crash the process | T13, T17, T19 | The server answers a later `GET /` on a new and on a kept-alive connection |

The privacy assertions are built to be non-vacuous: before asserting that a name never appears in the log, the test proves the thrown payload really carries that name in its message, `code`, stack frame and subclass name (`test/server.test.js:1173-1182`, `1306-1323`). Coverage of the log allowlist is exhaustive by construction — all eight built-in error labels, an allowlisted code, a prefixed code, a boxed string, a thrown string and a thrown object each get a variant, and each expects one literal diagnostic.

Four security concerns are deliberately untested and should be handled where the service is deployed: request bodies are drained without a size limit and bounded only by Node's 300-second `requestTimeout` (accepted as risk 6, to be capped by a fronting proxy); no rate limiting exists; TLS termination is out of scope; and because `listen()` binds every interface, the service is reachable from the local network (risk 3). The suite limits its own exposure by binding loopback only for in-process servers, and the port-in-use test deliberately holds a port on the unspecified address to reproduce the real collision.


### 6.6.4 Required Diagrams

Three diagrams describe the suite as it exists: how a run progresses, what the environment it builds at run time contains, and how test data moves from a literal expectation to a verdict.

#### 6.6.4.1 Test Execution Flow

A run is driven entirely by one command. Tests execute sequentially, each in its own setup–exercise–assert–cleanup cycle, and the process exit status is the single machine-readable verdict.

```mermaid
flowchart TD
    Start["npm test"] --> Runner["node --test test/server.test.js"]
    Runner --> Load["Load suite: requires, constants, 23 helpers"]
    Load --> More{"Top-level test left in T1-T20?"}
    More -- yes --> Setup["Setup: startServer, holdPort or spawnServer"]
    Setup --> Exercise["Exercise: request, rawRequest, keepAliveExchange or keepAliveRequests"]
    Exercise --> Assert{"Assertions hold?"}
    Assert -- yes --> Cleanup["Cleanup registry: steps newest-first, 10 s deadline each"]
    Assert -- no --> Record["Record failure with its request label"]
    Record --> Cleanup
    Cleanup --> More
    More -- no --> Summary["Reporter summary: tests, pass, fail, duration"]
    Summary --> Verdict{"fail count zero?"}
    Verdict -- yes --> Zero["Exit status 0"]
    Verdict -- no --> One["Exit status 1"]
```

Two bounds shape the flow. Every client socket carries a 5-second idle timeout and every test a 10-second timeout, so a stalled exchange fails instead of hanging; and cleanup always runs, because each test's single `t.after` hook drives a registry that finishes all steps before reporting failures (`test/server.test.js:88-129`).

#### 6.6.4.2 Test Environment Architecture

The suite builds three processes-worth of environment from nothing: the runner and an in-process server, a spawned copy of the real entry point for lifecycle tests, and a temporary port holder for collision tests. All traffic stays on loopback, on ports the OS assigns.

```mermaid
flowchart LR
    subgraph HostProcess["node --test process"]
        Runner["node:test runner<br/>sequential top-level tests"]
        Helpers["Helpers: cleanup registry,<br/>request, raw clients"]
        InProc["In-process server<br/>createServer with greet injection"]
        Spies["Built-in spies: console.error,<br/>ServerResponse.writeHead,<br/>net.Socket.end, STATUS_CODES"]
        Runner --> Helpers
        Helpers --> InProc
        Spies -. "temporary patch" .-> InProc
    end
    subgraph ChildProcess["Spawned child"]
        Entry["node src/server.js<br/>PORT merged over process.env"]
    end
    subgraph PortAuthority["Port authority"]
        Hold["holdPort, findFreePort<br/>OS-assigned ephemeral port"]
    end
    Clients["Client sockets<br/>node:http agent:false, node:net raw"]
    Helpers --> Clients
    Clients -->|"127.0.0.1:ephemeral"| InProc
    Clients -->|"127.0.0.1:ephemeral"| Entry
    Hold -. "occupied to force EADDRINUSE" .-> Entry
    InProc --> Loopback["Loopback only:<br/>no DNS, no network, no port 3000"]
    Entry --> Loopback
```

Nothing outside that box is required to run the suite — no database, no container, no credential, no route. The single external fact it depends on is Node.js 20 or later, which also fixes the reporter format and the `node:test` behaviour the tests assume.

#### 6.6.4.3 Test Data Flow

Test data never leaves the test file. Expectations are literals beside the request that triggers them, and the response is compared against those literals byte for byte; fault-injection data flows the other way, from a factory inside a test through the production seam and back out through the console spy.

```mermaid
flowchart TD
    Cases["Inline case tables:<br/>target, expected body, expected byte length"] --> Target["Request target<br/>percent-encoded, ASCII-only file"]
    Target --> Route["splitTarget and routing<br/>404 then 405 then 400 then 200"]
    Route --> Greet["greet raw name<br/>trim, code-point limit, echo"]
    Greet --> Bytes["UTF-8 body plus Content-Type,<br/>nosniff and byte-count Content-Length"]
    Bytes --> Socket["Bytes on the loopback socket"]
    Socket --> Helpers["assertText, assertHead, assertRawText"]
    Cases --> Helpers
    Helpers --> Verdict["Pass, or fail naming the request"]
    Factory["Failure factories:<br/>leakyGreet, variantGreet, unreadable errors"] -. "injected through createServer" .-> Route
    Factory -.-> Spy["console.error spy"]
    Spy --> Privacy["Privacy assertions:<br/>no name, no query string in diagnostics"]
```

The loop closes on the expectation side rather than the implementation side: because the expected bodies and lengths are written out in the test rather than imported from `src/server.js`, a change to any response string reaches the comparison as a failure instead of silently updating both sides (`test/server.test.js:17-19`).


### 6.6.5 References

- `test/server.test.js` — the entire automated suite: 20 top-level tests T1–T20 and 23 helpers spanning cleanup, in-process servers, HTTP and raw socket clients, process control and mock utilities.
- `src/server.js` — the system under test; also the source of the `createServer({ greet })` injection seam, the `req.method !== 'GET'` routing branch, the 50-code-point limit, and lines 307–357 (`parsePort`, `start()`) that the coverage instrument cannot reach in-process.
- `package.json` — the `test` script (`node --test test/server.test.js`), `engines.node >=20`, and the empty `dependencies` / `devDependencies` maps that establish the zero-dependency testing posture.
- `package-lock.json` — confirms the dependency tree is the root package alone, so no test framework, mock library or coverage package is installed.
- `README.md` — the Test section (command, expected `tests 20` / `pass 20` / `fail 0` summary, exit-status checks per shell, no-network requirements) and the Behaviour table the suite asserts row by row.
- `test/README.md` — a one-line placeholder (`# sub_1`), not a test file; noted so its presence is not mistaken for additional coverage.
- `test/main.py` — an unrelated Python `print_hi` sample, not collected by `node --test`.
- `submod.py` — an unrelated Python demo module at the repository root, with no test and no connection to the service.
- `blitzy/documentation/Project Guide.md` — recorded test results on Node.js 20.20.2 and 22.23.3, the coverage figures and their uninstrumented lines, the manual load and resource probes, the "No formal target" coverage row, the development-guide quality gates and command reference, the AAP divergences (§5.2 rows 2–3 concern the suite's helper signatures and extended cases), the cross-platform gap (§5.1), and risks 2, 5 and 6.
- `blitzy/documentation/` — the documentation-only branch holding the project guide; contains no executable code or test configuration.


# 7. User Interface Design

## 7.1 UI Applicability Determination

**No user interface required.**

`hello-service` defines no user interface in the sense a User Interface Design section normally documents: there is no markup, stylesheet, client-side script, component, view template, static asset, route beyond `/`, or build step that produces a browser application. The complete UI-relevant inventory of the repository is ten tracked files, of which one — `src/server.js` — produces output, and that output is a plain-text HTTP body. The determination rests on absence established by exhaustive search, not on omission.

| UI dimension assessed | Finding | Evidence |
| --- | --- | --- |
| Markup, stylesheets, client scripts | None. A search of the entire checkout for `*.html`, `*.htm`, `*.css`, `*.scss`, `*.sass`, `*.less`, `*.jsx`, `*.tsx`, `*.ts`, `*.vue`, `*.svelte`, `*.ejs`, `*.hbs`, `*.mustache`, `*.pug`, `*.svg`, `*.png`, `*.jpg`, `*.ico` and `*.woff*` returned zero files | Search of every tracked file |
| UI framework, component library, design system | None declared and none resolved. Both dependency maps are empty and the lockfile resolves only the root package | `package.json:10-11`, `package-lock.json:6-15` |
| View templating or static-file serving | None. Every body is a fixed literal in the frozen `MESSAGES` table or one string concatenation; no file is ever read from disk | `src/server.js:46-52`, `src/server.js:123`, `src/server.js:32` |
| Route surface available to a browser | One path. `path !== '/'` returns 404, and a request for `/index.html` is asserted to return `404 Not found.` | `src/server.js:260-267`, `test/server.test.js:1053-1074` |
| Content types a client can receive | One. Every generated response is `text/plain; charset=utf-8`; no content negotiation exists | `src/server.js:40`, `src/server.js:127-135` |
| Client-side state, cookies, sessions | None. No request header is read anywhere in the service; responses carry no `Set-Cookie` | `src/server.js:252-299` |
| Documented browser rendering | Verified once, in Chrome, as unstyled plain text; the same document states the service has "no UI beyond plain-text bodies" | `blitzy/documentation/Project Guide.md:134`, `:139` |

**What exists instead of a UI.** Two human-facing surfaces exist, and they are the whole of the presentation layer:

1. **A plain-text HTTP body, rendered by whatever generic client requests it.** A browser is only an HTTP client here: it sends `GET /` or `GET /?name=Ada` and displays the bytes it receives, because the only rendering instruction the service supplies is `Content-Type: text/plain; charset=utf-8` plus `X-Content-Type-Options: nosniff` (`src/server.js:40`, `:132`). The service has no knowledge of, and no branch for, the client that calls it.
2. **The operator console.** One stdout readiness line at start-up and a small set of stderr failure lines, described in `src/server.js:322-357` and verified by the lifecycle tests `T14`–`T16`.

```text
Listening on http://localhost:3000
```

Neither surface is a user interface in the architectural sense: no component tree, no view model, no client-side interaction model, no styling system, no asset pipeline. The sub-sections that follow therefore record the finding for each area the section prompt enumerates, and document the properties of the plain-text surface where a reader would otherwise expect UI detail.


## 7.2 Core UI Technologies Involved

The only technologies on the human-facing path are HTTP/1.1 and its `text/plain` media type; every technology a modern UI is built from is absent.

| UI technology category | Status in this repository | Basis |
| --- | --- | --- |
| Markup language (HTML/XHTML) | Absent; no document is ever constructed | Search returned zero `*.html`/`*.htm` files; bodies are literals at `src/server.js:46-52` |
| Styling (CSS, CSS-in-JS, preprocessors) | Absent; no stylesheet is served or referenced | Search returned zero `*.css`/`*.scss`/`*.sass`/`*.less` files |
| Client-side scripting (JS/TS, frameworks, bundlers) | Absent; no script is emitted, so nothing executes in a browser on the service's behalf | Zero `*.js`/`*.ts`/`*.jsx`/`*.tsx` outside `src/server.js` and `test/server.test.js`, both server-side Node modules |
| Component framework (React, Vue, Svelte, Angular) | Absent; both dependency maps are empty | `package.json:10-11`, `package-lock.json:6-15` |
| Server-side templating (EJS, Handlebars, Pug, JSX) | Absent; response bodies are fixed strings and one concatenation | `src/server.js:46-52`, `src/server.js:123` |
| Static asset delivery (images, icons, fonts, favicons) | Absent; a browser's automatic `GET /favicon.ico` receives `404 Not found.` | `src/server.js:263-267`; live probe |
| Design system, icon set, font family | Absent; no visual token of any kind exists | Search of every tracked file |
| Build/bundler toolchain (webpack, Vite, Rollup, Babel, `tsconfig.json`) | Absent; no build step exists and `npm start` runs the source file directly | `package.json:9` |

**Technologies that are involved.** Three, all of them protocol or runtime built-ins:

| Technology | Role on the human-facing path | Evidence |
| --- | --- | --- |
| HTTP/1.1 over TCP | Carries one `GET` request and one status line, header block and body per interaction; keep-alive reuses the connection for 5 seconds | `src/server.js:301-303`, `README.md:271-275` |
| IANA `text/plain` media type with `charset=utf-8` | Tells the client to render bytes as text and decode them as UTF-8, which is what makes an echoed name such as `Zo%C3%AB` display as `Zoë` | `src/server.js:40`, `README.md:203`, `test/server.test.js` T12 |
| `X-Content-Type-Options: nosniff` | Forbids a browser from reinterpreting the body as HTML, so markup inside a name is displayed literally | `src/server.js:132`, `blitzy/documentation/Project Guide.md:134` |

```text
Content-Type: text/plain; charset=utf-8
Content-Length: 13
X-Content-Type-Options: nosniff
```

Those three headers, plus the `Date`, `Connection` and `Keep-Alive` headers Node adds, are the complete header set a browser receives (`README.md:271-275`). There is no view layer technology to select, version, upgrade or maintain, and therefore no UI technology compatibility matrix: the presentation contract is fixed by the Node.js runtime declared in `package.json:8` and by the browser's own built-in plain-text renderer, neither of which the service configures.


## 7.3 UI Use Cases

Every human-facing use case is a read-only view of one plain-text response. There is no input capture, no navigation graph, no state, and no workflow that spans more than one request.

| ID | Actor and goal | Request | Visible outcome |
| --- | --- | --- | --- |
| UC-7-01 | Developer confirms the service is running by opening the root URL | `GET /` | `Hello, world!` rendered as text |
| UC-7-02 | Developer views a personalised greeting | `GET /?name=Ada` | `Hello, Ada!` rendered as text |
| UC-7-03 | Developer checks that surrounding whitespace is trimmed | `GET /?name=%20Ada%20` | `Hello, Ada!` |
| UC-7-04 | Developer checks the blank-name fallback | `GET /?name=` | `Hello, world!` |
| UC-7-05 | Developer probes the length limit and reads the rejection | `GET /?name=` + 51 characters | `400 Bad Request` with `Name must be 50 characters or fewer.` |
| UC-7-06 | Reviewer reaches a wrong path through a typo, stale bookmark or link | `GET /about`, `/index.html`, `/favicon.ico` | `404 Not Found` with `Not found.` |
| UC-7-07 | Reviewer confirms that markup in input is never rendered as markup | `GET /?name=%3Cb%3EAda%3C%2Fb%3E` | `Hello, <b>Ada</b>!` shown literally, no bold element |
| UC-7-08 | Operator confirms the process is listening and on which port | none; start-up | stdout line `Listening on http://localhost:<port>` |
| UC-7-09 | Operator reads the reason the process did not start | none; start-up failure | One stderr line: `Invalid PORT …`, `Port <port> is already in use. …` or `Could not start the server on port <port>: <message>` |

Evidence: `README.md:45-46`, `:151-264` for UC-7-01 to UC-7-06; `test/server.test.js` T10 and `blitzy/documentation/Project Guide.md:134` for UC-7-07; `src/server.js:322-357` and tests T14–T16 for UC-7-08 and UC-7-09.

**UI use cases that do not exist.** Each row is a use case the absence of a UI makes impossible, with the code fact that rules it out.

| Conventional UI use case | Status | Why it cannot exist here |
| --- | --- | --- |
| Form entry, submit, validation feedback in the page | Absent | No markup is sent, so no form, input or button can exist; validation runs server-side only and its feedback is an HTTP status plus one text line |
| Navigation, menus, breadcrumbs, multi-page flows | Absent | Exactly one path exists; every other path is 404, so no flow of two or more pages can be followed |
| Login, logout, account or profile screens | Absent | No authentication, no session, no cookie and no request header is read anywhere |
| Search, filter, sort, pagination | Absent | No collection is ever returned; the only variable input is one `name` value |
| Dashboards, charts, reports, tables | Absent | No HTML or JSON is produced, and no data is stored to report on |
| Upload, file attachment, file download | Absent | Request bodies are drained and discarded with `req.resume()`; no response is a file |
| Real-time updates, notifications, chat | Absent | No WebSocket or upgrade handling, no streaming response, no outbound call |
| Theme, language or layout preference | Absent | No preference is accepted, stored or applied; bodies are fixed English text |

The consequence for design review is that UC-7-01 to UC-7-09 are the complete inventory: nine use cases, seven of which are the same interaction — type a URL, read text — and two of which are console output rather than a rendered view.


## 7.4 UI / Backend Interaction Boundary

The boundary between "UI" and backend does not exist inside an application here: the two are the same 366-line module. The only boundary is the one between a generic HTTP client and the process, and it is a strict one — one request line, an optional query parameter in, a status code, six headers and a single-line body out.

| Boundary element | Client side (browser or `curl`) | Service side | Evidence |
| --- | --- | --- | --- |
| Request method | Browser sends `GET`; any other method on `/` and `CONNECT` never produce a view | `req.method !== 'GET'` → `405` with `Allow: GET`; `CONNECT` handled by `rejectConnect` | `src/server.js:271-275`, `:196-232` |
| Input channel | A single query parameter, typed into the address bar or a `curl` URL | `new URLSearchParams(query).get('name')` — first value, case-sensitive key, lenient UTF-8 decoding | `src/server.js:281` |
| Request headers | Sent by the browser but never consulted | No `req.headers` access anywhere in the service; no `Accept`, `Accept-Encoding`, `Cookie` or `User-Agent` branch | `src/server.js:252-299` |
| Request body | Has no meaning; the browser does not send one for `GET` | Drained and discarded chunk by chunk with `req.resume()` | `src/server.js:258` |
| Response body | The entire view | One of five fixed literals, or `'Hello, ' + name + '!'` | `src/server.js:46-52`, `:123` |
| Content negotiation | `Accept: text/html` is ignored | Response is always `text/plain; charset=utf-8` | `src/server.js:40`; live probe |
| Encoding contract | Browser decodes UTF-8, guaranteed not to sniff other types | `charset=utf-8` plus `X-Content-Type-Options: nosniff` | `src/server.js:127-135` |
| State carried across requests | None; a reload re-issues the same `GET` | No cookie, session, cache validator, `ETag`, `Last-Modified` or `Location` header is ever emitted | Header set at `src/server.js:186-193`, `:127-135`; live probe |
| Feedback channel for a rejected input | The status code and the body text, rendered exactly like a success | `400`, `404`, `405` and `500` bodies are plain text and carry no styled or navigable variant | `README.md:277-289` |

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser as generic text client
    participant S as hello-service src/server.js
    U->>B: types URL http://localhost:3000/?name=Ada
    B->>S: GET /?name=Ada HTTP/1.1
    S->>S: splitTarget then path is /
    S->>S: method is GET then greet Ada
    S-->>B: 200 OK, text/plain charset=utf-8, nosniff, Content-Length 11
    B-->>U: renders the bytes as plain text Hello, Ada!
    Note over B,S: The browser makes no further request the service answers, except /favicon.ico which returns 404
```

A real browser exchange, captured from a running instance, shows how thin the boundary is — the service answers a browser's full header set with the same six headers it gives `curl`:

```text
GET / HTTP/1.1            (Accept: text/html, Accept-Encoding: gzip,
                           User-Agent: Mozilla/5.0)
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 13
X-Content-Type-Options: nosniff
Date: Mon, 14 Dec 2026 14:17:56 GMT
Connection: keep-alive
Keep-Alive: timeout=5

Hello, world!
```

Three consequences follow for anyone integrating with or testing this surface. First, no behaviour can be varied from the client side beyond the `name` value and the method, because no other input is read. Second, error presentation is entirely the browser's business: a `404` and a `200` differ only by status line and body text, and every mainstream browser displays the body the same way (`blitzy/documentation/Project Guide.md:134`). Third, the absence of `Cache-Control`, `ETag` and `Last-Modified` means view freshness is whatever browser heuristics decide, and the absence of CORS headers means no third-party page can read this surface cross-origin (`1.3.2 Out-of-Scope`).


## 7.5 UI Schemas

No UI schema exists in the repository: there is no OpenAPI or Swagger document, no JSON Schema, no GraphQL SDL, no TypeScript declaration, no PropTypes declaration, no design-token file, no component contract and no state shape — verified by a search of the ten tracked files for each of those artefacts. Because nothing is rendered from a data structure, there is no view model to describe.

What a UI schema would otherwise document is instead fixed by two things: the response envelope every view arrives in, and the grammar of the single line it carries.

**Response envelope schema.**

| Element | Value | Constraint | Evidence |
| --- | --- | --- | --- |
| Status line | One of `200`, `400`, `404`, `405`, `500` for service-generated responses | `CONNECT` responses use the same codes written raw to the socket | `src/server.js:46-52`, `:186-193` |
| `Content-Type` | `text/plain; charset=utf-8`, constant | Never negotiated; `Accept` is never read | `src/server.js:40`, `:129` |
| `Content-Length` | Decimal byte count of the body the route selected | Computed with `Buffer.byteLength(body, 'utf8')`, not character count; retained on `HEAD` where no body is sent | `src/server.js:130-131`, `README.md:314-317` |
| `X-Content-Type-Options` | `nosniff`, constant | Present on every service-generated response | `src/server.js:132` |
| `Allow` | `GET` | Present only on `405` responses | `src/server.js:273`, `:213` |
| `Connection` | `keep-alive` or `close` | `close` on raw `CONNECT` responses and when the client asks; `keep-alive` otherwise, with `Keep-Alive: timeout=5` | `src/server.js:188`, `README.md:271-275` |

**Body grammar.** The body is always exactly one line with no trailing newline, and one of five fixed literals or one templated greeting:

```text
body        = greeting | nameTooLong | notFound | methodNotAllowed | serverError
greeting    = "Hello, world!"                    (name absent, blank, or whitespace-only)
            | "Hello, " name "!"                 (any other trimmed name)
constraints = codePoints(name) <= 50, no escaping, no Unicode normalisation
bytes       = 13 for the default greeting; 8 + UTF-8 byte length of name for a named greeting
```

| Body literal | Status | `Content-Length` | What a viewer sees |
| --- | --- | --- | --- |
| `Hello, world!` | `200` | `13` | The default greeting, also returned for a blank or whitespace-only name |
| `Hello, <name>!` | `200` | `8` + UTF-8 bytes of `name` | The personalised greeting, echoed exactly as sent apart from trimming |
| `Name must be 50 characters or fewer.` | `400` | `36` | The only input-validation message in the system |
| `Not found.` | `404` | `10` | Any path other than `/`, including `/favicon.ico` and `/index.html` |
| `Method not allowed.` | `405` | `19` | Any recognised method other than `GET` on `/`, `HEAD` and `CONNECT` included |
| `Something went wrong.` | `500` | `21` | The generic failure message; the connection is destroyed instead when it cannot be written |

Evidence for the table: the frozen `MESSAGES` object at `src/server.js:46-52`, the greeting composition at `src/server.js:109-124`, and the contract matrix at `README.md:277-289`.

**Input schema.** The view has exactly one input, and its schema is three rules rather than a structure:

| Input aspect | Rule | Evidence |
| --- | --- | --- |
| Parameter | `name`, first occurrence only, key matched case-sensitively; every other query parameter is ignored | `src/server.js:281`, `README.md:304-305` |
| Normalisation | Surrounding whitespace trimmed; interior whitespace kept; no Unicode normalisation | `src/server.js:110`, `README.md:298-303` |
| Validation | Accepted when 0–50 Unicode code points after trimming; blank falls back to the default greeting; longer is rejected with `400` | `src/server.js:112-121` |

**Encoding obligations.** The schema carries none: a name is never escaped or entity-encoded, because the renderer is told the payload is plain text and `nosniff` forbids reinterpretation. Test `T10` locks that in by asserting that `?name=%3Cb%3EAda%3C%2Fb%3E` yields the body `Hello, <b>Ada</b>!` with no markup interpreted (`test/server.test.js:1130`, `blitzy/documentation/Project Guide.md:134`).


## 7.6 Screens Required

**No screens are required.** The service has zero screens, zero layouts, zero components, zero modals, zero navigation regions and exactly one addressable view path. What a screens section would normally enumerate is replaced by the complete register of human-visible surfaces below; anything not listed does not exist.

| Surface | Trigger | What the human sees | Evidence |
| --- | --- | --- | --- |
| S-01 Default greeting view | `GET /` in any browser | A single line of plain text: `Hello, world!` | `src/server.js:112-114`, `README.md:165-173` |
| S-02 Personalised greeting view | `GET /?name=<value>` | A single line: `Hello, <name>!` | `src/server.js:123`, `README.md:175-183` |
| S-03 Rejection view | `GET /?name=<more than 50 code points>` | `400` status with the line `Name must be 50 characters or fewer.` | `src/server.js:119-121`, `README.md:211-222` |
| S-04 Not-found view | Any path other than `/`, including a browser's automatic `/favicon.ico` and `/index.html` | `404` status with the line `Not found.` | `src/server.js:263-267`, `test/server.test.js:1059` |
| S-05 Method view | Any method other than `GET` on `/`, reached through a tool rather than a browser | `405` status with `Allow: GET` and the line `Method not allowed.` | `src/server.js:271-275`, `README.md:250-264` |
| S-06 Failure view | An unexpected server-side error | `500` status with the line `Something went wrong.`, or a destroyed connection | `src/server.js:285-298` |
| C-01 Readiness line | Process start-up | `Listening on http://localhost:<port>` on stdout, exactly once | `src/server.js:354-356`, `test/server.test.js:709-746` |
| C-02 Start-up failure line | Invalid `PORT`, port in use, or bind failure | One stderr line naming the cause, then exit code 1 | `src/server.js:322-349` |
| C-03 Fault line | A handled request error | One stderr line with a stage label and an error-class label, never request data | `src/server.js:152-183`, `:221`, `:286` |

Three properties distinguish this register from a screen inventory. Every surface is a single response that completes immediately — there is no loading state, skeleton or partial render, because `send()` writes the head and the whole body in one call (`src/server.js:138-141`). The surfaces are unreachable from one another: S-01 and S-02 have no link, button or menu between them, so a human moves between views only by editing the URL or following an external link. And there is no error page distinct from a success page: S-03 to S-06 are the same plain-text rendering as S-01, differentiated only by status code and wording, which is why the documented verification could state that `/about` "returns 404" in a browser without describing any visual change (`blitzy/documentation/Project Guide.md:134`).


## 7.7 User Interactions

Every interaction a human can perform is the act of issuing one `GET`. There are no in-page controls to click, type into, focus, hover or drag, because the response contains no elements — so the interaction model is the browser's own address bar and reload control, plus whatever tool the human uses instead of a browser.

| Interaction | How the human performs it | Request issued | Visible result |
| --- | --- | --- | --- |
| Open the greeting | Types or pastes `http://localhost:3000/` | `GET /` | S-01: `Hello, world!` |
| Request a personalised greeting | Adds the query parameter to the URL | `GET /?name=Ada` | S-02: `Hello, Ada!` |
| Reload the view | Browser reload control or `F5` | Identical `GET` | Byte-identical response; no state advances, and the greeting never remembers a previous name |
| Move between views | Edits the URL, or follows a link in external documentation | `GET` to the new target | The new view, or S-04 if the path is not `/` |
| Navigate back or forward | Browser history controls | The stored `GET` is re-issued | The same response as the original visit, because nothing is cached server-side |
| Trigger input rejection | Submits a name longer than 50 code points | `GET /?name=<51+ characters>` | S-03: `400` with the rejection line; there is no inline field error, because there is no field |
| Probe the not-found surface | Requests an unknown path or a stale bookmark | `GET /about` | S-04: `404 Not found.` |
| Verify markup is inert | Puts markup in the name parameter | `GET /?name=%3Cb%3EAda%3C%2Fb%3E` | The literal text `Hello, <b>Ada</b>!`, no bold element |
| Consume the same view from a terminal | `curl http://localhost:3000/?name=Ada` | `GET` from `curl` | The same 11 bytes; the shell prompt appears on the same line because no body ends with a newline |
| Browser housekeeping | The browser fetches an icon without the human asking | `GET /favicon.ico` | `404`, so no icon is shown; the human sees only the absence of one |

Evidence: `README.md:45-46`, `:151-264`; the state-free behaviour of consecutive requests is asserted by test `T2` (`test/server.test.js:880`), the no-trailing-newline property by `README.md:156-157` and `src/server.js:45`, and the inert-markup behaviour by test `T10` (`test/server.test.js:1130`).

**Interaction classes that are absent.** Each is ruled out by a structural fact, not by preference:

| Interaction class | Status | Structural reason |
| --- | --- | --- |
| Click, tap, hover, focus, keyboard navigation within the page | Impossible | No element tree is delivered; the body is 11–36 bytes of text |
| Text entry, forms, submit buttons, client-side validation | Impossible | No markup and no script; validation exists only in `greet()` server-side |
| Async interaction (in-page fetch, polling, live update) | Impossible | No client script runs, and the response completes in a single `res.end` |
| Transitions, animation, loading indicators, progress | Impossible | Nothing to animate; the complete response arrives in one write (`src/server.js:138-141`) |
| File selection, drag-and-drop, clipboard, camera or geolocation access | Impossible | No browser API is invoked from this origin |
| Multi-step wizard or checkout-style flow | Impossible | One addressable path, no state carried between requests |
| Personalisation, preferences, theme switching | Impossible | The only accepted input is the `name` query parameter (`src/server.js:281`) |

The practical consequence is that user-experience defects in this system are contract defects: the interaction surface is small enough that `test/server.test.js` can assert every one of the ten interactions above at the byte level, and any change a human notices in a browser is a change to a status code, a header or one of five sentences.


## 7.8 Visual Design Considerations

No visual design system exists, and none can be expressed: the service supplies one rendering instruction (`text/plain; charset=utf-8`) and one rendering prohibition (`nosniff`), and every visual property below is therefore decided by the client. The project's own browser verification describes the outcome as "unstyled plain text" (`blitzy/documentation/Project Guide.md:134`).

| Visual concern | Status | Consequence for the rendered view |
| --- | --- | --- |
| Typography (font family, size, weight, line height) | None specified; no font asset is served | The browser's default plain-text presentation applies, at default weight and size |
| Colour, branding, logo, product identity | None; no colour value, image or identity asset exists anywhere | Default text and background colours; nothing identifies the service visually beyond the URL |
| Layout, grid, spacing, margins, alignment | None; no style is emitted | One short line of text at the client's default inset, wrapping only if the viewport forces it |
| Responsive behaviour, breakpoints, viewport declaration | Not applicable | No document exists to declare a viewport or a media query; the browser handles any narrow viewport itself |
| Icons, favicon, imagery | Absent; a browser's `GET /favicon.ico` returns `404 Not found.` | No icon appears in the tab or bookmark, and no image is ever rendered |
| Motion, transitions, animation | Absent | The response appears complete in a single write (`src/server.js:138-141`) |
| Theming, dark mode, high-contrast modes | Not controllable by the service | Whatever the client applies to plain text applies here |
| Error prominence | No visual hierarchy exists between outcomes | `400`, `404`, `405`, `500` and `200` render identically; only the sentence distinguishes them |
| Content copy | Five fixed sentences, sentence case, terminal punctuation: `Hello, world!`, `Hello, <name>!`, `Name must be 50 characters or fewer.`, `Not found.`, `Method not allowed.`, `Something went wrong.` | Wording is part of the contract and is asserted literally by the suite |
| Internationalisation | Fixed English copy, no locale selection | An echoed name is decoded and returned as UTF-8 with no normalisation, so non-Latin text displays as sent, subject to the client's own font coverage |

**Accessibility.** The characteristics that matter are inherited from plain text rather than designed: the body is exposed to assistive technology as text, so there is no image requiring a text alternative, no control requiring a label, and no focus order to author — and equally no heading structure, landmark region or skip link, which a document-based UI would need. Two decisions in the service do affect accessibility directly. The declared `charset=utf-8` means non-ASCII names decode and read correctly rather than as mojibake (`src/server.js:40`, `README.md:203`), and `X-Content-Type-Options: nosniff` prevents a name containing markup from being reinterpreted as active content, so the rendered text cannot be altered by another user's input (`src/server.js:132`, `blitzy/documentation/Project Guide.md:134`). Contrast, zoom behaviour and text scaling remain entirely the client's responsibility, because the service sets no colour, size or layout.

**Constraints on any future visual layer.** Two facts bound what a UI could be added without breaking the current contract. The response-header and body contract is asserted literally across the 20-case suite, so a content-type change or an HTML response would fail tests `T1`–`T13` rather than pass unnoticed, and `1.3.2 Out-of-Scope` records HTML output, static assets, templating and CORS as excluded capabilities. A visual layer would therefore be a new, separately routed surface, not a change to the existing one.


## 7.9 References

- `src/server.js` — the only implementation file; established `CONTENT_TYPE` `text/plain; charset=utf-8` (line 40), the frozen `MESSAGES` bodies (46-52), `greet()` trimming and 50-code-point rule (109-124), `textHeaders()` with byte-accurate `Content-Length` and `nosniff` (127-135), single-write `send()` (138-141), the header set of `rawResponse()` (186-193), `rejectConnect()` for `CONNECT` (196-232), the one-route `handleRequest()` with `req.resume()` body drain (252-299), and the start-up readiness and failure lines (322-357).
- `src/` — contained exactly one file, confirming no view, asset or client-script branch exists.
- `test/server.test.js` — established the asserted header contract (245, 266, 366), statelessness across requests (T2, 880), `404` for `/index.html` and other non-`/` paths (T8, 1053-1074), inert markup in a name (T10, 1130), and the readiness-line assertions (709-746).
- `test/` — contained the suite plus two non-service placeholders, confirming no UI, browser or end-to-end UI test exists.
- `README.md` — supplied the documented human-facing behaviour: browser guidance (45-46), example requests and their rendered output (151-264), the no-trailing-newline note (156-157), the `charset` effect on `Zoë` (203), the twelve-row request/status/header/body matrix (277-289), name rules including the inert-markup example (296-307), and `HEAD` semantics (314-317).
- `blitzy/documentation/Project Guide.md` — recorded the only browser verification (`/` and `?name=Ada` as unstyled plain text, markup shown literally, `/about` returning 404, no console errors) at line 134 and the statement that the service has "no UI beyond plain-text bodies" at line 139.
- `blitzy/documentation/` — contained only the project guide, confirming no design artefacts, mockups or screen specifications are checked in.
- `package.json` — established empty `dependencies` and `devDependencies` (10-11), `type: commonjs`, `engines.node >=20`, and the two scripts `start` and `test`, ruling out any UI framework or build step.
- `package-lock.json` — `lockfileVersion` 3 with only the root package entry, confirming nothing is resolved for the browser.

Cross-referenced specification sections (not repository files): `1.3 Scope`, whose out-of-scope table already records HTML output, static assets, templating and CORS as excluded, and `3.2 Frameworks & Libraries`, which records serialization and templating as deliberately absent.

No web sources were used for this section; every statement rests on the repository files above and on live probes of the service running from this checkout.


# 8. Infrastructure

## 8.1 Infrastructure Applicability Determination

**Detailed Infrastructure Architecture is not applicable for this system.**

hello-service is a standalone, stateless Node.js process with no build step, no dependencies, no managed service, no datastore and no outbound connection. Its deployment unit is a single operating-system process started by one command (`npm start` → `node src/server.js`, `package.json:9`), and the only infrastructure requirement is a Node.js 20+ runtime on a host (`README.md:8-14`). The repository holds exactly ten tracked files — `README.md`, `package.json`, `package-lock.json`, `src/server.js`, `test/server.test.js`, `blitzy/documentation/Project Guide.md`, `submod.py`, `SubMod121426`, `test/README.md` and `test/main.py` — and none of them describes or configures infrastructure:

| Infrastructure artifact class | Present in the repository | Evidence |
| --- | --- | --- |
| Container definition (`Dockerfile`, `.dockerignore`, Compose file) | No | Whole-tree filename scan; no `*.yml`/`*.yaml` file exists anywhere |
| Orchestration manifest (Kubernetes, Helm, Nomad, ECS task definition) | No | No manifest of any kind; `Kubernetes` and `Helm` match no file |
| Infrastructure as code (Terraform, CloudFormation, Pulumi, CDK) | No | No `*.tf`, `*.template` or CDK project; `Terraform` matches no file |
| Pipeline descriptor (GitHub Actions, GitLab CI, Jenkins, CircleCI) | No | No `.github/` directory, no `.gitlab-ci.yml`, no `Jenkinsfile` |
| Process supervisor or service descriptor (systemd unit, Procfile, Supervisord) | No | Ten tracked files; none is a service descriptor |
| Cloud provider SDK, credential or endpoint reference | No | `src/server.js:32` imports only `node:http`; the file contains no `https`, `http.request`, `net.connect` or `fs.` reference |
| Artefact registry, image tag or release automation | No | `"private": true` (`package.json:5`) forbids publishing; `git tag -l` returns nothing |

The absence is a design property, not an omission. The service holds no state between requests, writes nothing to disk, opens no outbound socket and reads one environment variable (`PORT`), so there is no infrastructure surface for a deployment platform to manage — the process either is running on a host or is not. `blitzy/documentation/Project Guide.md:251` states the same conclusion as production readiness: "ready for its intended use as a local, single-user service started with `npm start`".

**Table 8.1-1 — How each requested infrastructure area applies**

| Requested area | Status for this system | What is documented instead | Where |
| --- | --- | --- | --- |
| Deployment environment | Applicable, minimal — one host, one process | Environment type, resource footprint, compliance posture | 8.2 |
| Environment management | Applicable, manual — one variable, no IaC | Configuration surface, promotion checklist, recovery | 8.3 |
| Cloud services | Not applicable — no cloud API, SDK or managed service is consumed | The host cost model a cloud VM would represent | 8.4, 8.10 |
| Containerization | Not applicable — no image or container runtime is defined | Container-readiness properties if an image is ever added | 8.5 |
| Orchestration | Not applicable — no cluster, scheduler or autoscaler input | Independent-process scale-out model | 8.6 |
| CI/CD pipeline | Not applicable as configured; the gates a pipeline would run are documented and executable | Build gates, deployment steps, rollback, validation | 8.7 |
| Infrastructure monitoring | Not applicable as a platform; host-level observation only | Resource, performance, cost, security and audit view | 8.8, cross-referenced to 6.5 |
| Resource sizing and cost | Applicable, measured | Measured footprint, sizing guidelines, list-price anchors | 8.10 |

Sections 3.6 (development and deployment tooling) and 6.5 (monitoring and observability) already establish the absent tooling and signal surface in detail; this section is the authoritative reference for the environment, build, distribution and operating-cost view, and does not repeat their inventories.


## 8.2 Target Environment Assessment

### 8.2.1 Environment Type

The system targets a **single-host, on-premises or self-managed compute environment**: one operating-system process listening on one TCP port, with no cloud-provider API in its request or start-up path. Nothing in the tree distinguishes a laptop from a server, because the process consumes only `PORT` (`src/server.js:323`) and binds the host's network stack directly (`src/server.js:354-356`). The two environments that actually matter are:

| Environment | Character | What the repository provides for it | Evidence |
| --- | --- | --- | --- |
| Developer workstation | Interactive, short-lived, attended | `npm install`, `npm start`, `npm test`, per-shell `PORT` forms | `README.md:22-149`; `blitzy/documentation/Project Guide.md:262-318` |
| Long-lived self-managed host | Unattended, one process, operator-managed | The same start command, plus backgrounding with output captured to a file | `blitzy/documentation/Project Guide.md:318` |

There is no cloud-managed environment, no serverless runtime, no hybrid or multi-cloud topology, and no environment-specific configuration beyond `PORT`. The recorded verification covers macOS arm64 only (`blitzy/documentation/Project Guide.md:100`, `:258`); Windows 10/11 and Linux remain unexecuted and are carried as an open item with a Medium-severity risk (`Project Guide.md:42`, `:193`). The runtime baseline is Node.js 20 or later as declared (`package.json:8`); versions exercised are 20.20.2 and 22.23.3 (`Project Guide.md:393`, `:109`), and 22.23.5 with npm 11.21.3 in the checkout this specification documents.

### 8.2.2 Geographic Distribution

No geographic distribution requirement exists, and none is supported by the software. The process keeps no replica, no session, no cache and no shared datastore, so it has no state to synchronise between regions and no locality constraint on where a request is answered. Where more than one instance runs, they are wholly independent and share only the source revision they were started from.

**Table 8.2-1 — Distribution properties**

| Property | Value | Consequence |
| --- | --- | --- |
| Instances per deployment | One process per port; any number of independent processes on distinct ports | Multi-instance placement is the operator's choice, not a system feature |
| Shared state between instances | None — module scope holds only constants, frozen tables and functions (`src/server.js:28-29`) | Any instance can answer any request; no sticky sessions |
| Replication or failover | None in the repository; a stopped process is a complete outage until restarted | Availability must come from the host or an upstream load balancer |
| Data residency | No data is persisted or transmitted (`src/server.js:32` is the only import; no filesystem write exists) | No regional storage obligation originates in the code |
| Latency and locality | No caching tier, no origin pull, no CDN integration | Placement only needs to be near callers |

### 8.2.3 Resource Requirements

The footprint is small and stable, and it has been measured rather than assumed. Values below come from the process started with `PORT=0 node src/server.js` on Node.js 22.23.5 in the checkout this specification documents, plus the recorded runtime validation in `blitzy/documentation/Project Guide.md:125-139`.

**Table 8.2-2 — Measured and documented resource footprint**

| Resource | Requirement | Basis |
| --- | --- | --- |
| CPU | One core suffices; a second core gives headroom for Node's internal thread pool | One event loop serves every request synchronously (`src/server.js:252-299`); 5,000 sequential requests completed in 0.81 s (~6,150 req/s) from a single client |
| Memory | 46 MiB resident when idle; 58 MiB after 5,000 connections; ~136 MiB plateau under multi-gigabyte uploads | `ps` RSS of a freshly started process (47,392 KiB) and after the load run (59,864 KiB); `Project Guide.md:136`, `:197` |
| Threads and descriptors | 7 OS threads and 22 open descriptors at idle; one descriptor per live connection, returning to baseline | `ps -o nlwp` and `/proc/<pid>/fd` on the idle process; `Project Guide.md:136` |
| Storage | ~15 KB of service files: `src/server.js` 14,805 B, `package.json` 376 B, `package-lock.json` 269 B; plus the Node.js installation | Byte sizes of the runtime files; the service writes no file of its own |
| Network | One inbound TCP port, all interfaces, no outbound traffic | `server.listen(port)` with no host argument (`src/server.js:351-356`); `README.md:48-49`; no outbound call in `src/server.js` |
| Install-time network | None — `npm ci --offline` resolves nothing and creates no `node_modules` | Verified in this checkout: exit 0, no `node_modules`, `package-lock.json` unchanged |

Three sizing notes follow from the measurements. Resident memory is dominated by the Node.js runtime itself, not by request handling, so per-instance memory does not grow with connection count after warm-up. The partition between CPU and memory is unusual in one direction only: request bodies are drained chunk by chunk without buffering (`src/server.js:258`), which is why 4 GiB uploads raise memory to a ~136 MiB plateau rather than to the upload size (`Project Guide.md:136`). Descriptor count, not CPU, is the resource that scales with concurrency, because each keep-alive connection holds one until the 5 s idle timeout closes it (`README.md:271-275`).

### 8.2.4 Compliance and Regulatory Requirements

No regulatory obligation is implemented by, or encoded in, the service. The applicable facts an assessor needs are these:

| Compliance dimension | Position | Evidence |
| --- | --- | --- |
| Personal data stored | None. The greeted name is echoed in the response and never retained | `README.md:324-325`; `src/server.js:28-29`, `:281-284` |
| Personal data logged | None. Fault lines carry only a class label, an allow-listed code and a stage literal | `src/server.js:152-183`, `:221`, `:286` |
| Credentials or secrets | None held, read or transmitted; the only environment read is `PORT` | `src/server.js:323` |
| Audit trail | None emitted; no access log exists | No success-path output anywhere in `src/server.js` |
| Transport protection | None in-process. Plain HTTP/1.1 only, so TLS must terminate upstream | `README.md:268-275`; no `https` reference in `src/server.js` |
| Retention and deletion | Nothing to retain or delete; a restart leaves no trace of prior traffic | Statelessness statement at `src/server.js:28-29` |

Consequently no data-protection control, encryption-at-rest requirement, residency rule or record-keeping obligation originates inside this system. Any regime that applies to a deployment — access logging for audit, TLS for confidentiality, authentication for access control — must be satisfied by components outside the repository: a TLS-terminating reverse proxy in front of the port, and an upstream access log, which is also the only route to request-level reporting (`blitzy/documentation/Project Guide.md:198`; section 6.4 records the security architecture). The one design-borne compliance property worth stating explicitly is the deliberate absence of a request log: the service cannot leak traffic content into logs because it emits nothing on the success path.


## 8.3 Environment Management

### 8.3.1 Infrastructure as Code Approach

No infrastructure as code exists, and none is warranted at this scale: the entire provisioning surface is one runtime installation plus four files copied from version control. The reproducible provisioning sequence below is the documented equivalent, and each step has an exact expected outcome that makes it checkable.

| Provisioning step | Command | Expected outcome |
| --- | --- | --- |
| Install runtime | Host package manager or official Node.js distribution | `node --version` reports 20 or later; 22 or 24 LTS preferred |
| Obtain source | `git clone` of the repository at the release commit | Ten tracked files at the agreed revision |
| Confirm manifest | `npm ci --offline --no-audit --no-fund` | Exit 0 in ~0.2 s, no `node_modules`, lockfile unchanged |
| Verify before start (optional) | `node --check src/server.js` then `npm test` | Syntax clean; `tests 20`, `pass 20`, `fail 0` |
| Start | `npm start` or `PORT=<port> node src/server.js` | One line: `Listening on http://localhost:<port>` |

`engines.node: ">=20"` (`package.json:8`) is advisory only: the repository contains no `.npmrc` and no `engine-strict` setting, so npm does not refuse to install or run on an older runtime. The version requirement is therefore enforced by the operator's image or host build, or by the failure of code paths that need Node 20 — not by the manifest.

### 8.3.2 Configuration Management Strategy

Configuration is a single environment variable, read once at start-up and never re-read. There is no configuration file, no secret store, no feature flag and no reload signal, so a configuration change is a restart.

**Table 8.3-1 — Complete configuration surface**

| Variable | Default | Accepted values | Effect |
| --- | --- | --- | --- |
| `PORT` | `3000` | Digits only, 0–65535, surrounding whitespace trimmed; `0` asks the OS for a port | The listening port; an invalid value prints `Invalid PORT "<value>": expected a whole number from 0 to 65535.` and exits 1 |

The variable is read at `src/server.js:323`, parsed by `parsePort` (`src/server.js:307-319`) and used once at `src/server.js:354-356`. Three consequences matter operationally: a blank or unset value silently means 3000, so an export that failed to apply is invisible except in the readiness line; `PORT=0` is the safe choice for any host that runs several instances, because the OS assigns a free port and the readiness line reports it; and the value cannot be changed without restarting the process, because nothing re-reads `process.env` after `start()`. The documented per-shell forms — `PORT=4000 npm start`, `set "PORT=4000" && npm start`, `$env:PORT = "4000"; npm start` (`README.md:56-81`) — exist because the quoting differs; the cmd form traps a trailing space in the value if the quotes are omitted, and the parser's trim (`src/server.js:311`) exists to absorb exactly that mistake.

For scripted installs, `CI=true` is the documented setting to keep npm non-interactive (`blitzy/documentation/Project Guide.md:271`); it affects only npm, never the service.

### 8.3.3 Environment Promotion Strategy

No development/staging/production separation is defined in the repository, and no configuration distinguishes one environment from another — two instances of the same revision differ only in `PORT`. The promotion path the project documents is therefore organizational: verify on a workstation, obtain sign-off on the recorded divergences, merge to the main branch, then start the process from that commit on the target host (`blitzy/documentation/Project Guide.md:84`, `:239`).

**Figure 8.3-1 — The only promotion path the project defines, with its gates**

```mermaid
flowchart LR
    subgraph Dev["Stage 1: developer workstation (verified: macOS arm64)"]
        Work["Edit src/server.js or tests"]
        Gates["npm ci --offline<br/>git diff --exit-code package-lock.json<br/>node --check per file<br/>npm test = 20/20"]
    end
    subgraph Review["Stage 2: review and sign-off"]
        Signoff["Accept divergences<br/>2.0 h recorded task"]
        Merge["Merge to main<br/>release identity is the commit SHA"]
    end
    subgraph Target["Stage 3: target host (self-managed)"]
        Deploy["npm ci --offline then npm start"]
        Validate["Probe GET / for 200 with Content-Length 13<br/>and body Hello, world!"]
    end
    Work --> Gates
    Gates --> Signoff
    Signoff --> Merge
    Merge --> Deploy
    Deploy --> Validate
    Validate -->|"mismatch: roll back to previous commit"| Deploy
```

*What it establishes:* promotion is a human checklist over one branch, not a pipeline with environments. A staging stage exists only if an operator chooses to run a second process on another port; the software offers no environment name, no banner and no configuration guard that would prevent a client or probe from being pointed at the wrong instance.

### 8.3.4 Backup and Disaster Recovery

There is no system state to back up. The process writes no file, holds nothing between requests and opens no datastore (`src/server.js:28-29`, `:32`), so its recovery point objective for application data is trivially zero and the only asset requiring backup is the source revision itself.

**Table 8.3-2 — Recovery objectives and procedure**

| Scenario | Recovery objective | Procedure |
| --- | --- | --- |
| Process stopped or crashed | RTO: the time to reach readiness — 24–29 ms measured in this checkout | Run `npm start` (or the operator's start command), then confirm the readiness line and a `200` for `GET /` |
| Host lost or rebuilt | RTO: one host provision plus the start above | Re-clone the repository at the release commit, install Node.js 20+, start the process |
| Port conflict after restart | RTO: one configuration change plus a restart | Identify the holder with `lsof -i :<port>`, stop it or set another `PORT` (`README.md:329-337`) |
| Runtime missing or too old | RTO: one package install | Install Node.js 20+ and re-run the start command (`Project Guide.md:348`) |
| Source history lost | RPO: zero while a git remote exists | The repository's branches and remote hold the only copy; no build artefact needs preserving |

Two recovery facts deserve emphasis because they bound any DR claim. First, start-up is fast enough that restart-based recovery is the correct strategy — the work before the readiness line is `parsePort` and the bind, measured at 24–29 ms from spawn to line in this checkout — so a warm spare instance buys little over a fast restart. Second, nothing restarts a failed process: no supervisor, service descriptor or restart policy exists in the repository, so a crash stays a crash until a human or a host-level supervisor acts. Any unattended deployment must supply that supervision outside the tree, and must also capture the two output streams itself, since nothing ships or rotates them (`Project Guide.md:318`, section 6.5).


## 8.4 Cloud Services

**The system does not use cloud services.**

No provider is consumed at run time, at start-up or at build time. `src/server.js` imports only `node:http` (`src/server.js:32`); the manifest declares empty `dependencies` and `devDependencies` (`package.json:10-11`); the lockfile resolves nothing beyond the root package (`package-lock.json:6-15`); and no credential, endpoint, region, account identifier or provider SDK object appears in any tracked file. No provider name (`aws`, `azure`, `gcp`, `CloudFormation`, `serverless`) occurs in the source, manifest, lockfile or README; the single case-insensitive match in the tree is the ordinary word "draws" in the project guide's prose (`blitzy/documentation/Project Guide.md:180`). There is also no outbound socket anywhere: the file contains no `http.request`, `https` or `net.connect` reference, so the process could not call a cloud API even if configuration allowed it.

**Table 8.4-1 — Cloud capabilities and who supplies them**

| Capability | Required by the service | Supplied instead by |
| --- | --- | --- |
| Compute | Yes — one process | The host the operator chooses, up to and including a cloud virtual machine |
| Managed database, cache or queue | No | Nothing; the service is stateless and stores nothing |
| Secret manager or key service | No | Nothing; no secret exists and `PORT` is the only input |
| Object storage or CDN | No | Nothing; no asset is served, every response is a fixed plain-text body |
| TLS termination, load balancing, WAF | Not supplied in-process | An upstream proxy or cloud load balancer, if the deployment needs them |
| Monitoring, logging, tracing backends | Not supplied in-process | Host tooling or the operator's platform, as section 6.5 establishes |

If a cloud virtual machine is chosen as the host, the cloud relationship is entirely outside the system: the service sees a Linux (or other) kernel and a free port. **High availability** must be designed there, not here — the repository defines no second instance, no failover, no supervisor and no health endpoint, so redundancy means the operator runs several independent processes behind a load balancer and points its health check at `GET /` with a body assertion. A `HEAD`-based probe is unsuitable, because `HEAD /` is deliberately answered `405` with `Allow: GET` (`README.md:314-317`). **Cost optimization** has no in-system lever beyond instance size and idle time (8.10); there is no metered resource, no storage class and no egress to a third party to tune. **Security and compliance** reduce to the host's: plaintext HTTP in-process (`README.md:268-275`), no authentication, no audit trail, no secrets — so confidentiality, access control and auditability must come from the proxy and platform that front the port (8.2.4; section 6.4).


## 8.5 Containerization

**The system does not use containers.**

There is no `Dockerfile`, no `.dockerignore`, no Compose file, no image reference and no container runtime configuration anywhere in the tree or in any historical revision, and no container tool is named in the documented toolchain (`blitzy/documentation/Project Guide.md:260` states plainly that no Docker is needed). The deployment unit is an operating-system process started from the checked-in JavaScript; containerization would add a layer with nothing to build.

The service is, however, unusually well suited to containerization should an operator add one, because nearly every property a good image wants is already true of the design.

**Table 8.5-1 — Container-relevant properties of the service as it stands**

| Property | Present | Consequence for an image |
| --- | --- | --- |
| Stateless, writes no file | Yes (`src/server.js:28-29`) | No writable layer, no volume, no init task |
| Zero dependencies, no native modules | Yes (`package.json:10-11`) | No `npm ci` step and no toolchain in the image |
| Configuration by environment variable only | Yes — `PORT` (`src/server.js:323`) | One `ENV`/`-e` setting; no config file to mount |
| No outbound network use | Yes — no `http.request`/`net.connect`/`https` in `src/server.js` | No egress policy required for function |
| Binds all interfaces, single port | Yes (`src/server.js:351-356`) | Reachable through the container's port mapping without a bind-address flag |
| Graceful shutdown on `SIGTERM` | No — no `process.on` handler exists | An orchestrator's stop signal ends the process at once; in-flight requests are dropped |
| Child processes | None spawned by the service | No init/reaper process needed for orphan collection |
| Files to include | Four: `src/server.js`, `package.json`, `package-lock.json`, `README.md` | ~15 KB of application content |

Guidance for an image, if one is ever added, follows from the measured facts rather than from the repository, which supplies none of it. The base image must provide Node.js 20 or later, with a maintained LTS (22 or 24) preferred since Node 20 reached end of life on 2026-04-30 (`README.md:12-14`); a slim or Alpine Node image is sufficient because no native build step or package installation occurs. **Build optimization** is trivial: one `COPY` of the four files and no install layer, so there is nothing to cache and no multi-stage benefit. **Image versioning** has no in-repo source of truth beyond the git commit and the fixed `version: "1.0.0"` (`package.json:3`), which is never incremented by the service; a meaningful image tag must therefore be derived from the commit SHA at build time. **Security scanning** would cover the base image and the Node runtime only, because the application ships no third-party package for a scanner to inspect — which also means the CVE response obligation is entirely the base-image refresh cadence rather than any dependency bump.


## 8.6 Orchestration

**The system does not require orchestration.**

No cluster, scheduler, service mesh, service registry or autoscaling configuration exists in the repository, and none is needed: there is only one process type, with no sidecars, no migrations, no batch jobs, no ordered start-up and no coordination between instances. One process per port, started by one command, is the complete deployment model.

**Table 8.6-1 — Orchestration capabilities and their substitutes**

| Capability | Status | Substitute in this system |
| --- | --- | --- |
| Scheduling and placement | Not configured | The operator starts the process on the host of their choice |
| Service discovery | Absent | The port is known in advance, or read from the readiness line when `PORT=0` |
| Replica management and restart policy | Absent | A host supervisor, or manual restart (8.3.4) |
| Auto-scaling | Not possible from in-process signals | External probing only; no metrics endpoint exists (`/metrics` is answered `404 Not found.`) |
| Rolling updates and draining | Absent | Stop-and-restart, or manual replacement on a spare port |

The scale-out model is deliberately simple and is worth stating precisely, because it is what an orchestrator would otherwise provide: capacity is added by starting more independent processes, each with its own port and no shared state, and traffic distribution is the caller's or upstream load balancer's decision. Nothing in the service coordinates instances — module scope holds only constants and functions (`src/server.js:28-29`) — so any instance answers any request identically, no sticky session is required, and no leader election or distributed lock is meaningful.

Two constraints would shape an orchestrated deployment. First, the absence of a health or readiness endpoint means a scheduler's probe must be an application-level request to `GET /` asserting the full contract — status `200`, `Content-Length: 13`, body `Hello, world!` — and must not use `HEAD /`, which returns `405` by design (`README.md:277-289`, `:314-317`). Second, the absence of a `SIGTERM` handler means a stop signal terminates the process immediately with in-flight requests and keep-alive connections dropped, so long grace periods buy nothing and the scheduler's termination grace can be short. **Resource allocation policies** for a scheduler should be set from the measured footprint in 8.2.3 rather than from any declaration in the repository, which contains none: roughly 46 MiB resident at idle, a ~136 MiB plateau under pathological uploads, seven threads and one descriptor per live connection.


## 8.7 CI/CD Pipeline

### 8.7.1 Build Pipeline

**Source control triggers.** None. No pipeline descriptor exists anywhere in the tree, so nothing runs on push, on pull request or on tag; the repository has no tags at all, and the closest thing to a build trigger is the merge of a pull request into `main` (merge commits `d05a44e` "Merge pull request #1" and `102aded` "Merge pull request #5" are the two integrated changes in the history). The gates below therefore run when a developer or reviewer runs them.

**Build environment requirements.** The environment is small enough to state completely, and every requirement is a property of the toolchain rather than of a hosted runner.

| Requirement | Value | Basis |
| --- | --- | --- |
| Runtime | Node.js 20 or later with its bundled npm; verified on 20.20.2 / npm 10.8.2, 22.23.3, and 22.23.5 / npm 11.21.3 | `package.json:8`; `Project Guide.md:100`, `:109`, `:393`; measured in this checkout |
| Network | None required. Install is offline, the suite binds only `127.0.0.1` on OS-assigned ports and uses no DNS | `README.md:121-126`; `test/server.test.js:10-11`, `:171` |
| Process capabilities | Ability to bind loopback ports and to spawn child processes — three lifecycle tests spawn `process.execPath` | `test/server.test.js:546`, `:60-63` |
| Credentials, secrets, services | None | `package.json:10-11`; `Project Guide.md:52` |
| Wall-clock budget | Under 1 s for the suite (838 ms measured here, ~0.97 s recorded) | `npm test` run in this checkout; `Project Guide.md:100` |

**Dependency management.** There is no dependency graph to manage. Both dependency maps are empty and the lockfile contains only the root package (`package.json:10-11`, `package-lock.json:6-15`), so no registry resolution, no cache priming and no vulnerability patching of third-party code occurs in a build. The install step exists as a *reproducibility assertion* rather than an acquisition: `npm ci --offline --no-audit --no-fund` must exit 0, create no `node_modules` directory and leave `package-lock.json` byte-identical — verified from a clean tree in this checkout (exit 0 in 155 ms, no `node_modules`, `git status` clean).

**Artifact generation and storage.** Nothing is compiled, bundled or transpiled: the checked-in JavaScript is the deployed artifact, so a build stage could add nothing but risk. The byte-identical tree at a commit — four files totalling ~15 KB — is the only meaningful artifact, and no storage location exists for one: `"private": true` (`package.json:5`) blocks publication to the npm registry, no container registry is referenced, and no release attachment is produced. A distribution artefact, if wanted, is a `git archive` of the release commit, and its identity is the commit SHA.

**Quality gates.** The documented sequence is the gate set a pipeline would implement, and each gate has an exact pass criterion rather than a subjective one.

| Gate | Command | Pass criterion |
| --- | --- | --- |
| Syntax, per file | `node --check src/server.js`, `node --check test/server.test.js` | Both exit 0; `node --check` reads only its first argument, so it must run once per file |
| Install reproducibility | `npm ci --offline --no-audit --no-fund` then `git diff --exit-code package-lock.json` | Exit 0, no `node_modules`, lockfile unchanged |
| Manifest assertions | `npm pkg get engines.node type dependencies devDependencies` | `">=20"`, `"commonjs"`, `{}`, `{}` |
| Test suite | `npm test` (`node --test test/server.test.js`) | `tests 20`, `pass 20`, `fail 0`, exit 0, about one second |
| Coverage (advisory) | `node --test --experimental-test-coverage test/server.test.js` | No formal target; currently 97.26% lines, 92.86% branches, 82.35% functions of `src/server.js` |
| Platform matrix | `npm test` on each target OS | macOS arm64 passes; Windows 10/11 and Linux remain unexecuted and are an open risk |
| Change acceptance | Review of the recorded divergences, then merge | Sign-off by the reviewer; 2.0 h of recorded remaining work |

Two properties of this gate set matter to anyone wiring it into a pipeline. The suite is self-contained and self-exiting — no fixed port must be free, no external service is contacted, and it finishes in about a second, so it can run on any runner without preparation. The platform gate is the one incomplete item: the repository can demonstrate a green run on macOS only, so a pipeline that adds Windows and Linux runners would be closing an open verification gap rather than duplicating existing coverage (`Project Guide.md:42`, `:117`, `:193`).

### 8.7.2 Deployment Pipeline

**Deployment strategy.** Deployment is **stop-and-restart, in place**: stop the running process, then start the new revision on the same port. Blue-green and canary are not available because there is no orchestrator, no second host under the system's control and no health endpoint for traffic shifting; rolling replacement is not available either, because a new process cannot share the port with the old one — the second start fails with `EADDRINUSE` and exits 1 (`README.md:329-337`, `src/server.js:333-345`). The nearest manual approximation is to start the new revision on a spare port, confirm it with the probe, repoint whatever fronts the port, and then stop the old process; nothing in the repository automates those steps, and the probe is the only signal the new instance is good.

**Environment promotion workflow.** Promotion is the three-stage path in Figure 8.3-1: gates on a workstation, review and sign-off, then start from the merged commit on the target host. No configuration distinguishes stages, so an operator promoting a build must carry the target port explicitly in the start command.

**Rollback procedures.** Rollback is a source rollback plus a restart, because the artifact is the tree.

| Step | Action | Note |
| --- | --- | --- |
| 1 | `git checkout <previous-release-commit>` on the host | Release identity is the commit SHA; no tags and no image tags exist to select instead |
| 2 | Stop the running process (`Ctrl+C`, or the supervisor's stop) | No `SIGTERM` handler exists, so the stop is immediate and in-flight requests are dropped |
| 3 | `npm ci --offline` then `npm start` | Start to readiness takes 24–29 ms measured in this checkout |
| 4 | Re-run the post-deployment probe | A rollback that does not restore the probe result is not a completed rollback |

Because every response is deterministic, a rollback target can be verified exactly: the twelve documented request rows (`README.md:277-289`) are the same for every revision that has passed the suite. The corresponding risk is that a rollback silently changes the contract whenever the two revisions differ in a body, status or header — the response strings are pinned by tests, not by a published version number, and the manifest's `version: "1.0.0"` (`package.json:3`) is never incremented, so the commit SHA is the only honest identifier of what a host is running.

**Post-deployment validation.** Validation is four checks, all executable from the host or an adjacent machine.

| Check | How | Pass condition |
| --- | --- | --- |
| Readiness | Read captured `stdout` for the start line | One line matching `Listening on http://localhost:<port>` naming the expected port |
| Contract | `curl -i http://localhost:<port>/` | `200`, `Content-Type: text/plain; charset=utf-8`, `Content-Length: 13`, body `Hello, world!` without a trailing newline |
| Behaviour rows | `curl -i "…/?name=Ada"`, `…/about`, `-X POST …/` | `200` `Content-Length: 11` `Hello, Ada!`; `404` with `Content-Length: 10`; `405` with `Allow: GET` and `Content-Length: 19` |
| Fault-free start | Captured `stderr` since start | Empty; any start-up refusal message is paired with exit status 1 and no readiness line |

**Release management process.** No release process is defined: no version bumping, no changelog, no release notes artefact, no tags and no publication path (`"private": true`, `package.json:5`). The recorded release gate is documentary — 20/20 on the exercised Node lines, success criteria 1–7, zero runtime dependencies, 97.26% line coverage and zero open defects (`Project Guide.md:241-249`) — and the recorded critical path to release is the Windows/Linux verification plus sign-off of six divergences and the merge (`Project Guide.md:239`). Any real release management must therefore be added by the owning team around the commit SHA; the software contributes a green suite and an exact response contract, nothing more.


## 8.8 Infrastructure Monitoring

No monitoring platform, agent, exporter, collector or dashboard exists in the repository, so infrastructure monitoring is host-level observation of a single process. Section 6.5 is the authoritative treatment of the signal surface — the readiness line, the literal-only fault lines, the exit status and the probe contract; this sub-section covers only how those signals are used to watch the *infrastructure*, which is a host and one process.

### 8.8.1 Resource Monitoring Approach

Resource state must be read from the operating system, because the process publishes nothing about its own consumption. The measured baselines in 8.2.3 make that practical: an operator compares live values against known levels rather than against a threshold invented for the purpose.

| Dimension | Where it is observed | Baseline to compare against | Action level |
| --- | --- | --- | --- |
| Resident memory | Host process accounting (`ps`, `top`, `/proc/<pid>/status`) | 46 MiB idle; 58 MiB after 5,000 connections; ~136 MiB plateau under multi-gigabyte uploads | Sustained growth without levelling, or above ~200 MiB |
| Threads | Host process accounting | 7 OS threads | Any change, which would indicate new runtime features in use |
| Open descriptors | `/proc/<pid>/fd`, `lsof -p <pid>` | 22 at idle, returning to baseline after a load run of 1.63 M requests | Approaching the host's descriptor limit; one per live connection |
| Listening socket | `lsof -i :<port>`, or the readiness line | Exactly one socket on the expected port | Absent, or a second process on the same port number on a different address |
| Process liveness | Probe, or process presence | One process per port | Missing — nothing restarts it automatically |

The one non-obvious entry is the last row of descriptor behaviour on macOS, where a port held by another process on only one address family may not raise `EADDRINUSE`: `lsof -i :<port>` is the documented tie-breaker when responses look wrong (`Project Guide.md:195`, `:367`).

### 8.8.2 Performance Metrics Collection

Every performance figure is measured outside the process. The success path emits no output at all, so there is no request count, no latency sample and no saturation gauge available from inside; `/metrics` is answered `404 Not found.` like any other non-`/` path. What can be collected is:

| Metric | Source | Limit |
| --- | --- | --- |
| Probe round-trip latency and availability | An external client repeating the contract probe | Includes client and loopback overhead; no per-request percentile |
| Fault-line rate by stage and class label | Captured `stderr`, matched on the documented prefixes | Counts faults, not requests, so it cannot be expressed as an error ratio |
| Start-up duration | Time from launch to the readiness line | 24–29 ms measured in this checkout; dominated by Node start-up |
| Throughput indication | A load generator or client loop | A single client issuing 5,000 sequential non-keep-alive requests measured ~6,150 req/s here; indicative only, not a capacity rating |
| Connection occupancy | Host accounting of established sockets | Keep-alive holds a connection up to 5 s idle, so the count lags the request rate |

### 8.8.3 Cost Monitoring and Optimization

The service itself is unmetered: it has no cloud bill, no storage charge, no egress to any third party and no licensed component. Every cost is a host cost, and the only measurable driver inside the system is how long the process runs. Cost monitoring is therefore a matter of tracking the host bill against instance count — and the honest limitation is that the service cannot attribute load, because it counts no requests, so a cost anomaly caused by traffic growth is visible only in an upstream proxy's numbers. Optimization levers, in order of effect: choose the smallest instance that holds the measured footprint (8.10), stop the process when idle rather than leaving a paid instance up, run several ports on one host rather than one host per instance, and terminate TLS at an existing proxy instead of provisioning a separate one.

### 8.8.4 Security Monitoring

No security control is instrumented in the process: no authentication, no rate limiting, no audit log, no intrusion detection and no TLS. What must be watched is therefore the host and the runtime.

| Exposure | Why it matters here | What to monitor |
| --- | --- | --- |
| Listening on every interface | `listen(port)` binds the unspecified address, so the unauthenticated service is reachable from the local network, and Windows shows a firewall prompt on first start | Host firewall rules; who can reach the port |
| Plaintext HTTP | No TLS in-process; a name echoed in a response crosses the network in clear text | Whether an upstream TLS terminator is in place (`README.md:268-275`) |
| Runtime version | Node 20 reached end of life on 2026-04-30; `engines: ">=20"` still admits it | The installed Node version, and its security release stream (`Project Guide.md:192`) |
| Dependency surface | Zero third-party packages, so no dependency CVE stream exists, and the base image or Node installation is the entire patch surface | Node and OS package advisories |
| Request-content leakage | None possible through logs, which carry only fixed labels and allow-listed codes | That captured logs contain only the documented line shapes |

### 8.8.5 Compliance Auditing

Nothing in the system produces an audit record. A served request leaves no trace — no access line, no counter, no stored name — so question such as "who called this endpoint and when" cannot be answered from the service at all, only from an upstream proxy or the platform's load-balancer logs. What an audit can rely on is delivery and change evidence rather than traffic evidence: the git history with its merge commits, the reproducible gate results (`npm test` output, lockfile diff, manifest assertions), the commit SHA a host was started from, and captured readiness and fault lines. Retention of those captures is the operator's responsibility, because nothing rotates, compresses or forwards them and no retention rule is defined anywhere in the tree.


## 8.9 Required Diagrams

### 8.9.1 Diagram Inventory

Four diagrams were required for this section. Each appears once, in the sub-section where it carries the most meaning.

| Required diagram | Figure | Where it appears |
| --- | --- | --- |
| Infrastructure architecture | Figure 8.9-1 | 8.9.2 |
| Deployment workflow | Figure 8.9-2 | 8.9.3 |
| Environment promotion flow | Figure 8.3-1 | 8.3.3 |
| Network architecture | Figure 8.9-3 | 8.9.4 |

### 8.9.2 Infrastructure Architecture

The whole deployment target is one host and one process. The diagram includes the absent components deliberately: a reader looking for the database, cache, cloud API or monitoring agent needs to see that their absence is a property of the design, not an omission from the drawing.

```mermaid
flowchart TB
    subgraph Callers["Callers: no authentication, plain-text HTTP"]
        Browser["Browser or curl client"]
        Probe["Operator probe on GET /"]
    end
    subgraph Host["Single host: the entire deployment target"]
        subgraph Runtime["Node.js 20+ process"]
            Entry["Entry guard<br/>require.main === module"]
            Bind["listen on all interfaces<br/>consumes PORT, default 3000"]
            Handler["One request handler<br/>404, then 405, then greeting"]
        end
        Files["Four source files, ~15 KB<br/>no node_modules, no build output"]
        Streams["stdout: one readiness line per start<br/>stderr: literal-only fault lines"]
    end
    subgraph Absent["Absent by design, so nothing to draw"]
        NoStore["No database, cache or queue"]
        NoCloud["No cloud API or managed service"]
        NoAgent["No agent, exporter or log shipper"]
        NoImage["No container image or orchestrator"]
    end
    Browser -->|"GET / or /?name="| Bind
    Probe -->|"asserts status, length and body"| Bind
    Bind --> Handler
    Files -->|"read once at start"| Entry
    Entry --> Bind
    Handler --> Streams
    NoStore -.-> Handler
    NoCloud -.-> Handler
    NoAgent -.-> Streams
    NoImage -.-> Host
```

*What it establishes:* the vertical slice from caller to response contains exactly three runtime elements — entry guard, bound socket, request handler — and every piece of state an infrastructure diagram usually shows (datastore, message broker, external API, telemetry backend) is absent. It also fixes the two output streams as the process's only outward signal, which is why the monitoring view in 8.8 is host-level.

### 8.9.3 Deployment Workflow

Deployment is the sequence an operator performs by hand on the host, with the two failure branches that matter: a start that never prints its readiness line, and a start whose contract probe does not match.

```mermaid
flowchart TD
    Commit["Release commit on main<br/>identity is the commit SHA, no tags"]
    Acquire["Clone or checkout the commit on the host"]
    Install["npm ci --offline --no-audit --no-fund<br/>exit 0, no node_modules"]
    OldRunning{"Is a process already<br/>listening on the port?"}
    StopOld["Stop it. No SIGTERM handler,<br/>so the stop is immediate"]
    Start["npm start, or PORT=n node src/server.js"]
    Ready{"Readiness line printed<br/>naming the expected port?"}
    Probe{"GET / returns 200 with<br/>Content-Length 13 and<br/>Hello, world!?"}
    Serving["Serving traffic"]
    Diagnose["Apply the matching runbook row<br/>from the fixed stderr message"]
    Rollback["git checkout previous commit,<br/>then restart"]
    Commit --> Acquire --> Install --> OldRunning
    OldRunning -- "yes" --> StopOld --> Start
    OldRunning -- "no" --> Start
    Start --> Ready
    Ready -- "no" --> Diagnose
    Diagnose --> Rollback --> Start
    Ready -- "yes" --> Probe
    Probe -- "no" --> Diagnose
    Probe -- "yes" --> Serving
```

*What it establishes:* there is no build stage between commit and start, no environment to select, and exactly one automated judgement about success — the probe. It also shows why rollback is cheap and why it is the same procedure as deployment: the artifact is the tree, and the start-to-readiness cost is 24–29 ms measured in this checkout.

### 8.9.4 Network Architecture

The network surface is one inbound TCP port with no egress. Two client paths reach it: direct plain-text HTTP from the local network, or a proxy that terminates TLS. The loopback path exists only for the test suite, which binds OS-assigned ports on `127.0.0.1`.

```mermaid
flowchart LR
    subgraph External["External reachability"]
        LAN["Clients on the local network<br/>plain HTTP/1.1"]
        Proxy["Optional upstream TLS proxy<br/>terminates HTTPS, forwards HTTP"]
    end
    subgraph HostNet["Host network stack"]
        Port["One inbound TCP port<br/>default 3000, all interfaces"]
        Loop["Loopback 127.0.0.1<br/>OS-assigned ports, tests only"]
    end
    subgraph Process["Bound process"]
        Sock["Listening socket<br/>keep-alive idle 5 s<br/>request head cap 16 KiB"]
        NoEgress["No outbound socket anywhere<br/>no client connections are made"]
    end
    LAN -->|"no authentication"| Port
    Proxy --> Port
    Port --> Sock
    Loop --> Sock
```

**Table 8.9-1 — Network exposure summary**

| Element | Value | Note |
| --- | --- | --- |
| Inbound port | `PORT`, default 3000; `0` for OS-assigned | Read once at start-up; reported in the readiness line |
| Bind address | Unspecified address (`::` dual-stack or `0.0.0.0`) | Reachable from the local network; may trigger a Windows firewall prompt |
| Protocols | HTTP/1.1, plain text; no TLS, no HTTP/2 upgrade handling, no WebSocket | `CONNECT` is rejected with a raw `405`/`404` and never tunnels |
| Outbound connections | None | The source imports only `node:http` and calls no client API |


## 8.10 Resource Sizing Guidelines and Cost Estimates

### 8.10.1 Resource Sizing Guidelines

Sizing follows the measurements in Table 8.2-2 rather than a throughput model, because the process measures nothing and its memory is dominated by the Node.js runtime itself. The single most useful number is the ~46 MiB resident baseline per process; the second is the one-descriptor-per-connection cost.

**Table 8.10-1 — Sizing profiles**

| Profile | Allocated resources | Basis |
| --- | --- | --- |
| Local single-user use | 1 vCPU, 256 MiB RAM, ~60 MB disk including the Node.js install | Measured 46 MiB idle, 58 MiB after 5,000 connections; ~15 KB of application files |
| Unattended single instance | 1–2 vCPU, 512 MiB RAM, 1 GiB disk | Leaves headroom above the ~136 MiB plateau reached by unbounded request bodies, since no body-size cap exists in the service |
| Multi-instance host | 2 vCPU, 2–4 MiB per additional process over a shared baseline, host-limited descriptors | Each process is an independent event loop with its own port; descriptors are the binding constraint at high connection counts |

Two refinements matter more than the table. CPU is almost never the constraint: one event loop serves every request synchronously, so a second core only gives Node's internal thread pool room and keeps the process responsive during garbage collection. Descriptors and connections are the constraint that arrives first in a connection-heavy deployment, because keep-alive holds a socket for up to 5 s idle and each holds one descriptor. Memory growth with upload size is the one pathology worth planning for — bodies are drained without buffering, so multi-gigabyte uploads produce a ~136 MiB plateau rather than a proportional allocation, and a proxy that caps body size removes that plateau from the sizing entirely (`Project Guide.md:197`).

### 8.10.2 Infrastructure Cost Estimates

Two cost components exist and nothing else does: the host the process runs on, and the operator time to deploy and verify it. There is no licence, no subscription, no managed service, no storage charge, no third-party egress and no support contract anywhere in the system, because it has zero dependencies and makes no outbound connection.

**Table 8.10-2 — Reference list prices for a suitable host (published rates, exclusive of tax and network add-ons)**

| Host option | Published rate | Monthly equivalent | Note |
| --- | --- | --- | --- |
| AWS EC2 `t4g.nano` (2 vCPU, 0.5 GiB, Arm) | $0.0042 per hour | ~$3.07 at 730 h | Burstable 5% baseline per vCPU; the closest fit to the measured footprint |
| AWS EC2 `t3.micro` (2 vCPU, 1 GiB, x86) | $0.0104 per hour | ~$7.59 at 730 h | More headroom above the 136 MiB plateau; legacy accounts may hold a free-tier allowance |
| DigitalOcean basic Droplet, 512 MiB | $0.00595 per hour | $4.00 flat cap | Hourly billing capped at the monthly price; no free tier |
| Hetzner Cloud CX22 (2 vCPU, 4 GB, 40 GB) | €3.79 per month (late-2025 list) | ≈$4.45 at 1 EUR ≈ 1.17 USD | Substantially over-provisioned for this service; prices for this SKU changed in 2026 |

The application-side cost line is genuinely zero: `npm ci --offline` downloads nothing (`package.json:10-11`, `package-lock.json:6-15`), no artefact registry is billed, and the service transfers only the bytes of its own small responses. The only recurring human cost is the operating discipline the project already records — verifying the Windows and Linux builds, deciding the Node runtime baseline, and reviewing the recorded divergences, totalling 9 hours of remaining work and none of it recurring (`Project Guide.md:78-87`).

**Table 8.10-3 — Cost drivers and the lever for each**

| Cost driver | Why it exists here | Lever |
| --- | --- | --- |
| Instance hours | The only infrastructure charge; the service has no idle mode of its own | Stop the process and the instance when idle; size to 0.5–1 GiB |
| Instance count | One process serves one port, so capacity is added by process | Run several ports on one host before adding hosts |
| Upload bandwidth | Unbounded request bodies are drained, raising resident memory and inbound transfer | Cap body size at a proxy in front of the port |
| TLS and load balancing | Not supplied in-process, so must be provisioned separately | Reuse an existing proxy or platform load balancer rather than a dedicated one |

Prices above are published list rates retrieved for this section and change without notice; they exclude tax, public IPv4 charges, egress pricing and any support plan. A deployment that already owns a host has a marginal infrastructure cost of zero — which is the case the project documents, and the reason the recorded readiness statement is local single-user use rather than a hosted service.


## 8.11 Maintenance Procedures

### 8.11.1 Routine Maintenance Schedule

There is no scheduled maintenance task that the repository defines, and no dependency to patch: the dependency maps are empty, so no periodic upgrade, audit or lockfile refresh is due (`package.json:10-11`, `package-lock.json:6-15`). The recurring work is entirely operational, and each item below is a procedure an operator performs rather than a job the system runs.

| Task | Frequency | Procedure |
| --- | --- | --- |
| Runtime currency check | Each Node.js security release, and on any host rebuild | Confirm the installed Node version; move to the newest maintained LTS (see 8.11.2) |
| Probe of the live instance | Per the operator's monitoring interval | `curl -i http://localhost:<port>/` compared with `200`, `Content-Length: 13`, `Hello, world!` |
| Captured-log review | At the operator's cadence, and after any incident | Read `stderr` for literal-only fault lines; they are the only fault signal the process emits |
| Log capture rotation | Operator-defined; nothing rotates the file | The documented background recipe merges both streams into one file (`Project Guide.md:318`), so rotation and retention are manual |
| Release gate re-run | Before every promotion | `npm ci --offline`, lockfile diff, `node --check` per file, `npm test` = 20/20 |
| Restart after any configuration change | On change — `PORT` is read once at start-up | Stop the process, set the variable, start it again, confirm the readiness line |

### 8.11.2 Runtime Upgrade Procedure

The Node.js runtime is the only component with a security lifecycle in this system, so its upgrade is the principal maintenance activity. `engines.node: ">=20"` (`package.json:8`) admits any later release, and the suite has passed on every line exercised: 20.20.2 and 22.23.3 in the project record, and 22.23.5 with npm 11.21.3 in the checkout behind this specification.

**Table 8.11-1 — Runtime support horizon and upgrade path**

| Runtime line | Support ends | Position for this service |
| --- | --- | --- |
| Node.js 20 | 2026-04-30 (already past) | Admitted by `engines` but receives no security fixes; the project records this as an accepted risk awaiting a decision |
| Node.js 22 | 2027-04-30 | Recommended baseline; suite green at 20/20 |
| Node.js 24 | 2028-04-30 | Also recommended; no incompatible API is used, since only `node:http` is imported |

The upgrade itself is four steps on the host: install the new runtime, confirm `node --version`, run `npm ci --offline` followed by `npm test` and expect `tests 20`, `pass 20`, `fail 0`, then restart the service and re-run the contract probe. No manifest change is required, and because nothing is compiled, there is no rebuild step and no artefact to regenerate. The two behaviours most likely to move with a Node major version are the native parser responses that sit outside the service's own contract — the `400` for an unrecognised method token and the `431` for an oversized request head — and the keep-alive and timeout defaults, none of which `src/server.js` assigns.

### 8.11.3 Scalability Requirements and Capacity Model

Capacity is added in whole processes, never by enlarging one, because one process is one event loop serving every request synchronously. Nothing in the system measures load, so no autoscaling signal exists: `/metrics` is a `404`, and no request counter is kept. The model below is what the measurements support.

| Dimension | Behaviour | Evidence |
| --- | --- | --- |
| Vertical | One core saturates the event loop; a second core only serves Node's internal thread pool | Synchronous single-pass handler at `src/server.js:252-299`; 7 OS threads measured |
| Horizontal | Independent processes on distinct ports, no shared state and no coordination | Module scope is constants and functions only (`src/server.js:28-29`); `PORT=0` lets the OS assign a port |
| Sustained load | Descriptors return to baseline after 1.63 M requests; bodies from 128 MiB to 4 GiB drain with memory levelling near 136 MiB | `Project Guide.md:136` |
| Concurrency ceiling | Set by host descriptors and by keep-alive holding a socket up to 5 s idle, not by CPU | `README.md:271-275`; 22 descriptors measured at idle |
| Throughput indication | ~6,150 sequential requests per second from a single client with a new connection per request in this checkout | Load run of 5,000 requests in 0.81 s; indicative only, not a capacity rating |

Two requirements follow for any deployment expected to grow. Traffic distribution must be supplied outside the process, since no instance knows about the others. And capacity decisions must be driven by host observation — resident memory, descriptor count and connection occupancy — because the alternative, in-process metrics, does not exist and adding it would be new scope rather than a configuration change.


## 8.12 External Dependency Inventory

Every external dependency of the system is a host prerequisite or a tool a person uses; none is a service the process talks to.

**Table 8.12-1 — Required external dependencies**

| Dependency | Version requirement | Role |
| --- | --- | --- |
| Node.js runtime | 20 or later; 22 or 24 LTS recommended | Executes `src/server.js`; supplies every module the service and its tests import (`node:http`, `node:test`, `node:assert`, `node:net`, `node:child_process`, `node:path`) |
| npm | The version bundled with the installed Node.js; 10.8.2 and 11.21.3 exercised | Runs the two scripts and the reproducibility gate; not needed if `node src/server.js` is invoked directly |
| Host operating system | macOS, Linux or Windows 10/11; TCP/IP stack with loopback and a free inbound port | Provides the network stack; verified on macOS arm64 only |
| git | Any version | Obtains the release commit; the source tree is the artefact, so this is the distribution channel |

**Table 8.12-2 — Optional operator tools and unused dependencies**

| Item | Status | Use |
| --- | --- | --- |
| `curl` / `curl.exe` | Optional | Contract probe and the documented example requests |
| `nc` | Optional | Raw-socket probes, including the manual `CONNECT` lifetime check |
| `lsof` | Optional | Finding the process holding a port |
| Python 3 | Present in the tree but unused — `submod.py` and `test/main.py` are pre-existing sample files | No service module, script or test imports them (recorded as divergence 4, `Project Guide.md:180`) |

Nothing else is required, and the categories that a typical service depends on are all absent: no package registry at install time (`--offline` is the documented form), no database or cache, no message broker, no identity provider, no CDN, no object store, no monitoring backend, no feature-flag service and no cloud API — the source makes no outbound connection at all, since `src/server.js:32` imports `node:http` and calls no client function on it.


## 8.13 References

- `package.json` — the whole build and distribution interface: `version` 1.0.0 (`:3`), `"private": true` (`:5`), `"type": "commonjs"` and `main` (`:6-7`), `engines.node >=20` (`:8`), the `start` and `test` scripts (`:9`), and the empty `dependencies`/`devDependencies` maps (`:10-11`)
- `package-lock.json` — `lockfileVersion` 3 with the root package as its only entry (`:4-15`), establishing that no third-party package exists for a build to install, scan or patch
- `src/server.js` — the entire runtime: the single `node:http` import (`:32`), the statelessness statement (`:28-29`), `PORT` read and parse (`:307-329`), the bind with no host argument and the readiness line (`:351-356`), duplicate-bind refusal with exit status 1 (`:333-345`), the body drain (`:258`), the synchronous request handler (`:252-299`), the `CONNECT` lifetime cap (`:203-206`), and literal-only diagnostics (`:152-183`, `:221`, `:286`)
- `src/` — confirmed as a single file, so the deployment unit has no second module, static asset or generated output
- `test/server.test.js` — the loopback-only harness that makes the suite gate-friendly: `127.0.0.1` and `listen(0)` (`:10-11`, `:171`), the 5-second I/O and 10-second test timeouts (`:58-63`, `:70`), the child-process lifecycle helper (`:546`) and the port holder (`:658`)
- `test/` — `README.md` and `main.py` hold no test and no Python dependency; the suite is the only verification asset
- `README.md` — runtime and OS requirements with Node support dates (`:8-14`), install and run with the readiness line (`:22-46`), the per-shell `PORT` forms (`:56-81`), the test summary and exit-status checks (`:121-149`), the header guarantee and keep-alive behaviour (`:268-275`), the twelve-row request matrix used as the probe contract (`:277-289`), `HEAD` semantics (`:314-317`), statelessness (`:324-325`) and the operator troubleshooting runbooks (`:327-362`)
- `blitzy/documentation/Project Guide.md` — the recorded measurements and gates this section relies on: test results and coverage (`:98-123`), runtime validation including 1.63 M requests, descriptor baseline and the ~136 MiB plateau (`:125-139`), open items and remaining hours (`:36-59`, `:78-87`), the divergence record including the replaced README (`:160-186`), the risk register (`:188-199`), sign-off metrics and the path-to-release statement (`:239-251`), the provisioning and gate commands (`:255-318`), the troubleshooting table (`:339-350`), the command reference (`:354-367`) and the technology versions (`:389-397`)
- `blitzy/documentation/` — the only documentation artefact; no separate deployment, infrastructure or operations document exists
- Repository root and git history (`git ls-tree`, `git log --all`, `git tag -l`) — the ten tracked files, the `main` and feature branches, the two merge commits that integrate changes, and the absence of tags, which fixes the commit SHA as the release identity
- `submod.py`, `SubMod121426` — tracked but unrelated to the service; they add a nominal Python presence with no dependency, and no script, test or manifest references them
- Verified in this checkout (Node.js 22.23.5, npm 11.21.3): `node --check` on both JavaScript files, `npm test` (`tests 20`, `pass 20`, `fail 0`, 838 ms), `npm ci --offline --no-audit --no-fund` (exit 0, no `node_modules`, lockfile unchanged), the coverage run (97.26% lines, 92.86% branches, 82.35% functions), the process footprint (47,392 KiB RSS idle, 59,864 KiB after 5,000 connections, 7 threads, 22 descriptors), the 5,000-request load run (0.81 s) and the 24–29 ms start-to-readiness measurement
- [web] Amazon EC2 On-Demand pricing data, US East (N. Virginia), Linux — `t4g.nano` $0.0042/h and `t3.micro` $0.0104/h list rates used in Table 8.10-2
- [web] DigitalOcean Droplet pricing — 512 MiB droplet at $0.00595/h with a $4.00 monthly cap
- [web] Hetzner Cloud introductory pricing for CX22 (€3.79/month, late 2025) and reports of its 2026 price change, used only as a comparison anchor
- [web] Node.js release schedule (nodejs/release) and endoflife.date — Node.js 22 support to 2027-04-30 and Node.js 24 to 2028-04-30, complementing the Node 20 date recorded in `README.md:12`
- No attachments were supplied with this project, and no other external source was used; every statement about the system itself rests on the repository.


# 9. Appendices

## 9.1 Additional Technical Information

This sub-section collects the reference material that supports the preceding sections but has no single home there: the numeric limits the service enforces, the fixed bodies and their byte-exact lengths, the header grammar, the verbatim diagnostic templates and their allowlists, the character classes the name rule treats as whitespace, the complete method-token inventory of the running runtime, the test inventory, the tracked-file inventory, and the recorded verification evidence. Every value below was read from `src/server.js`, `test/server.test.js`, `README.md`, `package.json` or `blitzy/documentation/Project Guide.md`, or measured in this checkout on Node.js v22.23.5.

### 9.1.1 Constants and Thresholds

| Limit | Value | Enforced at | Boundary behaviour |
| --- | --- | --- | --- |
| `MAX_NAME_LENGTH` | 50 Unicode code points | `greet`, `src/server.js:35`, `:119` | Exactly 50 accepted; 51 rejected with `400` |
| `DEFAULT_PORT` | 3000 | `parsePort`, `src/server.js:38`, `:308-313` | An unset or blank `PORT` yields 3000 |
| Port value range | Digits only, `0`–`65535` | `parsePort`, `src/server.js:315` | `0` asks the OS for a free port; `70000`, `-1`, `3000.5`, `abc` are refused, exit 1 |
| `CONNECT_SOCKET_TIMEOUT_MS` | 5000 ms | `rejectConnect`, `src/server.js:43`, `:203-206` | A rejected `CONNECT` socket is destroyed 5 s after hand-off, whatever the client sends |
| `CONTENT_TYPE` | `text/plain; charset=utf-8` | `textHeaders`, `src/server.js:40`, `:128` | Applied to every generated response, raw `CONNECT` replies included |
| Request-head size | 16384 bytes (`http.maxHeaderSize`) | Node's HTTP parser, before any listener | A larger head gets Node's native `431` without the service's headers |
| `requestTimeout` | 300 000 ms | Node's server default, inherited unchanged | The only bound on a request body the service drains and discards |
| `keepAliveTimeout` | 5000 ms | Node's server default, inherited unchanged | Reported to clients as `Keep-Alive: timeout=5` |
| `headersTimeout` | 60 000 ms | Node's server default, inherited unchanged | A peer must deliver the complete request head within 60 s |

The four Node defaults are properties of the runtime that the service never overrides: `createServer` passes no options object to `http.createServer` (`src/server.js:301`), and `listen` passes no backlog or keep-alive setting (`src/server.js:354`). The name limit and the port limits are the only thresholds the code itself defines, and each maps to one decision site and one governing test.

```mermaid
flowchart LR
    subgraph Limits["Limits declared in the code"]
        L1["MAX_NAME_LENGTH = 50 code points"]
        L2["DEFAULT_PORT = 3000"]
        L3["Port ceiling 65535, digits only"]
        L4["CONNECT_SOCKET_TIMEOUT_MS = 5000"]
    end
    subgraph Sites["Enforcement site"]
        S1["greet: Array.from(name).length"]
        S2["parsePort: undefined or blank"]
        S3["parsePort: regex and range test"]
        S4["rejectConnect: unref'd lifetime timer"]
    end
    subgraph Gates["Governing test"]
        G1["T5, T6, T7"]
        G2["T14"]
        G3["T16"]
        G4["T17 and a manual probe"]
    end
    L1 --> S1
    L2 --> S2
    L3 --> S3
    L4 --> S4
    S1 --> G1
    S2 --> G2
    S3 --> G3
    S4 --> G4
```

### 9.1.2 Fixed Response Bodies and Content-Length Arithmetic

Every body the service generates is a frozen literal from `MESSAGES` (`src/server.js:46-52`), except the named greeting, which is `'Hello, ' + name + '!'` (`src/server.js:123`). Because `Content-Length` is computed with `Buffer.byteLength(body, 'utf8')` (`src/server.js:131`), the declared length is a byte count, not a character count.

| Body | Bytes | Status | Trigger |
| --- | --- | --- | --- |
| `Hello, world!` | 13 | `200` | `GET /` with the `name` parameter absent, empty or whitespace only |
| `Hello, <name>!` | 8 + the name's UTF-8 bytes | `200` | `GET /?name=<1–50 code points>`; 58 for a 50-ASCII-character name, 12 for `Hello, Zoë!` |
| `Name must be 50 characters or fewer.` | 36 | `400` | A trimmed name longer than 50 code points |
| `Not found.` | 10 | `404` | Any path other than `/`, for every recognised method |
| `Method not allowed.` | 19 | `405` | Any recognised method other than `GET` on `/`, and `CONNECT /` |
| `Something went wrong.` | 21 | `500` | An unexpected error while a replacement response can still be written |

Multi-byte names are the only case where bytes and characters diverge: `?name=Zoë` produces `Content-Length: 12` for an 11-character body. On `HEAD`, Node keeps the `Content-Length` of the body the route selects (19 or 10) and transmits none of it (`src/server.js:137`, `README.md:314-317`). No body ends with a newline, so a shell prompt reappears on the same line as `curl` output (`README.md:156-157`).

### 9.1.3 Response Header Grammar

| Header | Applies to | Value | Source |
| --- | --- | --- | --- |
| `Content-Type` | Every generated response | `text/plain; charset=utf-8` | `textHeaders`, `src/server.js:128` |
| `Content-Length` | Every generated response | Exact UTF-8 byte count of the selected body | `textHeaders`, `src/server.js:130-131` |
| `X-Content-Type-Options` | Every generated response | `nosniff` | `textHeaders`, `src/server.js:132` |
| `Allow` | The two `405` replies only | `GET` | `src/server.js:213`, `src/server.js:273` |
| `Date`, `Connection`, `Keep-Alive` | Managed responses, that is every method except `CONNECT` | Supplied by Node; `Connection: keep-alive` with `Keep-Alive: timeout=5`, or `Connection: close` on request | Node's response machinery, `README.md:271-272` |
| `Connection: close` | Raw `CONNECT` replies, and raw `500` replies on that path | Fixed literal, added by `rawResponse` | `src/server.js:188` |

Two classes of response sit outside this grammar by design, and both are documented as such: Node's own parser rejections — the `400` for an unrecognised method token, `417` for an unsupported `Expect`, `431` for an over-long head — carry only `Connection: close`; and a request whose response has already started, or whose `500` cannot be written, receives no further bytes because the connection is destroyed (`src/server.js:297`, `README.md:273-275`, `README.md:289`).

### 9.1.4 Diagnostic Line Grammar and Error Allowlists

Start-up prints exactly one stdout line; each fault prints at most one stderr line built from fixed text and an allowlisted label. The templates below are reproduced from `src/server.js:326`, `:337-341`, `:355` and `:221`, `:227`, `:286`, `:292`, `:348`.

| Template | Emitted when | Stream |
| --- | --- | --- |
| `Listening on http://localhost:<bound port>` | The listener is bound | stdout |
| `Invalid PORT "<value>": expected a whole number from 0 to 65535.` | `parsePort` returns `null`; the process never listens and exits 1 | stderr |
| `Port <port> is already in use. Stop the other process or set PORT to a free port.` | A pre-listening `error` with code `EADDRINUSE`; exits 1 | stderr |
| `Could not start the server on port <port>: <os message>` | Any other pre-listening bind failure; exits 1 | stderr |
| `Unexpected error while handling a request (stage: <stage>): <label>` | A throw on the request or `CONNECT` path, before recovery | stderr |
| `Could not send the 500 response: <label>` | The recovery write itself failed | stderr |
| `Server error: <label>` | A server `error` event after listening began; the server keeps serving | stderr |

`<stage>` is always one of four literals: `routing`, `greeting`, `responding` (`src/server.js:254`, `:277`, `:283`) or `connect` (`src/server.js:221`). `<label>` is built by `describeError` and is one of three shapes (`src/server.js:153-176`):

- a bare class label — `AggregateError`, `EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `URIError` or `Error`, matched by `instanceof` in that order with `Error` last because the others inherit from it (`src/server.js:59-68`);
- that label followed by `[CODE]`, only when `err.code` strictly equals one of the fourteen allowlisted literals (`src/server.js:71-86`): `ERR_HTTP_HEADERS_SENT`, `ERR_HTTP_INVALID_HEADER_VALUE`, `ERR_HTTP_INVALID_STATUS_CODE`, `ERR_INVALID_ARG_TYPE`, `ERR_INVALID_ARG_VALUE`, `ERR_INVALID_CHAR`, `ERR_INVALID_HTTP_TOKEN`, `ERR_OUT_OF_RANGE`, `ERR_STREAM_DESTROYED`, `ERR_STREAM_WRITE_AFTER_END`, `ECONNRESET`, `EMFILE`, `ENFILE`, `EPIPE`;
- the fixed fallback `non-Error value thrown`, or `error details unavailable` when inspecting the value itself throws.

No template contains a request-derived string: not the URL, the query, the name, a header, the peer address, `err.message`, `err.name` or `err.stack`. Test T13 asserts this adversarially by throwing an error whose every field embeds the requested name (`test/server.test.js:1159-1375`).

### 9.1.5 Whitespace and Code-Point Counting Rules

The name rule uses `String.prototype.trim()` and `Array.from(name).length` only, so its behaviour is exactly the runtime's — no normalisation, no grapheme segmentation, no locale input (`src/server.js:110`, `:116-121`).

| Character class | Trimmed at the ends? | Counts toward the 50 cap? | Evidence |
| --- | --- | --- | --- |
| Space, tab, CR, LF, VT, FF | Yes | No | `src/server.js:92-94` |
| NBSP `U+00A0`, BOM `U+FEFF`, Unicode space separators | Yes | No | Verified on Node v22.23.5 in this checkout; T3 |
| ZERO WIDTH SPACE `U+200B` | No | Yes | T3 asserts it survives trimming |
| A letter with a combining accent | No; stored as two code points | Yes, as two | T7; `README.md:302-303` |
| Single-code-point emoji such as 😀 | No | Yes, as one | `src/server.js:116-118` |
| Family emoji 👨‍👩‍👧 (two zero-width joiners) | No | Yes, as five | `README.md:301-302` |

Decoding happens before any of this: `new URLSearchParams(query).get('name')` reads the first `name` value only, treats the key case-sensitively, converts `+` to a space, leaves a malformed `%` escape literal and replaces invalid UTF-8 with `U+FFFD`, so it never throws (`src/server.js:278-281`).

### 9.1.6 HTTP Method Token Inventory

Node's parser recognises 35 method tokens in this build — `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `PATCH`, `OPTIONS`, `TRACE`, `CONNECT`, `PROPFIND`, `PROPPATCH`, `MKCOL`, `COPY`, `MOVE`, `LOCK`, `UNLOCK`, `REPORT`, `MKACTIVITY`, `CHECKOUT`, `MERGE`, `MKCALENDAR`, `ACL`, `SEARCH`, `QUERY`, `M-SEARCH`, `NOTIFY`, `SUBSCRIBE`, `UNSUBSCRIBE`, `PURGE`, `LINK`, `UNLINK`, `BIND`, `REBIND`, `UNBIND` and `SOURCE`. The service never enumerates them: the method gate is a single inequality, `req.method !== 'GET'` (`src/server.js:271`), so every future token the runtime adds is covered without a code change.

| Token class | Tokens | Result on `/` | Result on any other target |
| --- | --- | --- | --- |
| The one served method | `GET` | `200` with a greeting | `404 Not found.` |
| Every other recognised token reaching the request listener (33 of 35, `HEAD`, `OPTIONS` and WebDAV verbs included) | See list above, except `GET` and `CONNECT` | `405 Method not allowed.` with `Allow: GET` | `404 Not found.` |
| `CONNECT`, answered on the raw socket | `CONNECT` | Raw `405` with `Allow: GET` and `Connection: close`; no tunnel | Raw `404` with `Connection: close`; no tunnel |
| A token the parser does not recognise | `FOO`, lower-case `get`, any other | Node's native `400`, empty body, `Connection: close`; service code never runs | Same |

`CONNECT example.com:443` is a `404`, not a tunnel attempt, and the authority it names is never contacted (`src/server.js:196-232`). `HEAD` on `/` returns `405` with `Content-Length: 19`, and `HEAD /about` returns `404` with `Content-Length: 10` — the sizes of the bodies the route would have sent (`README.md:314-317`).

### 9.1.7 Test Inventory

`npm test` runs exactly twenty top-level tests in `test/server.test.js`; each row below is the test's declared purpose, with the feature identifier it verifies from section 2.1.

| Test | Behaviour asserted | Feature |
| --- | --- | --- |
| T1 | `GET /` returns `200`, `Hello, world!`, plain text, no trailing newline | F-001, F-005 |
| T2 | `?name=Ada` greets Ada, and a later unnamed request on the same server still gets the default | F-001, F-010 |
| T3 | Surrounding whitespace, including Unicode whitespace, is trimmed; interior whitespace is kept | F-002 |
| T4 | An empty, whitespace-only, absent or differently cased `name` falls back to the default greeting | F-001, F-002 |
| T5 | A name of exactly 50 characters, with or without surrounding spaces, is greeted | F-002 |
| T6 | A name of 51 characters is rejected with `400` | F-002 |
| T7 | The limit counts code points, not UTF-16 units or graphemes, with no normalisation | F-002 |
| T8 | Any path other than `/` returns `404` for every method, `HEAD` included | F-003, F-004 |
| T9 | Any method other than `GET` on `/` returns `405` with `Allow: GET`, promptly while a body is still arriving | F-004, F-010 |
| T10 | A name containing HTML is echoed unescaped as plain text with `nosniff` | F-002, F-005 |
| T11 | With repeated `name` parameters the first is used and other parameters are ignored | F-001 |
| T12 | Names are decoded as UTF-8 leniently, with a byte-accurate `Content-Length` | F-002, F-005 |
| T13 | An unexpected error returns `500`, logs no request data, and the server keeps serving | F-007 |
| T14 | `PORT` selects the listening port of the real entry point | F-008 |
| T15 | A port already in use prints a message naming the port and exits with code 1 | F-008 |
| T16 | An invalid `PORT` prints an error and exits with code 1 without listening | F-008 |
| T17 | `CONNECT` gets a raw `405` on `/` and `404` elsewhere, plus a raw `500` or a destroyed connection on failure | F-006, F-007 |
| T18 | A method token the parser does not recognise gets Node's native `400`, and the server keeps serving | F-004, F-007 |
| T19 | When the `500` cannot be written, or headers were already sent, the connection is destroyed and the server keeps serving | F-007 |
| T20 | An unreadable error and a failing console still produce the `500`, and the server keeps serving | F-007 |

The suite adds no coverage tooling to the repository: coverage is produced on demand by `node --test --experimental-test-coverage test/server.test.js` (`blitzy/documentation/Project Guide.md` §10.A). Its own harness constants are `HOST = '127.0.0.1'`, `TEXT_TYPE = 'text/plain; charset=utf-8'`, a 5000 ms per-socket I/O timeout, a 10 000 ms per-test timeout and a 10 000 ms per-cleanup-step deadline (`test/server.test.js:38`, `:40`, `:58`, `:60-70`).

### 9.1.8 Tracked-File Inventory

The repository tracks exactly ten files. Six serve the service or its verification; four are unrelated artifacts that neither `npm start` nor `npm test` loads, and each is recorded so a reader does not mistake it for part of the design.

| Path | Role | Loaded by `npm start` or `npm test` |
| --- | --- | --- |
| `src/server.js` | The entire service: routes, greeting policy, `CONNECT` handling, diagnostics, start-up | Yes, both |
| `test/server.test.js` | The twenty-test contract suite and its helpers | Yes, `npm test` |
| `package.json` | Identity, `engines.node`, `start` and `test` scripts, empty dependency maps | Yes, both (via npm) |
| `package-lock.json` | `lockfileVersion` 3, root package entry only | Read by npm, not by Node |
| `README.md` | Operator documentation and the response matrix | No |
| `blitzy/documentation/Project Guide.md` | Project status, verification evidence, risks and its own appendices | No |
| `submod.py` | Unrelated Python sample: `print_hi(name)` prints a fixed `Hello Blitzy User, From Wulf 2` | No |
| `test/main.py` | IDE-generated Python sample printing `Hello Blitzy`; defines no tests | No |
| `test/README.md` | Seven-byte placeholder heading `# sub_1` | No |
| `SubMod121426` | One-byte root file containing `1` | No |

### 9.1.9 Recorded Verification Evidence

| Measurement | Value | Provenance |
| --- | --- | --- |
| Suite result | 20 tests, 20 pass, 0 fail, exit 0 | `npm test`, `README.md:128-131` |
| Suite duration | 828 ms and 881 ms in two runs of this checkout; about 0.97 s on macOS arm64 | This checkout; `blitzy/documentation/Project Guide.md` §3 |
| Coverage of `src/server.js` | 97.26% lines, 92.86% branches, 82.35% functions | `--experimental-test-coverage`; guide §3 |
| Runtimes exercised | Node.js 20.20.2 and 22.23.3 (recorded), 22.23.5 (this checkout) | Guide §3, §10.D; measured here |
| npm used | 10.8.2 in the recorded run, 11.21.3 in this checkout; `lockfileVersion` 3 either way | Guide §3; `package-lock.json:4` |
| Runtime and development dependencies | 0 and 0; the lockfile resolves only the root package | `package.json:10-11`, `package-lock.json:6-15` |
| Load run | 1.63 million requests, zero errors; resident memory plateaued near 136 MiB while uploading 128 MiB–4 GiB bodies | Guide §4 |
| Rejected-`CONNECT` lifetime | About 5.0 s from hand-off, measured with a raw-socket probe; no automated timing assertion exists | Guide §4, §6 risk 5 |
| Documented work estimate | 71 of 80 hours complete (88.8%); 9 hours of verification and decisions outstanding | Guide §1.2, §2 |

Two verification claims carry no evidence and are reported as such: Windows and Linux behaviour was never executed, so portability is about 60% verified and macOS arm64 is the only tested host; and the five-second `CONNECT` cap has a manual probe but no regression test, which the project guide records as open risk 5. Node.js 20 reached end of life on 2026-04-30 while `engines.node` still admits it, which the guide records as risk 1.


## 9.2 Glossary

Terms are defined as this specification uses them, in the sense the code implements. A term whose plain-English meaning would mislead a reader of `src/server.js` or `README.md` carries the code-level distinction.

| Term | Definition |
| --- | --- |
| Allowlist (error code) | The frozen fourteen-entry `KNOWN_ERROR_CODES` table (`src/server.js:71-86`). An error's `code` is printed only when it strictly equals one of those literals, so a caller-supplied string can never reach a log line. |
| Body drain | Discarding a request body chunk by chunk with `req.resume()` and buffering none of it (`src/server.js:258`), so a `405` to a `POST` that is still uploading is written promptly. |
| Byte-accurate `Content-Length` | A length computed with `Buffer.byteLength(body, 'utf8')` (`src/server.js:131`), which counts UTF-8 bytes rather than characters: `Hello, Zoë!` is 11 characters and 12 bytes. |
| Code point | One Unicode scalar value, counted by `Array.from(name).length` (`src/server.js:119`). The 50-character name limit counts code points, so 😀 is one and 👨‍👩‍👧 is five. |
| CommonJS | The module system the package declares with `"type": "commonjs"` (`package.json:6`), using `require` and `module.exports` under `'use strict'`. |
| `CONNECT` rejection | The raw `405` (on `/`) or `404` (anywhere else) written straight to the socket by `rejectConnect`, which opens no tunnel and bounds the socket at five seconds from hand-off (`src/server.js:196-232`). |
| Contract-complete | A service whose every observable response — status, headers, exact bytes — is both documented and asserted by a test, leaving no undocumented behaviour for a client to discover. |
| Diagnostic stage | One of four fixed literals (`routing`, `greeting`, `responding`, `connect`) that names where a fault occurred, so a log line identifies the phase without naming the request. |
| Dual-stack bind | The result of calling `listen(port)` with no host argument (`src/server.js:354`), which binds the unspecified address — `::` or `0.0.0.0` — so `localhost` answers over both IPv4 and IPv6 and the service is reachable from the local network. |
| `EADDRINUSE` | The Node error code for a port already bound by another process. The service turns it into the message `Port <port> is already in use. …` and exit code 1 (`src/server.js:336-339`). |
| Fail-closed recovery | The rule that a fault produces either a whole `500 Something went wrong.` or a destroyed connection, never a partial or second status line (`src/server.js:285-298`). |
| Frozen table | A lookup object wrapped in `Object.freeze` at module scope — `MESSAGES`, `ERROR_LABELS`, `KNOWN_ERROR_CODES` — so response text and diagnostics cannot drift at run time (`src/server.js:46-86`). |
| Grapheme | A user-perceived character, which may comprise several code points. Deliberately not used: grapheme counting via `Intl.Segmenter` depends on the ICU build, so the limit counts code points instead. |
| Half-close | Ending only the server's side of a socket with `socket.end()` after writing the raw `CONNECT` reply (`src/server.js:219`), so a client with unread input is not reset. |
| Header guarantee, the common three | `Content-Type: text/plain; charset=utf-8`, `X-Content-Type-Options: nosniff` and a byte-exact `Content-Length`, present on every response the service generates, raw `CONNECT` replies included (`src/server.js:127-135`). |
| Keep-alive | Reuse of one TCP connection for successive requests, supplied by Node with a five-second idle timeout and advertised as `Keep-Alive: timeout=5`. |
| Literal-only diagnostics | Log lines assembled solely from fixed text, a stage literal, a class label and an allowlisted code — never a message, stack, `err.name`, URL, header or address (`src/server.js:152-183`). |
| Loopback-only test binding | The suite's rule that every server and client it creates binds `127.0.0.1` on a port the OS assigns at run time, so no run needs DNS, IPv6 ordering or a free port 3000 (`test/server.test.js:38`). |
| `MESSAGES` table | The frozen object holding all five fixed bodies (`src/server.js:46-52`); the only source of response text other than the `'Hello, ' + name + '!'` concatenation. |
| `nosniff` | The `X-Content-Type-Options: nosniff` header, which forbids a browser from reinterpreting the response as HTML or any other type and is what makes the unescaped name echo safe. |
| Policy injection seam | The single optional parameter of `createServer`, `options.greet`, which replaces the greeting function when it is a function (`src/server.js:249`). Tests use it to force the `500` paths through the real error boundary. |
| Precedence | The fixed order in which failing checks are answered: path first, then method, then name — `404`, then `405`, then `400`, then `200` (`src/server.js:20`, `:262`). |
| Raw response framing | Building an HTTP/1.1 response as text — status line from `http.STATUS_CODES`, headers, `\r\n\r\n`, body — because Node's response machinery no longer owns a `CONNECT` socket (`src/server.js:186-193`). |
| Requirement baseline | The recorded set of planned requirements and their identifiers, against which the project guide reports 26 of 27 complete with one partial; this specification cites its identifiers in the form `D24`. |
| Response matrix | The twelve-row table in `README.md:277-289` mapping each request shape to its status, extra headers and body — the readable form of what the suite asserts. |
| Runtime built-in | A module shipped with Node.js and imported with the `node:` prefix — `node:http` in the service; `node:test`, `node:assert`, `node:net`, `node:path` and `node:child_process` in the tests. No package is installed. |
| Statelessness | Holding nothing between requests: module scope contains only constants, frozen tables and function declarations, and no request datum is stored, written to disk or logged (`src/server.js:28-29`). |
| Success criteria 1–7 | The seven manual acceptance checks the project records and executes on each target host; all pass on macOS, none has been run on Windows or Linux. |
| Trust boundary | The edge at which a caller would be identified or restricted. None exists inside the service; identity and reachability must be supplied by a fronting proxy or host firewall. |
| Tunnel | A bidirectional relay to an arbitrary host that an HTTP proxy would open on `CONNECT`. The service refuses every such request, so it can never act as a proxy or an outbound pivot. |
| UTF-16 unit | The element `String.prototype.length` counts. A supplementary-plane code point such as 😀 occupies two, which is why the length rule uses `Array.from` instead (`src/server.js:116-119`). |
| Zero-dependency posture | Both dependency maps empty and a lockfile that resolves only the root package, so `npm ci --offline` downloads nothing and no supply chain exists to audit or patch (`package.json:10-11`). |


## 9.3 Acronyms

Each acronym is expanded as this document uses it. Where the expansion alone would not convey the technical meaning, the third column records the specific sense.

| Acronym | Expansion | Use in this document |
| --- | --- | --- |
| ACL | Access Control List | Recorded as absent; no policy file or grant is read (`src/server.js:323` is the only environment read) |
| API | Application Programming Interface | The programmatic surface `{ createServer, greet }`, and the API-security frameworks considered as inapplicable |
| ASVS | Application Security Verification Standard | OWASP's control catalogue, not claimed anywhere in this repository |
| BOM | Byte Order Mark | `U+FEFF`, one of the characters `String.prototype.trim()` removes from a name's ends |
| CDK | Cloud Development Kit | An infrastructure-as-code toolkit named only to record that no such project exists |
| CI/CD | Continuous Integration / Continuous Delivery | The pipeline class absent from the repository; the gates a pipeline would run are documented manually |
| CIS | Center for Internet Security | Host-benchmark guidance, out of scope because the service ships no host configuration |
| CORS | Cross-Origin Resource Sharing | Not implemented; no `Access-Control-*` header is emitted and `OPTIONS /` returns `405` |
| CRLF | Carriage Return, Line Feed (`\r\n`) | The line terminator of the hand-built HTTP/1.1 framing in `rawResponse` |
| CSP | Content Security Policy | No `Content-Security-Policy` header is set, and none is needed while every body is plain text |
| DNS | Domain Name System | Not required by the tests, which address `127.0.0.1` directly |
| EOL | End of Life | The status of the declared minimum runtime, Node.js 20, since 2026-04-30 |
| GDPR | General Data Protection Regulation | The EU/UK regime whose duties attach to whoever deploys the service, not to the code |
| HIPAA | Health Insurance Portability and Accountability Act | A regulated-use regime the service evidences no control mapping for |
| HSTS | HTTP Strict Transport Security | No `Strict-Transport-Security` header; TLS is terminated upstream or not at all |
| HTML | HyperText Markup Language | Never generated; an HTML name is echoed literally as plain text (`test/server.test.js:1130-1136`) |
| HTTP | Hypertext Transfer Protocol | The only protocol served, at version 1.1 |
| HTTPS | HTTP Secure | Absent; `node:https` is never imported and no certificate exists |
| IaC | Infrastructure as Code | Recorded as absent: no Terraform, CloudFormation, Pulumi or CDK artifact |
| ICU | International Components for Unicode | The library behind `Intl.Segmenter`, whose build variance is why counting uses code points |
| IP | Internet Protocol | The layer beneath the listener, which accepts connections on every address |
| IPv4 | Internet Protocol version 4 | `127.0.0.1` is the address the test suite binds |
| IPv6 | Internet Protocol version 6 | `::1` reaches the same dual-stack listener as IPv4 `localhost` |
| ISO/IEC 27001 | International Organization for Standardization / International Electrotechnical Commission 27001 | An information-security standard the repository claims no certification against |
| JSON | JavaScript Object Notation | Never produced or consumed; `package.json` and the lockfile are the only JSON artifacts |
| JWT | JSON Web Token | Recorded as absent; no token of any scheme is parsed |
| KDF | Key Derivation Function | Recorded as absent; no cryptographic API is called |
| KPI | Key Performance Indicator | The measured indicators in section 1.2.3: pass rate, suite duration, coverage, defect count |
| KiB / MiB / GiB | Kibibyte / Mebibyte / Gibibyte | Binary size units for the 16 KiB request-head cap and the 128 MiB–4 GiB body-drain test |
| LTS | Long Term Support | The maintained Node.js release lines recommended in place of end-of-life 20: 22 and 24 |
| MAC | Message Authentication Code | Recorded as absent alongside every other cryptographic primitive |
| MIME | Multipurpose Internet Mail Extensions | The media-type system behind `Content-Type: text/plain; charset=utf-8` and the `nosniff` control |
| N/A | Not Applicable | The determination recorded for security architecture, UI and infrastructure sections where nothing exists to document |
| NBSP | Non-Breaking Space (`U+00A0`) | Removed from a name's ends by `trim()`, unlike ZERO WIDTH SPACE |
| OAuth | Open Authorization | Recorded as absent; no authorization framework of any kind is implemented |
| ORM | Object-Relational Mapper | Recorded as absent; no database or query layer exists |
| OS | Operating System | The layer that assigns test ports, supplies the socket stack and receives the exit code |
| OWASP | Open Worldwide Application Security Project | The risk catalogue against which applicability is assessed in section 6.4.7 |
| PCI DSS | Payment Card Industry Data Security Standard | A regulated-use regime the service evidences no control mapping for |
| PID | Process Identifier | Used only in the documented procedure for stopping a backgrounded server |
| RBAC | Role-Based Access Control | Recorded as absent; no role, group, scope or claim concept exists |
| RST | Reset (TCP segment) | What a `destroy()` with unread input sends, which is why the `CONNECT` path half-closes instead |
| SCA | Software Composition Analysis | The dependency-scanning class made unnecessary by an empty dependency graph |
| SLA | Service Level Agreement | None exists; the specification states measured behaviour only |
| SOC 2 | System and Organization Controls 2 | An attestation the repository does not hold or claim |
| SSRF | Server-Side Request Forgery | The abuse class that refusing `CONNECT` removes, because no outbound socket is ever opened |
| TCP | Transmission Control Protocol | The transport beneath the listener, whose handshake is the only admission test a caller passes |
| TLS | Transport Layer Security | Absent in-process; must be terminated by a fronting proxy if traffic leaves a trusted network |
| UI | User Interface | Not applicable: the service returns plain text to an HTTP client and ships no browser interface |
| URI | Uniform Resource Identifier | Used in the narrow sense of the request target the service splits at the first `?` |
| URL | Uniform Resource Locator | The request target; split by hand rather than with `new URL`, which throws on `//` |
| UTF-8 | Unicode Transformation Format, 8-bit | The response charset and the basis of every `Content-Length` figure |
| UTF-16 | Unicode Transformation Format, 16-bit | The unit `String.prototype.length` counts, which the code-point rule deliberately avoids |
| WHATWG | Web Hypertext Application Technology Working Group | The standards body whose `URLSearchParams` decoding semantics the service inherits |
| YAML | YAML Ain't Markup Language | The format of every pipeline, orchestration and compose file the repository does not contain |


## 9.4 References

- `src/server.js` — the single source of every constant, message, header, status, diagnostic template, error allowlist and line reference in this section: the limits (`:35`, `:38`, `:40`, `:43`), `MESSAGES` (`:46-52`), `ERROR_LABELS` and `KNOWN_ERROR_CODES` (`:59-86`), `greet` (`:109-124`), `textHeaders`/`send` (`:126-141`), `splitTarget` (`:143-150`), `describeError`/`logSafely` (`:152-183`), `rawResponse` (`:186-193`), `rejectConnect` (`:196-232`), `createServer` with the `options.greet` seam (`:248-303`), `handleRequest` (`:252-299`), `parsePort`/`start` (`:307-357`), the `require.main` guard (`:361-363`) and the exports (`:365`)
- `src/` — confirmed the service is one file with a single `node:http` import and no second code path
- `test/server.test.js` — the twenty tests T1–T20 and their line ranges used in the inventory (`:871`–`:1757`), plus the harness constants `SERVER_PATH` (`:32`), `HOST` (`:38`), `TEXT_TYPE` (`:40`), the five body literals (`:43-47`), `IO_TIMEOUT_MS` (`:58`), the per-test and per-cleanup timeouts (`:60-70`) and `UNEXPECTED_ERROR_LOG` (`:72`)
- `test/` — confirmed the folder holds exactly one test asset and two non-test placeholders
- `test/main.py` — the five-line Python sample that prints `Hello Blitzy` and defines no tests
- `test/README.md` — the seven-byte placeholder heading `# sub_1`
- `submod.py` — the unrelated Python `print_hi` demo, retained in the tree but never loaded
- `SubMod121426` — the one-byte root file containing `1`
- `README.md` — the response matrix (`:277-289`), the common-three header guarantee (`:266-275`), name handling including the emoji and normalisation examples (`:296-307`), path and method rules including `HEAD` semantics (`:309-322`), the runtime baseline and end-of-life note (`:6-14`), the test summary and exit status (`:115-149`), and the troubleshooting messages (`:327-362`)
- `package.json` — `"type": "commonjs"`, `"engines": { "node": ">=20" }`, the two scripts, and both empty dependency maps (`:6-11`)
- `package-lock.json` — `lockfileVersion` 3 with the root package as its only entry, establishing the zero-dependency posture
- `blitzy/documentation/Project Guide.md` — the recorded verification evidence quoted here: runtimes and npm versions (`§3`, `§10.D`), suite and coverage results (`§3`), the load and `CONNECT`-lifetime probes (`§4`), the command and port references (`§10.A-B`), the environment-variable reference (`§10.E`), the developer tools guide (`§10.F`), the glossary (`§10.G`), the 71-of-80-hour estimate (`§1.2`, `§2`) and open risks 1, 5, 6 and 7 (`§6`)
- `blitzy/` and `blitzy/documentation/` — confirmed the documentation branch holds one Markdown file and no code or configuration
- Repository root (checked out at `fd249c3`) — the ten tracked files verified with `git ls-files`, and the runtime measurements taken for section 9.1: body byte lengths, `http.maxHeaderSize` 16384, `keepAliveTimeout` 5000, `requestTimeout` 300000, `headersTimeout` 60000, the 35-entry `http.METHODS` list, and `trim()` behaviour on NBSP, BOM and ZERO WIDTH SPACE
- Sections 1.2, 1.3, 2.1, 3.2, 3.6, 6.4 and 8.1 of this specification — consulted to keep the terminology, feature identifiers, technology choices and recorded absences consistent with the material the Appendices consolidate
- No web sources were required: every fact above is verifiable from the checkout or was measured in it.


