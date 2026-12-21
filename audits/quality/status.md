# Quality audit: pulse-status (2026-12-21)

## Scope

- Issue: lorenzh/pulse-meta#992, periodic code quality audit of `main` of pulse-status. The issue comments hold only the Factory claim; there are no decisions and no review feedback. No earlier quality audit of pulse-status exists at this path (`audits/security/status.md` is a security audit and was not used). Every finding below was found and checked on the commits listed here.
- Audit date: 2026-12-21 (UTC). Start 15:19:39 UTC.
- Examined commits:

| Repository | Commit | What was read |
| --- | --- | --- |
| pulse-status | `f220fbc27a2d733e583aba63e5949062f29d9861` | `main` (2026-11-09, "status: Name the code conventions in every target's AGENTS.md (#75)"): all of `src/`, `public/`, `README.md`, `docs/`, `AGENTS.md`, `package.json`, `bunfig.toml`. Installed, linted, typechecked, tested and run in a temporary copy. |
| pulse-config | `88996cb46fe723c4f7f395477e049029cd847c81` | `main`. pulse-status pins `04108fa0c67d9a79c0f6d1ade4dd78df3ad8a4a7`. `diff -q` of `eslint.config.js`, `biome.json`, `tsconfig.base.json` and `lefthook.yml` between the installed pin and the clone: identical. |
| pulse-kit | `ece6a8990350deed4e6b780adbdc4ee75b09a07b` | `src/`, for duplication. pulse-status pins `236df214f9df8658f2992dd6f7c100952c07102b`; the installed `src/settings.ts` and `src/secret-file.ts` were read, and `errorCode` in `secret-file.ts` is identical in the pin and on `main`. |
| pulse-contract | `baf6aece0df479986511df8a7c9ef3e7e39ddc49` | `src/client.ts` (no shared text for `FetchJsonError`). pulse-status pins `96f33aaa85188c0794dedca89035f9c5500f85ee`; the installed `src/version.ts` was read. |
| pulse-probe | `92f55df473d2032f8d7cc0ab8e393d84d108d9ba` | `src/settings.ts`, `src/client.ts`, `src/main.ts`, for duplication and consistency. |
| pulse-notify | `6f4efe1fc776f43e1ead8e0f24b688cc4aa56faa` | `src/config.ts`, `src/api.ts`, for duplication and consistency. |
| pulse-api | `8959e0469a7b7a16e2329e968a7c42e176d287c6` | `src/config-reload.ts`, for duplication. |
| pulse-console | `b6c737d49ba7e3fe734c332304cb908d7f820804` | `src/api-failure.ts`, `src/server.ts`, for duplication. |
| pulse-website | `a3077ad6b5ae9c680c8032501c0320b7765da6e8` | `grep` only, for duplication. |
| pulse-meta | `65b03892e525f495b338965dee780f35a440e0f7` | `docs/code-conventions.md`, earlier audit reports for the format. |

- Method: `rsync -a` of the pulse-status clone into `mktemp -d` (`/tmp/tmp.wzktN4b0nU/status`), then `bun install --frozen-lockfile` (Bun 1.4.0, Node 24.19.0): exit 0, `127 packages installed`. Then the repository's own scripts ran under `timeout 600`. Extra measurements used only what the install brings: the shared ESLint setup through `pulse-eslint` with the complexity threshold at 0, `tsc` (TypeScript 7.0.2) with extra flags, the TypeScript compiler API of the installed `typescript` package (6.0.3, a pulse-config dependency), `grep`, `diff`, `curl`, and short Bun scripts that import the copy's modules. The scripts lived outside the copy (`/tmp/audit-scripts/`) and are described with each finding. Local runs of `bun src/main.ts` used ports 38590-38900 on `127.0.0.1`, with a local fake pulse-api (`Bun.serve` on port 0) or an in-process fake `fetch`. Every process was stopped with `SIGTERM`; the copy and the scripts were removed at the end.
- Results: 16 findings: 2 `P2`, 14 `P3`. 5 are issue candidates. No item is blocked.

## Checklist

### 1. Lint and typecheck: `checked`

- `timeout 600 bun run lint` (`biome check . && pulse-eslint . && pulse-workflows`): exit 0. Biome: `Checked 101 files in 158ms. No fixes applied. Found 3 warnings. Found 40 infos.` ESLint: no output. `pulse-workflows: ok (1 files, 5 uses)`. With `biome check . --max-diagnostics=200` (exit 0) every diagnostic:
  - warning `lint/correctness/noUnusedVariables` at `src/subscribe-enumeration.test.ts:46:7` (`This variable isK is unused.`). Finding 16.
  - warning `lint/complexity/noImportantStyles` at `public/page.css:45:22` (`transition: none !important;`). Style only: note.
  - warning `lint/style/noDescendingSpecificity` at `public/page.css:558:1` (`.subscribe-page button` after `#subscribe button`). Style only: note.
  - 40 infos `lint/style/useTemplate`: 37 in tests (`src/server.test.ts` 25, `src/server.privacy.test.ts` 12) and 3 in production code (`src/render.ts:462:28`, `src/server.ts:341:35`, `src/server.ts:891:33`). Style only: note.
  - `deserialize DEPRECATED` at `node_modules/@lorenzh/pulse-config/biome.json:41:13`: the shared config uses the `recommended` field, which the next Biome major removes. Belongs to pulse-config: note.
- `timeout 600 bun run typecheck` (`tsc --noEmit && tsc --noEmit -p e2e`): exit 0, no output.
- `timeout 600 bun run check`: exit 0 (lint as above, typecheck, `663 pass`, `0 fail`, `Ran 663 tests across 44 files. [3.74s]`).
- Extra: `timeout 300 bun node_modules/typescript7/bin/tsc --noEmit --noUnusedLocals --noUnusedParameters`: exit 1, one diagnostic: `src/subscribe-enumeration.test.ts(46,7): error TS6133: 'isK' is declared but its value is never read.` (the same unused variable as the Biome warning, finding 16).
- `grep -rn "eslint-disable\|biome-ignore\|@ts-expect-error\|@ts-ignore" src public e2e bench`: no suppressions.
- `bun run check:a11y` (Chromium, Playwright) is not part of `check` and was not run; the checklist asks for `lint`, `typecheck`, `test` and `check`.

