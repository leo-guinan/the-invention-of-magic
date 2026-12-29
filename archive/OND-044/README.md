# OND-044 — The economics of returned time

December 29, 2026 • synthetic research by Codex from author request 91d983c6-4d77-4cf4-ac8b-843c4fdfd336. [Paper V passage](../Paper-V/THE-OWNERSHIP-OF-A-SPELL.md) · [Engineering and Gitwood note](../Paper-V/RETURNED-TIME.md) · [Prospective design](protocol.md)

## The three days

Each improved policy begins with the same quality-standardized assignment falling from four days to one. First-period upkeep costs 0.045 day, verification 0.045 and transition 0.12. That leaves **2.79 allocable days**. The separate fifth day starts under personal control. In every producer-period we reconciled the following identity.

Gross release = maintenance + verification + transition + additional production + rest + teaching + exploration + invention + idle time.

Changing only the owner's right to direct those days left production, fatigue, skill, money and utility identical in every matched record. The discretionary time realization ratio (DTR) moved from zero to one. Control matters in this model when it changes decisions or information use. No direct psychological value is assigned to autonomy.

## Longitudinal results

128 matched economies × 16 producers × 32 periods, with succession every eight periods. All 64 combinations of saturation, learning yield, teaching friction, knowledge decay, damaging workload and effective recovery appear once in each block. Figures average producer-periods except final potential output. DTR is additional participant-controlled days divided by aggregate net released days. Earmarked choices count as restricted discretion. Idle days assigned to the firm never enter the numerator.

|Policy|Output|Personal welfare|Final potential output|DTR|
|---|---:|---:|---:|---:|
|A0 Original method|1.00|1.65|1.00|Undefined|
|A1 Additional production|2.34|1.58|3.61|0%|
|A2 Participant choice|1.61|2.83|6.90|100%|
|A3 Lower prices|2.64|1.58|3.61|0%|
|A4 Compensation|2.34|2.31|3.61|0%|
|A5 Invention mandate|2.08|1.51|6.90|0%|
|A6 Teaching mandate|1.82|1.52|4.56|0%|
|A7 Protected exploration|1.74|1.54|3.76|55%|
|A8 Negotiated split|2.12|2.22|7.59|50%|
|A9 Contribution dividend|2.34|2.44|3.61|0%|
|A10 Adaptive|2.50|1.89|7.25|18%|
|A11 Retrospective best fixed policy|2.84|1.72|5.11|7.1%|

[Full summary](summary.csv) · [Time ledger](clocks.csv) · [Financial ledger](money.csv) · [Environment assignments](environments.csv). The A11 benchmark maximizes equally weighted producer utility, firm profit and customer surplus among solvent fixed policies per economy. It cannot change policies midstream. Final potential output is a four-day rate at the final skill and fatigue state before overhead or demand constraints. It is not a demonstrated sustainable throughput.

**Physical allocation and transfers.** A1, A4 and A9 shared identical production paths. Bonuses pay 0.55 per additional job and the dividend pool distributes 0.65 per extra job by current output contribution. A3 lowers price from 2.40 to 1.65 with unit elastic demand. That demand assumption explains why A3 sold 2.86 jobs initially compared with 2.56 for A1. Customer value is three units per job. Price and wage transfers cancel in collective accounts. A1 left 1.28 net days idle on average across the mixed markets. A drop in working time cannot be inferred from a drop in task duration.

**Allocation rules.** A2 uses heterogeneous desired rest and private opportunities. A5 and A6 reserve 60% for the named activity to leave productive capacity in both arms. With 100% mandates both delivered one job, and only half the teaching economies stayed solvent. A7 protects choice within an exploration allocation. A8 is a fixed negotiated split proxy. A10 adapts to fatigue, lead availability, knowledge and approaching succession, with 18% designated decision rights. A8 and A10 do not simulate bargaining or preference elicitation. Teaching builds program skill and preserves a larger fraction of tacit knowledge at succession. It never expands the population. Invention has diminishing success probability, a 26% useless-discovery chance conditional on finding something and a finite capability ceiling. No direct utility credit is assigned to unspent idle time.

## Registered screens

[Main contrasts](main-tests.csv) · [Incentive contrasts](incentive-tests.csv) · [Checks](audit.txt). Two 64-economy blocks, directional mean less 2.7 standard errors above zero unless an explicit maximum or solvency criterion applies. Standard errors summarize dispersion within the simulated factorial design. They are not estimates for a population of workers.

|Hypothesis|Outcome|
|---|---|
|H1 Capture|Failed. A1 invented less than A5 but missed the highest first-period output. The original maximum assertion stopped the first run. It was retained as a failed screen and recorded numerically.|
|H2 Discretion|Passed under supplied private information. Aligning leads to the person instead of shuffling them produced 0.181 additional usable opportunities per period in learning environments.|
|H3 Recovery|Passed conditionally. Under damaging workloads, allocating 25% to rest raised output 0.186 per period with active recovery and lost 0.065 with the recovery coefficient zero. With no fatigue mechanism the loss was 0.362.|
|H4 Teaching|Failed. Teaching trailed invention by 0.124 output units per period even under low friction and high decay. This is sensitive to assumed teaching productivity.|
|H5 Reinvestment|Passed for additional release. In G3 and G4 the invention policy released 0.380 and 0.384 more days per period than A1. Neither adjacent increase cleared the separate acceleration screen.|
|H6 Incentives|Passed. Protected time increased search by 18.1 points and immediate disclosure per eligible person by 24.4 points.|
|H7 Distribution|Passed in the explicit workload extension. Taking up to 0.55 of the fifth day lifted output to 2.50 and reduced personal time from 1.00 to 0.725. DTR was −10.0%. Ordinary capture alone produced zero DTR.|
|H8 Sustainability|A2, A4, A8, A9 and A10 cleared the joint screen. All primary policies remained solvent under these generous prices, so solvency did little to discriminate. The capacity proxy includes the original improvement.|

