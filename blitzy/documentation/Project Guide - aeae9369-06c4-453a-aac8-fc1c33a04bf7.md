# 1. Executive Summary

## 1.1 Project Overview

The front page of the hello-service repository — a zero-dependency Node.js HTTP greeting service — now carries the product name and nothing else. The change replaced the repository-root `README.md` with exactly sixteen bytes reading `NEW PRODUCT TEST` and made no other modification: no source file, manifest, test, configuration, gate or secret was touched. Its audience is whoever opens the repository — contributors, reviewers and repository hosts. The impact is a deliberately empty product placeholder in place of 362 lines of service documentation, delivered without disturbing the service. Scope is one path, one line, and the byte-level evidence that proves it.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 60% Complete
    "Completed Work (3h)" : 3
    "Remaining Work (2h)" : 2
```

| Metric | Hours |
|---|---|
| Total Hours | 5.0 |
| Completed Hours (Baseline: Human with agentic-assist) | 3.0 |
| Remaining Hours | 2.0 |
| Percent Complete | 60% (3.0 / 5.0 = 60%) |

The 5.0 hours cover the scoped front-page replacement and its acceptance evidence, plus two path-to-production gaps: criterion 2's acceptance form and documentation parity.

## 1.3 Key Accomplishments

- ✅ Front page replaced with exactly sixteen bytes, `NEW PRODUCT TEST`, with no trailing newline, byte-order mark or carriage return.
- ✅ Complete replacement: the 13,019-byte, 362-line service document is gone with no line of it surviving.
- ✅ Change surface proven: `README.md` is the only path differing from `origin/main`; the six other tracked paths are byte-identical.
- ✅ Write reproducibility: the delivered bytes match the single permitted write, and re-running it is idempotent.
- ✅ Rendered shape: one unmarked paragraph — no heading, badge, section, table, link or code fence.
- ✅ Nothing added around it: no dependency, manifest, configuration, pipeline, lint gate, hook or secret.
- ✅ Service intact: the unaffected package still passes its 20-case suite (97.26% line coverage) and serves every documented response shape at runtime.

## 1.4 Critical Unresolved Issues

Three open items remain against the 24 requirements this work was scoped against: two need engineering work (2.0 hours, Section 2.2) and one is a decision.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| Acceptance criterion 2's literal command (`git status --porcelain` printing exactly one entry) cannot reproduce in a delivered, committed state — it prints zero entries | A harness that string-matches that command reports a correct deliverable as a failure; the substance of the criterion — one changed path versus the pre-change baseline — holds and is verifiable | Release engineer | 1.0 h |
| The in-repo `blitzy/documentation/Project Guide.md` still describes the replaced 362-line front page, including citations to `README.md:273` and `README.md:352-355` that no longer exist | Repository documentation contradicts the front page and misdirects anyone following it | Repository owner | 1.0 h |
| No automated guard detects byte drift of the sixteen-byte contract; nothing in the repository reads or lints `README.md` | A future edit can silently break the contract, and only review catches it | Repository owner | Decision (no engineering hours) |

## 1.5 Access Issues

No access issues identified. The change needs no credential, connection string or third-party API; the only network use was the dependency audit, which succeeded.

## 1.6 Recommended Next Steps

1. [High] Restate acceptance criterion 2 as a baseline-relative change-surface check (`git diff --name-status <baseline> HEAD`) and re-verify it (1.0 h).
2. [Medium] Refresh the front-page statements and dead line citations in `blitzy/documentation/Project Guide.md` (1.0 h).
3. [Low] Add the byte check to the release checklist: `wc -c < README.md` = 16 and `printf '%s' 'NEW PRODUCT TEST' | cmp - README.md`.
4. [Low] Decide whether real front-page documentation is the next request; today's placeholder is deliberate.

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Front-page content replacement and replace-or-create semantics | 0.50 | Plan 0.1.1 / 0.1.2 / 0.2.1: the single truncate-or-create write, and the proof that the 13,019-byte predecessor left no surviving byte |
| Criterion-1 acceptance evidence | 0.50 | Plan 0.1.4: the exact-byte protocol — `cat`, byte count, line count, octal and hex dumps, comparison against the permitted write, and blob-hash identity between the working tree, the index and `HEAD` |
| Change-surface and non-disturbance verification | 1.00 | Plan 0.1.3 / 0.2.1 / 0.2.2 / 0.7: enumerating all seven tracked paths, proving the six untouched blobs identical to `origin/main`, searching for backup or alternate front-page paths, and running the untouched package's 20-case suite as continuity evidence |
| Criterion-2 change-surface reading and single-write reproducibility | 0.50 | Plan 0.1.4 / 0.6.1: the baseline-relative reading of the change surface, idempotence of the write, and the diagnosis of why the literal porcelain listing is empty |
| Placeholder shape, scope exclusions and deliverable-set confirmation | 0.50 | Plan 0.2.3 / 0.5 / 0.6.4 / 0.8.2 / 0.9: rendered-shape byte census, empty dependency and manifest state, absence of any pipeline, lint gate, hook, secret or companion document |
| **Total** | **3.00** | |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Acceptance criterion 2 restated as a baseline-relative change-surface check, then re-verified and recorded | 1.0 | High |
| Front-page documentation parity: refresh the front-page statements and dead `README.md` line citations in `blitzy/documentation/Project Guide.md` | 1.0 | Medium |
| **Total** | **2.0** | |

## 2.3 Hours Calculation

- Completed hours: 0.50 + 0.50 + 1.00 + 0.50 + 0.50 = **3.00**
- Remaining hours: 1.00 + 1.00 = **2.00**
- Total project hours: 3.00 + 2.00 = **5.00**
- Completion: 3.00 / 5.00 × 100 = **60%**

Confidence is high on the completed side: every hour maps to work whose result is observable in the tree or in a command's output. Confidence is medium on the remaining side, because the documentation refresh depends on how much of the in-repo guide a reviewer chooses to rewrite, and the criterion-2 task assumes one settled decision rather than a debate about acceptance wording.

# 3. Test Results

Every result below was produced by running the command in this checkout at `HEAD` `e09f9b5`.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Front-page content contract | Shell assertions (`cat`, `wc -c`, `wc -l`, `od`, `cmp`, `git hash-object`, character census) | 11 checks | 11 | 0 | n/a — no instrumented source | The front page holds exactly the sixteen requested bytes, with no terminator, no byte-order mark, no carriage return and no markup |
| Change surface and path discipline | `git` assertions (`status`, baseline diff, diff filter, blob identity, backup-path search, stash/staged/untracked counts) | 24 checks | 24 | 0 | n/a — no instrumented source | `README.md` is the only path that differs from `origin/main`, and nothing was added, deleted or renamed beside it |
| Repository test suite (hello-service) | `node:test` via `npm test` | 20 tests | 20 | 0 | `src/server.js` 97.26% lines, 92.86% branches, 82.35% functions; all files 93.66 / 87.14 / 89.94 | The service the repository carries still satisfies all twenty of its specified behaviours after the front-page change |
| Module syntax gate | `node --check` | 2 files | 2 | 0 | n/a | Both JavaScript files parse cleanly and the change disturbed nothing that compiles |
| Dependency audit | `npm audit --audit-level=low` | 1 audit | 1 | 0 | 0 vulnerabilities found | No vulnerable dependency is introduced, because the change adds no package at all |

**Not Covered**

- **The front page is exercised by no automated test.** Nothing in the repository reads, lints, builds, tests or serves `README.md` — there is no CI workflow, no Markdown linter, no pre-commit hook — so future byte drift of the sixteen bytes is caught by review alone. A human should add the two-command byte check to the release checklist before the front page is edited again.
- **The rendered appearance was established from the bytes, not from a renderer.** A byte census shows a single unterminated line with no Markdown block or inline openers, which any host renders as one plain paragraph; the visual projection should be eyeballed once on the host that displays the repository.
- **The replaced content is not recoverable through any test.** Completeness of the replacement rests on the byte counts and on the absence of surviving fragments, so anyone who needs the previous front page must read it from history (`git show d05a44e:README.md`).
- **Five regions of the service remain unexercised:** `src/server.js` lines 309-310, 313-314, 341-342, 346-348 and 355 — the paths where writing a 500 response itself fails, or where headers were already sent.
- **No test asserts behaviour under a line-ending-converting checkout.** This Windows clone runs with `core.autocrlf=true`, harmless today because the file contains no newline to translate, but nothing in the suite would catch an edit that adds one.

# 4. Runtime Validation & UI Verification

- ✅ **Service start-up** — `npm start` with `PORT` set and `node src/server.js` with `PORT` unset (port 3000) both print `Listening on http://localhost:<port>` and bind; each was stopped afterwards and the port confirmed released.
- ✅ **`GET /`** — 200, `Content-Type: text/plain; charset=utf-8`, `Content-Length: 13`, `X-Content-Type-Options: nosniff`, body `Hello, world!`.
- ✅ **`GET /?name=Ada`** — 200, `Content-Length: 11`, body `Hello, Ada!`.
- ✅ **`GET /?name=` with 51 code points** — 400, `Content-Length: 36`, body `Name must be 50 characters or fewer.`
- ✅ **`GET /about`** (unknown path) — 404, `Content-Length: 10`, body `Not found.`
- ✅ **`POST /`** — 405 with `Allow: GET`, `Content-Length: 19`, body `Method not allowed.`
- ✅ **`GET /?name=<b>hi</b>`** — 200, body `Hello, <b>hi</b>!` returned unescaped as plain text with `nosniff`.
- ✅ **Start-up failure paths** — `PORT=abc` exits 1 with `Invalid PORT "abc": expected a whole number from 0 to 65535.`; a second server on an occupied port exits 1 with `Port 3143 is already in use. Stop the other process or set PORT to a free port.`
- ⚠️ **Front page** — no runtime surface: no code path in the repository reads or serves `README.md`, so there is no screen, route or flow to drive, and its shape is established from its bytes rather than from a renderer.

