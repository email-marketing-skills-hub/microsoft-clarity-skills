---
name: clarity-segmentation
description: "Design matched Clarity behavior segments using aggregate data by device, landing path, browser and acquisition group."
---

# Segment and filter comparison

## Inputs and scope

Write the exact filter definition, including date and timezone, URL/template, device, browser, acquisition bucket and inclusion/exclusion criteria. Record filter interactions and selected sample volumes before comparing; suppress combinations with small or potentially identifying groups.

## Workflow

1. Compare rates using like-for-like denominators, not unweighted mean rates. Check that cohorts are disjoint where required; repeated visitors and mixed channels may overlap. Compare within device or channel, then standardize to a stated reference mix if a combined estimate is needed.
2. Produce a filter recipe for human use, aggregate segment table, composition checks and confidence limits. Do not create saved segments or connect accounts. Use coarse cohorts, never identity or sensitive characteristics.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return filter recipe, matched cohort table and interpretation. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional mobile paid cohort 12/100 friction sessions vs mobile organic 9/100; desktop paid 3/100 vs desktop organic 4/100. A combined result changes with traffic mix; use matched-device estimates before prioritizing channel-specific UX.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/clarity-filters). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