## OND-044B — The incentive to become faster

32,768 synthetic participants face each response. They acquire evidence privately when expected optimized eight-period utility times discovery probability exceeds search effort. After discovery they maximize among immediate disclosure, private use, partial disclosure, teaching a peer, delaying three rounds, and keeping the original method. The same discovery draws are reused. The common panel removes search selection by offering every person a trial. Ability is uniform and predicts both discovery and time saved.

|Expected response|Attempt search|Discover|Immediate disclosure per eligible person|No formal disclosure among discoverers|
|---|---:|---:|---:|---:|
|Automatic workload|31.6%|21.5%|1.5%|90.8%|
|Guaranteed compensation|66.6%|42.7%|40.5%|5.1%|
|Protected time|49.7%|33.2%|25.9%|21.8%|
|Continuing dividend|69.8%|44.2%|34.0%|0.3%|
|Replacement risk|29.8%|20.3%|0.08%|99.3%|
|Shared reinvestment|55.3%|36.8%|17.1%|11.3%|

[Choice ledger](choices.csv) · [All groups and strategies](incentives.csv) · [Model](incentives.py). Among voluntary workload discoverers, 66.9% taught a peer, 23.9% used the improvement privately and 2.3% disclosed part. The remaining 6.9% disclosed immediately. The private peer channel is an assumption. Peers are distinct from the institutional reporting system.

**The missing wizard.** Among identical successful discoverers in the highest ability quartile, available speed averaged 3.15 times baseline. Averaging the speed management could observe period by period gives 1.36 under workload, 2.67 under protected time, 3.03 under compensation and 1.03 under replacement risk. The aggregate CSV instead converts average reported time into speed, a different denominator under delays. Workload concealed 79.5% of top-quartile breakthroughs in the common panel and 81.5% of bottom-quartile ones. There is no evidence here of greater concealment propensity at the top.

The model prices workload, autonomy, reputation, peer benefit, sharing friction, private exposure and replacement risk through stipulated utilities. It assumes promises are credible. It does not test employer solvency for these particular rewards, model actual dismissals or establish that workers behave this way.

## OND-044C — A day that produces days

![Net days returned under alternative attempt limits](multiplier.svg)

128 matched histories per condition over 32 periods. Each starts with a one-day assignment. The counterfactual continues at one day. The intervention commits one seed day, and subsequent investments can be made only when a full day has accumulated. One attempt consumes 0.70 creation, 0.20 verification and 0.10 transition days even on failure. Per-period technical saving is capped at 0.90 day. Count each subsequent day spent once.

M = (gross time released − maintenance − interference − revalidation − subsequent investment days) / initial seed day.

Subtract one from M for net surplus after the seed. The first usable period follows the external seed. Further attempts occur before that period's work using previous balances. Losses are time debts against ordinary resources. Negative balances stop new spending. No terminal resale value or liability beyond the fixed window is assumed.

|Environment|Seed only|Best tested cap|M at that cap|M allowing up to 32 attempts|
|---|---:|---:|---:|---:|
|Failure|−0.79|1 (tie)|−0.79|−0.79|
|Calibrated parity|1.00|1 (tie)|1.00|1.00|
|Durable|8.26|4|15.44|11.87|
|Crowded vocabulary|4.03|2|4.79|−2.01|
|Fragile|0.34|1|0.34|−0.39|

[Multiplier ledger](multipliers.csv) · [Time paths](capacity-path.csv) · [Paired histories](paired-capacity.npz) · [Mechanism](multiplier.py). Caps are 1, 2, 3, 4, 8 and 32, selected retrospectively for this display. They are not estimated optima. The parity check sets 0.0625 gross less 0.03125 maintenance over 32 periods. It verifies units by construction.

In the crowded case the repeated policy released 15.02 gross days, then spent 4.80 on later attempts, 2.31 on maintenance, 8.73 on interference and 1.19 on revalidation. Keeping the initial improvement alone was better. Pairwise interference is a modeled analogy to OND-043. Verification is charged both at creation and periodically. No claim is made that those prices were measured in VQC. This is a finite reinvestment process with explicit physical ceilings.

## Evidence boundaries and replay

The three experiments use separate mechanisms and seeds. Rates from B do not drive A. The multiplier in C is not derived from A's production. The primary time and money ledgers reconcile 73,728 economy-period rows including counterfactuals. Individual utility and its lower decile, firm balances, customer surplus and inherited capability are separate. No competing sellers, real prices, civilization-wide externalities, human work logs or energy measurements are available. Simulation assumptions determine the observed tradeoffs. No change to a real compensation arrangement or Gitwood system was made.

Run sh replay.sh in a working copy with PYTHON pointing to Python 3.12 and NumPy 2.5.5. Verify using shasum -a 256 -c evidence.sha256. The local design record is timestamped without external attestation.
