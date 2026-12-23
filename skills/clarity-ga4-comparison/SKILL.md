---
name: clarity-ga4-comparison
description: "Compare separate sanitized GA4 and Clarity aggregates without conflating sessions, attribution, coverage or conversion metrics."
---

# GA4 and Clarity reconciliation

## Inputs and scope

Set matching hostname, path scope, date/timezone, device definition, channel definitions, consent and instrumentation period. Record each source’s metric definition and report grain; avoid joining user-level identifiers or matching individual sessions.

## Workflow

1. Calculate coverage/difference only where measures are comparable; otherwise show side by side. Consider event modeling, bot filters, consent, timezone, attribution lookback and sessionization differences. GA4 outcomes quantify business results; Clarity behaviors generate UX hypotheses.
2. Create an evidence table with source, grain, period, numerator, denominator, rate, caveat and missing evidence. Pair a behavior metric with an independent outcome at the aggregate cohort level rather than calling a cross-platform correlation causal.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return reconciliation table, discrepancy checklist, linked hypotheses. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional GA4 1,100 sessions and Clarity 800 sessions: 72.7% observed ratio only if scope and units align; it is not exact coverage. GA4 55 conversions/1,100 sessions = 5%, Clarity 120 flags/800 sessions = 15%; do not divide GA4 conversions by Clarity sessions.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/ga-integration). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
