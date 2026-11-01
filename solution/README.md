# Nanva Career Agent — Final Version

**Strategy version: V3.8 Two-Quarter Investment.**

Team **nanva** submits five English Skills for one JiuwenSwarm **0.2.4b3** agent. The agent should create useful results, build capability and collaboration, pursue advancement, and respond to concrete threats without making comfortable resource balances its everyday goal.

The manifest and five Skill bodies in this candidate are unchanged from the evaluated V3.8 runtime. This README and the two design documents were updated after the run to explain the final design and record observed results.

## How the Skills work together

| Skill | Owned decision |
| --- | --- |
| plan-growth-and-promotion | Shared P0–P4 priorities, investment windows, advancement and endgame timing |
| manage-risk-and-energy | Risk escalation and exit, Health/Dignity policy, actual costs and legal execution |
| drive-sustained-output | Compare useful contribution, learning and collaboration against costs and timing |
| recover-performance | Diagnose weak feedback and change a failing corrective approach |
| review-and-learn | Confirm effects, preserve unresolved concerns and update one compact summary |

Before `new_game`, the agent must call `skill_tool` for all five names and receive each full body. Descriptions do not count. Missing, failed, stale or incomplete returns block startup. Loaded content is reused; only missing content is reloaded after context loss.

## Decision approach

P0 enforces official rules and available actions. P1 handles evidenced threats and its explicit warning triggers. Ordinary advancement then uses consecutive two-quarter windows with an adjustable starting allocation of **3E delivery / 2E learning / 1E network**. Each quarter still has its own 3E budget; Energy cannot carry over. A small Output advantage must not repeatedly erase useful supporting investment.

Only actual, relevant current-window gains can cover an unspent supporting need. Main and story actions have no invented Energy price. Count each benefit once; praise, high totals and future promises are not coverage. Keep an uncovered 2E action affordable in a real quarter, and revise infeasible allocations rather than creating catch-up debt.

Quarter 1 includes one 2E Skill learning action, subject to P0/P1 and affordability. The remaining 1E prefers useful delivery before networking; this narrow exception does not become a recurring bundle. Confirmed execution completes the learning slot even if its gain is zero.

Health and Dignity are assessed separately. In Months 1–42, routine recovery stops at 7, but recovery below 7 is not automatic and justified protection can exceed it. This is a team spending filter, not an official safety threshold. Months 43–48 reserve capacity to finish both resources at 10 when feasible: plan both budgets at Month 45 and close actual gaps at Month 48. Urgent danger still takes precedence. Never buy pure recovery at the public maximum, and retain useful components of compound actions when another component overflows.

Persistent or severe risk warnings trigger targeted follow-through. Improvement requires executed mitigation and later relevant feedback; generic praise cannot clear trust risk or erase confirmed incidents. After every Energy action, confirm success and observe before selecting another action. Later actions cannot improve an already issued career review.

The Skills use official tools and current-session evidence. No custom scripts, external reference files or event-answer tables are required. The manifest preserves concise action notes, progressive context and one replaced summary, while allowing necessary verification and critical history to exceed soft length targets.

## Observed local result

Run **20261101T215432Z** completed **48 months** at **L5**, with a game score of **71.17**. It used **57,470,364 total tokens**, or **1,197,299.25 per survived month**, giving token efficiency **72.10803/100** under the published rule. Game and token components contribute **64.146803/100** before document quality. All five complete Skill returns were verified before `new_game`.

The ending report records Wealth 44, combined Health/Dignity 20, Skill 116, Network 46 and a Risk Control contribution of 8/10. Original V3.1's recorded comparison run scored 68.95 at L6 and used fewer tokens. V3.8's higher game result therefore does not imply better promotion or token efficiency. These are individual local runs, not official three-run averages or proof of a generally optimal policy.

## Run and package

From the official participation repository with the pinned environment configured:

```bash
uv run python -m career_sim_runner play --submission solution
```

This starts a real model-backed game and incurs API usage. Local play may omit the video. Final submission may not.

This directory is the tracked `solution/` submission. Add the team's real English `presentation.mp4` here, then run from the repository root:

```bash
uv run python -m career_sim_runner validate --submission solution
zip -r nanva-final.zip solution -x '*/.DS_Store' '*/__MACOSX/*'
```

**The video is currently pending.** It must be at most ten minutes at original playback speed and answer, in order: Skill design reasoning; an earlier log finding and subsequent change; why scripts/references were or were not used; generality and robustness; and the relationship between the agent and its Skills. All submitted material must be English.

The ZIP contains one top-level `solution/` with `manifest.json`, `README.md`, `presentation.mp4`, both `design/` documents and all five Skill directories. Do not include raw run logs, databases, credentials or local parallel-run launchers. The official submission requirements remain authoritative.
