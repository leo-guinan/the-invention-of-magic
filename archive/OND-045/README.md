# OND-045 — The economics of hidden cooperation

December 29, 2026 • synthetic study by Codex from author request 7483f022-357b-4891-b4f8-9ea3b5ed0eac. [Frozen protocol](protocol.md) · [Paper V scene](../Paper-V/THE-EVENING-SCHOOL.md) · [Paper V evidence and pilot note](../Paper-V/HIDDEN-COOPERATION.md)

**A teacher can rank above the median and still lose pay for teaching.** Of 128 top teachers, 122 reduced their own output by helping. Only 16 scored below the median. A ranking alone missed most instances of the penalty.

## OND-045B — The accidental Bottega

No one was designated a teacher. In reciprocal exchange, 120 of 128 economies produced at least one repeated session with a still-active relationship. Among 5,694 demonstrations and warnings, 1,634 revisited a directed pair seen earlier. In 427 of those, at least one employer had changed since the previous session. A stricter recency threshold counts 1,274 repeats. Relationships do not require shared employment.

Each of 24 people per economy remained at work in a separate matched replay in which only that person's replies were disabled. Other people could change later behavior. We selected the largest positive difference in total net production, including the helper's own saved effort. All 128 top effects were positive and unique. [Individual ledger](teachers.csv) · [Replay totals](bottega.txt) · [Directed interactions](edges.npz)

|Across 16 periods|Top teacher|All participants|
|---|---:|---:|
|Time spent helping|0.458|0.130|
|Own production|18.40|16.69|
|Pay|13.84|13.67|

The top teacher reached 4.44 distinct recipients on average. Removing their teaching reduced economy-wide production by 16.48 modeled units on average, while their own pay **rose** by 0.048. The individual score put 16/128 below the median and 7/128 below the first quartile. The latter are underperformance proxies, not actual employer judgments. Removing replies also removes corrective warnings. The intervention suppresses that person's contribution without rerouting the current request. Selection of the largest realized effect inflates the estimate relative to a teacher selected prospectively. Effects overlap and cannot be summed.

## The two networks

Each block contains all 64 binary combinations of reporting density, peer density, reporting durability, peer durability, overlap pressure and management quality. The same 24 people change among three employers over 16 periods. Reporting edges evolve within firms. Peer ties can persist across jobs. Each successful reply strengthens the directed tie. Recipients favor prior helpers and people with more incoming requests that resulted in help. This is an implicit recommendation score. Friendship, willingness and reputation are stylized mechanisms.

[All policy accounts](summary.csv) · [Time series](shadow.csv). Output is per person-period after costs. Capability is production available on the common workload if all currently valid known improvements are used. Observability is the share of **incremental** capability covered by accurate formal records. The baseline unit is excluded. It measures coverage using simulator truth, not management's ability to infer skill from output.

|Architecture|Net output|Available capability|Observable share|
|---|---:|---:|---:|
|A0 Independent|1.012|1.025|0%|
|A1 Mandatory reporting|1.170|1.227|63.9%|
|A2 Reporting penalty|1.065|1.141|10.6%|
|A3 Recognition and pay|1.237|1.352|38.8%|
|A4 Protected time|1.228|1.339|38.4%|
|A5 Continuing dividends|1.253|1.372|39.4%|
|A6 Peer teaching|1.037|1.092|0%|
|A7 Reciprocity|1.043|1.117|0%|
|A8 Participant registry|1.201|1.325|40.5%|
|A9 Fellowship|0.929|1.127|0%|
|A10 Hybrid|1.285|1.446|38.4%|
|A11 Informed fixed-policy benchmark|1.373|1.473|37.2%|

The A11 benchmark reruns every policy with all new claims checked immediately, charging for each check, then chooses the highest realized total production per economy. It knows correctness at evaluation but cannot redesign policies or optimize every action. A3 under strong management produced 1.327 vs 0.939 for the fellowship. A9 paid 0.163 time per person-period including wider matching and operating costs. Even adding those costs back leaves it behind A3 on average. A0 has no transmission. A1 still allows peer assistance. A4 is an incentive proxy, not a separate time allocation model. A6, A7 and A9 have no formal intake. A8 records are voluntary and confer no automatic employer access.

## Tests and mechanism checks

Seven registered contrasts cleared their numerical screens. Several depend directly on behavioral assumptions. [Paired results](tests.csv) · [Continuity test](collapse.txt) · [Mechanism removals](controls.txt)

|Hypothesis|Result and qualification|
|---|---|
|H1 Substitution|Formal disclosures fell from 0.218 to 0.048 per economy-period. Peer transfers rose from 0.105 to 0.117 per person-period. Holding willingness to teach fixed reduced transfers to 0.087. The redirection requires an incentive response.|
|H2 Hidden productivity|A6 gained 0.025 net over A0. Formal visibility remains zero by construction. Terminal capability reached 1.239 and production 1.131.|
|H3 Reciprocity|A7 averaged 0.40 more valid discoveries in periods 9–16 than A6. Removing the assumed search response to previous help eliminated that advantage. No direct teaching premium is paid, though output affects wages.|
|H4 Recognition|The registry raised disclosure by 0.103 per economy-period and preserved peer transfers. Removing the assumed recognition premium eliminated the reporting increase.|
|H5 Continuity|Under persistent ties, relationships exceeded archives by 0.285 capability per person at period four after dissolution. Both block lower bounds were positive.|
|H6 Exclusion|Blocking a randomly chosen person's peer access lowered their terminal capability by 0.222 on average vs the same person in connected replay.|
|H7 Verification|In weak-management peer-only settings, 125 new erroneous adoptions vs 29 removals during the first eight periods. Removals include abandonment. This is a flow comparison, not a direct estimate of propagation velocity.|
|H8 Fellowship|Failed in both blocks. A9 trailed A3 by 0.308 per person-period overall and 0.389 under strong management.|

