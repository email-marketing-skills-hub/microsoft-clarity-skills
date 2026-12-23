# Fictional pricing-page CRO review

No real data or recordings. All measurements are invented for teaching.

## Evidence

| Metric | Mobile | Desktop | Notes |
|---|---:|---:|---|
| Eligible Clarity sessions | 900 | 600 | Same fictional week and page version |
| Dead-click-flagged sessions | 108 (12%) | 30 (5%) | 7-point difference; not unique dead clicks |
| Hypothetical CTA-reach pageviews | 330/1,000 (33%) | 490/700 (70%) | Pageviews, not sessions |
| Separate GA4 conversion sessions | 45/1,000 (4.5%) | 42/700 (6%) | Do not mix denominators across sources |

No population estimate from session review; signals can overlap, and the device groups may have different traffic mix.

## Evidence → hypothesis → action

1. Mobile CTA reach is lower (37 points): compare landmarks and matched acquisition buckets; test a contextual CTA earlier in the mobile layout.
2. Mobile dead-click flags are higher (7 points): inspect synthetic button states, keyboard/overlay behavior, loading and decorative affordances. A real recording is neither necessary nor requested.
3. Conversion differs by 1.5 points: confirm comparable attribution and consent coverage, then test one change at a time with GA4 conversion as primary outcome, accessibility/performance guardrails and Clarity diagnostic measures.

Predefine sample size based on baseline conversion, practical lift and chosen error rates; no significance or conversion improvement is claimed. The owner chooses an experiment after approval. No connection, publication or tracking changes.
