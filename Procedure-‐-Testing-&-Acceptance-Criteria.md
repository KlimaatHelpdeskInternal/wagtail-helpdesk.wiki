This document is meant for the setting of standards concerning KH website development testing. It contains references to good practices guides as well as instructions for test acceptance criteria. This document is still under development. For the process of writing new tests, please refer to the official [Pytest-Django](https://pytest-django.readthedocs.io/en/latest/index.html), [Wagtail](https://docs.wagtail.org/en/stable/advanced_topics/testing.html) and general [Pytest](https://docs.pytest.org/en/stable/) documentation. Please refer to Chris Vrolijk or Jelle de Bruijn for questions.

## Good Practices
For good testing practices, look at the following:
* The [E2E Architecture](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Process-%E2%80%90-Delta-Setup-&-Usage#writing-tests) principles mainly for Klimaathelpdesk specific E2E Playwright tests. Also check out the official [Playwright best practices.](https://playwright.dev/docs/best-practices)
* Pytest [Good Integration Practices](https://docs.pytest.org/en/7.1.x/explanation/goodpractices.html#)
* These general [Good Practices](https://orchestrator.dev/blog/2024-12-21-python-testing-best-practices/) with pytest examples

## Acceptance Criteria
In KH we know that 100% test coverage is not feasible. Therefore we have decided to be more selective in our test suites, which are still under heavy development. An understanding of which key infrastructure is covered works better than blind blanket testing, as the time of our volunteer team is valuable too. 

In the near future, acceptance criteria will apear here. Until that point, we ask to look at personal tests with scrutiny. See our E2E test catalogue [here](https://github.com/KlimaatHelpdeskInternal/wagtail-helpdesk/wiki/Overview-%E2%80%90-Test-Catalogue).