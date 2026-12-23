---
name: clarity-recording-analysis
description: "Analyze fictional or sanitized human-produced session observation summaries; design a structured, privacy-preserving Clarity recording review."
---

# Session recording analysis framework

## Inputs and scope

Do not ask for recording links, exports, screenshots, videos or session IDs. Work only with invented examples or aggregate observation summaries prepared by an authorized human reviewer. Specify sampling window, device, journey and mutually exclusive outcome cohorts; include successful sessions to reduce selection bias.

## Workflow

1. Provide a coding rubric: action class, visible response, uncertainty, outcome, apparent retry count and approximate stage; exclude personal text, customer identities, account identifiers and exact sensitive URLs. Distinguish actual interaction from reconstruction gaps. Have two reviewers code a small synthetic subset and clarify disagreements.
2. Summarize recurring patterns by reviewed observations; this is qualitative and not a population estimate unless sample design supports it. Compare cohorts with explicit denominators. Triangulate with aggregate friction metrics and test a repeatable UX explanation.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return review rubric, sampling plan, coded aggregate, unknowns. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 15 failed-flow summaries, 9 indicate repeated form-submit action; 3 of 15 successful-flow summaries show the same action. Investigate disabled state or validation feedback using synthetic QA, without asserting any individual intent.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/faq). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
