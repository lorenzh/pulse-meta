# Performance audit: pulse-website (2026-12-08)

## Scope

- Issue: lorenzh/pulse-meta#990, periodic performance audit of `main` of pulse-website. Audit date: 2026-12-08 (UTC), run from 18:40 to about 19:05 UTC.
- Earlier runs: the issue has no comments with decisions or feedback (only the Factory claim). The previous report at this path (2026-11-10, issue #951) examined the same website commit. It was read for context only. Every finding below was measured again in this run; no number is copied from it.
- Examined commits:

| Repository | Commit | What was read |
| --- | --- | --- |
| pulse-website | `a3077ad6b5ae9c680c8032501c0320b7765da6e8` | `main` (newest commit 2026-11-09T00:53Z, unchanged since the last audit). Copied to a temporary directory, installed with `bun install --frozen-lockfile`, built, tested, profiled, served on 127.0.0.1 and measured there. |
| pulse-api | `8959e0469a7b7a16e2329e968a7c42e176d287c6` | `bench/budgets.json` (read only) |
| pulse-meta | `65b03892e525f495b338965dee780f35a440e0f7` | audit base |

- Nightly bench that was read: run [48068458805](https://github.com/lorenzh/pulse-api/actions/runs/48068458805), the newest completed `bench.yml` run on `main` (`schedule`, 2026-12-08T13:17Z, api head `8959e04`, conclusion `failure`). Command: `gh run list --repo lorenzh/pulse-api --workflow bench.yml --branch main --status completed --limit 1` and `gh run download 48068458805 --repo lorenzh/pulse-api --name bench-out --dir <tmp>`, both exit code 0. Its artifact has tables for api, probe, status, notify, contract, kit and config. It has no website table or sample (`grep -c -i website` on `table.md`, `table.json`, `samples.json`: 0, 0, 0). Its three `FAIL budget` rows are `test_cpu_s` of probe, status and notify, not the website.
- `bench/budgets.json` of pulse-api has the keys api, config, contract, kit, notify, probe and status, and no `website` entry (`grep -c -i website`: 0). So no checklist item has a bench metric for the website, there is no deviation from a bench budget to suspect, and no A/B with `bench/run.ts` was run. The website's own size budget is `budget.json`: HTML 60,000 B, CSS 20,000 B, JS 30,000 B gzip per page, at most 2 font files per family. There is no budget for build CPU, test CPU, font bytes, Lighthouse metrics or browser CPU.
- What "the website" is at run time: a static site. `bun run build` renders every page into `dist/`; only the Preact islands in `src/islands` run, in the browser. The site has no server process of its own and no database. `src/build/static-server.ts` serves `dist/` on 127.0.0.1 only for the checks; `site.config.ts:2` says "no deployment exists yet".
- Machine: GitHub-hosted runner, 4 vCPU, 15 GiB RAM, Linux, Bun 1.4.0, Node 24.19.0, Google Chrome 158.0.8127.88 (headless), Lighthouse 13.7.0 (installed with npm into a temporary directory, not into the website copy), Playwright core 1.64.1 from the website's own devDependencies, driving the system Chrome. The first build fetched the pinned docs from raw.githubusercontent.com once (the repository's own `bun run build`); later builds read the cache. No pulse system, shared system or production system was contacted.
- CPU of a command: user + system CPU of the child from `Bun.spawn(...).resourceUsage()` (the method of pulse-api `bench/measure.ts`), cross-checked once with `/usr/bin/time -v` (1.06 s against a median of 1.04 s). It may miss the esbuild service process, which is not a waited child. Browser CPU comes from CDP `SystemInfo.getProcessInfo`, browser memory from `Rss` and `Pss` in `/proc/<pid>/smaps_rollup` of every Chrome process, page metrics from CDP `Performance.getMetrics`.
- Helpers (not committed; kept in a temporary directory outside the repository and removed at the end):
  - `cpu.ts <cwd> <reps> <label> -- <cmd>`: runs a command N times; prints exit codes, child CPU and wall time per run and the medians.
  - `prof.ts <top> <files>`: sums the self time per function and per file over `.cpuprofile` files.
  - `tests.ts <copy> <reps>`: runs `bun test ./<file>` N times per test file and prints CPU, exit codes and pass/fail counts.
  - `growth.ts <copy> <scales>`: the docs part of the build at N times the pinned Markdown (item 3).
  - `lexcount.ts`: counts calls of marked's `Lexer.lex` during `buildDocPages`.
  - `serve.ts <copy> <plain|gzip>`: serves `dist/` with the repository's own `startStaticServer` (`plain`), or with its `fileForUrl` mapping plus gzip for text (`gzip`).
  - `lh.sh`, `lhsum.ts`: Lighthouse runs of `/` and `/hosted/` and their summary.
  - `memrun.ts <copy> <origin> <path> <s> <step> <motion> <scroll>`: opens one page in Chrome and samples memory and CPU (item 4).
- Result: 5 findings, all `P3`; 4 are issue candidates. No `P1`, no `P2`. No item is blocked. Every size budget passes.

## Checklist

### 1. Queries: `EXPLAIN QUERY PLAN` for every query on the request path and at startup: `not applicable`

The website runs no SQL and has no request path of its own. `grep -rn "sqlite\|SELECT \|bun:sqlite\|createServer\|Bun.serve\|listen(" src scripts --include=*.ts --include=*.tsx | grep -v test` (exit code 0) finds only `src/build/static-server.ts:2,48,61`, the local file server of the checks. `grep -n -i "sqlite\|pg\|postgres\|mysql\|drizzle" package.json` finds nothing (exit code 1).

### 2. Startup: CPU profile (`bun --cpu-prof`), top functions by self time: `checked`

The website has no service start. Its only process start is the build, `bun run build` (`scripts/build.ts`), so this item profiles the build. The browser side of the start is in item 6 (Lighthouse `bootup-time`).

CPU of the build with a warm docs cache (`bun cpu.ts <copy> <n> <label> -- <cmd>`, exit code 0 in every run):

| Command | Runs | CPU median | Runs (ms) | Wall median |
| --- | --- | --- | --- | --- |
| `bun run build` | 5 | 1,037 ms | 1037, 1037, 1010, 964, 1105 | 578 ms |
| `bun scripts/build.ts`, interleaved with the next row | 5 | 1,036 ms | 1036, 1066, 951, 1053, 996 | 586 ms |
| `NODE_ENV=production bun scripts/build.ts`, interleaved | 5 | 876 ms | 945, 894, 876, 786, 860 | 511 ms |
| `/usr/bin/time -v timeout 300 bun run build` (first build, fetches the docs) | 1 | 1.06 s (0.95 user + 0.11 sys) | | 0.86 s, max RSS 124.9 MiB (127,916 KiB) |

Output of every build: `built 45 files, 39 docs pages, into dist/`. With `NODE_ENV=production`, `dist/` is byte-identical (`diff -r dist-dev dist-prod`, exit code 0).

Profile: `bun --cpu-prof --cpu-prof-interval=100 --cpu-prof-dir=<tmp> --cpu-prof-name=build-<i>.cpuprofile scripts/build.ts`, 5 runs, exit code 0 each. `bun prof.ts 20 build-*.cpuprofile`: 14,231 samples, 3,625.1 ms sampled.

| Self time (5 runs) | Share | Function |
| --- | --- | --- |
| 672.3 ms | 18.5 % | marked's paragraph/setext-heading regex (`/^(?! {0,3}(?:[*+-]\|\d{1,9}[.)]) …/`, native) |
| 165.0 ms | 4.6 % | `anonymous` (native) |
| 104.5 ms | 2.9 % | `#e` `marked/lib/marked.esm.js:62` |
| 100.5 ms | 2.8 % | marked's inline-text regex (native) |
| 92.8 ms | 2.6 % | `DateTimeFormat` (native; `formatUpdated`, `src/docs/page.ts:77-80`, builds one per docs page) |
| 76.0 ms | 2.1 % | `Error` (native) |
| 71.9 ms | 2.0 % | `react-dom-server-legacy.browser.development.js:37` |
| 65.1 ms | 1.8 % | `ReactElement` `react-jsx-runtime.development.js:155` |
| 58.2 ms | 1.6 % | `next` (native) |
| 55.7 ms | 1.5 % | `validateProperty` `react-dom-server-legacy.browser.development.js:418` (development-only check) |
| 54.7 ms | 1.5 % | `list` `marked.esm.js:37` |
| 50.4 ms | 1.4 % | `codespan` `marked.esm.js:48` |

By file: native 48.2 %, `marked/lib/marked.esm.js` 17.2 %, `react-dom-server-legacy.browser.development.js` 14.4 %, `esbuild/lib/main.js` 3.5 %, `react-jsx-runtime.development.js` 3.1 %, the compiled `.build/site-*/site.mjs` 1.2-1.5 % per run.

Result: the build costs about 1.0 s CPU. The server render runs the development builds of React (17.5 % of the self time; finding 2). Markdown lexing is the largest single cost, and every docs source is lexed four times (finding 4).

### 3. Costs that grow with data: `checked`

The website has no bench of its own and the pulse-api bench has no website metric. The data of the website is the docs Markdown: 39 files, 415 KiB at the pinned SHAs. The docs navigation is a fixed list (`src/docs/nav.ts`), so the page count cannot grow without a code change. This item therefore grows the size of each file: the 10x set joins every file with itself 10 times. `cd <copy> && timeout 600 bun growth.ts . 1 10`, exit code 0. Each value is the median of 5 timed repetitions after one warm-up.

| Part (`src/docs`, `src/site.tsx`) | 1x (415 KiB) | 10x (4,149 KiB) | Factor |
| --- | --- | --- | --- |
| one `marked.lexer` per file (lower bound) | 46.5 ms (62, 47, 46, 46, 45) | 430.5 ms (423, 432, 430, 431, 434) | 9.3x |
| one `renderMarkdown` per file | 95.9 ms (100, 96, 98, 96, 93) | 904.5 ms (900, 905, 894, 932, 944) | 9.4x |
| `buildDocPages`, as the build calls it | 192.3 ms (192, 195, 196, 187, 187) | 1,889.1 ms (1861, 1875, 2012, 1910, 1889) | 9.8x |
| `renderSite`, all 43 HTML pages | 71.0 ms (87, 89, 70, 71, 66) | 169.1 ms (169, 167, 169, 166, 173) | 2.4x |
| total HTML written | 932 KiB | 5,692 KiB | 6.1x |
| largest page, gzip (`docs/contract/`) | 15,108 B | 116,524 B | 7.7x |
| pages over the 60,000 B HTML budget | 0 | 4 | |

The Markdown cost grows about in step with the Markdown size (9.3-9.8x for 10x data); two sizes do not establish the asymptotic complexity. `buildDocPages` costs 2.0x (1x) and 2.1x (10x) one `renderMarkdown`, and 4.1x and 4.4x one lexer pass. `bun lexcount.ts` (exit code 0) counts the passes: `buildDocPages: 39 sources, 39 pages, 156 Lexer.lex calls (4 per source)`; one `renderMarkdown` makes 2 (finding 4). The HTML budget has about 4x headroom over the largest page today.

Per docs page, the docs sidebar (`<nav aria-label="Documentation">`) holds all 39 links: 2,934 B raw on `docs/kit/`. All `<nav>` blocks together are 852 B gzip of that 6,228 B gzip page (`bun -e` that removes the `<nav>` blocks and gzips again, exit code 0). This part grows with the page count, not with the file size. Note 3.

The browser-side network animation does not grow with the viewport beyond a cap: `buildNetwork` caps the nodes (`src/lib/network.ts:96-97`).

### 4. Memory over time: `checked`

The website has no server process, so "steady load" is the browser page that stays open: Home in headless Chrome 158 at 1280 x 800, visible (`document.hidden` false in every sample), animations on (`reducedMotion: "no-preference"`). Its islands run all the time: the network canvas at about 30 frames per second (`src/lib/throttle.ts:2`) and the live preview. N = 5 minutes, 11 samples every 30 s. Requests to other origins were blocked. Command: `timeout 480 bun memrun.ts <copy> <origin> / 300 30 no-preference 0`, exit code 0. The pages were served by the repository's own static server.

| t | All Chrome RSS | Renderer RSS (3 renderers) | GPU RSS | All Chrome PSS | JS heap used | DOM nodes | Listeners | Chrome CPU (cumulative) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 s | 834.6 MiB | 359.2 MiB | 89.4 MiB | 328.0 MiB | 1.46 MiB | 934 | 12 | 0.81 s |
| 30 s | 854.1 MiB | 382.1 MiB | 97.5 MiB | 328.9 MiB | 1.25 MiB | 908 | 12 | 4.46 s |
| 60 s | 852.7 MiB | 381.4 MiB | 97.3 MiB | 327.0 MiB | 1.88 MiB | 908 | 12 | 8.00 s |
| 120 s | 858.0 MiB | 386.5 MiB | 97.6 MiB | 331.1 MiB | 1.36 MiB | 908 | 12 | 14.96 s |
| 180 s | 861.2 MiB | 389.8 MiB | 97.6 MiB | 325.0 MiB | 1.83 MiB | 908 | 12 | 21.80 s |
| 240 s | 862.5 MiB | 390.1 MiB | 97.6 MiB | 335.0 MiB | 1.65 MiB | 908 | 12 | 28.62 s |
| 300 s | 859.3 MiB | 386.8 MiB | 97.6 MiB | 331.5 MiB | 1.32 MiB | 908 | 12 | 35.66 s |

RSS of all Chrome processes rose from 834.6 to 859.3 MiB (+24.7 MiB, +3.0 %) over the 5 minutes. Almost all of it comes in the first 30 s, while the page warms up (GPU process +8.1 MiB, renderers +22.9 MiB). From 30 s to 300 s it moved from 854.1 to 859.3 MiB (+5.2 MiB, +0.6 %), within a range of 852.6-862.7 MiB. PSS stayed between 325.0 and 335.2 MiB. The JS heap moves between 1.25 and 1.88 MiB in a GC sawtooth; DOM nodes and listeners stay constant after the first sample. Summed RSS counts shared pages more than once and is not comparable with PSS. A five-minute window cannot rule out a slower leak. No memory budget exists for the website.

CPU does not stop, though. Over the 300 s Chrome used 34.85 s CPU, 11.6 % of one core (renderer 6.3 %, GPU process 5.3 %); the page's main-thread task time was 4.2 %. Baselines measured the same way, 60 s each, 2 samples, exit code 0 each (`timeout 120 bun memrun.ts <copy> <origin> <path> 60 60 <motion> <scroll>`):

| Page and setting | Duration | Chrome CPU, share of one core | All Chrome RSS start → end |
| --- | --- | --- | --- |
| Home, animations on (the run above) | 300 s | 11.6 % | 834.6 → 859.3 MiB |
| Home, animations on, scrolled to the end (y = 5778) | 60 s | 11.6 % | 862.1 → 863.5 MiB |
| Hosted, animations on, top | 60 s | 11.4 % | 840.7 → 851.2 MiB |
| Hosted, animations on, scrolled to the end (y = 3546) | 60 s | 11.3 % | 844.6 → 856.0 MiB |
| Home, reduced motion | 60 s | 0.3 % | 835.4 → 846.1 MiB |
| `/docs/api/rest-api/` (no animation) | 60 s | 0.5 % | 822.5 → 829.3 MiB |

The canvas animation costs about 11 % of a core for as long as Home or Hosted is open and visible, wherever the reader has scrolled to (finding 1). Headless Chrome on the runner renders with a software GPU, so the GPU share depends on the machine.

### 5. Tests: CPU time per test file; slowest files: `checked`

Whole suite: `bun cpu.ts <copy> 5 "bun run test" -- bun run test`, exit code 0 in all 5 runs: CPU 606, 616, 597, 592, 592 ms, median 597 ms; wall median 421 ms. `bun test` reports `195 pass, 0 fail, Ran 195 tests across 30 files`. There is no website test CPU budget; for comparison only, pulse-api's `test_cpu_s` budget is 9.2 s (api's nightly value 7.57 s).

