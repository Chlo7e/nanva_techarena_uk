# LLM Agent for Long-Horizon Planning

How should an agent spend a limited budget when an action that looks good today can leave too little for tomorrow? For [Tech Arena UK 2026](https://techarena-uk.hydro.ac/), our team designed a policy for one LLM agent making decisions over 48 simulated months. Each quarter brings three units of energy. Unused energy expires.

We wrote the [agent instructions](solution/manifest.json) and [five natural-language skills](solution/README.md) for JiuwenSwarm 0.2.4b3. The competition supplied the simulator and participant runner.

## What the agent does

**Plans across two quarters.** V3.8 starts with a target of three units for project work, two for learning and one for networking. Each quarter has its own budget. If a learning action costs two units, saving one unit in each quarter will never pay for it. The agent must reserve both units in the same quarter.

**Replans after an action.** The agent checks the next observation against the expected outcome. If an action consumes energy without producing the expected benefit, it records the cost, revises the remaining plan and gives less weight to that prediction in similar situations.

**Tracks unresolved risks.** A positive performance review does not establish that a trust issue has been resolved. The agent keeps the warning active until it has taken corrective action and receives relevant evidence of recovery.

## Local evaluation

An early three-skill prototype scored 28.84 points before its run ended in month 24. In a separate run, the five-skill V3.8 policy completed **all 48 months** and scored **71.17 out of 100**.

Two versions have detailed score records. Compared with the V3.1 run, the V3.8 run gained 2.22 game points, mainly through risk control and wealth. It also finished one career level lower and used 8.9% more tokens.

Each version is represented by one local run, so average performance remains unknown. The [experiment notes](evaluation/README.md) include the early prototype, intermediate failures, score breakdown and limits of the evidence. Official competition scoring combines multiple runs with a separate review of the skill documents.

## Explore the project

| Question | Where to look |
| --- | --- |
| How are conflicting objectives prioritised? | [Planning policy](solution/skills/plan-growth-and-promotion/SKILL.md) |
| When does the agent change its plan? | [Feedback and memory](solution/skills/review-and-learn/SKILL.md) |
| What makes a risk urgent? | [Risk and energy rules](solution/skills/manage-risk-and-energy/SKILL.md) |
| Why did the strategy change? | [Decision report](solution/design/decision_report.md) |
| What was evaluated? | [Run summaries](evaluation/v3.8/results.json) and [runtime file hashes](evaluation/v3.8/runtime_sha256.json) |

## Running the simulation

The strategy and recorded results can be inspected offline. Live play requires a configured model, a compatible environment and authorised API access. The original competition credentials were time-limited. Running a simulation can incur charges. See the [environment notes](docs/quickstart.rst) before attempting a run.

This repository documents the team's work. The archive omits raw run logs and the competition presentation. The [participant runner](https://github.com/RAI-Internal/techarena-career-sim) and generic template come from the competition. See the original [MIT licence](LICENSE).
