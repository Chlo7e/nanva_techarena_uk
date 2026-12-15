# Agent policy for the 48-month simulation

The [manifest](manifest.json) sets shared priorities for a single JiuwenSwarm 0.2.4b3 agent. Five natural-language skills guide its decisions. Before starting a game, the agent requests each skill in full and checks that all five responses arrived.

| Skill | Decision it supports |
| --- | --- |
| [Planning](skills/plan-growth-and-promotion/SKILL.md) | Which actions need a place in this quarter or the next? |
| [Risk and energy](skills/manage-risk-and-energy/SKILL.md) | Which warnings need action now, and what can the agent afford? |
| [Sustained output](skills/drive-sustained-output/SKILL.md) | How does immediate project work compare with learning or collaboration? |
| [Performance recovery](skills/recover-performance/SKILL.md) | What should change when a previous intervention fails? |
| [Review and learning](skills/review-and-learn/SKILL.md) | Which predicted effects actually occurred, and which problems remain open? |

## A planning example

Suppose the agent has one energy unit left this quarter and expects a useful learning action to cost two. It cannot carry the spare unit into the next quarter. It can use the remaining unit for a feasible current action and reserve two units together next quarter. If a story event already delivers the required benefit, the next observation can justify reallocating that reservation.

The policy starts each ordinary two-quarter window with three units for delivery, two for learning and one for networking. This is a planning preference. The actions the simulator offers, urgent risks and the remaining time can all change the allocation.

## Feedback and recovery

After an energy action, the agent checks whether it succeeded, requests a fresh observation and updates the remaining budget. It tracks costs separately from confirmed gains. A failed investment still consumes energy.

The agent records unresolved warnings in a short summary that it replaces after each update. It reduces the priority of a risk only after a relevant intervention and fresh evidence of improvement. During the final two quarters it plans separately for health and dignity, since one final budget may be too small to restore both.

## Implementation and evidence

The policy uses the competition tools and the current session's observations. Its decision logic is in the manifest and skill files. The simulator and participant runner are separate components.

- [Design of the five skills](design/skills_design.md)
- [Decision report](design/decision_report.md)
- [Local results and limitations](../evaluation/README.md)

The evaluated V3.8 runtime consists of the manifest and the five skill files. The explanatory documents were edited after evaluation. The archive omits the competition video and raw logs.

## Local play

With the [competition environment](../docs/quickstart.rst) configured and authorised API access, run the following command from the repository root. It uses a live model and can incur charges.

```bash
uv run python -m career_sim_runner play --submission solution
```

Local play does not require a video. The competition packaging validator separately checks for a presentation, so it is not a test of whether this archive can be inspected offline.
