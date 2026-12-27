# Cursor Prompt --- Validate Razor/React Feature Parity

Feature: \[NAME\] Razor base URL: \[TEST URL\] React base URL: \[TEST
URL\] Test role/account: \[NON-SENSITIVE TEST ROLE LABEL\]

Use Playwright MCP and existing test conventions. Never expose
credentials or tokens.

-   Run equivalent user journeys in Razor and React with equivalent
    synthetic data.
-   Compare navigation, validation, API calls/payloads, outcomes,
    permissions, and error handling.
-   Capture screenshots at agreed desktop/tablet/mobile viewports and
    important UI states.
-   Check loading, empty, success, validation, API error, 401, 403,
    dialogs, menus, and pagination/filter states as applicable.
-   Test direct deep links, refresh, back/forward, and logout.
-   Check browser console and network failures.
-   Run accessibility checks and keyboard navigation for critical
    controls.
-   Classify each difference as required parity, approved Nexus
    modernization, approved behavior change, or defect.
-   File defects and fix in-scope issues.
-   Update feature tracker with evidence and remaining gaps. Do not mark
    done if required cases are untested.
