# Quality audit: pulse-notify (2026-12-28)

## Scope

- Issue: lorenzh/pulse-meta#994, periodic code quality audit of `main` of pulse-notify. The issue comments hold only the Factory claim; there are no decisions and no review feedback. There was no earlier quality report of notify at this path. Every finding below was checked on the commits listed here.
- Audit date: 2026-12-28 (UTC).
- Examined commits:

| Repository | Commit | What was read |
| --- | --- | --- |
| pulse-notify | `6f4efe1fc776f43e1ead8e0f24b688cc4aa56faa` | `main`: all of `src/`, `test/`, `README.md`, `docs/`, `AGENTS.md`, `package.json`, `.github/workflows/ci.yml`. Installed, linted, typechecked, tested and run in a temporary copy. |
| pulse-config | `88996cb46fe723c4f7f395477e049029cd847c81` | `main`. notify pins `04108fa0c67d9a79c0f6d1ade4dd78df3ad8a4a7`. `diff -q` of `eslint.config.js`, `biome.json`, `tsconfig.base.json` and `lefthook.yml` between the installed pin and the clone of `main`: identical. |
| pulse-contract | `baf6aece0df479986511df8a7c9ef3e7e39ddc49` | notify pins `96f33aaa85188c0794dedca89035f9c5500f85ee`. `diff -rq` of the installed `src/` against the clone: no difference. `src/client.ts` (`fetchJson`, `requestJson`) and `src/resend.ts` were read. |
| pulse-kit | `ece6a8990350deed4e6b780adbdc4ee75b09a07b` | notify pins `236df214f9df8658f2992dd6f7c100952c07102b`. `diff -rq` of the installed `src/` against the clone: `main` adds `address-guard.ts`, `failure-limiter.ts`, `guarded-fetch.ts`, `ip-classifier.ts` and changes `index.ts`. The installed `index.ts`, `http.ts`, `is-record.ts`, `timer.ts` and `settings.ts` were read. |
| pulse-api | `8959e0469a7b7a16e2329e968a7c42e176d287c6` | `src/`, for duplication and for the manual incident write path. |
| pulse-status | `f220fbc27a2d733e583aba63e5949062f29d9861` | `src/`, for duplication. |
| pulse-probe | `92f55df473d2032f8d7cc0ab8e393d84d108d9ba` | `src/`, for duplication. |
| pulse-console | `b6c737d49ba7e3fe734c332304cb908d7f820804` | `src/`, `grep` for duplication only. |
| pulse-meta | `65b03892e525f495b338965dee780f35a440e0f7` | this repository, `docs/code-conventions.md` |

- Method: `rsync` of the notify clone (without `.git`) into `mktemp -d`, then `bun install --frozen-lockfile` (Bun 1.4.0): exit 0, `123 packages installed`; the `prepare` script printed `exit status 128` from `lefthook install` (no `.git` in the copy) and its `|| true` kept the install green. No package or tool was added. The repository's own scripts ran under `timeout 600`. Extra measurements used only what the install brings: the shared ESLint setup (through `pulse-eslint`) with the complexity threshold at 0 and, separately, four rules of the installed `@typescript-eslint/eslint-plugin` for the AGENTS.md TypeScript rules (both configs written into the copy and removed after use), `tsc` with extra flags, `grep`, `diff`, and short Bun and shell scripts outside the copy that import the copy's modules or start `bun --no-env-file src/index.ts` of the copy. The scripts are described with each finding, so they can be rebuilt. Local runs used only `127.0.0.1`: a closed port (`http://127.0.0.1:9`) or a fake pulse-api on port `0` started by the script. Every started process was stopped with `SIGTERM` or `kill`. The copy and the scripts were removed at the end.
- Results: 15 findings: 2 `P2`, 13 `P3`. 5 are issue candidates. No item is blocked.

## Checklist

### 1. Lint and typecheck: `checked`

- `timeout 600 bun run lint` (`biome check . && pulse-eslint . && pulse-workflows`): exit 0. Biome: `Checked 138 files in 152ms. No fixes applied. Found 2 infos.` ESLint: no output. `pulse-workflows: ok (1 files, 3 uses)`.
  - `lint/style/useTemplate` at `test/channel-fields.test.ts:147:33` and `test/channel-fields.test.ts:176:49`. Style only: note.
  - `deserialize DEPRECATED` at `node_modules/@lorenzh/pulse-config/biome.json:41:13` (`The use of the recommended field has been deprecated`). Belongs to pulse-config: note.
- `timeout 600 bun run typecheck` (`bun node_modules/typescript7/bin/tsc --noEmit`, TypeScript 7.0.2): exit 0, no output.
- `timeout 600 bun run check`: exit 0 (`Found 2 infos.`, `pulse-workflows: ok`, `811 pass`, `0 fail`).
- `pulse-eslint --no-inline-config` (shared config, inline directives ignored) shows what the seven `eslint-disable-next-line` directives hide: in `src/` `sonarjs/no-clear-text-protocols` at `src/channels/smtp-send.ts:209` and `src/channels/teams.ts:26`, both with a reason comment on the line above; in `test/` four `no-clear-text-protocols` on fixture URLs (`test/api.test.ts:164`, `test/config.test.ts:37`, `test/security.remote-review.test.ts:270`, `test/support.ts:298`, each with a `--` reason) and `sonarjs/no-os-command-from-path` at `test/smtp-stub.ts:20`, whose directive (`test/smtp-stub.ts:19`) has no reason. Note. No `biome-ignore`, `@ts-ignore` or `@ts-expect-error` (`grep -rn "eslint-disable\|biome-ignore\|@ts-expect-error\|@ts-ignore" src test`: the seven ESLint directives only).
- AGENTS.md TypeScript rules, checked with the installed plugin (`pulse-eslint --no-inline-config --config eslint.conv.config.js -f json src test`, rules `explicit-module-boundary-types`, `no-explicit-any`, `no-non-null-assertion`, `consistent-type-imports` with inline type imports): exit 0, no message. Every exported function has an explicit return type; no `any`, no non-null `!`, no value import of a type.

