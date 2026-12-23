---
name: clarity-reporting-handoff
description: "Produce a weekly Clarity evidence-based UX report and decision handoff for stakeholders using privacy-safe aggregates."
---

# Behavior analytics report and handoff

## Inputs and scope

Start with decision question, property alias, scope, period, date retrieved, audience and quality flags. Compare equivalent prior periods and note seasonality, deployments and traffic changes. Explicitly mark missing data rather than filling with made-up numbers.

## Workflow

1. For each finding include observed metric with denominator, comparison, source, uncertainty, competing explanation and proposed next action. Separate confirmed defects, hypotheses and verified experiment outcomes. Include no recordings, links to private dashboards, session IDs, personal data or sensitive URLs.
2. Write executive summary, compact metric table, three prioritized items, experiment status, responsible role and next review date. Include data provenance and restrictions. Draft internal report only; do not send, save externally, connect or change anything.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return weekly report, decision register and follow-up checklist. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 1,200 eligible pageviews, mobile CTA reach 31% vs 38% prior; a 7-point decrease coincided with layout release and channel change. Ask product QA to test layout before declaring causal effect.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/heatmaps/heatmaps-overview). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
