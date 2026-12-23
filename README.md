# Microsoft Clarity Skills - Automations.app

![Microsoft Clarity behavior analytics skills cover](assets/cover.png)

**If these skills help, [please give this repository a star ⭐](https://github.com/email-marketing-skills-hub/microsoft-clarity-skills).**

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

14 practical Microsoft Clarity Agent Skills for aggregate click and scroll heatmaps, session-review planning, segmentation, rage and dead clicks, mobile UX, accessibility, privacy, CRO, GA4 comparison, funnel diagnosis, experiments and reporting.

Use these skills to turn behavior analytics evidence into trustworthy website usability and conversion-optimization hypotheses. They work from fictional examples or authorized, non-identifying aggregates prepared for analysis. The recording skill provides an observation rubric for human reviewers; it does not access or process raw session recordings.

## Use

Clone or download the repository. Where supported, Claude Code users can load the plugin:

```sh
git clone https://github.com/email-marketing-skills-hub/microsoft-clarity-skills.git
claude --plugin-dir ./microsoft-clarity-skills
```

Try `/microsoft-clarity-skills:clarity-rage-dead-clicks`. Other [Agent Skills](https://agentskills.io/specification) hosts can load individual folders using their host's installation guidance.

This is an instruction-only pack, with Markdown examples. No connector, Microsoft login, scripts, MCP server, recording retrieval, telemetry, network or account-action code is included. The host's model may process prompts/files according to its own policies. Do not upload real session recordings, personal data, private screenshots, credentials or raw customer content. No claim of current Automations.app Clarity connector availability.

## Skills

| Skill | Use it for |
|---|---|
| [Behavior analytics audit brief](skills/clarity-audit-brief/SKILL.md) | Scope a Clarity website behavior audit, define evidence and success metrics, and produce a focused evidence collection plan. |
| [Click heatmap interpretation](skills/clarity-click-heatmaps/SKILL.md) | Interpret aggregate Clarity click heatmaps and element-level click distributions without confusing clicks with users or conversions. |
| [Scroll depth and CTA visibility](skills/clarity-scroll-maps/SKILL.md) | Analyze aggregate scroll map reach, fold position, long-form page engagement and CTA visibility by matched viewport. |
| [Session recording analysis framework](skills/clarity-recording-analysis/SKILL.md) | Analyze fictional or sanitized human-produced session observation summaries; design a structured, privacy-preserving Clarity recording review. |
| [Segment and filter comparison](skills/clarity-segmentation/SKILL.md) | Design matched Clarity behavior segments using aggregate data by device, landing path, browser and acquisition group. |
| [Rage and dead click diagnosis](skills/clarity-rage-dead-clicks/SKILL.md) | Interpret aggregate frustration signals, including rage clicks and dead clicks, and build reproducible UX hypotheses. |
| [Mobile experience diagnosis](skills/clarity-mobile-ux/SKILL.md) | Investigate mobile-specific interaction friction and layout hypotheses with matched aggregate Clarity heatmap measurements. |
| [Accessibility-oriented behavior review](skills/clarity-accessibility/SKILL.md) | Turn behavior signals into accessibility review hypotheses while distinguishing analytics clues from direct accessibility testing. |
| [Privacy and measurement quality review](skills/clarity-privacy-quality/SKILL.md) | Prepare a read-only Clarity privacy, masking, consent and measurement QA checklist without collecting personal data. |
| [CRO evidence prioritization](skills/clarity-cro-prioritization/SKILL.md) | Turn aggregate behavioral clues from Clarity into an evidence-ranked conversion optimization backlog. |
| [GA4 and Clarity reconciliation](skills/clarity-ga4-comparison/SKILL.md) | Compare separate sanitized GA4 and Clarity aggregates without conflating sessions, attribution, coverage or conversion metrics. |
| [Behavior-led experiment design](skills/clarity-experiment-design/SKILL.md) | Design a controlled UX experiment from Clarity aggregate observations with explicit outcomes, sample assumptions and guardrails. |
| [Journey and funnel friction mapping](skills/clarity-journey-funnel/SKILL.md) | Map entry, progression, exits and conversion steps from authorized aggregate behavior and funnel summaries. |
| [Behavior analytics report and handoff](skills/clarity-reporting-handoff/SKILL.md) | Produce a weekly Clarity evidence-based UX report and decision handoff for stakeholders using privacy-safe aggregates. |


## Try it

> I have fictional aggregate pricing-page data: 900 mobile sessions and 600 desktop sessions. Compare dead-click rates, CTA reach and conversion outcomes by cohort, identify competing explanations, and draft three CRO hypotheses. No real recordings or account access.

See [a worked fictional CRO review](examples/fictional-cro-review.md).

## Official references

- [Microsoft Learn: Heatmaps overview](https://learn.microsoft.com/en-us/clarity/heatmaps/heatmaps-overview)
- [Click maps](https://learn.microsoft.com/en-us/clarity/heatmaps/click-maps)
- [Scroll maps](https://learn.microsoft.com/en-us/clarity/scroll-maps)
- [Filters overview](https://learn.microsoft.com/en-us/clarity/clarity-filters)
- [Google Analytics integration](https://learn.microsoft.com/en-us/clarity/ga-integration)
- [Clarity FAQ](https://learn.microsoft.com/en-us/clarity/faq)
- [Clarity terms](https://clarity.microsoft.com/terms)

These independent educational skills are not affiliated with, endorsed by or sponsored by Microsoft. Product names are used to identify compatibility and the subject of analysis. Provider feature definitions can change; permission to access data is separate from product capability. Maintain applicable consent, privacy and provider requirements. No automatic external actions.
