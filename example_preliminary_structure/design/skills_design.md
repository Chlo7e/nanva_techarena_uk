# Skills Design

## Objective and evidence

Career Survival Agent is a 48-month sequential decision problem with incomplete information, monthly story choices, quarterly Energy and main actions, and six-month performance reviews. This design prioritises sustained visible Output while retaining a credible route to continued employment and the ending. Output is an operational priority, not an assertion that it alone determines performance or final score.

The first supplied run ended at month 24 through a second weak half-year review. Its agent repeatedly described Output as a constraint but kept selecting the same main action without demonstrating sustained improvement. That motivates stronger effect verification and a distinct performance-recovery procedure. This revision has not been tested in a new game; the exact installed Skill version of the first run is not established by the supplied files.

## Single-agent responsibilities

Use JiuwenSwarm 0.2.4b3 with `mode: agent`. Five Skills organise one agent's decisions; no teammate execution is required.

| Skill | Trigger | Contribution |
| --- | --- | --- |
| `plan-growth-and-promotion` | Quarterly planning, assessments, promotion or changed horizon | Quarterly coordination and one current career objective; shared priorities live in the manifest |
| `drive-sustained-output` | Quarterly resource planning or meaningful delivery opportunity | Productive route, affordable trade-off and expected observable benefit |
| `recover-performance` | Weak grade, capability warning or failing corrective plan | Concrete plan revision and recovery checkpoint |
| `manage-risk-and-energy` | Story or Energy choice | Legal execution, actual budget and proportionate risk management |
| `review-and-learn` | Consequential feedback, mismatch, warning or assessment | Confirmed effects, uncertainty and corrected expectations |

## Conflict resolution

Official instructions and competition requirements always govern. Smaller priority numbers take precedence only within their defined scope:

- P0 validates constraints and evidence: confirmed state, actual choices, phase and affordability override a plan or assumed gain. It does not determine the strategic objective or justify indefinite investigation.
- P1 addresses credible failure before the next effective remedy. Health, dignity, hidden risk, isolation, finances and imminent dismissal are compared by severity, credibility, timing and remaining remedies. No category automatically wins.
- P2 corrects weak performance while recovery is active. It may use Output investment or another response supported by the review's concerns.
- P3 pursues sustained Output as the normal objective.
- P4 coordinates enabling investment, promotion and benefits achievable before the ending without displacing a higher active priority.

Satisfy the higher-priority need proportionately, then devote remaining resources to lower priorities. For competing urgent threats, prefer a useful combined remedy where feasible; otherwise consider which intervention opportunity expires first. Remove urgent overrides when controlled. A last-chance employment warning remains prominent until later assessment feedback supports de-escalation or play ends.

## Aggressive Health and Dignity policy

The team chooses 2–3 as the normal operating band for each statistic. This is a risk preference, not a published failure threshold, a recovered hidden rule or a guarantee of safety.

- Above 3, do not use dedicated recovery merely to raise that value. Prefer worthwhile productive opportunities with tolerable costs.
- At 2–3, accept the reserve without treating the number alone as an emergency or restoring it toward 5–10.
- Below 2, seek a proportionate remedy toward the band while comparing competing urgent threats and actual options.

Consider cumulative credible losses until the next real remedy. Sustained low or worsening Dignity, a serious story warning or an action loss that would cause failure can justify a higher reserve. Such an exception needs concrete supporting evidence and an exit condition. Do not automatically infer worst-case loss from every uncertainty. Keep incidental gains, accept discrete recovery overshoot and never choose needless harm just to force a statistic into the band. Broader planning must not silently restore a high-wellbeing target near the ending.

## Decision and learning loop

Follow the official observe → decide → take_action workflow. At quarterly planning, compare affordable Energy combinations with main-action directions before spending. Include direct work, report preparation, communicating results and obtaining resources where offered; neither intense work nor a key project is automatically superior. Capability and relationship investment remain useful when evidence supports their contribution to sustained results or continued employment.

Before consequential actions, retain the state, intended effect and next useful checkpoint. Distinguish selection, official execution confirmation and actual change. Missing expected gains reduce confidence; check limited official feedback for intervening events or settlement rather than asserting a cap or defect. Do not attribute an aggregate change to a single cause. Repeating the same action requires supported benefit, not just a favourable description.

Health and Dignity have published 0–10 ranges; Skill, Network and Output do not have published upper bounds. Do not treat those growth values as ten-point scores or sufficient from magnitude alone. Plan before review windows and confirm whether a review has already occurred; later actions cannot repair a completed review.

## Efficiency and boundaries

Keep one compact summary: grade and warnings, confirmed trend, active objective, unresolved effect and next checkpoint. Reuse it on ordinary turns and write brief English action notes. Trigger deeper analysis only when the relevant evidence changes. More Skills need not mean five analyses each turn, but actual token cost remains to be measured.

Use only public rules and official MCP observations, actions and logs. Do not inspect internal packages, hidden datasets or simulation databases, infer or encode hidden formulas, memorise named-event answers, or restart an evaluated run to replace a poor outcome. No executable Skill scripts or external-memory mechanism are required.

## Validation status

This revision is based on supplied run artifacts and a review of the written instructions. Offline checks cover manifest fields, five-Skill discovery, front matter, references and consistency of priority and reserve policy. They do not establish decision quality or improved score. Review the existing raw events and score report to clarify the apparent growth plateau before spending on further testing. Any later development run should assess survival, reviews, persistent gains, policy exceptions and tokens per month under the official configuration.

## Lean instruction implementation

Common priorities, routing, information boundaries and concise-output guidance now live in manifest.instruction. Preserve this manifest when installing the five Skills. Routine notes normally use at most 40 words, material decisions 100 words and checkpoint summaries 180 words, with exceptions for necessary correctness. Avoid duplicate decision preambles and rereading available unchanged instructions. Verify quarterly outcomes and recover interrupted actions from official state and necessary logs; never equate an intended action with success. These changes preserve the five responsibilities and reserve policy.

The manifest plus Skill files decreased from 3,127 to 1,453 whitespace-delimited words. This measures instruction length, not model tokens or runtime savings. Basic structure and ZIP checks passed locally; the standard Skill validator could not run because PyYAML was unavailable. No paid run, token-efficiency improvement or score improvement is claimed.
