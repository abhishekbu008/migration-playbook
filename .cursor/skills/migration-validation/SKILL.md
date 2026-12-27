---
description: Validate functional, visual, accessibility, authentication,
  and route parity between the legacy Razor application and the React
  replacement. Use before feature acceptance or route cutover.
name: migration-validation
---

# Migration Validation

1.  Read `migration-docs/08-TESTING-STRATEGY.md` and
    `09-DEPLOYMENT-CUTOVER.md`.
2.  Discover and use the connected Playwright MCP tools and their actual
    schemas.
3.  Run equivalent Razor and React workflows with equivalent synthetic
    test data.
4.  Verify route navigation, deep links, refresh, browser history,
    forms, validation, API payloads, success/error states, and
    permissions.
5.  Capture comparable screenshots at agreed viewports and states.
6.  Check console/network errors and accessibility/keyboard behavior.
7.  Test auth journeys in a controlled environment; never expose
    credentials or tokens.
8.  Verify route ownership and SPA fallback do not capture API,
    callback, static, or Razor paths.
9.  Classify differences and record defects/approved deviations.
10. Confirm rollback path and update tracker with test evidence before
    recommending cutover.
