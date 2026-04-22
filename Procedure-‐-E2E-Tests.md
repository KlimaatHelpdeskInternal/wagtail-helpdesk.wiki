Quick-reference material for writing and maintaining tests in `klimaathelpdesk-e2e-tests`. For setup and running instructions, see [Process: Delta Setup & Usage](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage).

## Table of Contents
* [Adding New Branch Flags](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Procedure-%E2%80%90-E2E-Tests#adding-new-branch-flags)
* [Removing Branch Flags](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Procedure-%E2%80%90-E2E-Tests#removing-branch-flags)
* [Configuration Files](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Procedure-%E2%80%90-E2E-Tests#configuration-files)
---

Branch flags allow you to run specific test steps only on certain environments. Use them when a feature is deployed to `test.klimaathelpdesk.org` but not yet live on production - wrap the environment-specific assertions so they only fire where the feature is active.

## Adding New Branch Flags

There are two steps. Both are required - missing either one means the flag either never fires or fires everywhere.

**Step 1 — Register the flag in `branch-flags.json`**

Add your flag name to the array of every hostname where the feature is live. Do not add it to hostnames where the feature does not exist yet.

```json
{
    "127.0.0.1": ["PROD", "TICKET9", "MY_FLAG"],
    "test.klimaathelpdesk.org": ["PROD", "TICKET9", "MY_FLAG"],
    "www2.klimaathelpdesk.org": ["PROD", "TICKET9"],
    "www.klimaathelpdesk.org": ["PROD"]
}
```

Commit this file. If you are testing locally against `127.0.0.1` and the feature is not yet deployed anywhere remote, use `branch-flags.local.json` instead (see below) so you do not accidentally enable the flag for other contributors.

**Step 2 — Guard the test step with `isFeatureActive`**

```typescript
import { test, expect } from '../../../fixtures/fixtures';
import { isFeatureActive } from '../../../helpers/branch-flags';

test('Example feature test', async ({ page }, testInfo) => {
    if (isFeatureActive(testInfo, 'MY_FLAG')) {
        await test.step('Check new MY_FLAG feature', async () => {
            await expect(page.locator('.new-feature')).toBeVisible();
        });
    }
});
```

`isFeatureActive` reads the hostname of the currently running Playwright project and checks whether your flag appears in the array for that hostname in the merged branch config. It returns `false` for any hostname where the flag is absent, so the guarded step is silently skipped on those environments.

---

## Removing a flag

When a feature ships to all environments, remove the `if (isFeatureActive(...))` guard from the test and remove the flag name from all entries in `branch-flags.json`. Do not leave dead flags in the JSON - they accumulate and make the file harder to read.

---

## Configuration Files

The active flags for each environment are determined by the `baseURL` hostname of the running project.

### `branch-flags.json` (committed)

Defines flags for all remote environments. This is the source of truth for which features are live where.

### `branch-flags.local.json` (git-ignored)

Override or add flags for local development. If you don't have this file, copy `branch-flags.local.example.json` and rename it.

```json
{
    "127.0.0.1": ["TICKET9", "MyLocalFeature"]
}
```

**Merge behaviour:** If a hostname only appears in the local file (e.g. `127.0.0.1`), its flags are used as-is. If the same hostname appears in both files, the local array **replaces** the shared array entirely - it does not append. Shared flags for that hostname will be lost unless you repeat them locally.

---