Nothing else in this repository exists to exercise at runtime: there is no authentication or session flow, no external service integration, no database, no message broker and no scheduled job. The front page was not opened in a browser, because no part of the repository renders it and no host rendering is part of the deliverable.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| # | Deliverable / Requirement | Benchmark | Status | Progress | Evidence |
|---|---|---|---|---|---|
| 1 | Front-page content contract (plan 0.1.1) | Exact-byte contract | ✅ PASS | ██████████ 100% | `wc -c` 16, `wc -l` 0, `od -An -tx1` = `4e 45 57 20 50 52 4f 44 55 43 54 20 54 45 53 54` |
| 2 | Replace, never append (0.1.2) | No surviving prior content | ✅ PASS | ██████████ 100% | `git diff --numstat d05a44e HEAD` = `1 362 README.md`; no prior line present |
| 3 | Change-surface minimality (0.1.3, 0.8.2) | One path, nothing else disturbed | ✅ PASS | ██████████ 100% | `git diff --name-status d05a44e HEAD` = `M README.md`; exclude-README and add/delete/rename filters empty |
| 4 | Delivery form: unstaged single porcelain entry (0.1.3, 0.12.1) | Working-tree modification, never staged | ⚠️ PARTIAL | █████░░░░░ 50% | `git status --porcelain` prints 0 entries; the change is committed as `e09f9b5` |
| 5 | Acceptance criterion 1 (0.1.4) | Text and nothing else | ✅ PASS | ██████████ 100% | `cat`, `wc -c` 16, `wc -l` 0, `od -An -c` sixteen characters and no `\n` |
| 6 | Acceptance criterion 2 (0.1.4) | Exactly one listed path, no other | ⚠️ PARTIAL | █████░░░░░ 50% | Baseline-relative change surface is one path; the literal listing is empty |
| 7 | Placeholder and rendered shape (0.2.3, 0.6.4) | One plain paragraph, no structure | ✅ PASS | ██████████ 100% | 0 heading lines, 0 markup tokens, 3 words, charset `A-Z` plus space |
| 8 | Single write, reproducible and idempotent (0.6.1) | Delivered bytes equal the permitted write | ✅ PASS | ██████████ 100% | `printf '%s' 'NEW PRODUCT TEST' \| cmp - README.md` exit 0; blob `ea93ee3d` in working tree, index and `HEAD` |
| 9 | Path specification, no backup or alternate path (0.7.1, 0.7.2) | Root `README.md` only | ✅ PASS | ██████████ 100% | mode 100644; `find -iname 'readme*'` returns only `./README.md` |
| 10 | No dependency, stack or manifest change (0.5) | Empty dependency state | ✅ PASS | ██████████ 100% | `package.json` and `package-lock.json` byte-identical to `origin/main`; `npm audit` found 0 vulnerabilities |
| 11 | Scope exclusions byte-identical (0.8.2) | Source, tests, config, gates, other docs untouched | ✅ PASS | ██████████ 100% | six other tracked blobs identical to `origin/main`; no pipeline, lint, hook, secret or companion file added |
| 12 | Deliverable set, gates, rules and secrets (0.9.1, 0.10, 0.11, 0.12.2) | One deliverable, no gate added, no secret | ✅ PASS | ██████████ 100% | one committed path; no user Rules exist; secret-pattern scan 0 hits; no test, linter or pipeline added |

