---
name: clarity-privacy-quality
description: "Prepare a read-only Clarity privacy, masking, consent and measurement QA checklist without collecting personal data."
---

# Privacy and measurement quality review

## Inputs and scope

Document permitted purpose, approved audience and data minimization; identify sensitive areas at page-template level only. Ask for a sanitized policy/configuration summary, not actual recording, customer info, account tokens, user IDs, session URLs, form values or private screenshots.

## Workflow

1. Check whether consent status, masking, access, retention and deletion are reviewed by responsible owners. Masking is not a guarantee: use synthetic fixtures to confirm what is displayed and intentionally exclude sensitive flows. Do not propose unmasking to diagnose UX.
2. Check aggregate coverage, site version, bot handling, consent changes, dropped events and timezone. Separate measurement blind spots from zero activity. Route unresolved privacy/legal questions to the relevant owner; propose a stop condition until review is complete.
3. Verify every figure against the supplied scope and label each inference. Separate what was observed from the possible reason and the decision. If evidence is sparse, identify the missing comparison or safe synthetic follow-up rather than overstate confidence.

## Deliverable

Return privacy review checklist, quality assumptions, hard-stop criteria. Each observation has its source, scope, period, numerator and denominator where known, confidence, and caveat.

## Worked fictional example

Fictional QA summary says 900 permitted pageviews and 540 observed; coverage 60%, not universal. Unknown sampling and consent mean the 540 cannot be extrapolated without assumptions. Stop if test fixture text appears unmasked.

## Data and action boundaries

Use fictional examples or sanitized, authorized aggregate measurements only. Do not request real recordings, private replay links, raw session exports, personal data, individual identifiers, credentials, sensitive screenshots or raw customer content. Do not profile or infer identity, emotions, health, disability or sensitive traits. No tracking installation, login, extraction, browser automation, external transmission, saving or publishing; make drafts for human review only. This package contains no scripts, connectors, or network capability and does not establish that an Automations.app Clarity connection exists. The assistant host may process prompts/files under its own policies. If data is missing or permissions uncertain, use placeholders and state limitations instead of retrieving information.

Official reference: [Microsoft Learn Clarity documentation](https://learn.microsoft.com/en-us/clarity/faq). Check the current definition and available report in the actual surface; this is a reference for human review, not permission to access a project.