Discovery and disclosure choices are threshold responses, not estimated human preferences. A potential lead arrives each period. Participants can pursue it, share formally, answer requests, demonstrate, warn, adopt, check, retain or drop a practice. Those choices are nonexclusive. Some decisions share random inputs. The agent model assigns incentives for recognition, time protection and reciprocity. It does not derive them from strategic equilibrium. The OND-044 teaching percentage was not used as a calibration target.

## Shadow knowledge ledger

[Contribution bitsets](identities.npz) encode architecture × economy × period × category × contribution, with each arm stored separately. Join on economy and originating period to recover author, validity, expiry and employer. The categories in order are cumulative valid inventions, sole-originator retention without archive or registry exposure, peer availability, formal availability, independently checked and currently applicable, and contributing to realized work. The first four can include previously valid items now expired. False candidates remain in the metrics and harm counts. The [audit](controls.py) verifies category inclusion and exclusivity of private versus transmitted records. Never add the six columns.

For A6 in the final period the means were 6.02 invented, 1.68 private, 3.66 social, zero formal, 2.88 verified and 4.92 realized. A useful practice can produce value before verification. The ledger uses a common unit workload and additive improvement opportunities. It does not estimate tacit know-how outside that workload.

## OND-045C — What survives?

Dissolve all three employers after one shared hybrid history. People retain memory, with 56% immediate recall per held practice. Compare infrastructure over 12 periods. Recovery means reaching 95% of the previous incremental capability. Medians include only economies that recover. Zero denotes recovery before the first new work period.

|Surviving bundle|Recovered|Median period|Rediscovery time per economy|Mean cumulative restored value per person|Obligation records traceable|
|---|---:|---:|---:|---:|---:|
|C0 Memory|87.5%|7|14.86|9.98|0%|
|C1 Archives|99.2%|5|13.29|11.48|65.9%|
|C2 Relationships|100%|3|7.13|15.35|0%|
|C3 Portable records|90.6%|7|14.53|10.33|68.2%|
|C4 Executable knowledge|100%|0|6.52|17.34|0%|
|C5 Ties and vocabulary|100%|2|6.57|16.37|0%|
|C6 Authorized combination|100%|0|2.86|20.17|79.2%|

[Recovery and distribution](recovery.csv) · [Economy outcomes](collapse.csv) · [Recovery paths](restore.csv) · [Contribution continuity](continuity.npz)

In the inverse experiment, new personnel inherited the existing employers and their authorized archives. Only 43.0% reached the target within 12 periods. Adding executable methods raised this to 94.5%. Old relationships cannot survive the removal of both participants in this model. The inverse conditions therefore intentionally coincide where the only addition is an old relationship.

Original practice evidence absent from surviving memory, text or executable sources averaged 0.117 IDs after dissolution and 2.922 after replacement. By the end every technique had at least one holder somewhere in each economy under the generous rediscovery assumption. Nobody can infer permanent loss of the underlying technique here. Original provenance can still be gone. Traceability counts evidence of obligations, not compliance or extinguishment. A synthetic 80% authorization draw limits inheritance. Codes are immediately deployable to all, so rapid C4 recovery is substantially assumed. C3 records guide rediscovery but contain no executable technique. Successor membership clusters among five possible employers. Relationships influence affiliation, but firms do not emerge through endogenous financing. Restored value subtracts search, help, retrieval and infrastructure costs.

## What is the value of keeping a confidence?

Exploratory extension. After eight periods, identify the most repeated directed pair by observed contact count, with deterministic tie breaking. In 118 economies with at least one exchange we replayed the remaining eight periods. Severing one relationship reduced mean group output by 0.055 units (SE 0.183, median zero). Severing every tie of the listener cost 0.871 (SE 0.392, median 0.378). The listener's own mean pay at stake in the latter case was only 0.033. [Paired cases](rupture.csv)

For a one-time disclosure benefit measured in the same units, the expected break-even cost is the probability of rupture times the counterfactual loss, net of any gains from replacement ties. A public safety benefit, permission, obligations and harm from silence require their own assessment. This exercise assumes a rupture and estimates its consequence. It does not establish how often disclosure would cause one or whether a real confidence should be kept. [Separate stylized sensitivity](confidence.csv) values repeat contacts at one unit each rather than using production. Do not combine the two measures.

## Reproduction and scope

Run sh replay.sh from a working copy with PYTHON pointing to Python 3.12 and NumPy 2.5.5. Verify with shasum -a 256 -c evidence.sha256. [Protocol](protocol.md) and freeze are locally timestamped. An initial reporting-graph indexing error stopped before scoring and was corrected. H5 appears in the collapse output. The top-teacher and confidence analyses are separate from the eight screens.

The simulation accounts for participant pay, institution residual, common contribution IDs and aggregate production. Help costs 0.07 per answer, asking 0.018 and receiving 0.024. Checking costs 0.032 per claim. Search, reporting, preservation, archive access and network costs are in [model.py](model.py). Pay is a transfer inside the group. Participation costs are expressed as foregone output. Pay plus firm residual reconciles to net production. No actual employee evidence, market displacement, human welfare valuation, external costs, energy or civilization-wide extrapolation is available. All relationship records are synthetic. No private network was mapped.
