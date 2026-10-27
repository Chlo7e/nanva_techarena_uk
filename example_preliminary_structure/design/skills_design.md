# Skills Design

## Task understanding and objective

Career Survival Agent is a 48-month decision problem under incomplete information. Monthly story choices affect current statistics and may have delayed consequences. Quarterly Energy actions and one optional main action support career development. Six-month performance reviews and promotion windows provide broader feedback. Exact action magnitudes, assessment formulas, and most failure conditions are not published.

Our objective is to improve expected final career outcomes while prioritising urgent threats to continued play. Promotion is valuable for career level and future salary, but its value must be considered alongside wealth, Health and Dignity, Skill, risk control, and Network. We do not assume known weights for these ending dimensions.

The central design principle is to learn from normal gameplay and use that learning immediately. The agent predicts important outcomes, compares them with official feedback, and updates provisional estimates. It does not deliberately approach failure to discover a threshold. Early and middle stages favour worthwhile, recoverable growth risks; later decisions favour benefits that can materialise before the ending. This transition depends on state and remaining opportunities rather than a fixed month.

## Platform and Skill responsibilities

The design uses JiuwenSwarm 0.2.4b3 in single-agent mode (`"mode": "agent"`). Three Skills organise the responsibilities of the same agent; they do not create or coordinate teammate agents.

| Skill | When used | Main information | Decision contribution |
| --- | --- | --- | --- |
| `review-and-learn` | Meaningful feedback, significant warnings/deterioration, material prediction errors, assessments, or decision-relevant uncertainty | Previous predictions, state changes, logs, and current-run history | Revised effect estimates, confidence, unresolved consequences, and implications for the next decision |
| `manage-risk-and-energy` | Before story choices and quarterly actions; after warning or deterioration | Current state, risk trends, available choices, Energy budget, learning notes, and growth priority | Ranked urgent threats, an appropriate intervention, a story response, or an Energy allocation |
| `plan-growth-and-promotion` | Quarterly main-action phase and after assessment feedback | Current level, time at level, remaining months, sustained trends, assessment outcomes, and risk summary | A main action and a next-period growth priority, including evidence that would justify revising it |

This division separates learning, immediate decisions, and longer-term planning while keeping one shared decision context. It avoids repeating a full strategic review for every minor event.

## Information and decision flow

The agent uses the public handbook and the official interface: `new_game`, `observe`, `take_action`, `check_latest_logs`, and `show_employee_handbook`. The official log resource may also be used where supported. A session is started when required by the run workflow; the evaluated agent does not restart to replace an unfavourable outcome.

1. Reuse a current observation of state, event, and available choices when sufficient for the decision; otherwise use `observe`. Read official logs only for missing decision-relevant feedback or clarification.
2. Review decision-relevant evidence and inferences when the review conditions apply, without a full review after every minor action. Compare predictions with results and update provisional hypotheses. Keep unexplained outcomes distinct from decision errors.
3. Assess urgent risks using severity, deterioration, duration, warnings, and the next realistic intervention opportunity. Risk mitigation overrides growth when necessary.
4. Select the action appropriate to the phase. Monthly choices compare immediate benefits and supported delayed consequences. Quarterly Energy uses published costs and the observed remaining balance, first addressing urgent threats and then generally supporting growth. The main action targets the most plausible promotion bottleneck when evidence supports one; otherwise it is chosen for broader long-term value.
5. Record a concise rationale and important prediction in the action note. Use subsequent decision-relevant feedback to update the shared learning summary.
6. After assessment, reconsider the next-period priority. A missed promotion alone does not justify abandoning a still-supported strategy. After promotion, reassess requirements at the new level.

The shared notes contain only decision-relevant hypotheses, supporting or conflicting evidence, confidence, unresolved effects, and the current priority. Related later feedback reopens pending questions; resolved items that no longer matter are removed. Notes do not replace the official state or establish hidden facts. Published rules remain distinct from direct observations and provisional causal hypotheses; no inferred hidden threshold or formula is treated as a known rule, and estimates are rebuilt from official feedback in each run. These distinctions guide reasoning rather than mandatory labels or numerical confidence scores. Notes rely only on available context and official action notes/session logs; persistence is not assumed.

## Learning and risk trade-offs

The agent checks whether repeated actions have consistent, diminishing, delayed, or state-dependent effects. It accounts for intervening events, other actions, settlement, and visible bounds before attributing a change to an action. Reliability is assessed for each claim and decision, without a fixed observation count. Uncertainty is expressed through qualitative estimates or supported ranges rather than invented precision. A baseline using published effect directions, current official state and choices, warnings, deterioration, and recovery opportunities remains available without historical learning.

Performance and promotion are analysed separately. Skill, Network, and Output are relevant public indicators, but the agent does not assume that they are the only factors or that their weights are fixed and linear. A successful or unsuccessful assessment cannot reveal an exact formula by itself.

When actions have similar safety and expected benefits, the more informative action is preferred. Otherwise, learning remains secondary to useful play. The agent accepts low but manageable statistics and avoids unnecessary recovery during growth stages. Actions supporting both growth and recovery are compared by estimated benefit, not by the number of positive labels. Near the ending, recovery may be worthwhile for final outcome quality even without an immediate survival threat.

## Principal risks and intended safeguards

| Risk | Intended response |
| --- | --- |
| Attributing an aggregate change to the wrong action | Check intervening causes and comparable observations; preserve uncertainty when attribution is unresolved. |
| Becoming overconfident about unknown failure conditions | Consider deterioration and recovery timing, not only current values; absence of warning or failure is not proof of safety. |
| Missing accumulated or delayed consequences | Retain short, evidence-based notes about unresolved effects and revisit them when related feedback arrives. |
| Overreacting to one poor result | Distinguish prediction error, decision error, and unexplained outcomes; revise when evidence warrants, immediately when risk is urgent. |
| Overinvesting in promotion or late growth | Compare remaining payoff time and other ending dimensions; do not assume known scoring weights. |
| Excessive calls, notes, or repeated analysis | Reuse summaries, query missing information selectively, and reconsider plans only when relevant evidence changes. |
| Overfitting development events or inferred parameters | Use current-run evidence and general decision criteria, without fixed event answers or unpublished numbers encoded as known rules. |

## Preliminary status and validation plan

This is an initial design based on the public documentation and our intended strategy. It has not yet been validated through an actual game run, and no experimental performance claims are made.

After setup and API access, local runs will be used to inspect decision traces, warning responses, prediction errors, promotion planning, token usage, and ending contributions. Failures may reveal weaknesses in the decision procedure; revisions will improve that procedure rather than hard-code hidden thresholds or event answers. Further runs will check whether improvements hold across different observed situations.

No executable scripts or separate reference files are proposed for these Skills. The current design relies on concise natural-language instructions and official tools. It does not access internal packages, simulation databases, or closed evaluation data. All submission documents and agent-facing instructions are in English.
