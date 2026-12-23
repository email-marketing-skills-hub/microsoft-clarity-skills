---
name: clarity-accessibility
description: "Turn behavior signals into accessibility review hypotheses while distinguishing analytics clues from direct accessibility testing."
---

# Accessibility-oriented behavior review

## Inputs and scope

Define task, component, device group and observable aggregate symptom (missed CTA, repeated navigation, interrupted form). Do not infer disability or identify people from interaction patterns. Request current design specs or fictional UI instead of recordings.

## Workflow

1. Check semantics, keyboard navigation, visible focus, accessible naming, contrast, touch spacing, zoom/reflow, validation messages and motion preferences using a design review checklist. Distinguish a confirmed design issue from a behavior-derived hypothesis; recommend qualified evaluation against applicable standards.
2. Write a neutral issue statement with expected behavior, synthetic reproduction steps, criterion to verify, severity, uncertainty, accessible alternative and pass/fail test. Avoid claiming heatmaps can detect assistive technology or prove conformance.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return accessibility hypotheses and QA review handoff. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional 24 repeated clicks on an icon-only button: inspect clear label and focus behavior in a demo. An unlabeled button confirmed in design warrants remediation regardless of whether the click pattern is causal.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/heatmaps/click-maps). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
