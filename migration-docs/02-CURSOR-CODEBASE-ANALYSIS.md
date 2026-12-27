# 02 — Cursor-Native Codebase Analysis Procedure

## Goal
Use Cursor's built-in codebase understanding and agent workflows to map the Razor application without Graphify or a separate graph-generation dependency.

## Core method
Use staged, evidence-based exploration:
1. Repository map.
2. Route and UI inventory.
3. Feature-by-feature dependency tracing.
4. API and DTO tracing.
5. Authentication, authorization, and state tracing.
6. Runtime validation with Playwright.
7. Persisted documentation and owner review.

## Cursor capabilities to use
- Codebase indexing and semantic search.
- Exact text search for routes, action names, service names, config keys, claims, policies, and API paths.
- Symbol and reference navigation.
- Open definition and find references.
- Agent exploration with a bounded scope and explicit output requirements.
- Terminal/build/test commands where approved.
- Playwright MCP for actual runtime workflows.

The exact availability and labels of Cursor features depend on the installed Cursor version and workspace settings. Use the features available in the work environment; do not assume a specific UI label or command.

## Analysis questions
1. Which routes/pages are entry points?
2. Which layouts and partials are shared?
3. Which services/controllers are used by each page?
4. Which API endpoints are called by each feature?
5. Which business rules or validators influence a workflow?
6. Which components have the widest reuse?
7. Which features depend on session, TempData, server-side state, or cookies?
8. Where are auth and permission checks applied?
9. Which code paths are not covered by tests?
10. What is the impact of changing a shared component/service?

## Evidence discipline
For each finding, include:
- File path and relevant symbol/section.
- What the source demonstrates.
- Whether runtime verification was performed.
- Confidence and remaining unknowns.

Use these labels:
- Confirmed in source.
- Confirmed at runtime.
- Inferred from code search.
- Needs owner confirmation.

Do not claim that semantic search has found every dependency. Dynamic reflection, convention-based routing, runtime configuration, external services, generated code, and JavaScript behavior may require additional targeted inspection.

## Output
Maintain a repository overview, route inventory, feature reports, API inventory, component mapping, authorization matrix, and workflow documentation. Keep analysis bounded by feature and commit the findings to the migration knowledge base.
