---
name: clarity-cro-prioritization
description: "Turn aggregate behavioral clues from Clarity into an evidence-ranked conversion optimization backlog."
---

# CRO evidence prioritization

## Inputs and scope

List journey, primary conversion, traffic volume by stage, aggregate friction/scroll/click signals and source/time range. Group observations into issues rather than counting each symptom as a different problem. Explicitly label missing conversion data.

## Workflow

1. Rank with a transparent rubric: breadth (eligible exposure), severity (potential task failure), evidence confidence (cross-checks/reproduction), effort (rough estimate). Use ordinal 1–3 scales; avoid fabricating expected revenue or conversion lifts. Separate confirmed defects from experiments.
2. For each top issue write problem statement, evidence, competing cause, proposed change, success criterion, guardrail and ownership. Prefer reversible narrow changes followed by independent measurement. Reserve major rework until qualitative and outcome evidence agrees.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return ranked CRO backlog and evidence-to-action matrix. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 1,000 eligible sessions, 120 dead-click flags, 44% CTA reach. The highest priority may be a reproducible broken CTA affecting 50 sessions, rather than a large but unverified scroll pattern.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/heatmaps/heatmaps-overview). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
