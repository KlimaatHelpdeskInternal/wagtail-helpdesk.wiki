# Overview
This catalogue documents all automated tests for klimaathelpdesk.org found in the [Klimaathelpdesk-e2e-tests](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests) repository

---
# Test Catalogue

## Consumer Tests
Tests that test views, data and functionality that a consumer would interact with.

### Homepage
(`tests/consumer/homepage.spec.ts`)
| Test | Purpose | Status |
|------|---------|--------|
| Should display 10 articles | Verifies database connection | Test created |
| Should be in Dutch language | Verifies translation system | Test created |
| Should show "Stel je vraag" button | Verifies CTA visibility | Test created |
| "Werken bij" button in footer should navigate to /vacatures/ | Verifies footer link | Test created |

**POM**: `pages/Homepage.ts`  
**Related Issue**: [#2](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/2)

### Experts Page
(`tests/consumer/experts.spec.ts`)
| Test | Purpose | Status |
|------|---------|--------|
| Should display all experts | Verifies expert data retrieval | Test not yet created |
| Expert photos should be visible | Verifies image hosting | Test not yet created |
| "Bekijk vragen van..." links should link to filtered questions answered by expert | Verifies navigation | Test not yet created |
| LinkedIn URLs should be valid | Verifies external links | Test not yet created |

**POM**: `pages/ExpertsPage.ts` (not yet created)  
**Related Issue**: [#5](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/5)

### Klimaatlessnacks Page
(`tests/consumer/klimaatlessnacks.spec.ts`)
| Test | Purpose | Status |
|------|---------|--------|
| Should navigate to `/klimaatlessnacks/` > "aardrijkskunde" page > "Globalisering & Duurzaam Voedsel" page | Verifies page accessibility | Test not yet created |
| Should download `AK-V-6-1-Globalisering.pdf` | Verifies document download functionality | Test not yet created |

**POM**: `pages/KlimaatlessnacksPage.ts` (not yet created)  
**Related Issue**: [#6](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/6)

---

## Admin Tests
Tests that test views, data and functionality that an admin or editor would interact with.
### Admin Login
(`tests/admin/login.spec.ts`)
| Test | Purpose | Status |
|------|---------|--------|
| Should navigate to /admin/ | Verifies admin URL accessibility | Test not yet created |
| Should successfully log in | Verifies authentication system | Test not yet created |
| Should land on admin dashboard after login | Verifies post-login redirect | Test not yet created |

**POM**: `pages/AdminLogin.ts` (not yet created)  
**Related Issue**: [#8](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/8)

### Admin Dashboard
(`tests/admin/dashboard.spec.ts`)
| Test | Purpose | Status |
|------|---------|--------|
| Should display filled "laatste wijzigingen" table | Verifies dashboard data retrieval from database | Test not yet created |

**POM**: `pages/AdminDashboard.ts` (not yet created)  
**Related Issue**: [#9](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/9)

### Admin Content Management
(`tests/admin/content.spec.ts`)
*Strategy: Non-destructive testing to prevent pollution of production database.*

| Test | Purpose | Status |
|------|---------|--------|
| Should update an existing "Concept" article | Verifies DB Write permissions (Safe Mode) | Test not yet created |
| Should upload and delete a PDF document | Verifies S3 Storage Write permissions (Docs) | Test not yet created |
| Should upload and delete an Image | Verifies S3 Storage Write permissions (Images) | Test not yet created |

**POM**: `pages/AdminEditor.ts` (not yet created)  
**Related Issue**: [#3](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/3) & [#12](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/12)

---

## Infrastructure Tests
Tests that test the overall connection of critical infrastructure.

### Site-wide Assets
(`tests/infrastructure/assets.spec.ts`)
| Test | Purpose | Status |
|------|---------|--------|
| Stylesheet should load correctly | Verifies CSS delivery | Test not yet created |
| Fonts should load correctly | Verifies font hosting | Test not yet created |
| Favicon should return HTTP 200 | Verifies static asset configuration | Test not yet created |
| All dependencies should return HTTP 2xx | Verifies CDN/external resources | Test not yet created |
| JavaScript should execute correctly | Verifies client-side functionality | Test not yet created |

**POM**: N/A  
**Related Issue**: [#7](https://github.com/KlimaatHelpdeskInternal/klimaathelpdesk-e2e-tests/issues/7)

---

# Running Tests

```bash
# Run all tests
delta

# Run specific test file
npx playwright test tests/consumer/homepage.spec.ts

# Run with custom config
delta /path/to/custom-config.json
```

---

# Adding New Tests

1. Create GitHub ticket with acceptance criteria
2. Create branch from ticket
3. Create POM file in `pages/` if needed
4. Create test file in appropriate `tests/` subfolder
5. Run tests locally to verify they work
6. Update this wiki catalogue with test details
7. Create a pull request for your branch for code review
8. After merge, update ticket status to "completed"

---

# Test Status Legend
- **Test created** - Test is implemented and working
- **Test not yet created** - Ticket exists but implementation pending
- **Work in progress** - Currently being developed
- **Failing** - Test exists but currently failing