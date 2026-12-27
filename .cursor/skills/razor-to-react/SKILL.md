---
description: Migrate one bounded Razor page, feature, or user journey to
  React while preserving existing .NET API contracts and business
  behavior. Use for feature implementation after analysis is approved.
name: razor-to-react
---

# Razor to React Feature Migration

## Preconditions

-   Feature analysis is complete and reviewed.
-   Target routes and API contracts are known.
-   Nexus mapping is available.
-   Auth/authorization requirements are documented.
-   Scope and acceptance criteria are bounded.

## Workflow

1.  Read AGENTS.md and relevant migration docs.
2.  Inspect the exact Razor source and existing React patterns.
3.  Reconfirm API request/response types and endpoint behavior.
4.  Use Nexus components; invoke `nexus-component-migration` for UI
    mapping/gaps.
5.  Implement feature page, components, hooks, schemas, types, and API
    functions in the agreed structure.
6.  Keep backend business logic in .NET.
7.  Use shared auth and API client; do not hand-roll token logic.
8.  Preserve route parameters, query strings, validation, and navigation
    outcomes.
9.  Implement loading, empty, error, success, and forbidden states.
10. Add unit/component tests and Playwright journey coverage.
11. Run typecheck, lint, tests, and build using actual package scripts.
12. Update migration tracker, route mapping, component mapping, and
    decision log.

## Constraints

-   Do not migrate unrelated features.
-   Do not change API contracts without explicit approval.
-   Do not use placeholder data as if it were production behavior.
-   Do not mark complete with failing or skipped required tests.