## 5.2 AAP & Rule Divergences and Gaps

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|
| Plan 0.1.3, 0.1.4 criterion 2, 0.6.1, 0.2.1 and 0.12.1: the change remains an unstaged working-tree modification, `git status --porcelain` prints exactly one accepted entry (` M README.md` or `?? README.md`), the staged forms `M  `/`A  ` are failures, and no path is staged | The change is commit `e09f9b5` on top of `d05a44e`. `git status --porcelain` prints zero entries, and the file passed through the index (`git show --name-status HEAD` = `M README.md`). The single-path change surface holds against the baseline | The delivery model accepts only committed work, so an uncommitted file would never reach the pull request. Criterion 2 was verified as written against the unstaged tree before the commit (` M README.md`, count 1), and no user Rule exists that could override the plan (plan 0.10) | Criterion 2's literal command is not reproducible in a delivered state; a harness that string-matches it reports a correct deliverable as failed. The substance is intact and verifiable baseline-relative | Restate criterion 2 as a baseline-relative change-surface check and re-verify — 1.0 h (Section 2.2, High) |
| The user's request, carried by plan 0.1.1 and 0.2.3: `README.md` reads `NEW PRODUCT TEST` and nothing else, with every other file left as it was (plan 0.8.2) | The front page is the sixteen-byte placeholder. `blitzy/documentation/Project Guide.md`, byte-identical to `origin/main` as required, still describes the replaced 362-line service front page and cites `README.md:273` and `README.md:352-355`, which no longer exist | Sanctioned: the request fixes the front page's content verbatim and forbids any other change, so the other documentation could not be updated in the same change | Repository documentation now contradicts the front page and misdirects a reader who follows its install, run and troubleshooting sections | Refresh the front-page statements and dead line citations — 1.0 h (Section 2.2, Medium) |
| Plan 0.1.5: the authoring checkout held no files and was not a Git working tree, so the plan asserts nothing about the front page's prior existence, size or tracked status | The change landed in a Git work tree holding seven tracked paths, with a 13,019-byte front page present; the replace branch of plan 0.1.2 applied rather than the create branch | The plan was authored before the checkout held the hello-service package; the assertion is descriptive and binds nothing | None: no requirement depends on the statement, and the single write of plan 0.6.1 covers replace and create identically | No action |

