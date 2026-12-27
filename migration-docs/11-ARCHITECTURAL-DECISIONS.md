# 11 --- Architectural Decision Log

Record decisions with context, options, decision, consequences, owner,
and date. Do not silently convert assumptions into standards.

## ADR-001 --- Preserve the separate .NET Web API

-   Status: Accepted
-   Decision: React replaces the Razor frontend; existing separate .NET
    Web API remains the backend.
-   Rationale: Reduce migration scope and preserve existing business
    logic/API contracts.
-   Consequences: React needs a typed API integration layer; backend
    changes are separate work items.

## ADR-002 --- Same-origin hosting

-   Status: Accepted as target direction; implementation details pending
    infrastructure review.
-   Decision: Serve Razor and React under the same public origin during
    gradual migration.
-   Consequences: Define route ownership, reverse-proxy behavior, SPA
    fallback, cookies, B2C redirects, CSP, and rollback carefully.

## ADR-003 --- Gradual feature-by-feature migration

-   Status: Accepted
-   Decision: Keep Razor operational while selected routes/features move
    to React.
-   Consequences: Dual frontend operations and route mapping are
    required until migration completes.

## ADR-004 --- Nexus is the UI source of truth

-   Status: Accepted
-   Decision: Prefer the Nexus React package; use Nexus repository/docs
    for authoritative usage; create custom React components only for
    verified gaps.
-   Consequences: Maintain component mapping and custom component gap
    register.

## ADR-005 --- Azure AD B2C continuity

-   Status: Accepted as identity-platform direction; SPA registration
    and flow details pending verification.
-   Decision: Retain existing B2C tenant and required flows. Evaluate
    MSAL React/Browser SPA integration.
-   Consequences: Validate app registrations, redirect URIs, scopes,
    claims, API token validation, logout, and coexistence with Razor
    auth.

## Pending decisions

-   React build tool and hosting artifact strategy.
-   Router and route ownership convention.
-   Server-state/data-fetching library.
-   Form and schema validation libraries.
-   Test framework and CI commands.
-   API client generation strategy.
-   Feature flag/routing mechanism.
-   Logging/telemetry standards.
-   Exact B2C SPA registration and authority configuration.