### 2. Complexity: `checked`

The shared budget is `"sonarjs/cognitive-complexity": ["error", 15]` (`node_modules/@lorenzh/pulse-config/eslint.config.js`). To read every value, the audit ran the shared config with the threshold at 0 (`eslint.cc.config.js` in the copy: the base config with that one rule mapped to `["error", 0]`, plus the repository's `.repos/**` ignore), then removed that file:

`timeout 600 ./node_modules/.bin/pulse-eslint --no-inline-config --config eslint.cc.config.js -f json src test`: exit 1, because every function above 0 is reported (824 functions, 430 in `src/`, 394 in `test/`). Highest values in `src/`:

| Value | Function | Against 15 |
| --- | --- | --- |
| 15 | `main`, `src/index.ts:196` | at the budget |
| 15 | `Notifier.#poll`, `src/notifier.ts:478` | at the budget |
| 14 | `fetchManualIncidents`, `src/api.ts:291` | under |
| 14 | `detectEvents`, `src/detector.ts:53` | under |
| 14 | `Notifier.#pollChannel`, `src/notifier.ts:705` | under |
| 14 | `IncidentWorker.#runEvent`, `src/subscriber-fanout.ts:479` | under |
| 13 | `planAlerts`, `src/alert-poll.ts:41`; `baseOf`, `src/config.ts:176`; `parseJson`, `src/ledger.ts:346` | under |
| 12 | `ChannelSync.#applyAnswer`, `src/channel-sync.ts:256`; `expiryAlerts`, `src/expiry-alerts.ts:72`; `loadRows`, `src/ledger.ts:555`; `Ledger.pending`, `src/ledger.ts:1194`; `Ledger.failed`, `src/ledger.ts:1209`; `Ledger.pruneAlerts`, `src/ledger.ts:1454`; `#selectStep`, `src/subscriber-fanout.ts:170` | under |

Highest in tests: 15 for the fake api handler `test/support.ts:188`, 14 `test/channel-fields.test.ts:140`, 13 `test/smtp-stub.ts:122`. No function is over the budget, and no directive disables `cognitive-complexity` (item 1). Two functions sit exactly at the budget: one more branch in `main` or `#poll` fails `bun run lint`. Note.

### 3. Duplicated logic: `checked`

Read and `grep` over `src/` of notify, api, probe, status, kit, contract and console, for example `grep -rnE "function (redactUrl|sha256|realSleep|sleep|codeOf|errorCode|errorFields|errorName|errorReason|isErrno|isRecord|fetchWithTimeout|isDateMs)\b|8\.64e15|defaultSchedule: Schedule|export type Schedule" --include=*.ts */src`, the `start*` loop functions of each service, then `diff` of similar blocks.

- The self-rescheduling loop with `start`/`stop` is written five times in notify and again in api, status and probe; kit has no periodic runner. Finding 4.
- Two `realSleep`, two `Sleep` types and three `Schedule` adapters in notify, one more `Schedule` type and adapter in status. Finding 6.
- `isRecord` copied twice while `src/ledger.ts:20` imports it from pulse-kit. Finding 7.
- The cause-chain walk that copies `code` is the same in `src/channels/http-post.ts:18-23` and `src/api.ts:92-97` (`diff` exit 0). Finding 8.
- `answer` of the subscription listener copies the kit's `sendJson`. Finding 9.
- The channel file is read and parsed twice with two error shapes. Finding 10.
- The confirmation queue limit L6 (100) is defined twice. Finding 11.
- SHA-256 hex helpers: identical one-liners `sha256` (`src/channel-sync.ts:61-63`) and `sha256Hex` (`src/subscriber-mail.ts:14`); five more inline `createHash("sha256")` sites (`src/detector.ts:108`, `src/channels/email.ts:55`, `src/channel-set.ts:35`, `src/budget-alerts.ts:27`, `src/subscription-server.ts:50`), four of them cut to 32 hex. Note.
- `err instanceof Error ? err.name : "unknown"` six times inline (`src/subscription-server.ts:121`, `src/notifier.ts:549`, `src/subscriber-store.ts:557`, `src/subscriber-fanout.ts:182`, `369`, `456`), although `errorName` exists (`src/index.ts:663-665`). `(err as NodeJS.ErrnoException).code` ten times in `src/ledger.ts`, `src/ledger-lock.ts` and `src/index.ts` (`grep -rn "as NodeJS.ErrnoException" src | wc -l`: 10), although `isErrno` exists (`src/ledger-lock.ts:293`). Note.
- Across repositories: the `Date` range constant `MAX_DATE_MS = 8.64e15` (`src/api.ts:169`) and `MAX_TIME_MS = 8.64e15` in status (`src/syndication.ts:58`); `codeOf` (`src/channels/smtp-send.ts:95`) against `errorCode` in probe (`src/attempt.ts:20`), api (`src/config-reload.ts:64`), status (`src/runtime-settings.ts:104`), console (`src/server.ts:1245`) and twice privately in kit (`src/secret-file.ts:4`, `src/atomic-write.ts:7`). Note.
- `src/api.ts:148-149` (`noRedirect`) and `src/api.ts:381` add `redirect: "manual"`, which the contract client already sets (`node_modules/@lorenzh/pulse-contract/src/client.ts:114`). README.md:5 says notify keeps its own wrapper on purpose. Note.

### 4. Dead code: `checked`

- `timeout 600 bun node_modules/typescript7/bin/tsc --noEmit --noUnusedLocals --noUnusedParameters`: exit 0, no output. No unused local or parameter.
- Export scan: a Bun script listed every `export` of `src/**/*.ts` and every other file of `src/` and `test/` that names it (word match). Exit 0: `exports unused: 95; test-only: 20`. A second pass counted each of the 95 in its own file: every one is used there (`grep -cw` above 1 for all), so none is dead; they are exported without need (types and constants of the module's own interface). Of the 20 test-only exports, 19 are also used in their own file; `fetchChecks` (`src/api.ts:251`) is used by tests only. Finding 12.
- Reachability: the same script followed the relative imports from `src/index.ts`: `src files: 45; reached: 45; unreached: 0`. Every helper of `test/` is imported (`test/mail-decode.ts` 1, `test/smtp-stub.ts` 3, `test/subscriptions-support.ts` 10, `test/support.ts` 44 importers).
- Unreachable code: the `catch` of `postResults` (`src/resend-commands.ts:76-81`) cannot run with the production `postResult`, which never rejects (finding 1).

### 5. Test quality: `checked`

- `timeout 600 bun run test`: exit 0, `811 pass`, `0 fail`, `1434 expect() calls`, `Ran 811 tests across 68 files. [10.99s]`. Coverage (threshold `lines = 0.8`, `bunfig.toml`): `All files | 98.77 | 98.30`. Uncovered lines: `src/channels/email.ts` 40-41, `src/channels/factory.ts` 48-51, `src/channels/message.ts` 67, 73-76, 116-119, `src/channels/routing.ts` 99, `src/channels/slack.ts` 14-15, `src/channels/teams.ts` 15-17, `src/config.ts` 119, 262-266, 300, `src/detector.ts` 35-38, 139-145, `src/index.ts` 218-220, 473-484, 519, 591, 663, 852-855, 867-869, `src/ledger.ts` 743-744, `src/notifier.ts` 117-128, `src/remote-channels.ts` 162-163, `src/resend-commands.ts` 76-80, 93-96, `src/subscription-server.ts` 158-159. Most are `never` defaults and wiring of real timers.
- The test output is clean: three `info` lines `pulse-notify started` and the summary lines of `test/security-review.test.ts`; no error or stack trace (`grep -c '"level"' /tmp/notify-test.txt`: 3, all `info`).
- Risky branches without a test: finding 13 (a ledger write failure after an acknowledged result post, the ledger flush failure at shutdown), finding 1 (the failed result post), and the two `realSleep` copies (finding 6). `src/detector.ts:137-146` (a manual incident resolved with only its creation message) is uncovered too, but pulse-api always appends an update when it resolves (`src/manual-incidents.ts:328-330` in api), so the branch is defensive. Note.
- Tests without an assertion: a Bun script found 673 `test(...)` calls and looked in each body for `assert`, `expect(`, `.rejects`, `.throws`. 18 bodies have none; each calls a helper that asserts (`assertParity`, `mailHandover`, `runExecutable`, `runPublic`, `refused`), read by hand. No test asserts nothing.
- Tests that mirror the implementation: `test/subscriptions-fanout.test.ts:274` and `:586` rebuild the Message-ID with the same formula as `src/subscriber-mail.ts` (`createHash("sha256").update(...).digest("hex").slice(0, 32)`). A change of the formula in both places passes; the documented property (the same Message-ID on every retry, `docs/operation.md:92`, `:100`) is not compared between two sends there. Note. `test/channel-set.test.ts:57` uses a literal digest, which is fine.

### 6. Error handling: `checked`

- `grep -rn -A3 "catch\b\|\.catch(" src` (non-test) and reading every block:
  - A failed resend result post is not logged at all: finding 1.
  - `pollResendCommands` says it never rejects, but it can, and its loop has no `catch`: finding 3.
  - Catches that drop the error, each with a reason comment: `src/subscription-settings.ts:76`, `src/subscribers-cli.ts:35`, `src/ledger.ts:383`, `src/channel-schema.ts:11`, `src/ledger-lock.ts:58`, `189`, `src/redact.ts:6`, `30`, `src/channels/routing.ts:99`, `src/metrics.ts:175`, `src/index.ts:708`, `776`, `1023`, and the `.catch(() => {})` with a comment at `src/timeout.ts:29`, `src/channels/smtp-send.ts:228`, `239`, `src/subscriber-fanout.ts:275`, `475`, `src/notifier.ts:451`, `src/index.ts:449`.
  - Without a reason comment (AGENTS.md: "A deliberate ignore has a one-line comment that says why"): `src/index.ts:216` (`await state.notifier?.stop().catch(() => {})`), `src/index.ts:358` (`void notifier.stop().catch(() => {})`) and `src/subscriber-fanout.ts:315` (`catch { return undefined; }`; the JSDoc above covers it). Note.
  - Log-only catches in background work, all at `warn` or `error` with a "next poll retries" text: `src/delivery.ts:161`, `177`, `262`, `280`, `src/notifier.ts:546`, `580`, `588`, `618`, `640`, `744`, `784`, `848`, `921`, `947`, `963`, `1006`, `src/resend-commands.ts:35`, `47`, `93`, `src/subscriber-fanout.ts:180`, `367`, `454`, `src/subscriber-store.ts:555`, `src/channel-sync.ts:177-179`. Fine.
- Ignored promise rejections: `@typescript-eslint/no-floating-promises` and `no-misused-promises` pass (item 1). The `void` stops in the lost-lock path (`src/index.ts:356-359`) have no `catch`; `resendLoop.stop()` there awaits a poll that can reject (finding 3), but `exit(2)` follows in the same tick. Note.
- Different error shapes for the same failure:
  - A failed `/service/*` call has four shapes: `getService` throws `ApiReadError` (`src/api.ts:398-402`); `sendService` returns a result (`src/api.ts:406-424`), which the claim turns into `ResendServiceError("claim failed: <kind>")` (`src/index.ts:796`), the report into a `warn` with `reason` (`src/index.ts:871`), and the result post into a silent `"retry"` (finding 1).
  - The channel file JSON error: finding 10.
  - Plain `Error` (name `Error`) is thrown at `src/ledger.ts:372`, `1126`, `1178`, `src/notifier.ts:171`, `src/channels/http-post.ts:17`, `64`, `src/timeout.ts:32` and `src/channels/factory.ts:50`; AGENTS.md says "Throw only `Error` subclasses with a `name`". A webhook 5xx is a plain `Error`, an SMTP failure an `SmtpError`, a permanent one a `PermanentDeliveryError`. The log fields of `errorFields` (`src/errors.ts:58-74`) carry message, code and cause, not the name, so the log does not show the difference. Note.

### 7. Consistency: `checked`

Against notify `AGENTS.md` and the layout of api, probe, status and console:

- "Do not export a function only for a test": finding 12.
- "Never swallow an error silently": findings 1 and 3, and the uncommented ignores of item 6.
- "Wrap with `{ cause }`" and "Use `as` only right after a check": `src/config.ts:358` throws `cannot read config file ...` without `cause` and reads `(err as Error).message` without a check; the same `as` at `src/config.ts:364` and `src/index.ts:182`. Part of finding 10.
- "Throw only `Error` subclasses with a `name`": eight plain `Error` throws, item 6. Note.
- "Use pulse-kit ... before writing infrastructure code": findings 4, 6, 7 and 9.
- Entry point: notify starts `src/index.ts` (`package.json` `start`); api, probe, status and console start `src/main.ts`. notify `AGENTS.md:51` still says "I/O ... stays in `main.ts`", while `AGENTS.md:105` names `src/index.ts`. Note.
- Test layout: `AGENTS.md:74` says "Tests sit next to the code as `src/<module>.test.ts`", `AGENTS.md:113` says "Tests live in `test/`, not next to the code". The code follows line 113 (`ls src/*.test.ts`: none; `test/*.test.ts`: 68). api, probe, status and console keep tests in `src/` (100, 31, 44, 90 files). The AGENTS.md contradicts itself. Note.
- Configuration handling: env settings and the channel config parser share `src/config.ts` (532 lines); probe, status and console read settings in `src/settings.ts`. The loader is `loadSettings` in notify and probe, `readSettings` in status and console. Every reader comes from pulse-kit (`readInt`, `readMs`, `readPort`, `readString`, `readEnum`, `readUrl`, `readSecretFile`), like in the other services. Note.
- Timer injection has two shapes: `Schedule` (`(fn, ms) => cancel`, `src/types.ts:171`) almost everywhere, a `setTimeout`/`clearTimeout` pair in `CleanupTimerDeps` (`src/subscriber-store.ts:524`, wired at `src/index.ts:594-599`); `startResendLoop` writes the `Schedule` type out inline (`src/resend-commands.ts:112`). Note.
- Mixed concerns: `src/index.ts` (1115 lines, the largest module after `src/ledger.ts`) holds, besides the wiring, the channel loop with report coalescing (`startChannelLoop`, `src/index.ts:841-938`), the lock heartbeat loop (`src/index.ts:947-969`), the mapping of resend HTTP answers to outcomes (`src/index.ts:783-815`), the subscription wiring (`openSubscriptions`, `src/index.ts:517`) and two CLI runners (`runCli` `:984`, `runSubscribersCli` `:1076`). It is the entry module, not a handler, so this is a note.
- Booleans, naming, imports: item 1 (convention rules exit 0). Files are kebab-case (`ls src src/channels test`).
- Pins: pulse-config, pulse-contract and pulse-kit are pinned to full SHAs; the shared config files and the contract `src/` equal their `main`; kit `main` has four more modules (scope table). Note.

### 8. Docs against code: `checked`

Read `README.md`, `AGENTS.md` and every page of `docs/`, then checked the claims with the code, local runs and scratch scripts. Contradictions: findings 1, 2, 5 and 15.

Claims checked and correct:
- Every default of `docs/configuration.md` (a Bun script called `loadSettings` of the copy with `PULSE_NOTIFY_CONFIG` only): `{"channelsPollMs":15000,"commandPollMs":5000,"apiUrl":"http://localhost:3000","statePath":"./notify-state.json","pollMs":5000,"retryDelayMs":1000,"retryMaxDelayMs":60000,"retryAttempts":12,"timeoutMs":5000,"logLevel":"info","healthHost":"127.0.0.1","healthMaxFailedPolls":5,"lockLeaseSeconds":60,"stateRetentionDays":30,"apiMaxBytes":5242880}`; budget threshold 25 (`src/config.ts:425`); subscription listener `127.0.0.1:9300` (`src/subscription-settings.ts:232-233`).
- The error texts of `docs/configuration.md` (`must be an integer from 1 to 2147483647`, `from 30 to 12884901`, `of at least 1`, `>= 0` for `PULSE_NOTIFY_RETRY_ATTEMPTS`, `must be at least PULSE_NOTIFY_RETRY_DELAY_MS`): same script, every text printed as documented.
- Service reads: 5000 ms (`src/api.ts:331`) and 1048576 bytes (`ADMIN_MAX_BODY_BYTES`, contract `src/admin.ts:24`); report heartbeat 60000 ms (`src/index.ts:678`); resend posts at most 20 per poll (`src/resend-commands.ts:7`); acknowledged command rows pruned after 7 days (`src/ledger.ts:60`); takeover marker stale after 10 s (`src/ledger-lock.ts:43`); subscription limits (cooldown 600000 ms, 3 mails, window 3600000 ms, queue 100, 3 attempts, 12 passes, 60000 ms send cap, body 1024 bytes, `x-pulse-contract: 1`).
- `GET /components` is read only with a `budget-low` channel (`src/notifier.ts:490-496`). The README feed list and the delivery and retry rules of `docs/channels.md` (`retryDelay`, `src/delivery.ts:41-42`) match.
- Every log message of the table in `docs/operation.md:148-185` exists in `src/` with the documented level (a shell loop with `grep -rF`). The other way round, 24 of the 60 log messages in `src/` are in no doc (for example `channel file applied`, `service report failed`, `state lock heartbeat failed`, `poll failed unexpectedly`, `ledger flush failed, pending keys are resent`). The docs do not claim to list all. Note.
- `docs/development.md`: commands, the Lefthook commands (pulse-config `lefthook.yml`) and the two `uses:` refs at the `package.json` pin of pulse-config (`.github/workflows/ci.yml`) match.

## Issue candidates

Ranked by how much a fix is worth.

### quality-notify-2026-12-28-1 (P2): a failed resend result post is never logged, although the docs list a `warn` line for it

- Location: `src/index.ts:799-811` (`postResult` maps every failed `sendService` answer to `"retry"`), `src/resend-commands.ts:83` (`if (outcome === "retry") continue;`, no log), `src/resend-commands.ts:76-81` (the only `warn`, in a `catch` that the production `postResult` never reaches).
- Claim: `docs/operation.md:160` lists `warn` `resend result post failed, the next poll retries` with `command`, `error`, `code`, `cause`; `docs/operation.md:61` says "A timeout, a network error or another status leaves the result for the next poll".
- What happens: `sendService` resolves with a result for every failure (contract `requestJson`, `src/client.ts:374-384`, maps errors to `{ ok: false }`), so `postResult` never rejects. A `5xx`, a timeout or a network error becomes `"retry"`, and `postResults` skips it without a log line. The retry itself works. An operator sees nothing while result posts fail; claims and reports of the same api do log (`resend claim failed`, `service report failed`). Coverage lists `src/resend-commands.ts` 76-80 as never run.
- Command (end to end, local only): a shell script started a fake pulse-api with `Bun.serve` on `127.0.0.1` port `0` (wire header `x-pulse-contract: 1`; `[]` for the feeds; `404` for `/service/notify/channels`; `204` for the report; the first claim returned one command for the unknown channel `ghost`, later claims `{"commands":[]}`; every `POST /service/notify/resends/<id>/result` answered `500`), then ran `bun --no-env-file src/index.ts` of the copy with a file channel, `PULSE_NOTIFY_API_TOKEN=<test token>`, `PULSE_NOTIFY_COMMAND_POLL_MS=1000`, stopped it with `SIGTERM` after 5 s and counted requests and log lines. Exit 0 (service exit 0).

```text
service exit 0
fake api requests: {"GET /incidents":1,"GET /checks":1,"GET /manual-incidents":1,"GET /service/notify/channels":1,"POST /service/notify/resends/claim":5,"PUT /service/notify/report":1,"POST /service/notify/resends/:id/result":5}
log lines with 'resend': 1
{"time":"2026-12-28T16:50:37.245Z","level":"info","msg":"resend command admitted","command":"AAAAAAAAAAAAAAAAAAAAAAAA","channel":"ghost","state":"channel-unavailable"}
warn/error lines: 1
{"time":"2026-12-28T16:50:37.243Z","level":"warn","msg":"the api has no database channels, using the file channels only"}
```

Five result posts got `500`; no `resend result post failed` line was written.

### quality-notify-2026-12-28-2 (P2): the docs say the channel file needs a restart, but the service re-reads and applies it, also without a token

- Location: `src/index.ts:836-840` ("Without a token it only re-reads the file"), `src/index.ts:329-336` and `:372` (the channel loop is created and started in every mode), `src/channel-sync.ts:182-210` (`#readFile` applies a file whose SHA-256 changed and logs `channel file applied`).
- Claims: `docs/configuration.md:3` "pulse-notify reads environment variables and one JSON config file. Both are read once at start. Restart to apply a change."; `docs/operation.md:123` "The environment and the config file are read at start. To change a channel, a URL or a setting, restart."; `README.md:7` ties the reload to the token ("With `PULSE_NOTIFY_API_TOKEN`, notify also ... reloads the channel file without a restart"). Only `docs/channels.md:209` states what the code does ("re-reads the channel file ... also without a token").
- What happens: an operator who edits the file while the service runs (for example to prepare a change for the next restart) gets the change applied within `PULSE_NOTIFY_CHANNELS_POLL_MS` (default 15 s). The tests `test/index.test.ts:586` and `test/remote-channels.test.ts:681` assert this behavior.
- Command (end to end, local only): a shell script started `bun --no-env-file src/index.ts` of the copy without a token, with one file channel `one`, `PULSE_API_URL=http://127.0.0.1:9` (closed port), `PULSE_NOTIFY_CHANNELS_POLL_MS=1000`; after 3 s it rewrote the file with a second channel `two`, waited 3 s, sent `SIGTERM` and grepped the log. Exit 0 (service exit 0).

```text
service exit 0
{"time":"2026-12-28T16:47:17.965Z","level":"info","msg":"pulse-notify started","channels":["one"],"apiUrl":"http://127.0.0.1:9/"}
{"time":"2026-12-28T16:47:17.969Z","level":"info","msg":"channel file applied","channels":1}
{"time":"2026-12-28T16:47:20.972Z","level":"info","msg":"channel file applied","channels":2}
{"time":"2026-12-28T16:47:23.889Z","level":"info","msg":"shutting down","signal":"SIGTERM"}
```

### quality-notify-2026-12-28-3 (P3): `pollResendCommands` is documented as "Never rejects" but rejects on a failing ledger read, and its loop has no `catch`

- Location: `src/resend-commands.ts:26-29` (JSDoc "Never rejects"), `src/resend-commands.ts:67-68` (`ledger.resendCommands()` outside any `try`), `src/resend-commands.ts:62` (`deps.enqueue` outside any `try`), `src/resend-commands.ts:120` (`running = pollResendCommands(deps).finally(...)`, no `catch`).
- What happens: a throwing ledger read (a SQLite I/O error, or the ledger closed by the lost-lock path `src/index.ts:350-361` while a poll is in flight) rejects the poll. The loop keeps running, but the rejection is unhandled: Bun prints a raw stack trace on stderr outside the JSON log, and no `warn`/`error` line is written. The notifier's own loop guards the same case (`src/notifier.ts:451-453`).
- Command: a Bun script imported `pollResendCommands` and `startResendLoop` from the copy and passed a fake ledger whose `resendCommands()` throws `new Error("disk I/O error")`, with `claim` returning `[]` and a recording logger. `timeout 60 bun resend-reject.ts <copy> poll` and `... loop` (the real loop with a real `setTimeout`, 100 ms): exit 0 both.

```text
pollResendCommands rejected: disk I/O error
log lines: []
--- loop mode, stderr:
error: disk I/O error
      at resendCommands (/tmp/notify-audit-scripts/resend-reject.ts:16:15)
      at postResults (/tmp/tmp.jT3OVfSpzS/notify/src/resend-commands.ts:68:6)
      at pollResendCommands (/tmp/tmp.jT3OVfSpzS/notify/src/resend-commands.ts:39:9)
after one poll; log lines: []
process still alive after 100 ms
```

### quality-notify-2026-12-28-4 (P3): Duplication: the self-rescheduling loop with start and stop is written five times in notify and again in api, status and probe

- Locations in notify: `Notifier.#scheduleNext` (`src/notifier.ts:446-456`, with `.catch`), `startResendLoop` (`src/resend-commands.ts:109-138`, without `catch`), `startChannelLoop` `nextPoll`/`start`/`stop` (`src/index.ts:906-937`, without `catch`), `startHeartbeat` (`src/index.ts:947-969`), `startCleanup` (`src/subscriber-store.ts:544-569`, with a `setTimeout`/`clearTimeout` pair instead of `Schedule`).
- Other repositories: api `startConfigPolling` (`src/config-reload.ts:284`), `startHeartbeatEvaluator` (`src/heartbeat.ts:89`), `startLatencyRollup` (`src/latency-rollup.ts:60`), `startRetention` (`src/retention.ts:94`), `startUptimeRollup` (`src/uptime-rollup.ts:90`); status `startApiPoll` (`src/api-poll.ts:15`), `startSettingsPoll` (`src/settings-poll.ts:79`); probe `startReloader` (`src/reloader.ts:26`). pulse-kit exports `safeSetTimeout` and `MAX_TIMER_DELAY_MS` (`src/timer.ts`) but no periodic runner (`src/index.ts` of the pin and of `main`).
- Why it matters: each copy decides on its own whether a failed tick is caught; finding 3 is the copy that does not. notify `AGENTS.md:29` asks to propose such infrastructure to pulse-kit instead of a local helper; the api audit of 2026-11-06 (finding 14) reported the same pattern there.
- Command: `grep -rn "export function start[A-Z]\w*\|export class \w*Runner" api/src/*.ts status/src/*.ts probe/src/*.ts | grep -v test` over the clones (exit 0, the eight functions above) and `grep -n "#scheduleNext(ms\|const nextPoll\|^function startHeartbeat" src/notifier.ts src/index.ts; grep -n "^export function startCleanup" src/subscriber-store.ts` in notify (exit 0):

```text
src/index.ts:906:  const nextPoll = (ms: number): void => {
src/index.ts:947:function startHeartbeat(
src/notifier.ts:446:  #scheduleNext(ms: number): void {
src/subscriber-store.ts:544:export function startCleanup(deps: CleanupTimerDeps): CleanupTimer {
src/resend-commands.ts:109:export function startResendLoop(
```

### quality-notify-2026-12-28-5 (P3): troubleshooting lists four startup error texts that the service never prints

- Location: `docs/troubleshooting.md:28` (`<NAME> must be a non-negative integer`), `:29` (`PULSE_NOTIFY_POLL_MS: must be an integer of at least 1`), `:30` (`PULSE_NOTIFY_TIMEOUT_MS: must be an integer of at least 1`), `:37` (`PULSE_NOTIFY_LOCK_LEASE_SECONDS: must be an integer of at least 30`). The code: `src/config.ts:485-486` (`readMs` with `min: 1`), `src/config.ts:437-443` (`readInt` with `min` and `max`), kit `src/settings.ts:49-50` (`must be an integer >= <min>` or `from <min> to <max>`). `docs/configuration.md` states the real texts, so the two pages disagree.
- Why it matters: an operator who searches the troubleshooting table for the printed line finds no row.
- Command: a shell script ran `bun --no-env-file src/index.ts` of the copy once per bad value, with a valid config and state path, and printed the first stderr line; then once more with exit codes. `grep -rn "non-negative" src node_modules/@lorenzh/pulse-kit/src`: exit 1, no match.

```text
PULSE_NOTIFY_POLL_MS=0 exit=2 pulse-notify: PULSE_NOTIFY_POLL_MS: must be an integer from 1 to 2147483647
PULSE_NOTIFY_LOCK_LEASE_SECONDS=29 exit=2 pulse-notify: PULSE_NOTIFY_LOCK_LEASE_SECONDS: must be an integer from 30 to 12884901
TIMEOUT_MS=0	pulse-notify: PULSE_NOTIFY_TIMEOUT_MS: must be an integer from 1 to 2147483647
RETRY_ATTEMPTS=-1	pulse-notify: PULSE_NOTIFY_RETRY_ATTEMPTS: must be an integer >= 0
RETRY_DELAY_MS=x	pulse-notify: PULSE_NOTIFY_RETRY_DELAY_MS: must be an integer from 0 to 2147483647
```

## Notes

### Further findings (not issue candidates)

- quality-notify-2026-12-28-6 (P3) Duplication: two `realSleep` copies, `src/notifier.ts:117-129` and `src/index.ts:473-485` (`diff` exit 1: only `signal?.` against `signal.` and the order of `timer`/`done` differ), both never run by a test (coverage: `src/notifier.ts` 117-128, `src/index.ts` 473-484); two `Sleep` types, `src/types.ts:168` (optional signal) and `src/subscriber-fanout.ts:47` (required signal); three `Schedule` adapters, `defaultSchedule` (`src/timeout.ts:3-6`), `unrefSchedule` (`src/index.ts:117-121`) and the inline one at `src/index.ts:594-598`. status has its own `Schedule` type (`src/subscribe-client.ts:12`) and `defaultSchedule` (`src/server.ts:128-131`). Command: `diff <(sed -n 117,129p src/notifier.ts) <(sed -n 473,485p src/index.ts)`, exit 1.
- quality-notify-2026-12-28-7 (P3) Duplication: `isRecord` is copied in `src/service-report.ts:61-63` and `src/index.ts:698-700`, with the same body as the kit's `isRecord` (`node_modules/@lorenzh/pulse-kit/src/is-record.ts:2-4`), which `src/ledger.ts:20` already imports. Command: `grep -rn "isRecord" src | grep "import\|function isRecord"`, exit 0: `src/service-report.ts:61`, `src/ledger.ts:20`, `src/index.ts:698`.
- quality-notify-2026-12-28-8 (P3) Duplication: the walk over the cause chain that copies a string `code` onto a new error is the same six lines in `src/channels/http-post.ts:18-23` and `src/api.ts:92-97`; `errorFields` (`src/errors.ts:60-71`) walks the chain a third way (with a `seen` set instead of a depth of 5). Command: `diff <(sed -n 18,23p src/channels/http-post.ts) <(sed -n 92,97p src/api.ts)`, exit 0, no output.
- quality-notify-2026-12-28-9 (P3) Duplication: `answer` of the subscription listener (`src/subscription-server.ts:52-67`) is the kit's `sendJson` (`node_modules/@lorenzh/pulse-kit/src/http.ts:15-28`) plus `cache-control` and the wire header; `sendJson` already takes extra headers. Command: `diff <(sed -n 52,67p src/subscription-server.ts) <(sed -n 15,28p node_modules/@lorenzh/pulse-kit/src/http.ts)`, exit 1: only the name, `String(...)` around the length and the two headers differ.
- quality-notify-2026-12-28-10 (P3) Duplication and error shape: the channel file is parsed in `loadConfigFile` (`src/config.ts:349-367`) at start and in `parseFile` (`src/index.ts:736-748`) at every reload. The same bad JSON gives `config file <path> is not valid JSON: <reason>` without `cause` at start (`src/config.ts:364`) and `config file <path> is not valid JSON` with `{ cause }` at reload (`src/index.ts:741`). `src/config.ts:358` also drops the cause of an unreadable file, and `src/config.ts:358`, `364` and `src/index.ts:182` read `(err as Error).message` without a check. Command: `grep -n "is not valid JSON" src/*.ts`, exit 0, the two lines.
- quality-notify-2026-12-28-11 (P3) Duplication: the confirmation queue limit L6 is defined twice: `QUEUE_LIMIT = 100` (`src/subscription-requests.ts:20`, checked at `:71`) and `CONFIRMATION_QUEUE_MAX = 100` (`src/subscriber-fanout.ts:21`, checked at `:115`). If only one changes, a subscribe is decided as `queued` and then refused by `enqueue`. Command: `grep -rn "QUEUE_LIMIT\|CONFIRMATION_QUEUE_MAX" src test`, exit 0, four lines.
- quality-notify-2026-12-28-12 (P3) Dead code: `fetchChecks` (`src/api.ts:251-253`) has no production caller; the notifier uses `fetchChecksWithState` (`src/notifier.ts:494`). It is imported by five test files only (`test/security.remote-review.test.ts:13`, `test/api-limits.test.ts:3`, `test/remote-channels.test.ts:19`, `test/api.test.ts`, `test/security-review.test.ts`). AGENTS.md: "Do not export a function only for a test". Command: `grep -rnw fetchChecks src test`, exit 0, one `src` line (the declaration).
- quality-notify-2026-12-28-13 (P3) Test quality: two ledger failure branches have no test: a failing `markResendPosted` after an acknowledged post (`src/resend-commands.ts:91-98`, logs `ledger write failed, the next poll posts again`) and a failing `ledger.flush()` at shutdown (`src/index.ts:218-222`, logs `ledger flush failed, pending keys are resent`). Command: `timeout 600 bun run test`, exit 0; coverage lines `src/resend-commands.ts | 100.00 | 89.77 | 76-80,93-96` and `src/index.ts | 80.77 | 96.56 | 218-220,...`.
- quality-notify-2026-12-28-14 (P3) `retryDelay` (`src/delivery.ts:41-42`) returns `NaN` for an initial delay of 0 from attempt 1025 on (`0 * 2 ** 1024` is `0 * Infinity`). It needs `PULSE_NOTIFY_RETRY_DELAY_MS=0` (allowed, min 0) and `PULSE_NOTIFY_RETRY_ATTEMPTS=0`; `setTimeout(NaN)` then waits about 1 ms, so the effect is nil today. Command: `bun -e` importing `retryDelay` from the copy: `1:0 12:0 1025:NaN 1026:NaN 1:1000 1026:60000`, exit 0.
- quality-notify-2026-12-28-15 (P3) Docs against code: `docs/channels/slack.md:24`, `docs/channels/email.md:34` and `docs/channels/webhook.md:15` allow `http:` or `tls: none` only for `127.0.0.1` and `localhost`; `isLoopbackHost` (`src/channels/loopback.ts:2-4`) also accepts `::1`. `docs/configuration.md` names `::1` for the subscription SMTP. Command: a Bun script called `parseConfig` of the copy with a Slack `urlEnv` channel, exit 0: `http://127.0.0.1:8080/x accepted`, `http://localhost:8080/x accepted`, `http://[::1]:8080/x accepted`, `http://example.invalid/x channel "s": urlEnv must hold an https url`.

### Style and minor notes

- Biome `useTemplate` infos at `test/channel-fields.test.ts:147` and `:176`; the deprecated `recommended` field in pulse-config `biome.json:41`.
- `test/smtp-stub.ts:19` disables `sonarjs/no-os-command-from-path` without a reason.
- `main` (`src/index.ts:196`) and `Notifier.#poll` (`src/notifier.ts:478`) sit at the complexity budget of 15.
- 95 exports are used only in their own file and could be module-private.
- 24 of 60 log messages are in no doc page.
- AGENTS.md contradicts itself on the test layout (`AGENTS.md:74` against `:113`) and names `main.ts` for I/O while the entry is `src/index.ts`.
- notify keeps env settings and channel config parsing in one `src/config.ts`; other services use `src/settings.ts`.
- Message-ID tests rebuild the implementation's formula (`test/subscriptions-fanout.test.ts:274`, `:586`).
- `src/detector.ts:137-146` is an untested defensive branch.
- The kit pin is behind `main` by four modules (`address-guard`, `failure-limiter`, `guarded-fetch`, `ip-classifier`).