Per file: `timeout 600 bun tests.ts <copy> 3` runs `bun test ./<file>` 3 times for each of the 30 files (exit code 0 for the wrapper). Values in ms of child CPU; each single-file run includes the Bun start (about 28 ms, the floor of the table).

| File | CPU median | Runs | Exit codes | Pass / fail |
| --- | --- | --- | --- | --- |
| `src/site.test.ts` | 291 | 285, 291, 295 | 1, 1, 1 | 2 / 0 |
| `src/build/hover-scan.test.ts` | 220 | 225, 220, 216 | 0, 0, 0 | 7 / 0 |
| `src/content/home.test.ts` | 194 | 194, 194, 171 | 0, 0, 0 | 11 / 0 |
| `src/content/hosted.test.ts` | 191 | 192, 191, 183 | 0, 0, 0 | 9 / 0 |
| `src/docs/page.test.ts` | 84 | 84, 83, 85 | 1, 1, 1 | 15 / 0 |
| `src/build/static-server.test.ts` | 64 | 63, 65, 64 | 0, 0, 0 | 3 / 0 |
| `src/docs/markdown.test.ts` | 58 | 60, 58, 58 | 1, 1, 1 | 12 / 0 |
| `src/build/csp.test.ts` | 53 | 53, 53, 50 | 1, 1, 1 | 13 / 0 |
| `src/build/links-check.test.ts` | 45 | 46, 45, 45 | 0, 0, 0 | 10 / 0 |
| `src/lib/network.test.ts` | 40 | 40, 40, 39 | 0, 0, 0 | 10 / 0 |
| `src/docs/fetch.test.ts` | 38 | 39, 37, 38 | 0, 0, 0 | 8 / 0 |
| `src/build/budget.test.ts` | 35 | 36, 35, 35 | 1, 1, 1 | 6 / 0 |
| `src/build/theme-script.test.ts` | 34 | 34, 34, 34 | 0, 0, 0 | 4 / 0 |
| `src/build/url-safety.test.ts` | 34 | 33, 34, 34 | 1, 1, 1 | 8 / 0 |
| `src/docs/nav.test.ts` | 33 | 33, 32, 33 | 1, 1, 1 | 5 / 0 |
| `src/build/html-refs.test.ts` | 32 | 32, 34, 32 | 0, 0, 0 | 7 / 0 |
| `src/build/contrast.test.ts` | 32 | 32, 33, 31 | 0, 0, 0 | 3 / 0 |
| `src/docs/links.test.ts` | 32 | 32, 31, 34 | 1, 1, 1 | 7 / 0 |
| `src/docs/config.test.ts` | 32 | 32, 32, 31 | 0, 0, 0 | 4 / 0 |
| `src/build/tokens-css.test.ts` | 31 | 31, 31, 31 | 0, 0, 0 | 4 / 0 |
| `src/content/facts.test.ts` | 30 | 30, 31, 29 | 0, 0, 0 | 10 / 0 |
| `src/build/sitemap.test.ts` | 30 | 30, 30, 29 | 1, 1, 1 | 2 / 0 |
| `src/docs/bump.test.ts` | 30 | 30, 30, 30 | 0, 0, 0 | 7 / 0 |
| `src/docs/highlight.test.ts` | 30 | 30, 31, 30 | 0, 0, 0 | 5 / 0 |
| `src/islands/theme.test.ts` | 29 | 29, 28, 29 | 0, 0, 0 | 3 / 0 |
| `src/lib/commands.test.ts` | 29 | 29, 29, 30 | 0, 0, 0 | 11 / 0 |
| `src/build/meta.test.ts` | 28 | 28, 28, 28 | 0, 0, 0 | 4 / 0 |
| `src/lib/preview-clock.test.ts` | 28 | 28, 28, 28 | 0, 0, 0 | 1 / 0 |
| `src/lib/throttle.test.ts` | 28 | 28, 29, 28 | 0, 0, 0 | 2 / 0 |
| `src/docs/slug.test.ts` | 28 | 28, 29, 28 | 0, 0, 0 | 2 / 0 |

