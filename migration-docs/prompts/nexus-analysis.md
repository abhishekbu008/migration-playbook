# Cursor Prompt --- Nexus Design System Audit

Discovery only; do not modify Nexus or application code.

1.  Confirm the Nexus repository path and installed npm package/version.
2.  Inspect package.json, exports, TypeScript declarations, peer
    dependencies, styles, theme providers, tokens, examples, tests, and
    changelog.
3.  Use the Nexus documentation/context MCP to retrieve current guidance
    for relevant components and tokens. Discover actual MCP tools; do
    not invent tool names.
4.  Build a component catalog grouped by layout, navigation, form, data
    display, feedback, overlay, date/time, and utility.
5.  Map legacy Razor components to suitable Nexus components.
6.  Identify gaps only after checking package exports, repository
    source, and docs.
7.  For each gap record required behavior, accessibility, responsive
    states, and why available Nexus components are unsuitable.
8.  Produce migration-docs/03-NEXUS-DESIGN-SYSTEM.md and a component
    mapping registry.
9.  Report package/version compatibility risks with the proposed React
    version.
10. Stop for design-system owner review before custom component
    implementation.
