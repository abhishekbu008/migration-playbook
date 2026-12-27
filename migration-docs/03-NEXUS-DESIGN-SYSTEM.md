# 03 --- Nexus Design System Integration

## Goal

Make Nexus the UI source of truth for the React application and prevent
ad hoc component creation.

## Sources of truth

1.  Installed Nexus React npm package: actual runtime exports and type
    definitions.
2.  Nexus source repository: implementation, design tokens, examples,
    release history.
3.  Nexus documentation/context MCP: current supported usage and design
    guidance.
4.  Existing app: behavior and workflow reference, not authority for new
    design tokens.

If sources disagree, record the version and discrepancy; ask the
design-system owner before inventing a workaround.

## Discovery checklist

-   Package name, exact version, release channel, changelog.
-   React and peer dependency compatibility.
-   Entry points and exports.
-   CSS/theme initialization and required providers.
-   Design tokens: color, typography, spacing, radius, elevation,
    breakpoints.
-   Component APIs, variants, sizes, slots, controlled/uncontrolled
    behavior.
-   Form controls, validation integration, tables, pagination, menus,
    dialogs, date/time, upload, notifications.
-   Icons and icon usage.
-   Accessibility expectations and keyboard patterns.
-   RTL/localization support if required.
-   Responsive behavior and theming.
-   SSR/build constraints if relevant.

## Component selection policy

For each legacy UI element: 1. Search package exports and types. 2.
Search Nexus repository and official docs. 3. Confirm the component
supports required behavior/accessibility. 4. Use Nexus directly if
suitable. 5. Use a thin application wrapper only to standardize
app-specific configuration or composition. 6. Build a custom component
only if no suitable Nexus component exists. 7. Record the gap,
rationale, API, tokens, accessibility, tests, and owner.

## Custom component requirements

-   Use Nexus tokens; no arbitrary color/spacing values where tokens
    exist.
-   Match Nexus typography, focus, hover, disabled, error, and
    responsive states.
-   Keyboard and screen-reader support.
-   Typed public props; avoid leaking internal implementation details.
-   Unit/component tests and Storybook or equivalent example if the
    project uses it.
-   Document why a Nexus component could not be reused.
-   Do not duplicate a component already available in Nexus.
-   Do not fork Nexus package internals.

## Registry

Maintain a component mapping table with: Legacy component \| React
component \| Nexus/custom \| Package version \| Gap rationale \|
Test/story reference.

## Upgrade policy

Pin a known-good Nexus version initially. Upgrade deliberately, review
changelog and breaking changes, run visual and component regression
tests, and record the upgrade separately from feature migrations.
