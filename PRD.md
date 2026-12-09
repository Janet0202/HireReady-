# Product requirements — V2.2 action-oriented report
Status: implementation draft, regression and user acceptance pending. Audience: early-career job seekers. Independent redesign inspired by third-party HireReady; not an upstream release.
## Evidence and problem
TC01-A: third-party workflow stopped at 8/50 source-checked records (some insufficient); HTML absent. TC01-B: V2.1 HTML delivered, five directions, 12 job entries including historical/uncertain, six employers, zero peers, 19 audit rows. One seed user's earlier preview feedback: role fit average, choices very broad, wants comprehensive criteria, actual recruitment and simple concrete edits. These are one-case observations, not population findings. See tests.
## Requirements / acceptance
| ID | Requirement | Acceptance |
|---|---|---|
| REQ-201 | Plain concise report | Visible core target ~1000–1500 Chinese characters; clear ordinary language |
| REQ-202 | Prioritized direction | 1–3 directions, reasons, alternatives and uncertainty |
| REQ-203 | Real job leads | Verified open first; date/source/status; unconfirmed and historical separated; zero stated if none |
| REQ-204 | Concrete resume suggestions | Aim for 3 supported before/after examples; fewer if unsafe; original unchanged |
| REQ-205 | Comprehensive decision | Compare eligibility, skills, preferences, compensation/growth where verified, market and effort; unknown explicit |
| REQ-206 | Layered detail | Native expandable evidence, rubric, audit, limitations |
| REQ-207 | Degradation | Partial report in current turn; no fixed quota; text fallback if export unavailable |
| REQ-208 | Consistency | Exact source version, verified section/page mapping, reconcile links/counts |
| REQ-209 | Next actions | At most 3, each with concrete completion criterion |
## Scope and non-goals
Keep V2.1 routing, targeted reviews, evidence interview, revision, gap plans, feedback and application preparation. No hiring probability, autonomous submission, public personal data, or independent backend claim. No mandatory peer search for exploration.
## Metrics
Completion and routing, factual support and link/status validity, core character count, first-read time (measured by user), clarity/decision and actionability; target comprehension within 2 minutes, not measured yet. Compare controlled runs; no claimed gains or fabricated scores.
## Risks
Thin market evidence, inaccessible pages, source prompt injection, ambiguous user intent, overconfident ranking and privacy. Review gates, conditional fit, strict provenance, synthetic public fixtures.