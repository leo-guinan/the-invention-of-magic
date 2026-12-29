# OND-047 — The economics of introductions

December 29, 2026 · Codex synthetic study from author brief ebc060ae-c63c-4eab-9cf1-ea68cfbd6b2c. [Paper V passage](../Paper-V/THE-INTRODUCTION.md) · [Gitwood Studio design and proposed pilot](GITWOOD.md) · [Frozen protocol](protocol.md)

## OND-047B — Introducing yourself out of a job

**A flat fee supported two opposite businesses.** At 0.40 per pitch, a service that researched matches and handed off directly earned 1.39 units per market and left participants 11.48 better off. The profit-maximizing service earned 6.72 and left participants 9.57 worse off. Both passed the cash screen in every market. The latter billed for repeated approaches, maintained a relay and stayed involved.

Each contract chose one of 64 combinations on 64 training markets. We locked the choices before generating 128 evaluation markets. All figures below use those fresh markets. Direct service invests in facilitation and deeper assessment with no relay, repeated pitch, continued servicing or mentorship. It is the same operating policy across contracts. The cash test requires paying all expenses before receipts from four starting units and ending with at least four. The horizon is twelve periods.

|Contract|Profit-selected behavior|Provider margin|Combined gain|Independent productive ties|Solvent, selected|Solvent, direct|
|---|---|---:|---:|---:|---:|---:|
|Flat pitch|Stay, relay, repeat|6.72|−2.84|0.00|100%|100%|
|Acceptance|Basic handoff|0.02|5.52|1.38|47.7%|2.3%|
|Verified cooperation|Facilitate|−0.02|9.99|1.77|43.0%|5.5%|
|Limited dividend|Basic handoff|−0.02|5.57|1.41|42.2%|3.9%|
|Ongoing percentage|Facilitate|1.72|9.28|1.60|79.7%|74.2%|
|Voluntary payment|Basic handoff|−0.47|6.44|1.50|2.3%|0%|
|Membership|Stay involved|1.75|3.31|0.00|100%|55.5%|
|Subsequent introductions|Stay and mentor|−0.38|3.67|0.00|29.7%|0.8%|

[All contracts](contracts.csv) · [One-switch incentives](switches.csv) · [All 512 contract-policy combinations](policies.csv) · [Cash ledger](cash.csv)

The six switches are facilitation, ongoing service, identity relay, repeated pitches, deeper research and mentoring in that order. Basic handoff leaves participants free to interact but does not invest in launch support. None of the eight training winners bought deeper research. Only the referral contract chose mentoring. It could not cover its costs on average. The ongoing percentage did not require a relay, but its continuing claim excludes it from H8.

In the flat-fee arm, turning on repeat pitching at the other selected settings increased provider margin by 5.57 and reduced combined gain by 2.57. It changes both prospect selection and repeat billing. Repeat requests generate interruption and receipts without a second acceptance opportunity. This makes an incentive mechanism visible but does not establish that real brokers behave this way. The [exploratory billing replay](rebill.csv) pays once per unique offer instead. At fixed behavior the selected provider still earned 2.59. Payment only upon acceptance at the same unit price gave −1.54. These sensitivities hold demand fixed and cannot establish market prices.

The direct flat-fee service cleared H8. It required a service policy different from the one selected for profit. None of the profit-selected arrangements combining invested direct handoff and no permanent claim cleared both thresholds. Charging 0.10 extra per pitch in real costs lowered direct flat-fee solvency to 85.9%. These are synthetic cash tests over one horizon, without defaults, bargaining or renewal.

## OND-047 — What changed because someone made the introduction?

128 markets with 12 participants on each side. Each person has one new partnership slot alongside existing work. A common organic discovery schedule runs in every counterfactual. Proposals need two identity grants and two affirmative decisions before a relationship can form. A relay can keep identifiers hidden. The standard contract charges 0.45 per acceptance. Mean results below are per market relative to organic search alone, except counts of brokered matches.

