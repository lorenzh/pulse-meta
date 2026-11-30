# Quality audit: pulse-contract (2026-11-30)

## Scope

- Issue: lorenzh/pulse-meta#988, the periodic code quality audit of `main` of pulse-contract. The issue comments hold only the Factory claim; there are no decisions and no review feedback. No earlier quality audit of pulse-contract exists at this path. The security audit at `audits/security/contract.md` was not used as a source; every finding below was found and checked on the commits listed here.
- Audit date: 2026-11-30 (UTC).
- Examined commits:

| Repository | Commit | What was read |
| --- | --- | --- |
| pulse-contract | `baf6aece0df479986511df8a7c9ef3e7e39ddc49` | `main`: all of `src/`, `test/`, `README.md`, `docs/index.md`, `AGENTS.md`, `package.json`, the tool configs and `.github/workflows/ci.yml`. Installed, linted, typechecked, built and tested in a temporary copy. |
| pulse-config | `88996cb46fe723c4f7f395477e049029cd847c81` | `main`. pulse-contract pins `51e95b0eb463b27a196a33b428607bd92443e4f0`, 12 commits behind `main` (`gh api repos/lorenzh/pulse-config/compare/51e95b0...88996cb`: `ahead_by 12`). `diff -q` of `eslint.config.js`, `biome.json`, `tsconfig.base.json` and `lefthook.yml` between the installed pin and the clone of `main`: identical. `check.yml` read at the pin through `gh api .../contents/.github/workflows/check.yml?ref=51e95b0...`. |
| pulse-api | `8959e0469a7b7a16e2329e968a7c42e176d287c6` | `src/config.ts`, for duplication. Pins the contract at `1b5e7d3`, 7 commits behind `main`. |
| pulse-probe | `92f55df473d2032f8d7cc0ab8e393d84d108d9ba` | `src/client.ts`, `src/check.ts`, `src/check-domain.ts`, for duplication. Pins the contract at `96f33aa`, 3 commits behind `main` (no `src/` change in between). |
| pulse-notify | `6f4efe1fc776f43e1ead8e0f24b688cc4aa56faa` | `src/channel-schema.ts`, `src/channels/mailer.ts`, `src/subscription-settings.ts`, for duplication. Pins `96f33aa`. |
| pulse-status | `f220fbc27a2d733e583aba63e5949062f29d9861` | `src/` by `grep`, for duplication and for its use of `fetchJson`. Pins `96f33aa`. |
| pulse-console | `b6c737d49ba7e3fe734c332304cb908d7f820804` | `src/` by `grep`, for duplication and for its use of `requestJson`. Pins `96f33aa`. |
| pulse-kit | `ece6a8990350deed4e6b780adbdc4ee75b09a07b` | `src/is-record.ts`, `src/guarded-fetch.ts`, `test/smoke.test.ts`, for duplication. |
| pulse-meta | `65b03892e525f495b338965dee780f35a440e0f7` | `docs/code-conventions.md`, earlier reports in `audits/`. |

- Method: `rsync` of the pulse-contract clone into `mktemp -d`, then `timeout 600 bun install --frozen-lockfile` (Bun 1.4.0): exit 0, `119 packages installed`. No other package or tool was added. The repository's own scripts ran under `timeout 600`. Extra measurements used only what the install brings: the shared ESLint setup (through `pulse-eslint`) with the complexity threshold at 0, `tsc` with extra flags, `grep`, `diff`, `comm`, short Bun scripts that import the copy's `src/index.ts`, one Node 24 script that imports the copy's `dist/index.js`, and the `pulse-workflows` bin of a copy of the pulse-config clone (it imports only `node:` modules and its own `src/`). The scripts lived outside the copy; each finding shows what its script does. Local servers listened on `127.0.0.1` port `0` only and were stopped by the scripts. The copies and the scripts were removed at the end.
- Results: 11 findings, all `P3`; 5 are issue candidates. 7 findings are duplication (`Duplication:`), 0 are mixed concerns (the repository has no handler, route or controller). No item is blocked.

## Checklist

### 1. Lint and typecheck: `checked`

- `timeout 600 bun run lint` (`biome check . && pulse-eslint .`): exit 0. Biome: `Checked 66 files in 77ms. No fixes applied. Found 1 info.` ESLint: no output.
  - `lint/style/useTemplate` at `test/subscriptions.test.ts:146:19` (`"A".repeat(42) + "_"`). Style only: note.
  - `deserialize DEPRECATED` at `node_modules/@lorenzh/pulse-config/biome.json:41:13`: `The use of the recommended field has been deprecated, and will removed in the next major version of Biome.` Belongs to pulse-config: note.
