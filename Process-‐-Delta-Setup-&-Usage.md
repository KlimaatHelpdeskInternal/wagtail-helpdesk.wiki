The Delta tool orchestrates the E2E test repositories to run against a chosen set of environments to check for errors.

## Table of Contents
* [Requirements](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#requirements)
* [Installation](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#installation)
* [Linking to a Test Repository](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#linking-to-a-test-repository)
* [Running the KlimaatHelpdesk Suite](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#running-the-klimaathelpdesk-suite)
* [Running the ClimateGame Suite](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#running-the-climategame-suite)
* [Writing Tests](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#writing-tests)
* [Running Tests Without Delta](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#running-tests-without-delta)
* [Reading the Output](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#reading-the-output)
* [PDF Customization / Live Preview](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#pdf-customization--live-preview)
* [Troubleshooting](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#troubleshooting)

---

## Requirements

Before setting up Delta, ensure the following are installed on your machine:

- **Node.js** v18 or higher
- **npm** (bundled with Node.js)
- **Git**
- A test repository with `@playwright/test` installed (e.g. `klimaathelpdesk-e2e-tests`)

You will also need the secrets file for the test repository you want to run. Contact the KlimaatHelpdesk maintenance team if you do not have it.

---

## Installation

Delta lives in its own repository and is installed once globally via `npm link`.

```bash
# 1. Clone the Delta repository
git clone https://github.com/KlimaatHelpdeskInternal/project-delta.git
cd project-delta

# 2. Install dependencies
npm install

# 3. Create a global symlink
npm link
```

Verify the installation:

```bash
pdelta help
```

You should see the CLI help output. If the command is not found, ensure your npm global bin directory is on your `PATH`.

---

## Linking to a Test Repository

Delta must be linked into each test repository before it can run. Do this once per repository, from inside that repository's root directory.

```bash
cd path/to/klimaathelpdesk-e2e-tests
npm link project-delta
```

---

## Running the KlimaatHelpdesk Suite

From the root of `klimaathelpdesk-e2e-tests`:

```bash
pdelta delta.config.klimaathelpdesk.json
```

This runs the full pipeline: Playwright tests on both environments → comparator → PDF report. Output is written to `deltaTestResults/klimaathelpdesk/` under a timestamped folder.

---

## Running the ClimateGame Suite

The ClimateGame config compares the live test environment against a locally running Django server. You must have the Django development server running on `http://127.0.0.1:8000` before starting the run.

```bash
# Start the Django server first (in a separate terminal)
python manage.py runserver

# Then run Delta from the e2e-tests root
pdelta delta.config.climategame.json
```

> **Note:** This suite cannot run in CI as-is. It requires a local server and is intended for local development comparison only.

Output is written to `deltaTestResults/climategame/` under a timestamped folder.

---

## Writing Tests

### Workflow

1. Go to the [issue tracker](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues) and pick an issue labeled `test:consumer`, `test:admin`, or similar. Assign it to yourself.
2. Create a new branch for your work.
3. Create a new test file in the appropriate folder (e.g. `tests/website/consumer/homepage.spec.ts`).
4. Run your test locally in UI mode to verify it before pushing:
   ```bash
   npx playwright test tests/website/consumer/homepage.spec.ts --ui
   ```
5. Once green, commit, push, and open a pull request.

### Test structure

Tests must follow a specific structure for Delta to capture and report data correctly.

```typescript
import { test, expect } from '../../../fixtures/fixtures';
import { collectData } from '../../../helpers/collectData-helper';

test.describe('Homepage', () => {

    test('@C-HOM Content Validation', async ({ page }, testInfo) => {

        await test.step('Navigate to Homepage and collect data', async () => {
            await page.goto('/');

            // Capture state (HTML, CSS, JS, screenshots) for the Delta report
            await collectData(page, testInfo, 'Initial Homepage View');
        });

        await test.step('[C-HOM-01] Should display 10 recent questions', async () => {
            await expect.soft(page.locator('.question-link')).toHaveCount(10);
        });

        await test.step('[C-HOM-02] Should be in Dutch language', async () => {
            await expect.soft(page.locator('html')).toHaveAttribute('lang', 'nl');
        });
    });
});
```

**Tags**: Include a tag in the `test()` title (e.g. `@C-HOM`). Delta uses this to group tests in the PDF report.

**Steps**: Wrap logical blocks in `test.step()`. Each step description should read as a plain-English sentence.

**Sub-tags**: Include a sub-tag in each assertion step (e.g. `[C-HOM-01]`). Delta uses these to extract specific assertions into the report.

**`collectData`**: Always call `collectData(page, testInfo, 'Label')` to capture the environment state. This feeds the comparator. Do not manually attach screenshots.

**Soft assertions**: Use `expect.soft()` by default so the test keeps running and collecting visual data if one assertion fails. Use a hard `expect()` only when the test cannot meaningfully continue (e.g. a critical navigation step).

**Step format fallback**: If a test has no `[ID]`-formatted steps, the reporter falls back to treating the whole test as a single assertion: the `@tag` becomes the testID and the test title (minus the tag) becomes the description. No error is raised - you just get one report entry instead of per-step granularity. Always use `[ID]` steps if you want individual assertion tracking in the PDF.

### collectData attachment contract

`collectData` attaches six named artifacts per call. The Delta reporter identifies them by name - the pattern is `${label} - ${type}`. If you write a custom collect function, you must follow the same naming:

| Attachment name | Content |
| :--- | :--- |
| `Label - Screenshot` | Full-page PNG screenshot |
| `Label - HTML` | Full DOM at time of capture |
| `Label - Cookies` | JSON array of all page cookies |
| `Label - Headers` | JSON object of HTTP response headers |
| `Label - CSS: filename.css` | Raw CSS content, one attachment per stylesheet |
| `Label - JS Summary` | JSON with JS file count and per-file availability check |

Each collector in `collectData-helper.ts` catches its own errors and logs a warning, but does not throw. If a capture fails, the test continues and the Delta report will have a gap for that artifact - no test failure is raised.

---

## Running Tests Without Delta

For manual Playwright runs without Delta, `playwright.config.ts` has five hardcoded projects:

| Project | Base URL | Use for |
| :--- | :--- | :--- |
| `test` | test.klimaathelpdesk.org | Standard manual run against the test environment |
| `production` | www.klimaathelpdesk.org | Spot-check against live |
| `localWebsite` | 127.0.0.1:8000 (or `$BASE_URL`) | Local Django website development |
| `liveKlimaatgame` | climategame-test.klimaathelpdesk.org | ClimateGame test environment |
| `localKlimaatgame` | 127.0.0.1:8000 (or `$CLIMATEGAME_BASE_URL`) | Local ClimateGame development |

Run a specific project with:

```bash
npx playwright test tests/website --ui --project=test
npx playwright test tests/climateGame --project=liveKlimaatgame
```

In non-Delta runs, `dotenv` is called normally and credentials are loaded from `secrets/klimaathelpdesk.env` and `secrets/climategame.env`.

---

## Reading the Output

After a run, open the timestamped folder inside `deltaTestResults/`. The key files are:

| File | What it tells you |
| :--- | :--- |
| `test-report_[env1]_[env2].pdf` | The stakeholder-facing Go/No-Go report. Start here. |
| `diff-report.json` | Raw comparator output. Useful for debugging specific diffs. |
| `delta-report.json` | Everything the reporter captured. Rarely needed unless diagnosing a pipeline issue. |
| `snapshots/` | Deduplicated HTML, cookies, headers, CSS/JS, and screenshots. |
| `failedTestScreenshots/` | Visual evidence for failed assertions, organised by page, environment, and test ID. |

If a diff is expected and should not count as a failure, add it to `accepted.json`. See [Overview: Project Delta](https://github.com/KlimaatHelpdeskInternal/website/wiki/Overview-%E2%80%90-Project-Delta#suppressing-known-differences) for the format.

---

## PDF Customization / Live Preview

The PDF is generated from a Handlebars template at `src/templates/report-template.hbs` inside the project-delta repository. To work on the template without generating a full PDF each time, use the live preview workflow.

### Starting the preview

Run the following from the **project-delta root directory** (not the e2e-tests directory):

```bash
pdelta dev live-preview
```

This generates a `debug-pdf-report.html` file in the project root and watches the template for changes. Open `debug-pdf-report.html` in your browser and hit `F5` after each save to see the updated layout. When you stop the process with `CTRL+C`, the file is automatically deleted - copy it first if you want to keep it.

### Mock data

The preview renders using real data from a previous test run. This data is stored in `mocks/report-mocks/`. To update it with fresher data:

1. Run a full `pdelta` suite on your target repository.
2. Copy the generated output folder (e.g. `deltaTestResults/2026-04-15_10-30-00_v0.10`) into `mocks/report-mocks/`.
3. The preview script auto-selects the first folder found in `mocks/report-mocks/`. No path changes needed.

### PDF rendering notes

- Use Flexbox over CSS Grid - Grid does not print reliably.
- Use `page-break-inside: avoid` on rows or containers to prevent elements being cut across pages.
- Screenshots are automatically cropped to a maximum height of 2000px before entering the template to keep file sizes manageable.

---

## Troubleshooting

**`pdelta: command not found`**
The npm global bin directory is not on your `PATH`. Run `npm bin -g` to find the directory and add it to your shell profile.

**`Couldn't find config file 'delta.config.json'`**
You ran `pdelta` without specifying a config file and there is no `delta.config.json` in the current directory. Use the full config name:
```bash
pdelta delta.config.klimaathelpdesk.json
```

**`Critical error: Playwright engine not found in the current project`**
Delta could not find Playwright in the test repository. Run `npm install` inside the test repository, followed by `npx playwright install`, then re-run `npm link project-delta`.

**The ClimateGame suite fails or skips immediately**
The config expects a Django server on `http://127.0.0.1:8000`. Make sure it is running before starting the Delta run.

**`CONFIGURATION ERROR: envFile not found`**
Delta exits immediately if `credentials.envFile` is set in the config but the file does not exist at the specified path. Check that the path in the config is correct relative to the config file's location, and that the secrets file has been placed there. The file is git-ignored and must be transferred manually - it is not in the repository.

**"Version difference detected" warning at startup**
Delta prints this when its internal `playwright-core` version differs from the `playwright` version installed in the test repository. The run continues normally - Delta only uses `playwright-core` for PDF generation, not for running tests. You can safely ignore this warning unless PDFs start rendering incorrectly (missing layout, broken fonts). If that happens, update `playwright-core` in `project-delta` to match the test repository's `playwright` version.
