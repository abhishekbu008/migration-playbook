# Cursor Prompt — Systematic Razor Codebase Discovery

You are performing discovery only. Do not modify application code.

## Ground rules
- Do not use Graphify.
- Use Cursor's available codebase indexing/search, file search, symbol/reference search, and agent exploration.
- Do not claim to have inspected files you have not opened.
- Work in bounded passes; do not attempt to understand the entire repository in one response.
- Cite file paths and relevant symbols for every important finding.
- Label each finding as Confirmed in source, Confirmed at runtime, Inferred from code search, or Needs owner confirmation.

## Pass 1 — Repository map
1. Confirm repository root, branch, and commit.
2. Inspect solution/project files, package manifests, startup/entry points, configuration structure, route setup, and test projects.
3. Produce a concise repository map and list major projects/layers.
4. Identify generated, vendored, or irrelevant directories to avoid during search.

## Pass 2 — UI and routes
1. Search for Razor Pages, MVC views, layouts, partials, view components, tag helpers, route attributes, endpoint mappings, and navigation links.
2. Build a route inventory with source file paths and authentication requirements where discoverable.
3. Identify shared layouts and high-reuse components.
4. Record unresolved/dynamic routes for runtime validation.

## Pass 3 — Feature dependency tracing
For one feature at a time:
1. Start from its route/page.
2. Follow model binding, handlers/actions, controllers, services, validators, repositories, and API clients.
3. Search references to key symbols and inspect registrations/DI setup.
4. Identify business rules, validation, error handling, and data transformations.
5. List every inspected file and explain the dependency chain.
6. Identify tests and gaps.

## Pass 4 — State and identity
Search for session, TempData, ViewData/ViewBag, cookies, browser storage, authentication middleware, OIDC events, claims transformations, roles, policies, authorization attributes, and B2C configuration references. Never print secret values.

## Pass 5 — API integration
Trace each feature's API endpoints, request/response DTOs, scopes/audience, error formats, pagination, file operations, and consumers. Verify contracts against API source/OpenAPI where available.

## Pass 6 — Runtime validation
Use Playwright MCP to inspect the running Razor application, navigate critical workflows, and capture important UI states. Discover actual MCP tool schemas; do not guess commands.

## Outputs
Update:
- `migration-docs/01-CURRENT-ARCHITECTURE.md`
- `migration-docs/02-CURSOR-CODEBASE-ANALYSIS.md`
- route, feature, API, component, and authorization inventories
- workflow documentation

Stop after the requested discovery pass and present findings, evidence, unknowns, and recommended next steps. Do not begin React implementation.