**Criterion 2's acceptance form — the release-blocking divergence.** The plan asks for a single unstaged entry in `git status --porcelain`, which only exists between the write and the commit. Once the change is delivered as commit `e09f9b5`, the working tree is clean and the command prints nothing. Anyone who re-runs the acceptance command literally, on `d05a44e..HEAD`, therefore sees exactly the output that a missing change would produce. The evidence that settles it is one command: `git diff --name-status d05a44e HEAD` returns `M  README.md` and nothing else, and `git diff --name-status d05a44e HEAD -- . ':!README.md'` is empty. The decision the owner needs to take is whether acceptance is the change surface between `d05a44e` and `HEAD`, or whether the plan's wording is republished — either way, re-run the chosen check and record it.

**Front-page documentation parity.** The request was explicit that only the front page change, so the in-repo project guide stayed byte-identical while the document it describes disappeared. Twenty of its lines refer to the front page, several of them instructionally: it tells a reader that the README documents install, run, `PORT` handling per shell, a behaviour matrix and troubleshooting, and it pins claims to `README.md:273` and `README.md:352-355` — line numbers that no longer resolve against a one-line file. The service itself is unaffected. What is needed is a documentation decision, not a code change: either describe the front page as a deliberate placeholder or bring the follow-up documentation request forward, and update the dead citations either way.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| Byte drift of the sixteen-byte contract goes unnoticed | Technical | Medium | Low | Two-command byte check in the release checklist (`wc -c < README.md` = 16; `printf '%s' 'NEW PRODUCT TEST' \| cmp - README.md`); no repository gate exists to enforce it | Accepted |
| A future edit made in a `core.autocrlf=true` checkout adds a newline that checks out as CRLF | Technical | High | Low | Re-check `git hash-object README.md` = `ea93ee3d…` and write the file byte-exactly with no terminator | Accepted |
| A literal criterion-2 harness fails a correct deliverable on a clean tree | Operational | High | Medium | Restate the acceptance check baseline-relative and re-verify it (1.0 h, Section 2.2) | Open |
| In-repo documentation drifts from the front page — present today in `blitzy/documentation/Project Guide.md` | Operational | Medium | High | Refresh the guide's front-page statements and dead `README.md` citations (1.0 h, Section 2.2) | Open |
| A developer arriving at the repository finds no install, run or test guidance on the front page | Operational | Medium | High | `package.json` scripts, the 20-case suite and the in-repo project guide carry the instructions; real front-page documentation is a separate request | Open by design |
| Injection, credential or supply-chain exposure introduced by the change | Security | Low | Very Low | The file's alphabet is `A-Z` plus space, nothing executes or interpolates it, no package was added, and `npm audit --audit-level=low` reports 0 vulnerabilities | Accepted |
| The untouched service regresses without detection | Integration | Low | Low | 20 of 20 tests pass at 97.26% line coverage, and the six unchanged paths are byte-identical to `origin/main` | Accepted |

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (3h)" : 3
    "Remaining Work (2h)" : 2
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Remaining Work by Priority
    "High — criterion 2 restated and re-verified (1h)" : 1
    "Medium — front-page documentation parity (1h)" : 1