- `timeout 600 bun run typecheck` (`tsc --noEmit`, TypeScript 7.0.2): exit 0, no output.
- `timeout 600 bun run check` (lint, build, typecheck, test): exit 0, `397 pass`, `0 fail`. `git status --short` after the build: only the audit's own `eslint.cc.config.js`; `dist/` is up to date on `baf6aec`.
- `pulse-eslint --no-inline-config` (item 2 run) shows what the two `eslint-disable-next-line` comments hide, both in tests: `sonarjs/no-os-command-from-path` at `test/client-transport.test.ts:79:28` and `sonarjs/no-clear-text-protocols` at `test/security-review.test.ts:202:7`, each with a reason. In `src/` there is no `eslint-disable`, `@ts-ignore` or `@ts-expect-error`; there are two `biome-ignore lint/suspicious/noExplicitAny` at `src/validate-core.ts:283` and `:298` (see item 7).

### 2. Complexity: `checked`

The shared budget is `"sonarjs/cognitive-complexity": ["error", 15]` (`node_modules/@lorenzh/pulse-config/eslint.config.js`). To read every value, the audit added `eslint.cc.config.js` to the copy only (the shared config with the rule mapped to `["error", 0]`, plus the repository's `.repos/**` ignore) and ran:

`timeout 600 ./node_modules/.bin/pulse-eslint --no-inline-config --config eslint.cc.config.js -f json src test`: exit 1, because every function above 0 is reported (350 functions, 121 in `src/`). Highest values:

| Value | Function | Against 15 |
| --- | --- | --- |
| 13 | `ownView`, `src/validate-core.ts:255` | under |
| 12 | `requestBody`, `src/client.ts:296` | under |
| 12 | `objectCopy`, `src/validate-core.ts:208` | under |
| 11 | `compileWalk`, `src/validate-core.ts:493` | under |
| 10 | `readText`, `src/client.ts:76`; `checkPublishedUpdates`, `src/schema.ts:1045`; `collectKeys`, `src/validate-core.ts:345` | under |
| 9 | `superRefine` of `headersSchema`, `src/schema.ts:142`; `refineHttpCheck`, `src/schema.ts:246`; `superRefine` of `manualIncidentSchema`, `src/schema.ts:943` | under |
| 13, 12 | `ownView` and `objectCopy` of the frozen copy `test/reference/validate-core.ts:255`, `:208` | under |
| 10 | test helper at `test/client-transport.test.ts:192` | under |

No function in `src/` or `test/` is over the budget, and no complexity rule is suppressed.

### 3. Duplicated logic: `checked`

Read and `grep` over `src/` of pulse-contract and the `src/` of api, probe, status, notify, console and kit: `grep -nE "typeof [a-zA-Z]+ (===|!==) \"object\"" src/*.ts`, `grep -c "has an unknown field" src/*.ts`, `grep -nE "^(export )?const (text|nonEmpty|oneOf|epochMs|intBetween|atLeast|finite|integer|positiveId|list|flag|bool|singleLine|revisionSchema|secretSchema|timerMs)\b" src/*.ts`, `grep -rn "protocol === \"http:\"" */src`, `grep -rn "isEhloName\|envelopeAddress" contract/src notify/src`, plus `diff` of the matching blocks.

- The strict-object error builder written 8 times, `oneOf` and `flag` twice: finding 2.
- `isHttpUrl` twice in `src/` with different texts and rules: finding 3.
- `envelopeAddress`, `isEhloName` and `isHttpUrl` shared with pulse-notify by copy: finding 4.
- Unknown-key rejection twice with different texts; pulse-api re-declares strict http and tls check shapes: finding 5.
- Two revision schemas with different texts: finding 6.
- `src/client.ts` writes its body pipeline twice and re-implements `ownValue`: finding 10.
- pulse-probe's `postResult` re-implements the contract client's request init: finding 11.
- `test/reference/validate-core.ts` (319 lines) and `test/reference/validate.ts` (337 lines) are a frozen copy of the validators at `7ce23aa`, used as the oracle of the differential suite `test/validate-diff.test.ts:14` ("the candidate (src) against the frozen 7ce23aa copy path"). Deliberate: note.
- The dist freshness test exists twice, in `test/smoke.test.ts:15` and in pulse-kit `test/smoke.test.ts:30`, each with a hand-written module list; pulse-config's `check.yml` already runs `git diff --exit-code -- dist` (line 36 at the pin). Note; see finding 1.
- A capped body read with cancel exists in `src/client.ts:76-102` (`readText`) and in pulse-probe `src/check-domain.ts:53-79` (`readJson`). Neither exports it; the probe reader throws its own `RdapError`. Note.
- No copy of contract logic in the consumers for the wire header (`grep -rn '"x-pulse-contract"' */src` finds only `status/src/subscribe-test-support.ts:79`, a test helper), for `combineStates`/`aggregateUptime` or for `MAX_TIMER_MS` (`grep -rnE "2147483647|0x7fffffff" */src`: only TOTP code in console).

### 4. Dead code: `checked`

- `timeout 600 bun node_modules/typescript7/bin/tsc --noEmit --noUnusedLocals --noUnusedParameters`: exit 0, no output. No unused local or parameter.
- Export scan: a Node script listed every `export` of `src/*.ts` (387) and where each name occurs (word match): other `src/` files, `src/index.ts`, `test/`, and the files of api, probe, status, notify and console that mention `pulse-contract`. Exit 0.
  - 21 exports are neither re-exported by `src/index.ts` nor used by another `src/` file. 19 are used inside their own file, so only the `export` keyword is unused (for example `checkStatusSchema`, `src/schema.ts:97`; `notifyServiceStateSchema`, `src/notify-channels.ts:458`): note. `AggregatedUptime` (`src/components.ts:18`) is the return type of the public `aggregateUptime` but is not re-exported, so a consumer cannot name it: note. `adminSecretSchema` (`src/admin.ts:445`) is used nowhere: finding 9.
  - 86 public exports are used by no consumer at its `main`. pulse-contract is a library and four consumers pin a commit 3 behind `main`, api one 7 behind, so this is not dead code: note.
- Reachability: every `src/*.ts` file is imported by `src/index.ts` (`grep -n 'from "./' src/index.ts`: all 21 modules), and `package.json` exports only `./dist/index.js`. No file is dead.
- Unreachable branches (lines the coverage run lists): `src/validate-core.ts:36` (`firstError` with no issue; a failed Zod parse always has one) and `src/components.ts:72-75` (the `never` default of an exhaustive `switch`). Both defensive: note.
- `FetchJsonError` declares `path?: string` on `validation` (`src/client.ts:19`, documented in `docs/index.md:821` and `:879`), but the only producer sets `message` only (`src/client.ts:149`; `grep -n 'kind: "validation"' src/*.ts`). No consumer reads it (`grep -rn "error.path" */src`: none). Note.

### 5. Test quality: `checked`

- `timeout 600 bun run test`: exit 0, `397 pass`, `0 fail`, `121 expect() calls` (the tests assert with `node:assert`, which Bun does not count), `Ran 397 tests across 28 files. [6.83s]`. Coverage (threshold `lines = 0.8`, `bunfig.toml`): `All files | 99.66 | 99.44`. Uncovered lines: `src/client.ts` 123, `src/components.ts` 72-75, `src/validate-core.ts` 36 and 178-179.
- Tests without an assertion: a Node script split each `test/*.test.ts` into top-level `test(...)` blocks (311) and listed the blocks without `assert`/`expect` and without a call to a local asserting helper. Exit 0, 5 hits, all in `test/validate-diff.test.ts` (`:292`, `:631`, `:671`, `:705`, `:721`); each calls the asserting helper `same(...)`. No test asserts nothing.
- A test that mirrors the code: the dist freshness test keeps its own module list and has missed two modules: finding 1.
- Risky branches without a test:
  - `src/client.ts:123`, the non-Bun path of `isEncodingRefused`: the whole Node and browser behavior of the size cap on an encoded body rests on it, and the suite runs only under Bun. A Node 24 script against a local server that sends 8 MiB of JSON as 8183 gzip bytes: `fetchJson: {"kind":"too-large","maxBytes":5242880}` and `requestJson: {"kind":"too-large","maxBytes":5242880}`, exit 0. The documented behavior holds; the branch has no test. Note.
  - `src/validate-core.ts:178-179` (`lookupData` reaching the end of a null prototype chain): a Bun script with a null-prototype object in `jsonAssert[].equals` gives `{"ok":true,...}`, the same verdict as a plain object. Correct; untested. Note.
- Real clock in tests, against `AGENTS.md:77`: `test/notify-channels.test.ts:579-581` asserts `performance.now() - start < 50` around one validation. A Bun script timed the two inputs 20 times each: `from: min 0.47 ms, median 0.59 ms, max 4.56 ms`, `clientName: median 0.22 ms, max 0.45 ms`; 5 runs of the test passed. About 10x headroom: note. `test/validate.bench.test.ts:49` uses a loose `5000` ms bound and `test/client-memory-child.ts:32-35` a `Date.now()` loop: note.

### 6. Error handling: `checked`

- Every `catch` in `src/` (`grep -n -A2 "catch\b\|\.catch(" src/*.ts`): `src/client.ts:56`, `:143`, `:221`, `:227`, `:282`, `src/notify-channels.ts:75`, `src/manual-incident-public.ts:38`, `src/schema.ts:26`, `:372`, `src/runtime-settings.ts:101`, `src/validate-core.ts:564`. Each has a one-line reason or maps the error to a result. No empty or log-only `catch`. `src/` has no `throw`, no `.then(` and no `void` promise (`grep -nE "\.then\(|\bvoid [a-zA-Z(]" src/*.ts`: none); the shared `@typescript-eslint/no-floating-promises` rule ran clean in item 1.
- `verdict` (`src/validate-core.ts:556-569`) turns any exception into `<path>: is not a valid value`. Deliberate (validators never throw, documented in `docs/index.md:647`), but a bug in the contract itself would read the same as hostile input. Note.
- `interruptible` (`src/client.ts:227-234`) maps every non-interruption exception to `network`, also one thrown by the caller's `validate`: finding 8.
- Error shapes that differ for the same kind of failure: an unknown key (finding 5), a malformed revision (finding 6) and a non-http(s) URL (finding 3) each get two or three texts.

### 7. Consistency: `checked`

- `AGENTS.md:40` says "No `any`": `src/validate-core.ts:284` and `:299` cast `Object.prototype as any` to read `__lookupGetter__`/`__lookupSetter__`, each behind a `biome-ignore` with a reason. Note.
- `AGENTS.md:74` says tests sit next to the code as `src/<module>.test.ts`; `AGENTS.md:115` says tests live in `test/`, which the code follows (as in pulse-kit and pulse-notify). The file contradicts itself. Note.
- `AGENTS.md:44` forbids barrel files; `src/index.ts` (352 lines) is the package entry and only re-exports. Needed for a library: note.
- Exported functions without an explicit return type: a Node scan of `export function` and exported arrows in `src/`: none. Boolean names without `is`/`has`/`can`: none found by `grep`. File names are kebab-case.
- Shared config: `biome.json`, `eslint.config.js` (adds `.repos/**`), `tsconfig.json` and `lefthook.yml` extend pulse-config as in the other repositories. The pin `51e95b0` is 12 commits behind pulse-config `main`. api, console, deploy, notify, probe and status pin `04108fa` and run `pulse-workflows` in `lint`; pulse-contract (like kit and website) does not, because its pin predates the bin. `bun /tmp/.../config/bin/pulse-workflows.js` from pulse-config `main`, run in the copy: `pulse-workflows: ok (1 files, 1 uses)`, exit 0. Note.
- Configuration handling: not applicable beyond the above; `README.md:78` says there are no settings and no run step, and `src/` reads no `process.env` (`grep -rn "process.env" src`: none).
- Module layout: `AGENTS.md:59` and `:109` name `src/schema.ts`, `src/validate.ts` and `src/version.ts` as the places to search before adding a schema or check. Zod schemas live in 9 modules (`grep -l 'from "zod"' src/*.ts`: `admin`, `audit`, `notify-channels`, `resend`, `runtime-settings`, `schema`, `subscriptions`, `tokens`, `validate-core`) and validators in 7 (`validate`, `validate-admin`, `validate-audit`, `validate-core`, `validate-runtime`, `validate-subscriptions`, `validate-tokens`). The shared builders that findings 2, 3 and 6 show copied sit in `src/runtime-settings.ts`, which the search list does not name. Note.

### 8. Docs against code: `checked`

Claims of `README.md` and `docs/index.md` checked against the code:

- "A test fails when `dist/` is out of date" (`README.md:49`, also `AGENTS.md:112`): not for `dist/client.js` and `dist/components.js`. Finding 1.
- "`MAX_TIMER_MS` ... so no layer passes a delay above it to a timer" (`docs/index.md:709-710`): `fetchJson` and `requestJson` pass `timeoutMs` unchecked. Finding 7.
- The `network` row of the `FetchJsonError` table (`docs/index.md:816`) does not cover a throwing `validate`. Finding 8.
- The bounds table (`docs/index.md:691-707`): a Bun script ran `validateCheck` on each bound of each check type at and one step past the edge (`intervalMs`, `timeoutMs`, `latencyObjectiveMs`, domain `intervalMs`, `retries`, `retryDelayMs`, `port`, `warnDays`, dns `expected`, heartbeat `period` and `grace`, `availabilityTarget` on all six types), plus `UptimeDay.date` (`2028-02-29` accepted, `2027-02-29` and `2030-02-30` rejected), `UptimeDay.uptime` `100.01` and a maintenance window with `end == start`. Exit 0, `cases: 146; mismatches: 0`.
- `CheckUptime` "90 `days`" (`docs/index.md:38`, `:89`) is not checked by `validateCheckUptime`: one day passes (`ok=true`), while `CheckLatency` with 89 days fails with `latency.days: must have exactly 90 days`. The bounds table lists only the latency rule, so this is not a contradiction: note.
- "Unknown extra fields are accepted and kept" (`docs/index.md:685-686`) is the general rule; tcp, dns, domain and heartbeat checks, `Component`, `Location` and the strict shapes reject them, as other paragraphs say (`docs/index.md:142`, `:164`, `:651-655`). The item list at `docs/index.md:649` does not say that `validateCheck` rejects unknown keys on four of its six types. Note.
- The JSDoc of `validateCheck` says "(http, tls or heartbeat)" (`src/validate.ts:146`); the code handles six types (`src/validate.ts:111-139`). Note.
- `NotifyChannelDefinition.statusUrl` (`src/notify-channels.ts:145-149`) is not described in `docs/index.md` (`grep -n statusUrl docs/index.md`: none), although `docs/index.md:579-589` lists the other fields. Note (see finding 3).
- `docs/index.md:901` ("schemas in `schema.ts`, validators in `validate.ts`"): see item 7, module layout. Note.
- Checked and true: consumers named in `README.md:7` and `docs/index.md:889` (the five `package.json` files that pin the contract); the 5 MiB default (`src/client.ts:7`); the Lefthook globs (`README.md:65-67` against the pinned `lefthook.yml`); the CI pin in `package.json` and `ci.yml` (`51e95b0` in both); `zod` as the only runtime dependency at an exact version (`package.json`); `typescript` 6.0.3 installed for typescript-eslint (`node_modules/typescript/package.json`); `test/docs-inventory.test.ts` checks every `src/index.ts` export against `docs/index.md`; the size cap on an encoded body under Node (item 5).

## Issue candidates

### quality-contract-2026-11-30-1 (P3): the dist freshness test skips `dist/client.js` and `dist/components.js`

- Location: `test/smoke.test.ts:24-44`; claims at `README.md:49` and `AGENTS.md:112`.
- The test compares a fresh build with `dist/` for a hand-written list of 20 modules. `src/` has 22: `client` (the API client that status and console import) and `components` are missing. A change to either without `bun run build` passes `bun test`. CI still catches it, because pulse-config's `check.yml` runs `git diff --exit-code -- dist` (line 36 at the pin), and `bun run check` rebuilds first.
- Command (in the copy):
  ```sh
  ls src | sed 's/\.ts$//' | sort > src.list
  sed -n '/for (const file of \[/,/\].flatMap/p' test/smoke.test.ts | grep -o '"[a-z-]*"' | tr -d '"' | sort > smoke.list
  comm -23 src.list smoke.list
  printf '\n// stale\n' >> dist/client.js; printf '\n// stale\n' >> dist/components.js
  timeout 300 bun test test/smoke.test.ts -t "dist matches"
  printf '\n// stale\n' >> dist/schema.js
  timeout 300 bun test test/smoke.test.ts -t "dist matches"
  ```
- Output: `comm`: `client`, `components`. First test run: exit 0, `1 pass`, `0 fail`. Second run (with `dist/schema.js` stale too): exit 1, `AssertionError: dist/schema.js is out of date; run bun run build`, `1 fail`. The three files were restored afterwards.
- Fix direction: build the list from `readdirSync("src")` (pulse-kit's `test/smoke.test.ts:8` has the same hand-written list).

### quality-contract-2026-11-30-2 (P3): Duplication: the strict-object error builder is written 8 times, `oneOf` and `flag` twice

- Locations: `src/admin.ts:48`, `src/audit.ts:60`, `src/subscriptions.ts:103`, `src/tokens.ts:31`, `src/schema.ts:584`, `src/schema.ts:814`, `src/schema.ts:992`, and the exported `src/runtime-settings.ts:69`, which `src/resend.ts:2` and `src/notify-channels.ts:6` already import. The message builder `oneOf` of `src/audit.ts:72` equals the exported `src/runtime-settings.ts:76`; `flag` of `src/notify-channels.ts:127` equals `src/runtime-settings.ts:149`.
- Code conventions rules 1 and 2: a shared helper exists and five modules keep their own copy. A change of the text must be made in eight places.
- Command: `grep -c "has an unknown field" src/*.ts | grep -v ":0"` and `sed -n '<line>,+5p'` of each location.
- Output (exit 0): `src/admin.ts:1`, `src/schema.ts:3`, `src/audit.ts:1`, `src/runtime-settings.ts:1`, `src/tokens.ts:1`, `src/subscriptions.ts:1`. The five named copies print the same six lines: `error: (issue: { code: string; keys?: string[] }): string => issue.code === "unrecognized_keys" ? \`has an unknown field: ${(issue.keys ?? []).join(", ")}\` : "must be an object"`; the three in `schema.ts` differ only by `issue.keys.join` without `?? []`.
- Fix direction: `src/runtime-settings.ts` imports `plainText` from `src/schema.ts:1`, so `schema.ts` cannot import back; move the builders to `schema.ts` or a small leaf module and import them everywhere.

### quality-contract-2026-11-30-3 (P3): Duplication: `isHttpUrl` exists twice with different texts, and only the check URL rejects credentials

- Locations: `src/schema.ts:22-30` (`httpUrl` adds `hasUserinfo`, `:31-41`) and `src/notify-channels.ts:71-79` (used by `statusUrl`, `:145-149`).
- Command: a Bun script that imports the copy's `src/index.ts` and runs `validateCheck({ id: "a", name: "A", intervalMs: 60000, url })` and `validateNotifyChannelDefinition({ id: "c", type: "slack", urlFile: "slack-ops.txt", statusUrl: url })` for `url` = `ftp://a.test/` and `https://user:secret@a.test/`.
- Output (exit 0):
  ```text
  ftp://a.test/
    validateCheck url:                         check.url: must be an http: or https: URL
    validateNotifyChannelDefinition statusUrl: channel.statusUrl: must be a valid http(s) url
  https://user:secret@a.test/
    validateCheck url:                         check.url: must not contain a username or password
    validateNotifyChannelDefinition statusUrl: ok
  ```
- `statusUrl` is not described in `docs/index.md`, so the credential rule for it is not documented either way.

### quality-contract-2026-11-30-4 (P3): Duplication: pulse-contract and pulse-notify keep copies of each other's address, EHLO and URL checks

- Locations: pulse-contract `src/notify-channels.ts:106-109` (`envelopeAddress`) and `:112-125` (`HOST_LABEL`, `LITERAL_BODY`, `isAddressLiteral`, `isHostName`, `isEhloName`), with the comments "Source rule: `envelopeAddress` of notify `src/channels/mailer.ts`" (`:104`) and "Source rule: `isEhloName` of notify" (`:111`); pulse-notify `src/channels/mailer.ts:6-23` and `:35-38`. pulse-contract `src/notify-channels.ts:71-79` (`isHttpUrl`) and pulse-notify `src/channel-schema.ts:7-15`.
- A channel that the admin validator accepts must also pass notify's own parsing; the two rule sets can drift apart. Notify depends on the contract, so one exported copy would do.
- Command (from `.repos`):
  ```sh
  diff <(sed -n 112,125p contract/src/notify-channels.ts | grep -v "^$") <(sed -n 6,23p notify/src/channels/mailer.ts | grep -v "^$" | grep -v "^/\*\*" | sed 's/^export //')
  diff <(sed -n 106,109p contract/src/notify-channels.ts) <(sed -n 35,38p notify/src/channels/mailer.ts | sed 's/^export //')
  diff <(sed -n 71,79p contract/src/notify-channels.ts) <(sed -n 7,15p notify/src/channel-schema.ts)
  ```
- Output: first `diff` exit 0, second `diff` exit 0 (identical after dropping `export`, blank lines and the doc comment); third `diff` exit 1, only the comment differs: `<     // An unparseable URL is not an http(s) URL.` / `>     // An unparseable URL is simply not an HTTP URL.`

### quality-contract-2026-11-30-5 (P3): Duplication: unknown-key rejection is written twice with different texts, and pulse-api re-declares the http and tls check shapes

- Locations: `src/validate.ts:97-104` (`unknownKey`, tcp, dns, domain and heartbeat only), `src/validate-admin.ts:61-64`, the Zod strict objects (finding 2); the type error `must be "http", "tls", "tcp", "dns", "domain" or "heartbeat"` at `src/validate.ts:138` and `src/validate-admin.ts:59`. pulse-api `src/config.ts:88` (`HTTP_SCHEMA`), `:113` (`TLS_SCHEMA`, with its own `host`, `port`, `warnDays` rules and `z.never` fields) and `:135` (`HTTP_ONLY_FIELDS`) re-declare what `httpCheckSchema` (`src/schema.ts:267`) and `tlsCheckSchema` (`src/schema.ts:322`) hold, to make them strict.
- One kind of failure gives three texts, and `validateCheck` accepts an unknown key on an http or tls check (the general rule of `docs/index.md:685-686`), so the api keeps its own strict copy.
- Command: a Bun script that imports the copy's `src/index.ts` and adds `extra: 1` to a valid http check, a tcp check, an admin http check input, a component and a token create input.
- Output (exit 0):
  ```text
  validateCheck http: ok
  validateCheck tcp: check.extra: is not allowed on a tcp check
  validateAdminCheckInput http: check.extra: is not allowed on this check
  validateComponent: component: has an unknown field: extra
  validateTokenCreateInput: token: has an unknown field: extra
  ```

## Notes

All findings below are `P3` and not issue candidates.

### quality-contract-2026-11-30-6 (P3): Duplication: two revision schemas with different error texts

- Locations: `src/admin.ts:55-57` (`must match ^sha256-[0-9a-f]{64}$`) and the exported `src/runtime-settings.ts:85-87` (`must be a revision sha256-<hex>`), which `src/notify-channels.ts:8` imports.
- Command: a Bun script that runs `validateAdminConfigSummary({ revision: "sha256-xyz", checks: [] })` and `validateServiceNotifyChannels({ revision: "sha256-xyz", channels: [] })`.
- Output (exit 0): `config.revision: must match ^sha256-[0-9a-f]{64}$` and `channels answer.revision: must be a revision sha256-<hex>`.

### quality-contract-2026-11-30-7 (P3): `fetchJson` passes `timeoutMs` above `MAX_TIMER_MS` to the timer, which fires after about 1 ms

- Location: `src/client.ts:214` (`schedule(() => interrupt("timeout"), options.timeoutMs)`, default `setTimeout` at `:59-62`); claim at `docs/index.md:709-710`.
- Command: a Bun script with a local `Bun.serve` on `127.0.0.1:0` that answers `[]` after 200 ms, then `fetchJson(url, { fetch, validate: (raw) => ({ ok: true, value: raw }), timeoutMs })` for `MAX_TIMER_MS`, `MAX_TIMER_MS + 1` and `NaN`.
- Output (exit 0): `timeoutMs=2147483647: ok after 204 ms`; `TimeoutOverflowWarning: 2147483648 does not fit into a 32-bit signed integer. Timeout duration was set to 1.` and `timeoutMs=2147483648: {"kind":"timeout","timeoutMs":2147483648} after 9 ms`; `timeoutMs=NaN: {"kind":"timeout","timeoutMs":null} after 1 ms`.
- Contrived: consumers bound their values (for example pulse-status `src/server.ts:794` `checkMs(...)`).

### quality-contract-2026-11-30-8 (P3): a throwing `validate` callback is reported as `network`

- Location: `src/client.ts:227-234`; the `network` row of `docs/index.md:816` names only a rejected `fetch` or body read and a refused content coding.
- Command: a Bun script with a local server that answers `[]` and a `validate` that throws `TypeError("bug in the caller's validator")`, for `fetchJson` and for `requestJson` (`method: "POST"`).
- Output (exit 0): `fetchJson: kind=network cause=TypeError: bug in the caller's validator` and `requestJson: kind=network response={"status":200,"etag":null,"wire":{"status":"ok"}}`. The cause is kept, so nothing is lost, but a caller that retries `network` failures retries a bug. The contract's own validators never throw.

### quality-contract-2026-11-30-9 (P3): dead export `adminSecretSchema`

- Location: `src/admin.ts:444-445`: `/** The schema of the optional write-only heartbeat secret; exported for the validators. */ export const adminSecretSchema = secretSchema;`
- Command (from `.repos/contract`): `grep -rn "adminSecretSchema\|AdminSecret\b" src test docs README.md ../*/src`.
- Output (exit 0): only `src/admin.ts:445` and its clone path. No validator, test, doc or consumer uses it, and `src/index.ts` does not re-export it.

### quality-contract-2026-11-30-10 (P3): Duplication: `src/client.ts` writes its body pipeline twice and re-implements `ownValue`

- Locations: the 2xx path of `exchange` (`src/client.ts:170-182`) and of `requestBody` (`:323-340`): wire mismatch, refused coding, `readText`, `too-large`, `parseBody`, each written twice. The base URL with a trailing slash: `:407` and `:431`. `errorText` (`:286-291`) re-implements `isObject` and `ownValue` of `src/validate-core.ts:8` and `:15`; `src/tokens.ts:95` and `:133` read `Object.getOwnPropertyDescriptor(...)?.value` by hand; `src/manual-incident-public.ts:15` repeats the `isObject` test.
- Command: `grep -nE "typeof [a-zA-Z]+ (===|!==) \"object\"" src/*.ts` and `grep -nE "getOwnPropertyDescriptor\(" src/*.ts | grep -v "^src/validate-core.ts"`.
- Output (exit 0): `src/client.ts:286: if (typeof raw !== "object" || raw === null || Array.isArray(raw)) {`, `src/manual-incident-public.ts:15: if (typeof value !== "object" || value === null || Array.isArray(value)) {`, `src/validate-core.ts:9`, `:308` (a deliberate copy on captured built-ins); `src/client.ts:289`, `src/manual-incident-public.ts:7`, `src/tokens.ts:95`, `src/tokens.ts:133`.

### quality-contract-2026-11-30-11 (P3): Duplication: pulse-probe's `postResult` re-implements the contract client's request rules

- Locations: pulse-probe `src/client.ts:396-403` (`PostInit`, `isIdentityCoding`), `:431-446` (`redirect: "manual"`, `decompress: false`, `accept-encoding: identity`, `AbortSignal.any` with a timeout) and `:63-67` (`join`); pulse-contract `src/client.ts:105-127` (`ClientInit`, `clientInit`, `isEncodingRefused`), `:202` and `:407`/`:431`.
- Command (from `.repos`): `sed -n 395,450p probe/src/client.ts` and `sed -n 104,127p contract/src/client.ts`.
- Output (exit 0): both build the same init (`redirect: "manual"`, `decompress: false`, `accept-encoding: identity`) and treat absent, empty and `identity` as the only allowed coding after `trim().toLowerCase()`. The probe never reads the answer body, which `requestJson` does not offer; a parameter for that would let it reuse the contract client. Also a capped body reader exists twice (item 3).

### Other notes

- Lint infos and shared config: item 1 (`useTemplate` in a test, deprecated `recommended` field in pulse-config).
- `any` with `biome-ignore` in `src/validate-core.ts:284` and `:299`; `AGENTS.md:74` against `:115`; the package entry barrel; the config pin and `pulse-workflows`: item 7.
- Docs notes: `CheckUptime.days` length, the general unknown-key rule, the `validateCheck` JSDoc, `statusUrl` and the module list of `docs/index.md:901`: item 8.
- Uncovered lines, untested Node branch, real-clock tests: item 5. The never-set `validation.path` and unused `export` keywords: item 4.
- `verdict` catches everything by design: item 6.
- Consumers pin the contract 3 (probe, status, notify, console) and 7 (api) commits behind `main`; the api gap includes `src/client.ts`, `src/validate*.ts` and `src/version.ts` (`gh api repos/lorenzh/pulse-contract/compare/1b5e7d3...baf6aec`).
