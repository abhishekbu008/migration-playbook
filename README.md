# Razor to React Migration Playbook

This workspace contains the migration plan, architecture guidance,
reusable prompts, Cursor project instructions, and Agent Skills for
migrating an ASP.NET Core Razor frontend to React while retaining the
existing .NET Web API and Azure AD B2C.

## Decisions captured

-   Existing backend: separate .NET Web API.
-   React hosting: same public origin/domain as the existing
    application.
-   Migration: gradual, feature by feature; Razor remains operational
    during transition.
-   UI: Nexus Design System package is the preferred component source.
-   Authentication: retain the existing Azure AD B2C tenant and flows;
    implement browser SPA authentication using MSAL where appropriate.
-   Tooling: Graphify, Nexus documentation/context MCP, Microsoft Learn
    MCP, and Playwright MCP through Cursor.

## How to use this playbook

1.  Place `AGENTS.md` at the workspace root, or copy it to the root of
    the repository opened in Cursor.
2.  Copy `.cursor/` into the workspace root. Review the rule and skills
    before committing.
3.  Run the discovery prompts in `prompts/` in order. Do not start
    feature implementation until the inventory and architecture
    decisions are reviewed.
4.  Treat `migration-docs/` as the project knowledge base. Update it as
    findings are confirmed.
5.  Migrate one vertical slice at a time using
    `skills/razor-to-react/SKILL.md`.
6.  Run the relevant tests and update the tracker before declaring a
    feature complete.

## Workspace layout

``` text
migration-workspace/
├── razor-app/
├── nexus-design-system/
├── react-app/
├── migration-docs/
├── AGENTS.md
└── .cursor/
    ├── rules/
    └── skills/
```

If repositories cannot be placed under one parent folder, use a Cursor
multi-root workspace and update the repository paths in the
documentation. Do not assume that a relative path in this playbook
matches your actual checkout.

## Important guardrails

-   Graphify is a discovery aid, not proof that every runtime path has
    been found.
-   Source code, runtime behavior, API contracts, and security
    configuration are authoritative.
-   Do not rewrite backend business rules as part of a frontend
    migration unless explicitly approved.
-   Never put B2C client secrets, API secrets, or test credentials in
    React source, prompts, screenshots, or committed files.
-   Do not invent Nexus components, props, Graphify commands, MCP tool
    names, API endpoints, or B2C policies. Discover them from the
    installed tools and repositories.
-   Same-origin hosting does not automatically mean same authentication
    mechanism. Validate cookie, token, CORS, redirect, and reverse-proxy
    behavior explicitly.