```

| View | Completed | Remaining | Total |
|---|---|---|---|
| Hours | 3.0 | 2.0 | 5.0 |
| Percent of project hours | 60% | 40% | 100% |
| Priority split of remaining work | — | High 1.0 h, Medium 1.0 h | 2.0 h |

# 8. Summary & Recommendations

The repository now presents `NEW PRODUCT TEST` as its front page: exactly sixteen bytes, no trailing newline, no byte-order mark, no markup, on a path that is the only one differing from `origin/main`. The replacement retired a 13,019-byte, 362-line service document without a single line of it surviving, and it did so without touching the service it used to describe — the six other tracked paths are byte-identical to the baseline, the 20-case suite passes, and every documented HTTP response shape was confirmed against a running server. The assessment puts the delivered work at 3.0 hours of 5.0 total, or 60% complete.

Two items remain, together 2.0 hours. The first is an acceptance-form question rather than a code defect: criterion 2 asks for exactly one unstaged entry in `git status --porcelain`, which ceases to exist the moment the change is committed, so the check must be restated as "the only path differing from the pre-change baseline is `README.md`" and re-verified — one hour. The second is documentation parity: the in-repo `blitzy/documentation/Project Guide.md` still describes the front page that was replaced, down to line citations that no longer resolve against a one-line file — one hour. Nothing else is outstanding: no failing test, no compilation error, and no unresolved item in the delivered scope.

The critical path to production is short and entirely documentary. Restate and re-run the acceptance check so a reviewer of the pull request sees evidence that reproduces on a clean tree, refresh the project guide's front-page statements, and record the two-command byte check in the release checklist so the sixteen-byte contract is verified whenever the file is next edited. All three are decisions and edits around the change; none requires touching the front page itself, which is final.

Production readiness is confirmed for what the request defines as production: a repository whose front page reads the requested text and nothing else, with no other change to the code. The success measures are met — one deliverable, byte-exact, one changed path, every excluded category untouched, and the service verified intact. The caveats a reader should carry are the two open items above and the fact that the front page deliberately documents nothing about the service; both are scheduled work, not defects.

| Measure | Result |
|---|---|
| AAP requirements satisfied | 19 of 24 fully met, 5 partially met (all from the committed-delivery acceptance form), 0 not started |
| Paths changed | 1 of 7 tracked paths |
| Tests | 20 of 20 repository tests pass; 35 content and change-surface checks pass |
| Dependencies added | 0; audit reports 0 vulnerabilities |
| Hours | 3.0 completed of 5.0 total — 60% |

# 9. Development Guide

## System Prerequisites

- **Node.js 20 or newer** — `package.json` declares `"engines": { "node": ">=20" }`. Verified on v22.24.0 with npm 10.9.9.
- **npm** — used only for `npm ci`, `npm start` and `npm test`; the package has no dependencies.
- **Python 3.13** — only if you intend to run `submod.py`, a four-line standard-library stub that prints a greeting. Nothing else references it.
- **Git with git-lfs** — the repository's four hooks are stock Git LFS wrappers. Verified on git 2.56.1.windows.2 with git-lfs 3.8.1.
- **No database, broker, container runtime, VPN, environment variable or credential is required.**

## Environment Setup

Install the toolchain above and clone the repository; there is nothing else to configure. The service reads one optional environment variable, `PORT`:

```bash
# optional — defaults to 3000 when unset
export PORT=3000            # bash / zsh
$env:PORT = "3000"          # PowerShell
set "PORT=3000"             # cmd
```

## Dependency Installation

```bash
npm ci --offline
```

Expected output: `up to date in <1s`. The command downloads nothing, creates no `node_modules` directory and leaves `package-lock.json` byte-identical, because both `dependencies` and `devDependencies` are empty. `npm install` is equally safe if you prefer it.

## Build and Static Checks

There is no build step: Node executes the CommonJS sources directly. The read-only equivalents are:

```bash
node --check src/server.js
node --check test/server.test.js
```

Both exit 0 and print nothing. To confirm the front page still meets its contract:

```bash
wc -c < README.md                                   # 16
wc -l < README.md                                   # 0
printf '%s' 'NEW PRODUCT TEST' | cmp - README.md    # exit 0, no output
```

## Run the Test Suite

```bash
npm test                                            # 20 tests, 20 pass, 0 fail
node --test --experimental-test-coverage test/server.test.js
npm audit --audit-level=low                         # found 0 vulnerabilities
```

The coverage run reports `src/server.js` at 97.26% lines, 92.86% branches and 82.35% functions, with lines 309-310, 313-314, 341-342, 346-348 and 355 uncovered. The audit needs registry access; the tests do not.

## Application Startup

```bash
$env:PORT = "3144"; npm start       # PowerShell
PORT=3144 npm start                 # bash / zsh
node src/server.js                  # direct, reads PORT or defaults to 3000
```

Expected output on stdout:

```
Listening on http://localhost:3144
```

The process binds every interface and stays in the foreground; stop it with Ctrl+C so the port is released. There is no login, session or authentication flow.

## Verification Steps and Example Usage

With the server running, these are the responses it returns (observed on port 3141):

```bash
curl.exe -i http://localhost:3141/
# HTTP/1.1 200 OK
# Content-Type: text/plain; charset=utf-8
# Content-Length: 13
# X-Content-Type-Options: nosniff
#
# Hello, world!

