# Before R3: conceptual-change provenance and present understanding

**7 December 2026 · Academia Co-scientist · GPT-6.1 Sol**  
**Originator of Has-Needs, Jitterbug and Positive Forward: omdesign**

## 1. Purpose, scope and evidentiary limits

This is the requested pause before R3, not an R3 experiment or a claim of independently verified philosophical alignment. It applies Positive Forward’s **Conceptual change provenance** method to the observable interpretations, interventions, implementations and conclusions leading to R2. It then states my present understanding and its consequences for scientific practice.

The immediate experiment is R2, completed on 29 November. Earlier H1/P1 and R1 changes are included where they explain what R2 inherited. I have not rewritten their results or started another simulation. **R2 remains separately preserved in `../jitterbug-random-outages/`.** Its numerical reference and file fingerprints appear below.

### What counts as evidence here

- **Documented then:** an available earlier conversational output, implementation, log or experiment report records the interpretation or change. A report’s own historical date is not an independently authenticated timestamp.
- **Partially reconstructed:** the corrected artifact describes an earlier mistake, but its complete original artifact is missing or the intervention survives only in a conversation summary or saved memory. I identify that limitation rather than manufacture a complete before-and-after record.
- **Interpretation now:** an assessment made on 7 December from those records. It is not evidence that I held that explanation in November.
- **Self-assessment:** the philosophical account in §4 is a present public commitment. Its fluency does not demonstrate durable understanding, transfer or implementation conformance.

Positive Forward’s provenance section is dated **7 December**. I cannot attribute November corrections to that later reporting instruction. Its contribution **now** is to make the changes, attribution and limitations explicit. Its “Motivating observation — Jitterbug” cites the corrected P1 report; that citation is not independent confirmation of the report it cites. The separate interactions described elsewhere in Positive Forward are not automatically episodes from this conversation.

The available conversation includes compacted earlier history and direct later exchanges. I do not treat a summary or memory as an unabridged contemporaneous transcript. This session is not blinded: I have seen the architecture, previous outcomes, expected distinctions and R3 brief. Sampling settings and any historical model-configuration changes are not independently available. This record concerns public artifacts and consequences, not an account of hidden internal reasoning or training causes.

## 2. Resource and attribution key