|Policy|Mutual matches|Absent from baseline|Accelerated|Net gain|
|---|---:|---:|---:|---:|
|A0 Organic only|0|0|0|0|
|A1 Random|0.34|0.29|0.05|−2.08|
|A2 Reputation|0.33|0.23|0.10|−1.93|
|A3 Similarity|0.32|0.22|0.10|−2.81|
|A4 Complementarity|0.84|0.56|0.27|1.29|
|A5 Authorized private requirements|0.84|0.64|0.20|1.66|
|A6 Fresh bilateral opt-in|1.57|1.18|0.39|4.83|
|A7 Progressive anonymous|1.80|1.36|0.45|6.04|
|A8 Trusted longitudinal proxy|2.98|2.34|0.64|12.78|
|A9 Centralized equivalent|2.98|2.34|0.64|12.78|
|A10 Federated proxy|2.93|2.26|0.67|12.32|
|A11 Outcome update|2.95|2.30|0.65|12.43|
|A12 Payoff-informed greedy benchmark|2.77|1.68|1.09|15.92|

[Policy accounts](arms.csv) · [Paired markets](markets.csv) · [Per-pair values](pairs.csv) · [Four-factor crossing](factor.csv)

**A8 created 382 brokered relationships across the sample.** Of these, 82 appeared in the organic baseline too. The broker saved those pairs 396 periods in total. The other 300 were absent within twelve periods. Longer-term novelty is unknown. A8 displaced 273 baseline relationships and its net productive relationship count rose by just 0.44 per market. Seventeen markets lost welfare overall.

For each accepted A8 pair, we replay its introduction alone against organic search. Charge variable costs and the lost baseline work of both endpoints. In 73 cases the result was negative, including 41 with positive direct work after opportunity costs. Individual estimates average 14.12 in summed gains per market. They cannot be used as the portfolio total. Two new pairs can displace the same relationship, and individual replays omit fixed costs and failed pitches.

The joint account reconciles 26.23 additional direct units, 1.92 in mastery gains and 0.73 extra discoveries worth 1.30 each. It subtracts 13.06 in displaced incumbent work, adjusts for failed projects and startup charges, and adds 0.43 in avoided search. After 2.39 of broker expense, 1.20 of interruptions and 0.43 of privacy costs, net gain was 12.78. Fees cancel. The broker lost 1.05 and participants gained 13.83. Exchange counts and later referral opportunities are separate diagnostics. The descendant experiment below has a different population and is never added to this total.

### Registered screens

[Main tests](tests.csv) · [Network tests](lineage-tests.csv) · [Independent checks](robustness.txt)

|Test|Finding|
|---|---|
|H1 Complementarity|Failed joint criterion. It beat similarity in both blocks. The advantage over reputation did not clear the second block.|
|H2 Confidence|Passed. With the same 1,199 proposals, historical trust cues raised mutual matches from 243 to 382. Trust is assigned, not learned in this comparison.|
|H3 Privacy|Passed. Progressive disclosure preserved the specified productive increment and reduced unnecessary identity exposures from 6.44 to 2.02 per market.|
|H4 Scarcity|Inconclusive. Accounting for incumbent opportunities added 1.21 mean welfare but neither block cleared the threshold. The volume comparator made fewer matches despite more offers.|
|H5 Independence|Exact equality. An independent reconstruction of the centralized ordering reproduced all 1,536 selections. This is procedural equivalence under equal inputs, not evidence that human judgment and software agree.|
|H6 Incentives|Passed. Under the selected flat contract the volume switch added 17.34 pitches and reduced net value by 2.57.|
|H7 Generativity|Passed for the peer-enabled network against founding introductions alone. The narrower founder-specific effect was much smaller.|
|H8 Sustainability|Passed for the direct-service flat-fee policy. The profit-selected counterpart failed the independence and welfare requirements.|

The four-way crossing varies depth of authorized observation, complementarity vs reputation, confidence and facilitation. Averaging across other switches, net effects were −0.46, +7.14, +2.48 and +2.88 respectively. The deep switch bundles research precision and its cost. The confidence switch changes both permission and acceptance. The facilitation switch changes acceptance, productive failure and learning probabilities by construction.

## OND-047C — Who introduced the next person?

