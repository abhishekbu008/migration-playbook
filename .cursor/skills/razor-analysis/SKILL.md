---
description: Analyze an existing ASP.NET Core Razor feature or
  application before migration. Use when discovering routes, views,
  dependencies, workflows, state, APIs, business rules, or
  authorization.
name: razor-analysis
---

# Razor Application Analysis

1.  Confirm repository root, branch, and feature scope.
2.  Read `migration-docs/01-CURRENT-ARCHITECTURE.md` and
    `02-GRAPHIFY-ANALYSIS.md`.
3.  Discover the Graphify MCP tool and its actual schema; never invent
    commands.
4.  Build or query the graph for routes, views, layouts, partials,
    services, APIs, validators, auth, and tests.
5.  Verify high-impact findings in source code and runtime.
6.  Trace user journeys, including validation, loading, error, success,
    and authorization states.
7.  Identify session, TempData, cookie, browser storage, and
    server-rendered state dependencies.
8.  Mark evidence as source-confirmed, runtime-confirmed,
    graph-inferred, or owner-confirmation-needed.
9.  Produce a feature report and unresolved questions.
10. Do not modify code during analysis unless explicitly requested.
