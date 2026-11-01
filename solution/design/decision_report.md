# Decision Report — Final Version

Strategy version: V3.8 Two-Quarter Investment.

## What we wanted the agent to become

Our objective is an ambitious contributor who creates useful work, develops capability and collaboration, and turns demonstrated contribution into responsibility and income. The agent must also recognise when a specific threat requires intervention and when the remaining horizon changes the value of an investment. Neither constant recovery nor constant work is sufficient on its own.

We use public rules and current-session tool feedback to make those choices. Costs, available actions, phase and observable effects constrain the plan. Unknown promotion mechanisms and latent risks remain unknown; we do not encode event-answer mappings, inspect simulator internals or turn ending-score contributions into marginal action formulas.

## What development taught us

Earlier development exposed several different problems. Complete Skill loading had to be made an explicit startup requirement: a listed name or description is not a loaded decision procedure. Once loading worked, poor choices still required a strategy diagnosis rather than another loading change.

Risk follow-through needed to outlast reassuring language. A confirmed incident and a fresh warning are different evidence, and a later smile does not undo either. We therefore retained incident history, explicit escalation triggers, supported mitigation and evidence-based exit conditions. Recovery and risk management remain separate: high Health and Dignity cannot establish that trust risk has been resolved.

Resource allocation also needed component-level reasoning. Pure recovery at the public maximum wastes its recovery component, but capped Dignity does not invalidate an action's useful Network or Output gain. A plan should change when observed gains differ from its assumptions. The agent must observe after an Energy action and revise the remaining budget, rather than execute a stale sequence.

The ending raised a timing problem. A completed career review cannot be improved by later Output, even while the game's ending score is still pending. We made that distinction explicit and retained a separate final-two-quarter recovery plan. Month 45 planning protects work that cannot fit in the final 3E budget; Month 48 decisions use actual gaps and remaining actions.

V3.7's strict ordering then exposed a different design risk: if the first Output difference always wins, useful learning or networking can repeatedly lose their place. Adding the word "aggressive" does not specify how to compare those investments. V3.8 expresses our preference as feasible investment over time, with delivery leading overall and genuine supporting commitments.

## Why V3.8 uses an adjustable 3/2/1 allocation

The ordinary two-quarter starting point is 3E delivery, 2E learning and 1E network. It is a team policy hypothesis, not an official ratio or measured optimum. The two separate 3E budgets, actual action costs and legal phases remain binding. A 2E need cannot be paid with two disconnected 1E leftovers.

Observed compound gains can cover a supporting purpose without forcing a redundant dedicated purchase. Only relevant current-window progress matching the proposed useful benefit counts. Praise, large totals and future promises do not. Energy spending and realised benefit are separate: an ineffective action consumes its budget but does not establish the intended gain.

This makes the allocation adaptive without letting every small Output advantage erase support. Specific delivery commitments, time-limited advancement, active danger or justified recovery can revise the plan. The agent records the concrete reason and remaining route, and changes the next plan after repeated misses instead of accumulating purchase debt.

The once-only first-quarter learning slot remains a bounded team choice. Its value is not guaranteed and zero gain does not trigger a repeat. The early recovery stopping point of 7 likewise expresses willingness to spend; it is not a safety line or a requirement to keep resources at 7. The final-two-quarter goal of 10 is subordinate to urgent danger and feasibility.

## Observed results and their limits

The selected V3.8 run is `20261101T215432Z`. It completed all 48 months, reached L5 and returned a quantitative score of 71.17. The report records Wealth 44, combined Health/Dignity 20, Skill 116, Network 46 and Risk Control contributing 8/10. Startup events verify all five complete Skill bodies before `new_game`.

| Recorded local run | Level | Game score | Total tokens | Token efficiency / 100 | Game + token contribution |
| --- | --- | ---: | ---: | ---: | ---: |
| Original V3.1 — 20261101T155132Z | L6 | 68.95 | 52,752,831 | 76.04 | 62.76 |
| V3.8 — 20261101T215432Z | L5 | 71.17 | 57,470,364 | 72.11 | 64.15 |

The last column applies the published 80% game and 10% token weights and excludes document quality. V3.8's total tokens divided by 48 gives 1,197,299.25 tokens per month; its token efficiency is 72.10803. Its unrounded game-plus-token contribution is 64.146803. The report's `competition_partial_score` is not the game input for that calculation.

The V3.8 run scored higher overall despite a lower final level and worse token efficiency than the recorded V3.1 run. That supports selecting this completed candidate for submission, not claiming better promotion, lower cost, reliable survival or a causal benefit from one particular rule. These are individual local runs. Official evaluation uses three-run averages, and document quality and any expert review remain separate.

The release preserves the evaluated manifest and all five Skill bodies exactly. Documentation was revised after the run to describe the final design and observed result. The separate book-derived branch and local parallel-run isolation tooling are not part of these Skills.

## Generality, limitations and the agent–Skill relationship

The procedures depend on observable properties: workload, supported gains, affordability, distinct warnings, remedy timing and remaining opportunities. They do not depend on recognising a development story's exact wording. If costs or options change, the current menu governs, budgets are replanned and unsupported expected gains lose credit. If review timing differs, issued outcomes and actual remaining opportunities govern the decision.

Robustness remains limited by interpretation. The model can overestimate a benefit, misclassify a warning, compress away an important fact or fail to follow an instruction it successfully loaded. The 3/2/1 preference can also be inefficient in a changed environment. More constraints add context and can make trade-offs harder. Our feedback and concise-summary rules address these problems but do not eliminate them.

We think of the agent as a player and the Skills as its coach. Skills give it a game plan, division of responsibilities, situational checks and a way to learn from feedback. The player still has to interpret the situation and execute. A coach that gives only prohibitions can produce hesitation; one that gives only ambition does not resolve resource conflicts. Good Skills make the intended behaviour concrete while leaving room for evidence-based adaptation. They are guidance, not a runtime guarantee or a substitute for measured results.

No custom scripts or external reference files are included because these decisions rely on the current official observation and menu. A fixed answer table would not solve the generalisation problem. The five Skills and manifest provide the necessary procedures directly, with one current-run summary rather than a growing external knowledge store.

## Submission status

The code and written documents are prepared. The team's real English `presentation.mp4` is still pending and must be added before final validation and ZIP submission. Its absence is a packaging blocker, not a missing requirement that the organisers will supply.