The slowest files are `src/site.test.ts`, `src/build/hover-scan.test.ts`, `src/content/home.test.ts` and `src/content/hosted.test.ts`; all four call `loadSite()` (`grep -rn loadSite src --include=*.test.ts`), which runs esbuild on `src/site.tsx` and renders the site. Together they are 896 of the 1,863 ms sum of the single-file medians. All tests pass. Nine files exit with code 1 when run alone because the coverage gate of `bunfig.toml` (80 % lines) applies to each single-file run, for example `bun test ./src/build/sitemap.test.ts`: `All files | 66.67 | 61.36`, `2 pass, 0 fail`, exit code 1 (note 5). Each suite run also leaves four compiled site directories in `.build/` (finding 5).

### 6. pulse-website only: JS and CSS size against the budget, and Lighthouse of Home and Hosted: `checked`

**Size against `budget.json`.** `timeout 120 bun run build && timeout 300 bun run check:budget`, exit code 0, `budget ok`:

| Page | HTML gzip | CSS gzip | JS gzip | Font files | Font bytes (raw) |
| --- | --- | --- | --- | --- | --- |
| `index.html` (Home) | 7,277 B | 6,334 B | 12,647 B | Space Grotesk 1, JetBrains Mono 2 | 105,656 B |
| `hosted/index.html` | 4,379 B | 6,334 B | 12,736 B | Space Grotesk 1, JetBrains Mono 2 | 105,656 B |
| worst page | 15,108 B (`docs/contract/`) | 6,334 B | 12,736 B (`hosted/`) | | |
| budget | 60,000 B | 20,000 B | 30,000 B | at most 2 per family | none |
| use of the budget | 25 % | 32 % | 42 % | 2 of 2 for JetBrains Mono | |

