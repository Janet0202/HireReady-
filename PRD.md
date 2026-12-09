# Product requirements — V2.1
Status: draft for owner review.
## Problem and users
Early-career candidates may lack a target role, reliable comparisons or a clear next action. Existing fixed-sample reporting can block useful feedback. These are hypotheses from workflow review, not validated user research.
## Goals
Route exploration/comparison/targeted review appropriately; provide evidence-grounded partial results; distinguish eligibility, missing evidence, expression and skill gaps; support safe revision and review.
## Scope
P0: intent routing, research budgets, source coverage, role rubrics, standalone prompt, fact ledger. P1: actionable gap plans, resume versions, feedback tracker. P2: interactive demo and longitudinal evaluation. No autonomous submission, hiring probability, scraping private profiles or storage of personal data in GitHub.
## Acceptance
Correct route for explicit intent; no unsupported claim or invented source; incomplete browsing produces labeled partial report; unknown eligibility stays unknown; every proposed edit is traceable; pending applications separate from rejection. See tests/test_cases.md.
## Metrics
Task completion, routing accuracy, unsupported claim rate, source validity, turns, time, actionability. Compare equal inputs/tools/model and record actual outputs; no target gains asserted.
## Risks
Public-profile selection bias, inaccessible postings, prompt injection, privacy, model variability. Mitigate via source verification, uncertainty, review gates and synthetic fixtures.
## Open decisions
User interviews, target segment, preferred language, effort budgets and scoring weights require owner validation.