# 09 --- Same-Origin Deployment and Gradual Cutover

## Objective

Serve Razor and React under the same public origin while moving route
ownership gradually.

## Recommended conceptual routing

The public host/reverse proxy routes: - Existing Razor-owned paths →
Razor application. - React-owned paths → React static assets and SPA
entry point. - API paths → existing .NET Web API. - B2C
callback/redirect paths → the application/identity flow that owns
them. - Static assets → correct application asset origin/path.

Do not implement a catch-all SPA fallback before defining route
ownership. A broad fallback can break API endpoints, Razor routes,
authentication callbacks, downloads, and static assets.

## Route ownership registry

Maintain: \| Public path/pattern \| Owner \| Cutover status \| Fallback
\| Rollback \| \|---\|---\|---\|---\|---\| \| /example/\* \| Razor or
React \| Planned/Live \| Defined \| Defined \| \| /api/\* \| .NET API \|
Existing \| API 404/handler \| Existing \| \| /assets/\* \| Explicit
owner \| Defined \| 404 \| Defined \|

Use actual application paths; examples are placeholders.

## Same-origin benefits and caveats

Potential benefits: - Fewer browser-origin boundaries. - Simplified
relative API URLs where appropriate. - Potentially simpler CORS
configuration.

Still validate: - Cookie scope and SameSite/Secure/HttpOnly
attributes. - CSRF protections for cookie-authenticated endpoints. -
Bearer token audience and scopes. - Proxy forwarding headers and path
base. - CSP and security headers. - B2C redirect URIs. - Cache headers
and static asset versioning. - Download/upload streaming. -
WebSocket/SignalR paths if used.

## Deployment stages

1.  Deploy React shell to an internal/non-user route or test
    environment.
2.  Verify health, assets, auth, API connectivity, telemetry, and deep
    links.
3.  Move one low-risk route or pilot feature to React.
4.  Monitor error rate, auth failures, API failures, performance, and
    support feedback.
5.  Expand route cohort.
6.  Keep route rollback to Razor available until acceptance window ends.
7.  Remove legacy frontend only after dependency and route audits.

## Rollback plan

-   Keep the last known-good Razor deployment available.
-   Keep route configuration versioned and reversible.
-   Define who can switch route ownership and how quickly.
-   Verify session behavior when moving a user between frontends.
-   Document whether a user may need to sign in again after rollback.
-   Test rollback in a pre-production environment.

## Release gates

No route cutover without owner acceptance, passing Playwright tests,
route refresh/deep-link verification, auth/API validation, monitoring,
and a tested rollback.
