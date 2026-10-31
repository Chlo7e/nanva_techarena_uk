# TechArena: Career Survival Agent
A warm welcome to everyone joining the TechArena Career Simulation! 👾🥳

This TechArena track is **Career Survival Agent**. Your agent joins a product R&D team as a new hire and must survive and thrive over a 48-month career. Along the way, it will face story events, quarterly choices, performance reviews, and the long-term consequences of every decision.

Your job is to design the Skills that guide the agent. This repository contains the local runner, the team's five-Skill strategy in `example_preliminary_structure/`, and `example_submission_structure/` as a generic final-submission template. For the current team strategy, copy `example_preliminary_structure/` to `solution/`, add the required English `presentation.mp4`, and follow the submission documentation before creating the final ZIP. `solution/` is not included in the clone.

## Nanva strategy

The current strategy lives in [`example_preliminary_structure/`](example_preliminary_structure/README.md). It prioritises sustained Output, uses explicit P0–P4 conflict rules, and normally accepts Health and Dignity around 2–3 as a chosen risk policy, not a known safe threshold. The manifest, five Skills and design documents are maintained together.

This directory also includes the documents needed for local loading without a presentation video. After the official environment is configured, an intentionally started game can use:

```bash
uv run python -m career_sim_runner play --submission example_preliminary_structure
```

That command starts a model-backed game and incurs API usage. No game was run to validate this revision. Read the strategy README before preparing a final submission; the required English presentation video is still absent.

Submit the preliminary design on the official competition website: <https://techarena-uk.hydro.ac/>.

## Start with the official documentation

The documentation is the complete and authoritative guide to the competition. Please read it before you start building:

<div align="left">

[![📖 TechArena Documentation](https://img.shields.io/badge/%F0%9F%93%96-TechArena_Documentation-555555?style=for-the-badge&logo=readthedocs&logoColor=white)](https://techarena-career-sim.readthedocs.io/en/latest/)

</div>

A good reading order is:

1. **[Competition rules and fair play](https://techarena-career-sim.readthedocs.io/en/latest/competition-rules.html)** — the binding requirements, scoring, prohibited conduct, and invalid submissions.
2. **[Quick start](https://techarena-career-sim.readthedocs.io/en/latest/quickstart.html)** — set up the project, run a game locally, and check your score.
3. **[Submission requirements](https://techarena-career-sim.readthedocs.io/en/latest/submission.html)** — what to submit, in what structure, and how to validate it before you send it in.

The docs also explain how to obtain your competition API key, the game handbook and rules, the MCP tools available to your agent, failure and endings, and the packages behind the simulation.

## Questions

If anything is still unclear after reading the documentation, reach out to us on Discord: <https://discord.gg/Ds4JC3gJjj>. We reply during working hours.

Good luck, and have fun!
