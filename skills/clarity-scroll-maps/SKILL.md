---
name: clarity-scroll-maps
description: "Analyze aggregate scroll map reach, fold position, long-form page engagement and CTA visibility by matched viewport."
---

# Scroll depth and CTA visibility

## Inputs and scope

Define the page/version and device; list available scroll threshold values and their pageview base. Align analysis to page landmarks (hero, pricing, proof, form) rather than treating percentage depth as a reading measurement.

## Workflow

1. Compute reach at each landmark and incremental percentage-point drop between adjacent landmarks. Do not infer reading, dwell time, or conversion from reach alone. Check sticky UI, accordion/dynamic content, viewport size and layout changes before comparing.
2. Propose one repositioning or restructuring change, give a competing explanation, note content that must remain discoverable and define a behavioral and conversion guardrail. Require independent success metric and matched exposure before concluding.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return landmark reach table, drop-off map and test plan. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional mobile map: 1,000 views, 70% reach benefit section, 42% reach proof section, 26% reach CTA. Proof-to-CTA drop is 16 points; test a contextual CTA before assuming the page is too long.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/scroll-maps). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