Every one of the 43 pages is within budget. Docs pages load 9,768-10,281 B gzip of JS, the 404 page 9,450 B. JetBrains Mono is at its limit of 2 font files.

**Lighthouse.** Lighthouse 13.7.0, `--only-categories=performance`, headless Chrome 158, default simulated throttling. Pages were served from `dist/` on 127.0.0.1. Command (`lh.sh`): `CHROME_PATH=/usr/bin/google-chrome timeout 180 lighthouse <origin><page> --quiet --only-categories=performance --output=json --chrome-flags="--headless=new --no-sandbox --disable-dev-shm-usage" [--preset=desktop] [--blocked-url-patterns='*.woff2']`. All 38 runs exit code 0. The repository's static server sends no compression, which a static host would add (`curl` of `/`: 31,652 B plain against 7,277 B with gzip), so the mobile runs were made on both servers. Values are medians; the runs are in brackets.

| Page, setting, server | Runs | Score | FCP | LCP | TBT | CLS | Transfer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Home, mobile, gzip | 5 | 100 (83, 100, 100, 100, 100) | 808 ms | 1,100 ms (1807, 1808, 1098, 1100, 753) | 15 ms (672, 23, 0, 0, 15) | 0.008 (0.000, 0.009, 0.008, 0.008, 0.008) | 134,945 B |
| Home, mobile, plain | 3 | 99 (99, 99, 98) | 904 ms | 2,256 ms (2255, 2256, 2258) | 0 ms (0, 0, 26) | 0.000 (0.000, 0.000, 0.008) | 195,937 B |
| Home, desktop, plain | 3 | 100 | 244 ms | 524 ms (505, 524, 525) | 0 ms | 0.053 (0.053, 0.053, 0.000) | 195,937 B |
| Hosted, mobile, gzip | 3 | 100 | 754 ms | 754 ms (1110, 753, 754) | 1 ms (3, 1, 1) | 0.033 (0.033, 0.033, 0.033) | 132,136 B |
| Hosted, mobile, plain | 3 | 100 | 903 ms | 903 ms (1394, 903, 903) | 1 ms (0, 1, 1) | 0.033 (0.033, 0.033, 0.033) | 183,732 B |
| Hosted, desktop, plain | 3 | 100 | 373 ms | 373 ms (375, 373, 245) | 0 ms | 0.014 (0.014, 0.014, 0.014) | 183,732 B |
| Home, mobile, gzip, fonts blocked | 3 | 100 | 1,060 ms | 1,213 ms (1213, 1056, 1414) | 0 ms | 0.000 (0, 0, 0) | 28,779 B |
| Hosted, mobile, gzip, fonts blocked | 3 | 100 | 1,055 ms | 1,055 ms (1383, 1055, 1054) | 0 ms | 0.000 (0, 0, 0) | 25,970 B |

