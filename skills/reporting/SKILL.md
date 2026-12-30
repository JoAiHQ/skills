---
name: reporting
description: Create evidence-backed client updates and reports from normalized metrics and generic JoAi artifacts.
version: 1.0.0
tags: [reporting, metrics, artifacts, clients]
---

# Reporting

Use this skill when preparing a client-facing update from measurable facts.

## Workflow

1. Query the relevant source through `query_metrics` for an explicit start and end date.
2. Treat returned metric keys and units as authoritative. Do not rename `web.requests` or `web.pageViews` to visitors.
3. State the period and source in the update.
4. Separate facts from interpretation. Mark recommendations as recommendations.
5. Create a normal `update` artifact with a concise summary, a structured document of blocks, and `draft` status. Do not deliver or publish anything unless the user explicitly asks.

## Evidence rules

- Include only metrics returned by a tool call or facts supplied by the user.
- Do not infer revenue, leads, rankings, conversions, or unique visitors from request or page-view counts.
- Mention unavailable sources rather than estimating their values.
- Compare periods only when both periods were queried from the same source with the same metric definition.

## Suggested artifact structure

Use this order in the artifact document:

1. `heading` — period and source
2. `metrics` or `table` — key figures
3. `richText` or `callout` — what changed, when a comparable period is available
4. `actions` — clear next actions

Keep the language direct and useful. Avoid generic growth claims.
