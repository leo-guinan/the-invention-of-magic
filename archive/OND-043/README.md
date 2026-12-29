# OND-043 — The economics of productive language

December 29, 2026 • synthetic research by Codex from author brief 05478ebb-049a-43ca-ac99-65d272627dfa. [Paper V research note](../Paper-V/PRODUCTIVE-LANGUAGE.md) · [The first spell](../Paper-V/THE-FIRST-SPELL.md)

**Historical usefulness predicted some future opportunities, but the prediction depended on the kind of future.** A score based on historical problems newly solved transferred to recombinations of familiar operations. Neither compression nor a count of possible combinations reliably forecast general usefulness. The adaptive library had the largest mean net value among operational policies under the total spending cap. Its advantage over simple frequency was modest.

## What happened to the time?

[Primary lineage ledger](lineage.csv) · [Separate follow-up freeze](follow.md) · [Capacity sweep](sweep.csv)

Each of 64 lineages faced six successive problems. A verified follow-up became the next generation's main task. Each generation received the same 600-credit envelope, with at most 240 candidates for its main task. A standard follow-up had 80 slots. The reinvesting arm moved unused primary slots to the follow-up. Both inheritance arms solved all 384 follow-ups. Resetting the vocabulary each generation reduced final-generation success to 20.3%. Keeping earlier main answers alone reached 29.7%. The advantage of inheritance grew, but reinvestment added nothing at this allowance. **H8 failed.**

Then we froze a new workload seed and varied the allowance. Counts below are verified follow-ups out of 384 under the same fresh tasks.

|Ordinary follow-up slots|Inheritance alone|Inheritance plus reinvestment|Additional successes|
|---:|---:|---:|---:|
|12|231|384|153|
|24|270|384|114|
|48|384|384|0|
|80|384|384|0|

At 12 slots, simply providing 239 additional slots without carrying forward the newly solved operations yielded 222 successes. Both the inherited vocabulary and sufficient time mattered in this schedule. Across the original reinvestment arm, 262 successful follow-ups appeared as proper parts of a later answer. This is a reuse count, not an independent causal benefit. The design deliberately nests tasks, keeps at most three active definitions and permits only one follow-up per generation. It cannot demonstrate indefinitely accelerating discovery. The 600-credit ceiling has unused slack. The binding constraint in this exercise is permission to redirect slots, not physical processor exhaustion.

## Three budgets, three answers

64 paired lineages × eight environments × six rounds. Each task fits 32 observed rows and must be correct on all 64. Values are mean net credits per task. A full success earns 300. The oracle chooses a fixed subset with hindsight separately for each lineage and environment. It has no future-directed operational counterpart.

|Policy|Two active entries|Nine bytes|240 total credits|Exact under total cap|
|---|---:|---:|---:|---:|
|A0 Primitives|−7.1|−7.1|−5.0|47.6%|
|A1 All six|20.5|20.5|16.6|57.9%|
|A2 Frequency|9.0|9.0|32.1|58.8%|
|A3 Description savings|2.3|9.0|32.1|58.8%|
|A4 Historical search savings|6.1|7.7|27.2|57.7%|
|A5 Transfer across prior contexts|−9.7|−5.6|12.2|56.0%|
|A6 Composability|−9.5|−7.4|12.2|54.4%|
|A7 Diversity|−10.4|−9.1|15.7|55.1%|
|A8 Held-context search savings|1.8|4.8|21.3|56.4%|
|A9 Predicted new solutions|6.2|7.0|25.8|57.4%|
|A10 Adaptive with dormancy|−2.1|5.0|35.1|60.2%|
|A11 Hindsight subset|102.0|117.3|144.3|77.2%|

A0 and A1 are reference sizes outside the first two constraints. Each comparison uses the same ceiling, with unused resources charged only when spent. A10 rotates a dormant entry after a failed verification, evicting the least recently used active one. Its initial ranking is A9. In the nine-byte condition the selected entries leave little space for dormancy. Under total credits A2–A10 start with three active operations. A11 may select any affordable subset under that cap. It does not optimize order or adaptive schedules.

## Generativity belongs to a context

[Per-concept paired ledger](concept.csv) · [All outcomes and residuals](ledger.csv) · [Environment summaries](summary.csv)

For each of six concepts we compared including it against omitting it, first starting empty and then with the next indexed concept as a companion. Net G is the six-round mean of 300 times added successes less displaced successes valued at the same rate, plus avoided candidate evaluations less incremental overhead. The mean was **−8.24 alone and +11.64 with the assigned companion**. Only 17.8% and 19.3% of comparisons respectively had positive G. Some large complementary gains changed the mean. Pairing was fixed and does not establish general complementarity.

Under the total cap A10 solved 517 cases primitives missed and displaced 129 successes. It produced false fits in 2.02% of attempts vs 1.53% for primitives. Against keeping all entries it gained 508 and lost 438. Its search cost was slightly higher (113.13 vs 112.14), while maintenance fell from 36.00 to 20.01. The combined saving came from upkeep. Primitives were cheaper and equally accurate on the primitive-only environment. When the problem changed to simple two-input operations, primitives reached 100% and the full library reached 13%. The inherited entries displaced early search positions.

