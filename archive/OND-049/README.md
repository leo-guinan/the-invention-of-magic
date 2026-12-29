# OND-049 • Who decides when the work is done?

The strongest reason to separate graduation from dissolution came from the emergency rehearsal. Of 211 institutions passing a three-period withdrawal, 87 remained independent for the following six periods. Only **27** also had their original obligations cleared by the start of withdrawal. A successful rehearsal warrants a separate review of duties and recurrence risk.

Synthetic study by Codex from the author's OND-049 brief. The author supplied the hypotheses, architectures and Paper V passage. All rates, utility functions and decision rules are modeling choices. Local freeze records the protocol and passage before scoring. The evaluation uses 128 paired economies per regime over 24 periods. Each block pools 64 per regime. The halves test stability under the same assumptions. They provide no human validation.

## Who benefits from staying open?

Mean net value per institution includes missed service and obligations. Higher is better. The finite regime still permits temporary objective changes. All arms see identical underlying needs.

|Authority|Mean stop|Finite|Intermittent|Recurrent|
|---|---:|---:|---:|---:|
|A0 Continue|24.0|72.0|72.0|72.0|
|A1 Expire|7.0|64.4|54.2|16.7|
|A2 Founder|9.4|71.1|60.7|26.5|
|A3 Management|14.2|74.0|67.3|43.5|
|A4 Beneficiary vote|7.2|67.0|55.2|17.9|
|A5 Independent review|10.1|73.1|63.3|28.4|
|A6 Current marginal need|11.1|74.1|64.5|46.8|
|A7 Periodic renewal|15.7|72.8|67.2|47.2|
|A8 Expire unless renewed|9.8|72.5|62.3|27.3|
|A9 Federation|11.3|79.0|70.3|35.5|
|A10 Dormancy|10.1|75.7|65.3|58.0|
|A11 Joint agreement|14.1|74.1|66.9|43.0|
|A12 Hindsight menu|16.8|81.0|75.0|72.0|

A stop can be a pause. A12 sees all outcomes and can choose any listed policy or fixed stop with shutdown, federation or dormancy without assessment costs. A0 won among implementable policies under both recurrence regimes. A9 won in the finite regime. Its advantage depends on assumed successor capacity at a flat cost.

## Frozen screens

* H1 passed. Job dependence delayed stopping by 3.65 and 3.34 periods. Direction is imposed by the rule. This measures magnitude.
* H2 passed. Fixed expiration preceded readiness in 71.4% versus zero under A5.
* H3 failed. Independent review lost 6.67 units versus management, more than its 1.6 fee. It certified initial capability while leaving 4.09 duty periods exposed on average.
* H4 passed as a predictor. Later uninterrupted success was 41.2% after passing versus 13.3% after failing. In 67 passing cases degradation arose too late for detection within the trial. Mean emergency expense was 1.52 including restored operating time. A false clearance cost 6.77 service units averaged across all passes including correct ones. This is a standalone diagnostic and excludes later liabilities.
* H5 passed. Default expiration removed 8.44 operating periods beyond the economic threshold versus A0. It also closed prematurely in 29.4%. The policies differ in review timing and constituency.
* H6 passed. Federation eliminated the 7.14 uncovered periods under fixed expiration. A5 also closed after readiness but still exposed obligations. Valid acceptance and full coverage are assumptions.
* H7 failed. Intermittent dormancy trailed continuation by 6.66. Its advantage over A5 failed the second block threshold. Only one restart is funded and operation then continues until reserves run out.
* H8 passed on timing and initial readiness. See the compensation qualification below.

## B • Solving the wrong problem

Each of seven proxy objectives faced the same choice between accepting a solution, blocking it and creating more work. Before the shock all 2,688 decisions favored useful work. After success lowered the proxy from 1 to 0.1, 1,084 accepted and 1,604 created work. None chose outright obstruction. Purpose-only controls all accepted. Reducing obstruction cost from 0.45 to 0.20 produced 48 refusals in an exploratory check. The seven labels vary the return to extra activity. Their ordering is assigned and cannot rank actual professions. Inspect proxies.csv and resist.csv for action codes 0, 1 and 2 respectively for acceptance, obstruction and extra work.

## C • The last dividend

Separate calibration set targeted eight compensation units per policy. Realized mean receipts were then rescaled to eight with decisions fixed. This accounting diagnostic preserves choices by construction. Transfers cancel. A 40-unit operating budget separates readiness incentives from liquidity. The sponsor funds awards separately.

|Basis|Observed pay|Stop|Wait|Value|
|---|---:|---:|---:|---:|
|Duration|8.06|20.55|3.03|66.98|
|Milestones|8|12.00|3.03|57.53|
|Verified completion|8|12.00|3.03|56.53|
|Deferred reputation proxy|8.13|12.00|3.03|56.13|
|Transfer|8|12.50|3.03|61.03|
|Next project|8|12.00|0.09|55.97|

No initial readiness failures occurred in these six policies. Verified pay shortened work by 8.54 periods but lost 10.45 value units versus duration. The funded bridge almost eliminated waiting yet added no timing improvement over verified completion. Its five-period wait reduction and 1.5 resource charge are assumptions. Future project output is unknown.

The first deferred rule used reputation as an imperfect proxy. Use deferred.csv for the requested actual contingency. This exploratory follow-up pays only after three uninterrupted independent periods. Workers know regime probabilities and scheduled changes. Calibrated expected pay was 8, observed 7.68, equalized 8. Mean stop was 11.99. **188 of 384 received nothing.** Equal averages hide concentrated income risk.

## Boundaries and reproduction

events.csv censors unachieved technical and operational dates after stopping. plans.csv retains potential dates under uninterrupted provision. Economic completion uses the first nonpositive remaining service benefit less operating cost with hindsight, excluding liability and closure costs. Institutional completion requires funded coverage through maturity or a valid transfer. Administrative dissolution excludes sleeping institutions. Period 24 is the censoring boundary. Original duties can persist despite loss of authority.

Each period offers four service units at one operating unit. Uncovered duties lose 1.2 each. Opening resources range from 25 to 38. Closure costs 1–8. Probabilities of renewed need after readiness are 0, .16 and .86. Hidden dependence spans technical to operational readiness. An objective change adds three periods of need in approximately 35% of economies. The withdrawal starts at period 10 with zero to three periods of signal lag. Restoration and subsequent safety use the same underlying needs without learning effects.

Management and founder rules weight different personal stakes. Strategic delay is an exogenous reporting bias. Votes are noisy readiness estimates with an early bias. Silent stakeholders and future cohorts enter through duties and later needs, without individual ballots or separate welfare ledgers. This limits distributional inference. Fixed assessment costs, irreversible cessation and successor services are stylized. No lineage spillovers, market displacement, human time, energy or civilization-scale gains were measured.

Run sh replay.sh with the project environment or set PYTHON to a NumPy interpreter. follow.py executes run.py first. An initial array-shape error stopped pay calibration and a Boolean inversion warning was corrected before the complete run. Follow-up files are exploratory. See tests.csv for paired uncertainty, charter.json for an unsigned Gitwood template and ../Paper-V/THE-FINAL-ASSIGNMENT.md for the author's text.
