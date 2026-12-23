---
name: clarity-rage-dead-clicks
description: "Interpret aggregate frustration signals, including rage clicks and dead clicks, and build reproducible UX hypotheses."
---

# Rage and dead click diagnosis

## Inputs and scope

Separate signal definitions as labeled by the source. Capture sessions flagged, eligible sessions, page/device window and whether categories overlap. A repeated click is not proof of anger; a click without visible effect can reflect an informational element, latency or intentional interaction.

## Workflow

1. Calculate flagged-session rate only from compatible session counts. Compare matched cohorts; never add overlapping categories unless an intersection count is known. Review aggregate patterns around CTA, disabled buttons, unsupported links, lag or misleading affordance; use synthetic reproduction rather than live recording.
2. Produce a triage matrix of affected page/component, observation, plausible causes, synthetic steps for an authorized tester, severity, evidence quality, change recommendation and outcome/guardrail. Prioritize blockers with confirmed user impact over high click count alone.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return friction taxonomy, rates, QA reproduction and fixes. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 40/1,000 rage-flagged sessions and 70/1,000 dead-click flagged; unknown overlap means combined rate is 7–11%, not precisely 11%. Investigate 25 synthetic button-delay reproductions separately.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/clarity-filters). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
