---
name: clarity-click-heatmaps
description: "Interpret aggregate Clarity click heatmaps and element-level click distributions without confusing clicks with users or conversions."
---

# Click heatmap interpretation

## Inputs and scope

Record the exact page version, device, filters, clicks and pageviews; compare only rendered elements shared by each group. Keep screenshot layout changes separate. State that click maps organize interaction by element rather than a reliable universal x/y location.

## Workflow

1. Classify hotspots as intended navigation, meaningful CTA, repeated action, deceptive affordance or uncertain. Report click share as element clicks/total clicks, not percent of people; clicks per pageview may exceed 1. Compare expected vs observed hierarchy without calling correlation intent.
2. Build a row per element with numerator, denominator, hypothesis, competing explanation, reproduction plan, proposed small change and validation metric. For dynamic menus or content that is not represented, mark coverage unknown instead of claiming zero.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return element evidence table, prioritized fixes and uncertainty. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 200 pageviews, 300 clicks, 90 CTA clicks: 30% of clicks, 0.45 CTA clicks/pageview. Neither implies 45% of visitors converted. 60 clicks on a decorative card suggests affordance review, not proof of frustration.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/heatmaps/click-maps). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
