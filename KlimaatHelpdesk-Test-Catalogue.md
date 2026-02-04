This catalogue documents all automated tests for klimaathelpdesk.org found in the [Klimaathelpdesk-e2e-tests](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests) repository.

# Test Catalogue

## Status Legend
| Icon | Status | Description |
| --- | --- | --- |
| ✅ | **Active** | Test is implemented and passing |
| 🚧 | **WIP** | Currently being developed |
| 📅 | **Planned** | Ticket exists, pending implementation |
| ❌ | **Failing** | Test exists but requires maintenance |

## Consumer Tests
*Tests that test views, data, and functionality that a consumer would interact with.*

### Homepage
**Test location:** `tests/consumer/homepage.spec.ts`  
**POM**: `pages/consumer/Homepage.ts`  
**Related Issue**: [#2](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/2)

| Status | Test | Purpose |
| --- | --- | --- |
| ✅ | Should display 10 articles | Verifies database connection |
| ✅ | Should be in Dutch language | Verifies translation system |
| ✅ | Should show "Stel je vraag" button | Verifies CTA visibility |
| ✅ | "Werken bij" button in footer should navigate to /vacatures/ | Verifies footer link |

### Experts Page
**Test location:** `Not implemented`  
**POM**: `Not implemented`  
**Related Issue**: [#5](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/5)

| Status | Test | Purpose |
| --- | --- | --- |
| 📅 | Should display all experts | Verifies expert data retrieval |
| 📅 | Expert photos should be visible | Verifies image hosting |
| 📅 | "Bekijk vragen van..." links should link to filtered questions | Verifies navigation |
| 📅 | LinkedIn URLs should be valid | Verifies external links |

### Klimaatlessnacks Page
**Test location:** `Not implemented`  
**POM**: `Not implemented`  
**Related Issue**: [#6](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/6)

| Status | Test | Purpose |
| --- | --- | --- |
| 📅 | Should navigate to `/klimaatlessnacks/` > "aardrijkskunde" > "Globalisering" | Verifies page accessibility |
| 📅 | Should download `AK-V-6-1-Globalisering.pdf` | Verifies document download functionality |

---

## Admin Tests
*Tests that test views, data, and functionality that an admin or editor would interact with.*

### Admin Login
**Test location:** `tests/admin/login.spec.ts`  
**POM**: `pages/admin/AdminLoginPage.ts` (inherits `AdminBasePage`)  
**Related Issue**: [#8](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/8)

| Status | Test | Purpose |
| --- | --- | --- |
| 📅 | Should navigate to /admin/ | Verifies admin URL accessibility |
| 📅 | Should successfully log in | Verifies authentication system |
| 📅 | Should land on admin dashboard after login | Verifies post-login redirect |

### Admin Dashboard
**Test location:** `Not implemented`  
**POM**: `Not implemented`  
**Related Issue**: [#9](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/9)

| Status | Test | Purpose |
| --- | --- | --- |
| 📅 | Should display filled "laatste wijzigingen" table | Verifies dashboard data retrieval from database |

### Admin Content Management
**Test location:** `Not implemented`  
**POM**: `Not implemented`  
**Related Issue**: [#3](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/3) & [#12](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/12)

| Status | Test | Purpose |
| --- | --- | --- |
| 📅 | Should update an existing "Concept" article | Verifies DB Write permissions (Safe Mode) |
| 📅 | Should upload and delete a PDF document | Verifies S3 Storage Write permissions (Docs) |
| 📅 | Should upload and delete an Image | Verifies S3 Storage Write permissions (Images) |

---

## Infrastructure Tests
*Tests that test the overall connection of critical infrastructure.*

### Site-wide Assets
**Test location:** `Not implemented`  
**POM**: `Not implemented`  
**Related Issue**: [#7](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/7)

| Status | Test | Purpose |
| --- | --- | --- |
| 📅 | Stylesheet should load correctly | Verifies CSS delivery |
| 📅 | Fonts should load correctly | Verifies font hosting |
| 📅 | Favicon should return HTTP 200 | Verifies static asset configuration |
| 📅 | All dependencies should return HTTP 2xx | Verifies CDN/external resources |
| 📅 | JavaScript should execute correctly | Verifies client-side functionality |

---

# Running Tests
```bash
# Run all tests using delta, against two environments defined in delta.config.json
delta

# Run specific test file, this uses local settings found in your playwright.config.ts
npx playwright test tests/consumer/homepage.spec.ts
```

# Adding New Tests
1. Create GitHub ticket with acceptance criteria
2. Create branch from ticket
3. Create POM file in appropriate `pages/` subfolder (Ensure correct inheritance!)
4. Create test file in appropriate `tests/` subfolder
5. Run tests locally to verify they work
6. Update this wiki catalogue with test details
7. Create a pull request for your branch for code review
8. After merge, update ticket status to "completed"

# Test Architecture
Information about the test architecture can be found in the [klimaathelpdesk-e2e-tests repository](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/blob/main/docs/test-architecture.md)