There is no Lighthouse budget in the website. Every median passes the Core Web Vitals "good" limits (LCP 2.5 s, CLS 0.1). TBT is a lab metric, not a Core Web Vital; its medians are 0-15 ms. The one TBT outlier (672 ms, score 83) is the first Home mobile run, which also had the lowest Lighthouse benchmark index (1874 against 2361-2470 in all other runs).

What the runs show:
- Every layout shift on Home and Hosted comes from the web fonts. Lighthouse's `layout-shifts` audit names `Web font loaded` as the cause of each shift: `span.t-accent` in the Hosted heading (0.033 mobile, 0.014 desktop), `div.hero-side` on Home desktop (0.053) and `h1.t-display` on Home mobile (0.008). With the fonts blocked, CLS is 0 in 6 of 6 runs (finding 3).
- Home's simulated mobile LCP is bimodal on the gzip server: 1,807-1,808 ms in 2 of 5 runs (LCP element `p.t-lead` in one, `h1.t-display` in the other) and 753-1,100 ms in 3 (`h1.t-display`). On the plain server it is 2,255-2,258 ms in 3 of 3. With fonts blocked the median is 1,213 ms (3 runs). So this run does not reproduce the clear LCP gain from blocking the fonts that the 2026-11-10 report measured; Lighthouse's simulation, not a steady cost, decides which of the two values a run gets. Note 7.
- Fonts are 106,166 B of the 134,945 B Home transfer on gzip (78.7 %). The italic JetBrains Mono file (43,134 B transfer, 42,964 B on disk) is loaded only for the `.t-accent` words of the hero headings (`src/styles/tokens.css:256-262`). Note 1.
- JavaScript costs little: `bootup-time` on Home mobile 86-113 ms in the four runs at normal benchmark index (280 ms in the slow first run). In Home's simulated mobile main-thread time (1,140 ms, gzip run 2), 631 ms are attributed to `network-canvas-*.js` (64 ms of it scripting); this is the frame loop of finding 1.

