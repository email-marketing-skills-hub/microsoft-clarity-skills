---
name: clarity-experiment-design
description: "Design a controlled UX experiment from Clarity aggregate observations with explicit outcomes, sample assumptions and guardrails."
---

# Behavior-led experiment design

## Inputs and scope

Choose one hypothesis and define control/treatment, eligible unit, randomization unit, stable exposure, primary outcome, practical minimum effect and guardrails. Establish baseline independently; use behavior measures as diagnostics unless validated outcomes.

## Workflow

1. Plan sample size from an appropriate statistical method or request inputs (baseline rate, absolute lift, error rates, power, allocation). Avoid unsupported sample estimates. Predefine horizon, exclusions, imbalance checks, contamination, multiple comparisons and stopping rule. Document consent/measurement changes.
2. Separate exploration from confirmatory inference. Report absolute and relative effects with source denominator and uncertainty; do not stop at an attractive interim result. Define decision: adopt, reject, investigate or inconclusive; include accessibility and performance guardrails.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return experiment brief, event definitions, analysis and decision rule. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional control 100/2,000 conversion=5%, variant 120/2,000=6%: +1 point and +20% relative. Neither alone proves significance. Clarity dead-click rate reducing 12%→8% supports mechanism only after matched measurement.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/heatmaps/heatmaps-overview). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
