# 04 --- Target React Architecture

## Recommended baseline

Use React + TypeScript. Vite is a reasonable SPA build option unless
platform standards require another build system. Confirm versions
against Nexus peer dependencies and organization standards before
scaffolding.

Suggested choices to evaluate: - Routing: React Router. - Server state:
TanStack Query or the organization's existing standard. - Forms: React
Hook Form with the validation library already used by the organization
(Zod is one option). - Unit/component tests: Vitest + React Testing
Library, if compatible with the chosen build. - E2E: Playwright. -
Authentication: MSAL Browser + MSAL React, subject to B2C configuration
review.

Do not add libraries just because they appear in this list. Record
decisions and keep dependencies minimal.

## Suggested structure

``` text
react-app/
  src/
    app/
      App.tsx
      router.tsx
      providers.tsx
      layouts/
      error/
    auth/
      msalConfig.ts
      AuthProvider.tsx
      ProtectedRoute.tsx
      permissions.ts
    components/
      nexus/
      custom/
    features/
      feature-a/
        api/
        components/
        hooks/
        pages/
        schemas/
        types/
    services/
      apiClient.ts
      errors.ts
    hooks/
    types/
    utils/
    styles/
  tests/
    e2e/
    visual/
```

## Layer responsibilities

-   `app`: application composition, router, providers, shell, global
    error boundaries.
-   `auth`: identity integration, token acquisition, route-level UX
    guards, permission presentation.
-   `features`: feature pages, feature components, feature API
    functions, schemas and types.
-   `services`: shared API transport, error normalization, telemetry
    adapters.
-   `components/nexus`: thin wrappers around Nexus only where useful.
-   `components/custom`: approved missing components.
-   `utils`: pure reusable functions, not business logic copied from
    backend.

## Data flow

Page/component → feature hook/query → feature API function → shared API
client → .NET Web API. Keep request/response types close to the feature
or generated from the API contract where possible.

## State policy

-   Server state belongs in the data-fetching/cache layer.
-   Ephemeral UI state belongs near the component.
-   URL state should represent shareable navigation/filter/pagination
    state where appropriate.
-   Do not recreate Razor TempData/session behavior without identifying
    its purpose and lifetime.
-   Avoid introducing a global state library until a real cross-feature
    requirement is demonstrated.

## Error/loading policy

Standardize: - Initial loading. - Background refresh. - Empty results. -
Validation errors. - API/network errors. - 401/403 behavior. - Retryable
versus non-retryable failures. - Correlation/request IDs where
available.

## Quality gates

Typecheck, lint, unit/component tests, build, accessibility checks, and
Playwright journeys must run in CI. Use repository scripts rather than
inventing command names.