## Issue candidates

All findings are `P3`: each is a measured cost with no budget or a passing budget, and none breaks documented behavior. The candidates are the four most worth a fix, ordered by how many readers they reach.

1. **performance-website-2026-12-08-1 (P3): the network canvas animation costs about 11 % of a CPU core for as long as Home or Hosted is visible, wherever the reader has scrolled to.**
   Location: `src/islands/network-canvas.ts:85-108` (frame loop; `drawNetwork()` at `:106` redraws all links and nodes each frame), `:146-149` (the `IntersectionObserver` off-screen stop), `src/styles/components.css:397-404` (`.net-canvas { position: fixed; inset: 0 }`), `src/lib/throttle.ts:2` (`FRAME_MS = 33`).
   Command: `timeout 480 bun memrun.ts <copy> <origin> / 300 30 no-preference 0` (Chrome 158 headless, 1280 x 800), plus 60 s runs of `/` scrolled to the end, `/hosted/` at the top and scrolled to the end, `/` with `reduce`, and `/docs/api/rest-api/`. All exit code 0.
   Excerpt: `{"summary":"/ motion=no-preference scroll=0 300s",…,"cpuAllPctOfCore":11.6,"cpuRendererPct":6.3,"cpuGpuPct":5.3,"taskPct":4.2}`; scrolled to the end: `11.6` (Home, y = 5778), `11.3` (Hosted, y = 3546); reduced motion: `0.3`; docs page: `0.5`.
   Value 11.6 % of one core (300 s, 11 samples; 11.6 %, 11.4 % and 11.3 % in three 60 s repeats). Baseline 0.3 % (the same page with reduced motion). Budget: none.
   The canvas is fixed and covers the viewport, so the `IntersectionObserver` never reports it off screen; the loop runs at about 30 fps until the tab is hidden. Each frame clears the canvas and redraws the static network before it draws the pulses. Direction: draw the static network once (a second canvas or a cached bitmap) and redraw only the pulses; or stop the loop once the hero has scrolled out of view, or after some time.

