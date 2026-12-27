# 06 --- .NET Web API Integration

## Goal

Reuse the existing separate .NET Web API and preserve its contracts.

## Inventory each endpoint

Record: - HTTP method and route. - Feature and UI consumers. -
Request/response schema and source of truth (OpenAPI, DTO,
controller). - Authentication scheme, audience, scopes, roles,
policies. - Validation and error response format. -
Pagination/filter/sort conventions. - File upload/download behavior. -
Timeout, retry, concurrency, idempotency expectations. -
Deprecation/versioning status.

## API client design

Create one shared transport layer responsible for: - Base URL and
environment configuration. - Correlation/request headers. - Access-token
acquisition through the auth abstraction. - JSON
serialization/deserialization. - Consistent error normalization. -
Abort/cancellation support. - Timeout policy where appropriate. - Safe
logging without tokens or sensitive payloads.

Feature API modules should expose typed functions, for example:
`customersApi.list(filters)`, `customersApi.getById(id)`,
`customersApi.update(id, payload)`. These names are illustrative; follow
actual API contracts.

## Contract safety

-   Prefer OpenAPI-generated types/client if the API publishes a
    reliable schema and the team supports generation.
-   Otherwise define TypeScript types from verified .NET DTOs.
-   Do not infer a response shape from a single example.
-   Preserve nullability, enum values, date/time formats, numeric
    precision, and error semantics.
-   Do not silently change API payloads to match frontend convenience.
-   Coordinate any required backend change as a separate approved work
    item.

## Data-fetching behavior

Use the selected server-state library consistently for caching,
invalidation, retries, and loading/error states. Do not cache sensitive
data longer than policy allows. Invalidate affected queries after
mutations.

## File operations

Explicitly test content type, file names, size limits, progress,
cancellation, download authorization, and browser behavior. Do not
assume JSON-only transport.

## Error mapping

Define a typed error model for validation, unauthenticated, forbidden,
not found, conflict, rate-limited, server, network, and unknown
failures. Display safe user messages; retain diagnostic correlation IDs
where available.