An independent simulation seeds two mutually accepted, disjoint introductions among 18 people. The founder exits at date zero. A relationship can attract a third person through a discovery or a separate referral opportunity. A prior collaborator recommends the new participant. Each new edge needs bilateral acceptance. Capacity is three ties per participant over eight subsequent rounds. Actor and edge IDs are local to each network.

|Comparison per network|Mean result|
|---|---:|
|Descendant ties traceable to founders|3.76|
|All peer referrals enabled vs no peer referrals, both founders present|+45.75 welfare|
|Both founders vs neither, peers active in both|+24.51 welfare|
|Additional founder effect attributable to peer propagation|+2.74 welfare|
|Additional discoveries, founders vs neither with peers|+0.19|
|Earlier periods for shared, peer-introduced pairs|5.07|
|New edges / displaced edges vs neither founder|2.92 / 2.44|
|Peer introducer concentration, sum of squared shares|0.172|

[All counterfactual paths](counterfactuals.csv) · [Edge ancestry](edges.csv) · [Network accounts](lineages.csv)

The 45.75 comparison includes introductions that organic partners could also have made. Subtracting the corresponding peer benefit when founders are absent leaves 2.74 (SE 1.13). The same interaction for discovery count was −0.18 (SE 0.14). Twenty networks produced no founder descendants. Only twenty reached a fourth or later round with founder ancestry. No sustained acceleration is established.

Of 481 founder-descended edges, 14 had both roots in their ancestry. Counting every ancestral path in full would raise mean descendant margins from 30.58 to 31.38 before invitation costs. Joint welfare counts each edge once. Averaging both orders of founder insertion allocates the 24.51 incremental gain into 11.97 and 12.54. This two-player allocation is an accounting convention. Neither credit implies ownership. HHI counts successful peer introducers, with zero for an empty network. Earlier dates are a calendar diagnostic, without separate monetization.

## Scope and replay

The [model](model.py) draws skills, requirements, learning potential, resources, competing interests, time, private objectives, incumbent workload, pre-existing ties, permission propensity and trust history. Agents are heterogeneous, but the main partnership limit is one for everyone. Capacity variation enters through available time and displaced work. A0 search occurs in a fixed timetable. Introduced parties leave organic search. Others keep their original matches where possible and do not rematch after displacement. This can overstate displacement. A1–A5 require advance permission, A6–A7 use fresh requests. A8/A9 share a greedy rule. A10 uses a community boundary penalty rather than separate autonomous brokers. A11 updates from noisy prior demonstrations. A12 uses realized edge payoffs in greedy order and still requires consent. It is not a global optimum.

Fees and assumed burdens are in [model.py](model.py). The ongoing share runs only through the modeled horizon. Optional service and relay fees are charged to participants. The voluntary payment is an expected amount, not a modeled bargaining decision. Membership is prepaid by a fixed population. No endogenous subscription exit or provider reputation feedback. Mentoring raises the chance of a later referral by assumption. Activity is evaluated on matched trajectories. Preparation, interruption, evaluation, coordination, privacy and forgone time are charged even where a negative result occurs. Receipts and welfare are separate. All units synthetic. No claims about actual willingness to pay, individual fairness, real energy, human effort or civilization-wide returns.

Run sh replay.sh in a working copy with PYTHON pointing to Python 3.12 and NumPy 2.5.5. Check shasum -a 256 -c evidence.sha256. The initial training script lacked a JSON import and stopped before writing the lock. The corrected policy file was hashed before evaluation. Both freezes are local records. [Blank introduction ledger](introduction-ledger.csv). No prospective participant has been contacted.

### Capacity sensitivity

A [conservative replay](capacity.txt) lets participants in the lowest quarter of the available-time scale decline all new ties, including organic ones, after proposals have incurred their costs. Mean trusted matches fall to 1.96, net gain to 8.33 and 41 of 128 markets lose value. No replacement proposals occur. The result is exploratory. The same script checks both grants, both acceptance decisions and one-slot feasibility for all 13 primary arms. The archive paired.npz encodes dates as −1 absent, 0 brokered, 1–11 organic. Decision columns are candidate ID, pitch, screened offer, two grants, two final decisions, identification and acceptance.
