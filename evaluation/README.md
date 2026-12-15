# Local evaluation

The simulator produces a game score, a survival duration and a career level for each run. Each row below describes one local run. The versions changed in several ways, and the table does not estimate the effect of any single design choice.

## Development history

| Policy | Run ID in UTC | Months reached | Level | Game score | Outcome |
| --- | --- | ---: | --- | ---: | --- |
| Early three-skill prototype | `20261031T140046Z` | 24 | L1 | 28.84 | Ended after a second weak review |
| Initial five-skill candidate | `20261031T215047Z` | 35 | L4 | 44.53 | Health reached zero |
| V0 | `20261031T234400Z` | 48 | L5 | 64.96 | Completed |
| V3 | `20261101T010927Z` | 45 | L4 | 48.33 | Trust crisis |
| V3 with a check that all five skills loaded | `20261101T023531Z` | 36 | L4 | 43.42 | Trust crisis |
| V3.1 | `20261101T155132Z` | 48 | L6 | 68.95 | Completed |
| V3.8 | `20261101T215432Z` | 48 | L5 | 71.17 | Completed |

The [earlier development log](https://github.com/Chlo7e/nanva_techarena_uk/blob/845d629d9b13f8f47c27e048272aea27b4c8fb60/README.md#local-experiment-results) records the first six rows. The first prototype already used three skills. V0 was the team's named baseline. The [machine-readable results](v3.8/results.json) contain detailed summaries for V3.1 and V3.8 only. No raw transcripts are included.

Both V3 runs ended in a trust crisis, including the run with the loading check. That observation led the team to examine what happened after a warning. The [revised policy](../solution/skills/manage-risk-and-energy/SKILL.md) keeps an issue open until the agent has acted on it and later feedback supports recovery.

## Comparing the two completed runs with detailed records

| Weighted contribution to game score | V3.1 | V3.8 | Change in points |
| --- | ---: | ---: | ---: |
| Career level | 18.00 | 15.00 | −3.00 |
| Wealth | 8.45 | 11.00 | +2.55 |
| Health and dignity | 15.00 | 15.00 | 0.00 |
| Professional skill | 15.00 | 14.50 | −0.50 |
| Risk control | 4.00 | 8.00 | +4.00 |
| Workplace network | 8.50 | 7.67 | −0.83 |
| **Game score** | **68.95** | **71.17** | **+2.22** |

The largest positive difference was in risk control. Career level fell from L6 to L5. In this pair of runs, the higher game score came with a lower final career level.

| Resource use and scoring | V3.1 | V3.8 |
| --- | ---: | ---: |
| Total tokens | 52,752,831 | 57,470,364 |
| Tokens per simulated month | 1,099,017 | 1,197,299 |
| Token efficiency out of 100 | 76.04 | 72.11 |
| Game and token subtotal out of 90 | 62.76 | 64.15 |

The last row applies the competition weights to one local run using `0.80 × game score + 0.10 × token efficiency`. It excludes document quality. The runner also exports a field named `competition_partial_score`, which is 70% of the game score. The subtotal above uses the unscaled game score.

Under the [competition rules](../docs/competition-rules.rst), official evaluation averages three live runs per version and includes document quality. A single game score cannot establish an official total or a leaderboard position.

## What can be checked offline

The [hash record](v3.8/runtime_sha256.json) covers the manifest and five skill files. The [startup record](v3.8/startup_verification.json) lists the sequence number and digest of each skill returned before the simulation began. These records let a reader check file identity and loading order. They cannot show whether the model followed every instruction throughout the run.

[Earlier V3.1 policy](https://github.com/Chlo7e/nanva_techarena_uk/tree/b21077ba7565074d3d44f42c6f607d4a89af0206/example_preliminary_structure) · [V3.8 policy](../solution/README.md) · [Design decisions](../solution/design/decision_report.md)
