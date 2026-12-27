# Cursor Prompt --- Azure AD B2C SPA Authentication

Treat this as a security-sensitive task.

1.  Read migration-docs/05-AUTHENTICATION-AUTHORIZATION.md.
2.  Inspect current Razor OIDC/cookie configuration, API token
    validation, existing app registrations/configuration references, and
    authorization policies. Never print secrets.
3.  Use Microsoft Learn MCP to retrieve current official guidance for
    MSAL Browser/React and the exact Azure AD B2C flow/policy scenario.
    Discover MCP tools and schemas; do not guess.
4.  List required identity-owner inputs: tenant/policy, SPA client ID,
    redirect/logout URIs, API scopes/audience, claims, roles, and
    environments.
5.  Propose SPA registration and token flow. Do not reuse a confidential
    client secret in browser code.
6.  Implement centralized MSAL provider/auth service and protected route
    behavior only after configuration is verified.
7.  Integrate API token acquisition through the shared API client.
8.  Test login, logout, silent token acquisition, interaction-required
    handling, deep links, 401/403, roles, and coexistence with Razor.
9.  Report configuration still requiring portal/identity-owner action.
    Do not claim auth is production-ready while required environment
    settings are unverified.
