# Harbourline for Jira

![Harbourline project cover](Harbourline-project-cover.png)

**Applied AI and workflow automation for residential real estate appraisal.**

Harbourline is a workflow application designed around the work of Canadian residential property appraisers, from intake and dispatch to inspections, comparable-sales analysis, report review and delivery. It combines deterministic decision support with evidence-grounded AI assistance on Atlassian Forge and Jira.

[![Watch the Harbourline Codegeist demonstration](https://i.ytimg.com/vi/FF-R_l7gQ4A/hqdefault.jpg)](https://youtu.be/FF-R_l7gQ4A)

**[Launch the interactive demo](https://ronkit-collab.github.io/harbourline-overview/)** (no login; fictional practice) · **[Watch the demonstration](https://youtu.be/FF-R_l7gQ4A)** · **[Explore the 10-part tutorial series](https://www.youtube.com/playlist?list=PLWfFJI7YrdDk)** · **[Codegeist entry](https://devpost.com/software/harbourline)**

## Workflow and capabilities

| Area | Implementation |
| --- | --- |
| Intake and dispatch | Rule-based assignment, workload and coverage constraints, travel, inspection and report-time feasibility; review before release. |
| Inspections | Mobile-friendly field entry, editable property profiles, source-backed suggestions, and withholding unconfirmed values. |
| Valuation | Select comparable sales, review adjustments and weights, and test leave-one-sale-out sensitivity without changing the original analysis. |
| Report review | Structured field validation, contradiction flags and optional Forge LLM evidence-grounded wording review. |
| Delivery and revisions | Version-linked receipts, revision tracking and status. External handoffs in the demonstration are simulated. |

## Architecture

- **Frontend:** TypeScript browser UI hosted in Jira through Forge Custom UI; responsive inspection and report workflows.
- **Decision support:** Python optimization and deterministic rules for assignment, scheduling, valuation arithmetic and validation. Final decisions remain with the appraiser.
- **Backend:** Forge functions, resolvers, application storage and access checks.
- **AI:** Forge LLM for optional evidence-grounded report review and bounded assistance. Model references are validated against supplied evidence; stale guidance is invalidated when inputs change.
- **Rovo:** Read-only agent for explaining selected evidence, comparing sales and explaining dispatch proposals. Evidence snapshots are scoped to the account and installation, expire after 15 minutes, and can be withdrawn. The agent cannot independently release assignments, change values, sign or deliver a report.

## Demonstration screenshots

**Comparable-sale sensitivity analysis** — fictional case with leave-one-out changes and impact ranking.

![Harbourline fictional comparable-sale sensitivity screen](Harbourline-Test-sales.jpg)

**Evidence-grounded Rovo explanation** — a recorded example showing what the appraiser should recheck.

![Harbourline Rovo explanation for a fictional comparable-sale exercise](Harbourline-Rovo-wording.jpg)

## What makes the AI useful

A heavily weighted comparable isn't necessarily the one with the largest effect on the estimate. Harbourline recalculates the comparison with selected sales removed, rebalances eligible weights and presents the resulting alternatives. The Rovo agent explains the selected evidence; deterministic code computes the numbers, and the appraiser retains the final opinion. Report review similarly flags unsupported or conflicting wording and links findings to the relevant fields.

## Validation and status

- Codegeist 2026 entry submitted December 22, 2026; judging pending.
- Forge production 2.1.0 successfully installed on a fresh Jira test site using the app owner's administrator account. No independent third-party acceptance is claimed.
- Project check passed **1,570 application tests**, builds, backend and manifest validation, and Forge lint; **93 optimizer tests** passed. These are engineering verification results, not a claim of blanket model accuracy or production compliance.
- The fictional dispatch demonstration starts with 12 incoming and 16 assigned orders. The proposed batch comprises eight direct assignments, two follow-ups and one offer; one request remains for review.
- All demonstration names, addresses, order details and records are fictional. Mail, calendar and external delivery in the practice exercise are simulated. Actual Forge AI and Rovo are shown in the enabled, signed-in Atlassian environment. Native Rovo requires an eligible site.

## Feature walkthroughs

| Lesson | Video |
| --- | --- |
| 01 | [Automatic assignment of appraisal orders](https://youtu.be/jEqHj8YUt9w) |
| 02 | [Writing assignment rules with Forge AI](https://youtu.be/B-D6ixf65ik) |
| 03 | [Booking an inspection and protecting writing time](https://youtu.be/PSw2tUQ5qQA) |
| 04 | [Mobile inspections and property profiles](https://youtu.be/R4kyxlVV0cg) |
| 05 | [Reading property records and MLS listings with Forge AI](https://youtu.be/8IY6nqIzN7U) |
| 06 | [Choosing comparable home sales](https://youtu.be/P0qS-Ma0FzA) |
| 07 | [Price adjustments, weighting and report transfer](https://youtu.be/tN2-oIok3u0) |
| 08 | [Testing the impact of a sale with Rovo](https://youtu.be/nCMFiewK5Ww) |
| 09 | [Checking an appraisal report with Forge AI](https://youtu.be/VCR9Dbm0WWg) |
| 10 | [Tracking report delivery and revisions](https://youtu.be/sAq_-AeNu7M) |

[![Inspection workflow video preview](https://i.ytimg.com/vi/R4kyxlVV0cg/hqdefault.jpg)](https://youtu.be/R4kyxlVV0cg) [![Rovo sensitivity analysis video preview](https://i.ytimg.com/vi/nCMFiewK5Ww/hqdefault.jpg)](https://youtu.be/nCMFiewK5Ww)

## Scope

This repository is a public portfolio case study, not the application's source repository. The separately published HTML is a browser-only compiled demonstration with fictional records, simulated local AI, and no live integrations. Private application source, backend code, credentials and appraisal-client records are excluded. Do not enter real client information in the demo. Harbourline is not a substitute for professional appraisal judgment or a claim of independent production certification.

**Ronald Chan** · [GitHub portfolio](https://github.com/ronkit-collab)
