# 01 --- Current Application Architecture Discovery

## Purpose

Create an evidence-based description of the current Razor application
before designing its React replacement.

## Discovery checklist

### Runtime and hosting

-   ASP.NET Core/.NET version, hosting model, deployment
    slots/environments.
-   Reverse proxy, ingress, IIS/Azure hosting, path base, custom
    domains, TLS termination.
-   Razor route conventions, endpoint routing, areas, localization,
    static assets.
-   Startup and middleware ordering.

### UI composition

-   Razor Pages, MVC views, layouts, partial views, view components, tag
    helpers.
-   Shared navigation, headers, footers, breadcrumbs, modals, tables,
    forms.
-   CSS frameworks, Sass, design tokens, icon libraries, JavaScript
    libraries.
-   Responsive behavior and accessibility patterns.

### Application behavior

-   Controllers, services, repositories, validators, mapping layers.
-   Client-side scripts and event handlers.
-   Session, TempData, ViewData, ViewBag, cookies, local/session
    storage.
-   Background tasks or server-side state that affects UI.
-   Feature flags and configuration.

### API boundary

-   Separate Web API base URLs and endpoint inventory.
-   Authentication scheme, token audience, scopes, CORS, error formats.
-   Pagination, filtering, sorting, file uploads/downloads, long-running
    operations.
-   Retry, timeout, concurrency, and idempotency behavior.

### Identity and authorization

-   B2C tenant, user flows/custom policies, app registrations.
-   Cookie/OIDC configuration in Razor.
-   Claims transformation, roles, policies, permission checks.
-   Login, logout, password reset, profile edit, invitation, MFA,
    external IdPs.

## Cursor codebase analysis workflow

1.  Discover the installed Cursor codebase analysis MCP/tool interface and its exact
    schema; do not guess commands.
2.  Confirm the correct repository root and supported file types.
3.  Generate the graph and save its output/version/configuration.
4.  Query high-centrality nodes, page-to-service dependencies,
    route-to-controller/API links, shared UI dependencies, and
    authentication paths.
5.  For each important feature, trace a complete user journey.
6.  Validate graph findings against source code and runtime browser
    behavior.
7.  Record discovery blind spots and manual findings.

## Required inventories

-   `route-inventory.csv`: route, HTTP method if relevant, page/view,
    owner, auth requirement, current status.
-   `feature-inventory.csv`: feature, routes, dependencies, API
    endpoints, complexity, risk, priority.
-   `api-inventory.csv`: method, path, purpose, auth scopes,
    request/response schema source, consumers.
-   `component-inventory.csv`: Razor component, usage locations,
    behavior, proposed React/Nexus mapping.
-   `workflow-inventory.md`: user journeys and state transitions.
-   `authorization-matrix.csv`: route/action, role/claim/policy, backend
    enforcement.

## Evidence standard

Label every finding as: - Confirmed in source. - Confirmed at runtime. -
Inferred from code search. - Needs owner confirmation.

Do not present inferred code relationships as confirmed runtime
behavior.

## Exit criteria

Application owner reviews route, API, workflow, and authorization
inventories; critical user journeys have been exercised; unknowns have
owners.