2. **performance-website-2026-12-08-2 (P3): the build renders every page with the development builds of React; production React gives byte-identical output for 15 % less CPU.**
   Location: `src/build/load-site.ts:17-26` (esbuild of `src/site.tsx` with `packages: "external"` and no `NODE_ENV`), `scripts/build.ts:40-41`. The islands are already built with `define: { "process.env.NODE_ENV": '"production"' }` (`src/build/assets.ts:76`).
   Command: `bun cpu.ts <copy> 1 dev -- bun scripts/build.ts` and `bun cpu.ts <copy> 1 prod -- env NODE_ENV=production bun scripts/build.ts`, alternated 5 times, exit code 0 in all 10; `diff -r dist-dev dist-prod`, exit code 0. Profile: `bun --cpu-prof … scripts/build.ts`, 5 runs.
   Excerpt: default `cpuMs` 1036, 1066, 951, 1053, 996; production 945, 894, 876, 786, 860. Profile: `react-dom-server-legacy.browser.development.js` 14.4 %, `react-jsx-runtime.development.js` 3.1 % of the self time, including `validateProperty` (55.7 ms).
   Value 1,036 ms CPU per build (median of 5). Baseline 876 ms with `NODE_ENV=production` (median of 5; -160 ms, -15.4 %). Budget: none for the website build.
   Direction: set `NODE_ENV=production` for the server render of the build (for example in `scripts/build.ts`, or with a `define` in `load-site.ts` for the build only), so tests can keep the development checks.

3. **performance-website-2026-12-08-3 (P3): the web-font swap shifts the hero of Home and Hosted (CLS up to 0.053); the fallback faces have no metric overrides.**
   Location: `src/styles/fonts.css:23-32` (`"Space Grotesk Fallback"` with `local("Arial")` and `"JetBrains Mono Fallback"` with `local("Courier New")`, both only `size-adjust: 100%`, no `ascent-override`, `descent-override` or `line-gap-override`), `src/styles/fonts.css:7,14,21` (`font-display: swap`). No font is preloaded (`grep -rn preload src | grep -v test` finds nothing).
   Command: `lighthouse <origin>/hosted/ --only-categories=performance` (mobile; gzip and plain server), `--preset=desktop` for `/` and `/hosted/`, and the mobile runs again with `--blocked-url-patterns='*.woff2'`; 3 runs each (5 for Home mobile gzip). Exit code 0 in all runs.
   Excerpt: `layout-shifts`: `{"sel":"main#main > section.hero > h1.t-h1 > span.t-accent","score":0.0326,"causes":["Web font loaded","Web font loaded","Web font loaded"]}`, `{"sel":"body > main#main > section.hero > div.hero-side","score":0.0533,"causes":["Web font loaded",…]}`. Hosted mobile CLS 0.033 in 6 of 6 runs (both servers), Hosted desktop 0.014 in 3 of 3, Home desktop 0.053 in 2 of 3, Home mobile 0.008 in 4 of 5. Fonts blocked: CLS 0.000 in 6 of 6.
   Value: CLS 0.033 (Hosted mobile, median of 3) and 0.053 (Home desktop, median of 3). Baseline: the same pages with the fonts blocked, CLS 0.000 (3 runs each, mobile). Budget: none in `budget.json`; the Core Web Vitals "good" limit CLS 0.1 passes.
   Blocking fonts changes both the transfer and the text geometry, so this comparison shows that the shifts come from the font swap, not how much metric-matched fallbacks would remove. These are lab results; the runner has no Arial and no Courier New (`fc-match Arial` gives Liberation Sans), so the size of the shift depends on the reader's system fonts. Direction: give the fallback faces metric overrides (`ascent-override`, `descent-override`, `line-gap-override` and a measured `size-adjust`) for the fonts they stand in for, and consider a preload for the Space Grotesk file that the hero text uses.

