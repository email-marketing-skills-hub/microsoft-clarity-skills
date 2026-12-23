---
name: clarity-mobile-ux
description: "Investigate mobile-specific interaction friction and layout hypotheses with matched aggregate Clarity heatmap measurements."
---

# Mobile experience diagnosis

## Inputs and scope

Separate mobile from tablet and desktop. Note page template, viewport/breakpoints, UI state, device/browser grouping, tracking consent and deployment version. Identify primary action and navigation tasks; request only sanitized aggregate evidence.

## Workflow

1. Check if the action is reached, visually distinguishable, reliably interactive and usable after scrolling, keyboard or overlay changes. Consider occluding sticky UI, touch-target spacing, delayed load, reflow and poor feedback; use fictional device scenarios to test hypotheses.
2. Compare matched mobile and desktop rates with denominators, controlling traffic mix when possible. Create prioritized UI review items with synthetic viewport QA matrix, metric and accessible alternative for each. Never claim that a heatmap establishes accessibility compliance.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return responsive UX checklist, hypotheses, QA matrix. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional mobile checkout 36/300 flagged sessions vs desktop 18/600: 12% vs 3%, a 9-point difference. Mobile traffic had more promotional clicks, so match acquisition before attributing to layout.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/heatmaps/heatmaps-overview). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
