# Razor to React Migration Playbook

This workspace contains the migration plan, architecture guidance, reusable prompts, Cursor project instructions, and Agent Skills for migrating an ASP.NET Core Razor frontend to React while retaining the existing .NET Web API and Azure AD B2C.

## Decisions captured

- Existing backend: separate .NET Web API.
- React hosting: same public origin/domain as the existing application.
- Migration: gradual, feature by feature; Razor remains operational during transition.
- UI: Nexus Design System package is the preferred component source.
- Authentication: retain the existing Azure AD B2C tenant and flows; implement browser SPA authentication using MSAL where appropriate.
- Code analysis: Cursor-native codebase exploration, semantic search, symbol/reference search, and agent-assisted dependency tracing. Graphify is not used.
- Documentation: Nexus context MCP and Microsoft Learn MCP.
- Browser validation: Playwright MCP.
- IDE/agent: Cursor on the work laptop.

## How to use this playbook

1. Place `AGENTS.md` at the workspace root, or copy it to the root of the repository opened in Cursor.
2. Copy `.cursor/` into the workspace root. Review the rules and skills before committing.
3. Run the discovery prompts in `prompts/` in order. Do not start feature implementation until the inventory and architecture decisions are reviewed.
4. Treat `migration-docs/` as the project knowledge base. Update it as findings are confirmed.
5. Migrate one vertical slice at a time using `.cursor/skills/razor-to-react/SKILL.md`.
6. Run relevant tests and update the tracker before declaring a feature complete.

## Workspace layout

```text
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

If repositories cannot be placed under one parent folder, use a Cursor multi-root workspace and update repository paths in the documentation.

## Cursor-native discovery approach

Use Cursor's codebase indexing/search and agent exploration instead of Graphify:
- Start with repository structure, solution/project files, startup/configuration, route definitions, and package manifests.
- Search symbols and references to trace Razor pages/views through controllers, services, validators, and API clients.
- Ask the agent to inspect one bounded feature at a time and list every source file used as evidence.
- Use targeted searches for routes, action names, service registrations, API paths, claims, policies, session, TempData, and browser storage.
- Verify inferred relationships by opening source files and running the application.
- Use Playwright MCP to observe real user journeys and state transitions.
- Save confirmed findings in the migration inventories; record unknowns rather than guessing.

Do not ask Cursor to summarize the whole repository in one pass. Use staged discovery prompts and keep each analysis task bounded.

## Important guardrails

- Cursor analysis is a discovery aid, not proof that every runtime path has been found.
- Source code, runtime behavior, API contracts, and security configuration are authoritative.
- Do not rewrite backend business rules as part of a frontend migration unless explicitly approved.
- Never put B2C client secrets, API secrets, or test credentials in React source, prompts, screenshots, or committed files.
- Do not invent Nexus components, props, commands, MCP tool names, API endpoints, or B2C policies. Discover them from installed tools and repositories.
- Same-origin hosting does not automatically mean the same authentication mechanism. Validate cookie, token, CORS, redirect, and reverse-proxy behavior explicitly.
