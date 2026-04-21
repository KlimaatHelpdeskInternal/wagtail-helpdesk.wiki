Project Delta is a lightweight CLI orchestrator and comparison engine for the KlimaatHelpdesk E2E testing suite. It runs Playwright tests across two environments simultaneously, compares the results, and compiles the differences into a PDF report for stakeholders.

Delta is **not** part of the test repositories. It lives in its own repository and is linked into a test repository via `npm link`. This keeps it decoupled: Delta uses the target repository's own Playwright installation rather than bundling its own.

---
## Table of Contents
* [Pipeline Architecture](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#pipeline-architecture)
* [Playwright Integration](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#playwright-integration)
* [CLI Commands](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#cli-commands)
* [Configuration Reference](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#configuration-reference)
* [Suppressing Known Differences](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#suppressing-known-differences)
* [Output Structure](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#output-structure)
* [Known Limitations](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#known-limitations)
* [Future Development Considerations](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Project-Delta#future-development-considerations)

## Pipeline Architecture

A full Delta run executes four stages in sequence:

1. **Launcher** - Spawns the Playwright test process as a child process. Sets up environment variables (credentials, run timestamp) and passes the configuration to the test runner.
2. **Reporter** (`delta.reporter.ts`) - Intercepts Playwright test results in real time. Captures HTML snapshots, cookies, headers, CSS/JS assets, and screenshots for each test step, and writes them to a structured JSON report.
3. **Comparator** - Reads the JSON report and diffs the two environments. Compares HTML (full text diff after filter normalisation), CSS (full text diff after filter normalisation and prettier formatting), cookies (count), headers (count and key match), JS (count only - full content is not diffed because minified bundles produce unreliable text diffs; file availability and count are checked instead), and screenshots (pixel-level). Produces a `diff-report.json`. Note: CSS is run through prettier before diffing so pure formatting differences are normalised away. HTML is intentionally not prettified - browser-serialised DOM is already deterministic, and prettier's HTML parser is opinionated enough about complex markup that it introduces more risk than it removes. CSS files that appear on `sharedAssetMinSnapshots` or more snapshots are identified before the per-page loop and diffed once globally; results are stored under `sharedAssets` in the diff report and rendered in a dedicated section of the PDF.
4. **PDF Generator** - Reads both the JSON report and the diff report, renders them into a Handlebars HTML template, and prints it to PDF via a headless Chromium browser.

---

## Playwright Integration

Delta integrates with Playwright through `playwright.config.ts` in the test repository. This file is the boundary between the two projects - Delta sets environment variables before spawning the Playwright process, and `playwright.config.ts` reads them to configure the run dynamically.

When a Delta run starts, the following env vars are injected by the launcher:

- `DELTA_IS_RUNNING=true`: signals to `playwright.config.ts` that this is a Delta run
- `DELTA_CONFIG_PATH`: absolute path to the Delta config file; `playwright.config.ts` reads it directly to extract `failFast`, `testDir`, and `environments`
- `DELTA_TARGET_OUTPUT_DIR`: where Playwright writes test artifacts; also used to activate the Delta reporter
- `DELTA_REPORTER_PATH`: path to `delta.reporter.ts`; injected as the Playwright reporter when set alongside `DELTA_TARGET_OUTPUT_DIR`

What `playwright.config.ts` does with these:

- **Credentials**: when `DELTA_IS_RUNNING=true`, `dotenv` is not called. Credentials come exclusively from `credentials.envFile` in the Delta config. For manual `npx playwright test` runs, `dotenv` is called normally and loads from `secrets/klimaathelpdesk.env`.
- **`failFast`**: if `true` in the Delta config, `playwright.config.ts` sets Playwright's `maxFailures: 1`. Delta itself does not implement early stopping - it delegates to Playwright.
- **`testDir`**: the Delta config's `testDir` becomes Playwright's `testDir`, controlling which test files are discovered.
- **`environments`**: each key in the `environments` object becomes a Playwright project with its `baseUrl`. Playwright's `workers` is set to the number of environments, so both run in parallel. `fullyParallel: true` is also set, meaning tests within a file run in parallel across environments simultaneously - not sequentially. Tests that require a fixed execution order (e.g. multi-step admin flows) must opt out with `test.describe.configure({ mode: 'serial' })` inside their describe block.

---

## CLI Commands

Run `pdelta` from the root of your test repository. You must always pass a config file explicitly - running bare `pdelta` looks for `delta.config.json` in the current directory, which does not exist in this repo and will error.

| Command | Action |
| :--- | :--- |
| `pdelta <path>` | Runs the full pipeline: Playwright Tests -> Comparator -> PDF Generation. Exits with Playwright's exit code - non-zero if tests fail. |
| `pdelta compare <path>` (or `-c`) | Skips testing. Re-runs the comparison engine on the last captured data. Always targets the latest timestamped folder in `outputDir`. **Not useful for regression testing** - use this only when iterating on the comparator logic itself and you want to reprocess existing data without re-running Playwright. |
| `pdelta report <path>` (or `-r`) | Skips testing and comparing. Generates a PDF from the latest timestamped folder in `outputDir`. Only reads `reporting.outputDir` from the config - credentials and secrets are not required. |
| `pdelta dev` | Dev commands (live preview, optimise). Only available from the project-delta root directory. |
| `pdelta help` (or `-h`) | Displays CLI help and available commands. |
| `pdelta help <command>` | Displays help for a specific command. |
| `pdelta version` (or `-v`) | Shows the current version. |

---

## Configuration Reference

Delta is driven by a config file in the root of your test repository. A repository can have multiple config files - one per test suite or environment pair. Pass the filename explicitly when running Delta:

```bash
pdelta delta.config.klimaathelpdesk.json
pdelta delta.config.climategame.json
```

This is how the `klimaathelpdesk-e2e-tests` repo is set up: one config for the website suite (production vs. test) and one for the ClimateGame suite (test vs. local Django server).

### Example

```json
{
    "testRunConfig": "Production vs Test full run",
    "testDir": "./tests/",
    "failFast": false,
    "environments": {
        "test": { "baseUrl": "https://test.klimaathelpdesk.org" },
        "production": { "baseUrl": "https://www.klimaathelpdesk.org" }
    },
    "mediaServers": [
        "https://your-media-server.example.com"
    ],
    "credentials": {
        "envFile": "./secrets/.env"
    },
    "reporting": {
        "outputDir": "./deltaTestResults"
    },
    "sharedAssetMinSnapshots": 2,
    "filters": [
        {
            "description": "Normalize localhost URLs",
            "pattern": "https?:\\/\\/(127\\.0\\.0\\.1|localhost)(:\\d+)?",
            "replacement": "[BASE_URL]"
        }
    ]
}
```

### Fields

| Field | Required | Description |
| :--- | :--- | :--- |
| `testRunConfig` | Yes | Label shown in the PDF report header. |
| `testDir` | Yes | Path to the Playwright test directory. |
| `failFast` | No | If `true`, stops on the first test failure by setting Playwright's `maxFailures: 1`. Default: `false`. Recommended to keep `false` so all visual data is captured. |
| `environments` | Yes | Exactly two entries: the two environments to compare. Each needs a `baseUrl`. **The first entry is the baseline and the second is the target.** In diff output, `-` lines come from the baseline and `+` lines come from the target. |
| `mediaServers` | Recommended | List of media server hostnames. Delta auto-normalises bucket segments so image references are compared by filename, not bucket path. If omitted, a warning is printed. |
| `credentials.envFile` | No | Path to a `.env` file. Keeps secrets out of the config. When running under Delta, `playwright.config.ts` skips dotenv entirely - this file is the only source of credentials for the run. See [Playwright Integration](#playwright-integration). |
| `reporting.outputDir` | No | Where Delta writes output folders. Default: `./project-delta-output`. |
| `sharedAssetMinSnapshots` | No | Minimum number of snapshots a CSS file must appear on to be treated as a shared asset and diffed once globally. Default: `2`. |
| `filters` | No | Additional regex patterns for normalising environment-specific strings (e.g. CSRF tokens, build hashes) before comparison. Base URL and media server normalisation are handled automatically. |

---

## Suppressing Known Differences

Some diff results are expected and intentional. For example, a feature deployed to test but not yet to production, or a CSS change that is intentionally different between environments. Rather than ignoring these diffs or drowning report readers in false positives, Delta supports an `accepted.json` whitelist.

Place an `accepted.json` file next to your `delta.config.json`. Delta loads it automatically at the start of a comparison run. Any diff that matches an entry is marked as **Accepted** instead of **Changed**. It appears in the report with a green badge and a reason label, rather than an orange failure flag.

Entries are scoped to one or both environments in the run. An entry only fires when its `baseUrl` matches one of the two environments being compared. This means you can safely add entries for a specific deployment URL and they will have no effect when comparing different environments.

At the end of every run, Delta checks whether each accepted entry that was applicable to the current run actually matched something. If an applicable entry matched nothing, it prints a stale warning to the console, meaning the underlying difference has likely been fixed and the entry should be removed. Entries scoped to a `baseUrl` not involved in the current run are silently skipped and never considered stale.

### Finding values to accept

After a testrun, open `diff-report.json` in the timestamped output folder. Find any entry with `"status": "changed"` - these are the diffs you can accept. The values you need for `accepted.json` are all in that file.

**`page`**: use the `pageName` value at the top of the page block:
```json
{ "pageName": "Admin Login and Dashboard Validation", ... }
```

**`snapshot`**: use the `label` value of the snapshot inside that page:
```json
{ "label": "Admin Dashboard Final View", ... }
```

**`filename`**: depends on the diff type:
- For HTML diffs: use `"document.html"`. The actual filename in the report (e.g. `1A_Admin_Login_and_Dashboard_Validation.html`) is the snapshot file - Delta only checks the `.html` extension when matching, so `document.html` is the convention.
- For CSS diffs: use the exact `file` value from the css array (e.g. `"main.css"`). This must match exactly.

**`contains`**: look inside `diffs[].lines` for the segment you want to accept. Pick a substring from one of the `+` or `-` lines that uniquely identifies the change:
```json
{
    "lines": [
        " <a href=\"/admin/pages/282/\">",
        "-        332 Pagina's ...",
        "+        335 Pagina's ...",
        " </a>"
    ]
}
```
A good `contains` value here would be `"Pagina's"` - specific enough to identify the change, stable enough not to break on the next run.

**Baseline and target in diff lines:** The first environment in your config is the baseline (`-` lines) and the second is the target (`+` lines). In `delta.config.klimaathelpdesk.json`, production is baseline and test is target - so a `+` line means test has something production does not, and a `-` line means production has something test does not. Keep this in mind when picking `contains` values.

**Note on URL normalization:** Before diffing, Delta replaces environment hostnames with `[BASE_URL]` and media server paths with `[MEDIA_SERVER]/[BUCKET]`. These substitutions are already applied in `diff-report.json`, so diff lines will contain the tokens rather than the original URLs. If your diff involves URL-containing HTML, either use the token in your `contains` value, or pick a stable non-URL attribute from the same line (a class name or `data-action` value) - these are less likely to change between runs.

For a diff with multiple segments, check each segment separately and write one entry per segment that needs covering.

### Diff-segment matching

Delta splits each file diff into individual diff segments at `@@` boundaries - the same blocks you see in a standard unified diff. Each segment covers one contiguous region of changes plus a few lines of context on either side.

Acceptance happens at the segment level:
- An entry matches a segment if its `contains` string appears in any of the changed lines (`+`/`-`) in that segment.
- A matched segment is marked accepted individually.
- The overall diff for a file only flips to **Accepted** when every segment in that diff has been matched by an entry.

This means you can have a file with two changed regions and accept only one of them - the diff will stay orange until you have an entry covering both. A single entry is enough if all changed regions contain the same substring.

### File format

```json
{
    "environments": {
        "https://test.klimaathelpdesk.org": {
            "pages": {
                "Experts Page": [
                    {
                        "reason": "Pagination enabled on test - experts split across pages instead of single scroll",
                        "snapshot": "Initial Experts Page View",
                        "filename": "document.html",
                        "contains": "pagination__page-link"
                    },
                    {
                        "reason": "Pagination enabled on test - only first page of experts shown, production loads all",
                        "snapshot": "Initial Experts Page View",
                        "filename": "document.html",
                        "contains": "class=\"expert\""
                    }
                ]
            }
        }
    }
}
```

This example has two entries for the same page because the diff has two segments: one where test adds pagination navigation, and one where production has expert cards that test does not show on page 1. Both segments must be covered for the diff to be accepted.

### Structure

The file has three levels of grouping:

1. **`environments`** - an object keyed by base URL. Each key must be one of the `baseUrl` values from your `delta.config.json`. Entries under a key only apply when that URL is one of the two environments in the current run.
2. **`pages`** - an object keyed by exact page name (the test suite title).
3. **Entry array** - the list of accepted diff rules for that environment and page combination.

### Entry field reference

| Field | Required | Description |
| :--- | :--- | :--- |
| `reason` | Yes | Short label explaining why this diff is expected. Shown in the PDF report. |
| `snapshot` | Yes | Exact snapshot label (e.g. `"Initial Experts Page View"`). |
| `filename` | Yes | Exact filename of the asset to match (e.g. `"document.html"`, `"main.css"`). Supported extensions: `.html`, `.css`. |
| `contains` | Yes | A substring that must appear in the changed lines (`+`/`-`) of a segment for that segment to be accepted. Matching is case-sensitive. |

### Shared assets

CSS files that appear on multiple pages are diffed once globally and stored under `sharedAssets` in the diff report. Because these diffs have no page or snapshot context, the standard `environments` structure cannot target them.

Use a top-level `sharedAssets` array for these entries. Entries here have no `baseUrl`, page, or snapshot scope - they apply to the named file regardless of which environments are being compared.

```json
{
    "environments": {
        "https://test.klimaathelpdesk.org": {
            "pages": {
                "Experts Page": [
                    {
                        "reason": "Pagination enabled on test",
                        "snapshot": "Initial Experts Page View",
                        "filename": "document.html",
                        "contains": "pagination__page-link"
                    }
                ]
            }
        }
    },
    "sharedAssets": [
        {
            "reason": "main.css contains environment-specific API endpoint injected at build time",
            "filename": "main.css",
            "contains": "api.klimaathelpdesk.org"
        }
    ]
}
```

Segment-level matching works identically to page entries. Stale warnings are printed for unmatched shared entries at the end of the run.

### Shared asset entry field reference

| Field | Required | Description |
| :--- | :--- | :--- |
| `reason` | Yes | Short label explaining why this diff is expected. Shown in the PDF report. |
| `filename` | Yes | Exact filename of the shared asset (e.g. `"main.css"`). Supported extensions: `.css`. |
| `contains` | Yes | A substring that must appear in the changed lines (`+`/`-`) of a segment for that segment to be accepted. |

### Stale entry warnings

If an accepted entry matches nothing during a run, Delta prints:
```
WARNING: Accepted entry "..." (baseUrl: https://..., page: ..., filename: ...) matched no diffs - stale or already fixed.
```
For shared asset entries:
```
WARNING: Shared accepted entry "..." (filename: ...) matched no diffs - stale or already fixed.
```
Stale entries do not cause the run to fail. They are a signal to review and clean up your `accepted.json`.

### Report appearance

Accepted diffs appear in the PDF report with a green **Accepted** badge, keeping the report clean while still being transparent about what was knowingly suppressed.

---

## Output Structure

After a run, artifacts are written to a timestamped folder inside `outputDir`:

```
deltaTestResults/
└── 2026-04-15_10-30-00_v0.10/
    ├── test-report_[env1]_[env2].pdf          - stakeholder PDF
    ├── delta-report.json                     - raw captured data
    ├── diff-report.json                      - comparator output
    ├── snapshots/                            - deduplicated HTML, cookies, headers, screenshots
    │   ├── _assets/                          - CSS files, deduplicated by content hash
    │   └── diffs/                            - visual diff PNGs, one per changed screenshot
    └── failedTestScreenshots/                - screenshots for failed assertions, grouped by page/env/testID
```

After each run, Delta removes any empty temporary folders Playwright created during the run (Playwright creates these regardless of whether traces or videos were actually generated). Only the folders listed above are preserved.

### Diff status values in the PDF

Each page in the PDF report carries a diff status badge. The possible values are:

| Status | Meaning |
| :--- | :--- |
| **Identical** | All compared assets match across both environments. |
| **Difference detected** | At least one asset differs and has not been accepted. |
| **Accepted** | All differing assets have matching entries in `accepted.json`. |
| **Unverified** | The diff looks clean, but one or more assertions in the test failed or timed out. Because the page was not fully exercised, Delta cannot confirm the diff result is reliable. Fix the failing assertions to get a definitive status. |

---

## Known Limitations

## Database synchronisation
Delta compares two live environments at the same point in time. It has no knowledge of underlying databases. If the two environments run on different data, Delta will report differences caused by data drift, not code changes. For a meaningful comparison, both environments should be seeded from the same database snapshot.

### Visual diff threshold is not configurable

Screenshot comparison uses pixelmatch with a fixed threshold of `0.1`. This was not scientifically tuned - it has worked well in practice for this project. A higher value ignores more subtle pixel differences; a lower value makes comparison more sensitive. If you find Delta is either missing real visual regressions or flagging too much noise, this is the value to adjust in `src/comparator.js` (`compareScreenshots`).

### `--last-failed` is not available after a Delta run

Delta removes Playwright's `.last-run.json` as part of its post-run cleanup. Running `npx playwright test --last-failed` after a Delta run will fail because Playwright has no record of which tests failed.

### Screenshot dimension mismatches are padded before comparison

When two screenshots have different dimensions (e.g. a page renders taller on one environment due to content differences), Delta pads the smaller image with a white background to match the larger before running pixelmatch. The diff still proceeds and a mismatch percentage is reported. However, the diff image is intentionally suppressed in the PDF for these cases - a padded diff image would be misleading rather than informative, so only the mismatch percentage is shown. If you see a mismatch percentage but no diff image, a dimension mismatch is the likely cause. Consistent false positives along the bottom edge of a screenshot diff are another indicator.

### ClimateGame suite cannot run in CI
`delta.config.climategame.json` compares the live test environment against `http://127.0.0.1:8000` (a local Django server). This is useful for local development but means the ClimateGame suite cannot run in CI without significant reconfiguration. A CI-compatible setup would require a second remote environment (e.g. staging vs. production).

---

## Future Development Considerations
These are architectural questions and unresolved tensions that came up during the internship but were not acted on. They are not bugs or tickets. They are things the next developer should think through before making decisions in these areas.

### 1. Where should the E2E tests live?

The tests currently live in a separate repo (`klimaathelpdesk-e2e-tests`). This made sense during development, but long-term it creates friction: every website change requires a separate repo update, and there is no enforced connection between a website commit and the tests that cover it.

The more natural home for the tests is alongside the website source code, in the main KlimaatHelpdesk repo. This would make it straightforward to run tests as part of the website's own CI pipeline and keep tests in sync with the code they cover.

This is a bigger structural decision that involves Chris and whoever maintains the website repo. It should be discussed before any CI work is started.

### 2. How Delta should be triggered

Delta compares two live environments. The meaningful moment to run it is right after a new website deploy. The website is hosted on Render. I think the right setup is:

- A Delta run is triggered automatically whenever a new version of the website is deployed
- Render supports outbound webhooks on deploy completion, which could fire a GitHub Actions `workflow_dispatch` or `repository_dispatch` to kick off the run

The specifics depend on what Render exposes and what the website's deployment pipeline looks like. This needs to be investigated with Chris before any CI work begins.

### 3. Delta's decoupled architecture creates a CI complexity

Delta does not bundle its own Playwright. By design, it uses the Playwright installation from the test repo (`klimaathelpdesk-e2e-tests`). This is called the "orchestrator model": Delta is the conductor, the test repo provides the instruments.

In a local setup this works via `npm link`. The link was a developer convenience that lets you type `pdelta` anywhere on your machine. In a GitHub Action you do not need that. The runner can simply check out both repos into separate directories and invoke Delta directly:

```
node /path/to/project-delta/index.js delta.config.klimaathelpdesk.json
```

This means a CI job needs to check out both repos, run `npm install` in each, install Playwright browsers from the e2e-tests directory, and then call Delta. More steps than a single-repo workflow, but straightforward. If the tests ever move into the website repo (see concern 1), this becomes simpler, but the two-install requirement does not go away entirely since project-delta remains a separate repo.

### 4. The ClimateGame suite cannot run in CI as-is

`delta.config.climategame.json` compares the live ClimateGame test environment against `http://127.0.0.1:8000`, a locally running Django server. There is no way to run this in CI without either:

- A second remote ClimateGame environment (e.g. staging vs. production), which requires infrastructure changes
- Spinning up a Django server as part of the CI job, which adds significant complexity

For the foreseeable future, the ClimateGame suite is a local-only tool. Any CI work should scope to the website suite only (`delta.config.klimaathelpdesk.json`).

### 5. How to handle the report output after a CI run

After a Delta run, the output folder (`deltaTestResults/`) contains the PDF report, the diff JSON, and all screenshots. On a local machine these are just files. In CI they disappear when the runner finishes.

Short-term: upload the whole folder as a GitHub Actions artifact (easy, free, expires after 30 days).

Long-term: host the screenshots somewhere persistent and link them from the PDF. See GitHub issue [#82](https://github.com/KlimaatHelpdeskInternal/project-delta/issues/82) for the proposed approach. This is what makes the report genuinely useful to a stakeholder who receives it days after the run.

The email delivery question is downstream of this. You need to decide where the report lives before deciding how to send it. See GitHub issue [#83](https://github.com/KlimaatHelpdeskInternal/project-delta/issues/83).