4. **performance-website-2026-12-08-4 (P3): the build lexes every docs source four times, including a full render used only to collect heading ids.**
   Location: `src/docs/page.ts:37-39` (first pass: a full `renderMarkdown` only to collect heading ids) and `:47` (second pass); `src/docs/markdown.ts:141-142` (`marked.parse(source)`, then `marked.lexer(source)` again to find the first paragraph).
   Command: `cd <copy> && timeout 120 bun lexcount.ts`, exit code 0; `cd <copy> && timeout 600 bun growth.ts . 1 10`, exit code 0; build profile as in item 2.
   Excerpt: `renderMarkdown, one source: 2 Lexer.lex calls`; `buildDocPages: 39 sources, 39 pages, 156 Lexer.lex calls (4 per source)`. Growth: `"scale":1 … "lexerOnceMs":{"median":46.48…} … "renderMarkdownOnceMs":{"median":95.87…} … "buildDocPagesMs":{"median":192.29…}`; `"scale":10 … 430.54 … 904.52 … 1889.10`. Profile: marked's paragraph/setext-heading regex is the top function by self time (672.3 of 3,625.1 ms over 5 builds, 18.5 %).
   Value 192.3 ms at 1x and 1,889.1 ms at 10x (median of 5 each). Baseline: one lexer pass per file, 46.5 ms and 430.5 ms (one `renderMarkdown` per file: 95.9 and 904.5 ms). Budget: none.
   The count and the timings show the duplicate work; they do not prove how much an optimized build would save, because the first pass must keep the heading ids for cross-document anchor checks. Direction: lex each source once and reuse the tokens for the heading ids, the HTML and the first paragraph.

## Notes

Findings that are not issue candidates:

- **performance-website-2026-12-08-5 (P3, note): each `bun run test` leaves 4 compiled site copies (84 KiB each) in `.build/` that no test removes, so the directory grows with every run.** Location: `src/build/load-site.ts:13-15` (`mkdtemp(path.join(root, ".build", "site-"))`, never removed); only `scripts/build.ts:47` clears `.build/`. Command: `rm -rf .build; for i in 1 2 3; do timeout 300 bun test; ls .build | wc -l; du -sk .build; done`, exit code 0 each. Excerpt: `after run 1: 4 dirs, 340 KiB`, `after run 2: 8 dirs, 676 KiB`, `after run 3: 12 dirs, 1012 KiB`. Value 336 KiB per run (3 runs). Baseline 0 after `bun run build`. Budget: none. The repository's AGENTS.md asks that "each test writes only to its own `mkdtemp` directory"; these are `mkdtemp` directories, but inside the repository and never cleaned. Developer disk only; it does not affect the site.

Other notes (no finding):

1. Fonts are 78.7 % of Home's transfer behind gzip (106,166 of 134,945 B). The italic JetBrains Mono (43,134 B) is used only for the `.t-accent` words of the hero headings. `budget.json` limits the number of font files per family, not their bytes; `check:budget` prints 105,656 B of fonts per page but cannot fail on them.
2. The repository's static server (`src/build/static-server.ts`) sends no `content-encoding` and no cache headers. It serves only the checks, but Lighthouse numbers taken with it overstate the transfer: Home moves 195,937 B plain against 134,945 B with gzip, and its mobile LCP is 2,256 ms against a median of 1,100 ms. The real host is not chosen yet (`site.config.ts:2`).
3. The docs sidebar repeats all 39 links on every docs page (2,934 B raw; all `<nav>` blocks together are 852 B gzip of a 6,228 B gzip page). This grows linearly with the page count and is far from the HTML budget.
4. `formatUpdated` (`src/docs/page.ts:77-80`, called from `src/components/DocsPage.tsx:87`) builds a new `Intl.DateTimeFormat` per docs page: 92.8 ms of self time over 5 profiled builds, about 19 ms per build.
5. Run alone, nine test files exit with code 1 although all their tests pass, because the coverage gate of `bunfig.toml` (80 % lines) applies to each single-file run. This changes the exit code of `bun test <file>`, which the AGENTS.md table names as the command for one file.
6. The pulse-api nightly bench does not measure the website, and `bench/budgets.json` has no website entry. If the website should get build, test, browser-CPU or Lighthouse budgets, they would go into pulse-api `bench/budgets.json` or the website's own `budget.json`. That is a decision for the owner, not a finding.
7. Lighthouse's simulated mobile LCP of Home switches between two values from run to run (about 1.8 s and 0.75-1.1 s on the gzip server) with the same build and server. A single Lighthouse run of Home is therefore not enough to compare two builds; use at least 5 runs and the median.
8. Measurement limits: build CPU from `resourceUsage()` may miss the esbuild service process. Headless Chrome renders with a software GPU, so the GPU share in finding 1 (5.3 %) depends on the machine. All CPU shares and timings are specific to this runner, Chrome 158 and Lighthouse 13.7.0.
