# 00 --- Migration Master Plan

## 1. Objective

Replace the ASP.NET Core Razor frontend with a React + TypeScript
frontend while preserving the separate .NET Web API, existing business
behavior, Azure AD B2C tenant, user journeys, public routes where
required, and operational continuity.

## 2. Confirmed decisions

  -----------------------------------------------------------------------
  Topic                               Decision
  ----------------------------------- -----------------------------------
  Backend                             Separate .NET Web API remains

  Frontend                            React + TypeScript

  Hosting                             Same public origin/domain

  Cutover                             Gradual, route/feature by
                                      route/feature

  UI                                  Nexus Design System npm package

  Missing UI                          Custom React component only after
                                      checking package and source
                                      repository

  Identity                            Existing Azure AD B2C tenant and
                                      flows

  Discovery                           Cursor codebase analysis

  Documentation                       Nexus context MCP and Microsoft
                                      Learn MCP

  Browser validation                  Playwright MCP

  IDE/agent                           Cursor
  -----------------------------------------------------------------------

## 3. Guiding principles

1.  Preserve behavior before improving behavior.
2.  Reuse the backend; do not duplicate business logic in React.
3.  Treat Nexus as the UI source of truth.
4.  Migrate vertical slices, not disconnected layers across the whole
    application.
5.  Keep Razor available until each route is cut over and validated.
6.  Make every migration decision traceable.
7.  Test real user journeys, not only isolated page rendering.
8.  Security and accessibility are release requirements.

## 4. Phases and exit gates

### Phase 0 --- Workspace and baseline

-   Confirm repository paths, branches, build commands, environments,
    owners, and deployment topology.
-   Capture current app version, route list, representative screenshots,
    and test-account availability.
-   Establish migration branch strategy and protected environments.
-   Exit: repositories build; baseline app can be run; ownership and
    environments documented.

### Phase 1 --- Razor discovery

-   Run Cursor codebase analysis over Razor application.
-   Inventory routes, pages, layouts, partials, controllers/services,
    APIs, state, validations, permissions, scripts, integrations, and
    workflows.
-   Inspect critical workflows in the running app.
-   Exit: inventory reviewed by application owner; unknowns and
    runtime-only behavior recorded.

### Phase 2 --- Nexus discovery

-   Inspect npm package exports, types, peer dependencies, themes,
    styles, tokens, examples, and accessibility.
-   Inspect source repository and internal documentation.
-   Produce component mapping and gap register.
-   Exit: approved Nexus usage guide and custom component criteria.

### Phase 3 --- Target architecture

-   Agree React build/runtime, routing, data-fetching, form, validation,
    testing, logging, and error-handling choices.
-   Define route ownership and same-origin reverse-proxy rules.
-   Define auth/token model with security owner.
-   Exit: architecture decision records approved; React shell builds and
    deploys to a non-production path.

### Phase 4 --- Authentication and API foundation

-   Configure SPA app registration/redirects/scopes as required.
-   Implement MSAL integration, protected routes, API token acquisition,
    API client, error handling.
-   Validate backend token validation and authorization.
-   Exit: auth and API smoke tests pass in target environment.

### Phase 5 --- Shared shell and design primitives

-   Implement app shell, navigation, page layout, error boundary,
    loading/empty states, telemetry hooks, and shared form/table/dialog
    wrappers where justified.
-   Exit: shell is usable and conforms to Nexus.

### Phase 6 --- Feature migration

For each feature: analyze → map → plan → implement → test → compare →
document → approve cutover. - Prioritize by business value,
dependencies, complexity, risk, and user traffic. - Exit:
feature-specific acceptance criteria pass.

### Phase 7 --- Gradual cutover

-   Route selected paths to React; leave remaining paths in Razor.
-   Monitor errors, API latency, auth failures, and user feedback.
-   Maintain rollback path.
-   Exit: agreed route cohort stable; rollback tested.

### Phase 8 --- Decommission

-   Remove legacy code only after all routes, jobs, integrations, and
    operational dependencies are proven unused.
-   Retain rollback artifacts for agreed period.
-   Exit: formal sign-off and removal plan approved.

## 5. Prioritization model

Score each feature 1--5 for business value, user traffic, dependency
readiness, complexity, and risk. Do not automatically migrate the
easiest feature first if it is not representative. A good pilot is
bounded, used by real users, has stable APIs, and exercises common Nexus
patterns without being the highest-risk workflow.

## 6. Required artifacts

See sibling documents `01` through `11`, prompts, and skills. Keep the
tracker current and record unresolved questions explicitly.

## 7. Risks to manage

-   Undocumented server-rendered behavior.
-   Differences between cookie-based Razor auth and SPA token auth.
-   B2C policy/claim differences.
-   Same-origin proxy fallback routing errors.
-   Nexus package gaps or version mismatch.
-   API assumptions and inconsistent error contracts.
-   Visual regression across breakpoints.
-   Dual-app operational complexity during cutover.
-   Accessibility regressions.
-   Test accounts or test data that do not represent production roles.

## 8. Definition of migration success

All in-scope routes and user journeys run in React; APIs and backend
rules remain stable; B2C sign-in and authorization work; Nexus
compliance is demonstrated; accessibility and automated tests meet
agreed thresholds; monitoring and rollback work; legacy frontend can be
safely retired.
