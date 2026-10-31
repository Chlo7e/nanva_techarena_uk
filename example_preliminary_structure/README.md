# Nanva Career Agent

This directory contains the current five-Skill strategy, its manifest and design documents. It supports the runner's local layout without a presentation video. It is not a complete final competition package: the team's English `presentation.mp4` still needs to be supplied.

## Strategy

The default objective is sustained visible Output. Health and Dignity normally operate around 2–3 each as an aggressive team policy, not a known safety threshold. Use surplus reserves for worthwhile productive gains; do not spend resources merely to restore high wellbeing. Keep incidental gains and never deliberately lower a statistic without benefit.

The shared priority contract is in `manifest.json` under `instruction`; install the manifest and five Skills together:

1. P0: official constraints and confirmed state, including phase, choices and Energy.
2. P1: credible failure before another effective remedy, including imminent dismissal.
3. P2: active performance recovery.
4. P3: sustained Output.
5. P4: broader career development and remaining-horizon planning.

These are instructions for one agent, not runtime-enforced scheduling or multiple agents. Apply the highest active priority proportionately, then use remaining resources productively. A low statistic alone does not automatically activate P1; a concrete warning or credible deterioration may justify an exception to the operating band.

## Skill responsibilities

| Skill | Use |
| --- | --- |
| `plan-growth-and-promotion` | Maintain priorities, quarterly planning and the career horizon |
| `drive-sustained-output` | Compare productive routes and acceptable costs |
| `recover-performance` | Revise and track the plan after weak reviews or capability warnings |
| `manage-risk-and-energy` | Select current choices and execute the actual Energy budget |
| `review-and-learn` | Verify consequential effects and correct unsupported expectations |

Use one compact shared summary and brief English notes. Ordinary turns do not need five separate analyses. Keep the official runner and identity prompt unchanged.

## Local use and submission status

Use the official pinned JiuwenSwarm 0.2.4b3 environment with `mode: agent`. From the repository root, `uv run python -m career_sim_runner play --submission example_preliminary_structure` explicitly starts a game and uses API credit. This update does not run that command.

For a final submission, copy this directory to the required top-level `solution/` folder, supply the team's real English presentation video, update the decision report with any subsequent results, and follow `docs/submission.rst`. A final validation check will currently report the missing video; no placeholder video is presented as a completed deliverable.

The previous run motivated this redesign. This revised strategy has not been played, so its score, stability and token cost remain unvalidated. See `design/skills_design.md` and `design/decision_report.md` for evidence and limitations.

## Lean instruction update

Shared rules are consolidated in the manifest. Ordinary action notes normally stay within 40 words, consequential quarterly or assessment notes within 100, and the shared checkpoint summary within 180. These are soft output guidelines; required observations and outcome, budget and phase checks remain necessary. Read unchanged Skills only while needed content is absent, and retrieve only missing decision-relevant logs. No runtime or accounting changes are included. Agent-facing whitespace word count decreased from 3,127 to 1,453 (53.5%); this is not a measured token reduction. No new game was run.
