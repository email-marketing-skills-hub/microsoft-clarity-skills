---
name: clarity-journey-funnel
description: "Map entry, progression, exits and conversion steps from authorized aggregate behavior and funnel summaries."
---

# Journey and funnel friction mapping

## Inputs and scope

Define canonical journey events and explicit eligibility, step denominator, time period and observation window. Distinguish page-level views from session-level progression; do not reconstruct a personal timeline or request recording identifiers.

## Workflow

1. Calculate sequential step rates only where counts describe the same nested cohort. If steps are separately counted or users may skip/repeat them, label funnel incomplete and present independent stage metrics. Annotate expected exits, navigation loops and friction signal coverage.
2. Map likely friction to a testable stage and alternative explanation. Pair largest absolute loss with relevant business value and evidence confidence. Recommend a specific measurement clarification or small UX improvement, not forced conversion.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return journey map, stage denominator audit, action plan. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 1,000 eligible sessions → 400 plan clicks → 200 form starts → 80 completions. Step rates 40%, 50%, 40%; completion 8% overall. Do not infer which people dropped or attribute loss to a heatmap hotspot.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/clarity-filters). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
