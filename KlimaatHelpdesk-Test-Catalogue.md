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
**Related Issue**: [#2](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/2)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `C-HOM-01` | Should display 10 articles | Verifies database connection |
| ✅ | `C-HOM-02` | Should be in Dutch language | Verifies translation system |
| ✅ | `C-HOM-03` | Should show "Stel je vraag" button | Verifies CTA visibility |
| ✅ | `C-HOM-04` | "Werken bij" button in footer should navigate to /vacatures/ | Verifies footer link |

### Experts Page
**Test location:** `tests/consumer/expertspage.spec.ts`  
**Related Issue**: [#5](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/5)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `C-EXP-01` | Should display large number of experts (>300) | Verifies expert data retrieval |
| ✅ | `C-EXP-02` | Expert photos count matches expert count | Verifies image consistency |
| 📅 | `C-EXP-03` | "Bekijk vragen van..." links should link to filtered questions | Verifies navigation |
| 📅 | `C-EXP-04` | LinkedIn URLs should be valid | Verifies external links |

### Answer Page
**Test location:** `tests/consumer/answerpage.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
-- | -- | -- | --
| ✅ | C-ANS-01 | Page should successfully load (200 OK) | Verifies page availability |
| ✅ | C-ANS-02 | Page title should match article topic | Verifies metadata |
| ✅ | C-ANS-03 | Content length validation | Verifies content rendering |
| ✅ | C-ANS-04 | Author check (e.g. Wijnand Veeneman) | Verifies relation mapping |
| ✅ | C-ANS-05 | Check sources disclosure | Verifies specific page components |
| ✅ | C-ANS-06 | Check images presence | Verifies rich text media |

### Vacatures Page
**Test location:** `tests/consumer/vacaturespage.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
-- | -- | -- | --
| ✅ | C-VAC-01 | Page should successfully load (200 OK) | Verifies page availability |
| ✅ | C-VAC-02 | Page title check | Verifies metadata |
| ✅ | C-VAC-03 | Content length validation | Verifies content rendering |
| ✅ | C-VAC-04 | Check image count | Verifies media loading |
| ✅ | C-VAC-05 | Check specific vacancy text | Verifies static content |

### Klimaatlessnacks Page
**Test location:** `Not implemented`  
**Related Issue**: [#6](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/6)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| 📅 | `C-KLS-01` | Should navigate to `/klimaatlessnacks/` > "aardrijkskunde" > "Globalisering" | Verifies page accessibility |
| 📅 | `C-KLS-02` | Should download `AK-V-6-1-Globalisering.pdf` | Verifies document download functionality |

---

## Admin Tests
*Tests that test views, data, and functionality that an admin or editor would interact with.*

### Admin Login and Dashboard Validation
**Test location:** `tests/admin/login.spec.ts`   
**Related Issue**: [#8](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/8)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `A-LGN-01` | Should successfully log in | Verifies that admin can be reached and authentication system works |
| ✅ | `A-DSH-01` | Should show dashboard counters | Verifies database connection |

### Admin Content Management
**Test location:** `admin/content-management.spec.ts`  
**Related Issue**: [#3](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/3) & [#12](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/12)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `A-COM-01` | Should create a concept article | Verifies DB Write permissions |
| ✅ | `A-COM-02` | Should update the created concept article | Verifies DB Write permissions |
| ✅ | `A-COM-03` | Should delete the updated concept article | Verifies DB Write permissions |
| ✅ | `A-DOC-01` | Should display the uploaded test PDF file in the list | Verifies S3 Storage Write permissions (Docs) |
| ✅ | `A-DOC-02` | Should successfully delete the uploaded test PDF file | Verifies S3 Storage Write permissions (Docs) |
| ✅ | `A-IMG-01` | Should display the uploaded test image in the list | Verifies S3 Storage Write permissions (Images) |
| ✅ | `A-IMG-02` | Should successfully delete the uploaded test image | Verifies S3 Storage Write permissions (Images) |

---

## Infrastructure Tests
*Tests that test the overall connection of critical infrastructure.*

### Site-wide Assets
**Test location:** `Not implemented`   
**Related Issue**: [#7](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/7)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| 📅 | `I-SWA-01` | Stylesheet should load correctly | Verifies CSS delivery |
| 📅 | `I-SWA-02` | Fonts should load correctly | Verifies font hosting |
| 📅 | `I-SWA-03` | Favicon should return HTTP 200 | Verifies static asset configuration |
| 📅 | `I-SWA-04` | All dependencies should return HTTP 2xx | Verifies CDN/external resources |
| 📅 | `I-SWA-05` | JavaScript should execute correctly | Verifies client-side functionality |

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
4. Create test file in appropriate `tests/` subfolder
5. Run tests locally to verify they work
6. Update this wiki catalogue with test details
7. Create a pull request for your branch for code review
8. After merge, update ticket status to "completed"

## Test ID naming convention
Test IDs are made up of three parts. Generally speaking, test IDs use the following naming convention:
1. **Category (1 letter)**: `C` (Consumer), `A` (Admin) and `I` (Infrastructure).
2. **Page (3 letters)**: Abbreviation based on the pagename (eg: `HOM` for Homepage)
3. **Tracking number (2 numbers)**: Incrementally starts at `01`.

Putting all the parts together in the order `part1-part2-part3` gives you the full ID
> Example: `A-COM-02` stands for Category: Admin - Page: Content Management - Second test in the testset

# Test Architecture
Information about the test architecture can be found in the [klimaathelpdesk-e2e-tests repository](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/blob/main/docs/test-architecture.md)