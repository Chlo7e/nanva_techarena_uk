# Nanva Career Agent — Final Version

Nanva is a single-agent career strategy built from five coordinated English Skills for JiuwenSwarm **0.2.4b3**. The agent aims to create useful work, develop capability and collaboration, pursue advancement, respond to evidenced danger, and finish the 48-month simulation with useful remaining resources.

## Final Version — evaluated V3.8

The **Final Version** is in [`solution/`](solution/README.md), ready for the remaining presentation video. It is the selected **V3.8 Two-Quarter Investment** strategy. The directory name matches the required top-level folder in the submission ZIP. Its `manifest.json` and all five `SKILL.md` files are byte-identical to the V3.8 candidate evaluated in run `20261101T215432Z`.

V3.8 completed 48 months at **L5**, with **71.17** game points. Its game and token components contribute **64.15** points under the automated-score weights, before document quality. These are results from one local run, not an official three-run average.

The strategy starts ordinary two-quarter windows at **3 Energy for delivery, 2 for learning and 1 for networking**. Each quarter still has a separate 3-Energy budget. Actual compound gains may cover a supporting need; urgent risk and the final two quarters' Health/Dignity recovery take precedence. The allocation is adjustable, not a compulsory repeating action sequence or a claim of optimality.

| Skill | Responsibility |
| --- | --- |
| [plan-growth-and-promotion](solution/skills/plan-growth-and-promotion/SKILL.md) | Shared priorities, feasible investment windows, advancement and remaining opportunities |
| [manage-risk-and-energy](solution/skills/manage-risk-and-energy/SKILL.md) | Legal resource execution, risk triggers and exit, separate recovery policies |
| [drive-sustained-output](solution/skills/drive-sustained-output/SKILL.md) | Useful contribution and delivery, learning and collaboration trade-offs |
| [recover-performance](solution/skills/recover-performance/SKILL.md) | Diagnose weak feedback and revise ineffective corrective plans |
| [review-and-learn](solution/skills/review-and-learn/SKILL.md) | Verify actual effects and retain one compact current-run summary |

All five complete bodies must load before `new_game`. They guide one agent; they are not separate agents.

## Document architecture

```text
solution/
├── manifest.json
├── README.md
├── design/
│   ├── skills_design.md
│   └── decision_report.md
├── skills/
│   ├── plan-growth-and-promotion/SKILL.md
│   ├── manage-risk-and-energy/SKILL.md
│   ├── drive-sustained-output/SKILL.md
│   ├── recover-performance/SKILL.md
│   └── review-and-learn/SKILL.md
└── presentation.mp4                    # Pending: team's English video
```

`manifest.json` defines startup and shared instructions. `skills/` contains the five decision procedures. `design/` explains the architecture, development evidence and trade-offs. The README is the entry point for reviewers.

## Recorded local results

| Version | Run ID (UTC) | Months | Level | Game score | Total tokens | Token efficiency / 100 | Game + token contribution |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| Original V3.1 | 20261101T155132Z | 48 | L6 | 68.95 | 52,752,831 | 76.04 | 62.76 |
| **V3.8** | **20261101T215432Z** | **48** | **L5** | **71.17** | **57,470,364** | **72.11** | **64.15** |

The last column is `0.80 × game score + 0.10 × token efficiency`, excluding the remaining 10% document component. The report's `competition_partial_score` already multiplies game score by 0.7 and is not used in this calculation. Official live-play and token scores average three runs of a version. One comparison does not establish a stable improvement or a causal effect of the allocation policy.

[Recorded metrics](evaluation/v3.8/results.json) · [Runtime SHA-256 values](evaluation/v3.8/runtime_sha256.json) · [Five-Skill startup evidence](evaluation/v3.8/startup_verification.json)

Raw events and transcripts are retained locally. The earlier V3.1 files remain available in [commit b21077b](https://github.com/Chlo7e/nanva_techarena_uk/tree/b21077ba7565074d3d44f42c6f607d4a89af0206/example_preliminary_structure).

## Prepare the final submission

**Status: code and written documents prepared; the team's English `presentation.mp4` is still pending.** The package is not ready for final upload until the real video is added and full validation passes. Do not use the empty video in `example_submission_structure/`.

The tracked `solution/` directory already contains the final strategy and written documents. Add the team's video, validate, then package it:

```bash
cp /path/to/your/presentation.mp4 solution/presentation.mp4
uv run python -m career_sim_runner validate --submission solution
zip -r nanva-final.zip solution -x '*/.DS_Store' '*/__MACOSX/*'
```

The ZIP must contain one top-level `solution/` directory. Include its manifest, README, both design documents, five Skills and the real English video of at most ten minutes. Keep experiment records, machine configuration and local launchers outside the ZIP. See the [Final Version README](solution/README.md) for video topics and local-play instructions.

## Official resources

- [Competition rules and scoring](https://techarena-career-sim.readthedocs.io/en/latest/competition-rules.html)
- [Submission requirements](https://techarena-career-sim.readthedocs.io/en/latest/submission.html)
- [Environment setup](https://techarena-career-sim.readthedocs.io/en/latest/quickstart.html)
- [Competition website](https://techarena-uk.hydro.ac/)

This repository also retains the official participant runner and generic submission template. The final strategy is in `solution/`; the generic template is not the team's submission.
