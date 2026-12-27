# 02 --- Graphify Analysis Procedure

## Goal

Use Graphify to accelerate understanding of the Razor codebase and
create a navigable map for feature migration.

## Before running

-   Ensure the graph is generated from the correct commit/branch.
-   Exclude generated folders, build outputs, packages, minified assets,
    secrets, and irrelevant vendored code where Graphify supports
    exclusions.
-   Confirm whether Graphify indexes Razor, C#, JavaScript/TypeScript,
    configuration, and tests.
-   Record the tool version, configuration, timestamp, and repository
    commit.

## Questions the graph must help answer

1.  Which routes/pages are entry points?
2.  Which layouts and partials are shared?
3.  Which services/controllers are used by each page?
4.  Which API endpoints are called by each feature?
5.  Which business rules or validators influence a workflow?
6.  Which components have the widest reuse?
7.  Which features depend on session, TempData, server-side state, or
    cookies?
8.  Where are auth and permission checks applied?
9.  Which code paths are poorly connected or not covered by tests?
10. What is the blast radius of changing a shared component/service?

## Suggested analysis sequence

A. Repository overview and graph coverage. B. Route/page nodes and
navigation relationships. C. Feature subgraphs. D. Shared
layout/component subgraphs. E. API/service dependencies. F.
Auth/authorization subgraphs. G. Test coverage and
orphaned/low-confidence areas.

## Per-feature graph report

For each feature record: - Entry routes. - Razor pages/views and
partials. - Shared layout/components. -
Controllers/services/repositories. - API endpoints and DTOs. -
Validators and business rules. - Auth claims/roles/policies. -
Session/cookie/client storage dependencies. - Existing tests. -
Upstream/downstream dependencies. - Confidence and unresolved questions.

## Important limitation

Graphify cannot reliably infer every runtime behavior, external
configuration, dynamically loaded script, database rule, or
identity-provider behavior. Use source inspection, API documentation,
runtime observation, logs, and owner confirmation to close gaps.

## Output

Save a concise overview, feature-specific reports, and the graph
artifact in the migration documentation area. Do not make the graph
artifact the only source of migration knowledge.