## Registered screens

[Protocol](protocol.md) · [Two-block estimates](tests.csv) · [Predictor correlations](correlations.csv)

|Question|Result|Limit|
|---|---|---|
|H1 Compression|Failed|Mean correlations +0.285 and +0.148. Only the first block cleared its uncertainty threshold.|
|H2 Composability|Failed|−0.111 and +0.019. Reachable alternatives need not be useful ones.|
|H3 Diversity|Failed|Both policies scored zero on the unfamiliar exact-count family. A floor limits interpretation.|
|H4 Complementarity|Failed|Pairs improved 34.4 points over the best smaller set, but single entries already improved 39.3 points over primitives on average using the better single.|
|H5 Interference|Passed|Full vocabulary lost 12.8 points on the specialization stress under the total cap.|
|H6 Transfer|Passed|Historical net-new solution scores correlated +0.568 and +0.530 with recombination G. The shared operations make this near transfer.|
|H7 Dormancy|Passed|A10 added 2.28 percentage points and saved 15.0 combined search and maintenance credits per task vs A1.|
|H8 Compounding|Failed|The reinvestment comparison hit a ceiling. The tighter-budget result is exploratory.|

## OND-043B — The price of a word

[Network ledger](registry.csv) · [Grouped comparisons](registry-summary.csv). Five topologies received identical traffic in each of 1,024 factorial cells. Equal weight per cell, not per message.

|Registry|Mean bytes per message including repairs|Uncorrected mismatches|Mean total credits per message|Least-cost cells|
|---|---:|---:|---:|---:|
|Global|3.90|2.65%|34.76|102|
|Local|16.25|1.36%|4.24|308|
|Hierarchical|13.48|1.69%|11.92|2|
|Overlapping|14.03|1.61%|5.95|22|
|Individual, explicit definition sent|28.98|0%|3.79|590|

Global amortized cost fell from 63.69 at two messages per observer to 5.83 at 32. It won 15 of 512 low-frequency cells and 87 of 512 high-frequency cells. Sending the definition is assumed unambiguous, a favorable control for individual vocabularies. Drift is a per-message mismatch risk. Verification samples 80% of invocations. Reviewed mismatches incur reconciliation plus a definition and two extra transit legs. Silent errors cost 25. Installation and synchronization are charged to the network even when words remain idle. Outcomes reflect configured prices and traffic, not measured training energy.

The full crossing uses vocabulary 16/128, observers 8/32 in communities of four, frequency 2/32, drift .01/.24, installation .3/3, verification .05/1, reconciliation 1/9, local traffic preference .2/.95, distance 1/8 and latency .05/1.5. Local and overlapping caches store four and eight words per observer. Hierarchies add a common quarter to local specialization. An individual's four-word personal store has no shared aliases. Each cell has one matched traffic realization. Cell wins are descriptive, not population probabilities.

## Provenance, prices and limits

The [selection record](selection.json) and [ranking code](select.py) were hashed before [future generation](future.py). A11 is the sole hindsight selection. A10's contingent rule was fixed beforehand. Historical use counts 10, 7, 4, 3, 0, 0 are assigned per lineage, with generated development tasks for the first four. The last two are unused proposals, not verified past failures. This limits H4. Historical contexts are partitions of one generated practice set. A9 counts new solves minus displacements there. A8 uses the third partition. A7 greedily covers distinct one-step outputs. The selection file records score vectors with a placeholder for the set-based diversity criterion and explicit ranks. The generator shares the researcher and grammar with selectors. No claim of blinded external prediction.

Families 0–7 are continuity, recombination, simple regime change, designated complementary pair, late use, specialization stress, exact-count challenge and primitive-only. Late use means introduction halfway through the schedule. Some operations can still solve earlier tasks by coincidence. Specialization stresses enumeration order rather than constructing a worst case for each language.

One candidate costs one credit. Each active operation costs two plus encoded length per round. Dormant bytes cost .15 each. Installation and reactivation cost one per byte. Verification costs five per task, plus two for adaptive control. The retained symbols are strings built from OND-042's installed operations. Historical development and ranking are inherited inputs outside the future budget. Counting their construction would need a separate acquisition comparison. In the generational ledger, maintenance is three plus length, verification five and promotion including transmission twelve. Full truth is available for generation training, unlike the predictive study. Ledger net counts search costs once. Returned slots are not independently credited again. Observer decisions, institutional overhead and lineage use are measured. Market displacement, human cost, external welfare, energy and civilization-wide impact remain unknown.

Replay in a working copy with sh replay.sh and then shasum -a 256 -c evidence.sha256. Python 3.12, NumPy 2.5.5. Local hashes provide integrity checks without independent timestamp attestation. [Paper V passage](../Paper-V/THE-FIRST-SPELL.md)

### Did the unused proposals actually fail historically?

A [retrospective check](past-failures.csv) replayed each unused operation separately over all 24 historical tasks at the original 120-candidate development limit. In 49 of 64 lineages both operations had nonpositive net historical value after costs. Among those lineages, the better single improved future success by 45.2 points over primitives and the pair added 32.3 points over the best smaller set. The pair was valuable, but the individual operations were already useful in the new environment. This subset check does not replace H4.
