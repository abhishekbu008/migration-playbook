---
name: cursor-codebase-analysis
description: Systematically explore an ASP.NET Core Razor codebase using Cursor's native indexing, semantic search, symbol/reference navigation, source inspection, and staged agent analysis. Use before migration planning or when tracing a feature.
---

# Cursor-Native Razor Codebase Analysis

## Principles
- Do not use Graphify.
- Analyze one bounded area or feature at a time.
- Use code search and symbol/reference navigation, then open the actual source.
- List inspected file paths and relevant symbols.
- Separate source-confirmed facts from inferences and runtime observations.
- Never infer secrets or print secret values.

## Workflow
1. Confirm repository root, branch, and commit.
2. Inspect solution/project files, startup, dependency registration, route configuration, package manifests, and tests.
3. Search Razor Pages, MVC views, layouts, partials, view components, controllers, handlers, services, validators, API clients, and navigation.
4. Trace a selected feature from route to UI handler/controller, service, API/data layer, validation, and tests.
5. Search state dependencies: Session, TempData, ViewData, cookies, local/session storage, and server-side state.
6. Search authentication and authorization: middleware, OIDC configuration, B2C policy references, claims, roles, policies, and authorization attributes.
7. Use Playwright MCP to verify important runtime journeys and states.
8. Document findings with file paths, symbols, confidence labels, and unresolved questions.
9. Update migration inventories and stop for review before implementation.

## Output format
- Scope and commit.
- Files inspected.
- Route and workflow summary.
- Dependency chain with source evidence.
- API contracts and auth requirements.
- Shared UI dependencies.
- State/business rules.
- Tests and coverage gaps.
- Unknowns and owner questions.
- Recommended next bounded task.