### 2. Complexity: `checked`

The shared budget is `"sonarjs/cognitive-complexity": ["error", 15]` (`node_modules/@lorenzh/pulse-config/eslint.config.js`). To read every value, the audit ran the shared config with the threshold at 0, in the copy only:

`timeout 600 bun node_modules/@lorenzh/pulse-config/bin/pulse-eslint.js . --rule '{"sonarjs/cognitive-complexity":["error",0]}' -f json`: exit 1, because every function above 0 is reported. No other rule reported anything. Highest values:

| Value | Function | Against 15 |
| --- | --- | --- |
| 15 | `cleanTarget`, `src/api-filter.ts:136` | at the budget |
| 15 | `handle` (request router), `src/server.ts:1075` | at the budget |
| 13 | `renderSummary`, `src/render.ts:97` | under |
| 12 | `renderMeta`, `src/render.ts:235` | under |
| 10 | `e2e/run.ts:497`; `src/syndication.ts:386` (the syndication router) | under |
| 9 | `src/components-view.ts:146`, `src/patch.ts:120`, `hiddenAnswer` `src/server.ts:522`, `src/subscribe-routes.ts:275`, `e2e/run.ts:46` | under |

No function is over the budget and no suppression exists. Two production functions sit exactly at 15: the next branch added to the router `handle` or to `cleanTarget` fails `bun run lint`. Note, not a finding.

### 3. Duplicated logic: `checked`

Read and `grep` over `src/` of status, kit, contract, probe, notify, api, console and website: `grep -rnE 'while \(\w+\.endsWith\("/"\)\)' --include=*.ts */src`, `grep -rnE "function (errorCode|codeOf|errnoCode)\b" --include=*.ts */src`, `grep -rn 'case "wire-mismatch"' --include=*.ts */src`, `grep -rnE "function isRecord|function (escapeXml|xmlEscape)"`, plus `diff` of similar blocks.

