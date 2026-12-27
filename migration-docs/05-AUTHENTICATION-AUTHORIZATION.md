# 05 --- Azure AD B2C Authentication and Authorization

## Objective

Retain the existing Azure AD B2C tenant, user flows/custom policies,
identity providers, and API security model while introducing a
browser-based React SPA.

## Critical distinction

The Razor app may use server-side OpenID Connect and an application
cookie, while a React SPA normally uses a public-client flow and obtains
API access tokens in the browser. Keeping the same B2C tenant does not
mean the React app should reuse the Razor app's confidential-client
secret or blindly copy its cookie configuration.

## Discovery before implementation

Record and have the identity owner verify: - Tenant/domain and
policy/user-flow names. - Sign-in/sign-up, password reset, profile edit,
MFA, invitation, and external identity-provider behavior. - Razor app
registration and API app registration. - Existing redirect and
post-logout URIs. - API Application ID URI/audience and delegated
scopes. - Required ID-token and access-token claims. - Roles, groups,
custom attributes, claims transformations. - Backend token validation
settings and accepted issuers/policies. - Existing logout/session
behavior and token lifetimes. - Development, test, staging, and
production configuration.

Do not copy secrets or sensitive tenant configuration into this
document.

## React SPA approach

Evaluate MSAL Browser + MSAL React using Authorization Code Flow with
PKCE for the SPA. Confirm current Microsoft guidance and B2C support for
the exact policy/authority configuration in use.

Usually, create a separate SPA app registration and configure its
platform as Single-page application. Keep the API registration and
exposed scopes if they remain appropriate. The exact registration model
must be confirmed with the identity owner.

## Configuration model

Use environment-specific, non-secret public configuration for: - B2C
authority/tenant and policy. - SPA client ID. - Redirect URI and
post-logout redirect URI. - API base URL. - API scopes.

Never put a client secret in React, `.env` files bundled into the
browser, source control, screenshots, or prompts. Browser environment
variables are public after build.

## Authentication abstraction

Centralize: - Login and logout. - Current account selection. - Silent
token acquisition and interactive fallback. - Access token acquisition
for a specific API scope. - Authentication state. - User profile/claims
mapping. - Permission display helpers.

Use MSAL's supported APIs and cache behavior. Do not hand-roll
refresh-token handling or persist raw tokens in custom browser storage.

## API authorization

-   Request access tokens for the API's actual scopes/audience.
-   Send bearer tokens only to the intended API origin.
-   Validate tokens on the API: signature, issuer, audience, expiry, and
    required scopes/roles/claims.
-   Backend authorization remains authoritative.
-   A React route guard improves UX but does not secure an API.
-   Handle 401 (authentication required/invalid token) separately from
    403 (authenticated but not authorized).

## Same-origin considerations

Same-origin hosting can simplify browser origin and CORS concerns, but
it does not eliminate the need to validate: - Reverse-proxy path
routing. - Cookie Path, Domain, Secure, HttpOnly, and SameSite
attributes where cookies are used. - B2C redirect and logout URIs. - API
audience and scopes. - CSRF protections for cookie-authenticated
endpoints. - Content Security Policy and allowed origins. - Whether the
API is same-origin or separately hosted.

Do not mix cookie and bearer-token assumptions. Document which mechanism
each endpoint accepts.

## Required test cases

-   New user/sign-in.
-   Existing user sign-in.
-   Password reset and profile edit if used.
-   MFA and external IdP if used.
-   Direct deep link while signed out.
-   Successful login returns to intended route.
-   Silent token acquisition.
-   Interaction-required/consent error.
-   Expired or revoked session.
-   Logout and post-logout navigation.
-   API 401 and 403.
-   User with each relevant role/permission.
-   Multiple tabs and account switching if supported.

## Rollout

Test in a non-production B2C policy/app registration configuration first
where possible. Coordinate redirect URI and scope changes with the
identity owner. Keep legacy Razor auth working during coexistence. Do
not remove old app registration settings until the Razor frontend is
retired and dependencies are verified.
