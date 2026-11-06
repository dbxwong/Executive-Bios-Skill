# Executive Bios — v2

Generate executive biographies and company profiles for briefing documents, to EDB briefing standards.

The operative prompt is in `SKILL.md`. The shared swarm contract is in `SWARM.md`.

## What's new in v2

v1 was a single-pass research-and-draft prompt. v2 runs as Planner / Doer / Checker with a bounded loop (max 3 iterations per executive), full-gate re-run, no-regression, and named terminal states (CONVERGED / CAPPED / STALLED / NO-PROGRESS / REGRESSED / ESCALATED). A Metrics Agent defines success metrics before work starts. A Red Team Council of domain mixture of experts runs as a final adversarial gate. A Deeper Not Larger layer with a Blind Spot Audit keeps revisions denser, not longer, with a Sociotechnical Analyst as a required Red Team seat for work prompts. The Checker runs Slop-Mop v6, Minto and MECE, the Heilmeier Catechism, and the Veteran test.

## What is unchanged

The output format, data rules, SGD table, public-sector path, verification flags, and sample output are unchanged from v1. Each bio is capped at 200 words, company descriptions use the exact bracket format, revenue is given in reporting currency plus a SGD equivalent, employment is exact, and every data point traces to a primary source (latest annual report, official website, or verified LinkedIn profile). Unverifiable facts are flagged, never fabricated.

Note: the previous README duplicated the v1 skill text. That text now lives in `SKILL.md` (v2), so this README is a summary only.
