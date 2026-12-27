# 07 --- Feature-by-Feature Migration Playbook

## Migration unit

Prefer a vertical slice: route(s) + UI + client-side behavior + API
integration + authorization UX + tests + deployment routing. Avoid
migrating all models first, then all services, then all pages without a
working slice.

## Step 1: Select and bound the feature

-   Identify exact Razor routes and user journeys.
-   Identify business owner, user groups, traffic, complexity,
    dependencies, and risk.
-   Decide whether this feature is suitable as a pilot.
-   Define in-scope and out-of-scope behavior.

## Step 2: Analyze legacy implementation

Use Cursor codebase analysis to trace: - Razor pages/views/partials/layouts. -
Controllers/services/validators. - API endpoints and DTOs. -
Session/TempData/cookies/client storage. - Authorization rules and
claims. - Client-side scripts and third-party libraries. - Tests and
runtime-only behavior.

Read source code and run the feature in Razor. Capture screenshots for
key states.

## Step 3: Create behavior specification

For each journey record: - Entry route and preconditions. - User
actions. - UI state transitions. - API calls and payloads. - Validation
rules. - Success/error outcomes. - Permission requirements. -
Empty/loading states. - Navigation and return URLs. - Responsive and
accessibility expectations.

## Step 4: Map UI to Nexus

-   Inspect package exports and version.
-   Consult Nexus docs/context MCP.
-   Map every UI element to a Nexus component.
-   Record custom component gaps with evidence and rationale.
-   Do not start custom implementation until the gap is confirmed.

## Step 5: Plan implementation

List files to add/change, API modules, hooks, route changes, component
mappings, state strategy, test cases, and deployment impact. Identify
any backend work separately.

## Step 6: Implement

-   Follow feature folder conventions.
-   Keep API calls out of presentational components.
-   Reuse shared shell and Nexus components.
-   Preserve existing business rules and API payloads.
-   Add loading, empty, error, success, and unauthorized states.
-   Avoid unrelated refactors.
-   Keep the feature behind a route/feature flag if the cutover design
    requires it.

## Step 7: Validate

-   Unit/component tests for behavior.
-   Playwright journey tests.
-   Compare Razor and React screenshots at agreed viewports.
-   Test direct URL, refresh, back/forward, and route transitions.
-   Test roles/permissions and API failures.
-   Run accessibility checks.
-   Verify console and network errors.

## Step 8: Review and cut over

-   Review code diff and test evidence.
-   Confirm owner acceptance.
-   Update route ownership table.
-   Deploy React route while preserving rollback to Razor.
-   Monitor errors and user feedback.
-   Roll back route mapping if release criteria fail.

## Step 9: Close the feature

Update tracker, component registry, API inventory, decision log, known
gaps, test evidence, and operational notes.

## Feature completion checklist

-   [ ] Scope and route list approved.
-   [ ] Graph/source analysis complete.
-   [ ] User journeys documented.
-   [ ] API contracts verified.
-   [ ] Authorization documented.
-   [ ] Nexus mapping approved.
-   [ ] Custom components justified and tested.
-   [ ] Implementation complete.
-   [ ] Unit/component tests pass.
-   [ ] Playwright journeys pass.
-   [ ] Visual comparison reviewed.
-   [ ] Accessibility reviewed.
-   [ ] Deep links and refresh pass.
-   [ ] Owner accepts behavior.
-   [ ] Route cutover and rollback tested.
-   [ ] Migration tracker updated.
