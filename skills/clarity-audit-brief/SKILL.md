---
name: clarity-audit-brief
description: "Scope a Clarity website behavior audit, define evidence and success metrics, and produce a focused evidence collection plan."
---

# Behavior analytics audit brief

## Inputs and scope

Choose a single journey and a business question: e.g. does the pricing page help qualified visitors choose a plan? Record property, date range, page path template, audience, consent coverage, release dates, sample sizes, and business outcome. Use aggregate counts only. State available evidence kinds and identify missing denominators.

## Workflow

1. Separate observed behavior from inferred intent. Define one primary outcome, one guardrail and one diagnostic measure, each with denominator and period. List likely biases: bot filtering, consent selection, device mix, traffic shifts, instrumentation changes, repeated visits.
2. Create an audit plan by page and device, with a comparison segment, required evidence, go/no-go threshold, owner role and time-box. Rank the questions by decision value; do not sample sensitive flows.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return audit brief, evidence inventory, denominator checklist, next decisions. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 800 pricing pageviews: 300 mobile, 500 desktop. A 36% mobile CTA reach is not evidence of low conversion until the CTA placement, traffic mix and actual outcome are compared.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/heatmaps/heatmaps-overview). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
