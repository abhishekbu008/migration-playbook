---
description: Select and implement Nexus Design System components or
  approved custom React components. Use when migrating Razor UI,
  auditing Nexus package capabilities, or creating a component gap.
name: nexus-component-migration
---

# Nexus Component Migration

1.  Read `migration-docs/03-NEXUS-DESIGN-SYSTEM.md`.
2.  Inspect the installed Nexus npm package version, exports, type
    definitions, styles, and examples.
3.  Inspect the Nexus source repository and retrieve current guidance
    from the Nexus context/documentation MCP.
4.  Map the required UI behavior to an existing Nexus component before
    considering custom code.
5.  Verify props, variants, controlled state, accessibility, responsive
    behavior, and theming from actual docs/types.
6.  If no suitable component exists, document the gap and obtain
    approval when the project process requires it.
7.  Implement custom components using Nexus tokens and interaction
    conventions.
8.  Add tests and examples; cover keyboard, focus, disabled, error, and
    responsive states.
9.  Update the component mapping registry.
10. Never invent a Nexus API or fork package internals.
