# 08 --- Testing and Validation Strategy

## Test layers

1.  Static checks: formatting, lint, TypeScript typecheck,
    dependency/security scanning.
2.  Unit tests: pure functions, mapping, validation, permission helpers.
3.  Component tests: forms, dialogs, tables, menus, loading/error
    states, keyboard behavior.
4.  API integration tests: contract compatibility against a test
    API/environment.
5.  End-to-end tests: real user journeys with Playwright.
6.  Visual regression: screenshots for stable pages/states/viewports.
7.  Accessibility: automated checks plus manual keyboard/screen-reader
    review for critical journeys.
8.  Security tests: auth, token handling, route access, API
    authorization, headers, CSP, CSRF where relevant.

## Playwright approach

-   Use a dedicated non-production environment and synthetic test data.
-   Prefer stable data-testid or accessible role/name selectors; avoid
    brittle CSS/XPath selectors.
-   Keep test credentials in approved secret storage, not repository
    files.
-   Reuse authenticated browser state only through a reviewed secure
    test setup.
-   Do not bypass B2C in a way that means the production auth flow is
    never tested.
-   Separate tests for identity-provider behavior from most feature UI
    tests when appropriate, but retain a small set of true end-to-end
    auth journeys.

## Parity matrix

For each migrated route compare: - Initial render. - Loading. - Empty. -
Validation errors. - API errors. - Success. - Unauthorized/forbidden. -
Dialog/menu/dropdown open. - Pagination/filter/sort. - Responsive
layouts. - Keyboard/focus behavior.

## Razor vs React comparison

Run equivalent workflows in both applications using equivalent test data
and roles. Compare outcomes, API payloads, validation messages,
navigation, and screenshots. Differences must be classified as: -
Required parity. - Approved design-system modernization. - Approved
behavior change. - Defect.

## CI quality gate

Use the scripts actually defined in package.json and the .NET solution.
A feature should not be marked done if required tests are skipped or
failing. Record flaky tests separately; do not hide them by disabling
assertions.

## Evidence

For each feature store test run/build reference, environment, commit,
browser/version, viewport, screenshots, failures, and approval. Avoid
storing personal data or tokens in artifacts.