- `PULSE_API_URL` is checked by a local `URL.canParse` and its trailing slash is stripped by four local loops, while pulse-kit's `readUrl` does both and probe and notify use it for the same variable. Finding 3.
- `createServerOrFail` and `orStartupError` in `src/start.ts` are the same function (`diff` exit 0). Finding 7.
- `checkMs` in `src/server.ts` validates `PULSE_STATUS_CACHE_MS` and `PULSE_STATUS_UPSTREAM_TIMEOUT_MS` a second time, with the defaults written twice. Finding 8.
- `errorCode` in `src/runtime-settings.ts:104` is a copy of the private helper in pulse-kit `src/secret-file.ts:4`. Finding 9.
- The `FetchJsonError` kind is mapped to a text four times in status, each with other words for the same failure (and again in console, notify and probe). Finding 10.
- No local `isRecord` (status imports the kit's); `escapeXml` exists in status `src/xml.ts:24` and website `src/build/sitemap.ts:3`, but these are separate deployables with no shared package between them: note only.

Mixed concerns: `src/server.ts` builds page markup and holds the proxy answer logic inline. Finding 6. The other route module, `src/subscribe-routes.ts`, renders through `src/subscribe-pages.ts` (`grep -c "<[a-z]" src/subscribe-routes.ts`: only 3 hits, all TypeScript generics); `src/syndication.ts` renders through `src/feed.ts` and `src/badge.ts`.

### 4. Dead code: `checked`

- Every `export` in non-test `src/*.ts` was checked against importers outside its own file (`grep -lw <name> src/*.ts public/*.js`, test files and test helpers excluded). Exports with no production importer:
  - `startFromEnv` (`src/start.ts:88`): used only by `src/start.test.ts`. Finding 5.
  - `parseXml` and the whole of `src/xml-parser.ts` (132 lines): imported only by `src/badge.test.ts`, `src/feed.test.ts` and `src/server.hidden-checks.test.ts`. A test helper under `src/`; finding 15.
  - Six fields of `Settings` (`src/settings.ts:40-48`, filled at `:195-201`): nothing in production reads them. Proof with `tsc`: the copy's `src/settings.ts` with these fields and their readers removed by `sed`, then `timeout 300 bun node_modules/typescript7/bin/tsc --noEmit`: exit 1 with 3 errors, all in `src/settings.test.ts` (`(113,87): error TS2339: Property 'hideDetails' does not exist on type 'Settings'.`, `(211,86)` and `(212,33)` for `showChecks`); no production file fails. The file was restored with `git checkout`. Finding 5.
  - The fixed-settings path of `createStatusServer`: `ServerOptions.themeFile`, `name`, `logo`, `hideDetails`, `showChecks` (`src/server.ts:61-71`), `fixedSettings` (`src/server.ts:711-726`) and `loadTheme` (`src/theme-config.ts:137`) run only when `runtime` is undefined. The only production caller, `src/start.ts:125-136`, always passes `runtime`; 16 test files and `src/subscribe-test-support.ts` call `createStatusServer`; only 2 of them (`src/server.runtime-settings.test.ts`, `src/server.settings-churn.test.ts`) ever pass `runtime`. Finding 5.
  - 27 value exports (functions and constants; types not counted) are used only inside their own file and by no test (for example `sanitizeUrl` and `sanitizeText` in `src/api-filter.ts`, `canonicalJson` and `cutText` in `src/runtime-settings.ts`, `DEFAULT_CACHE_MS` and `DEFAULT_UPSTREAM_TIMEOUT_MS` in `src/server.ts:133-134`, `SUBSCRIBE_*` constants in `src/subscribe-routes.ts`, `formatTime`, `renderLocations`, `uptimeClass` in `src/render.ts`). The `export` keyword is unneeded; nothing is unreachable. Note.
- Files that nothing reaches: none outside tests. Every non-test `src/*.ts` except `xml-parser.ts`, `subscribe-test-support.ts` and `patch.fake-dom.ts` is reached from `src/main.ts`, from `tsModules` (`src/server.ts:207-215`) or from `public/client.js`.
- `tsc --noUnusedLocals --noUnusedParameters` (item 1): only the unused `isK` in a test.

### 5. Test quality: `checked`

- Coverage from `timeout 600 bun run test` (`bunfig.toml`: `coverageThreshold = { lines = 0.8, functions = 0 }`): exit 0, `All files | 98.13 | 98.44` (functions, lines). Lowest: `src/patch.ts` 83.33 / 88.24 (lines 23, 164, 173-182: `browserPatchEnv`, browser only), `src/subscribe-pages.ts` 91.53 (31-35), `src/subscribe-client.ts` 92.75 (51, 57-60), `src/subscribe-routes.ts` 87.18 / 96.83 (157-162, 199-200), `src/start.ts` 95.00 / 96.77 (62-65).
- `src/main.ts` is not in the coverage table at all: it runs only in child processes (`src/main.startup.test.ts`), so it neither counts nor is measured. Three test helpers under `src/` count toward the 80 % gate: `src/xml-parser.ts` (97.85 %), `src/subscribe-test-support.ts` (99.51 %), `src/patch.fake-dom.ts` (97.70 %); the ignore list is `["**/*.test.ts", "test/**", "**/test/**", "dist/**"]`. Finding 15.
- Tests that assert nothing: `bun /tmp/audit-scripts/no-assert.ts <copy>` walks every `test(...)`/`it(...)` call of `src/*.test.ts` with the TypeScript compiler API and flags a body with no `assert`, `expect`, `throws`, `rejects`: exit 0, `tests: 549, without assert/expect in the body: 9` (663 at run time because of loops). All 9 call a helper that asserts (`assertAbsent`, `assertOneLine`, `heartbeat` with `expect(...)` at `src/settings-poll.heartbeat.test.ts:199-201`, `assertFocusSurvives`, `failsNaming`). No test asserts nothing.
- Tests that mirror the implementation: none found by reading the server, settings and poll suites; the server suites drive a real server on port 0 over HTTP with fake peers, as AGENTS.md asks.
- Risky branches without a test (coverage lines and `grep` of the suites): the subscribe `fail` path that answers 500 or destroys the socket (`src/subscribe-routes.ts:157-162`), a rejected notify call (`:199-200`), a malformed upstream component or incident item in the feed and badges (`src/syndication.ts:116-117`, `:135-136`), the report trimming when locked values are too large (`src/runtime-settings.ts:440-441`), and the wrap of a non-`StartupError` at start (`src/start.ts:62-65`). Neither P2 behaviour of findings 1 and 2 has a test: `grep -n "pulse_up" src/*.test.ts` hits only `src/metrics.test.ts:37,44` and `src/server.health.test.ts:83,114`, none with settings not loaded; `src/settings-poll.test.ts` checks the logs only for `not offered` and the token. Finding 15.

### 6. Error handling: `checked`

- `grep -n -A2 "catch\b" src/*.ts public/*.js` (tests and test helpers excluded): 35 `catch` sites (including `.catch(` calls). Every empty or value-returning `catch` either has a reason comment or a JSDoc that names the fallback (`src/api-filter.ts:26` "Returns null when `value` is not an http(s) URL", `src/syndication.ts:70` and `:245`). Log-only catches: `src/poller.ts:354` and `:408` (browser console, by design), `src/settings-poll.ts:221` (`status settings poll failed`, name only, at `info`), `src/server.ts:908` (log and an unstored page).
- Swallowed failures without a `catch`: the settings poll keeps a failed settings read and a rejected settings or theme file only in the report body and logs nothing about them, and every settings poll line is logged at `info`. Finding 2 (P2). The proxy maps upstream failures to `502`/`API error` without a log line, while the troubleshooting page sends operators to the server log. Finding 11.
- Readiness and its metric disagree: `/readyz` and every public route answer `503 settings not loaded` while `pulse_up` is `1`. Finding 1 (P2).
- Error shapes: start-time setting errors come as `StartupError` from pulse-kit readers (`<VAR>: must be ...`) and as plain `Error` from `src/runtime-settings.ts:61-69`, `src/theme-config.ts:74,117,122,162` and `src/server.ts:180` (wrapped later by `orStartupError`), with other shapes for the same kind of failure: `PULSE_STATUS_NAME must be 1 to 60 characters` (no colon), `theme file: cannot read: ENOENT` (no file name) next to `theme file <path>: light.accent: invalid value` (with the file name). Findings 4 and 12.
- No ignored promise: `pulse-eslint` with `@typescript-eslint/no-floating-promises` and `no-misused-promises` (item 1) reports nothing; every `void` call (`src/api-poll.ts:39,42`, `src/settings-poll.ts:250,253`, `src/poller.ts`) wraps a function that catches or returns a result.

### 7. Consistency: `checked`

Against pulse-status `AGENTS.md` and the other services:

- `PULSE_API_URL` handling differs from probe (`src/settings.ts:55`) and notify (`src/config.ts:407`), which use pulse-kit `readUrl`: status accepts `ftp:` and `mailto:` URLs at start. Finding 3.
- `AGENTS.md:64` "Throw only `Error` subclasses with a `name`": 25 plain `throw new Error(...)` in non-test `src/`, 10 of them in production modules (`src/runtime-settings.ts` 4, `src/server.ts` 2, `src/theme-config.ts` 4), 13 in `src/xml-parser.ts` and 2 in `src/subscribe-test-support.ts` (test helpers). `AGENTS.md:52` "Keep logic pure. I/O ... stays in `main.ts` and the server or client modules": `src/theme-config.ts:115` reads files with `readFileSync`. Finding 12.
- `AGENTS.md:111` says the server serves only `escape.js` and `format-duration.js` from the kit; it also serves `is-record.js`, which `src/poller.ts:25` imports. Finding 13.
- Module layout follows the other services (`main.ts` with `runService` of pulse-kit, `settings.ts`, `metrics.ts`, `server.ts`); files are kebab-case; no barrel or `utils.ts`; named exports only.
- The settings poll logs every event, failures included, at `info` (`src/start.ts:161`), while the subscription routes log failures at `warn` and `error` (`src/subscribe-routes.ts:158`, `:196`, `:201`). Part of finding 2.

### 8. Docs against code: `checked`

Every claim of `README.md`, `docs/configuration.md`, `docs/operation.md`, `docs/troubleshooting.md`, `docs/theming.md` and `docs/development.md` about settings, files, logs, readiness, metrics and code layout was compared with the code; the ones that the code does not match:

- `docs/operation.md:28` `pulse_up` "`1` when ready, else `0`" against `src/metrics.ts:52`. Finding 1.
- `docs/configuration.md:46`, `docs/troubleshooting.md:49`, `docs/operation.md:3` and `:12` (theme file read once at start; restart after a change; the theme file and logo are the only files read) against `src/runtime-settings.ts:157-183`, which re-reads the theme file on every settings poll; `docs/troubleshooting.md:13-14` (theme file messages) against the real start messages. Finding 4.
- `docs/troubleshooting.md:29` ("open the browser console or the server log to see it") against `src/server.ts:405-454`, which logs nothing. Finding 11.
- `docs/development.md:31` and `AGENTS.md:111` (kit modules) against `src/server.ts:297` and `src/poller.ts:25`. Finding 13.
- `docs/configuration.md:3` ("all in `src/main.ts`"), `docs/development.md:16` and `:24`, and the code layout of `docs/development.md:14-34`, which leaves out 12 of the 32 non-test modules. Finding 14.
- Checked and matching: the `503 settings not loaded` and `settings changing` answers, the `/readyz` window `max(3 x POLL_MS, 30 s)` (`src/metrics.ts:37`), the metric names, the setting ranges and messages of `POLL_MS`, `PULSE_STATUS_CACHE_MS`, `PULSE_STATUS_UPSTREAM_TIMEOUT_MS`, `PULSE_API_URL is not a valid URL`, the proxy error bodies (`API error`, `API unreachable`, `invalid API response`), the logo rules and the kit's exit codes.

## Issue candidates

Ranked by how much a fix is worth.

### quality-status-2026-12-21-1 (P2): `pulse_up` is `1` while `/readyz` and every public route answer `503 settings not loaded`

- Location: `src/metrics.ts:52` (`upGauge.set(notReadyReason() === undefined ? 1 : 0)` looks only at the API poll and shutdown); `src/server.ts:991-997` (`ops.ready` checks `isSettingsReady()` first, the metric never does). Claim: `docs/operation.md:28`, `pulse_up` "`1` when ready, else `0`". Commit `f220fbc`.
- What happens: with `PULSE_STATUS_API_TOKEN` set, the server is not ready until the first settings read gives `200`, `304` or `404`. A wrong or revoked token makes pulse-api answer `401`, so that never happens: `/readyz`, `/` and every other public route (`src/server.ts:1096-1099`, before `/api/*`, assets, feed and badges) answer `503 settings not loaded`, and the status page is down for every visitor. `pulse_up` stays `1`, because the gauge ignores the settings state. An alert or dashboard built on `pulse_up` (the documented readiness series) shows a healthy service. No test covers this (item 5).
- Command (process level): `timeout 60 bun /tmp/audit-scripts/live.ts <copy> settings-401`. The script starts a fake pulse-api (`Bun.serve`, port 0) that answers `200 []` with `content-type: application/json` and `x-pulse-contract: 1` on every path except `/service/status/settings` and `/service/status/report`, which answer `401`; it starts `bun src/main.ts` of the copy with `PORT=<free port>`, `PULSE_API_URL=http://127.0.0.1:<fake port>`, `POLL_MS=1000`, `PULSE_STATUS_SETTINGS_POLL_MS=1000`, `PULSE_STATUS_API_TOKEN=<40 throwaway characters>`, waits 3.5 s, reads `/readyz`, `/` and `/metrics`, then sends `SIGTERM`. Exit code 0.

```text
/readyz -> 503 settings not loaded
/ -> 503 {"error":"settings not loaded"}
pulse_up 1
pulse_status_polls_total{outcome="ok"} 4
pulse_status_polls_total{outcome="error"} 0
pulse_status_polls_total{outcome="mismatch"} 0
```

- Command (module level, for the review): from the root of the installed copy, `timeout 60 bun /tmp/audit-scripts/repro-p2.ts "$PWD"` (the script is below, also used by finding 2). Exit code 0.

```text
/readyz 503 settings not loaded
/ 503 {"error":"settings not loaded"}
pulse_up 1
log level info: 1 line(s)
{"level":"info","msg":"status settings report failed","kind":"http"}
```

```ts
// repro-p2.ts: bun repro-p2.ts <installed status copy> [warn]
import type { AddressInfo } from "node:net";
import { join } from "node:path";
const dir = process.argv[2] ?? process.cwd();
const level = process.argv[3] === "warn" ? "warn" : "info";
const { readSettings } = await import(join(dir, "src/settings.ts"));
const { startFromSettings } = await import(join(dir, "src/start.ts"));
const { createLogger } = await import(join(dir, "node_modules/@lorenzh/pulse-kit/src/index.ts"));
const lines: string[] = [];
const log = createLogger({ level, write: (_level: string, line: string) => lines.push(line.trim()) });
const fakeFetch = Object.assign(
  async (input: string | URL | Request): Promise<Response> => {
    const url = String(input instanceof Request ? input.url : input);
    const status = url.includes("/service/status/") ? 401 : 200;
    return new Response(status === 200 ? "[]" : '{"error":"unauthorized"}', {
      status, headers: { "content-type": "application/json", "x-pulse-contract": "1" } });
  },
  { preconnect: () => {} },
);
const settings = readSettings({ PULSE_STATUS_API_TOKEN: "t".repeat(40), POLL_MS: "1000" });
const started = startFromSettings(settings, fakeFetch, log);
await new Promise<void>((r) => started.server.listen(0, "127.0.0.1", r));
const stop = started.startPolling();
await new Promise((r) => setTimeout(r, 1500));
const base = `http://127.0.0.1:${(started.server.address() as AddressInfo).port}`;
const ready = await fetch(`${base}/readyz`);
const page = await fetch(`${base}/`);
const metrics = await (await fetch(`${base}/metrics`)).text();
console.log(`/readyz ${ready.status} ${(await ready.text()).trim()}`);
console.log(`/ ${page.status} ${await page.text()}`);
console.log(metrics.split("\n").find((l) => l.startsWith("pulse_up ")));
console.log(`log level ${level}: ${lines.length} line(s)`);
for (const l of lines) console.log(l.replace(/"time":"[^"]+",/, ""));
stop();
started.server.close();
```

- Fix direction: let the gauge use the same readiness as `/readyz` (pass the settings readiness into `createMetrics` or set `pulse_up` from `ops.ready()`), and add a test with a token and no finished settings read.

### quality-status-2026-12-21-2 (P2): settings poll failures never reach the log with their reason; at `PULSE_LOG_LEVEL=warn` a status page stuck at `503` logs nothing

- Location: `src/settings-poll.ts:154-155` (a failed read only sets `dbRejected`), `src/settings-poll.ts:189-191` (a rejected local file only sets `fileRejected`), `src/settings-poll.ts:177-178` (`status settings report failed` with the kind only), `src/start.ts:161` (`log: (event, fields) => log?.info(event, fields)`: every settings poll line, also failures, at `info`). Rule: `AGENTS.md:67` "Never swallow an error silently". Claim: `docs/configuration.md:32` "A settings file that becomes unusable (deleted, invalid) keeps its last good values and is reported as rejected". Commit `f220fbc`.
- What happens: the reason of a failed settings read (`settings read failed: HTTP 401`, built by `readFailure` at `src/settings-poll.ts:53-76`) and the reason of a rejected file go only into the body of `PUT /service/status/report`. When the report fails too (same token, same api), or when there is no token (no report is sent at all), the reason exists nowhere. With a wrong token the whole public page answers `503 settings not loaded` (finding 1); at the default level the log shows only `status settings report failed` `kind: http` at `info`, and at `PULSE_LOG_LEVEL=warn` it shows nothing. Without a token, a settings file edited into invalid JSON is silently ignored: the page keeps the old values and no line says why the edit had no effect.
- Command 1: `timeout 60 bun /tmp/audit-scripts/repro-p2.ts "$PWD"` and `... "$PWD" warn` in the installed copy (script in finding 1). Exit code 0 each.

```text
info: /readyz 503 settings not loaded | / 503 {"error":"settings not loaded"} | log level info: 1 line(s)
{"level":"info","msg":"status settings report failed","kind":"http"}
warn: /readyz 503 settings not loaded | / 503 {"error":"settings not loaded"} | log level warn: 0 line(s)
```

- Command 2 (process level): `timeout 60 bun /tmp/audit-scripts/live.ts <copy> settings-401-warn` (as finding 1, with `PULSE_LOG_LEVEL=warn`) and `... settings-file` (no token, `PULSE_STATUS_SETTINGS_FILE` holding `{"name":"Before"}`, rewritten to `{ not json` after the first read, `/` read before and 2.5 s after). Exit code 0 each.

```text
=== settings-401-warn
/readyz -> 503 settings not loaded
/ -> 503 {"error":"settings not loaded"}
--- service log ---
(empty)
=== settings-file
title before: <title>Before</title>
title 2.5 s after the file became invalid JSON: <title>Before</title>
/readyz -> 200 ok
--- service log ---
{"level":"info","msg":"pulse-status listening",...}
{"level":"info","msg":"shutting down","signal":"SIGTERM"}
```

- Fix direction: log a changed `dbRejected` or `fileRejected` reason once at `warn` (the reasons never hold the token or file content), log `status settings report failed` and `status settings poll failed` at `warn`, and add tests for both.

### quality-status-2026-12-21-3 (P3): Duplication: `PULSE_API_URL` is checked by a local `URL.canParse` and trimmed by four local loops, while pulse-kit `readUrl` does both; status starts with an `ftp:` or `mailto:` API URL

- Location: `src/settings.ts:143-150` (`readApiUrl`: `readString` plus `URL.canParse`), trailing-slash loops at `src/server.ts:805`, `src/api-poll.ts:20`, `src/settings-poll.ts:81` and `src/subscribe-client.ts:83`. Same job elsewhere: pulse-kit `readUrl` (`src/settings.ts:118-139` of the kit: http(s) only, host required, no credentials, strips the trailing slash), used for `PULSE_API_URL` by pulse-probe `src/settings.ts:55` and pulse-notify `src/config.ts:407`, and by status itself for `PULSE_STATUS_PUBLIC_URL` and `PULSE_STATUS_SUBSCRIPTIONS_URL`. Commit `f220fbc`.
- Command 1: `cd .repos && grep -rnE 'while \(\w+\.endsWith\("/"\)\)' --include=*.ts */src | grep -v test`. Exit code 0.

```text
status/src/api-poll.ts:20:  while (base.endsWith("/")) base = base.slice(0, -1);
status/src/subscribe-client.ts:83:  while (base.endsWith("/")) base = base.slice(0, -1);
status/src/server.ts:805:  while (apiBase.endsWith("/")) apiBase = apiBase.slice(0, -1);
status/src/settings-poll.ts:81:  while (base.endsWith("/")) base = base.slice(0, -1);
```

- Command 2: in the copy, for `v` in `ftp://example.invalid` and `mailto:ops@example.invalid`: `PORT=38594 PULSE_API_URL="$v" bun src/main.ts &`, after 2 s `curl /healthz` and `curl /api/checks`, then `kill -TERM`. Exit code 0 (clean stop) for both; probe and notify would exit 2 at start.

```text
=== PULSE_API_URL=ftp://example.invalid
healthz 200
{"error":"API unreachable"} 502
{"level":"info","msg":"pulse-status listening","port":38594,"apiUrl":"ftp://example.invalid","pollMs":5000}
=== PULSE_API_URL=mailto:ops@example.invalid
healthz 200
{"error":"API unreachable"} 502
{"level":"info","msg":"pulse-status listening","port":38594,"apiUrl":"null","pollMs":5000}
```

- Fix direction: read `PULSE_API_URL` with `readUrl` once in `src/settings.ts` (as probe and notify do) and drop the four loops.

### quality-status-2026-12-21-4 (P3): the docs say the theme file is read once at start and name messages that the start never prints

- Location: claims `docs/configuration.md:46` ("The server reads the theme file once, at start ... Restart the server after you change the theme file"), `docs/troubleshooting.md:49` ("The theme file is read once at start. Restart the server"), `docs/operation.md:12` ("Settings are read only at start, so restart after any change"), `docs/operation.md:3` ("Your theme file and logo are the only files it reads"; the settings file and both token files are read too), `docs/troubleshooting.md:13-14` (`theme file <file>: cannot read: <reason>`, `theme file <file>: invalid JSON: <reason>`). Code: `src/runtime-settings.ts:157-165` (`readLocalFiles` reads `paths.themeFile` again), called on every settings poll by `src/start.ts:151` (`readLocal`), also without a token; the start reads the theme through `readJsonFile` (`src/runtime-settings.ts:120-140`), whose reasons carry neither the path nor the parser text. Commit `f220fbc`.
- Command 1: `timeout 60 bun /tmp/audit-scripts/live.ts <copy> theme` (no token, `PULSE_STATUS_THEME` holding `{"light":{"accent":"#111111"}}`, `PULSE_STATUS_SETTINGS_POLL_MS=1000`; `/theme.css` read, the file rewritten with `#222222`, `/theme.css` read 2.5 s later, no restart). Exit code 0.

```text
/theme.css -> 200 :root{...--accent:#111111;...
/theme.css -> 200 :root{...--accent:#222222;...
```

- Command 2: in the copy, `PORT=3859x PULSE_STATUS_THEME=<path> timeout 20 bun src/main.ts` with a missing file, a file holding `{"light": `, and a file holding `{"light": {"accent": "red"}}`. Exit code 2 each.

```text
pulse-status: theme file: cannot read: ENOENT
pulse-status: theme file: invalid JSON
pulse-status: theme file /tmp/tmp.fw85EzREY6/badval.json: light.accent: invalid value
```

- Fix direction: document that the theme and settings files are re-read on every settings poll (and what happens to a bad edit), and update the troubleshooting messages, or name the file in the `readJsonFile` reasons.

### quality-status-2026-12-21-5 (P3): dead configuration paths: six `Settings` fields, the fixed-settings server path and `startFromEnv` are reached only by tests

- Location: `src/settings.ts:40-48` and `:195-201` (`name`, `logo`, `hideDetails`, `showChecks`, `showLatency`, `showSlos`: parsed a second time next to `readEnvSettings` at `:169-185`, which production uses); `src/server.ts:61-71` (`ServerOptions.themeFile`, `name`, `logo`, `hideDetails`, `showChecks`), `src/server.ts:711-726` (`fixedSettings`), `src/theme-config.ts:137-141` (`loadTheme`, only caller `fixedSettings`); `src/start.ts:88-94` (`startFromEnv`). Commit `f220fbc`.
- Command 1: the six fields and their readers removed in the copy (`sed -i -E` on `src/settings.ts`, 12 lines), then `timeout 300 bun node_modules/typescript7/bin/tsc --noEmit`. Exit code 1; only a test fails. Restored with `git checkout -- src/settings.ts`.

```text
 src/settings.ts | 12 ------------
tsc exit 1
      3 src/settings.test.ts
src/settings.test.ts(113,87): error TS2339: Property 'hideDetails' does not exist on type 'Settings'.
src/settings.test.ts(211,86): error TS2339: Property 'showChecks' does not exist on type 'Settings'.
src/settings.test.ts(212,33): error TS2339: Property 'showChecks' does not exist on type 'Settings'.
```

- Command 2: `grep -n "createStatusServer(" src/*.ts | grep -v "\.test\.ts"; grep -rn "startFromEnv" src`. Exit code 0. The only production caller is `src/start.ts:61` inside `startFromSettings`, which always passes `runtime` (`src/start.ts:134`), so `fixedSettings` never runs in production; `startFromEnv` appears only in `src/start.ts:88` and `src/start.test.ts` (8 calls). 16 test files and `src/subscribe-test-support.ts` call `createStatusServer`, and only 2 of them ever pass `runtime`, so most server tests exercise the path production does not use.
- Fix direction: remove the six fields and `startFromEnv`, and let the tests build servers through the `runtime` path (one fixture), so `fixedSettings` and `loadTheme` can go.

## Notes

These findings are `P3` and not issue candidates.

### quality-status-2026-12-21-6 (P3): Mixed concerns: `src/server.ts` builds page markup and holds the proxy answer logic

- Location: `src/server.ts:193-198` (`wordmark`: `<span class="wordmark">` and `<img class="logo">`), `:807-810` (the Atom `<link rel="alternate">`), `:929-937` (the `<body data-poll-ms ... data-show-checks ...>` tag and the `{{placeholder}}` fill of `public/index.html`), and the filtering and fail-closed logic of the proxy answers in the HTTP module (`hiddenAnswer` `:522-546`, `buildComponentLatency` `:552-570`, `buildAnswer` `:573-596`). The other markup lives in `src/ssr.ts`, `src/subscribe-pages.ts`, `src/feed.ts` and `src/badge.ts`. `docs/code-conventions.md` rule 3. Commit `f220fbc`.
- Command: `grep -n "<span\|<img\|<link\|<body" src/server.ts`. Exit code 0.

```text
196:    return `<span class="wordmark">${safe}<span class="cursor" aria-hidden="true"></span></span>`;
197:  return `<img class="logo" src="${escapeHtml(logo.src)}" alt="${safe}">`;
810:      : '<link rel="alternate" type="application/atom+xml" href="/feed.atom">';
933:        "<body>",
935:          `<body data-poll-ms="${options.pollMs}" data-timeout-ms="${v.ctx.timeoutMs + BROWSER_TIMEOUT_MARGIN_MS}" data-show-checks="${v.ctx.hasChecks}"${settingsAttr}>`,
```

- `src/server.ts` has 1141 lines and its router `handle` is at the complexity budget (item 2).

### quality-status-2026-12-21-7 (P3): Duplication: `createServerOrFail` and `orStartupError` are the same function

- Location: `src/start.ts:59-67` and `src/start.ts:70-78`. `createServerOrFail(options)` equals `orStartupError(() => createStatusServer(options))`. Commit `f220fbc`.
- Command: `diff <(sed -n 60,66p src/start.ts | sed 's/createStatusServer(options)/X/') <(sed -n 71,77p src/start.ts | sed 's/make()/X/')`. Exit code 0, no output (identical).

### quality-status-2026-12-21-8 (P3): Duplication: `checkMs` validates the cache and timeout settings a second time, with other words and the defaults written twice

- Location: `src/server.ts:177-183` (`checkMs`, plain `Error` `"<name>: must be a number ..."`), used at `src/server.ts:793-799`; defaults `DEFAULT_CACHE_MS = 2000` and `DEFAULT_UPSTREAM_TIMEOUT_MS = 4000` at `src/server.ts:133-134`. The same settings are already read and checked by pulse-kit `readInt`/`readMs` at `src/settings.ts:209-214` (fallbacks `2000` and `4000` again, message `must be an integer ...`). In production the server check can never fail, because `src/start.ts` passes the parsed values. Commit `f220fbc`.
- Command: `grep -n "DEFAULT_CACHE_MS\|DEFAULT_UPSTREAM_TIMEOUT_MS\|fallback: 2000\|fallback: 4000\|must be a number" src/server.ts src/settings.ts`. Exit code 0.

```text
src/server.ts:133:export const DEFAULT_CACHE_MS = 2000;
src/server.ts:134:export const DEFAULT_UPSTREAM_TIMEOUT_MS = 4000;
src/server.ts:180:    throw new Error(`${name}: must be a number ${rule}`);
src/server.ts:793:    cacheMs: checkMs("PULSE_STATUS_CACHE_MS", options.cacheMs ?? DEFAULT_CACHE_MS, 0),
src/server.ts:796:      options.upstreamTimeoutMs ?? DEFAULT_UPSTREAM_TIMEOUT_MS,
src/settings.ts:209:    cacheMs: readInt(env, "PULSE_STATUS_CACHE_MS", { fallback: 2000, min: 0 }),
src/settings.ts:211:      fallback: 4000,
```

### quality-status-2026-12-21-9 (P3): Duplication: `errorCode` is a copy of pulse-kit's private helper in `secret-file.ts`

- Location: status `src/runtime-settings.ts:104-115`; pulse-kit `src/secret-file.ts:4-15` (also in the installed pin `236df21`), not exported. Same logic and the same two comments; only the fallback differs (`"error"` against `undefined`). pulse-kit `src/atomic-write.ts:7`, pulse-api `src/config-reload.ts:64` and pulse-console `src/server.ts:1245` and `src/secret-key.ts:6` hold further variants. Commits status `f220fbc`, kit `ece6a89`.
- Command: `diff <(sed -n 104,115p status/src/runtime-settings.ts) <(sed -n 4,15p kit/src/secret-file.ts)` in `.repos`. Exit code 1; the difference is the return type, the fallback value and one comment's wording and position.
- Direction: export the helper from pulse-kit (AGENTS.md: "Propose an addition to pulse-kit instead of a local helper").

### quality-status-2026-12-21-10 (P3): Duplication: four local texts for one `FetchJsonError`, each with other words for the same failure

- Location: `src/server.ts:425-447` (proxy: `API unreachable`, `API error`, `invalid API response`), `src/poller.ts:209-231` (browser: `<url> is unreachable`, `<url> returned HTTP <n>`), `src/settings-poll.ts:53-76` (`settings read failed: api unreachable`), `src/subscribe-client.ts:41-61` (`network`, `status <n>`). pulse-contract `src/client.ts` exports the error type but no describer; console (`src/api-failure.ts:86,136,160`, `src/token-view.ts:178`), notify (`src/api.ts:118`) and probe (`src/client.ts:239`) write their own. Commit `f220fbc`.
- Command: `grep -rn 'case "wire-mismatch"' --include=*.ts */src | grep -v test` in `.repos`. Exit code 0, 10 hits, 4 of them in status.
- The audiences differ (visitor body, browser console, report, log), so some difference is wanted; the kind-to-category step is the shared part.

### quality-status-2026-12-21-11 (P3): proxy upstream failures leave no log line, but the troubleshooting page sends operators to the server log

- Location: `src/server.ts:405-454` (`fetchRaw` maps every failure to an answer and never logs; the `network` cause is dropped); claim `docs/troubleshooting.md:29` "The reason is not shown to visitors; open the browser console or the server log to see it." The browser console does show `<url> returned HTTP 502`. Commit `f220fbc`.
- Command: `timeout 60 bun /tmp/audit-scripts/live.ts <copy> api-down` (`PULSE_API_URL=http://127.0.0.1:9`, a closed port). Exit code 0.

```text
/api/checks -> 502 {"error":"API unreachable"}
/api/incidents?status=open -> 502 {"error":"API unreachable"}
/readyz -> 503 no successful API poll yet
--- service log ---
{"level":"info","msg":"pulse-status listening","port":38633,"apiUrl":"http://127.0.0.1:9","pollMs":1000}
{"level":"info","msg":"shutting down","signal":"SIGTERM"}
```

- Only `/readyz` and `pulse_status_polls_total{outcome="error"}` show the state; the reason (refused, DNS, TLS, timeout) is logged nowhere.

### quality-status-2026-12-21-12 (P3): 10 plain `Error` throws in production modules and file I/O in `theme-config.ts`, against AGENTS.md; start errors come in two shapes

- Location: `AGENTS.md:64` ("Throw only `Error` subclasses with a `name`") and `AGENTS.md:52` (I/O stays in `main.ts` and the server or client modules). Plain throws in production modules: `src/runtime-settings.ts:61,63,68,69`, `src/server.ts:180,767`, `src/theme-config.ts:74,117,122,162`; 15 more in the test helpers `src/xml-parser.ts` (13) and `src/subscribe-test-support.ts` (2). File I/O: `src/theme-config.ts:115` (`readFileSync`). Shapes: `PULSE_STATUS_NAME must be 1 to 60 characters` (`src/theme-config.ts:162`, no colon, documented so at `docs/troubleshooting.md:12`) against `<VAR>: must be ...` of every pulse-kit reader. Commit `f220fbc`.
- Command: `grep -n "throw new [A-Za-z]*" src/*.ts | grep -v "\.test\.ts"`. Exit code 0; 40 hits, 25 of them `throw new Error(` (10 in production modules, 15 in test helpers); the rest are `StartupError`, `InvalidResponseError`, `PatchEnvError`, `SettingsChangingError` and `SubscribeOptionsError`.

### quality-status-2026-12-21-13 (P3): `AGENTS.md` and `docs/development.md` say the server serves only two kit modules; it serves three

- Location: `AGENTS.md:111` ("serves only those two files from the kit") and `docs/development.md:31` ("from the kit only `@lorenzh/pulse-kit/escape` and `@lorenzh/pulse-kit/format-duration`"); code `src/server.ts:297` (`new Set(["escape.js", "format-duration.js", "is-record.js"])`) and `src/poller.ts:25` (`import { isRecord } from "@lorenzh/pulse-kit/is-record"`). Commit `f220fbc`.
- Command: `timeout 60 bun /tmp/audit-scripts/live.ts <copy> kit` (GET of the three paths on a local server). Exit code 0.

```text
/pulse-kit/escape.js -> 200 export function escapeHtml(s) {
/pulse-kit/format-duration.js -> 200 const MINUTE_MS = 60_00
/pulse-kit/is-record.js -> 200 /** True for any non-null, no
```

### quality-status-2026-12-21-14 (P3): the configuration and development docs place the env reading in `main.ts` and leave 12 modules out of the code layout

- Location: `docs/configuration.md:3` ("pulse-status reads these environment variables, all in `src/main.ts`") and `docs/development.md:16` ("`src/main.ts` reads the environment"): `src/main.ts` reads only `PULSE_LOG_LEVEL` (`:10`) and calls `readSettings` of `src/settings.ts:188`. `docs/development.md:24` ("`src/settings.ts` parses `PULSE_STATUS_HIDE_DETAILS`, `PULSE_STATUS_CACHE_MS` and `PULSE_STATUS_UPSTREAM_TIMEOUT_MS`"): it parses every setting. The code layout of `docs/development.md:14-34` misses 12 of the 32 non-test modules. Commit `f220fbc`.
- Command: `for f in src/*.ts; do case $f in *.test.ts) continue;; esac; grep -q "$f" docs/development.md || echo "not in code layout: $f"; done`. Exit code 0.

```text
not in code layout: src/badge.ts
not in code layout: src/feed.ts
not in code layout: src/runtime-settings.ts
not in code layout: src/settings-poll.ts
not in code layout: src/start.ts
not in code layout: src/subscribe-client.ts
not in code layout: src/subscribe-pages.ts
not in code layout: src/subscribe-routes.ts
not in code layout: src/subscribe-test-support.ts
not in code layout: src/syndication.ts
not in code layout: src/xml-parser.ts
not in code layout: src/xml.ts
```

### quality-status-2026-12-21-15 (P3): test gaps: risky branches without a test, `main.ts` unmeasured, and test helpers counted in the coverage gate

- Location: `bunfig.toml:4` (`coveragePathIgnorePatterns = ["**/*.test.ts", "test/**", "**/test/**", "dist/**"]`), so `src/xml-parser.ts`, `src/subscribe-test-support.ts` and `src/patch.fake-dom.ts` (test-only) count toward the 80 % line gate; `src/main.ts` runs only in child processes and is not in the table. Untested branches: `src/subscribe-routes.ts:157-162` (500 page or socket destroy), `:199-200` (rejected notify call), `src/syndication.ts:116-117` and `:135-136` (malformed upstream component or incident item), `src/runtime-settings.ts:440-441` (report trimming), `src/start.ts:62-65` (plain error wrapped at start). Findings 1 and 2 also have no test. Commit `f220fbc`.
- Command: `timeout 600 bun run test`. Exit code 0.

```text
 src/patch.fake-dom.ts         |   88.24 |   97.70 | 32-33
 src/runtime-settings.ts       |  100.00 |   98.96 | 110,440-441
 src/start.ts                  |   95.00 |   96.77 | 62-65
 src/subscribe-routes.ts       |   87.18 |   96.83 | 157-162,199-200
 src/subscribe-test-support.ts |   98.15 |   99.51 |
 src/syndication.ts            |  100.00 |   97.92 | 70-71,116-117,135-136
 src/xml-parser.ts             |  100.00 |   97.85 | 30
 663 pass
 0 fail
```

### quality-status-2026-12-21-16 (P3): unused test variable `isK` (Biome warning and `tsc --noUnusedLocals`)

- Location: `src/subscribe-enumeration.test.ts:46` (`const isK = (call: NotifyCall): boolean => call.body.includes("sub-k");`). Lint passes because it is a Biome warning, not an error. Possibly a check that a refactor dropped. Commit `f220fbc`.
- Command: `timeout 300 bun node_modules/typescript7/bin/tsc --noEmit --noUnusedLocals --noUnusedParameters`. Exit code 1.

```text
src/subscribe-enumeration.test.ts(46,7): error TS6133: 'isK' is declared but its value is never read.
```

### Other notes

- Style-only lint items (item 1): 40 `useTemplate` infos (3 in production code), `noImportantStyles` at `public/page.css:45` (inside the reduced-motion rule), `noDescendingSpecificity` at `public/page.css:558`, and the deprecated `recommended` field in the shared `biome.json:41` of pulse-config.
- Two functions sit exactly at the complexity budget of 15: `cleanTarget` (`src/api-filter.ts:136`) and the router `handle` (`src/server.ts:1075`) (item 2).
- The comment on `DEFAULT_SETTINGS_POLL_MS` (`src/settings.ts:18`, "Default and floor of PULSE_STATUS_SETTINGS_POLL_MS") is wrong: the floor is `MIN_POLL_MS` (1000, `src/settings.ts:207`), as `docs/configuration.md` says.
- `readInitialLocalFiles` (`src/runtime-settings.ts:191`) tags a bad theme file at start as `setting: "PULSE_STATUS_SETTINGS_FILE"`.
- 27 value exports are used only in their own module (item 4); the `export` keyword can go.
- The test output prints expected `refresh failed` stack traces from the poller tests (`src/poller.ts:175`, `:224`).
- `public/client.js` and `public/theme-init.js` are neither linted (`**/public/**` is ignored by the shared ESLint config) nor typechecked, as `AGENTS.md` says.
