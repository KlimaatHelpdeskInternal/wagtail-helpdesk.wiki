This catalogue documents all automated tests for klimaathelpdesk.org found in the [Klimaathelpdesk-e2e-tests](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests) repository.

## Table of Contents
* [Test Catalogue](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Test-Catalogue#test-catalogue)
* [Running Tests](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Test-Catalogue#running-tests)
* [Adding New Tests](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Test-Catalogue#adding-new-tests)
* [Test Architecture](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Test-Catalogue#test-architecture)

---

## Test Catalogue
### Status Legend
| Icon | Status | Description |
| --- | --- | --- |
| ✅ | **Active** | Test is implemented and passing |
| 🚧 | **WIP** | Currently being developed |
| 📅 | **Planned** | Ticket exists, pending implementation |
| ❌ | **Failing** | Test exists but requires maintenance |

### Consumer Tests
*Tests that test views, data, and functionality that a consumer would interact with.*

#### Homepage
**Test location:** `tests/website/consumer/homepage.spec.ts`   
**Related Issue**: [#2](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/2)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `C-HOM-01` | Should display 10 articles | Verifies database connection |
| ✅ | `C-HOM-02` | Should be in Dutch language | Verifies translation system |
| ✅ | `C-HOM-03` | Should show "Stel je vraag" button | Verifies CTA visibility |
| ✅ | `C-HOM-04` | "Werken bij" button in footer should navigate to /vacatures/ | Verifies footer link |

#### Experts Page
**Test location:** `tests/website/consumer/expertspage.spec.ts`  
**Related Issue**: [#5](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/5)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `C-EXP-01` | Page should successfully load (200 OK) | Verifies page availability |
| ✅ | `C-EXP-02` | Page title should be KlimaatHelpdesk | Verifies page metadata |
| ✅ | `C-EXP-03` | HTML content length should be greater than 100 | Verifies content rendering |
| ✅ | `C-EXP-04` | First page should render exactly one full page of experts | Verifies pagination config (PAGE_SIZE = 25) |
| ✅ | `C-EXP-05` | Every visible expert should have an image | Verifies image consistency |
| ✅ | `C-EXP-06` | Pagination should be visible and have multiple pages | Verifies paginated list behaviour |

#### Answer Page
**Test location:** `tests/website/consumer/answerpage.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
-- | -- | -- | --
| ✅ | C-ANS-01 | Page should successfully load (200 OK) | Verifies page availability |
| ✅ | C-ANS-02 | Page title should match article topic | Verifies metadata |
| ✅ | C-ANS-03 | Content length validation | Verifies content rendering |
| ✅ | C-ANS-04 | Author check (e.g. Wijnand Veeneman) | Verifies relation mapping |
| ✅ | C-ANS-05 | Check sources disclosure | Verifies specific page components |
| ✅ | C-ANS-06 | Check images presence | Verifies rich text media |

#### Answer Origin Page
**Test location:** `tests/website/consumer/answerorigin.spec.ts`  
**Related Issue**: N/A

Validates a specific article's source links and external URL behaviour. C-ANS-06 through C-ANS-08 are gated behind the `TICKET9` branch flag.

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `C-ANS-01` | Page should successfully load (200 OK) | Verifies page availability |
| ✅ | `C-ANS-02` | Page title should match article topic | Verifies metadata |
| ✅ | `C-ANS-03` | HTML content length should be greater than 100 | Verifies content rendering |
| ✅ | `C-ANS-04` | First author should be Daan van Herpen | Verifies relation mapping |
| ✅ | `C-ANS-05` | Check for 44 sources | Verifies source list rendering |
| ✅ | `C-ANS-06` | Source 7 contains correct link and text | Verifies source link content (TICKET9) |
| ✅ | `C-ANS-07` | Source 7 opens in a new tab | Verifies `target="_blank"` attribute (TICKET9) |
| ✅ | `C-ANS-08` | Source 7 link returns HTTP 200 | Verifies external URL availability (TICKET9) |

#### Vacatures Page
**Test location:** `tests/website/consumer/vacaturespage.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
-- | -- | -- | --
| ✅ | C-VAC-01 | Page should successfully load (200 OK) | Verifies page availability |
| ✅ | C-VAC-02 | Page title check | Verifies metadata |
| ✅ | C-VAC-03 | Content length validation | Verifies content rendering |
| ✅ | C-VAC-04 | Check image count | Verifies media loading |
| ✅ | C-VAC-05 | Check specific vacancy text | Verifies static content |

#### Klimaatlessnacks Page
**Test location:** `Not implemented`  
**Related Issue**: [#6](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/6)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| 📅 | `C-KLS-01` | Should navigate to `/klimaatlessnacks/` > "aardrijkskunde" > "Globalisering" | Verifies page accessibility |
| 📅 | `C-KLS-02` | Should download `AK-V-6-1-Globalisering.pdf` | Verifies document download functionality |

### Admin Tests
*Tests that test views, data, and functionality that an admin or editor would interact with.*

### Admin Login and Dashboard Validation
**Test location:** `tests/website/admin/login.spec.ts`   
**Related Issue**: [#8](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/8)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `A-LGN-01` | Should successfully log in | Verifies that admin can be reached and authentication system works |
| ✅ | `A-DSH-01` | Should show dashboard counters | Verifies database connection |

### Admin Content Management
**Test location:** `tests/website/admin/content-management.spec.ts`  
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

### Infrastructure Tests
*Tests that test the overall connection of critical infrastructure.*

#### Site-wide Assets
**Test location:** `Not implemented`   
**Related Issue**: [#7](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/7)

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| 📅 | `I-SWA-01` | Stylesheet should load correctly | Verifies CSS delivery |
| 📅 | `I-SWA-02` | Fonts should load correctly | Verifies font hosting |
| 📅 | `I-SWA-03` | Favicon should return HTTP 200 | Verifies static asset configuration |
| 📅 | `I-SWA-04` | All dependencies should return HTTP 2xx | Verifies CDN/external resources |
| 📅 | `I-SWA-05` | JavaScript should execute correctly | Verifies client-side functionality |

### ClimateGame Tests
*Tests that test views, data, and functionality of the KlimaatCasino ClimateGame.*

#### Teacher Lobby Creation
**Test location:** `tests/climateGame/teacher.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `CG-TCL-01` | Lobby waiting screen should be visible in iframe | Verifies game session initialisation |
| ✅ | `CG-TCL-02` | URL should include docent room ID | Verifies teacher routing |

#### Question View
**Test location:** `tests/climateGame/teacher.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `CG-QV-01` | Student sees a non-empty question | Verifies question delivery to students |
| ✅ | `CG-QV-02` | Student sees answer options with letter prefixes | Verifies answer rendering |

#### Teacher End Question
**Test location:** `tests/climateGame/teacher.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `CG-TEQ-01` | Student sees answer reveal (YouTube player or flashing answers) | Verifies answer reveal behaviour |

#### New Question Set
**Test location:** `tests/climateGame/teacher.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `CG-NQS-01` | Submitting without a name keeps you on the same page | Verifies form validation |
| ✅ | `CG-NQS-03` | Lobby waiting screen is visible in iframe with new set | Verifies lobby creation with custom set |

#### Game Loop
**Test location:** `tests/climateGame/teacher.spec.ts`  
**Related Issue**: N/A

| Status | ID | Test | Purpose |
| --- | --- | --- | --- |
| ✅ | `CG-GL-01` | At least one round was played | Verifies game loop executes |
| ✅ | `CG-GL-02` | Game must end within MAX_ROUNDS | Verifies game termination |
| ✅ | `CG-GL-03` | All students see end-game screen with score | Verifies end state delivery |
| ✅ | `CG-GL-04` | Score order: PERFECT > CAUTIOUS > FAILING | Verifies scoring logic correctness |

---

## Running Tests
```bash
# Run the full comparison suite across two environments (see Process: Delta Setup & Usage)
pdelta delta.config.klimaathelpdesk.json

# Run a specific test file using local Playwright settings
npx playwright test tests/website/consumer/homepage.spec.ts
```
---

## Adding New Tests
For the full workflow for writing and adding new tests, see [Process - Delta Setup & Usage](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage).

### Test ID naming convention
Test IDs are made up of three parts. Generally speaking, test IDs use the following naming convention:
1. **Category (1 letter)**: `C` (Consumer), `A` (Admin) and `I` (Infrastructure).
2. **Page (3 letters)**: Abbreviation based on the pagename (eg: `HOM` for Homepage)
3. **Tracking number (2 numbers)**: Incrementally starts at `01`.

Putting all the parts together in the order `part1-part2-part3` gives you the full ID
> Example: `A-COM-02` stands for Category: Admin - Page: Content Management - Second test in the testset

---

## Test Architecture
For test structure, the `collectData` contract, and the full workflow for writing new tests, see [Process: Delta Setup & Usage](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage).