---
description: Design, implement, or troubleshoot Azure AD B2C
  authentication and authorization for the React SPA. Use whenever
  changing MSAL, B2C policies, app registrations, API scopes, protected
  routes, or token handling.
name: azure-b2c-migration
---

# Azure AD B2C React SPA

1.  Read `migration-docs/05-AUTHENTICATION-AUTHORIZATION.md` and
    `20-auth-security` rule.
2.  Inspect current Razor OIDC/cookie setup and API token validation
    without exposing secrets.
3.  Retrieve current official Microsoft guidance through Microsoft Learn
    MCP. Discover exact tools; do not guess.
4.  Verify B2C tenant, user flow/custom policy, SPA registration,
    redirect/logout URIs, API scopes/audience, claims, and environment
    settings with the identity owner.
5.  Evaluate MSAL Browser + MSAL React using Authorization Code Flow
    with PKCE for the SPA.
6.  Never put a client secret in browser code; never hand-roll token
    refresh.
7.  Centralize account, login/logout, silent token acquisition,
    interactive fallback, and API scope handling.
8.  Keep backend authorization authoritative; route guards are UX only.
9.  Test sign-in, sign-out, deep links, silent acquisition,
    interaction-required errors, 401/403, roles, multi-tab behavior if
    required, and Razor coexistence.
10. Document configuration that requires portal or identity-owner
    action. Do not claim production readiness until verified.