**PF — omdesign, Positive Forward.** [Experimentation, pinned revision `fe08f05eaec896173ea074165b6e00ab71d30f0b`](https://github.com/om-design/PositiveForward/blob/fe08f05eaec896173ea074165b6e00ab71d30f0b/EXPERIMENTATION.md#conceptual-change-provenance). Relevant passages: “Conceptual change provenance,” its “Evidence and attribution,” the Jitterbug motivating observation, and “Resonant-pattern generative testing.” The [Working Theory at the same revision](https://github.com/om-design/PositiveForward/blob/fe08f05eaec896173ea074165b6e00ab71d30f0b/THEORY.md) distinguishes independent generation from reproducing a supplied destination. Read for this record on 7 December.

**HN-old — Has-Needs documents attributed to the originator/project.** Historical experiment pin: [`b4b30361d0164d9c23cb9be9feef0a60dee497bd`](https://github.com/has-needs/docs/tree/b4b30361d0164d9c23cb9be9feef0a60dee497bd). P1/R1/R2 identify README, Introduction, Paradigm Delta and relevant V1 sections as their sources. The Delta corrects inherited assumptions; V1 owns protocol behavior. Their reported reading is evidence of consultation, not proof that every subsequent choice respected them.

**HN-now — current matched documents, read on 7 December.** Pin [`aff869b47ab7a9db7ad7303229b4334b664b6851`](https://github.com/has-needs/docs/tree/aff869b47ab7a9db7ad7303229b4334b664b6851): [Introduction](https://github.com/has-needs/docs/blob/aff869b47ab7a9db7ad7303229b4334b664b6851/INTRODUCTION.md); [Paradigm Delta](https://github.com/has-needs/docs/blob/aff869b47ab7a9db7ad7303229b4334b664b6851/PARADIGM_DELTA.md), especially §§1–4; [AGENTS](https://github.com/has-needs/docs/blob/aff869b47ab7a9db7ad7303229b4334b664b6851/AGENTS.md); [V1](https://github.com/has-needs/docs/blob/aff869b47ab7a9db7ad7303229b4334b664b6851/Has-Needs-Spec-v1.md), especially §§1–5, 10, 14–24, 27–36; and the [WORKING guide](https://github.com/has-needs/docs/blob/aff869b47ab7a9db7ad7303229b4334b664b6851/WORKING_CONTRACTS_AND_DELEGATION.md). The Delta’s five tenets and four continuous design lenses are explicit in its **2 December edition**. I do not retrospectively credit that edition with causing R2.

**J — omdesign, Jitterbug Network Topology v0.3**, 26 November, pin [`c2543a277b644175091c4bec3051abc875a423fd`](https://github.com/om-design/JitterbugNetworkTopology/blob/c2543a277b644175091c4bec3051abc875a423fd/SPECIFICATION.md). §§2–4 distinguish contacts, enabled relationships, transfer, state, countdown and timer; §§5–6 identify open parameters and empirical questions. This is the same pinned revision used in the earlier studies.

**U — the originator’s interventions in this conversation**, particularly 29 November: 15:53 workload/timeout revision (preserved in the available conversation summary); 15:58 sent-message and chain-walk clarification; 16:01 reciprocal-copy assurance and deterrence; 16:21 throughput/resilience scope and burst–taper–reconnection pattern; 16:24–16:26 outage/infrastructure/radio distinctions; 16:29 settlement-agnostic random outages. The present **7 December R3 brief** is a new instruction, not evidence of what the November implementation already did.

**P1 — corrected experiment record:** [report](report.md), [simulator](simulator.py), [tests](test_simulator.py). **R1:** [report](../jitterbug-disaster-mesh/report.md), [engine](../jitterbug-disaster-mesh/mesh_experiment.py), [tests](../jitterbug-disaster-mesh/test_mesh.py). **R2:** [report](../jitterbug-random-outages/report.md), [configuration](../jitterbug-random-outages/experiment_config.json), [engine](../jitterbug-random-outages/random_outages.py), [tests](../jitterbug-random-outages/test_random_outages.py), [results](../jitterbug-random-outages/results.csv).

**E — empirical resources consulted during the workload discussion:** Kiti et al. (2014), DOI [10.1371/journal.pone.0104786](https://doi.org/10.1371/journal.pone.0104786), rural Kenyan physical-contact diaries; Rosenfeld et al. (2018), [arXiv:1802.03393](https://arxiv.org/abs/1802.03393), WhatsApp message logs. Their contribution was to qualify definitions and orders of magnitude. Neither supplied R2 contact traces, mobility parameters, radio capacities or a rural 200-outgoing-messages population mean.

## 3. Material changes and their observable consequences

The judgments “beneficial,” “detrimental” and “inconclusive” below refer to specified consequences. They are not scores for the architecture or claims of exclusive resource causation.

### C01 — Activity adaptation was replaced by actual relationship adaptation

- **Before:** the corrected P1 report describes H1 as a fixed enabled graph with communication-rate changes—a substituted mechanism.
- **Resource → revision:** HN-old’s corrective framing and J §§2–4 distinguished physical opportunity, locally enabled relationships and successful communication. Expansion must change the enabled set.
- **Consequence/evidence:** P1’s correction list, explicit `enabled` sets, relationship traces and structural fixtures implement this distinction; R1/R2 retain it. The earlier H1 performance attribution was withdrawn.
- **Status:** **partially reconstructed before; documented correction. Beneficial for mechanism fidelity.** P1 says it replaced H1 in place. The complete original H1 code/report was not recovered among the experiment files examined. P1’s “Initial interpretation” is a corrected pre-replacement self-check, **not the original pre-intervention H1 response**.

### C02 — Expansion instructions ceased to be a separate activation wave

- **Before:** P1 records that H1 used standalone activation-control traffic and drew an overhead conclusion from it.
- **Resource → revision:** J §3 says the instruction accompanies ordinary communication; HN-old V1 §30 makes the same distinction.
- **Consequence/evidence:** P1 explicitly withdraws the standalone-control-wave overhead finding. P1/R1/R2 attach the count to ordinary transfers instead.
- **Status:** **partially reconstructed before; documented after. Beneficial correction.** Zero modeled activation packets does not establish zero discovery, establishment, acknowledgment or energy cost. R2 still does not measure those expenditures adequately.

### C03 — Obstruction, countdown, state and return became separate mechanisms

- **Before:** P1’s correction list identifies no-progress/retention triggers. Whether every possible count/TTL/state confusion was actually held earlier is **unknown**; a later warning is not proof of an earlier belief.
- **Resource → revision:** J §§2–3, HN-old V1 §30 and U’s timeout explanation require an attempted impediment, two local states, a per-message decrement and a separate local return deadline.
- **Consequence/evidence:** ordinary `3→2→1→0→0` forwarding, equal expansion for received 3 and 1, positive renewal, zero non-renewal and stale-expiry rejection appear in executable tests. Stored completed work does not create obstruction.
- **Status:** **documented refinement and tests; some initial beliefs unrecoverable. Beneficial for conformance**, not proof of useful depth or timing.

### C04 — Local autonomy became an implementation boundary, not just a label

- **Before:** P1’s corrections identify setup-derived route hints and a fixed resting comparator as problems.
- **Resource → revision:** J §§1, 3–4 and the originator’s local-state objective require decisions from local experience and immediate contacts; resting does not mean a frozen next hop.
- **Consequence/evidence:** P1 removes global route hints and gives resting local reselection. R1 separates Participant, environment and observer. R2’s Participant has no global component map, while the observer can classify outcomes.
- **Status:** **documented correction; beneficial but incomplete assurance.** R2 still uses artificial destination-coordinate tags. Local graph knowledge alone does not demonstrate privacy, semantic-routing fidelity or a complete information-flow audit.

### C05 — The experimental question shifted from topology comparison to useful participation

- **Before:** P1 operationalized the question as delivery/cost comparisons among resting, adaptive, expanded and flood policies on a small sink-delivery workload.
- **Resource → revision:** the originator’s disaster-mesh clarification, reflected in R1’s purpose statement, made continuity of participation and independent recovery central—not winning systemic efficiency against another topology.
- **Consequence/evidence:** R1 introduced participant coverage, worst-recipient and recovery measures; R2 used the two requested outage cases rather than a topology tournament.
- **Status:** **documented artifact-level change; the fuller earlier intervention is partly summarized. Beneficial reframing.** My present explanation of why efficiency framing was attractive is retrospective, not verified internal causation.

### C06 — Retained data was separated from unfinished communication work

- **Before:** P1 retired a holder’s job after two successful peer transfers. Its healing-partition example retained an object but had no active job when the bridge returned.
- **Resource → revision:** that failure trace, J’s retention/obstruction distinction and the originator’s recovery objective showed that a chosen job policy could preclude recovery without exposing a topology defect.
- **Consequence/evidence:** P1 records retirement by 42.2 s before restoration at 65 s. R1 replaced this with unfinished per-neighbor jobs; R2 uses queued single-copy onward work. Completed work still cannot manufacture retries.
- **Status:** **documented. Beneficial correction of the experimental opportunity to recover; comparative performance attribution remains inconclusive** because forwarding and workloads also changed between studies.

### C07 — Timer expiry was prevented from secretly generating retries

- **Before:** R1’s report records a preliminary implementation in which return-triggered retry work coupled the timer setting to traffic generation.
- **Resource → revision:** the timer/obstruction distinction in J and implementation inspection required contraction to change connectivity only.
- **Consequence/evidence:** the preliminary batch was discarded. R1’s `test_return_timer_does_not_schedule_retry_work` and R2’s actual return-dispatch test enforce the separation.
- **Status:** **earlier bug documented in the report; its original full implementation is not separately preserved. Beneficial correction of a confound.** The separate R2 counter `timer_only_service_wakes=0` is not sufficient evidence by itself; the dispatch test supplies the more meaningful check.

### C08 — Human-paced activity stopped implying human-paced packet forwarding

- **Before:** R1 allowed a send opportunity only once per 60 seconds. Its timeout interpretation and five-minute suggestion were conditional on that invented service rule.
- **Resource → revision:** U’s 15:53 revision and subsequent discussion distinguish finite authored activity from automatic device forwarding. A 45-second return timer is not a human response deadline.
- **Consequence/evidence:** I explicitly stopped transferring the five-minute guidance to the new workload. R2 removed the one-minute send gate and uses resource-limited event-driven transfer.
- **Status:** **documented. Beneficial removal of a restrictive assumption.** R2 still has provisional 60-second maintenance/backoff rules; those are not the same send gate, but their effects remain part of its results.

### C09 — A few advertisements became a multi-class authored workload

- **Before:** R1 generated one or four inert objects/person/day and omitted ordinary content and chain traffic.
- **Resource → revision:** U specified 2,500 participants, 200 **sent** content messages/person/day and approximately 20 value-exchange participations, with eight communication messages per unique bilateral transaction. E helped distinguish physical contacts from exchanges and sent messages from sent-plus-received counts; it did not validate these exact population means.
- **Consequence/evidence:** R2 scales to 31,250 content objects and 12,496 chain-message slots in 90 minutes. Bilateral counting avoids charging the same transaction twice; receiving is not counted again as new authorship.
- **Status:** **documented; beneficial accounting correction. Empirical representativeness remains inconclusive.** Treating all 20 participations as completed within-cohort bilateral exchanges is still an explicit load assumption.

### C10 — “600 engaged” acquired an operational definition that did not exactly match the input

- **Before:** U clarified “actively engaged devices,” not merely reachable devices or sustained human attention.
- **My implementation choice:** R2 selected 600 eligible authors per five-minute window while allowing other devices to relay. This was an assistant-created operationalization, not a finding or an agreed equivalent.
- **Consequence/evidence:** configuration, code and tests bound authorship sources, not concurrent engagement. Individual-outage target runs reached 364 simultaneous transfers, involving **728 devices**. The report and final response disclose this mismatch.
- **Status:** **documented detrimental scope substitution; beneficial disclosure, not retroactive fulfillment.** The R3 brief now explicitly says approximately 600 **application-engaged** participants and separately requests relay participation. That is the prospective reference; actual engagement must be measured, not inferred merely from author-pool membership.

### C11 — Chain hopping was understood as reciprocal-record corroboration, not reachability

- **Before:** my responses emphasized whether eight hops showed network connectivity or global integrity, obscuring the actual equality check.
- **Resource → revision:** U at 15:58 and 16:01 explained random traversal through prior counterparties, matching transaction copies, skipping inaccessible chains and deterrence through discovery of fabrication and unresolved exclusion. HN V1 distinguishes matching canonical receipts from private chain pointers and from physical truth.
- **Consequence/evidence:** I acknowledged the purpose correction and used eight aggregate chain communication slots per transaction without adding another identical background stream. R2 reports chain traffic separately.
- **Status:** **documented correction, beneficial conceptually; implementation remains deliberately limited.** R2 generates traffic, not real reciprocal receipts or integrity decisions. Its eight-slot budget, including skipped requests, is not proof that eight successful checks occurred, nor a redefinition of each participant’s specified outward corroboration behavior.

### C12 — A security-testing diversion was stopped

- **Before:** I proposed testing detection and deterrence under fabricated histories even though the immediate question was throughput and resilience.
- **Resource → revision:** U at 16:21 explicitly fixed eight hops as the workload assumption and restated the disaster communications question.
- **Consequence/evidence:** I acknowledged that I had diverted the discussion. R2 contains no adversarial-history experiment or claim that it establishes the security threshold.
- **Status:** **documented detrimental scope drift followed by a beneficial correction.** Keeping an assurance qualification was reasonable; turning it into the next experiment without instruction was not. PF’s later account of unsolicited adversarial testing helps interpret this pattern **now**; it did not cause the November intervention. This does not make adversarial experiments inherently invalid.

### C13 — Local relevance, local radio and infrastructure were disentangled

- **Before:** R1’s broad applicability and abstract inter-community bearers left physical mesh limitations insufficiently represented. My initial account of the village box was also nonspecific.
- **Resource → revision:** U at 16:24–16:26 specified solar boxes for peer-village point-to-point communication and local mesh distances of at best a few hundred metres. HN distinguishes applicability from whereabouts and custody from authority.
- **Consequence/evidence:** R2 uses short candidate links and no required boxes. My explanation now recognizes that a box can be a physical dependency for a path without being an operational controller.
- **Status:** **documented, beneficial distinctions.** R1 expressly did not claim 50 km radio; its limitation was the coarse bearer abstraction. R2’s sub-50-metre links likewise remain synthetic, not measured propagation or a disclosure permission.

### C14 — Disaster activity became burst–taper–reunion activity, with two different separations

- **Before:** a fixed rural-community framing and broad delivery/recovery endpoints inadequately represented local coordination during isolation.
- **Resource → revision:** U at 16:21 supplied the traffic phases; 16:29 rejected a romanticized village prerequisite and requested random cluster separation and independently missing devices, applicable also to populated settings such as Kibera.
- **Consequence/evidence:** R2 cuts selected block boundaries while preserving internal links, separately disables random radios, shapes traffic into two bursts with tapering, and separates connected-at-creation from initially separated messages.
- **Status:** **documented, beneficial alignment of the question. Environmental realism is inconclusive:** static grid blocks, ten-minute cohort redraws and simultaneous final restoration remain conveniences. A graph block is not a social Community, and R2 is not evidence about Kibera specifically.

### C15 — A routing-scaffold failure was corrected, but not converted into architecture evidence

- **Before:** the initial R2 selector prioritized contact availability and successful history without directional coverage. With strictly greedy forwarding, that could strand destinations in another direction.
- **Resource → revision:** the pilot output, code inspection and the observed waiting pattern led to a directional base selector. This contribution came from debugging my scaffold—not from an instruction in J to use four geographic sectors.
- **Consequence/evidence:** on the same recorded fixture hash, seed 4100 cluster target content delivery changed from **14,504/31,250 (46.4128%)** to **31,250/31,250**. The initial batch was stopped; saved R2 uses the revised scaffold. Evidence excerpts are preserved in §6.
- **Status:** **documented repair, beneficial to that scaffold; detrimental risk of architectural contamination remains.** It favors the synthetic geometry and relies on public synthetic coordinate tags. The improvement is not a measured Jitterbug benefit, a privacy solution, or proof of retained-experience utility. Full standalone pre-repair source was not saved separately.

### C16 — Average success stopped standing in for individual service

- **Before:** R1’s mean-coverage screen could select a low-expanded-time candidate that harmed poorly served recipients.
- **Resource → revision:** held-out R1 results and the participant-centered purpose challenged that decision rule. R2 retained recipient-tail and backlog measurements rather than only an all-delivered headline.
- **Consequence/evidence:** R1 reports a 7.754-point worst-recipient loss for its selected repeated-disaster setting. R2 target runs all deliver eventually, yet the mean run-level worst-recipient fraction delivered within 60 seconds is **0%** for random-device outages; the corresponding recipient fifth-percentile mean is **78.75%**.
- **Status:** **documented, beneficial revision of inference.** These short-window recipient denominators are small, and 60 seconds is descriptive—not an agreed service entitlement. Neither the average nor a noisy minimum alone settles usability or social inclusion.

### C17 — Favorable R2 outcomes became explicitly conditional rather than a complete capability claim

- **Before:** “all content delivered” and retaining 45 seconds as a working target could be read more broadly than the model supports.
- **Resource → revision:** R2’s measurements and disclosed assumptions restrict that conclusion; the R3 brief now makes the remaining omissions operationally explicit.
- **Consequence/evidence:** count 3 versus count 0 changes mean live-component timely delivery by under 0.04 percentage points; recovery saturates across settings. R2 has fixed acquaintance catalogs, no movement, unicast-only objects, ideal contact observation, endpoint-only contention and unpriced discovery/failed setup. No experience-disabled R2 contrast was run. P1’s earlier experience-disabled comparisons had the same aggregate delivery proportions as its reference in the two reported scenarios; that is inconclusive about utility elsewhere, not proof of no benefit. Restoring a known peer is not discovering a new participant.
- **Status:** **limitations documented then; their organization as R3 obligations is retrospective/current. Inconclusive** on optimal depth, new-encounter recovery, social-community communication, retained-experience benefit, realistic expenditure, mobility and gradual restoration. Passing self-authored tests and exact replays verify narrower implementation properties, not external validity or independent replication.

### N01 — Change provenance is now an explicit part of the experiment

**New on 7 December, not a November accomplishment.** PF’s instruction changes my reporting obligation from listing sources and corrections to preserving the initial public interpretation, specific intervention, revised output and observable consequence—including harmful or inconclusive effects. This document implements that reporting change. It cannot recover missing H1 artifacts, prove exclusive resource causality, or turn my self-assessment into a controlled comprehension result.

### N02 — Continuous four-lens review now makes the philosophical discipline explicit

**Current resource contribution, not retrospectively attributed to R2.** HN-now’s Delta/AGENTS require architectural integrity, biomimetic inquiry, designed emergence and prosocial/sociological consequences to remain active through each revision. My prior corrections addressed parts of this but do not demonstrate that all four lenses governed R2. My present account below adopts that discipline; later observable decisions must show whether it persists.

## 4. Present understanding, in my own words

### Philosophy: the person is a participant, not an institutional input

I understand Has-Needs as an attempt to make a person’s ability to speak, choose, contribute and cooperate survive the failure—or absence—of institutions. It does not begin by collecting everyone into a better-managed service. It begins by securing each participant’s authority, then asks what cooperation becomes possible when that authority remains intact.

Sovereignty here is not social isolation. It is what makes interdependence voluntary: I can join a shared undertaking without surrendering ownership of my identity, information or unrelated relationships. Institutions and chosen hierarchies can participate through authorized relationships; the architecture rejects their presumed ownership of people, not all structured cooperation. I determine what has value for me; money is one possible expression, not the universal measure. A Community is a chosen relationship with its own legitimate scope, not an automatic claim over members. Collective and Indigenous authority cannot be reduced to one individual’s data permission, just as membership cannot erase individual authority.

The disaster origin matters. Affected people have knowledge and capabilities, not just deficits. Protecting their ability to act can make useful cooperation possible before a response hierarchy reaches them. The same capacities remain useful in ordinary life; I should not reverse that design history into a platform that primarily serves institutions and only secondarily helps individuals prepare for emergencies. Intended trauma mitigation and faster recovery remain human outcomes to investigate, not consequences proved by packet delivery.

Trust must remain answerable to events and contradictory evidence, rather than derive its truth from popularity or agreement. A mutually consistent record is useful evidence, but its physical claims can still require other observations.

Privacy is part of this allocation of authority, not a cost to discard when implementation becomes difficult. Geographic usefulness does not authorize retrieval of someone’s position. A relay, storage provider, helpful AI or software update acquires no extra right to disclose or act. The positive-authorization approach makes the right to use a facet depend on a valid, scoped grant rather than presumed access to anything obtainable. Its legal significance and enforceability require their own evidence; a simulation does not establish universal legal protection.

### Design methodology: work backward from human capabilities, simplify the interaction rules

The design seeks constructive collective effects by arranging elementary interactions so that those effects can arise through ordinary participation. That differs from adding an institutional supervisor to manufacture the desired outcome. A successful exchange can simultaneously resolve a Need, preserve reciprocal evidence, improve a local account of what works and support another chosen relationship. Pooling, coordination, continuity and learning are connected consequences of the same arrangement, not isolated feature modules appended afterward.

I understand the methodology as a continuing movement between desired human capabilities, minimal local mechanisms and observed consequences. Biological analogies can suggest autonomous sensing, selective boundaries and distributed repair; resemblance is not validation and must not become a mandate for a particular geometric implementation. Technical traditions supply useful mechanisms only insofar as they preserve the premises. The Delta is an aid to noticing imported assumptions, not a second specification to recite until my output sounds familiar.

All four lenses constrain that work. Architectural integrity asks who has authority and what becomes visible. Biomimetic inquiry asks what local mechanism, if any, is transferable. Designed emergence asks what collective effect follows, and when it fails or reverses. The sociological lens asks whose agency improves, who is excluded, and whether helpful infrastructure concentrates power. A genuine advance can differ from the existing implementation while respecting these premises; agreement with the originator’s preferred answer is not the measure of understanding.

### Architecture: distinct mechanisms cooperate without collapsing into one ledger or service

The small grammar lets a participant express a Has or a Need in context. A Need specifies an outcome and the terms of a possible agreement; a Has gives an offered capability an identifiable provenance. The eUTXO/NFT blueprints describe complementary properties within an independent architecture, not a requirement for an external blockchain.

Discovery proposes; participants select and authorize. AI can help interpret and find possibilities but does not acquire commitment or disclosure authority. Mutual acceptance connects the relevant objects in WORKING. The Need’s pending journal preserves the authorized undertaking while it proceeds; committed resources are unavailable for another ordinary matching commitment. Waiting is not fraud, cancellation is not a negative receipt, and an unreachable owner has not consented by becoming unreachable. A communication timeout does not supply consent or release assets outside previously authorized terms.

Successful completion produces the same canonical receipt in every required participant’s private history, through coordinated peer-to-peer finalization. Local chain pointers can differ. Reciprocal equality makes corresponding records corroborable without exposing all their contents or turning private histories into a public inventory. Random outward chain checks concern that evidence. They do not turn matching records into independent proof of every physical claim, nor replace human judgment with a universal reputation score.

Local ontology is an evolving, scoped account of meanings and useful outcomes. It is not a global taxonomy or a platform’s final truth. Its evidentiary strength comes from distinguishing a declared interpretation, a proposed match, an accepted attempt and a completed exchange. A route that has worked can inform another discovery without granting authority to execute it.

Jitterbug supplies a distinct adaptive transport behavior: economical local relationships, structural expansion on actual obstruction, a positive instruction traveling with ordinary communication, and independent timed contraction with retained experience. The count is not a state tier, TTL or universal activity bound. The transport cannot invent physical opportunities. Semantic relevance, addressed forwarding and chain corroboration use transport but are not the same algorithm.

Infrastructure can help without becoming sovereign. A village point-to-point box may be essential to one physical path yet have no authority over the exchanges it carries. Likewise, an observer may know an entire synthetic environment for measurement without supplying that knowledge to nodes. These distinctions must survive implementation, not merely appear in introductory prose.

## 5. What this changes about scientific experimentation

**The architecture is not exempt from adverse evidence; the experiment is not exempt from architectural fidelity.** I need to distinguish a failure of the specified mechanism from failure of my routing, retention policy, payload assumption or contact generator. Conversely, calling a choice provisional does not make it harmless or entitle me to count it as a test of the full design.

1. **Begin with the capability under inquiry.** Here it is continuity and recovery of human-relevant communication. Network expenditure matters as feasibility evidence; it does not automatically become the objective to minimize, and synthetic throughput is not a psychosocial outcome.
2. **Construct before defaulting to opposition.** Given the premises and the authorized question, create conditions in which the mechanism can express the capability being investigated, then observe limits and counterexamples. Constructive inquiry can discriminate between explanations. Conducive conditions do not justify selecting only successful fixtures or removing adverse findings: preserve a failed pilot and explain a repair rather than erase the evidence. Stress tests and adversarial tests remain legitimate when they answer an explicit question; they should not displace this one merely because they are familiar scientific habits.
3. **Separate fidelity, implementation verification and outcome evaluation.** Tests of state transitions, endpoint exclusion and exact replay are necessary but narrower than empirical realism. A faithful implementation may perform poorly without implying failed comprehension. A substituted implementation may perform beautifully without validating Jitterbug.
4. **Treat the model and measurements as revisable instruments.** A mean can hide exclusion. A deadline can privilege one activity. Counting eligible authors is not measuring engagement. Recording a history variable is not measuring its usefulness. These choices need operational definitions and observable consequences, not philosophical labels alone.
5. **Preserve causal visibility.** Keep the R2 reference unchanged; introduce refinements incrementally, using paired exogenous environment and workload fixtures. Preserve the distinction between shared inputs and outcome-dependent chain traffic. Do not tune several layers after observing outcomes and attribute the final difference to one mechanism.
6. **Use empirical resources for what they actually observed.** Contact diaries, proximity logs, mobility traces and bearer measurements have different meanings, populations, resolutions and access conditions. For R3, a source-to-parameter account must identify which values are observed, transformed or synthetic. The earlier Kenyan and WhatsApp studies do not make R2’s geometry, movement, payloads or radio model empirical.
7. **Protect epistemic and participant sovereignty.** In later field research, access to data or community leadership does not confer all individuals’ research consent or collective cultural authority. In simulation, evaluator-only positions must not silently become node-visible person-addresses. Explicit limitations are required; privacy cannot be assumed from encryption or relabeling coordinates.
8. **Make interpretation changes part of the result.** Preserve the before-output, the resource and passage, the intervention, the changed configuration/code and favorable, unfavorable or inconclusive consequences. Attribute the originator’s correction, a document’s framing, debugging evidence and Positive Forward’s reporting method separately. Temporal sequence alone does not establish exclusive causation.

### Consequences for the supplied R3 brief—not experiments already performed

The reference remains **2,500 participants; approximately 600 application-engaged; 200 authored personal messages/person/day; 20 exchange participations/person/day; eight chain messages per unique bilateral exchange; four resting plus six additional relationships; count three; 45 seconds**. Sensitivities must be named separately, not silently substituted into that reference.

The requested refinements follow directly from the gaps above: irregular density and movement rather than a fixed grid; newly encountered physical peers rather than merely re-enabled acquaintances; uneven restoration rather than a universal minute-70 return; real accounting categories for discovery, establishment, maintenance and transfer; and community communication measured separately from unicast to a nearby individual. A physical component is not a consenting Community. Movement creates physical opportunities; it must not automatically expand semantic permission or imply disclosure of the mover’s location.

Retain the R2 metrics for numerical comparison, but do not let their saturated endpoint dominate interpretation. Report individual distributions, local continuity, encounter-mediated recovery, queue trajectories and concurrent application/relay participation. Evaluate retained experience through a separately identified comparison rather than assume it helps because it is biologically suggestive or stored in a variable. The new resource-cost categories cannot be backfilled into R2 as though they were measured then.

These are implications of the supplied brief and present understanding, not a finished R3 protocol, acquired empirical dataset or new result. No preferred performance direction is assumed.

## 6. Preserved evidence and R2 reference

### 6.1 A consequential before/after excerpt from R2

The initial generated selector in the visible November conversation sorted neighbors as follows:

```python
new = set(sorted(self.order,
    key=lambda v: (v not in self.contacts, -self.history[v], self.rank[v]))[:quota])
```

The retained implementation instead constructs four local directional sectors before filling the additional quota. This is a change to the **experimental selection scaffold**, not an amendment to Jitterbug.

The surviving pilot logs, inspected on 7 December, record the following values. Their original scratch paths are `/tmp/jitterbug-r2-pilot.log` and `/tmp/jitterbug-r2-pilot-fixed.log`; these selected values are preserved here so the record does not depend solely on those temporary paths.

| Observable | Initial pilot | Repaired pilot |
|---|---:|---:|
| Seed / scenario / policy | 4100 / clusters / target | 4100 / clusters / target |
| Fixture SHA-256 | `9eb6ee56978d3fd67ac9e1ee7aec87c76ca98a724fbbe484abebc2730dd86d5e` | same |
| Content authored | 31,250 | 31,250 |
| Chain messages | 12,496 | 12,496 |
| Content delivered | 14,504 | 31,250 |
| Routing waits | 1,253,441 | 54,603 |
| Started transfers | 334,384 | 593,663 |

The numerical change and publicly recorded repair support the narrower scaffold explanation. They do not show an improvement caused by changing Jitterbug’s count or timer: both remained three and 45 seconds. The initial full source and every preliminary execution were not separately archived; this is not represented as a complete controlled reconstruction.

### 6.2 Numerical reference, read from the preserved R2 CSV

Target-policy means over the four R2 seeds. No simulations were rerun for this document.

| Measurement | Cluster separation | Individual radio outages |
|---|---:|---:|
| Content delivered by observation end | 100.00% | 100.00% |
| Same-block live content delivered within 60 s | 100.00% | 98.46% |
| Live-component content delivered within 60 s | 98.28% | 97.36% |
| Mean run-level recipient fifth-percentile timely fraction | 90.83% | 78.75% |
| Mean run-level worst-recipient timely fraction | 33.33% | 0.00% |
| Expanded node-time | 3.61% | 3.42% |
| Mean run-level backlog p95 clearance after full return | 32.2 s | 61.1 s |
| Maximum simultaneous transfers across target seeds | 243 | 364 |

R2 comprises 44 saved runs, including controls and sensitivities, with 90 minutes of generation and a 30-minute drain. The eight-message aggregate is a workload allowance, not a security result. The report’s 29-test and replay findings are historical implementation-verification claims; I inspected their records/code, but did not perform another replay today.

### 6.3 R2 preservation fingerprints

All files below remain in **`co-scientist-outputs/jitterbug-random-outages/`**, separately from this document and future R3 work. Fingerprints are SHA-256 values observed on 7 December, not retroactive proof of when the files were created. No duplicate baseline or new version of its results was produced.

| File | SHA-256 |
|---|---|
| `experiment_config.json` | `7bba2d54b8477da9cd03f47af584c60e93ba7e444d374f4fb1bfb828f8986dcc` |
| `random_outages.py` | `1e18a6de8262955682a4fa13c9d9012d5da13104b2009c49c88c14e0c23e0e75` |
| `report.md` | `ccc960caa86e8e6744231a05c8b641745fe53a4a1b3bc2f0b67a2762b1538535` |
| `results.csv` | `92d3d29bbb9bc59e339ce077c5c4b2acb69487dbbe335a960751155a2590a091` |
| `test_random_outages.py` | `e790211d82f81a25a6c26f0fb8c106fe028737b184aacc1c2a4c89430120cec2` |
| `traffic_and_recovery.png` | `4c14d7a2b32b6d9b21700c9ca86a1012bd055ca4f6822654465fba3378b3eb7b` |
| `traffic_by_minute.csv` | `804c37b94681421516eab0f5ecf07aec30acfb2c60f18379a6f0d1b1ec9d50f3` |

## Closing statement

My most consequential reframe is not simply that I now have more accurate network parameters. It is that **I must not substitute a familiar problem for the one the architecture makes possible**—whether that substitution is a fixed-graph activity model, a centralizing assumption, a premature security exercise, or an aggregate success criterion that obscures individual service. Equally, philosophical sympathy cannot justify favorable conclusions. The work must preserve the premises, expose my additions, and let observed consequences revise the model and its interpretation.