curl.exe -s "http://localhost:3141/?name=Ada"                       # Hello, Ada!
curl.exe -s "http://localhost:3141/?name=0123456789012345678901234567890123456789012345678A9"
# Name must be 50 characters or fewer.        (400)
curl.exe -s -i http://localhost:3141/about                          # 404 Not found.
curl.exe -s -i -X POST http://localhost:3141/                       # 405 with Allow: GET
curl.exe -s "http://localhost:3141/?name=%3Cb%3Ehi%3C%2Fb%3E"       # Hello, <b>hi</b>!  (plain text, nosniff)
```

Use `curl.exe`, not `curl`: in PowerShell 5.1 `curl` is an alias for `Invoke-WebRequest` and prints a different response.

## Troubleshooting

| Symptom | Cause | Resolution |
|---|---|---|
| `Invalid PORT "abc": expected a whole number from 0 to 65535.` and exit code 1 | `PORT` is not a decimal integer in range | Set `PORT` to a number, or unset it to use 3000 |
| `Port 3143 is already in use. Stop the other process or set PORT to a free port.` and exit code 1 | Another process holds the port | Stop it, or choose a different `PORT`; find the holder with `(Get-NetTCPConnection -LocalPort 3143 -State Listen).OwningProcess` |
| `git status --porcelain` prints nothing even though the front page differs from the baseline | The change is committed, so the working tree is clean | Read the change surface instead: `git diff --name-status d05a44e HEAD` |
| An edit to `README.md` shows 17 bytes | A text editor appended a newline, and `core.autocrlf=true` checks it out as CRLF | Rewrite without a terminator, e.g. `printf '%s' 'NEW PRODUCT TEST' > README.md`; confirm with `wc -c` = 16 and `git hash-object README.md` = `ea93ee3d…` |
| `npm ci` cannot reach the registry | No network | Use `npm ci --offline`; the package has no dependencies |

# 10. Appendices

## A. Command Reference

| Purpose | Command |
|---|---|
| Install (offline, no dependencies) | `npm ci --offline` |
| Parse-check the sources | `node --check src/server.js` and `node --check test/server.test.js` |
| Run the test suite | `npm test` |
| Run the suite with coverage | `node --test --experimental-test-coverage test/server.test.js` |
| Audit dependencies | `npm audit --audit-level=low` |
| Start the service | `$env:PORT = "3144"; npm start` |
| Verify the front page's bytes | `wc -c < README.md`; `wc -l < README.md`; `printf '%s' 'NEW PRODUCT TEST' \| cmp - README.md` |
| Read the change surface | `git diff --name-status d05a44e HEAD` |
| Prove nothing else changed | `git diff --name-status d05a44e HEAD -- . ':!README.md'` |
| Read the replaced front page | `git show d05a44e:README.md` |

## B. Port Reference

| Port | Used by | Notes |
|---|---|---|
| 3000 | The service, when `PORT` is unset | Default; binds all interfaces |
| Any free port 0–65535 | The service, via `PORT` | A non-numeric or out-of-range value exits 1 |
| OS-assigned (127.0.0.1) | The test suite's in-process and lifecycle cases | Chosen by the OS, so `npm test` can run concurrently with a live server |
| 3141 / 3143 / 3144 | Verification runs described in this guide | Ordinary example ports; none is reserved |

## C. Key File Locations

| Path | Role |
|---|---|
| `README.md` | The repository front page — the sixteen-byte placeholder that is this change's whole deliverable |
| `src/server.js` | The HTTP service: `createServer`, `greet`, request routing and the `PORT` start-up path (327 lines) |
| `test/server.test.js` | The 20-case `node:test` suite covering the in-process, lifecycle and failure behaviour (1,668 lines) |
| `package.json` | Manifest: `start` and `test` scripts, `engines.node >= 20`, empty dependency sets |
| `package-lock.json` | Lockfile pinned to the manifest's empty dependency state |
| `submod.py` | A four-line standard-library Python stub, unreferenced by the service |
| `blitzy/documentation/Project Guide.md` | The in-repo project guide; its front-page statements still describe the replaced document |

## D. Technology Versions

| Tool | Version verified here | Constraint |
|---|---|---|
| Node.js | v22.24.0 | `engines.node >= 20` |
| npm | 10.9.9 | Any npm shipping with Node 20+ |
| Git | 2.56.1.windows.2 | Any recent Git |
| git-lfs | 3.8.1 | Only for the repository's four stock hooks |
| Python | 3.13.13 | Only for `submod.py` |
| Shell | PowerShell 5.1 on Windows Server 2025 | Commands above are given for PowerShell and bash |

## E. Environment Variable Reference

| Variable | Required | Default | Effect |
|---|---|---|---|
| `PORT` | No | `3000` | The port the service listens on. Read once at start-up; must be a decimal integer from 0 to 65535, otherwise the process prints `Invalid PORT "<value>": expected a whole number from 0 to 65535.` and exits 1 |

No other environment variable, secret or credential is read by this repository, and the front page's content depends on none.

## F. Developer Tools Guide

- **`node --test`** is the only test runner; there is no framework to install. Run a single case by name with `node --test --test-name-pattern "T14"`.
- **`--experimental-test-coverage`** prints per-file line, branch and function percentages and the uncovered line ranges; use it to see which error paths remain unexercised.
- **`npm audit --audit-level=low`** is meaningful here only as a regression check: with zero dependencies it must keep reporting `found 0 vulnerabilities`.
- **`curl.exe`** exercises the routes end to end; the suite already covers the same behaviour in process, so curl is for confirming a real listener, headers and body.
- **`git diff --name-status <baseline> HEAD`** is the reliable way to read a change surface once the work is committed; `git status --porcelain` shows only uncommitted work.

## G. Glossary

| Term | Meaning |
|---|---|
| Front page | The repository-root `README.md`, rendered by the host as the project's landing text |
| Placeholder | Content that deliberately carries no documentation, pending a later request |
| Byte-exact | Identical at the level of individual bytes, including the absence of a trailing newline |
| Change surface | The set of paths that differ between a baseline commit and the delivered commit |
| Baseline (`d05a44e`) | The commit the front page was replaced against; `git show d05a44e:README.md` reads the replaced document |
| Blob oid (`ea93ee3d…`) | Git's content hash for the delivered sixteen-byte file, identical in the working tree, the index and `HEAD` |
| `nosniff` | The `X-Content-Type-Options: nosniff` header, which stops a browser from guessing a different content type |
| `core.autocrlf` | Git's line-ending conversion setting; `true` here, harmless only because the file contains no newline |
| Code point | A Unicode character as counted by the 50-character limit on the greeting's `name` parameter |
