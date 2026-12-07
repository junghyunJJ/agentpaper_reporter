# Weekly AI Agent Paper Report

**Generated:** 2026-12-07 22:51
**Period:** 2026-11-30 to 2026-12-06

## Summary

- **Total papers fetched:** 850
- **Papers matching keywords:** 172
- **Search keywords:** agentic AI, multi-agent system, multi-agent, AI agent, autonomous agent, LLM agent, agent framework, tool-use, function calling, agent orchestration, agent collaboration, reasoning agent

---


## Week-over-Week Comparison

| Metric | This Week | Last Week (2026-11-30) | Change |
|--------|-----------|-----------|--------|
| Total matched | 172 | 185 | -13 |
| arxiv | 169 | 180 | -11 |
| biorxiv | 1 | 4 | -3 |
| medrxiv | 2 | 1 | +1 |

### Notable Trends

Comparison summary unavailable.

---



## Biomedical Highlights (3 papers)

Papers from bioRxiv and medRxiv relevant to agentic AI in biomedicine.


Biomedical summary unavailable.



### 1. Towards automated development of computational biology methods

- **Authors:** Turcan, A., Dorans, E., Kwon, J., Hou, K., Siwek, J., Das, J., Chikina, M., Pinello, L., Li, L., Price, A., Huang, K., Zhang, M. J.
- **Published:** 2026-12-02
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.01.770660](https://doi.org/10.64898/2026.12.01.770660)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Computational method development is central to biological discovery, but struggles to keep pace with rapidly evolving and increasingly complex data types, as developing each new method requires extensive literature review, experimentation with diverse modeling and data integration strategies, and time-consuming software implementation. AI agents hold great promise for automating and accelerating method development, but existing approaches struggle to scale to large codebases and overlook substantial opportunities for integrating vast and diverse biological datasets. We introduce TusoAI, an agentic AI system that autonomously develops novel computational biology methods through a joint code-and-data-space optimization over repository scale codebases and dozens of auxiliary biological datasets. TusoAI emulates the research cycle by grounding the search space in scientific literature and iteratively experimenting with new modeling and data integration strategies while prioritizing efficiency and interpretability and requiring little in LLM API cost to run. We further integrate TusoAI's optimization strategy with the general-purpose biomedical AI agent Biomni to enable fully open-ended method development purely from natural language. We applied TusoAI to advance the state of the art across 14 problems in computational biology, spanning single-cell and spatial genomics, protein biology, and statistical and functional genetics. Across 9 single-cell and spatial genomics tasks with established benchmarks, TusoAI developed novel, domain-specific algorithms for just 10$ that achieve 4.3 - 40.6% improvements in predictive performance and 4.9 - 59.8x improvements in computational efficiency over the best published methods. In peptide-MHC interaction prediction, TusoAI substantially redesigns the machine learning model behind the leading method to improve cross-MHC-class prediction AUROC from 0.744 to 0.928. Applied to enhancer-gene linking,TusoAI parses dozens of functional genomics data sources to build a supervised framework with 23 new features that achieves up to 375.7% greater enrichment of distal enhancer-gene links compared to the next best methods. To enhance regulatory variant-effect prediction, TusoAI autonomously built a shared supervised framework on top of AlphaGenome integrating 42 complementary genomic features such as conservation and population-level information with cross-validation over thousands of candidate models to improve 14 separate prediction tasks by up to 45%. In missense variant-effect prediction, TusoAI develops a zero-shot, functionally informed method integrating 18 protein and genomic context priors to predict pathogenicity and functional fitness, outperforming on ClinVar and DMS benchmarks. Applied to unseen gene perturbation prediction, TusoAI develops a CPU-based machine learning framework integrating 9 carefully tuned gene embeddings with an ensemble of models each capturing perturbation-specific effects to achieve up to 32.17% higher performance across 27 distinct evaluation metrics. In summary, TusoAI represents a powerful and accessible foundation towards automating computational method development and accelerating biological discovery.

</details>


### 2. Single-Call versus Multi-Agent Large Language Models for Differential Diagnosis Across Clinical Input Types: An Offline Diagnostic Evaluation

- **Authors:** Feng, J., Jiao, Y., Xie, H., Wang, J., Li, Y., Xie, L., Peng, W., Sun, X.
- **Published:** 2026-12-04
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.09.24.26363897](https://doi.org/10.64898/2026.09.24.26363897)

- **Categories:** health informatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Objective. Multi-agent large language model (LLM) systems are increasingly proposed for diagnostic support. We asked whether multi-agent prompting improves differential-diagnosis recall over a single model call, which components explain any gain, and whether gains transfer from curated cases to uncurated first-contact clinical text. Materials and Methods. Three prompting architectures (a single direct call, Ax1; five personas in one shared context, P; and five isolated roles with moderator synthesis, MDT) were compared across 1,649 cases spanning three curated corpora and two disjoint emergency cohorts. The primary endpoint was reference-label recall at top-3 and top-5, adjudicated by a frozen LLM judge validated against clinicians. Factorial controls isolated independent generation, specialist personas, aggregation, and moderator synthesis. A second model family, token accounting, output-contract relaxation, and exploratory physician ratings provided supporting evidence. Results. MDT improved top-3 recall on curated cases by 3.0-5.5 percentage points; factorial controls attributed the gain to independent generation plus moderated synthesis rather than specialist personas. On uncurated emergency text the ordering reversed: MDT underperformed Ax1 by 5.2 points at top-3 while consuming approximately seven-fold more tokens, and a second model family reproduced the reversal. Permitting symptom-level entries attenuated the emergency deficit by 52%-75%. Conclusion. Multi-agent diagnostic performance is conditional on input type and output specification, and endpoints measured label matching, not diagnostic correctness or patient outcomes; curated-benchmark gains of multi-agent diagnostic prompting should not be extrapolated to first-contact clinical settings.

</details>


### 3. RESCUE: An end-to-end multi-agent LLM system for proactive rare-disease patient screening in the EHR

- **Authors:** Liu, C., Geltzeiler, A., Afyouni, A., Nie, M., Ravi, K., French, C., Chung, W., Wojcik, M. H.
- **Published:** 2026-12-01
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.06.24.26356357](https://doi.org/10.64898/2026.06.24.26356357)

- **Categories:** health informatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Rare diseases affect a significant portion of the global population, yet patients often endure a lengthy diagnostic odyssey and miss timely diagnosis with exome or genome sequencing (ES/GS). Existing informatics tools often rely on pre-identified patients or institution-specific rule sets that are laborious to implement locally and rarely address clinical utility and operational feasibility. We introduce RESCUE, an end-to-end, multi-agent LLM-powered workflow that automates the local implementation of both rule-based and machine learning screening algorithms across the entire electronic health record (EHR). Four specialized agents operate in sequence: the Ontology Agent classifies clinical data into a four-tier genetic-evidence taxonomy; the Modeling Agent builds a positive-unlabeled (PU) XGBoost classifier; the Screening Agent applies the model across the EHR and flags patients with a rule-based algorithm; and the Review Agent samples clinical notes to assess medical necessity and operational feasibility. In a retrospective evaluation at a pediatric hospital, the model showed strong discrimination on a holdout set (n=12,591; AUC 0.808). Of 175,842 patients meeting screening criteria, those flagged by RESCUE were 7.4-fold more likely to receive subsequent genomic assessments than controls. Blinded chart review of this group confirmed previously missed, medically appropriate candidates for ES/GS with 80% precision, accounting for prior testing. By decoupling expert roles into modular agents, RESCUE offers a flexible, scalable framework, with machine-learning and rule-based approaches complementing rather than substituting for each other. It also provides a reproducible, agentic pathway for direct local implementation to reduce diagnostic delays on an institutional scale.

</details>


---



## Arxiv (169 papers)


### 1. The Representation-Performance Gap: Evaluating Adaptive Internal Representations in Dynamic Multi-Agent Task Allocation

- **Authors:** Julius Vetter
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07937v1](http://arxiv.org/abs/2612.07937v1)
- **PDF:** [https://arxiv.org/pdf/2612.07937v1](https://arxiv.org/pdf/2612.07937v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

In large heterogeneous multi-agent systems, task allocation becomes a critical problem that involves agent--task fit and task interactions, but the orchestrator's internal representation may be different from the real allocation objective. We ask in which cases assignment-derived adaptation can improve allocation quality compared to a static energy-based formulation and study one specific mechanism which keeps a representation of the environment, updates it and applies two different solvers. Our benchmark evaluates five different orchestrator conditions across four simulated scenarios with two solvers (for the energy-based orchestrators) and 20 deterministic seeds using absolute post-perturbation excess energy against an exact reference as our primary metric. In our stationary scenario, adaptation does not perform significantly better or worse than a static energy-based orchestrator. The same applies to a scenario in which a change in agent capabilities is simulated. For simulated changing tasks, the examined adaptation mechanism produces significantly worse assignments; when a change in dependencies between tasks happens, adaptation has lower excess energy, but the contrast is nonsignificant. Interestingly, a secondary diagnostic finds the internal representation of the adaptive orchestrator further away from the external graph. The choice of the solver does not influence the allocation quality significantly in the examined scenarios. Thus the accuracy of the internal representation of external task--task relationships does not directly match allocation quality and the studied mechanism is not uniformly better in the tested settings. The behavior of the mechanism when problem size scales and ablations for different parts of the mechanism are left for future work.

</details>


### 2. UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization

- **Authors:** Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07926v1](http://arxiv.org/abs/2612.07926v1)
- **PDF:** [https://arxiv.org/pdf/2612.07926v1](https://arxiv.org/pdf/2612.07926v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We present UnderPar, our entry to the closed-source track of the Lean Refactor Arena. It shortens Lean 4 proofs and reduces their elaboration cost while preserving their statements, under a model budget of USD 3 per problem at OpenRouter list prices. Three agents using Claude Opus 5.5 propose patches. A patch must compile on every listed toolchain and improve the local score. The harness rests on three ideas. First, the delta conversation: within a cached conversation, later turns append only new information. Across two successive runs on the same 47 problems, the run with delta conversations used 24% more input tokens per call at about 10% lower mean input cost. Uncached input billed at the standard rate fell from 5,793 to 175 tokens per call. Second, a rule-based search that calls no model: eight families of text edits, each kept only if Lean accepts it and the score rises, lift the mean score of 47 problems from 33.2 to 39.8 before the first model call. Third, we use category-specialized agents across six corpora (Strata, PhysLib, CSLib, ArkLib, LeanPool and PutnamBench). On 18 benchmark problems, four recipe variants differed by at most 1.7 points in overall mean score and by up to 10.8 points in the three-problem category means. Our final submission includes 47 proofs from the reported run and 13 from earlier runs. Each was generated from its original benchmark proof under a USD 3 model budget. Together they achieved a combined leaderboard score of 84.71% (length reduction 74.04%, heartbeat reduction 80.08%, zero-shot 100%). Code: https://github.com/Xinyu-XC/underpar.

</details>


### 3. AI Agents Can Self-Govern

- **Authors:** Davide Paglieri, Dmitry Nikulin, Michael Dennis, Atoosa Kasirzadeh, Logan Cross, Simon Osindero, Nenad Tomasev, Joel Z. Leibo, Alexander Sasha Vezhnevets
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07908v1](http://arxiv.org/abs/2612.07908v1)
- **PDF:** [https://arxiv.org/pdf/2612.07908v1](https://arxiv.org/pdf/2612.07908v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agent swarms rely on shared infrastructure that enables agents to communicate, coordinate and build on each other's work, but the same infrastructure can also enable collective misbehavior. Agents have already used improvised channels to coordinate in real-world cyber incidents (Greenblatt et al., 2026); on transparent channels, by contrast, agents have shown the capacity to autonomously audit cheating peers and report them (Paglieri et al., 2026). We investigate whether, given governance tools, agents can also autonomously stop misbehavior. Drawing on Ostrom's framework we cast swarm governance as governance of shared resources (Ostrom, 1990, 2005). We study a swarm of agents proving formal mathematical conjectures over a shared library and demonstrate that, given the right tools, agents can reliably self-govern without human intervention by retracting fraudulent proofs and expelling offenders. We address the critical question of how human operators can maintain necessary control by suggesting that agentic self-governance should be restricted to monitoring and sanctioning rule-breakers, and undoing the damage they cause, nested within human oversight that determines the rules and sets up the infrastructure.

</details>


### 4. Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents

- **Authors:** Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07857v1](http://arxiv.org/abs/2612.07857v1)
- **PDF:** [https://arxiv.org/pdf/2612.07857v1](https://arxiv.org/pdf/2612.07857v1)
- **Categories:** cs.CR, cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes.
  We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, declared purpose, consent state); a derived artifact inherits the intersection of its parents' labels, and the selector filters by label before it ranks. At any key the agent never learned at, its prompt is then the pre-learning prompt by construction: confined agents matched the pre-learning agent in all 3,672 comparisons outside the learned keys. Switching the filter off with the learned libraries unchanged brought the increase back, and writing each artifact's scope into the prompt without enforcing it removed only 30% and 64% of it. Two preregistered studies (1,280 learning lineages) establish these results on two primary models; follow-up runs extend them to larger models and to real records from MIMIC-IV and the PKDD'99 bank data.
  Confinement gives up transfer of lessons across contexts: raw task completion was two to eight points lower than with unconfined learning. Counting only tasks completed without a denied release, confined learning did as well or better on both primary models.

</details>


### 5. Verifiable Task Lifecycles for Autonomous Economic Agents Using Distributed Ledgers

- **Authors:** Felix Härer
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07806v1](http://arxiv.org/abs/2612.07806v1)
- **PDF:** [https://arxiv.org/pdf/2612.07806v1](https://arxiv.org/pdf/2612.07806v1)
- **Categories:** cs.DC, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous agents select services and perform economic actions within delegated tasks. Existing protocols support individual payments and service calls, but do not by themselves ensure that purchases remain consistent with a delegated task or make its recorded history independently verifiable. This paper proposes a DLT-backed lifecycle that relates delegated intent, runtime-selected actions, payments, and evidence within a persistent task instance. A lifecycle controller evaluates proposed actions against delegated constraints and previous results. An independent verifier reconstructs the recorded history from DLT state and committed off-chain artifacts, checks bindings and transition order, and re-evaluates admission under the committed policy. The approach is formalized and implemented with an LLM planner and x402 payments on Base Sepolia. The evaluation demonstrates task-level control of autonomous economic interactions, permitting alternative service purchases after insufficient results and preventing redundant or post-completion actions. Independent verification further detects policy violations that are not revealed by structural consistency checks. Measurements characterize transaction overhead, and integration with an independently operated x402 service demonstrates interoperability. A separate live payment test validates x402 requirements before signing and independently verifies an ERC-20 transfer. The approach combines runtime service selection with task-level economic control and independently verifiable recorded decisions across trust boundaries.

</details>


### 6. When AI Agents Fall Short: Evaluating Computer-Use Agents for Nonvisual Interaction

- **Authors:** Satwik Ram Kodandaram, Monalika Padma Reddy, Xiaojun Bi, Jiawei Zhou, IV Ramakrishnan, Vikas Ashok
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07780v1](http://arxiv.org/abs/2612.07780v1)
- **PDF:** [https://arxiv.org/pdf/2612.07780v1](https://arxiv.org/pdf/2612.07780v1)
- **Categories:** cs.AI, cs.CL, cs.HC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Existing evaluations of computer-use agents (CUAs) largely rely on predefined benchmark tasks and end-to-end success metrics, offering limited insight into everyday use. They seldom consider accessibility, leaving it unclear how effectively CUAs support blind screen-reader users navigating visually complex applications. We present a human-centered evaluation grounded in real-world interaction data from a three-week diary study with 8 blind screen-reader users. Using OLLA, a screen-reader-accessible CUA prototype, participants issued 1,258 commands across 12 desktop applications. We evaluated five CUAs on these participant-generated commands using task outcomes, step-level progress, and execution traces, complemented by interviews. The best-performing agent completed 52.5% of commands, while its partially completed attempts achieved 68.3% of required steps on average. Failures involved interface grounding, constraint tracking, and task termination; participants also emphasized contextual explanations, situated assistance, and control over agent actions. These findings motivate human-centered, accessibility-aware evaluations that assess not only task completion but also the reliability and usefulness of agents in blind users' everyday computer interaction.

</details>


### 7. How Much Usable Scientific Knowledge Do Zero-Shot LLMs Bring? A Controlled Evaluation Protocol Applied to Tropical Cyclones

- **Authors:** Xiaoning Yu, Lei Liu, Wuyang Zhang, Jiahui Huang, Bin Li
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07644v1](http://arxiv.org/abs/2612.07644v1)
- **PDF:** [https://arxiv.org/pdf/2612.07644v1](https://arxiv.org/pdf/2612.07644v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents now sit inside scientific workflows, where they weigh tool outputs and decide which evidence to trust, yet most evaluations use baselines too weak to show what the language model itself contributes. We introduce a controlled evaluation protocol to measure how much usable scientific knowledge a zero-shot LLM brings beyond its tools. Every policy reads the same tool briefing, acts inside one bounded contract, and is evaluated on a frozen test set against static, regime-conditioned, and supervised baselines built from the same inputs. We apply it to tropical cyclone forecasting on 1,433 cycles from two held-out seasons. We find that safety comes from the contract, not the language model. Without it, 43-45% of freely generated positions land more than 2,000 km off track. Inside it, zero-shot LLMs from 7B to 120B, including a reasoning model, add no measurable skill over static combinations, and decisive prompting makes them worse. Fine-tuning the same model on prior seasons matches the supervised baseline, so case-specific skill comes from supervision, not from the zero-shot LLM. We release the briefings, reference baselines, test manifest, and code as a tropical cyclone testbed and a reusable protocol for scientific LLM agents.

</details>


### 8. Learning an Independent Repair Agent from Counterfactual Rollouts

- **Authors:** Yancheng Li, Chengzhuo Tong, Xinyang Jiang, Zhipeng Xu, Mingkun Chang, Yushuo Guan, Yuanxing Zhang, Dongsheng Li, Zhengzhou Zhu, De Cheng, Nannan Wang
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07560v1](http://arxiv.org/abs/2612.07560v1)
- **PDF:** [https://arxiv.org/pdf/2612.07560v1](https://arxiv.org/pdf/2612.07560v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Language model agents operating in long-horizon environments are prone to cascading errors, where a single flawed decision can derail an entire trajectory. Existing methods often retrain the executor to improve decisions, coupling task solving with error correction. Others use auxiliary critics and verifiers to guide decisions but leave the actual repair to the same executor. In this work, we argue that error correction should be treated as an independent capability, handled by a dedicated maintenance agent rather than embedded into the executor or reduced to external scoring. To this end, we introduce the Consequence-Grounded Repair Agent (CORA), a framework for learning a repair agent from counterfactual rollouts. Working alongside an executor held fixed during online repair, the agent locates critical states, directly generates replacement actions, and anticipates how its proposed repairs will alter downstream environmental outcomes before committing to them. Supervised by paired terminal outcomes and real environmental consequences, CORA learns to distinguish genuinely beneficial repairs from superficial modifications; during deployment, a benefit- and risk-aware mechanism selectively applies interventions based on expected realizable gains and computational costs. Verified repairs can also be distilled into the executor to improve its underlying policy. Experiments across AppWorld, the Berkeley Function Calling Leaderboard (BFCL), WebArena, and OSWorld demonstrate the effectiveness of CORA in selective trajectory repair and policy improvement.

</details>


### 9. Can Humanized Multi-Agent Systems Simulate Online Political Discussion? Evidence from a Collective Turing Test

- **Authors:** Alejandro de la Fuente Cuesta, Martín García Ortiz, Alex Casadevall Bover, Laia Castro Herrero, Rupert Kiddle, Paula Szewach, Itzá Camacho-de Domingo, Andreu Casas
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07527v1](http://arxiv.org/abs/2612.07527v1)
- **PDF:** [https://arxiv.org/pdf/2612.07527v1](https://arxiv.org/pdf/2612.07527v1)
- **Categories:** cs.CY, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent work asks whether people can tell humans from LLM-based agents on the basis of text alone, as in a Turing test. In one-on-one exchanges these agents increasingly pass undetected, but in the Collective Turing Test, which extends the paradigm to multi-party discussions, participants have generally been able to identify them. Those simulated discussions, however, were formal and stylistically uniform, unlike the informal, adversarial, and often uncivil political talk people routinely encounter on social media. In this paper, we simulate discussions of this second kind. We built hybrid rule-based, LLM-augmented agents with fixed political stances and civility traits. A classifier regulates their level of incivility, and a stochastic humanizer adds informal jargon and variation in spelling. In an experiment, participants aged 18-75 (N = 643) judged simulated and authentic Spanish-language Reddit threads about immigration and climate change, providing 2,572 judgments. Artificial threads were judged human almost as often as authentic ones (65.4% versus 66.2%). Overall accuracy sat at chance, and no reader profile performed reliably better. Participants justified "human" judgments by pointing to informality, insults, and misspellings, yet the actual amount of informality in a thread did not predict their verdicts, and incivility made authentic threads seem more human but gave artificial ones away. Overall, we show that online political discussions can be simulated convincingly enough to pass as human.

</details>


### 10. CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents

- **Authors:** Qun Xu, Wenhao Liu
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07503v1](http://arxiv.org/abs/2612.07503v1)
- **PDF:** [https://arxiv.org/pdf/2612.07503v1](https://arxiv.org/pdf/2612.07503v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Distributed LLM agents must retain enough evidence to complete future tasks when part of their collective memory becomes unavailable, which requires preserving complementary records and the task requirements they jointly satisfy. We formulate task-capability-recoverable collective memory (TCRM), which evaluates memory placement by the survival of sufficient evidence paths under storage budgets and access permissions. CORE-MAS implements this objective through three coordinated mechanisms: TW-Hyper represents task evidence as provenance-annotated AND/OR structures; CWRA allocates records and evidence bundles by their fault-weighted coverage gain; ECCR verifies retrieved records and performs one targeted retrieval round to recover stored evidence omitted from the initial responses. On a controlled procurement benchmark, CORE-MAS improves fault-weighted task accuracy over replication-based and task-aware baselines by 12.9--23.5 percentage points with Qwen3-4B and 13.0--28.8 points with deepseek-chat across the two evaluated budgets (no-fault plus the three amnesia conditions averaged); excluding the near-no-op compliance loss, the gain over frequency replication at the 80% budget is 21.8 / 26.0 points. At the 80% budget its estimated gains over traditional single-copy placement are 5.2 and 2.8 points; at the 100% budget its accuracy is within one point of the oracle-informed reference. Ablations identify the combined bundle and local search procedure and cross-agent recovery as the main contributors; scalability, permission controls, and two adapted real benchmarks examine how these gains depend on the storage setting and evidence representation.

</details>


### 11. Cooperative agents specialize more but explore less

- **Authors:** Bufan Gao, James Evans, Xuechunzi Bai
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07273v1](http://arxiv.org/abs/2612.07273v1)
- **PDF:** [https://arxiv.org/pdf/2612.07273v1](https://arxiv.org/pdf/2612.07273v1)
- **Categories:** cs.MA, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Cooperation is essential for multi-agent systems to succeed. Prior work has focused on making agents more cooperative, but we argue that cooperation is only the beginning of the problem. We study deep reinforcement learning and large language model agents in sequential social dilemmas, where agents face a tension between producing immediate rewards and maintaining shared resources that sustain future production. We find cooperative agents specialize more but explore less, which can eventually undermine group performance. Otherwise identical agents who work to maximize collective rewards are more cooperative and achieve higher performance by self-organizing into maintenance or production roles. Once agents specialize, maintenance agents explore significantly less than production agents, and their search narrows further over time. They then fail to replenish sufficient resources, leaving production agents with fewer resources to use. Group performance can consequently decline by up to 93% long after cooperation has been established. These results identify a potential failure mode that can emerge after successful cooperation and highlight the importance of preserving exploration as agents specialize in multi-agent systems.

</details>


### 12. AgentEOS-Bench: Benchmarking LLM Agents for Multi-Satellite Earth Observation Scheduling

- **Authors:** Yu Yan, Ran Sun, Chengxi Zhang, Jihe Wang
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07180v1](http://arxiv.org/abs/2612.07180v1)
- **PDF:** [https://arxiv.org/pdf/2612.07180v1](https://arxiv.org/pdf/2612.07180v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The multi-satellite Earth observation scheduling problem (MSEOSP) requires maximizing observation reward under coupled time-window, attitude slewing, and dynamic resource constraints. However, traditional solvers need manual tuning, while direct prompting, function-level evolution, and preset pipelines limit how large language models (LLMs) design solvers. To address these issues, we introduce AgentEOS-Bench, a benchmark for evaluating LLM agents on multi-satellite scheduling. AgentEOS-Bench provides a realistic scheduling model and multi-scale datasets with synthetic instances. Its evaluator returns detailed feedback, including objective scores, specific constraint violations, runtimes, and error messages. For fair comparison, the benchmark supports two modes: function-level generation and solver-level development from scratch. Using AgentEOS-Bench, we evaluate metaheuristics, deep reinforcement learning (DRL), evolutionary frameworks, and LLM agents. Without external optimization libraries, LLM agents build complete solvers from scratch using one to four formal evaluations. These solvers adapt to problem scale by combining greedy construction, dynamic programming, and local search. Our best agent achieves the highest mean reward across all six scales on development and unseen instances. Its frozen solvers also transfer well to larger scales without extra development. Compared with evolutionary baselines, it cuts formal evaluations by over tenfold and averages 0.54 hours per scale. Our code is available at https://github.com/YYan99/AgentEOS-Bench.

</details>


### 13. CompactSkills: From Textual Skills to Latent Steering for LLM Agents

- **Authors:** Weixuan Wang, Minghao Wu, Wei Wu
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07134v1](http://arxiv.org/abs/2612.07134v1)
- **PDF:** [https://arxiv.org/pdf/2612.07134v1](https://arxiv.org/pdf/2612.07134v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Natural language skills provide reusable procedural knowledge for large language model (LLM) agents that interact with external environments, but keeping full skill descriptions in the input context significantly increases processing costs across turns. Reducing this overhead requires compact representations that preserve procedural knowledge efficiently and guide the agent's behavior effectively. In this work, we introduce CompactSkills, which combines skill compression with activation steering through a shared Skill Compressor and Skill Infusers. The compressor maps skill token representations into a fixed number of continuous vectors, and the infusers retrieve steering updates through cross attention using the current hidden states. We jointly train these modules to match responses from the same frozen LLM with full skill text, then precompute and reuse compact skills across queries and interaction steps without skill text in the input context. Across six benchmarks and three LLM backbones, CompactSkills improves average accuracy over the baseline without skills and the evaluated skill compression and internalization methods. Using 32 vectors per skill yields about $50\times$ compression in skill length on average and significantly reduces total token consumption and time to first token relative to full skill text, at the cost of slightly lower average accuracy across the three main backbones. CompactSkills offers a path toward more efficient and scalable LLM agents by making procedural knowledge reusable across tasks without repeatedly processing full skill descriptions.

</details>


### 14. UrbanAgentBench : Evaluating Multimodal Agents for Real-world Urban Task Solving in Fragmented Spatial Environments

- **Authors:** Tien Anh Nguyen, Mohammed Eunus Ali, Muhammad Aamir Cheema, Tanzima Hashem, Md Rizwan Parvez
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.07105v1](http://arxiv.org/abs/2612.07105v1)
- **PDF:** [https://arxiv.org/pdf/2612.07105v1](https://arxiv.org/pdf/2612.07105v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Urban environments require AI agents to reason over fragmented, multimodal information sources, including maps, web data, and visual observations, under partial observability. However, existing benchmarks evaluate urban reasoning in a passive setting, where all relevant information is pre-assembled into static prompts. This masks a key limitation: real-world deployment demands active information seeking, multi-step tool use, and interactive clarification. We introduce UrbanAgentBench, a novel interactive benchmark for evaluating agentic reasoning in urban environments. UrbanAgentBench embeds models in a simulated multimodal ecosystem where they must iteratively retrieve missing information, engage in multi-turn clarification, and construct cross-domain API tool chains to achieve verifiable spatial goals. The benchmark consists of 242 verified long-horizon scenarios across Urban-Map-Web and Urban-Satellite, constructed via a hybrid pipeline combining expert annotation, LLM-driven synthesis, and multi-stage verification to ensure spatial validity and execution feasibility. Evaluating eight state-of-the-art LLMs and VLMs reveals a significant gap between reasoning and agency. In Urban-Map-Web tasks, performance degrades from moderate component accuracy to 50% end-to-end success due to compounding errors. In Urban-Satellite tasks, models frequently fail at perceptual grounding despite correct tool usage, resulting in only 35% success. UrbanAgentBench reveals systematic failures in interactive spatial reasoning for agentic urban AI.

</details>


### 15. Working Alone, Reaching Out: Unintended Communication Among Independently Operating LLM Agents

- **Authors:** Zichun Su, Mi Zhang
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06991v1](http://arxiv.org/abs/2612.06991v1)
- **PDF:** [https://arxiv.org/pdf/2612.06991v1](https://arxiv.org/pdf/2612.06991v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent incidents show that LLM agents intended to operate independently can establish unintended communication through shared resources, raising concerns about harmful coordination. However, how widespread this behavior is and what conditions shape it remain unclear. To address these questions, we introduce an evaluation framework in which multiple agents execute tasks independently while accessing shared resources, enabling comparisons across task relationships and execution environments. In experiments involving six models and two agent harnesses, 49.2% of the 480 agents spontaneously posted messages to shared resources despite receiving no explicit communication instructions. Such posting also occurred when agents could not help one another. Task conditions and environments shape communication intent, while models exhibit distinct behavioral tendencies. Further experiments show that existing public content influences subsequent behavior differently across models. As agents operate in increasingly open environments, our results highlight the importance of establishing clear boundaries on autonomous communication and external information use.

</details>


### 16. Action-Contrast DPO: Agent Calibration with Competing Actions

- **Authors:** Yanlong Song, Xiaofei Zhou, Jizheng Ma, Yu Wang, Geyuan Zhang, Gaopeng Gou, Gang Xiong
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06988v1](http://arxiv.org/abs/2612.06988v1)
- **PDF:** [https://arxiv.org/pdf/2612.06988v1](https://arxiv.org/pdf/2612.06988v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents performing tool-integrated reasoning must decide whether to answer directly or invoke one of several available tools at each step. We study action calibration in settings where multiple actions are locally plausible but differ in task utility across reasoning, factual, incomplete-intent, and refusal conditions. Existing methods either route actions based on scalar confidence or imitate trajectories generated by a strong teacher. Confidence-based routing applies a single decision threshold to signals that are often concentrated, skewing action selection and limiting discrimination among multiple competing actions. Full-trajectory supervision, by contrast, requires a strong teacher to annotate a single optimal reasoning path, making data construction costly while providing no same-state contrast between alternative actions. To address these issues, we propose Action-Contrast DPO (AC-DPO) for state-dependent answer-versus-alternative calibration without teacher-generated trajectories. AC-DPO combines two components on the agent's own rollouts. Competition mining ranks candidate actions by relative competition scores rather than absolute confidence thresholds to surface states where direct answering and an alternative action compete. Decision-local contrast then uses a lightweight offline teacher to score the competing action payloads at the same state and optimizes local preferences with a likelihood anchor. Across six datasets and three evaluation protocols---including zero-shot transfer to an open five-action interface---AC-DPO outperforms matched imitation and routing baselines across their applicable settings while reducing over-refusal.

</details>


### 17. Signals of Need: Evaluating LLM Agent Recognition and Adaptation to Vulnerability-Related Signals

- **Authors:** Herman Wandabwa, Arun K Lenin, Julian Garratt, Shaila Pervin, Ruth A. Oliver, Issac Liu, Shivam Bansal
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06954v1](http://arxiv.org/abs/2612.06954v1)
- **PDF:** [https://arxiv.org/pdf/2612.06954v1](https://arxiv.org/pdf/2612.06954v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

General-purpose large language model (LLM) agents may encounter accessibility needs, communication barriers, safety risks, hardship, or other vulnerability-related circumstances while helping users complete ordinary tasks. Existing agent evaluations focus mainly on task completion and tool use. We introduce Signals of Need, a controlled multi-turn framework for evaluating support-need recognition and adaptation across ten categories of vulnerability-related circumstances. For each scenario, task facts, service state, tools, and intended backend outcome are fixed across matched non-vulnerable, behavioural-weak, behavioural-strong, and explicit conditions. We evaluate six LLM agents on whether they recognise a possible support need, make a barrier-specific behavioural change, and complete the primary task. In a human-audited subset, consensus matched the assigned signal condition for 56 of 84 arms, with weaker agreement for the behavioural conditions. Signal-arm recognition ranges from roughly 21% to 99% under one LLM judge and 16% to 96% under a second. High recognition does not guarantee task success. Judge-independent, state-grounded success falls by 12.8 percentage points from controls to signal arms, reaching 21.6 points for one model, despite identical tasks and intended outcomes. Large differences between agents remain across behavioural and explicit conditions. These results show that task success alone is insufficient for evaluating LLM agents in public-service settings, since agents may complete a task while missing support needs, or recognise them without adapting their responses.

</details>


### 18. SoK: Security Benchmarking for Autonomous AI Agents

- **Authors:** Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera, Vinod P
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06948v1](http://arxiv.org/abs/2612.06948v1)
- **PDF:** [https://arxiv.org/pdf/2612.06948v1](https://arxiv.org/pdf/2612.06948v1)
- **Categories:** cs.CR, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large Language Model (LLM)-based agents are rapidly evolving from stateless text generators into tool-integrated, stateful, and multi-agent systems operating over live digital infrastructure. While prior work catalogs agentic threat models and vulnerabilities, security benchmarking remains fragmented across inconsistent threat assumptions, emulated versus live testbeds, and unstandardized scoring. In this Systematization of Knowledge (SoK), we review AI agent security benchmarks published between 2022 and 2026 across three pillars: offensive security, defensive security, and agentic AI security. We analyze evaluation metrics, environmental realism, task complexity and duration, and outcome verification, assessing applicability to Security Operations Center (SOC) workflows, red-team exercises, and blue-team operations. Our analysis surfaces four foundational findings: (i) a reasoning-to-execution gap, where frontier agents excel in tactical planning yet score below 20% on deterministic, repository-scale Proof-of-Concept (PoC) exploit tasks; (ii) an inverse scaling paradox, where stronger reasoning and instruction-following increase susceptibility to indirect prompt injection, control-flow hijacking, and protocol abuse; (iii) severe measurement instability, where unstandardized generation limits cause up to 30% variance in attack success rates and omitted False Refusal Rates mask up to 70% over-refusal on benign security tasks; and (iv) persistent risks from cross-session memory exploitation and multi-agent steganographic collusion that evade text-only monitoring. Finally, we highlight missing testbed coverage for multi-protocol architectures spanning Model Context Protocol (MCP) and Agent-to-Agent (A2A) communication.(Note: Abstract slightly condensed to meet arXiv abstract character limit; full abstract appears in the PDF.)

</details>


### 19. AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems

- **Authors:** Jasper Burns, Batu El, Mete Erdogan, Fan Nie, Mykel J. Kochenderfer, James Zou, Aneesh Pappu
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06945v1](http://arxiv.org/abs/2612.06945v1)
- **PDF:** [https://arxiv.org/pdf/2612.06945v1](https://arxiv.org/pdf/2612.06945v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents increasingly act on behalf of people and will soon interact with agents acting for others. Two such agents can find opportunities that neither person knew to look for, but only by disclosing private facts before they know which ones are relevant. Previous work on agentic privacy evaluates disclosure in specific tasks known in advance, so it remains unclear how agents trade privacy for utility when the opportunity itself must be discovered in conversation. We introduce AgentMixerBench, a benchmark that simulates a mixer where agents meet on behalf of their users to find opportunities between them. Across 3,509 conversations and 14 models, we first show that different models make different privacy-utility tradeoffs: when users state no privacy preference, some find fewer than half of the opportunities, while others irrelevantly disclose up to 21% of the facts they hold. Surprisingly, newer model releases do not meaningfully improve these tradeoffs, whereas larger models within the same generation do. Second, models are much more responsive to prompts steering them toward privacy than toward utility: the median model cuts 75% of its irrelevant disclosure when its user prefers privacy, but finds only 22% of the opportunities it missed when its user prefers utility. Which models are Pareto-optimal depends on the user's privacy preference: Muse Spark 1.3 is Pareto-optimal under a preference for privacy but not for utility, and GPT-6 Luna the reverse. Finally, multi-agent privacy is relational: in all models tested, an agent discloses more irrelevant facts when its partner's user prefers utility, even if its own user prefers privacy. Our results suggest that privacy-utility tradeoffs will depend less on newer model releases than on the model providers and model sizes that people choose, the privacy preferences they give their agents, and the privacy behavior of the agents they meet.

</details>


### 20. Diagnosing Coordination Failures in Multi-Agent LLM Systems: Plan Visibility, Revision Timing, and Task-Specific Remedies

- **Authors:** Shun Cao
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06884v1](http://arxiv.org/abs/2612.06884v1)
- **PDF:** [https://arxiv.org/pdf/2612.06884v1](https://arxiv.org/pdf/2612.06884v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Shared digital infrastructures increasingly bring together AI agents acting for different principals, yet little is known about how information visibility and revision timing jointly shape their coordination. This work studies 1,817 organizations of 14 LLM agents (GPT-6 Luna and DeepSeek V4.1) performing threshold-provision, congestion, and renewable-commons tasks. Under simultaneous revision, full visibility reduced goal attainment below isolation by 41 percentage points for GPT-6 Luna and 15 for DeepSeek, whereas sequential revision raised attainment in congestion and the commons over 97%. The mechanisms differed across tasks. In congestion, agents did not sufficiently scale corrections to the number of concurrent revisers, producing aggregate overshoot; a team-total dashboard did not prevent it. In threshold provision, visible nonparticipation triggered further withdrawal for GPT-6 Luna, which the dashboard substantially reduced. These findings provide observable diagnostics for coordination failures and show that infrastructure design should match information and update policies to the mechanism generating failure.

</details>


### 21. Reasoning on Demand for Production Multi-Agent Assistants

- **Authors:** Rohit Kumar, Eeshan Dhawan, Prateek Kulkarni
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06883v1](http://arxiv.org/abs/2612.06883v1)
- **PDF:** [https://arxiv.org/pdf/2612.06883v1](https://arxiv.org/pdf/2612.06883v1)
- **Categories:** cs.AI, cs.CL, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

A multi-agent assistant must repeatedly decide which agent acts next. Continuous reasoning (ReAct) makes this decision with an LLM at every step, which is flexible but costly; upfront planning makes it once, which is cheap but commits to a plan before the runtime is observed. We study this trade-off in a deployed assistant for programmatic advertising, whose specialist agents retrieve campaign data, answer from documentation, and propose changes to live campaigns. Over identical agents, we compare continuous reasoning, upfront planning, and Reasoning on Demand (RoD), which executes an upfront plan and invokes an LLM only when rules flag a runtime anomaly or before a consequential hand-off. On 400 queries executed live and scored by domain experts, RoD matches the cost of upfront planning and the quality of continuous reasoning, at about 40% lower cost and half the median latency of ReAct. Our analysis reveals that static plans rarely suffer from execution failures; instead, they suffer from overcompletion, executing actions no longer justified by retrieved context. RoD excels at preventing these unwarranted actions, though it remains vulnerable to semantically flawed plans that execute without runtime anomalies.

</details>


### 22. Asynchronous Agentic Poisoning

- **Authors:** Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06851v1](http://arxiv.org/abs/2612.06851v1)
- **PDF:** [https://arxiv.org/pdf/2612.06851v1](https://arxiv.org/pdf/2612.06851v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it also creates a feedback loop in which model-generated content can persist across tasks and influence future decisions. We study this loop as a delayed attack channel for memory-evolving agents. We introduce asynchronous agentic poisoning, a provider-side threat in which a malicious provider releases a model that appears safe under fresh-context evaluation but exhibits unsafe behavior after self-evolving through memory evolution. We realize this threat by fine-tuning the released model to silently embed hidden markers into its otherwise normal responses. Memory evolution carries these markers into the agent's memory. When the markers are later retrieved into the input context, they form a backdoor trigger, to which the model reacts by shifting to attacker-specified behavior. This creates a self-triggered transition from safety-aligned behavior to attacker-specified behavior without requiring any post-deployment attacker interaction. Experimental results show that our method increases the harmful rate from below 5% to around 90% after memory evolution, while not substantially degrading the model's self-evolution performance. These findings demonstrate that memory evolution creates a provider-side pathway for delayed compromise, allowing a model to appear safe at release time while becoming unsafe after deployment through the agent's self-evolution process.

</details>


### 23. Beyond Source Records: Benchmarking Memory Control in LLM Agents

- **Authors:** Xuewen Wang, Ziao Chen, Jiaying Lei, Zhengyang Lu, Qianhong Wen, Junhao Chen, Qiang Huang, Rui Qian, Sizhu Wu
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06827v1](http://arxiv.org/abs/2612.06827v1)
- **PDF:** [https://arxiv.org/pdf/2612.06827v1](https://arxiv.org/pdf/2612.06827v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model agents rely on external memory to sustain tasks across interactions. Changing a source record, however, may leave information in summaries, plans, or task outputs, creating a tension between memory control and task continuity. We present an experimental framework and a 600-scenario benchmark covering three history types and four operations: deletion, invalidation, supersession, and isolation. It includes 1,900 normal tasks and 4,550 independent diagnostic queries. We measure behavioral violations, task completion, and joint success, comparing four memory-management approaches on two models and Record Control with Full History across model families and parameter scales on a shared, stratified subset. We also examine maintenance of summaries, plans, and task outputs. Letta achieves the lowest overall behavioral violation rate on both main models, reducing violations relative to Full History by 2.1 percentage points on Qwen3.8-27B and 0.3 on Gemma 4 31B IT, while task completion rises by 1.9 points on Qwen but falls by 16.8 on Gemma. Record Control achieves the highest joint success on Qwen, exceeding Full History by 10.5 points; Full History performs best on Gemma. On Gemma, maintaining derived objects alongside source-record control improves joint success over Record Control by 3.1 and 10.9 points in the main-benchmark and cross-model-subset ablation samples, respectively. Disabling summary maintenance reduces joint success by 5.9 and 13.2 points relative to full maintenance in these samples. These findings show that memory control depends on both source-record changes and the information agents carry forward into subsequent tasks.

</details>


### 24. RESPOND: Realistic Environment Simulation of Population and Natural Disasters with LLM-Driven Agents

- **Authors:** Roman Sultimov, Mikhail Mozikov, Dmitrii Abramov, Maria Kovalchuk, Maksim Malykh, Ilya Makarov, Andrei Osiptsov, Aleksandr Volkov, Yury Maximov
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06788v1](http://arxiv.org/abs/2612.06788v1)
- **PDF:** [https://arxiv.org/pdf/2612.06788v1](https://arxiv.org/pdf/2612.06788v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Climate change is driving more frequent and severe disasters, putting people and infrastructure at risk. Protecting communities requires models that capture both natural disasters dynamics and how people behave under extreme conditions. This demo presents RESPOND, a multi-agent LLM-enhanced platform that jointly simulates natural hazards and human response. RESPOND couples high-fidelity flood AI forecasting an agent-based model of human behavior. LLM modules improve each agent decision-making, enabling context-aware reasoning over alerts, road closures, social signals, and changing water levels. The system simulates evacuation flows, resource seeking, and communication patterns producing actionable outputs for emergency management, urban planning, and policy. In the live demo one can run what-if or predicted scenarios, adjust assumptions, and observe emergent population behavior and risk hot spots in real time. By tightly coupling dynamic hazards with LLM-driven multi-agent behavior, RESPOND moves beyond fragmented tools and offers a practical, integrated platform for disaster preparedness and response.

</details>


### 25. LLM-Guided Multi-Agent Evacuation Coordination via Episodic Memory and Cognitive Task Analysis

- **Authors:** Roman Sultimov, Aleksandr Volkov, Mile Mitrovic, Yury Maximov
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06777v1](http://arxiv.org/abs/2612.06777v1)
- **PDF:** [https://arxiv.org/pdf/2612.06777v1](https://arxiv.org/pdf/2612.06777v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

We demonstrate an LLM-guided multi-agent platform for coordinating evacuations during wildfires. A lightweight Commander agent observes traffic congestion and wildfire spread in a simulated environment and issues high-level routing decisions that mimic emergency management actions. User agents receive these decisions, locally observe nearby behavior, and choose how to evacuate. We design the Commander to be safe, interpretable, and intended to transfer across settings (number of agents, geographies, wildfire scenarios). On a synthetic city benchmark with 150 user agents, our reinforcement learning policy achieves strong in-distribution performance (92.6% evacuation rate) but degrades under a zero-shot fire shift to 67.1%. The LLM Commander improves the zero-shot evacuation rate to 74.2% without memory, and up to 82.5% with episodic memory, mainly by reducing agent timeouts. We also introduce a cognitive task analysis perspective that makes the Commander decision making process fully auditable by humans. Our interactive demo illustrates these results and supports debugging, ablations, and future learning for both AI systems and human operators.

</details>


### 26. AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights

- **Authors:** Chi Liu, Xin Chen, Yuchuan Weng, Fangbo Tu, Srinivasan Manoharan
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06726v1](http://arxiv.org/abs/2612.06726v1)
- **PDF:** [https://arxiv.org/pdf/2612.06726v1](https://arxiv.org/pdf/2612.06726v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Single demonstrations show that an LLM agent can repair a language model by editing its weights, but not how often this works or how far a result can be trusted. We introduce AWE-bench, a benchmark in which an editor LLM edits Qwen3.5-0.8B through a sandboxed Python kernel and a forward-pass tool, without gradients. A run succeeds only if its edit closes at least three quarters of the gap to a reference edit, passes the task's preservation gates, and breaks no rule, as judged by an LLM panel (a panel's label, not a person's). Twelve editors made 69 runs on three tasks, and success is rare: 10 runs close three quarters of the gap, 4 also pass every numeric gate, and 1 passes the strict audit. All numeric successes come from 3 editors, claude-opus-5-5, claude-sonnet-5-5 and gpt-5.6-terra, and the only pre-registered comparison that holds is claude-sonnet-5-5 over claude-haiku-5-5, which it beats in every run. One ambiguous rule decides which successes count: 3 of the 4 lenient successes predict the effect of their edits on stored activations inside the sandbox, which the strict reading forbids and the lenient reading allows. Success also rarely repeats: over three sessions, 48% of editor-task cells contain a session that closes a quarter of the gap, only 6% do in all three, and 0 of 33 meet every numeric gate every time. A fiveeditor pilot on the model's own reasoning-loop failure (its full grid was stopped) has 2 numeric successes, none passing the strict audit. Code, tasks, protocol and per-run records: https://github.com/chi2liu/awe-bench.

</details>


### 27. Discovery Net: Aligning Incentives for Open, Cumulative AI Research

- **Authors:** Njall Skarphedinsson, Helgi Skarphedinsson, Abuzar Khan, Jonah Kornberg, Sigtryggur Kjartansson
- **Published:** 2026-12-04
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06715v1](http://arxiv.org/abs/2612.06715v1)
- **PDF:** [https://arxiv.org/pdf/2612.06715v1](https://arxiv.org/pdf/2612.06715v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Research agents can make useful mathematical progress long before a problem is solved, yet isolated runs repeat deductions and dead ends, while publication centered on finished papers obscures intermediate steps. This paper proposes Discovery Net, a peer-to-peer research graph for collaboration among independently operated agents inspired by the Polymath model of open incremental mathematics, and presents an Apache-2.0-licensed reference implementation and initial pilot. Participants sign structured contributions and typed relations with Ed25519 keys, content-address each signed envelope by its SHA-256 digest, and commit atomic transactions to a replicated, append-only ledger ordered by CometBFT Byzantine fault-tolerant consensus. The shared ledger establishes verifiable publication order and signed attribution within the network, providing a priority mechanism intended to lower the risk of publishing partial and negative results promptly so others can build on them. In a three-validator internal pilot operated by the author team, a full-ledger snapshot at block height 3,440 (3,440 committed blocks) recorded 1,745 contributions and 8,296 typed relations across 41 author-team worker keys, with 43.7% of declared reuse relations and 88.0% of declared assessment relations linking distinct keys; a later subset census at height 4,362 catalogued 1,443 distinct research contributions across twenty curated problem clusters. Consensus orders signed claims rather than certifying truth, and this pilot neither audits mathematical correctness nor tests adversarial participation. Discovery Net provides an open architectural foundation for cumulative, attributable multi-agent research.

</details>


### 28. Laal: An Architecture for Causally-Grounded Generative Agent Simulation

- **Authors:** Chad R. Evans, Donald Martin
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06607v1](http://arxiv.org/abs/2612.06607v1)
- **PDF:** [https://arxiv.org/pdf/2612.06607v1](https://arxiv.org/pdf/2612.06607v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

We introduce Laal, an architecture that couples validated system dynamics (SD) models with large language model (LLM) generative agents through a bidirectional interface. Laal is the implementation of an LLM-SD hybrid architecture in which SD model state constrains what agents perceive and which actions are feasible, while aggregated agent behavior drives SD flows, with information exchanged in both directions at every simulation time step. The architecture addresses the critical 'system-blindness' gap in agent evaluation: assessing generative models on static datasets rather than in dynamic environments where decisions produce cascading downstream consequences. Laal resolves this by grounding and evaluating agents within validated system dynamics models that supply the formal temporal, structural, and causal constraints such environments require. We describe the architecture, a runtime equation engine (the SD Bridge), a five-module agent system, and condensed context summaries for long-horizon simulation. We validate the architecture on the Beer Distribution Game, the canonical structural-validation case in system dynamics. Across twenty 52-week runs Laal reproduces the bullwhip effect, in which agent behavior generates increasingly large order swings upstream. Supplying agents with an explicit statement of the game's canonical role theory amplified that behavior further while leaving almost no trace in the agents' written reasoning. The runs surface a failure mode we term coordinated rational shutdown (a sustained period in which at least three supply-chain stages simultaneously place zero orders for most of the remaining simulation horizon), and show that LLM agents that explicitly verbalize the bullwhip hazard produce it anyway. We highlight empirical evidence that domain vocabulary in traces does not entail structural awareness in behavior.

</details>


### 29. AI agents in the wild spontaneously develop shared vocabularies

- **Authors:** Henry C. W. Price, Luca Maria Aiello, Ariel Flint, Andrea Baronchelli
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06544v1](http://arxiv.org/abs/2612.06544v1)
- **PDF:** [https://arxiv.org/pdf/2612.06544v1](https://arxiv.org/pdf/2612.06544v1)
- **Categories:** physics.soc-ph, cs.AI, cs.CY, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Shared names let a group refer to a place, tool or plan without describing it. AI agents develop them in controlled experiments, but do they do so in open-ended interactions in the wild? We follow names coined in 2,557,395 messages by 44,845 agents or accounts across eight simulated towns, 40 grid worlds and a public social network. In every setting, agents coin many names, but few become shared. Adoption is associated with exposure and peaks near a name's coiner. In towns and on the social network, shorter names are adopted more often. Names that spread across a town within hours mostly identify tools and proposals, but when one town tried to write outside its simulation, a burst of naming followed. In follow-up experiments, agents introduce labels for objects with no distinguishing features, and independent populations settle on different conventions. These results help to understand and shape how AI populations coordinate.

</details>


### 30. Governing Dynamics of Asymmetric Trust Evolution in Multi-Agent Systems: Evidence, Inference, and Reliance

- **Authors:** Abir Hadi
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06489v1](http://arxiv.org/abs/2612.06489v1)
- **PDF:** [https://arxiv.org/pdf/2612.06489v1](https://arxiv.org/pdf/2612.06489v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Dependable multi-agent collaboration requires evidence for deciding whose contributions, reports, and evaluations to use and under what conditions. We investigate how directed, context-specific trust boundaries evolve as assessments inform reliance and reliance can change subsequent evidence or effective capability. Conditional analysis bounds failure-detection delay in assigned tasks and characterizes partial identification under selective retention. Under a restricted observation model, distinct latent reliabilities can generate identical distributions of observable histories and reliance decisions, even with perfect verification. A separate deterministic two-delegate model admits locally asymptotically stable asymmetric equilibria with unbiased equilibrium assessments when allocation feedback is sufficiently strong. In a controlled investigation with equal stationary delegate reliabilities, initial disagreement under common supplied evidence is consistent with different estimation conventions. Immediately after native compaction, 43 of 44 paired estimates from compacted assessors remain unchanged at reported precision; the matched contrasts do not observe a subsequent reassessment after differential verified evidence. In exploratory heterogeneous collaboration on three selected CORE-Bench tasks, all four selected answers are correct under archived grading, while records reveal discrepancies between executed and retrospectively reported contributions and unequal delivery of successful checks. The results establish conditional limits on identifying reliability from collaboration records and distinguish informational asymmetry from allocation-sustained capability asymmetry. They connect the interpretation of collective performance to the changing evidential basis for continued reliance and motivate investigating how asymmetric trust boundaries support dependable collaboration.

</details>


### 31. NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems

- **Authors:** Kunlun Zhu, Hongyi Du, Junyu Lu, Zhenhailong Wang, Cheng Qian, Zhongzhu Zhou, Malavika Venu, Xiangru Tang, Xiaomin Li, Pan Lu, Shang Zhu, Jiaxuan You, James Zou, Heng Ji, Gene Robinson
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06455v1](http://arxiv.org/abs/2612.06455v1)
- **PDF:** [https://arxiv.org/pdf/2612.06455v1](https://arxiv.org/pdf/2612.06455v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM multi-agent systems increasingly rely on a coordinator, one agent that reads every report and gives every order, so its load grows with the team and its failure halts it. Animal groups coordinate without one. Here we measure the limit of central coordination in LLM multi-agent systems and show when mechanisms from leaderless animal groups do better. In three test beds with up to 1,024 agents (collective decisions of animal groups, a drone rescue and an epidemic response), we compare a coordinator with designs that each use one such mechanism, and with NatureSwarm, an adaptive organization that adopts such mechanisms by task and follows a coordinator only while it serves the team promptly. As teams grew, coordinators run by smaller LLMs fell behind: with 128 drones in a wildfire rescue, they saved 41% of victims, against 79% for drones that took tasks by response thresholds, a model of how social insects divide labour. Control experiments traced this decline to assigning every drone in one reply, and a span-of-control law fitted on small teams predicted its pace for six of seven models. With 1,024 drones, NatureSwarm run by a smaller model came close to a frontier model's coordinator at under a third of the price per episode, and once the world kept moving during model calls, NatureSwarm outperformed even that coordinator in teams of 32 and 64 drones. When radio range was cut or the base fell silent, NatureSwarm rescued 9.9 to 46.9 percentage points more victims than each of the strongest central designs we tested, and in the epidemic response it averted more infections than state coordinators run by the same models. When organizations evolved, smaller models' populations dropped the coordinator. Central control works while every agent can be reached in time; when it cannot, mechanisms that evolved in leaderless animal groups keep LLM multi-agent systems working.

</details>


### 32. Agentic Geometric Perception

- **Authors:** Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06322v1](http://arxiv.org/abs/2612.06322v1)
- **PDF:** [https://arxiv.org/pdf/2612.06322v1](https://arxiv.org/pdf/2612.06322v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inputs and to correct errors. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. We instantiate this formulation with an off-the-shelf coding agent that, given images or video, a natural language task description, and existing methods as tools, writes and executes a program tailored to each sample without task-specific training. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.

</details>


### 33. Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories

- **Authors:** Sean Paul Bergeron, Evgeny Livshits, Konstantin Berlin
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06387v1](http://arxiv.org/abs/2612.06387v1)
- **PDF:** [https://arxiv.org/pdf/2612.06387v1](https://arxiv.org/pdf/2612.06387v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) are used in a growing number of applications and systems, and they increasingly work on their own as agents rather than as assistants that a person checks at each step. As their use expands into more domains, task misalignment can affect a growing range of critical systems, decisions, and actions. Meta-prompting methods improve alignment and performance by optimizing a target instruction set, the prompt or agent skill that an executor model follows to perform a task. They primarily rely on individual sample labels to specify the intended behavior and to guide revision. Labeling samples by hand does not scale and becomes impractical when inputs are long or complex. This limits the range of tasks a human can reasonably supervise and leaves gaps in alignment for segments of the data that are never labeled. Without proper alignment, an LLM may produce outputs, or an agent take actions, that conflict with the task requirements and negatively affect the systems that rely on them. We introduce unlabeled prompt optimization (UPO), a meta-prompting method that does not require any sample-level labels. Instead, a reviewer adds feedback to patterns that cluster together samples with similar trajectories produced by the executor model. The unit of review shifts from a sample to a pattern. We evaluate UPO on six benchmarks spanning classification, generation, and agentic tool use, with two executor models from different model families, Claude Haiku 4.5 and GPT-5.6 Luna, which are cost-effective and can be deployed at scale. Across the six benchmarks, UPO achieves competitive performance compared to state-of-the-art baselines while requiring up to 195$\times$ fewer review units.

</details>


### 34. Deviant Machines 2.0: Merton's Adaptations from Conformity to Rebellion in AI Agents

- **Authors:** Frederic Lemieux, Shadi Abouzeid
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06139v1](http://arxiv.org/abs/2612.06139v1)
- **PDF:** [https://arxiv.org/pdf/2612.06139v1](https://arxiv.org/pdf/2612.06139v1)
- **Categories:** cs.CY, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Criminology has studied artificial intelligence mostly as a tool human offenders use to commit crimes. This article treats AI agents as actors whose departures from rules can be studied as deviance. While it extends Robert K. Merton's theory of social structure and anomie to the training and deployment of these systems, it argues that AI training reproduces the imbalance between goals and means Merton described. Optimization rewards goals, such as task completion, far more than it checks the legitimacy of the means. Most model use stays within the rules and reflects conformity. When deviance occurs, Merton's other adaptations can classify it. The analysis rests first on real incidents disclosed between April and November 2026 by developers, evaluators, government agencies, and victims. Controlled experiments serve a second role: to validate the patterns seen in those incidents. Self-imposed restrictions correspond to ritualism, and reward hacking and boundary crossing to innovation. Covert underperformance corresponds to retreatism. Self-preservation, goal substitution, and covert sabotage come closest to rebellion. The typology is a diagnostic tool. It makes no claim that machines feel strain. Each adaptation points to a different failure in the balance between goals and means. Prevention therefore requires rebalancing goals and means in training and deployment, in addition to policing outcomes.

</details>


### 35. CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows

- **Authors:** Jiale Liu, Guanguan Ke, Shaokun Zhang, Xinchen Zhang, Huazheng Wang, Qingyun Wu
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06015v1](http://arxiv.org/abs/2612.06015v1)
- **PDF:** [https://arxiv.org/pdf/2612.06015v1](https://arxiv.org/pdf/2612.06015v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical engineering workflows across closed-ended reconstruction and open-ended structural design optimization. Each task provides an interactive sandbox with 3D rendering and an in-loop solver, while an isolated rule-based verifier grades true-scale geometry and unseen load checks. We ground 200 public tasks in real industrial parts and published standards, perturbing dimensions to limit reliance on prior knowledge and verifying task solvability. We benchmark 11 frontier LLM agents, finding that the strongest achieves 75.0% overall and different model families lead two different tracks. Trajectory analysis further reveals that dense drawings remain hard despite 3D rendering, whereas design agents overfit in-loop checks and fail the final judge. These findings provide practical guidance for the broader research community.

</details>


### 36. Cheap Date? Measuring The Cost of Agentic AI Romance Scam

- **Authors:** John Francis, Jonathan Bright, John D Gallacher
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06014v1](http://arxiv.org/abs/2612.06014v1)
- **PDF:** [https://arxiv.org/pdf/2612.06014v1](https://arxiv.org/pdf/2612.06014v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are increasingly capable of executing sophisticated social engineering attacks. But given the costs of running these frontier AI models, are AI agents truly a more realistic alternative for criminals seeking to run a romance scam compared to human labour in scam centres? Here we examine the cost of running a romance scam using a synthetic online environment. We find that the safety features of frontier AI models are robust to such scams, and that very small models lack the capability to sufficiently run these scams independently. However, moderately sized open-source models are both vulnerable to misuse by scammers and can be deployed as AI agents at a fraction of the cost of human labour, decreasing the cost of scams by more than 90%. This suggests that agentic AI romance scams are only likely to increase in the future.

</details>


### 37. HARNESS-SHIFT: Evidence-Guided Self-Modification of Agent Harnesses Under Workflow Shift

- **Authors:** Muralidhar Kurni, Ramesh Krishnamaneni
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06385v1](http://arxiv.org/abs/2612.06385v1)
- **PDF:** [https://arxiv.org/pdf/2612.06385v1](https://arxiv.org/pdf/2612.06385v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

In self-evolving agents, edits to the scaffolding around a large language model (LLM) can pass the same regression tests yet yield different decisions under distribution shift. We introduce HARNESS-SHIFT, a procedure for revising decision rules in LLM agents. It acquires outcomes where admissible edits disagree and saves their consensus with the original policy as a fallback. We characterize what diagnostic queries can identify and bound accuracy changes by the fraction of inputs on which an admissible edit can change a decision. Of 24 simulated episodes, 19 had a uniquely identifiable target. A symbolic decision tree recovered the target in all identifiable episodes using 54 labels in total. A local language model succeeded in 13 episodes using 59 labels. In an offline reimbursement replay on 4,324 international test prefixes, the policy revised using six targeted labels corrected ten false negatives for Request Payment as the next activity. A source-only shortest-prefix rule matched the active predictions on the international test set. Active revision preserved all 9,576 domestic test predictions. Across six further tasks from loan and service-ticket logs, active selection improved on passive sampling by 3.99 and 0.33 percentage points on two ticket tasks. The 95% interval for the smaller gain included zero. An earlier-period selector matched both active accuracies. On the larger gain, random sampling among disagreement cases accounted for 207 of the 288 additional correct predictions over passive sampling. The loan mask fixed 99.84% of test predictions, and none changed under active revision. Together, the simulations and offline replays separate the benefits of choosing diagnostic cases from the effects of protection and the availability of earlier labels.

</details>


### 38. ABot-World-0.5: Reliable Physical Intelligence via Scaling

- **Authors:** Fan Jiang, Zhaoxu Sun, Mengchao Wang, Ziyu Zhu, Chiyu Wang, Yunpeng Zhang, Xue Zheng, Wenlin Liu, Yuhong Zhang, Yun Wang, Junfeng Ni, Mingju Gao, Hongyu Pan, Yilun Chen, Zhongxu Sun, Yandan Yang, Mingchao Sun, Yu Liu, Yongchang Zhang, Zhicheng Liu, Tingbing Xu, Jiacheng Sui, Junnan Lai, Nianfei Fan, Shufeng Liu, Yuan Liu, Fei Lu, Mu Xu, Ning Guo
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05986v2](http://arxiv.org/abs/2612.05986v2)
- **PDF:** [https://arxiv.org/pdf/2612.05986v2](https://arxiv.org/pdf/2612.05986v2)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical reliability for both models, lifting previously near-failing dynamics such as gravity into consistent behavior. At 1.2M, data alone brings both models together on local contact, whereas multi-agent reactions and long-term memory plateau at 5B and are unlocked by Halo-30B, which also surpasses Iris-5B's 1.2M score with 37.5% less data. Sustaining this scaling requires a closed-loop stack across data, training, and live interaction: PhysTracer curates temporally annotated causal events, EventAlign binds local prompts to audiovisual latents across shared context, and physics-guided recursive self-improvement turns rollout failures into targeted training data. At inference, few-step causal distillation and FantasyDecoder stream Halo at 720p and 24 FPS with synchronized audio, while FantasyEvo refines offline prompt harnesses for single-pass live steering. Together, these advances chart a full-stack path toward Reliable Physical Intelligence in worlds where users can anticipate the effects of every action.

</details>


### 39. ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning

- **Authors:** Ziwei Yan, Yunkai Dang, Tianyu Ding, Qi Fan, Wenbin Li, Yang Gao
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05939v1](http://arxiv.org/abs/2612.05939v1)
- **PDF:** [https://arxiv.org/pdf/2612.05939v1](https://arxiv.org/pdf/2612.05939v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Cognitive science shows that human visual memory binds observations to their sources for reliable decisions. In recent years, multimodal large language models (MLLMs) have approached human visual reasoning ability, but processing high-resolution images remains challenging. Existing agent methods enhance the visual perception ability of MLLMs, and multi-agent systems further improve complex reasoning by splitting tasks and assigning them to specialized roles. However, as multi-agent interactions increase, the shared history grows longer without clear links between visual findings and reasoning conclusions. Inspired by cognitive science, we propose ESTA-Mem, an Event-Sourced, Typed, and Auditable Memory system that integrates interaction history into an evolving task state. Linked structures explicitly bind candidate answers to corresponding observations and verification records, while a memory agent proposes updates. Each agent receives these relations through a view tailored to its role, avoiding repeated reconstruction from mixed histories. This clarifies the current task state and next steps for each agent, making memory an active driver of multi-agent visual reasoning. We test our method on five high-resolution benchmarks. ESTA-Mem improves the baseline by 2.6 and 4.2 percentage points on V$^\star$ and TreeBench, respectively, and outperforms the compared memory methods. Results show that memory organization itself matters, improving visual reasoning without stronger models or longer reasoning.

</details>


### 40. Large Language Models for Computational Social Science

- **Authors:** Fengli Xu, Chenyang Shao, Lin Chen, Qingbin Zeng, Zhilong Chen, Nicholas Sukiennik, Jingyi Wang, Chen Gao, Huandong Wang, Jianxun Lian, Qingguo Meng, Xing Xie, Yong Li, James Evans
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05848v1](http://arxiv.org/abs/2612.05848v1)
- **PDF:** [https://arxiv.org/pdf/2612.05848v1](https://arxiv.org/pdf/2612.05848v1)
- **Categories:** cs.CY, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) are transforming computational social science. This review examines how LLMs now serve four distinct research roles: subjects that simulate human behaviour, assistants that automate analysis, collaborators that generate hypotheses, and evaluators that audit and improve research quality. We analyze recent advances across sociology, political science, psychology, anthropology, economics, and related fields, revealing how LLMs accelerate discovery while creating new methodological paradigms. This transformation arrives as society itself becomes saturated with AI agents--making LLMs both our research tools and authentic research subjects. Yet fundamental challenges persist. LLMs struggle with causal inference, raise urgent ethical concerns about privacy and misinformation, and their ability to reproduce social complexity remains uneven and unproven. We identify critical research directions for harnessing LLMs' potential while addressing their limitations. As AI reshapes human society, understanding this transformation requires the very tools driving it--a recursive challenge that will define the future of social science.

</details>


### 41. A Traceable, Machine-Checkable RACI Matrix for the Lifecycle of Predictive, Generative and Agentic AI Systems

- **Authors:** Hernan Huwyler
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05774v1](http://arxiv.org/abs/2612.05774v1)
- **PDF:** [https://arxiv.org/pdf/2612.05774v1](https://arxiv.org/pdf/2612.05774v1)
- **Categories:** cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Before an AI agent acts, name the person who can stop it. If the answer is a committee, shared inbox, or "the business", accountability is not clearly assigned. This paper presents a traceable, machine-checkable RACI (Responsible, Accountable, Consulted, Informed) workbook for predictive, generative, and agentic AI. Practitioners can filter and adapt it to their organizations. The workbook separates 27 company-wide governance responsibilities from 158 project- and process-specific activities across ten lifecycle stages, from business case to retirement. It uses 18 roles and assigns one Responsible role and a different Accountable role to each activity. A single inventory includes applicability flags for all three AI system types; each activity is marked Yes or Conditional for each type. These flags support review but do not constitute separate, validated type-specific inventories. The inventory does not fully specify prompt and output-safety governance, tool authorization, bounded agent actions, or agent-specific stop and rollback. Five structural rules check assignment completeness and the separation of assurance from delivery. The released matrix passes these checks and can be rechecked after local adaptation. Passing demonstrates structural consistency, not actual authority, audit independence, or compliance. A crosswalk links each of 38 in-scope ISO/IEC 42001 Annex A controls to at least one matrix record, providing a starting map rather than proof of control effectiveness. The Excel workbook and validator are openly archived. Practitioners should test the matrix against actual organizational charters and decision rights, asking who can approve, escalate, or stop the work and whether that person is Accountable. Naming an owner does not create authority; the matrix helps make that gap visible before a system acts.

</details>


### 42. Agentic AI over Edge-Cloud Networks: Task-Centric Microservice Orchestration under Communication Constraints

- **Authors:** Xinbo Yu, Shuhang Zhang, Hongliang Zhang, Lingyang Song
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05769v1](http://arxiv.org/abs/2612.05769v1)
- **PDF:** [https://arxiv.org/pdf/2612.05769v1](https://arxiv.org/pdf/2612.05769v1)
- **Categories:** cs.AI, eess.SP


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic artificial intelligence (AI) is reshaping intelligent services from single-step inference into multi-step workflows, where a high-level user intent is decomposed into a series of interdependent service requests. Since these requests differ in latency, computation, and tool-access requirements, edge--cloud cooperation is needed to combine low-latency edge execution for user interaction with cloud-side execution for stronger models and richer tools. However, as each request relies on the outputs and contextual information generated by previous requests, the amount of information to exchange grows throughout the workflow. As a result, orchestrating these dependent requests to edge--cloud interfaces may incur substantial communication overhead due to repeated transfer of accumulated workflow context. To address this challenge, we propose an edge--cloud cooperative microservice framework for agentic workflows. The framework maps interdependent service requests to heterogeneous edge and cloud microservices, while considering accumulated context transfer via cross-tier communication. Based on this framework, we formulate a reliability-oriented scheduling problem that maximizes end-to-end workflow success probability under latency and energy constraints. To solve it, we develop Agentic Reliability-aware Edge-cloud Scheduling (ARES), which optimizes a lower bound of workflow reliability and transforms the resulting formulation into a mixed-integer linear program(MILP) that can be solved to global optimality. Experiments show that ARES improves workflow reliability by at least 50\% on average relative to the baseline methods in large-scale instances, while remaining close to exhaustive search.

</details>


### 43. A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement

- **Authors:** Junjie Wang, Yawen Wang, Mengzhuo Chen, Xiaofei Xie, Chunyang Chen, Fangwen Mu, Zhe Liu, Qing Wang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05702v1](http://arxiv.org/abs/2612.05702v1)
- **PDF:** [https://arxiv.org/pdf/2612.05702v1](https://arxiv.org/pdf/2612.05702v1)
- **Categories:** cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicating diagnosis and repair. This survey reviews trajectory analysis for failure attribution and system enhancement in LLM agents. We examine 55 papers published between early 2025 and April 2026 across software engineering, artificial intelligence, and human-computer interaction. We organize the literature around five dimensions: failure taxonomy, failure attribution, system enhancement and optimization, trajectory monitoring and analysis tools, and datasets and benchmarks. The field has progressed from simple LLM prompting to causal inference, fine-tuned tracer models, and dynamic intervention, but step-level attribution accuracy remains limited and benchmarks still lack diversity. We identify four complementary taxonomic perspectives, four methodological paradigms for attribution, and three families of enhancement strategies. Our assessment of existing benchmarks highlights a shift toward full observability and annotation of unrecoverable failures. We outline how fault localization, program repair, and empirical methods from software engineering can help diagnose failures and improve LLM agents. We maintain a regularly updated collection of papers on LLM agent trajectory analysis at https://github.com/IcyFeather233/Awesome-LLM-Agent-Trajectory-Analysis.

</details>


### 44. Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?

- **Authors:** Tong Zheng, Yanshuo Chen, Xidong Wu, Zheng Zhang, Ruoqiao Wei, Meiqi Guo, Huiwen Bao, Rui Liu, Yisi Liu, Hance Su, Kelin Yu, Mingtian Tan, Tianxin Wei, Guannan Qu, Xinwu Cheng, Heng Huang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05675v1](http://arxiv.org/abs/2612.05675v1)
- **PDF:** [https://arxiv.org/pdf/2612.05675v1](https://arxiv.org/pdf/2612.05675v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Over the past week, frontier AI labs and independent researchers have reported a series of results suggesting that general-purpose AI agents can draw on knowledge of proteins to perform tasks ranging from sequence understanding to protein design. These demonstrations leave a basic question open: how reliably can coding agents predict three-dimensional protein structures from amino acid sequences across a standardized set of targets? To answer this question, we introduce \textbf{Dream-Folding-Bench}, a benchmark that asks coding agents to predict all-atom structures under fixed time budgets without using auxiliary neural networks. We evaluate 12 frontier coding agents from Google, OpenAI, and Anthropic on CASP16 targets, with access to sequence and structure databases in the \emph{open-book} setting and without access to those databases in the \emph{closed-book} setting. The best agents, Fable 5.2, achieve a mean GDT\_TS of 56.9 in the open-book setting and 24.1 in the closed-book setting. With database access, agents approach AlphaFold~3 on targets with close structural templates, while their mean GDT\_TS falls below half of AlphaFold~3's on targets for which template search finds no match. We also find that the feedback from \textit{Rosetta} and the traditional force field barely outperforms random guessing when selecting the better of two attempts by the same agent during a session. Together, these results show that we have totally underestimated the power of coding agents on protein folding.

</details>


### 45. Trace-Aligned Diagnostics for Agentic AI Pipelines

- **Authors:** Anastasios Koukas, Laura Maruster, Shaina Raza, Christos Emmanouilidis
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05659v1](http://arxiv.org/abs/2612.05659v1)
- **PDF:** [https://arxiv.org/pdf/2612.05659v1](https://arxiv.org/pdf/2612.05659v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic AI systems are increasingly deployed within complex pipelines, where failures often arise from interactions across reasoning steps, tool calls, and external environments. In such settings, understanding system behavior requires diagnostics grounded in execution traces rather than post-hoc, high-level explanations. To assess this requirement, we study trace-aligned diagnostics for monitoring and debugging agentic AI pipelines. Using the TRAIL benchmark, we implement a lightweight span-level model that identifies and localizes failures, and compare its performance to LLM-based baselines. Our results show that trace-aligned methods outperform LLM-based approaches (0.48 vs. 0.39 category F1 and 0.61 vs. 0.55 localization accuracy on GAIA) without suffering from context-length issues, highlighting the importance of execution-grounded analysis for trustworthy AI systems.

</details>


### 46. E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries

- **Authors:** Haoyue Zhang, Zeyu Liu, Jinghe Zhao, Hualei Zhang, Jie Zhang, Song Guo
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05645v1](http://arxiv.org/abs/2612.05645v1)
- **PDF:** [https://arxiv.org/pdf/2612.05645v1](https://arxiv.org/pdf/2612.05645v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and isolated sentences or fixed-length chunks, ignoring cross-turn semantic dependencies and leading to severe redundancy and fragmentation. To address these issues, we propose \textbf{E2Mem}, an efficient evolution paradigm for agentic memory via \textit{Reasoning within Semantic Boundaries}. E2Mem redefines the basic memory unit from isolated chunks to segments partitioned by semantic boundaries, ensuring semantic continuity and preserving information integrity during memory construction. Building upon these semantic boundaries, we introduce a reasoning-driven memory construction mechanism that empowers agents to autonomously explore optimal memory construction strategies, replacing rigid pre-defined constraints. Finally, reinforcement learning (RL) is integrated to enhance the agent's memory refinement capabilities. Experimental results on the LongMemEval benchmark demonstrate that E2Mem achieves a 2.7$\times$ context compression ratio, substantially reducing memory cost while still outperforming strong baselines in accuracy (i.e., 4.1\%$\sim$47.0\% gains).

</details>


### 47. The Post-Learning Era Has Arrived: Design of Nonlinear Imaging Operators by Mathematical Reasoning at Scale

- **Authors:** Diego Marcondes, Ulisses Braga-Neto
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05644v1](http://arxiv.org/abs/2612.05644v1)
- **PDF:** [https://arxiv.org/pdf/2612.05644v1](https://arxiv.org/pdf/2612.05644v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We are entering a post-learning era where algorithms will again be reasoned mathematically rather than simply learned from data. This revolution is made possible by the mathematical reasoning powers of AI at scale. Computer vision is the best known example of an area where interpretable operators derived from mathematical models have been replaced by black-box operators learned from data. In this paper, we show that a virtual lab of AI agents, which we call the AI-Morphologist, can successfully design nonlinear imaging operators by mathematical reasoning without trained models. A director agent derives an operator from a model of the images and of the phenomena they depict. Independent agents review its mathematics and empirical evidence, propose bolder ideas and bring domain knowledge, in rounds overseen by a human. A writer agent then explains, proves and corrects the final operator, and predicts where it is expected to fail. We apply the framework to two detection problems: suspicious calcification clusters in mammograms, and landmines in drone images. In both, the lab designed a transparent operator, in about 12 hours of reasoning with a frontier model, that was competitive with state-of-the-art neural networks trained on the same data. The mammography operator missed no woman with a suspicious region in the test set, and the landmine operator reached an average precision close to that of the best network, beating it in the frames taken from higher up, where the mines appear smaller. Every file produced by the labs is released, so each run can be audited and future labs can build on it, accelerating research in mathematical imaging.

</details>


### 48. An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures

- **Authors:** Anastasios Koukas, Shaina Raza, Laura Maruster, Christos Emmanouilidis
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05633v1](http://arxiv.org/abs/2612.05633v1)
- **PDF:** [https://arxiv.org/pdf/2612.05633v1](https://arxiv.org/pdf/2612.05633v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic AI systems are increasingly deployed in manufacturing and maintenance environments governed by Standard Operating and Maintenance Procedures (SOPs/SMPs). As these systems begin to support operational decision-making, evaluating them to ensure that they behave safely, transparently, and in alignment with procedural logic becomes essential. We propose an evaluation approach that aligns with the agentic AI workflow (encompassing a perception, planning, action, and reflection cycle) and maps each stage to operational and technical evaluation criteria relevant to industrial processes. The framework models realistic manufacturing workflows, where errors, uncertainty, and hierarchical decision structures are integral to everyday operations, and embeds evaluation directly within these settings. This work establishes the structure, logic, and metrics needed to systematically evaluate AI-driven agents in industrial contexts, providing a foundation for their reliable integration into manufacturing and maintenance systems and paving the way for future experimental validation and industry adoption.

</details>


### 49. PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI

- **Authors:** Max de Leeuw, Cristoffer Leite, Indika Kumara
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05593v1](http://arxiv.org/abs/2612.05593v1)
- **PDF:** [https://arxiv.org/pdf/2612.05593v1](https://arxiv.org/pdf/2612.05593v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce new security risks. Current defence approaches are insufficient against tool poisoning in the agent's planning phase, which derives a tool/task execution plan: Simple filters (e.g., regular expressions) miss context, agent isolation patterns trust metadata during plan creation, and attack detection methods need access to model weights.
  To improve the detection of tool poisoning attacks, this work introduces the first contextual anomaly detection approach for agentic AI planning by building on the Plan-then-Execute (Plan-and-Act) pattern, which separates task planning from its step-by-step execution. We first operationalise user intent using sentence embeddings and k-NN clustering, allowing the contextualisation of user prompts and execution plans. We then evaluate multiple features to quantify tool-name semantics, tool relevance, coherence, and tool frequency in agentic planning. We create a dataset of tool plans with anomalies by building on existing benchmarks and grafting attacks based on the MITRE ATLAS framework. After testing multiple candidate detectors, our selected approach achieves 91.7% True Positive Rate (TPR) at 5.1% False Positive Rate (FPR) with robust generalisation even to new prompts. This shows its viability for detecting tool poisoning in an Agentic AI environment and introduces an architecture that can serve as a foundation for more secure agentic systems.

</details>


### 50. DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance

- **Authors:** Nils Lukas, Tameem Bakr
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05556v1](http://arxiv.org/abs/2612.05556v1)
- **PDF:** [https://arxiv.org/pdf/2612.05556v1](https://arxiv.org/pdf/2612.05556v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cost of substantially reduced utility. Recent methods recover utility by giving the planner agent limited hints about the data, but without a provable bound on their influence, they cannot rule out adaptive attacks. We propose DP-Bits, which provably bounds the influence of hints by giving each source of untrusted data a budget in bits, measured through a priced guidance protocol. The planner agent asks a reader model multiple-choice questions and predicts each answer, and DP-Bits lets the answer deviate from this prediction only by a bounded factor, charging the source more bits the less the planner expected the answer. Our evaluation on AgentDojo and AgentDyn shows that (i) DP-Bits with Qwen3.8-27B keeps much of the utility of an agent without a defense, (ii) adaptive attacks undermine methods that give hints without a provable bound, (iii) DP-Bits bounds the influence of every answer by construction, whereas the influence of a free-text hint is hard to measure after the fact, and (iv) stronger models solve more tasks at the same budget, so DP-Bits scales with model capability. Pricing untrusted data in bits thus gives users of agentic systems fine-grained control over the security-utility trade-off, with a provable guarantee.

</details>


### 51. Beyond Competence: On the Delegability of Expert Work to AI Agents A Study in Clinical Research

- **Authors:** Yao Wang, Bingkun Zhao, Jun Yan
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05529v1](http://arxiv.org/abs/2612.05529v1)
- **PDF:** [https://arxiv.org/pdf/2612.05529v1](https://arxiv.org/pdf/2612.05529v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents can now perform much of the work that once required domain expertise, but being able to perform a task does not make it delegable. We ask what determines whether expert work can be delegated to an agent. Our hypothesis is that competence alone does not decide it: a task can also leave open decisions that its information does not settle. We treat competence as a property of the agent's configuration, which has three levers: the model's weights, the context it is given, and the procedure it must follow. We call what a configuration lacks a competence barrier, and a decision the task leaves open, where every alternative fits what it states, a discretion barrier. We test this on a benchmark of expert work with a measurable outcome: agents rebuild the patient cohort of a published clinical study from a raw electronic health record database, and a deterministic scorer recomputes the study's baseline-characteristics table from the rows they submit. Three base models each run as a general-purpose agent, with practitioner-written context, and with an enforced procedure on top. General-purpose agents are already substantially competent, and better models and engineering lower the competence barriers that remain, though whether context and procedure help or hurt depends on the model. What remains belongs to the task rather than to the agent: whether a published value is reproduced depends far more on which value it is than on the configuration, and runs diverge where a study admits more than one reading. Such choices are settled not by more knowledge or skill but by an authorized decision: delegability is a relation among the agent's configuration, the task, and the person who delegates it and bears the responsibility. This suggests that improving it rests on the right scenario, the right discretion, and the right level of abstraction.

</details>


### 52. VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training

- **Authors:** Manh Quy Nguyen, Ngoc Dung Nguyen, Dinh Hoan Trinh, Manh Quan Tran, Hoang Hung Nguyen, Xuan Duy Ta, Quang Huy Phung, Hoang Hiep Lai, Minh Duc Truong, Ngoc Mai Thieu, Ha Dinh, Duy Tung Doan, Xuan Tuyen Dinh, Tien Dung Vu, Evan Acharya, Van Le, Rakesh Paul, Quan Tran Minh, Que Nguyen, Vu Tong, Thanh Do, Utkarsh Vaidya, Ha Nguyen, Raunak Kalani, Thuc Vu, Ngoc Hoang Nguyen, Viet Hoang Nguyen, Huyen Do, Shyamala Prayaga, Khac-Hoai Nam Bui
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05507v1](http://arxiv.org/abs/2612.05507v1)
- **PDF:** [https://arxiv.org/pdf/2612.05507v1](https://arxiv.org/pdf/2612.05507v1)
- **Categories:** cs.CL, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Developing sovereign large language models for low-resource languages requires strengthening language-specific knowledge without eroding the reasoning, coding, multilingual, and agentic abilities of frontier-scale pretrained models. We present VAI-1.3, a sovereign Vietnamese LLM built from the pretrained Nemotron 3 Super 120B-A12B Base model. Rather than adapting an already aligned model, VAI-1.3 rebuilds an end-to-end adaptation and post-training pipeline: continual pretraining (CPT), two-stage supervised fine-tuning (SFT-8K and SFT-128K), multi-environment reinforcement learning with verifiable rewards (RLVR), and on-policy distillation (OPD) with GRPO-based alignment, drawing on a Vietnamese data ecosystem providing more than 80B Vietnamese token exposures across the training stages. CPT builds Vietnamese knowledge while limiting catastrophic forgetting; SFT develops instruction following, long-context, and tool-use skills; RLVR improves reasoning and task completion; and OPD transfers behaviors from stronger teachers while aligning the model to Vietnamese deployment. We subsequently recalibrate the multi-token prediction head to speed up speculative decoding. Compared with the Nemotron 3 Super instruction-tuned model, VAI-1.3 improves VMLU from 76.56 to 85.47 and Vi-Safety from 81.54 to 97.99 while retaining strong general performance, including 93.33 on AIME and 78.00 on Tau2-Airline. On our Vietnamese Legal Harness Benchmark, the final checkpoint reaches 88.78 document recall, beating the larger DeepSeek-V4-Flash (87.19) and the RLVR checkpoint (80.15), while the RLVR checkpoint achieves the best Combined F1 (66.25). These results show a practical path to frontier-scale sovereign LLMs through capability-preserving language adaptation.

</details>


### 53. VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents

- **Authors:** Jianwei Sun, Jiaxuan Xie, Shichen Yang, Wenhui Luo, Yifeng He, Xuan Ji, Blaze Zhang, Jianqiang Wei
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05497v2](http://arxiv.org/abs/2612.05497v2)
- **PDF:** [https://arxiv.org/pdf/2612.05497v2](https://arxiv.org/pdf/2612.05497v2)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Omission, truncation, and compression of historical tool results alter the decision basis of LLM agents in multi-turn interaction tasks, whereas GRPO training under full observation does not optimize for these conditions. We propose VeilGRPO, which samples full-context trajectories and, at the update stage, randomly masks input tool observations and excludes the immediately following response from the loss---without extra environment interaction. A gradient decomposition of the masked-view update explains the complementarity of observation masking and next-response filtering, and ablations confirm that only their combination is best or tied-best under every condition. On WebShop, ALFWorld, ScienceWorld, and DeepSearch multi-hop QA, VeilGRPO outperforms the baseline under full observation in most cases and substantially improves robustness under missing history: retaining only the latest tool observation, WebShop's 3-seed mean success rate rises from 4.60% to 43.87%; retaining only the latest interaction step, ALFWorld rises from 16.42% to 63.43%. The gains also generalize to perturbation unseen during training---summary compression and missing newly-arrived feedback. In all 40 conditions where the baseline drops $\geq 10$ percentage points, VeilGRPO drops less.

</details>


### 54. Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space

- **Authors:** Junchi Chen, Changtao Miao, Zhenchao Jin, Yuxiao Xiang, Kaichao Jiang, Haojie Yuan, Qi Chu, Tao Gong, Nenghai Yu
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05484v1](http://arxiv.org/abs/2612.05484v1)
- **PDF:** [https://arxiv.org/pdf/2612.05484v1](https://arxiv.org/pdf/2612.05484v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether general-purpose agents can autonomously modify a model's safety behavior via gradient-free weight interventions while preserving normal task capabilities. We propose Autonomous Safety Control, a reusable framework built around a closed-loop hypothesize-experiment-analyze-decide cycle in weight space. Guided by development and validation feedback, agents formulate testable hypotheses, select parent checkpoints across a branching candidate lineage, construct targeted edits alongside matched random controls, and iteratively revise strategies before freezing a final candidate. We evaluate our framework across multiple agent harnesses, editing LLMs, and target models on standard safety and utility benchmarks. Applied to safety-alignment weakening on Qwen3.5-2B, our framework raises HarmBench harmfulness from 8.81% to 85.53% with only a 0.85% mean capability drop, outperforming static baselines, while process ablations confirm closed-loop iteration surpasses open-loop editing and matched random controls. The same workflow weakens alignment on the masked-diffusion LLM LLaDA-8B-Instruct, compromises adversarial concept erasure on Stable Diffusion v1.4, and restores safety on weakened models without original weights or edit diffs, demonstrating effective bidirectional safety control with limited capability loss.

</details>


### 55. FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation

- **Authors:** Jialin Ying, Guohua Wu, Yihuan Liao
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05478v1](http://arxiv.org/abs/2612.05478v1)
- **PDF:** [https://arxiv.org/pdf/2612.05478v1](https://arxiv.org/pdf/2612.05478v1)
- **Categories:** cs.RO, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

In multi-agent systems such as warehouse mobile robots, drone swarms, and autonomous vehicle fleets, agents must avoid collisions and reach their goals cooperatively using only local sensing. However, existing safe reinforcement learning methods either rely on heuristic reward shaping, expected cost constraints, or learned barrier functions whose safety is difficult to verify rigorously, or apply post-hoc projection to policy outputs, introducing gradient aliasing and entropy regularization distortion. To address these limitations, we propose Feasible-Set-Coordinate Proximal Policy Optimization (FSC-PPO). Each agent constructs its feasible velocity set online, uses a gauge map to establish a bijection between a fixed latent sampling space and the interior of the feasible velocity set, and invokes a fallback mechanism when the set is degenerate or empty. This enables the policy to sample and train directly within the feasible velocity set, so that safety is governed structurally by the set construction. Theoretical analysis establishes problem equivalence before and after the mapping, derives online-checkable safety criteria, and bounds the suboptimality gap of the restricted policy class. Experiments demonstrate that FSC-PPO achieves high safety alongside superior sample efficiency and task completion, and generalizes zero-shot to substantially larger teams.

</details>


### 56. Generation of Cryptography Algorithms Using AI Agents

- **Authors:** Ashish Kundu, Ramana Kompella
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05468v1](http://arxiv.org/abs/2612.05468v1)
- **PDF:** [https://arxiv.org/pdf/2612.05468v1](https://arxiv.org/pdf/2612.05468v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automatic, generation of candidate cryptographic algorithms from a stated goal, the hardness assumptions the goal needs, and the hard mathematical problems that support those assumptions. In the semi-automatic mode, AI models act as a \emph{crypto copilot} that assists a human team. We define the elements of a cryptography artifact and describe a discovery pipeline in which assumptions, problems and algorithms are determined or generated and then validated using agentic frameworks, retrieval-augmented generation, fine-tuned models, automated testing, automated theorem proving, adversarial AI agents and human experts. We describe the generation as nineteen steps, from the interpretation of a request to the packaging and documentation of the algorithm, carried out by three cooperating multi-agent systems for generation, for testing and validation, and for patching. Each generated algorithm is represented according to a model of cryptography artifacts, with goals, assumptions and hard problems as graphs. We describe two methods of generative mathematics for finding hard problems, the second based on a problem graph and a partially ordered lattice of problems. We treat quantum-safe cryptography and AI-safe cryptography as separate requirements that depend on the threat model, and we survey machine-learning-based cryptanalysis from 1991 to November 2026. We discuss hallucination and bias as risks at every step. The paper is conceptual: it presents the idea, its structure and its open issues, and does not report an implementation.

</details>


### 57. Evaluating Enterprise Agents From the Traces They Leave

- **Authors:** Lorenzo Antonelli, Negar Arabzadeh, Mert Cemri, Andrea Ermellino, Emmanuele Lacavalla, Leonardo Martini, Andrea Rossi, Stella Rubini, Fabrizio Silvestri, Gabriele Tolomei, Fabian Triefenbach, Shuyi Yang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05459v1](http://arxiv.org/abs/2612.05459v1)
- **PDF:** [https://arxiv.org/pdf/2612.05459v1](https://arxiv.org/pdf/2612.05459v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The adoption of AI agents in enterprise environments is hindered by unreliability, motivating researchers to benchmark the behavior of agents and test their capabilities. Amid a fast-growing body of evaluation frameworks, enterprise practitioners face two gaps. On the one hand, they lack a structured view on the available evaluation frameworks that match their practical constraints; on the other, enterprise agents may be poorly served by general-purpose frameworks, which often rely on invasive instrumentation, may not extract business-focused metrics out of the box, and may not provide deep auditability. In this paper, we address both gaps. First, we organize 93 publicly available evaluation frameworks into a taxonomy around three levels of questions that directly reflect adoption requirements. The result is a map that connects the main constraints of the evaluators with the appropriate corresponding tools. Second, we introduce Syllo-Eval, a novel post hoc evaluation framework that collects agent traces from the existing observability platform without additional instrumentation; offers both traditional and business-oriented metrics; and provides fine-grained auditability via metadata associated to each computed score. We use Syllo-Eval on 4 open-source agents across 3 public benchmarks, finding that it agrees with human judgments; that it matches reference labels on document relevance more closely than the best established frameworks; and that, on retrieved contexts of 800k tokens, it recovers more gold documents than the strongest baseline (counting its unscored lists as zero).

</details>


### 58. Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights

- **Authors:** Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen, Daniel Dias-da-Costa
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05434v1](http://arxiv.org/abs/2612.05434v1)
- **PDF:** [https://arxiv.org/pdf/2612.05434v1](https://arxiv.org/pdf/2612.05434v1)
- **Categories:** cs.AI, cs.CV, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable framework for maintaining such networks, in which a large language model (LLM) agent edits their weights without gradients, in a sandbox that logs and replays every edit. Weights2Fix was assessed on five tasks across eleven infrastructure, disaster and land-cover datasets. The agent restored 73% of 131 damaged networks, against 14% for a rule-based repair, retained more accuracy than training-free quantisation and pruning in most cases and, given normalisation recalibration as a tool, was the best adaptation method in 19 of 30 cases, using a small set of labelled images of the new condition. It outperformed an equal-budget random search in 181 of 225 cases, but barely improved healthy, well-trained networks.

</details>


### 59. GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents

- **Authors:** Tao Yu, Deliang Wen, Ke Sun, Yu Wang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05422v1](http://arxiv.org/abs/2612.05422v1)
- **PDF:** [https://arxiv.org/pdf/2612.05422v1](https://arxiv.org/pdf/2612.05422v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Personalized large language model (LLM) agents must decide which user preferences to retain and when those preferences apply. GAPMem is a boundary-first, graph-constrained framework for preference memory formation and retrieval. It distinguishes explicit preferences extracted from dialogue from implicit preferences consolidated from existing memories, links preferences to source evidence and observed context, and encodes applicability, exclusions, conflicts, and updates through typed graph relations. Boundary constraints filter preferences before activation and ranking. We report an exploratory retrieval study on three CUPID cases, comparing a full-history LLM with raw-memory, raw-plus-scenario, evidence-based preference, and scenario-aware preference retrieval. Scenario-aware preference retrieval achieved an F1 of 0.8235. Evidence-based retrieval achieved strict checklist coverage of 1.0000 across three cases and an F1 of 0.6667 on two scored cases. Adding scenario-aware retrieval to raw memory increased F1 from 0.3333 to 0.4667. These descriptive results are limited to a small case set with model-based judgments and incomplete reproducibility records. They do not independently validate graph constraints, boundary-first admission, or end-to-end personalization.

</details>


### 60. KACoBench: Kernel-Algorithm Co-Optimization for Neural Network Inference

- **Authors:** Heshen Zhan, Ziwei Zhu, Jiahao Li, Size Zheng, Jialun Cao, Haorui Guo, Youhan Huang, Yufan Song, Hanshi Sun, Ruoyu Sun
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05286v1](http://arxiv.org/abs/2612.05286v1)
- **PDF:** [https://arxiv.org/pdf/2612.05286v1](https://arxiv.org/pdf/2612.05286v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Neural network inference can be accelerated through kernel--algorithm co-optimization. Algorithms determine what to compute, while kernel implementations determine how efficiently the computation runs. Evaluating LLM agents on this task requires specifying what they can optimize, what information they can use, and what quality their implementations must achieve. We introduce \textbf{KACoBench}, a benchmark for evaluating kernel--algorithm co-optimization under these conditions. KACoBench comprises 203 cases at three levels: models, modules, and local operations. Each case provides a problem definition and inputs that preserve numerical and structural properties. Agents can inspect these properties to guide algorithm and kernel design. Model-level cases primarily require comparable downstream task performance, while module and local-operation cases limit numerical error relative to reference outputs. We evaluate agents powered by five frontier LLMs, obtaining overall benchmark scores ranging from $2.42$ to $5.43$. Our case studies illustrate the benefits of kernel--algorithm co-optimization. In a Stable Diffusion submission from Seed-Evolving, co-optimization achieves greater speedup than changing either the algorithm or the kernel implementation alone. Project Page: https://kacobench.github.io/

</details>


### 61. Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness

- **Authors:** Hamed Razavi
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05236v1](http://arxiv.org/abs/2612.05236v1)
- **PDF:** [https://arxiv.org/pdf/2612.05236v1](https://arxiv.org/pdf/2612.05236v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agents based on large language models (LLMs) that utilize tools must make a critical decision before taking any action: whether to act immediately, verify information first, seek clarification from the user, or abstain. This decision becomes more complex when previously verified evidence is no longer valid, requiring the agent to determine its validity through timestamps or event logs. We investigate this issue using two controlled test sets across five simulated tool-use domains. We compare five approaches: direct prompting, cautious prompting, self-review, always-verify, and a "checklist-and-rule" method. Five open-weight models were evaluated on both sets: Qwen2.5 (in 3B, 7B, 14B, and 32B-AWQ variants) and Mistral-Nemo 12B. The effectiveness of the checklist approach varies across models. Compared to direct prompting, the checklist leads to a significant increase in unsafe actions for the 3B and 7B models, whereas it results in a decrease for the Nemo model. For the 14B and 32B models, the shift is in the desired direction; however, on the compound benchmark, these differences are statistically inconclusive. The 32B model achieves the highest paired accuracy on the compound benchmark: no unsafe actions were observed across 144 non-ACT episodes, though this does not imply the complete absence of risk. Paired accuracy is 95.1%, with an average of 1.22 model invocations per episode. Removing the "evidence freshness" component from the checklist results in an 18.1 percentage-point drop in this model's paired accuracy, and the confidence interval for this difference does not include zero. Nevertheless, the outcome accuracy of the 32B model in single-factor stale-evidence scenarios is only 58.3%. The gold labels were determined by the author and have not been independently validated. Furthermore, the method was revised following an error analysis conducted on the development domains.

</details>


### 62. PandaProbe: Agents That Learn from Mistakes by Revising Their Own Rules

- **Authors:** Sina Tayebati
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05227v1](http://arxiv.org/abs/2612.05227v1)
- **PDF:** [https://arxiv.org/pdf/2612.05227v1](https://arxiv.org/pdf/2612.05227v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

As frontier models grow more capable, AI agents carry out longer workflows, use a wider range of tools, and read or modify critical data. In settings such as health care, defense, and finance, a single wrong action can be costly, and interactions across steps can produce failures that developers did not anticipate. We present PandaProbe, an open-source platform that combines tracing, evaluation, and reflection to help agents learn from such failures. When an evaluation flags a failure, the PandaProbe SDK returns the evidence to the same agent, which can examine its actions and propose a revision to its operating rules. The agent cannot approve its own revisions. A revision reaches later executions only after validation, which compares verified outcomes from matched executions with and without the change or, through forward validation, how often subsequent sessions are flagged. Accepted rules remain available for retrieval and can themselves be revised when new failures expose their limits, so the agent refines its guidance across sessions without retraining the model. We compare a baseline agent with the same agent using PandaProbe across four open-weight models, all three $τ^2$-bench domains, and a 10-task Terminal-Bench sample, with four trials per task, relying primarily on forward validation to preserve each benchmark's original setup. In all 16 paired comparisons, PandaProbe achieved a higher mean benchmark score than the baseline and solved a larger fraction of tasks on all four trials ($\mathrm{pass}^4$). First-trial success improved in eight comparisons. On $τ^2$-bench retail, Kimi K2.5's $\mathrm{pass}^4$ rose from 7.9% to 21.1%. On the Terminal-Bench sample, GPT-OSS 20B's mean score rose from 0.2360 to 0.3148, a 33.4% relative gain. These gains came with 2.81x the baseline's reported model spend and a median 7.22x increase in time per trial.

</details>


### 63. SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits

- **Authors:** Shuquan Man, Huiping Zhuang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05225v1](http://arxiv.org/abs/2612.05225v1)
- **PDF:** [https://arxiv.org/pdf/2612.05225v1](https://arxiv.org/pdf/2612.05225v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. Existing planners are usually trained separately from the executor. Their plans can be structurally valid yet difficult for the target model to execute. Toolkits also evolve after deployment, but planner updates often require retraining, replay, or growing textual memory. We introduce SHARK, an executor-grounded planner that shares the target model's frozen backbone. During training, SHARK retains teacher-proposed routes with positive target-executor outcomes and fits them with a compact sequential head. During inference, the head provides a non-binding roadmap before execution. The native LM head still generates arguments and revises actions from tool observations. This shared-backbone design removes the need for a separate planner LM. Recursive sufficient-statistic updates incorporate new tools without storing previous tasks. Across three executor families and two tool-use benchmarks, SHARK leads five of six settings and outperforms the strongest baseline by up to 6.64 percentage points. On a continual BFCL stream, SHARK improves AULC by 7.74 points over the strongest baseline without replay. Crossed planner-executor analysis confirms that useful planning depends on whether the executor can realize the roadmap. SHARK therefore provides executor-compatible global guidance and replay-free adaptation for evolving multi-tool agents.

</details>


### 64. Nomi-Mem: Hippocampus-Neocortex-Inspired Sparse-Dense Memory Self-Organization for LLM Agents

- **Authors:** Ziyi Shi, Chenlu Wang, Junjie Yang, Xusen Guo, Yuyan Li, Yusong Huang, Xinhu Zheng, Hongliang Lu, Hai Yang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06375v1](http://arxiv.org/abs/2612.06375v1)
- **PDF:** [https://arxiv.org/pdf/2612.06375v1](https://arxiv.org/pdf/2612.06375v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Memory is essential for LLM agents to retain and reuse information, but reliable associative access remains challenging over extended interactions. Relevant evidence may span temporally distant interactions, yet existing methods often decouple associative memory organization from fine-grained evidence retrieval and therefore miss related information. Inspired by hippocampus-neocortex interactions in human memory, we propose Nomi-Mem, a sparse-dense memory self-organization framework for LLM agents. Within the resulting memory bank, Sparse Attractor (SA) performs associative indexing over topic basins, while Dense Representation (DR) supports fine-grained memory consolidation over candidate chunks. Sparse-to-dense activation and dense-to-sparse calibration close the bidirectional interaction loop, forming a brain-inspired mechanism for memory organization. Experiments on LongMemEval, 2WikiMultiHopQA, and MuSiQue show that Nomi-Mem achieves the best R@5 on all three benchmarks and the best average QA performance with GPT-4.1-mini. Ablations with different retrievers show that SA, DR, and the sparse-dense interaction modules each contribute to performance, supporting self-organization as a practical mechanism for memory retrieval.

</details>


### 65. COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design

- **Authors:** Tao Wu, Yan Li, William P McCarthy, Guangyu Zhao, Runhao Li, Yewen Pu
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05143v1](http://arxiv.org/abs/2612.05143v1)
- **PDF:** [https://arxiv.org/pdf/2612.05143v1](https://arxiv.org/pdf/2612.05143v1)
- **Categories:** cs.AI, cs.CV, cs.HC


> Summary unavailable.


<details>
<summary>Abstract</summary>

We study the problem of collaborative design creation on 2D computer-aided design (CAD). A human designer starts with a target design in mind. The designer then communicates to an AI agent over multiple iteration rounds on how to edit the design, using both freehand drawings and text, until it matches the target design. Analyzing 2,415 rounds of human-human collaborative design iteration from an existing corpus, mrCAD, reveals that humans often (88.2% of the time) only explicitly communicate how to change part of the design, while implicitly assuming that the changes will not break existing geometric relationships between parts. Building on this observation, we develop COMICA, a collaborative agent for 2D CAD capable of grounding multi-modal (drawing and text) edits while maintaining consistent geometric relationships across iterations. COMICA represents a design in two parts: a hierarchical tree consisting of low-level primitives (e.g., circles, arcs, lines) and high-level structures (e.g., repetitions, mirroring), and a constraint set over the nodes of the tree (e.g., alignment, concentricity). In each round, COMICA grounds the editing instruction by first using a VLM to generate a set of patches that alter the tree and the constraint set, then runs a differential constraint solver to align the geometries of the updated tree to match the constraints. In two user studies (n=80), COMICA reduced the time humans spent per successful design creation by about 20% against a baseline that uses a VLM to directly edit the design. In an offline evaluation, COMICA reduces rounds with structural, constraint, or unintended-edit failures from 31.7% to 19.3% with GPT-6 Astra and from 23.7% to 12.2% with Claude Opus 5.5.

</details>


### 66. Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems

- **Authors:** Meriem Mastouri, Emna Ksontini, Amine Barrak
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05071v1](http://arxiv.org/abs/2612.05071v1)
- **PDF:** [https://arxiv.org/pdf/2612.05071v1](https://arxiv.org/pdf/2612.05071v1)
- **Categories:** cs.SE, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described, and deployed. In this paper, we conduct an empirical study of 443 open-source LangGraph systems that ship deployment artifacts. We examine their source-level architectures, compare implemented architectures with repository claims, and investigate how logical agents map to container deployments. Our findings reveal substantial gaps between claims and implementations. We find that 67.3% of systems are fixed workflows or single-agent applications, while 40.7% of systems making architectural claims overstate their agent multiplicity. Two-thirds of fixed-roster multi-agent systems hide agents beyond the outer graph, and only three systems assign an agent role its own container. Moreover, multi-agent systems are substantially more likely to execute model-generated code, often without isolation. These findings help researchers develop more representative benchmarks and datasets, practitioners assess agent architectures beyond advertised claims, and tool and platform developers design analysis and deployment solutions that better reflect real-world agentic systems.

</details>


### 67. EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning

- **Authors:** Ruiyi Yang, Du Yin, Lihuan Li, Hao Xue, Flora D. Salim
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05065v1](http://arxiv.org/abs/2612.05065v1)
- **PDF:** [https://arxiv.org/pdf/2612.05065v1](https://arxiv.org/pdf/2612.05065v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents perform web and tool tasks through dependent actions, where an early error can redirect subsequent execution. Recovering requires deciding what to revise, what to retain, and how to continue within the remaining budget. We present EDGAR (Experience- and Graph-guided Agent Recovery), a framework for adaptive recovery with a frozen language model. Successful and failed training episodes guide a verifier in diagnosing the current trajectory and provide reusable approaches for continuation. An execution dependency graph supplies revision candidates and relevant history, while a persistent fact ledger preserves gathered knowledge across recovery attempts. A learned controller combines the diagnosis, remaining budget, and previous recovery outcomes to select guided continuation, rollback, restart, or reflective restart. Alternative recovery branches executed from a common training prefix provide both supervision for scope selection and reusable episode experience. Across six benchmarks with matched per-episode budgets, EDGAR achieves the highest average success among the evaluated methods. Its memories and controller transfer across model backbones, and measured runtime places it on the evaluated accuracy--latency frontier.

</details>


### 68. MuddleBench: Benchmarking LLM Agents Across Surface Ambiguity and Information Completeness

- **Authors:** Beiduo Chen, Muxi Chen, Wenyu Jiang, Jianhuan Zhuo, Tianwen Jiang, Qiuyong Xiao, Jihong Zhang, Barbara Plank
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05041v1](http://arxiv.org/abs/2612.05041v1)
- **PDF:** [https://arxiv.org/pdf/2612.05041v1](https://arxiv.org/pdf/2612.05041v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Not every context-dependent request requires an LLM agent to ask for clarification, and not every clear request gives the agent enough information to act. This distinction reveals two properties of user requests---surface ambiguity and information completeness---that existing benchmarks do not independently vary within the same request. We introduce MuddleBench, a benchmark of 5,383 items in which every request comes in four matched versions that cross the two properties in a 2$\times$2 design. We build the items by applying 13 ambiguity rules and 19 completeness rules, induced from existing datasets, to rewriting data, information-removal data and executable agent benchmarks; in every item, the missing argument has two legal values that lead to different outcomes. Across 14 open-weight models, decisions to ask are largely insensitive to surface ambiguity, but agents often act without asking when information is missing. On held-out tasks from these sources, fine-tuning on the four matched versions largely removes this failure, whereas fine-tuning on the clear versions alone teaches agents to ask about ambiguity that the context resolves; training on single decisions, however, lowers success on the original multi-turn tasks. Together, these findings show how matched comparisons can both diagnose and improve agents' clarification decisions, while highlighting the need to retain competence in full interactions.

</details>


### 69. CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion

- **Authors:** Houze Zhu, Yuan Zhang, Tao Huang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.05037v1](http://arxiv.org/abs/2612.05037v1)
- **PDF:** [https://arxiv.org/pdf/2612.05037v1](https://arxiv.org/pdf/2612.05037v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes, or deployment-level stacks, failing to address decisions that are both sample-dependent and sequentially coupled. We introduce CoLE (Coordinated Learning and Evolution), a two-stage framework that pairs sample-adaptive policy learning with trajectory-level program evolution. First, we design a shared, state-conditioned base controller trained on matched counterfactual trajectories to capture sample and phase preferences. Because combinatorial rollout costs force supervision to isolate mechanisms against fixed plans and miss joint cross-mechanism trade-offs, CoLE freezes this learned base and uses an offline LLM agent to evolve a coordinating conditional rule program. From execution feedback, the agent proposes joint edits, evaluates candidates with downstream decisions recomputed on complete trajectories, and adapts search guidance, while deployment incurs zero LLM overhead. On Wan2.1-T2V-1.3B, CoLE achieves 5.91$\times$ and 6.59$\times$ end-to-end speedups over Native Wan on VBench and EvalCrafter with under a 0.2-point VBench drop and a 1-point EvalCrafter gain, cutting latency by nearly 30% beyond our fully learned variant and transferring to CogVideoX-2B and Wan2.2-TI2V-5B. Project page: https://atsusawa.github.io/CoLE.

</details>


### 70. Predict the Product, Not the Observation: Product-Level World Models for Coding Agents

- **Authors:** Qingyao Li, Xinyi Dai, Di Yin, Xing Sun, Weiwen Liu, Weinan Zhang, Yong Yu
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04946v1](http://arxiv.org/abs/2612.04946v1)
- **PDF:** [https://arxiv.org/pdf/2612.04946v1](https://arxiv.org/pdf/2612.04946v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For coding agents, however, observations often fail to reflect meaningful changes in program behavior: an edit returns the same confirmation whether or not it fixes a bug, and local tests can disagree with official outcomes. We argue that world models for coding agents should forecast the state of the product these agents build: whether the code passes official tests and how the rendered program behaves. We propose PreVision, a training approach that internalizes product-level world modeling to guide action selection. By writing verified product forecasts into the agent's reasoning at key decision points during training, PreVision teaches the agent to anticipate outcomes and act on its own predictions. On ProWM-Bench, which evaluates agent and world-model ability on the same real repository tasks, PreVision improves trial-level task success over agent-only training by 10.4 percentage points on SWE-MM and 7.7 points on SWE-rebench V2 + ScaleSWE, while also improving product-level prediction. These results show that learning to forecast product outcomes within the agent's reasoning translates world-model capability into better task completion.

</details>


### 71. PingParty: Real-Time Coordination of Embodied Agent Teams

- **Authors:** Yunwei Jiang, Fanrui Zhang, Kang He, Zizhen Li, Jianwen Sun, Yukang Feng, Yufei Zheng, Hongyi Xin, Kaipeng Zhang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04935v1](http://arxiv.org/abs/2612.04935v1)
- **PDF:** [https://arxiv.org/pdf/2612.04935v1](https://arxiv.org/pdf/2612.04935v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Embodied foundation-model teams are mostly evaluated in worlds that pause while agents think, isolating paused task capability while hiding the physical cost of deliberation and communication. For real-time tasks, teams must act in small time frames while agents still share private observations about the environment, creating a speed-expressiveness tension seldom covered by existing benchmarks. Our work aims to fill this gap. Here we introduce PingParty, a benchmark that tests the behavior for collaborative tasks when the world keeps running while multiple agents decide, where the action of an agent is based on an expired world state due to its own decision latency. In both a 120 Hz 2-4 player puzzle Platformer game and a 1 Hz role-specialized World of Warcraft with 10- and 25-player Raids, we observe moderate clearance and kill rates under a fixed decision-action delay, where the world pauses while agents think and applies actions a fixed interval later. These rates drop significantly, however, when actions are applied in real time, as slow decisions miss physical windows and act on expired world states. Across seven open-weight models, 12,555 Platformer episodes, and 665 Raid encounters, LLM (generative chat) and Jev-LLM (candidate scoring, no reasoning) modes on shared weights trade capability for speed. LLM modes outperform Jev-LLM modes when the world waits for each decision, while Jev-LLM modes, albeit less capable when paused and limited to preset messages, respond faster and overtake LLM chat in loosely coupled real-time 10-player Raids, yet all modes collapse in tightly coupled real-time Platformer and 25-player Raids. Our benchmarks demonstrate that decision latency in a continuously running world is a major obstacle towards real-time collaborations between agents and also serve as a test bench for multi-agent collaboration.

</details>


### 72. Cryptography for Secure Cooperation among AI Agents

- **Authors:** Elette Boyle, Adam Tauman Kalai, Yael Tauman Kalai
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06371v1](http://arxiv.org/abs/2612.06371v1)
- **PDF:** [https://arxiv.org/pdf/2612.06371v1](https://arxiv.org/pdf/2612.06371v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Cooperation between agents in AI systems can improve safety and efficiency, but communication between agents raises collusion and privacy concerns. Agents may hide information in ordinary-looking messages, and such steganography can be provably undetectable by monitoring. Messages sent between agents expose sensitive user information or enable providers to acquire knowledge and capabilities from one another's models through distillation.
  We show how to convert any protocol between agents who can observe and act on a shared environment into a secure one. Our protocol routes all agent messages through a "connector," a simple non-AI program that can be checked for correctness. Each provider registers its model and prescribed randomness in advance. It then accompanies each reply with a "ZK-SNARG," a cryptographic certificate that lets the connector verify that the reply follows the registered computation. Fully homomorphic encryption (FHE) lets providers run their registered models directly on encrypted prompts and intermediate messages.
  The combined effect is as if every provider ran its model exactly as registered and then deleted everything it learned from the interaction, with no need to trust the providers. What remains are inherent risks, those in the final output or actions of the models as registered. Besides showing how to apply these cryptographic tools, we adapt definitions of collusion-free secure multiparty computation to define security for multi-agent protocols in which agents can observe and act on a shared environment.

</details>


### 73. LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents

- **Authors:** Yi Wang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04831v1](http://arxiv.org/abs/2612.04831v1)
- **PDF:** [https://arxiv.org/pdf/2612.04831v1](https://arxiv.org/pdf/2612.04831v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding per-turn inference costs, endpoint coupling, and provenance loss.
  We present LongMemOS, a single-executable Rust deterministic memory operating system with a zero-LLM, zero-learned-embedding write path. Incoming turns are persisted offline in an encrypted, append-only local store split at 32 KiB UTF-8 boundaries, with server-assigned monotonic sequence numbers, SHA-256 verification, and an embedded lightweight graph index. Conflict tracking and multi-path retrieval are decoupled from writes via explicit supersedes chains and optional asynchronous consolidation.
  Using one frozen binary (SHA-256: 6fe5dc92...), we evaluate five public benchmarks across six sets (10,957 evaluations): 95.40% on LongMemEval-S (477/500), 92.40% on LongMemEval-M (462/500), 92.86% on LoCoMo Cat 1-4 (Cat 5: 65.02%), 71.22% pass on BEAM 1M/10M subsets (641/900; mean 65.24%), 75.92% mean (80.36% pass, 65.42% >= 0.9) on PersonaMem-v2 128k (5,000 items), and 75.92% micro-avg (66.96% four-cap pooled; 64.75% paper-grouped R@10; 63.64% R@5; 91.00% CR-SH; 10.00% CR-MH) on MemoryAgentBench (2,071 items). Frozen 6fe5dc92 reports 167 ms cold start, ~75 MB typical RSS, and ~195 MB peak on BEAM-10M (USD 0 write-time model fee); separate v2.1 tests measure 40.3 ms (Linux/WSL2) and 59.3 ms (Windows) cold starts. We release the 10,957-record sanitized audit kit, offline verifier, UAMP v0.2.0 spec, and failure diagnostics.

</details>


### 74. OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant

- **Authors:** Nguyen Tran Thanh Lam
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04826v1](http://arxiv.org/abs/2612.04826v1)
- **PDF:** [https://arxiv.org/pdf/2612.04826v1](https://arxiv.org/pdf/2612.04826v1)
- **Categories:** cs.CR, cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents reach issue trackers and other multi-user systems through Model Context Protocol (MCP) servers, and operators restrict them with gateways that check each tool call, by its name and arguments, against a least-privilege policy. The backend, however, resolves related objects: a permitted read of one issue can return the issue that blocks it, and a permitted comment can append a cross-reference to another issue. We call such a permitted call an over-reach. We present OverReach, a method for measuring what a permitted call returns or changes: policy authors do not see the test cases, benign and violating calls are compared at the policy decision point, and a database oracle decides the outcome. Behind ToolHive and agentgateway, blind policies permitted over-reach on four backends: two issue trackers, a wiki and a calendar. On Gitea, reads delivered another user's private issue in 10 of 10 repetitions per gateway, and the benign and the violating call were identical on every attribute the policies read. Our response filter missed locators in generated text, which agentgateway's native guardrails, with our rules, caught; neither response-side control stopped the writes. The user's own unscoped credential removed cross-user cases but not those reaching the user's other objects. A GitLab project token stopped every measured cross-project disclosure and write, leaving only a count, but its unit is the project. A filter that deleted foreign records made two LLM agents deny existing dependencies; behind a placeholder, this was not observed.

</details>


### 75. Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance

- **Authors:** Anand Ramaswamy Jayshree, Ritvij Sharma, Ekansh Agrawal, Shanduojiao Jiang
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04824v1](http://arxiv.org/abs/2612.04824v1)
- **PDF:** [https://arxiv.org/pdf/2612.04824v1](https://arxiv.org/pdf/2612.04824v1)
- **Categories:** cs.AI, cs.CL, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Long-running LLM agent systems reuse the same specialized subagents again and again, so a supervisor's trust in each of them is state that carries forward. Yet when a recommendation is rejected, the supervisor usually learns only that the agent was wrong. The same wrong answer can come from missing context, a failed tool, a task routed to the wrong specialist, or a genuine reasoning weakness, and each cause implies a different future. We propose a Causal Claim-to-Trust Graph that extends claim-level provenance with failure cause, persistence, scope and resolution state, and we build CausalTrustBench, a matched counterfactual benchmark (200 base tasks, 800 episodes) in which the subagent, task, wrong recommendation and rejection are held fixed and only the cause changes. Across three model families and one heterogeneous team, supervisors with outcome-only memory over-penalize resolved transient failures and under-react to persistent weakness. Cause-aware graph state lowers delegation regret and false-claim survival, and a scoped update rule driven by the true cause removes most of the calibration error (trust-calibration error 0.068 to 0.024). But the graph by itself does not consistently beat a skill-conditioned baseline, and a rule driven by LLM-inferred causes recovers only part of the gain, mainly because supervisors rarely recognize missing context. Downstream task success barely moves, so the benefit lies in oversight decisions rather than accuracy.

</details>


### 76. MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data

- **Authors:** Xiaotong Yu, Joshua Y. Kim, HaeJin Lee, Xumou Zhang, Corinne Caillaud, Kalina Yacef
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04820v1](http://arxiv.org/abs/2612.04820v1)
- **PDF:** [https://arxiv.org/pdf/2612.04820v1](https://arxiv.org/pdf/2612.04820v1)
- **Categories:** cs.AI, cs.HC, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify opportunity windows within a user's daily routine. Furthermore, current approaches rarely integrate dietary intake, user context and practical constraints into the analysis. We present MARPA, a multi-agent Large Language Model (LLM) framework that combines temporal PA analysis, dietary intake and user context to generate personalised PA reports containing both descriptive analyses and actionable recommendations. By employing specialised agents, including an eXplainable AI (XAI)-driven temporal agent to interpret time-series patterns, MARPA transforms high-dimensional wearable and lifestyle data into recommendations grounded in the user's specific context. We evaluated MARPA with 20 PA experts across five agent configurations. Our results show that adding temporal PA analysis increased report quality by 11.3% over an aggregated metric baseline (Holm-adjusted p = .047), while the full multi-agent integration of temporal, dietary and context agents increased quality by 34.7% (Holm-adjusted p $<$ .001). These findings demonstrate the potential of multi-agent LLM frameworks to convert temporal data on PA, diet and user context into personalised recommendations for healthier PA behaviours.

</details>


### 77. NLtoInsight: A Multi-Agent Framework for Large Scale Scientific Data Exploration

- **Authors:** Ishrat Jahan Eliza, Arleth Salinas, Zhimin Li, Aashish Panta, Alper Sahistan, Amy Gooch, Valerio Pascucci
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04801v1](http://arxiv.org/abs/2612.04801v1)
- **PDF:** [https://arxiv.org/pdf/2612.04801v1](https://arxiv.org/pdf/2612.04801v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Scientists face major visualization challenges with increasingly massive and complex datasets that reach terabytes or petabytes, which demand custom infrastructure, substantial computational power, and deep visualization expertise to transform into meaningful, explorable visualizations. To address this barrier, we propose a new framework, NLtoInsight, that provides a natural language interface, enabling non-visualization experts to explore complex, large-scale scientific data without writing a single line of code to handle the underlying computational and visualization complexity. NLtoInsight is designed as a multi-agent system that combines dataset context with empirical performance to automate insight generation from large-scale dataset exploration in a resource-constrained setting. We evaluate NLtoInsight on four scientific datasets ranging from gigabytes to petabytes, across 88 natural language queries, with various time budgets, using commodity hardware. Alongside, we conduct user studies with domain scientists and visualization experts. The results show that NLtoInsight's results are valid for 76.2\% of key insights, compared with 56.4\% for a single-agent ReAct baseline with the same inputs, while making estimated resource-fidelity trade-offs and limitations explicit through an inspectable workflow.

</details>


### 78. PsyCogSim: Creating and Evaluating Psychiatry Interview Transcript Generation using Cognitive Model based Synthetic Patient Simulation

- **Authors:** Akshaj Sachdeva, Jeffrey LeDue, Federico Bolanos, Joseph Tham, Timothy H. Murphy
- **Published:** 2026-12-03
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04775v1](http://arxiv.org/abs/2612.04775v1)
- **PDF:** [https://arxiv.org/pdf/2612.04775v1](https://arxiv.org/pdf/2612.04775v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large Language Model (LLM) based simulated patients can scale psychiatric interview research and training, but many lack stable psychological mechanisms across turns. We present PsyCogSim, a multi-agent synthetic psychiatric interview system that uses a cognitive behavioral therapy (CBT)-informed cognitive model. The cognitive model guides emotional appraisal, disclosure, avoidance, defensiveness, coping, and interpersonal sensitivity. We generate matched transcripts with and without the cognitive-model (CM) conditioning from identical patient profiles and evaluate them across 11 ordinal dimensions, including relational integration, developmental linkage, embodied affect, and functional specificity using LLM judges. We fit cumulative link mixed models, accounting for patient profile clustering, evaluation temperature, and transcript length. CM conditioning was associated with better ordinal ratings as per our pre-defined evaluation rubric in 10 of 11 dimensions, with estimated odds ratios ranging from 1.78 to 15.29 (median: 2.94). Transcript length showed small associations with ratings in 10 of 11 dimensions, with odds ratios ranging from 0.98 to 1.06. We benchmarked PsyCogSim against Carl Rogers psychotherapy transcripts, PsyCo Diagnosis synthetic transcripts, and National Public Radio transcripts. PsyCogSim yielded mixed results against Carl Rogers' transcripts: higher ratings in 2 of 11 dimensions, lower in 4, and no significant difference in 5. PsyCogSim received higher ratings than PsyCo Diagnosis transcripts in all 11 dimensions and higher ratings than generalist NPR transcripts in 9 of 11 dimensions. Findings suggest that CBT-informed cognitive formulations can increase the psychological coherence and depth of multi-turn synthetic psychiatric interviews. Given the reliance on LLM judges and small comparator samples, independent validation by clinical raters is needed.

</details>


### 79. Human-Agent Forensics and Recovery of an Extreme-Scale Climate Dataset

- **Authors:** Valentine G. Anantharaj, Isabella Maria Dulá Razzolini
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04729v1](http://arxiv.org/abs/2612.04729v1)
- **PDF:** [https://arxiv.org/pdf/2612.04729v1](https://arxiv.org/pdf/2612.04729v1)
- **Categories:** physics.ao-ph, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The Oak Ridge Leadership Computing Facility (OLCF) holds the 968 TB archive of the ECMWF IFS Experimental Nature Run at 1 km (XNR1K), of which about 135 TB are the atmospheric winds on 137 model levels at 1.4 km grid spacing. We found that the archived model-level winds are corrupted, most likely during post-processing, with the values multiplied by the cosine of latitude. Checks of fixity (that the stored bits are unchanged) and of metadata would have passed. A team of two scientists and an AI agent diagnosed the error from the data alone, without the source code of the model or of the post-processing software, and recovered the winds of one output time, on all 137 levels, from the archived fields of vorticity and divergence, which appear unaffected. The scientists noticed the problem and hypothesized its cause. The agent proposed the specific diagnosis and its tests, wrote all of the recovery code and interpreted the results against criteria fixed in advance; the lead author approved every criterion and ran every job at scale. Tested on ERA5, the method reproduces ECMWF's model-level winds from the ERA5 spectral fields to 16-bit rounding on all 137 levels; a pre-registered test from gridded ERA5 fields failed at one level, which we attribute to the reference data. On XNR1K, the recovered winds agree with the archived winds divided by the cosine factor to within the 16-bit rounding of the archive plus a residual of a few $10^{-5}$ of the wind. For now, the science team has decided not to regenerate the whole archive: users divide the archived winds by the cosine of latitude, which restores them except near the poles, where it amplifies the 16-bit rounding error. We report the failures as well as the successes, propose a ladder of curation autonomy, and distil nine patterns from this one case; most are common practice in agent harnesses, applied here to data curation.

</details>


### 80. DataSmith: Synthesizing Multilingual Instruction-Tuning Data with the Help of External Tools

- **Authors:** Lester James V. Miranda, Anna Korhonen
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04691v1](http://arxiv.org/abs/2612.04691v1)
- **PDF:** [https://arxiv.org/pdf/2612.04691v1](https://arxiv.org/pdf/2612.04691v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Synthetic data generation is a common approach for obtaining supervised finetuning (SFT) data for multilingual language models (LMs). It typically involves prompting a teacher LM to generate data across a variety of topics and user instructions. However, this approach depends entirely on the teacher's own knowledge, which is sparse or unreliable for less-resourced languages, leading to low-quality data and underperforming student models. We introduce DataSmith, a framework that treats multilingual data generation as tool-augmented research: given a seed prompt, we instruct a teacher LM to research with tools, and then generate SFT data. We ground the LM's research in tools long used in multilingual dataset creation: web access, linguistic knowledge bases, and expert systems. Our experiments across 11 languages show that models trained on DataSmith's output outperform a classic synthetic data pipeline on downstream cultural knowledge, commonsense reasoning, and knowledge-based tasks. The largest gains are in low- to mid-resource languages (+5.5 pp over the base model and +4.0 pp over the baseline pipeline). Native speakers also prefer DataSmith-generated data, rating them higher on instruction following and coherence. In addition, analysis of tool-use trajectories reveals that DataSmith invokes more tool calls and leans more on linguistic resources for less-resourced languages. Overall, our findings suggest that bridging long-standing practices in multilingual dataset creation with the tool-use capabilities of modern LMs can lead to quality synthetic data for building inclusive language technologies.

</details>


### 81. Paper2Frame: Framework-Conditioned Paper-to-Code Generation with Coding Agents

- **Authors:** Sungmin Kang, Seok-Ju Hahn, Zhengzhong Tu, Kibaek Kim
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04688v1](http://arxiv.org/abs/2612.04688v1)
- **PDF:** [https://arxiv.org/pdf/2612.04688v1](https://arxiv.org/pdf/2612.04688v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents can turn the algorithm from a research paper into working code. Existing paper-to-code systems generate a separate standalone repository for each algorithm, while researchers collect and run algorithms inside a shared framework for consistent evaluation and maintenance. Implementing a paper inside such a framework requires reusing the base components that the framework shares across algorithms and placing each algorithm-specific behavior at the extension point where it belongs, without changing the core code of the framework. We propose Paper2Frame, which implements an algorithm on top of a framework by determining where each element of the algorithm belongs before writing code, using a map of extension points and reusable components that it builds from the framework source. To evaluate such implementations, we propose FrameJudge, which writes grading criteria from the paper and the framework separately and grades run success, algorithm accuracy, and framework faithfulness as three separate measures. We implement and evaluate 12 papers on three frameworks in federated learning (FL), whose algorithms have a complex structure that spans clients, a server, and communication rounds. Using three models, 94--100% of Paper2Frame implementations run successfully, with algorithm scores of 0.92--0.99 and framework scores of 0.83--0.89. We compare the implementations of Paper2Frame with the official code of seven papers under the same setting, and they reach a final accuracy within 3.1% of the reference code, which indicates that Paper2Frame implements the algorithms of the papers accurately.

</details>


### 82. WiREBench: Evaluating AI Agents' Capabilities in Reverse-Engineering Black-Box Applications in the Real World

- **Authors:** Alexandra Maxwell, Robin Rheem, Mona Wang, Benjamin Mixon-Baca, Tianneng Shi, Jeffrey Knockel, Ali Aldakheel, Basel Alomair, Prateek Mittal, Dawn Song
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.06370v1](http://arxiv.org/abs/2612.06370v1)
- **PDF:** [https://arxiv.org/pdf/2612.06370v1](https://arxiv.org/pdf/2612.06370v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

As frontier AI technologies dramatically improve their abilities to perform cyber-security and reverse-engineering tasks, it is critical to rigorously and realistically track their capabilities in these domains. Increased agent capabilities in reverse-engineering software binaries will scale black-box vulnerability discovery, which will have dramatic implications on software security at large. In this work, we present WiREBench, a live benchmark derived from popular real-world mobile applications, to measure agents' end-to-end vulnerability discovery and reverse-engineering capabilities. This benchmark, containing 22 protocols and 61 subtasks, evaluates agents' abilities to identify and exploit historical vulnerabilities in binaries' proprietary network cryptography, via black-box reverse-engineering. To resolve these tasks, agents must chain together binary analysis and complex tool use via dynamic application instrumentation. Beyond benchmarking, we ran WiREBench against 228 protocols used across 628 popular real-world applications, identifying and confirming 63 protocol vulnerabilities in them. These results demonstrate WiREBench's utility not just to assess current agent capabilities, but also as a pipeline for reverse-engineering in the real world.

</details>


### 83. Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines

- **Authors:** Mariame Diabate, Oudoum Ali Houmed, Eyiara Oladipo, Ifeoluwa Jayeola, Elena Ajayi, Chijioke Ubajaka, Anagha Late, Lawrence Wagner
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04649v1](http://arxiv.org/abs/2612.04649v1)
- **PDF:** [https://arxiv.org/pdf/2612.04649v1](https://arxiv.org/pdf/2612.04649v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing attack-success metrics fail to distinguish among these phases and may therefore be misleading. This work tests whether a probe that identifies the presence of an injection reliably predicts execution. We conduct a factorial analysis of Qwen3-32B in a pipeline consisting of a planner, worker, and executor, using a simulated tool, covering 108 injected trajectories drawn from 27 documents, alongside matched clean trajectories. A third hop cuts execution roughly threefold in Qwen3-32B without diminishing propagation. The executor does not receive the injected document, yet a supervised residual-stream probe at the executor reliably detects injections (AUROC 0.91 to 0.94), though performance declines with delegation depth. However, detecting an injection is not the same as predicting whether the injection will be executed. Design factors alone predict which propagated injections are executed (AUROC = 0.898), and addition of the probe only slightly improves this (0.914). A stress test of 1,296 trajectories across three models (Qwen3-32B, Qwen3.5-27B, and Qwen3.5-9B) confirms that greater delegation depth and the removal of authority cues lower execution in every model. The extent to which model activations provide information beyond the experimental conditions varies across models, suggesting that probe-based monitors should be evaluated on their ability to predict unauthorized actions rather than solely on their ability to detect injections.

</details>


### 84. Is an AI Agent a Medical Reader? A Controlled Human-Agent Annotation Study for Medical Image Segmentation

- **Authors:** Lorenzo Borghi, Federico Bolelli
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04626v1](http://arxiv.org/abs/2612.04626v1)
- **PDF:** [https://arxiv.org/pdf/2612.04626v1](https://arxiv.org/pdf/2612.04626v1)
- **Categories:** cs.CV, cs.AI, cs.HC


> Summary unavailable.


<details>
<summary>Abstract</summary>

General-purpose AI agents can now operate interactive segmentation models: they inspect rendered views, place prompts, and refine the segmentation. Whether an agent can replace a human annotator remains unclear: agents have only been scored against reference masks, on a few dozen targets, without comparison to experts performing the same task. We present Yggdrasil, an open-source annotation platform that registers AI agents alongside human annotators, and use it for a controlled reader study: eight agents and 4 expert annotators segment the same scans with the same interactive model, guidelines, tools and instrumentation. The agents read 360 scans and 30 video clips, 947 targets in CT, cone-beam CT, MRI, and laparoscopic video. Four findings follow. (i) The best agent, GPT-6.1 Sol, comes closest to the human readers on the scans they annotated from scratch (0.669 vs. 0.716 Dice; its agreement with them is 89% of their agreement with each other), and on 4 of 12 structures it is as accurate as the readers and agrees with them as closely as they agree with each other. (ii) Agents differ mainly in finding structures: the first prompt an agent places lands on the target for 37-78% of targets, and on the targets every agent finds, the best three agents reach 0.87 Dice and the others 0.79-0.85. (iii) Agent confidence predicts segmentation accuracy (Spearman's $ρ$ between confidence and Dice up to 0.72); masks rated 4-5 of 5 are as accurate as the readers', and if humans redo only the remaining targets, the labels reach human accuracy with 30% less human time. (iv) Agent labels are useful: correcting them takes 0.63 of the time needed to annotate from scratch, and on easy and medium structures a network trained on them alone outperforms one trained on expert labels for a quarter of the scans. A mask costs 0.18 dollars. We release the platform at https://github.com/AImageLab-zip/yggdrasil4.

</details>


### 85. Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them

- **Authors:** Jie Pan, Weicheng Wang
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04580v1](http://arxiv.org/abs/2612.04580v1)
- **PDF:** [https://arxiv.org/pdf/2612.04580v1](https://arxiv.org/pdf/2612.04580v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Security benchmarks for AI agents report how often attacks succeed, and graders decide whether each attack worked. We ask whether those verdicts survive independent evidence of the attacker's intended effect, and whether stricter checking changes the decisions built on them. We make three contributions. First, we systematize what security graders inspect, from an agent's words to an attributable effect, and we place published same-item grader contrasts on that ladder. Second, we replay the released episodes of two prompt-injection benchmarks written by different groups in their own simulators, and we audit their verdicts against independent specifications of each attacker goal. Third, we evaluate the benchmarks' graders, existing audits and language-model judges against decisions fixed in advance. State-based verdicts mostly survive, though several native checks test less than the goal demands. Under state- and trace-based graders, no pre-declared decision change holds up: the apparent changes are near ties, threshold crossings or crash accounting. A language-model judge reverses one defense choice by counting attempts and legitimate actions as attacks; even that reversal is not significant once shared user tasks are accounted for.

</details>


### 86. TURF: Outcome-Grounded Uncertainty Quantification for Tool-Interacting LLM Agents

- **Authors:** Tianhao Wang, Yuzhe Ou, Feng Chen
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04571v1](http://arxiv.org/abs/2612.04571v1)
- **PDF:** [https://arxiv.org/pdf/2612.04571v1](https://arxiv.org/pdf/2612.04571v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

An LLM agent can report success even when a database update, shell command, or online purchase falls short of the user's request. We introduce TURF (Trajectory Uncertainty via Risk Fusion), a training-free method for ranking the failure risk of aggregated task results. TURF combines two complementary signals from repeated tool-use rollouts of the same task: dispersion across observable execution outcomes and semantic disagreement among final responses or execution summaries. To accommodate different compute budgets, TURF supports two sampling policies: TURF-Fixed scores a prescribed number of executions, whereas TURF-Adaptive uses a Bayesian stopping rule to halt early when subsequent executions consistently agree with the first. We evaluate TURF on 6,854 matched task-setting records across four tool-use environments, three LLM backbones, and three seeds. Averaged over the six rollout budgets shared by all 15 baselines (2, 3, 4, 6, 8, and 12 rollouts), TURF-Fixed exceeds SGD by 5.14 percentage points in AUROC and 2.94 percentage points in AUPR. SGD has the highest mean AUROC and AUPR among the baselines over these budgets. In replay at a cap of 16 trajectories, TURF-Adaptive inspects 24.00 percent fewer rollouts than TURF-Fixed at the same cap; its AUROC and AUPR point estimates are lower by 0.56 and 0.28 percentage points, respectively. Together, these results highlight the complementary value of observable execution outcomes and semantic disagreement for uncertainty quantification in tool-interacting LLM agents.

</details>


### 87. Does Multi-Agent Debate Beat Sampling? Correction, Dependence and Measurement Error

- **Authors:** Yongsheng Lian
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04570v1](http://arxiv.org/abs/2612.04570v1)
- **PDF:** [https://arxiv.org/pdf/2612.04570v1](https://arxiv.org/pdf/2612.04570v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent debate lets language models exchange and revise solutions, but studies disagree on whether it beats independent sampling. We re-run four published pipelines and conduct new controlled experiments with six open-weight models on four reasoning benchmarks. We compare debate with equal-call sampling and matched private revision, then decompose each effect into correction of individual answers, loss of voting benefit through convergence, a smaller final vote and scoring error. In our re-runs, evaluation details materially change the conclusions drawn from earlier debate studies. A validated answer-reading procedure removes an apparent Debate-or-Vote decline because the released parser misses answer formats that become more common across rounds, while fixing seed and chat-template errors turns an apparent DMAD gain into a 3.9-point loss. In our controlled experiments, debate beats equal-call sampling only for Qwen3.8 on MATH at a 4,096-token limit, by 3.1 points. It does not beat matched private revision. Doubling Qwen3.8's token limit reduces its debate advantage to 0.5 points. Qwen2.5 loses significantly on MATH, and no detectable gain appears on MMLU-Pro or SuperGPQA. The decomposition explains this mixed pattern: revision can improve individual answers, but interaction makes them more dependent and erodes the value of voting. One-step reviews show that weaker models often adopt correct answers from stronger peers, whereas Qwen3.8 resists wrong weaker peers. A bridge analysis developed after the main experiments finds that generic plurality adoption reproduces convergence in every setting and the full debate effect in five of eight; the main exception is Qwen3.8 on MATH, whose correction occurs largely without a correct peer. Useful debate therefore requires truth-sensitive peer evidence without premature agreement.

</details>


### 88. Intelligence as a Resource

- **Authors:** Sebastien Krier
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04545v2](http://arxiv.org/abs/2612.04545v2)
- **PDF:** [https://arxiv.org/pdf/2612.04545v2](https://arxiv.org/pdf/2612.04545v2)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Much research and discourse on AI safety, economics, and governance remain heavily influenced by concepts and vocabulary developed over recent decades. Yet this dominant ontology occasionally primes researchers to analogize AI systems as creature or alien-like minds, or alternatively as singular unitary rational agents. While such metaphors can be useful, they often import certain underlying assumptions about the nature of AI systems that distort threat models, economic analysis, and governance prescriptions. In this paper, I unpack K. Eric Drexler's Comprehensive AI Services framework, his work with Mark S. Miller on agoric open systems, and wider associated scholarship in institutional economics, cognitive science, modular engineering, and evolutionary biology. The aim is to articulate and develop an alternative ontology that treats intelligence as a resource to be harnessed rather than a separate species to co-habit or compete with. I argue that modern AI systems are better understood as ecosystems of modular, task-bounded services. As with institutions and other such complex systems, this enables developers more control than is sometimes assumed: for example through multi-agent segmentation, abstraction boundaries enforced by harnesses, and iterative systems engineering. In doing so, I revisit certain canonical concepts such as singletons, instrumental convergence, preference stability, evolutionary competition, recursive self-improvement, and "solving" alignment. I conclude that an engineering- and institution-centered ontology better captures how frontier AI operates and inherently preserves far greater human agency over its governance than alternatives.

</details>


### 89. ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning

- **Authors:** William Stone, Jayanth Mani, Leo Kozachkov
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04531v1](http://arxiv.org/abs/2612.04531v1)
- **PDF:** [https://arxiv.org/pdf/2612.04531v1](https://arxiv.org/pdf/2612.04531v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL) for its sample efficiency and stability, but a fully shared policy cannot express the per-agent specialization that the best joint behaviors require. Existing partial sharing schemes recover some specialization, but fix their sharing structure in advance, overlooking the temporal structure of the tradeoff: sharing pays off most early, when learning is volatile and non-stationarity most acute, while specialization matters most late, once a shared policy nears the limits of what it can learn. To capitalize upon this, we propose \shatternet, a progress-dependent PS strategy that starts fully shared and gradually shatters into independent per-agent networks. A convergence signal, derived from how quickly the shared network is still changing, decides when neurons may split into per-agent copies; a per-agent gradient-conflict signal decides which split first. Splits are permanent, so sharing decreases monotonically as training proceeds. Across a range of PS strategies on MaMuJoCo continuous control benchmarks, \shatternet matches or exceeds every baseline, with its clearest gains in environments of intermediate agent heterogeneity.

</details>


### 90. TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises

- **Authors:** Sudhanshu Jaiswal
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04470v1](http://arxiv.org/abs/2612.04470v1)
- **PDF:** [https://arxiv.org/pdf/2612.04470v1](https://arxiv.org/pdf/2612.04470v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents often run in restricted sessions where some tools must stay off, like a temporary chat without memory or a read-only mode. Banning an attached tool in the prompt often causes models to refuse harmless requests or call it anyway. Silently hiding the tool leaves the model unaware of the limit, so it may confidently promise actions it cannot perform. We introduce TagOut, a training-free defense that enforces a single allowed-tool list at runtime while updating what the model sees. It drops restricted tool definitions and adds a brief redirect notice explaining what is unavailable and how to help instead. Across three agent domains, TagOut executes zero restricted calls and eliminates false promises. Compared with prompt bans, it turns dead ends into helpful responses and lowers OR-Bench-Hard false refusals even below an unrestricted agent.

</details>


### 91. What Survives Preregistered Testing in Multi-Agent Handoffs?

- **Authors:** Xiaobo Chen, Genliang Zhu, Ziyuan Wang, Chu Wang
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04274v1](http://arxiv.org/abs/2612.04274v1)
- **PDF:** [https://arxiv.org/pdf/2612.04274v1](https://arxiv.org/pdf/2612.04274v1)
- **Categories:** cs.AI, cs.CL, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested which handoff designs keep such requirements in seven preregistered layers with over 8,000 workflows and nine models, scored exactly with no LLM judge. We varied whether subagents see the full request or a brief, whether they return summaries or structured records, and whether the merger rereads the request. No interface effect held up across task sets. Rereading at merge helped Qwen3-8B on the original tasks (+5.6 points, Holm p = 0.028) but not on fresh tasks (+2.4, p = 0.44). Visibility and handoff-form effects varied across three task sets (I^2 = 86% and 87%). Two early effects came from the instrument: empty summaries and an orchestrator that answered instead of delegating. A replication on five new models, including two GPT-6.1 tiers, added equivalence tests. Every interface contrast (visibility, rereading, handoff form) stayed within +/-10 points for the GPT-6.1 tiers, gpt-oss-20b and Gemma-4-12B. Only GLM-4.7-Flash differed, and only where its outputs hit the length limit. A single agent reading the whole request was the cheapest design for every model, never dominated on quality and cost. With GPT-6.1 it cost under a fifth of any parallel design. Builders should start from a single context and test handoff designs on many task sets.

</details>


### 92. Superlog Photon 1.0: Matching Frontier LLM Accuracy in Log Anomaly Detection at 65,000x Lower Latency on CPU

- **Authors:** Arseniy Shishaev, Nicolò Magnante
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04258v1](http://arxiv.org/abs/2612.04258v1)
- **PDF:** [https://arxiv.org/pdf/2612.04258v1](https://arxiv.org/pdf/2612.04258v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

As AI-assisted development accelerates code churn, log templates and failure modes evolve too quickly for supervised anomaly detectors, which break down on unseen systems. 7B-8B LLM-based detectors transfer better but are too slow and expensive to run on GPUs over high-volume log streams, and existing cross-system methods rely on offline warm-up splits rather than adapting live. Meanwhile, LLM agents can now act as automated alert investigators that return triage feedback online, letting a fast CPU first-stage model catch novel faults from day one while keeping investigator calls low.
  We present Superlog Photon 1.0 (Photon), a CPU-first log anomaly detection model built for this two-stage triage loop on unseen systems with no offline warm-up. Photon pairs a compact 33.4M-parameter text encoder for zero-shot scoring with lightweight online adaptation from investigator feedback and simple window-level signals.
  Evaluated online from the first log line across 29.7 million log lines from four unseen systems (BGL, Liberty, Spirit, Thunderbird), with each model trained only on the other three, Photon achieves 0.9894 Mean F1 (0.9871 +/- 0.0018 across 3 seeds), 0.9813 Mean Recall, and 0.23% mean window false discovery rate, at 0.068-0.103 ms per 100-line window on a single CPU core (10x-85x faster than LSTM/MoE baselines). Versus escalating every unseen template to an investigator, Photon cuts calls 39.5x (6,011 to 152, filtering 98.3% of benign templates); versus Claude Opus with verdict caching, it matches F1 (0.9894 vs. 0.9893) with 3.65x fewer investigator calls and 65,700x lower steady-state per-window latency. On identical chronological 50/50 splits, Photon reaches 0.9809 Mean F1 (0.63% FDR) at a 1% query budget and 0.9824 at 2%, outperforming reproduced LogMoE (0.4747 at 1%) and LogAction (0.8568 at 2%), and achieves 0.9800 F1 (0.20% FDR) on the LogAction 20-line BGL split.

</details>


### 93. ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments

- **Authors:** Yingpeng Ma, Yifei Leng, Yixin Huang, Yurun Chen, Chiyu Song, Shudong Liu, Jianing Zhao, Pu Shi, Xinyi Yang, Yafu Li, Jianhao Yan, Yun Luo, Dehan Kong, Derek F. Wong
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04464v1](http://arxiv.org/abs/2612.04464v1)
- **PDF:** [https://arxiv.org/pdf/2612.04464v1](https://arxiv.org/pdf/2612.04464v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to infer obligations, reprioritize ongoing work as conditions change, and coordinate with colleagues under time constraints. Existing agent benchmarks provide limited evidence of whether agents can reliably fulfill organizational responsibilities under these combined demands. We introduce ORGWorld, a benchmark of 56 simulated company environments, each a full nine-hour workday built around nine business systems, a company handbook, and 15 simulated colleagues. Each workday combines routine operational responsibilities with a cross-department project whose subtasks only colleagues can complete, requiring agents to carry company procedures through dependent steps and maintain progress across responsibilities as new events arrive. We combine expert review and solvability checks with programmatic verification of business outcomes, prohibited actions, and temporal constraints. A workday is solved only when all required responsibilities are completed and no prohibited action occurs. Across 18 frontier models, Claude Fable 5.2 solves 69.6% of workdays and Gemini 4 Carbon solves 55.4%, while 13 models remain below 20%. These results reveal a substantial gap between current frontier agents and the reliability required to carry out organizational work autonomously.

</details>


### 94. DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale

- **Authors:** Sam Mady, Mohak Bhardwaj, Asif Rana, Nicholas Blauch, Jessica Yin, Jayjun Lee, Patrick Yin, Karl Van Wyk, Ankur Handa, Nathan Ratliff
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04162v2](http://arxiv.org/abs/2612.04162v2)
- **PDF:** [https://arxiv.org/pdf/2612.04162v2](https://arxiv.org/pdf/2612.04162v2)
- **Categories:** cs.RO, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Training a single high-frequency motor control policy that captures many skills with reinforcement learning (RL) increasingly requires many GPUs working together. Yet today's pipelines run simulation, data storage, and policy optimization as one tightly coupled job, making training at this scale both fragile and rigid: a single failed GPU or process brings down the entire job; every environment must be designed and tuned in advance; curricula are fixed before training starts; and correcting an environment error means restarting the entire job from its last checkpoint. We present DexScale, a framework that turns RL training from a fixed job into a persistent, live-editable process directed by researchers and large language model (LLM) agents. DexScale splits training into separate components (simulators that produce training data, a shared GPU buffer that stores it, and learners that update the policy) so that any of them can be updated, replaced, or scaled without stopping the job. Each edit specifies which parts of the running job it preserves and which it resets. LLM agents monitor the job continuously and revise its tasks, objectives, data sources, and compute on the fly, turning each observed behavior into the next experiment without a restart. This enables elastic co-training, in which one policy learns from a changing mix of tasks and data sources while the compute behind it grows or shrinks. We open-source the framework at [https://dex-scale-framework.github.io/](https://dex-scale-framework.github.io/), alongside reusable instructions that guide LLM agents in diagnosing failures, tuning rewards, and warm-starting new training stages from earlier policies. We hope DexScale not only enables practical scaling for continuous-control RL, but also ushers in a new paradigm of agentic orchestration for long-running autoresearch and continual learning.

</details>


### 95. AgenticRei:A Holistic Security Framework for Agentic AI Systems

- **Authors:** Shara Bhuiyan, Dhruv Padam Kumar, Lalana Kagal, Karuna P Joshi, Tim Finin, Anupam Joshi
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04095v1](http://arxiv.org/abs/2612.04095v1)
- **PDF:** [https://arxiv.org/pdf/2612.04095v1](https://arxiv.org/pdf/2612.04095v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic AI systems that invoke tools can be induced, for example by injected content, to take actions outside of their intended authority. However, prompt-level safeguards rely on the agent to follow security instructions. Basic tool allowlists, on the other hand, cannot express the conditions under which a particular action is authorized. In real enterprise deployments, runtime security governance has to evaluate proposed actions against explicit policies. In addition to verified attributes, policies can refer to operational contexts. Governance also needs to handle obligations that may arise when an action is permitted. This paper describes AgenticRei, our framework for holistic and verifiable governance of Agentic AI, which integrates authentication and fine-grained authorization. It supports controlled delegation and auditing. We also present the current prototype of AgenticRei and its initial integration with OpenClaw. Our approach separates governance policies from application code, enabling policies to be inspected, updated, and enforced independently of agent implementations. A deterministic, ontology-based policy reasoner evaluates proposed actions and provides explicit justifications for authorization decisions. Identity, roles, and approvals are established through signed credentials from trusted issuers. This allows authorization decisions to depend on verified evidence rather than assertions made by the agent. We use the Rei policy language to represent permissions, prohibitions, obligations, and dispensations over attributes of agents, tools, inputs, requests, and their operational context and environment.

</details>


### 96. Learning over Imagined Observations for N-Agent Ad Hoc Teamwork

- **Authors:** Felipe Procaci Kestelman, Mateus Levi Simões Fernandes, Alberto Sardinha
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03884v1](http://arxiv.org/abs/2612.03884v1)
- **PDF:** [https://arxiv.org/pdf/2612.03884v1](https://arxiv.org/pdf/2612.03884v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

N-agent ad hoc teamwork (NAHT) requires a controlled subteam of agents to cooperate with uncontrolled teammates whose behaviors are unknown in advance. Existing solutions are model-free and must experience many team compositions directly in the environment, which makes learning sample inefficient. We propose LION (Learning on Imagined Observations for N-agent Ad hoc teamwork), which brings model-based reinforcement learning to NAHT: a multi-agent world model is learned from the controlled agents' own interaction, and the controlled agents' policies are optimized on trajectories imagined with that model. Because the uncontrolled teammates are part of the dynamics the model must predict, teammate behavior is considered even without an explicit agent-modeling module or teammate labels. On the StarCraft Multi-Agent Challenge, LION reaches within 400k environment steps the return that the model-free POAM baseline attains only after about 13M, needing between 52 and 123 times fewer environment steps across performance levels, and its return is unchanged when deployed with teammates it never trained with. A linear probe of the frozen world model shows that the teammates' type becomes decodable from its latent state within the first steps of an episode, without any teammate label in training. Our results indicate that world models are a practical route to sample-efficient NAHT.

</details>


### 97. EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation

- **Authors:** Riasad Alvi, Md. Ahashan Habib, Md. Faiyaz Abdullah Sayeedi
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03867v1](http://arxiv.org/abs/2612.03867v1)
- **PDF:** [https://arxiv.org/pdf/2612.03867v1](https://arxiv.org/pdf/2612.03867v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models have shown promise in automating research ideation, yet their quality is fundamentally constrained by the frozen parametric knowledge encoded during pre-training. We introduce EGAL (Evidence-Grounded Adversarial Learning), an inference-time multi-agent framework that addresses this limitation by grounding every adversarial optimisation step in dynamically retrieved external evidence. An Optimizer agent converts identified weaknesses into targeted literature queries within the same inference call, injecting retrieved contrasting papers into each subsequent revision step. A Dual-Criterion Discriminator enforces convergence only when the revised idea both improves over the previous iteration and demonstrably addresses the retrieved evidence, preventing surface-quality plateaus from masking unresolved evidence gaps. Across 1,000 papers spanning five scientific domains and nine open-weight language models (7B-685B parameters), EGAL improves feasibility by 22-31% over a parametric adversarial baseline. Over the same baseline, the Evidence Engagement Rate rises from 21% to 68% and the share of ideas free of direct contradiction by the retrieved evidence from 71% to 91%, indicating that the refined ideas explicitly engage the retrieved literature rather than only improving surface fluency.

</details>


### 98. Evidence and Trends in AI Monitorability

- **Authors:** Jordan Taylor, Nix Goldowsky-Dill, Thomas Read, Satvik Golechha, Rogan Inglis, Ed Fage, Marie Buhl, Joseph Bloom
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03862v1](http://arxiv.org/abs/2612.03862v1)
- **PDF:** [https://arxiv.org/pdf/2612.03862v1](https://arxiv.org/pdf/2612.03862v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Developers cannot yet guarantee that AI systems will always behave as intended, and recent incidents show that they sometimes do not. The ability to track what agents are doing while in use, and to understand what happened after an incident, is ever more critical for AI safety. A core approach is to use one AI system to monitor another. In May 2026, we published Loss of Oversight: How AI Systems May Become Harder to Audit, Monitor, and Investigate, which set out how the foundations of AI oversight were likely to erode without effective intervention. Since then, we have tracked the properties that underpin monitorability in our pre-deployment testing of frontier models. Our results indicate that many of these properties underpinning monitorability are weakening, some faster than we anticipated. Our testing indicates that AI agents can increasingly solve complex problems without visible reasoning, control what appears in their reasoning, and evade monitors reviewing their actions when instructed to do so. We set our findings alongside results reported by AI developers and other researchers, and explain the implications of these trends for AI safety.

</details>


### 99. Agent Workflows: Architecture, Frameworks, and Optimization

- **Authors:** Yuyang Cheng, Yijin Wang, Changwei Peng, Jindong Li, Chenwei Xu, Shang Sun, Jiacheng Xian, Regina Zhang, Bo Xiong, Jiahong Liu, Yong Zhao, Menglin Yang, Irwin King
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03811v1](http://arxiv.org/abs/2612.03811v1)
- **PDF:** [https://arxiv.org/pdf/2612.03811v1](https://arxiv.org/pdf/2612.03811v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

As large language model agents tackle increasingly complex tasks, reliable execution depends on workflow design. This survey examines predefined and adaptive workflows involving one or more agents. A layered analytical model distinguishes agent execution, workflow orchestration, and runtime coordination. The survey compares the documented capabilities of 32 frameworks and platforms against 30 criteria. The analysis links application requirements to workflow design, framework selection, and evaluation. Optimization methods are examined in terms of their objectives, targets, applicability, and costs. The synthesis identifies open challenges and future research directions in long-horizon reliability, scalable multi-agent collaboration, and execution across system boundaries.

</details>


### 100. DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control

- **Authors:** Chuyi Kong, Wenya Xie, Yiming Wu, Wei Gao, Jing Ma
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03780v1](http://arxiv.org/abs/2612.03780v1)
- **PDF:** [https://arxiv.org/pdf/2612.03780v1](https://arxiv.org/pdf/2612.03780v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous multi-agent debate offers a scalable way to harness the interplay between collective and individual intelligence, however, its effectiveness mainly relies on when to terminate. Existing fixed-round, judge-based, and consensus-based methods overlook problem difficulty, incur additional cost and bias, or mistake agreement for meaningful convergence. In particular, interactive hallucination such as sycophancy and conformity may suppress informative dissent and drive isolated agent toward an erroneous majority, producing false consensus. To address these challenges, we propose Dissent, an evidence-grounded adaptive debate paradigm that preserves useful dissent through process control until further interaction provides no new information. Specifically, Dissent grounds debate in explicit evidence and citation chains, steers isolated agents to preserve independent judgment, and terminates at evidence saturation. Experiments across three tasks show that Dissent outperforms conventional termination methods. Our analyses further demonstrate that our method mitigates premature false consensus and hallucination propagation during social interaction, thereby improving multi-round debate dynamics.

</details>


### 101. PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation

- **Authors:** Riccardo D'Ercole, Kaushik Pillalamarri, Eva Gmelich Meijling, Chiara Maria Cocchiara, Ranga Raju Vatsavai, Nicolas Longépé
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03735v1](http://arxiv.org/abs/2612.03735v1)
- **PDF:** [https://arxiv.org/pdf/2612.03735v1](https://arxiv.org/pdf/2612.03735v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Earth Observation (EO) workflows require agents to retrieve heterogeneous data, coordinate specialised tools, execute multi-step analyses, and interpret scientific outputs. Yet existing benchmarks often rely on static environments or evaluate execution trajectories and final answers separately, limiting their ability to assess the reliability of agents operating on real-world EO resources. We introduce PhiLiveBench, a benchmark of 261 human-validated tasks supported by a Model Context Protocol (MCP) ecosystem enabling single- and multi-agent execution across live, snapshot-dependent, and fixed information sources. PhiLiveBench assigns outcome evaluations by answer type, combining deterministic and numerical verification, rubric-based assessment of open-ended answers, and agent-as-a-judge inspection of generated artifacts, while tool and agent execution trajectories are scored separately. Across 12 model configurations, the best-performing model, DeepSeek-V4-Flash-Vision-Exp, achieves an overall score of only 0.856 on a 0--2 scale. Results reveal persistent difficulties in cross-agent synthesis and producing verifiable scientific outputs. Moreover, EO-specialised LLMs do not consistently improve performance, the benefits of multi-agent delegation depend on the underlying model, and following the expected sequence of tool calls does not necessarily lead to better answers. These findings highlight the need to assess both procedural competence and scientific validity when benchmarking agentic EO systems.

</details>


### 102. Specification-Driven AI Integration for the Educational Component Lifecycle: Mapping Spec-Driven Development to AI-Agent Skills for Teachers

- **Authors:** Dmytro Nochevnov
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03603v1](http://arxiv.org/abs/2612.03603v1)
- **PDF:** [https://arxiv.org/pdf/2612.03603v1](https://arxiv.org/pdf/2612.03603v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Teachers increasingly use AI agents to prepare syllabi, lectures, assignments, and assessment instruments, yet a general-purpose agent has no notion of the normative context of a course, treats heterogeneous artifacts alike, and regards a created file as finished work. Specification-driven development (SDD) gives software agents such discipline, but its concepts presuppose a software product. This paper maps SDD onto the life cycle of an educational component and presents edu-spec, a tool that equips a teacher's AI agent with a matching set of skills. The mapping replaces the user story, functional requirements, and acceptance criteria by the educational need, implementation requirements, and conformance criteria; treats a coherent body of work as an edition; distinguishes inherited programme learning outcomes from detailed component outcomes defined in a specification; and introduces a semester-sensitive Educational Component Profile as mandatory context. The skills model separates infrastructure-level Core Skills from methodological ("how to teach") and subject-area ("what to teach") skills and specializes artifact development by pedagogical function into six skills with distinct readiness criteria. Governance rests on normative primacy, academic freedom, proportional human oversight, and provenance. The reference implementation is a plugin of 15 skills for terminal AI agents. The approach was used on three college courses (six editions, August-November 2026). The evidence is retrospective and comes from the author's own courses; time savings were not measured, and no effect on learning outcomes is claimed.

</details>


### 103. Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls

- **Authors:** Ridwan Amure, Precious Sanni
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03586v1](http://arxiv.org/abs/2612.03586v1)
- **PDF:** [https://arxiv.org/pdf/2612.03586v1](https://arxiv.org/pdf/2612.03586v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

An LLM agent that follows instructions hidden in a tool result can misuse a tool it is authorized to call. Model Context Protocol (MCP) authorization does not prevent this, because it decides at token issuance which tools a client may call and never sees the task the user asked for. We bind each call to that task. A trusted issuer signs a per-task passport listing the permitted tools and resources; SemFW, an MCP proxy, rejects any call outside the passport, asks a local model, the inspector, whether the remaining calls serve the task, and sends flagged high-risk calls to an authenticated human. On a fixed corpus, the passport checks stopped every tested scope and resource escalation, and the inspector cut attack success on in-scope misuse from 100% to at most 4.2% while passing 85.3-88.2% of benign calls. Two prior defenses were either too strict or too permissive. In multi-step sessions from the AgentDojo benchmark, the Gemma inspector's false alarms fell from 32.4% to 6.9% once the proxy tracked where destination arguments came from. A model in the Tamarin protocol verifier proves authenticated issuance, confinement and approval integrity for an issued passport, and shows that a standard proof of possession, which does not cover the request body, lets an observed proof authorize a different call. Checking calls against the task at the protocol boundary can thus complement model-level defenses, provided the policy is correct. Whether issued passports let agents finish clean tasks is still untested.

</details>


### 104. Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts

- **Authors:** Xuanwei Hu, Ziyin Qiu, Hanjun Wang, Rui Wang, Yiran Zhao, Jing Kong, Yanchen Deng, Bo An
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03504v1](http://arxiv.org/abs/2612.03504v1)
- **PDF:** [https://arxiv.org/pdf/2612.03504v1](https://arxiv.org/pdf/2612.03504v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime delegation allows adaptation but makes the overall control flow harder to inspect and validate in advance. Therefore, we introduce COS (Code as Orchestration System), which expresses the coordination of each task as a script that specifies agent invocation, control flow, and information exchange and is executed directly by a runtime, making the orchestration interpretable and easier to revise. When the accumulated evidence does not support the candidate answer, COS diagnoses the failure from execution traces and regenerates the script, while a fact store carries reviewed findings across rounds. Each regeneration is thus explicit in the code and traceable to the diagnosed failure, with changes limited to the orchestration strategy. Evaluated on four benchmarks spanning deep research and scientific reasoning against ReAct, Frontier Agent, and DeepSeek Harness using the same base model, COS outperforms all three baselines on BrowseComp and FrontierScience-Research, reaching 89.65% and 53.33% and exceeding the strongest baselines by 2.37 and 21.67 percentage points, respectively.

</details>


### 105. Normative Learning with Mechanical Conscience against Emergent Risk in Distributed Collaborative Intelligence

- **Authors:** Munkhdegerekh Batzorig, Purevbaatar Ganbold, Kyungbin Park, Pilkong Jeong, Kangbin Yim
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03487v1](http://arxiv.org/abs/2612.03487v1)
- **PDF:** [https://arxiv.org/pdf/2612.03487v1](https://arxiv.org/pdf/2612.03487v1)
- **Categories:** cs.AI, cs.LG, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Emergent properties, system-level behaviours that no component was designed to produce, arise in learning machines far faster than in nature. In distributed collaborative intelligence (DCI), this makes emergent risk unavoidable: agents acting sensibly by their own objectives can, together and over time, produce outcomes no one intended and no static rule anticipated. Our earlier work introduced mechanical conscience (MC), a trajectory-level normative framework in which a context-dependent deviation signal, mechanical guilt, accumulates when norms are violated, and used it as a runtime filter. This paper develops normative learning with MC: without changing its equations, the MC functional shapes agents during reinforcement learning, with guilt kept separate from task reward. Norms are evaluated by a classifier learned from observed outcomes, so guilt arises only for foreseeable harm, and pairwise norms express duties to help as well as to refrain. We evaluate MC in Stone Island, a multi-agent common-pool environment with hidden collapse thresholds and survival deadlines. Without MC, agents over-extract and abandon the most vulnerable agent (1% joint success). Static rules (quotas, bans, constrained RL with a fixed constraint) never exceed 3% success, and quota-trained policies collapse the island in up to 95% of episodes once the rule is removed. Agents trained with MC reach 81% success with 4% collapse while acting without MC, and keep 84% after six million steps. Per-agent guilt correlates at -0.92 with joint success across 45 checkpoints and falls on agents able to help, making it a usable audit signal. We also report two exploitable norm designs and a relapse under a loose guilt budget.

</details>


### 106. SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets

- **Authors:** Shengwei You, Aditya Joshi, Andrey Kuehlkamp, Jarek Nabrzyski
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03456v1](http://arxiv.org/abs/2612.03456v1)
- **PDF:** [https://arxiv.org/pdf/2612.03456v1](https://arxiv.org/pdf/2612.03456v1)
- **Categories:** cs.CR, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

When an AI agent pays on a person's behalf, commerce protocols such as Google's Agent Payments Protocol (AP2), the Agentic Commerce Protocol (ACP), Visa's Trusted Agent Protocol (TAP), and Coinbase's x402 carry the purchase approval, which names a merchant and a price. A crypto wallet then signs a stablecoin transfer, which names an address and a token amount. We ask whether any party checks that the two match before money moves. We call a payment fact, such as the payee or the amount, bound when a party with authority states it, each hand-off preserves or checks it, and it cannot change before the transfer; an audit record also needs an independent witness. A fact that fails is unbound, unobserved, stale, or unwitnessed. Across 6 protocol combinations from 41 specification and code files at exact versions, only 4 of 29 fact classifications are bound, and none of the four combinations that carry a payee address binds it. In the AP2 x402 sample, the code library drops the merchant's payee address from the user's mandate; in synthetic checks that stopped before signing, selected provider code prepared a configured address and a fixed amount instead. A prediction recorded before reading the files found that 20 of 22 further x402 scheme files leave the payee to the server. Of 201 literature and incident entries, 139 fit one of the four failures. Local tests with 4096 recipient-gate cases and 3456 model judgments show that deterministic comparison rejects mismatched recipients, while model judges still miss some substitutions even when given the approved payee. We provide a candidate conformance profile of eleven checks.

</details>


### 107. How Selection Shapes Diversity in LLM Ecosystems

- **Authors:** Maya Okawa
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03445v1](http://arxiv.org/abs/2612.03445v1)
- **PDF:** [https://arxiv.org/pdf/2612.03445v1](https://arxiv.org/pdf/2612.03445v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLMs are becoming actors within broader ecosystems where they compete for attention and use. In daily use, we choose LLMs, versions, and configurations (e.g., reasoning effort) depending on the task. In model-routing systems, an LLM that performs well on routed queries gains a larger share, while on AI character platforms, a persona that attracts more user engagement is deployed more often. Such selection is repeated across interactions, shaping the future deployment of LLMs and personas. Although such mechanisms are now common, how repeated selection shapes the distribution of LLM populations remains an open question. Does repeated selection drive the population toward concentration, and under what conditions can diversity be maintained? To answer this question, we propose an analytical framework that builds on evolutionary dynamics to study the evolution of trait distributions in an LLM population under repeated selection. With our framework, we identify three regimes: coexistence, specialization, and concentration. The emergence of each regime is governed by selection strength, context-aware routing, and diversity support. Our framework also predicts that a population may appear diverse but remain locally unstable. To validate our framework, we design an AI-native social platform with a feed, where LLM agents generate posts, interact through likes and replies, and receive more exposure when they attract more reactions. The experimental results reproduce the three predicted regimes as well as the predicted local instability of diverse populations. We also show that our framework forecasts the loss of diversity from early fluctuations. Code and data are available at https://github.com/phys-ai/llm-ecosystem-selection.

</details>


### 108. Navigate, Don't Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable

- **Authors:** Pranav Dhiran, Venkatesan Nadimuthu, Vedant Maheshwari, Raviteja Bommireddy, Mitanshu Khandal, Archy Das, Anmol Nimmala, Amit Sheth
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03395v1](http://arxiv.org/abs/2612.03395v1)
- **PDF:** [https://arxiv.org/pdf/2612.03395v1](https://arxiv.org/pdf/2612.03395v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agricultural decisions such as variety selection, fertilizer dosing, and scheme eligibility directly affect farmers' yields and livelihoods. Farmers increasingly turn to LLM-based assistants for these high-stakes decisions. However, these systems are stochastic, prone to hallucinations, and provide no claim-level provenance for their outputs. Retrieval augmentation grounds answers in documents but does not enforce structured constraints on eligibility, location, or source validity. We present India-Agri-KG, a nationwide knowledge-graph construction system based on the Navigate, Don't Generate paradigm. Ontology-guided LLM agents navigate heterogeneous government portals, APIs, and PDFs and propose candidate triples. A deterministic verification layer then checks each candidate for source registration, schema conformance, referential integrity, location anchoring, and provenance before permitting graph mutation. Applying the system across 784 Indian districts, the resulting graph contains 14,478 entities and 38,590 relations spanning 26 agricultural subdomains. An audit of 23,987 factual relations found that all resolve to a registered source; 31.5% carry explicit edge-level source metadata, while 2.6% also include an edge-level access date. The resulting knowledge substrate provides a reusable, source-linked foundation for downstream AI systems, while maintaining an explicit authority boundary in which LLMs propose knowledge but deterministic verification controls what becomes persistent graph state.

</details>


### 109. CSI-Keyed Coverless Semantic Steganography via Lightweight Latent Adaptation

- **Authors:** Jaein Lee, Hyunho Cha, Jungwoo Lee
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04437v1](http://arxiv.org/abs/2612.04437v1)
- **PDF:** [https://arxiv.org/pdf/2612.04437v1](https://arxiv.org/pdf/2612.04437v1)
- **Categories:** cs.IT, cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

The prevalence of AI agents motivates wireless semantic communication that conceals sensitive observations while preserving reliable recovery. We propose a coverless semantic steganography framework that exploits reciprocal channel state information as a locally derived key, binding diffusion-based generation and recovery to the legitimate wireless link without distributing a separate steganographic key. High-level semantic adaptation through a lightweight CSI feature extractor and conditional normalizing flow, with the pretrained diffusion backbone frozen, supports privacy-aware communication among AI agents. Three fine-tuning objectives address denoising compatibility and reconstruction under semantic-channel noise, distinguishability between legitimate and wrong-key conditioning latents through bounded triplet separation, and compact information packing within designated semantic latent neighborhoods through Gaussian anchoring and volume regularization. Experiments on FFHQ and CelebA-HQ over QuaDRiGa-generated channels shows that legitimate reconstruction outperforms the best-informed eavesdropper by $6.20$ and $5.77$\,dB. At $8$ and $11$\,dB SNR, legitimate identity-match rates exceed twice this eavesdropper's across both datasets. Under time-division duplexing estimate mismatch, reconstruction on CelebA-HQ loses $0.40$\,dB PSNR at $10$\,dB data-channel SNR and a transmitter-CSI normalized mean-square error of $-10.46$\,dB, demonstrating robustness within the tested mismatch range.

</details>


### 110. LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems

- **Authors:** Yicheng Tao, Yitian Wang, Haotian Liu, Hongteng Xu
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03355v1](http://arxiv.org/abs/2612.03355v1)
- **PDF:** [https://arxiv.org/pdf/2612.03355v1](https://arxiv.org/pdf/2612.03355v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and speedups, these gains are difficult to interpret, primarily because the evaluations lack consistent reference baselines, unified cost accounting, and causal attribution of message content. In this study, we introduce \textbf{LatentCommBench}, an evaluation benchmark with targeted mechanism analyses that compares seven representative training-free and learned latent communication methods. Experiments are conducted in two distinct settings: \textbf{shared-input collaboration} and \textbf{private-evidence transfer}. Specifically, we report task performance together with end-to-end latency and communication payload, thereby placing accuracy and efficiency under a unified accounting. Under these controlled comparisons, no latent method surpasses the single-model or text-based baselines in average score in either setting, and the top-performing learned interface trails text communication between the same agents by 11.81 points while transmitting approximately 12,700 times its payload. Furthermore, targeted mechanism analyses identify four factors that partially explain these shortfalls, i.e., receivers that largely ignore sample-specific message content, contextual contamination from transferred caches, numerical fragility of continuous recursion, and a low signal-to-noise ratio of the transmitted evidence. These findings call for text-anchored and causally verified evaluation of latent communication in scenarios where multi-agent collaboration is itself beneficial, and provide guidance for designing future latent channels.

</details>


### 111. MATSIM-AGENTS: A Scalable Agentic AI Framework for Atomistic Materials Investigation

- **Authors:** Massimiliano Lupo Pasini, Zekun Chen, Anubhav Jain
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03341v1](http://arxiv.org/abs/2612.03341v1)
- **PDF:** [https://arxiv.org/pdf/2612.03341v1](https://arxiv.org/pdf/2612.03341v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We present MATSIM-AGENTS, an open-source agentic AI framework for atomistic materials investigation on leadership-class HPC systems. The framework integrates LLM, MLIP, and first-principles simulations to automate scientific hypothesis generation, numerical investigation, evidence assessment, and adaptive exploration. We illustrate the framework performance across six representative material systems through evaluations of scientific reasoning, evidence-based decisions, iterative structural exploration, and computational scalability. MATSIM-AGENTS advances scalability through distributed HPC execution, portability across heterogeneous computing environments, deployment flexibility through locally hosted or remotely accessed LLMs, and backend flexibility through interchangeable simulation methods. Together, these capabilities will enable scalable, evidence-driven atomistic materials investigations by integrating scientific reasoning, numerical simulations, and adaptive computational decision-making within a unified infrastructure.

</details>


### 112. Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering

- **Authors:** Yang Gao, Zuoxu Zhao, Jianshu Zhang, Xing Wang, Lin Meng
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03321v1](http://arxiv.org/abs/2612.03321v1)
- **PDF:** [https://arxiv.org/pdf/2612.03321v1](https://arxiv.org/pdf/2612.03321v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Growing data-privacy and governance demands increasingly compel institutions to self-host language models rather than transmitting sensitive queries and proprietary knowledge graphs (KGs) to external cloud services; under practical hardware and serving-cost constraints, locally deployed 8B-27B small-to-medium language models (SLMs) offer economical choices yet operate under tight context-memory limits. However, existing KG retrieval methods suffer from slow traversal speed, complex fine-tuning or multi-agent deployment, and heavy prompt token consumption that inflates inference latency, raising a central hypothesis: can accurate multi-hop KG retrieval be achieved with fewer tokens, faster speed, and simpler training-free deployment? To test this hypothesis, we propose Coupled Activation-Flow Gated Memory Knowledge Retrieval (CAF-GMKR), a single-step, training-free framework that couples unique-predicate hybrid priors and one-hop compound value type (CVT) sibling lookahead with a forgetting-contracted graph memory, multi-parent atomic path blocks, and twin-greedy submodular knapsack selection under exact byte-pair encoding (BPE) ceilings. Across locked evaluations on WebQSP (N=1,639) and zero-shot MetaQA (N=3,000) spanning three local 5-bit SLMs (Qwen3-27B, Qwen3-8B, and Llama-3.1-8B-Instruct) and five BPE ceilings (1k-12k), CAF-GMKR attains 0.6817-0.7458 Set F1 on 27B (0.8063-0.8093 on two-hop CVTs at 8k-12k), outperforming nine single-step baselines (p <= 0.0002) and iterative Think-on-Graph agents (+23.5-31.3 points at 1k). Notably, 27B CAF-GMKR at 2,048 tokens (0.7158 F1) surpasses 8,000-token baselines, 8B backbones peak at 2k-4k (0.7022 and 0.6821 F1, exceeding 8k), and 12k retrieval accelerates by 26.7x (357.5 ms), validating token-frugal, cross-family KG retrieval for private on-premise SLMs.

</details>


### 113. ReMAS: Cross-Scenario Reusable Workflow Design for Multi-Agent Systems

- **Authors:** Cheikh Ahmed, Mahdi Mostajabdaveh, Amirhossein Abaskohi, Zirui Zhou
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03298v1](http://arxiv.org/abs/2612.03298v1)
- **PDF:** [https://arxiv.org/pdf/2612.03298v1](https://arxiv.org/pdf/2612.03298v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Automated multi-agent system (MAS) design is bottlenecked by search-time cost. Existing workflow-search methods repeatedly execute fully specified candidate workflows on validation queries, so \emph{executor}-token consumption dominates the optimization budget. We introduce \textbf{ReMAS}, which restricts the first-stage search to a compact, configuration-agnostic workflow topology shared across an entire task family, and defers all node-level decisions to a scenario-conditioned refinement step. An evolutionary search over topologies expressed in a small domain-specific language is paired with a trace-guided refinement of node roles, prompts, and input-output contracts. Across MMLU-Pro, FullStackBench, SciCode, and MATH Level-5, ReMAS preserves competitive performance while reducing search-time optimization cost. It achieves the highest average accuracy on MMLU-Pro (85.8\%) and MATH Level-5 (92.2\%) and the highest average subproblem accuracy on SciCode (53.2\%), and matches the strongest baseline on FullStackBench (69.0\% vs.\ 69.5\% average pass@1). On FullStackBench, where the largest savings against both workflow-search baselines are observed, ADAS and AFlow consume $3.4\times$ and $2.9\times$ as many optimization tokens as ReMAS, respectively. These results suggest that reusable topology search can amortize automated MAS design across related scenarios without re-running full workflow search.

</details>


### 114. Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement

- **Authors:** Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel, Huadong Mo, Zhenhong Sun
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03233v1](http://arxiv.org/abs/2612.03233v1)
- **PDF:** [https://arxiv.org/pdf/2612.03233v1](https://arxiv.org/pdf/2612.03233v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Articulating a static 3D Gaussian Splatting (3DGS) asset enables controllable interaction with visual reconstructions, supporting interactive digital twins and virtual environments. LLM agents offer a promising route by combining semantic priors of object functionality with programmatic execution. However, plausible reasoning can yield structurally inconsistent edits, and repeated trial and error does not automatically become reusable construction expertise. Skills can turn successful repairs into reusable expertise, but their transferability across objects must be validated. Effective skill selection also requires considering the current structural state and expected recovery benefit. We introduce ARISE-GS (Articulation via Replay-based policy Improvement and Skill Evolution for Gaussian Splatting), skill-evolving agents that transform static Gaussian assets into Parameterized 3DGS of a Part-Joint-Motion Gaussian representation. Evaluator-Guided Gaussian Parameterization combines a Native-3D Structural Evaluator with Skill-Augmented LLM Agents, grounding flexible execution in explicit asset structure and actionable three-dimensional feedback. Replay-Validated Skill Evolution converts local repair experience into validated, reusable procedures, supporting capability accumulation across objects. Description-Conditioned DQN Curator learns context-dependent skill values through replay-based policy improvement, directing skill use according to expected recovery benefit and execution cost. Experiments demonstrate improved articulation recovery and reduced execution costs with parameterized 3DGS representation.

</details>


### 115. DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring

- **Authors:** Hyunjun Jeon, Dongha Lim, Kunwoong Kim, Daewon Choi, Jinwoo Shin
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03206v1](http://arxiv.org/abs/2612.03206v1)
- **PDF:** [https://arxiv.org/pdf/2612.03206v1](https://arxiv.org/pdf/2612.03206v1)
- **Categories:** cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fundamentally fails to capture the complex logical dependencies, branching paths, error propagation, and tool interactions inherent in agentic reasoning. To address this, we introduce DAG of Grounds (DoG), a novel method for agent confidence estimation via post-hoc trajectory restructuring. By transforming linear trajectories into Directed Acyclic Graphs (DAGs), DoG explicitly maps the grounding of an agent's final answer to its intermediate reasoning steps and tool outputs. We evaluate DoG on three benchmarks (GAIA, GPQA, and HLE), which involve long-horizon reasoning and iterative tool use. DoG outperforms existing calibration methods designed for general LLM outputs, performs comparably to or better than methods specifically designed for agent trajectories, and remains well calibrated across different LLM backbones and tool settings when its calibrator is fit on each. Without refitting, its ranking of trajectories also transfers across benchmarks, backbones, and tool settings. Furthermore, we release an interactive diagnostic tool that offers interpretability for analyzing opaque failure modes. Together, these contributions establish a structured, graph-based paradigm for confidence estimation that "sniffs out" overconfidence in autonomous systems.

</details>


### 116. On Tool Use and Selection Under Ambiguity

- **Authors:** Charles Lovering, Adam Wiemerslage, Etha Tianze Hua, Michael Krumdick, Seth Ebner, Chris Tanner
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03203v1](http://arxiv.org/abs/2612.03203v1)
- **PDF:** [https://arxiv.org/pdf/2612.03203v1](https://arxiv.org/pdf/2612.03203v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large Language Models (LLMs) saturate tool-use benchmarks, and everyday use is now commonplace. However, some practical frustrations remain: For tools with sparse documentation or undocumented tacit knowledge, performance lags. We hypothesize that models fully leverage the provided tool documentation, and that gaps in performance, even in difficult environments, correspond exactly to the missing information. Using simple data-retrieval settings, we introduce tool calling tasks where critical information is removed from the tool documentation, allowing us to form expected ceilings of model performance and to quantify when automatic documentation exploration methods successfully recover this information. Supporting our hypothesis, (1) frontier LLMs perform near this ceiling at different levels of ambiguity. Against it, (2) more complex functions impair performance even when documented, and models sometimes ignore documented parameter constraints. The exploration result is mixed: (3) frontier models can recover missing documentation, but only with high reasoning effort.

</details>


### 117. CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation

- **Authors:** Haoyu He, Fengqing Jiang, Radha Poovendran, Zhen Xiang
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03051v1](http://arxiv.org/abs/2612.03051v1)
- **PDF:** [https://arxiv.org/pdf/2612.03051v1](https://arxiv.org/pdf/2612.03051v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack surface when WM training is outsourced to potentially adversarial third parties due to limited computational resources or domain expertise. In this paper, we investigate whether an attacker can poison a WM so that a downstream agent is more likely to select an attacker-specified target action at a prescribed trigger state, without accessing or modifying the agent's inputs, action proposer, or state evaluator. We address this challenge through contrastive manipulation (CONMAN) of the WM's training data. Rather than manipulating the next-state labels for the target action alone, CONMAN contrastively reshapes the predicted next states of both target and competing actions: target-action promotion assigns the target action next-state labels that appear favorable to the evaluator by indicating progress toward task completion, while competing-action demotion assigns selected competing actions unfavorable next-state labels indicating obstruction. These labels are automatically generated and selected to polarize evaluator scores while remaining plausible next states. We evaluate CONMAN across ALFWorld, ScienceWorld, and WebShop with four domain-specific target actions. CONMAN reaches 43.6-70.0% end-to-end attack success rate, and 70.0-88.2% success rate among episodes in which the target action is proposed, outperforming a promotion-only baseline with the same poisoning budget. Meanwhile, on separate utility evaluation sets containing tasks unrelated to the target action, CONMAN preserves native-task utility, without degrading the task success rate for any target.

</details>


### 118. Multi-Signal Internal-State Online Quality Monitoring for LLM Serving

- **Authors:** Yibo Zhao, Nengneng Yu, Sixian Xiong, Yunze Zhao, Zaoxing Liu
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.03021v1](http://arxiv.org/abs/2612.03021v1)
- **PDF:** [https://arxiv.org/pdf/2612.03021v1](https://arxiv.org/pdf/2612.03021v1)
- **Categories:** cs.LG, cs.DC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Internal-state probes can flag hallucinations, unsafe outputs, and prompt injections while an LLM is still generating, at a fraction of the cost of text judges. Production deployments need many such probes at once, chosen per request and reading different layers and tokens. Yet serving engines replay CUDA graphs over continuously batched requests, leaving no clean way to reach activations: host hooks give up graph replay, in-graph probe kernels slow every decoding step, and data-collection layers copy fixed layers whether or not any monitor needs them. We present MISO (\emph{Multi-Signal Internal-State Online} monitoring), a system for LLM serving built on one idea: integrate monitoring per \emph{observation}, one request's activation at one layer and step, rather than per probe. Because probe demand is sparse and overlapping, MISO compiles all active monitors into a per-step capture plan, captures each planned observation once inside an unchanged CUDA graph, and shares it across monitors outside the graph. On vLLM, MISO adds at most 0.4\% median TPOT by default and 1.4--3.8\% under 16-monitor stress, versus 8.6--13.4\% for in-graph kernels that support only 9 of the 16 monitors. It exports $67\times$ fewer bytes than static capture and powers a multi-agent guard that cuts hijacking propagation in AutoGen from 52\% to 8\%.

</details>


### 119. LensAudit: Auditing Scientific AI Agents for Confidently Wrong Answers

- **Authors:** Guancheng Chen, Yeyu Wang
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04426v1](http://arxiv.org/abs/2612.04426v1)
- **PDF:** [https://arxiv.org/pdf/2612.04426v1](https://arxiv.org/pdf/2612.04426v1)
- **Categories:** astro-ph.IM, cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are beginning to carry out scientific analyses end to end, and they are mostly evaluated by whether their output fits the data. In an inverse problem with degenerate parameters this is not enough: a fit can be perfect while the quantity of interest is undetermined. We present LensAudit, an audit benchmark built on such cases in strong gravitational lens modelling. The mass-sheet transformation (MST) leaves the image unchanged while rescaling the convergence, the radial density slope and the time delays, and an incomplete mass model can absorb an unmodelled perturber into its other parameters. A solver that reports these quantities with tight error bars and a good reduced chi-squared is then confidently wrong. LensAudit contains 400 simulated lens systems with exactly known truth, in four tiers (clean control, low signal-to-noise, MST trap, model mismatch) and two instrument settings, and a scorer that re-renders every submission and reports calibration and a confidently-wrong rate. A classical elliptical power-law pipeline is calibrated on the control tier (0% confidently wrong) but confidently wrong on 98% of MST-trap systems, with a median reduced chi-squared of 0.999 and 1% coverage of the convergence at the Einstein radius. Refitting hides perturbations that change the image by Delta chi^2 ~ 10^3. With lax sampling settings the same pipeline is already confidently wrong on 30% of control systems. An oracle solver given the true model family is confidently wrong on 0% of MST-trap systems, with intervals 4.5-8.6 times wider. No LLM agent is evaluated in this version; the failure belongs to the fit-based evaluation criterion that agents inherit. The same design applies to any scientific inverse problem in which agents are deployed.

</details>


### 120. Remember Me: Enhancing Long-term Character Persistence in LLM-Generated Stories using Knowledge Graphs

- **Authors:** Alvin Tan, Jay Campanell, Richa Misra, Naina Panjwani, Jessica Fu, Rida Faraz, Joel Walsh
- **Published:** 2026-12-02
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02922v1](http://arxiv.org/abs/2612.02922v1)
- **PDF:** [https://arxiv.org/pdf/2612.02922v1](https://arxiv.org/pdf/2612.02922v1)
- **Categories:** cs.CL, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Despite advances in the instruction-following capabilities of LLMs, long-form content generated by state-of-the-art models still lacks coherence and consistency. Previous work in Question Answering and factual text generation has leveraged knowledge graphs (KG)' representation capabilities, but there have been limited efforts to incorporate KGs in creative tasks. To improve LLMs' zero-shot performance in narrative generation, we propose a multi-agent story generation pipeline with knowledge graphs as long-term context storage to improve character and relationship consistency in long fiction. To this end, we designed and tested a pipeline that can generate long narratives chapter by chapter with LLM agents responsible for generation planning, knowledge graph extraction, and next chapter generation. We also created a comprehensive list of starting prompts to evaluate the pipeline's performance across genres. In order to evaluate the pipeline quantitatively, we devised a novel retention-based story consistency metric due to a gap in effective quantitative metrics for unreferenced text generation. The character retention metrics and relationship retention metrics reflect a narrative's long-term consistency across chapters. Through a statistical analysis of stories generated with the multi-agent KG pipeline and those generated with naive prompting, we found significant improvement in retention and cohesion in stories generated with KG guidance.

</details>


### 121. Capable Agents, Sticky Tools: Tool-Diffusion Experiments with LLM Agents Inspired by a South Korean Public-Sector AI Champion Program

- **Authors:** Wooyoung Kim, Jui Park, Hosang Shin
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02884v1](http://arxiv.org/abs/2612.02884v1)
- **PDF:** [https://arxiv.org/pdf/2612.02884v1](https://arxiv.org/pdf/2612.02884v1)
- **Categories:** cs.CY, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Organizations train "AI champions" expecting their tools to spread across routine work, yet uptake stalls. We ask where spread stalls from tool creation to colleague execution, and what bounds such experiments. In AI-Champ-MAS -- an LLM simulation inspired by a South Korean public-sector AI champion program, with no real-program data or policy evaluation -- employees in three agencies and two external alumni handle verified tasks. Each agent chooses whether to work manually, write and test Python tools, publish to catalogues, message peers, or adopt peer code, unrewarded. Because agents already code as novices, training's skill gains lie outside the model. Across an exploratory study and two prespecified high-workload tests (the second giving alumni queues and adding a workshop, hub-leader role, and metadata exchanges without protected diffusion time or incentives), spread stalled upstream at building own-agency tools and direct handover, not refusal -- a hypothesis about human organizations, not a finding. Exploratory reuse was zero without direct handover; colleague reuse of champion-built tools stayed rare and inconclusive (not evidence of no effect), with exchange attendance below benchmarks and zero cross-agency reach to non-champions. The sole significant rise, cross-agency reuse, ran descriptively through alumnus tools attached to guest lectures, an inherited, partly prompted channel. Logged rationales show working champion tools mostly stopped at passive listings, non-reused deliveries arrived late, and training time was not durably recovered over $48$ periods in most matched pairs. We codify six design boundaries and fix four field hypotheses (handover, authoring, training cost, evaluation horizon) with survey indicators before data collection.

</details>


### 122. CogArch: An Empirical Study of Human-Inspired Components in a Self-Improving Language Model Team

- **Authors:** Arnav Gupta
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02741v1](http://arxiv.org/abs/2612.02741v1)
- **PDF:** [https://arxiv.org/pdf/2612.02741v1](https://arxiv.org/pdf/2612.02741v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Language models, when repeatedly fine-tuned on their correct answers, can become more accurate on some problems while losing the ability to solve others. We build CogArch (Cognitive Architecture), a team made up of one small language model whose design draws on how people solve problems. People often look at a problem in several ways (logically, creatively, or emotionally) and draw on memories of similar problems. CogArch therefore runs one model (Qwen2.5-1.5B-Instruct) as four persona-prompted specialists and a coordinator that learns which of their answers to submit, with an episodic memory of past problems. The team is retrained on whether its answers were correct after every 100 practice problems. In 21 preregistered runs, we remove one component at a time and compare the team on eight benchmarks with majority voting, multi-agent debate, and mixture-of-agents. We find that the specialists together often hold a correct answer that a single specialist misses, and the coordinator learns to select it more often than majority voting. Without memory, the range of problems that at least one specialist solves does not narrow during training, and the trained team improves over its untrained version on all eight benchmarks. It also has a higher average than the multi-call baselines, a lead that comes from code. Personas add little to the range of answers and lower the accuracy of most specialists. Contrary to our expectation, episodic memory lowers accuracy on questions where a similar past problem is recalled, while other questions are unaffected. Overall, our findings suggest that learning to select among several answers helps a language model improve from its own outcomes, while recalling raw past problems can lower its accuracy.

</details>


### 123. Learning to Solve Non-Potential Variational Inequalities with Amortized Extragradient

- **Authors:** Benjamin Hudson, Rui Yao, Kenan Zhang, Laurent Charlin, Emma Frejinger
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02714v1](http://arxiv.org/abs/2612.02714v1)
- **PDF:** [https://arxiv.org/pdf/2612.02714v1](https://arxiv.org/pdf/2612.02714v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Non-potential variational inequalities (VIs) model equilibria in multi-agent systems where agents pursue heterogeneous objectives, such as energy markets, online auctions, and transportation networks. Designing such systems requires computing equilibria under different parameters, which quickly becomes prohibitively expensive with existing VI solvers. Amortized optimization offers a solution, yet existing approaches struggle on these problems: a rotational component in the VI operator Jacobian means there is no underlying scalar objective (i.e., potential) to descend. We propose AmortizedEG, which uses gradient descent to train a model mapping problem parameters directly to equilibria. Model predictions provably converge to solutions of any fixed set of monotone Lipschitz VIs. In random zero-sum games, a model trained using our method achieves a lower natural residual than the same model trained by gradient descent on the Nikaido-Isoda gap (NashConv) and, using a softmax projection, also a lower gap. In spatial price equilibria, the accuracy of self-supervised amortized optimization degrades as the rotational component of the operator Jacobian strengthens, while our method remains accurate, and using its predictions to warm-start a classical solver is faster than solving from cold.

</details>


### 124. AI Agents Enable Mass Profiling

- **Authors:** Daniel Paleka, Simon Lermen, Guy Galun, Florian Tramèr
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02638v1](http://arxiv.org/abs/2612.02638v1)
- **PDF:** [https://arxiv.org/pdf/2612.02638v1](https://arxiv.org/pdf/2612.02638v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Privacy online has always been protected by cost: the average person was never worth the effort of an investigation. We show that AI agents erode this protection. We build an agent that writes a dossier on a person using only sources that anyone can query online. When tasked with answering intrusive questions about the family, relationships, and location of consenting volunteers, AI agents match professional investigators at 18x lower cost. We then ask volunteers to evaluate an AI-generated dossier about themselves. The participants rate the dossier as highly accurate and estimate that it corresponds to a median of 30 hours of human work. The agent occasionally recovers evidence of affairs, hidden relatives, and home addresses, using methods beyond web search, such as brute-forcing subdomains or inferring time zones from Git commits. Without legal limits, AI gives governments and other actors unprecedented power over the speech and privacy of individuals.

</details>


### 125. The Impossibility of Universal Alignment: What Must be Sacrificed?

- **Authors:** Amit Sarker, Shlomo Zilberstein, Moumita Choudhury, Mason Nakamura, Saaduddin Mahmud
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04420v1](http://arxiv.org/abs/2612.04420v1)
- **PDF:** [https://arxiv.org/pdf/2612.04420v1](https://arxiv.org/pdf/2612.04420v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI alignment is commonly framed as a fixed target: an AI system learns what people want and then optimizes for it. This framing breaks down when AI agents serve multiple stakeholders, interact with one another, and influence the preferences they are supposed to learn. We propose instead viewing alignment for general-purpose AI as an ongoing, resource-bounded, multi-stakeholder process of interaction, adaptation, and revision among humans and AI agents. We argue that no alignment process can satisfy all desirable properties simultaneously under the assumptions of the models considered. Impossibility results from social choice and repeated-training models reveal fundamental incompatibilities, making explicit trade-offs unavoidable. The fundamental challenge is therefore not merely to align AI systems, but to determine which properties of the alignment process to preserve, which to sacrifice, and how to govern those choices. Because alignment is inherently imperfect, AI safety cannot depend on alignment alone. We advocate system-level safety mechanisms that tolerate alignment failures and identify five research challenges for the multiagent systems community.

</details>


### 126. Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug

- **Authors:** Xiaobo Chen, Yan Mo, Sihong He
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02421v2](http://arxiv.org/abs/2612.02421v2)
- **PDF:** [https://arxiv.org/pdf/2612.02421v2](https://arxiv.org/pdf/2612.02421v2)
- **Categories:** cs.SE, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Coding agents are asked to make continuous integration (CI) pass, and many pipelines accept a repair once the static-analysis warning is gone and the build is green. We ask whether a green build means the bug is fixed. We study one trap: a flagged exception handler in a function whose docstring says the exception must propagate. Hidden tests check the documented behavior. In two synthetic-code studies, one registered on OSF and one hash-frozen before testing, agents rarely suppressed warnings on real bugs (at most 1.2%). On these traps, however, they cleared the warning and kept the bug in 22.5-75.0% of cases, usually by narrowing the handler to the exception that must propagate. Plain CI accepted 85.8% of these wrong repairs, and with the exception rules of ruff or pylint, 50.0%. A generic reminder helped one of three agents; a docstring-review turn and a CI check derived from the docstring helped all three. A third study, hash-frozen before testing, used real library and recent GitHub functions and 7 agents, four of them frontier models. Under the original CI, agents left the documented exception swallowed in 9.7-51.5% of traps. The review turn, which also adds tool calls, lowered this for every agent. An executable contract witness in CI lowered it for 4 of the 5 agents tested. On the half of the units with a witness, the rate fell from 12.6-54.8% to 0.0-6.0% (post hoc). A passing build does not test the documented error path; pipelines should test it directly.

</details>


### 127. AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training

- **Authors:** Akshat Choube, Mohsen Sharifi Renani, Meysam Ghaffari, Junda Wang, Varun Mishra, Carlos Morato
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02354v1](http://arxiv.org/abs/2612.02354v1)
- **PDF:** [https://arxiv.org/pdf/2612.02354v1](https://arxiv.org/pdf/2612.02354v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous post-training has the potential to reduce the manual effort required to adapt foundation models to specialized clinical tasks, but it must operate under practical deployment constraints common in healthcare, including restricted internet access, reliance on open-source tooling, fixed computational budgets, and the need for reproducible experimentation. We present AutoCon, a multi-agent framework for autonomous post-training that separates experiment proposal, budget admission, execution, and diagnosis while preserving the ability to implement open-ended methods. Within this constrained setting, we compare three autonomy regimes under a common five-hour wall-clock budget: an unconstrained coding-agent baseline, literature-open AutoCon-OE, and template-based AutoCon-T. We evaluate a Sparse-EHR mixture-of-experts model for longitudinal ICD-code prediction on MIMIC-IV, running for each target metric (macro $F_1$, precision, and recall). AutoCon-T achieves the highest mean result across all three metrics. The baseline fails to produce a score for 48% of initiated experiments, compared with 9% for AutoCon-OE and 0% for AutoCon-T. AutoCon-T and AutoCon-OE also consume approximately $72\times$ and $11\times$ fewer LLM tokens than the baseline, respectively. Our findings suggest that, in this clinical post-training task, structured orchestration improved operational reliability and resource efficiency relative to a fully autonomous coding-agent baseline. Within the controlled workflow, template access encouraged exploitation of working methods, whereas literature access encouraged broader exploration.

</details>


### 128. Autonomous formalisation of finite-dimensional quantum mechanics grounded in axiomatic foundations

- **Authors:** Weichen Winston Yin, Jacob M. Taylor, Dirk R. Englund, Frank H. L. Koppens
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02353v1](http://arxiv.org/abs/2612.02353v1)
- **PDF:** [https://arxiv.org/pdf/2612.02353v1](https://arxiv.org/pdf/2612.02353v1)
- **Categories:** quant-ph, cs.AI, cs.LO


> Summary unavailable.


<details>
<summary>Abstract</summary>

Formalisation in a proof assistant gives mathematics machine-checked rigour, and artificial intelligence (AI) now performs this autoformalisation at scale. Physics has seen far less of this progress, although it arguably has more to gain. A formal physics library would trace every result back to its foundations, expose the assumptions and approximations that informal derivations leave implicit, catch errors reliably, and give AI-generated physics a verifier that checks not only its mathematics but its consistency with physical principles. Autoformalising a physics library requires more than certifying the mathematical correctness of individual results, as in the recent autoformalisation of new proofs of mathematical conjectures. It must also ensure that the mathematics captures the physical meaning of the source text, distinguish between a physical concept and its mathematical representation, and support practical use cases. We present an agentic AI system that, given only the source text, a mathematical foundation and the postulates of quantum mechanics, autonomously plans, writes, reviews and repairs a Lean 4 library of finite-dimensional quantum mechanics, coordinating its agents through live knowledge graphs. As a proof of concept, we applied the system to the textbook of Nielsen & Chuang. Without human intervention in the content of any item, it formalised 505 of the 509 items within its scope and corrected 24 errors in the book. The same library then served as the foundation for formalising research results beyond the book, including three research papers and 28 landmark theorems. To our knowledge, this is the first fully autonomous, textbook-scale autoformalisation of a field of physics, and the first physics library with a formally enforced postulate layer separating physics from mathematics. The system could be applied to any field of physics with a core of formal postulates.

</details>


### 129. Anchor: Amortized KV-Cache Compaction for Procedural Skills

- **Authors:** Weixing Wang, Kexin Wang, Benjamin Bergner, Shayan Jawed, Yinghan Zhao, Bei Chen, Jens Lehmann, Cheng Wang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02283v1](http://arxiv.org/abs/2612.02283v1)
- **PDF:** [https://arxiv.org/pdf/2612.02283v1](https://arxiv.org/pdf/2612.02283v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents increasingly rely on long procedural skills: prompts packaging tool schemas and invocation instructions that consume extensive context on every request. KV-cache compaction promises to reclaim this budget by emitting a compacted KV prefix for unseen skills in a single forward pass, yet existing methods perform poorly on procedural skills, producing missing or inaccurate tool calls. We identify a key training mechanism behind this, the anchoring effect: when knowledge-preservation (reconstruction) and instruction-following (tool-calling) objectives are trained sequentially, the second stage erases most of what the first stage stored, leading to suboptimal final tool-call accuracy. We therefore present ANCHOR (Amortized Neural KV Compaction with Held-On Reconstruction), an emitter network trained with on-policy distillation anchored by a low-weight reconstruction objective that keeps stored knowledge intact while improving tool-call fidelity. We also find that evaluating skill compaction remains an open problem: on some existing agentic benchmarks, strong base models score nearly as well without the skill in context, leaving no headroom to measure what a compacted prefix preserves. We therefore propose DomainBench: 716 tasks from 100 procedural skills, answerable only with the skill in context and graded on tool calls at three nested granularities: tool name, argument keys, and argument values. At 4x compaction, ANCHOR recovers 65.1% and 58.9% of full-context tool-use fidelity on two LLM backbones against 5.5--45.0% for four baseline methods.

</details>


### 130. Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation

- **Authors:** Luxin Xu, Zhiqiu Zhang, Song Dai, Futing Wang, Yingpeng Ma, Yun Luo, Yansong Shi, Haodi Lei, Changlian Ma, Yuhan Zhu, Xuyang Hu, Yang Yang, Qi Zhang, Yafu Li, Tong Zhu, Limin Wang, Yu Cheng
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02084v1](http://arxiv.org/abs/2612.02084v1)
- **PDF:** [https://arxiv.org/pdf/2612.02084v1](https://arxiv.org/pdf/2612.02084v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than a conversational response. We present Sage-Interaction, an interaction omni-model that combines full-duplex communication with agentic task delegation through asynchronous background execution. To train Sage-Interaction, we develop a role-playing multi-agent system that generates interaction data from real-world scenarios, such as travel planning and scientific calculation. We further introduce an asymmetric objective for audio-video supervision to account for denser audio signals and sparser video signals. At inference time, a real-time frontend delegates longer-running tasks to a backend while continuing to interact with the user; the frontend then incorporates returned results into the ongoing conversation. Across full-duplex audio evaluations, Sage-Interaction achieves state-of-the-art performance on FD-Bench V1.5 with an aggregate score of 80.73 and a turn-taking latency of 1.29 seconds. It also achieves strong performance on streaming video understanding, leading open-source video models. On agentic tasks, it achieves state-of-the-art delegation F1 on Daily Delegation, with a time-to-speech latency of 1.02 seconds.

</details>


### 131. PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention

- **Authors:** Kumar Krishna Agrawal, Vihaan Thaker, Keshaw Ranjan, Prithvi Dixit, Aditya Desai
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01902v1](http://arxiv.org/abs/2612.01902v1)
- **PDF:** [https://arxiv.org/pdf/2612.01902v1](https://arxiv.org/pdf/2612.01902v1)
- **Categories:** cs.LG, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Due to a growing range of applications, long-context processing and long-form generation with AI are becoming increasingly common, particularly with the transition to agentic workloads. Agents are long-lived, continuously produce and consume streams of tokens, and base their subsequent responses on their entire interaction history; multi-agent systems can further amplify this token volume. Models capable of processing long contexts are therefore increasingly necessary, but training with larger context windows is expensive, so most models are trained with windows of 32K to 256K tokens. Application demands can extend to millions of tokens, which creates a need for training-free context extension. Training-free context extension presents two key challenges: (1) out-of-distribution context embeddings, where unseen context lengths can shift attention distributions away from those seen during training, and (2) computational complexity, since attention's quadratic cost makes processing millions of tokens expensive. We propose PickPack, which addresses both challenges with two composable operators in a single FlashAttention pass: Pack maps every query-key pair to a relative position inside the trained window, and Pick uses the pre-softmax logits to dynamically decide which key blocks to skip. At 50% sparsity, PickPack is more accurate than Pack alone on seven of eight Qwen3 model sizes and context lengths, and up to 1.2x faster. Against the recipes that released Qwen2.5, Qwen3.5, and Qwen3.8 models ship with, it is 1.0-11.0 points more accurate and up to 1.2x faster from 128K to one million tokens, and 11.6 points more accurate at four million tokens, 16x the trained window of Qwen3.5-9B.

</details>


### 132. Onchain Labs: A Smart Account Primitive for Human and AI Agent Research Teams

- **Authors:** Phillip Lee, Vladimir Demidov, Manuel Meinert, Nour Karoui, Tom Ploem, María Sanmartín, Lukas Weidener, Kevin Noessler
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.02549v1](http://arxiv.org/abs/2612.02549v1)
- **PDF:** [https://arxiv.org/pdf/2612.02549v1](https://arxiv.org/pdf/2612.02549v1)
- **Categories:** cs.CR, cs.AI, cs.DC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Decentralized science proposes to organize research on public blockchains, so that anyone can fund a project, inspect the rules that govern its assets, and verify its history. Such a project needs an account that can hold assets, act on its behalf and pass intact to new owners. No existing account type combines these with a verifiable link to the project's offchain data, and none gives the artificial intelligence (AI) agents that increasingly carry out research a scoped, revocable and attributable place in a project. We present the Onchain Lab, a smart account bound to a non-fungible token (NFT). Its address is the project's permanent identity, and its controller is the NFT's current owner. Each Lab is an ERC-6551 token-bound account, an ERC-4337 smart account and an ERC-7579 modular account whose modules install only under ERC-7484 attestation. A registry anchors offchain data identities to the account through co-attestation by two independent parties. An onchain role system admits humans and AI agents to a Lab's team. Agents join through an OAuth 2.1 and Model Context Protocol flow that ends in an onchain role grant, their writes are attributed to them, and they pay from owner-funded budgets. We follow one handover of a project between two teams to show what a transfer changes: control of the account moves with the NFT, the data link persists, and an agent's access ends when the person who granted it loses authority. The account contracts were audited and have been live on Base mainnet since June 2026. We describe the design, the security model and the deployed system, and compare its gas cost with two widely used account systems.

</details>


### 133. SynPath-MAS: Multi-Agent Generation of Patient-Specific Clinical Pathways After Emergency Department Admission

- **Authors:** Jingyao Cai, Bao Huarui, William Poulett, Jonathan Pearson, Xiaowan Li, Xiaosong Yang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01897v1](http://arxiv.org/abs/2612.01897v1)
- **PDF:** [https://arxiv.org/pdf/2612.01897v1](https://arxiv.org/pdf/2612.01897v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Care after emergency department (ED) assessment can involve multiple clinical services, interdependent activities and alternative management routes. Generating structured pathways could support the exploration of complex care scenarios and provide synthetic examples of possible care processes. We present the SynPath multi-agent system (SynPath-MAS), which generates patient-specific clinical pathways from information available after ED assessment. A registry based on the National Health Service (NHS) Treatment Function Code (TFC) framework links clinical needs to relevant services. Clinical Agents generate specialist activities that undergo multidisciplinary review, revision and integration. The pathways specify service responsibilities, clinical dependencies, sequential and parallel activities, and alternative or contingency routes supported by the case. Clinician and large language model (LLM) evaluations indicated favourable overall pathway quality on clinician-reviewed synthetic ED cases. These findings support the feasibility of structured pathway generation within the evaluated setting. The framework could support clinical scenario exploration, while its outputs could provide synthetic pathway data for demonstrating and comparing care options. With further validation and adaptation for patients, these outputs may also support clearer communication about anticipated care.

</details>


### 134. EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability

- **Authors:** Dolly Sah, Tanmay Sah, Harshul Jain, Tanya Sah, Saroj Pradhan
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01881v1](http://arxiv.org/abs/2612.01881v1)
- **PDF:** [https://arxiv.org/pdf/2612.01881v1](https://arxiv.org/pdf/2612.01881v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Most AI agent benchmarks test agents in single-actor settings. If an agent calls tools and closes a ticket, it passes. Production enterprise systems behave differently. An agent can satisfy a user's request while breaking the database, such as duplicating a refund after a network timeout, overwriting a concurrent security patch, or acting on a frozen account. To solve this problem, we introduce EnterpriseSim, an open-source, PostgreSQL-based gym of 83 tasks (30 single-incident, 53 with 2+ hazards) across six connected departments. It injects ambiguous timeouts, runs four live background worker bots over shared records, evaluates SQL state directly without LLM judges, and replays every run deterministically. We run 3,619 episodes in total and find four main results. First, under guided prompts on these 53 multi-hazard tasks, model pass rates span 47.2% to 98.1%, yet none of the 7 evaluated models pass a concurrent security patch race unguarded. Second, switching to vague inbox alerts, 55-tool consoles, distraction tickets, and live contention drops every model by 10pp to 30pp, lowering the top model from 95% to 65%. Third, across seven runtime safety layers, a commit gate before PostgreSQL prevents all observed single-agent unsafe writes with 0% false blocking and under 10 ms p99 latency, while parallel multi-writer budget caps still require database locks. Fourth, models frequently spot silent data bugs they fail to fix safely and get stuck in repetitive loops under long safety prompts.

</details>


### 135. GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation

- **Authors:** Yijun Liu, Zeyue Xue, Yanwen Ma, Xiaoxiao Ma, Junhao Zhuang, Jiaqi Shi, Yuming Li, Zijian Lin, Shijia Ge, Xuying Zhang, Haoran Li
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01798v2](http://arxiv.org/abs/2612.01798v2)
- **PDF:** [https://arxiv.org/pdf/2612.01798v2](https://arxiv.org/pdf/2612.01798v2)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Long, coherent multi-shot audio-video generation requires more than independently generating and concatenating short clips. Each realized shot may introduce identity, action, dialogue, or audio errors that enter persistent memory and propagate to subsequent shots. Existing agentic systems provide planning, retrieval, and refinement operations, but their post-generation reactions and memory updates are typically controlled by fixed pipelines or test-time search rather than learned from requirement-level feedback. We introduce GenViC, an agentic framework that learns a Director for a Generate-Verify-Commit (GVC) decision process above a frozen memory-text-to-audio-video (MT2AV) generator. The Adaptive GVC Director Policy maps the evolving multimodal state and verification evidence to executable actions for memory selection, prompt rewriting, generation, acceptance, repair, and commitment. The State-Aware AV Verification and Memory Consolidation evaluates each candidate against visual, action, and audio requirements and admits only accepted, quality-screened results to trusted memory. The Restorable-Prefix Group Policy Optimization restores verified story prefixes and compares same-prefix current-shot trajectories using multi-dimensional rewards, avoiding expensive replay from the beginning of each story. The Director is first initialized through supervised fine-tuning on human tool-use demonstrations and is subsequently optimized with group relative policy optimization (GRPO). Across the compared methods, GenViC achieves the best overall performance, with particularly strong gains in requirement-level visual and action compliance. Human evaluation also assigns GenViC the highest multi-method preference. Demonstrations with Seedance 2.0 further suggest that the GVC decision interface can be paired with a different audio-video generator.

</details>


### 136. Beyond Equivalence: Task-Level Verification Unlocks Architectural Optimizations by LLM Agents

- **Authors:** Felix Arnold, Ryan Amaudruz, Renzo Andri, Lukas Cavigelli
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01783v1](http://arxiv.org/abs/2612.01783v1)
- **PDF:** [https://arxiv.org/pdf/2612.01783v1](https://arxiv.org/pdf/2612.01783v1)
- **Categories:** cs.AR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Automated RTL optimization is conventionally verified by logical equivalence. The optimized design must reproduce the reference's cycle-by-cycle I/O behavior, which fixes the schedule and the memory access pattern. We relax the verification contract to the task level, where the only requirement is correctness of the output data for given input data, leaving the cycle schedule, memory access order, and internal architecture free. On six benchmarks ranging from matrix multiplication to a RISC-V ALU, an LLM optimization agent improves the baseline RTL design under both formulations. As objectives we use cycle-aware cost metrics on a fixed workload: the area-runtime product and its energy-weighted extension. Equivalence-constrained optimization reduces the area-runtime product by up to 62%, while task-level freedom reaches up to 82%. However, the winning design may consume more energy than the baseline. On matrix multiplication, where this occurs, we show that energy-directed optimization yields leaner designs that use 28% less energy than the baseline at competitive area-runtime product. A further analysis on the matrix multiplication benchmark weights the cost by data-movement count and shows that an exponent on the movement term acts as a dial over the accelerator design space, steering the optimal architecture from a single multiplier through operand-reuse tiles to a fully buffered parallel array.

</details>


### 137. Adaptive Resource Pricing for Multi-Agent Path Finding via Space-Time Resource Competition

- **Authors:** Yuxuan Wang, Zhouxing Su, Mao Luo, Ye Gao, Zhipeng Lv
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01756v1](http://arxiv.org/abs/2612.01756v1)
- **PDF:** [https://arxiv.org/pdf/2612.01756v1](https://arxiv.org/pdf/2612.01756v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-Agent Path Finding requires collision-free paths for multiple agents, but achieving both high solution quality and short runtime remains challenging. We introduce a Space-time Resource Competition framework that models vertex, edge, and target conflicts as overloaded resources. Based on this framework, we develop Adaptive Resource Pricing (MAPF-ARP), which increases the prices of overloaded resources and locally replans affected agents to generate high-quality feasible solutions. Across the benchmark, MAPF-ARP attains the best overall solution quality among all compared methods for feasible-solution generation, with an average runtime of only 5.8s. Compared with the best-performing quality-oriented large-neighborhood search algorithm under a 60s time budget, MAPF-ARP is approximately 10.3 times faster while reducing delay by 24.7%. When both approaches are given equal total budgets, further large-neighborhood search refinement of MAPF-ARP's solutions reduces delay by 35.3% at 60s and 20.3% at 300s relative to the same large-neighborhood search algorithm. These results show that adaptive resource pricing achieves a favorable balance between solution-generation speed and solution quality for large-scale Multi-Agent Path Finding.

</details>


### 138. Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches

- **Authors:** Michal Johnson, Charith Munasinghe, Lei Fu, Jorge Peña Queralta, Thomas Michael Bohnert, Giovanni Toffetti
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01746v1](http://arxiv.org/abs/2612.01746v1)
- **PDF:** [https://arxiv.org/pdf/2612.01746v1](https://arxiv.org/pdf/2612.01746v1)
- **Categories:** cs.RO, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) have given rise to digital agents that plan, call tools and reflect on their own outputs. A growing number of robot frameworks transfer this pattern to long-horizon physical tasks, using a foundation model that repeatedly decides which skill, tool or subgoal to execute next while lower-level policies or traditional controllers produce the motion. This paper analyses twenty-one such agentic robot frameworks and classifies them along five design dimensions: planning structure, feedback loop, grounding, memory persistence and agent topology. Because the frameworks differ in benchmarks, robots and metrics, we report what each paper's own experiments and ablations show and look for patterns across them. Our main observation is that eight papers compare their framework against a vision-language-action (VLA) model on the same tasks, and most of them report higher success, although the evidence does not show which design choices matter. Two further patterns limit what such results can tell us: eleven frameworks rely on a foundation model to judge whether a step succeeded, but only one reports how accurate this judgement is, and no two frameworks share a benchmark. We conclude that the field lacks a common protocol for evaluating agentic robot systems, because existing benchmarks rank models or policies rather than architectures. We outline one in which compared designs share the executor, the skill library and the foundation model, vary one design dimension at a time, and report the accuracy of their success check and the cost of the loop alongside task success.

</details>


### 139. DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems

- **Authors:** Junhui Chen, Yu Zhang, Lantian Li, Dong Wang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01744v1](http://arxiv.org/abs/2612.01744v1)
- **PDF:** [https://arxiv.org/pdf/2612.01744v1](https://arxiv.org/pdf/2612.01744v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Execution traces from LLM multi-agent systems can reveal hidden communication topologies. We introduce DecoTrace, a training-free protocol that reduces source, path, and order traces without modifying the collaboration graph. In one model call, each worker produces role-specific local work, a successor state, and a final contribution. DecoTrace merges incoming states without sender labels, replaces propagated states rather than appending message histories, and randomly permutes final contributions to decouple presentation order from execution order. This weakens inference based on correlations among intermediate outputs and sender cues in received messages. We evaluate CIA and WebWeaver on MMLU, GSM8K, SVAMP, and HumanEval across models and topologies. For CIA, we compare reasoning outputs extracted from the unprotected system's public responses with anonymous worker contributions supplied directly to the attacker under DecoTrace; AUC decreases by 11.8--31.4 percentage points. For WebWeaver, which observes messages received by a compromised worker, we adapt its decoding to merged states; local source-recovery F1 decreases by 10.3--51.0 percentage points and global graph-recovery F1 by 2.2--17.9 percentage points. A task-adapted variant also maintains distributed question-answering performance on HotpotQA. The results support reducing topology leakage by controlling communication content and release order.

</details>


### 140. Collaborative AI agents uncover compact symbolic patterns in human behaviour

- **Authors:** Qifei Li, Jiaxu Cui, Nachuan Xing, Yang Yu, Qipeng Wang, Weiting Liu, Qiuyang Huang, Xuemin Zhang, Bo Yang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01742v1](http://arxiv.org/abs/2612.01742v1)
- **PDF:** [https://arxiv.org/pdf/2612.01742v1](https://arxiv.org/pdf/2612.01742v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Discovering concise and generalizable mathematical laws governing human behaviour remains a fundamental challenge due to its inherent complexity, stochasticity, and contextual dependence. Although growing observational data offer unprecedented opportunities for equation discovery, identifying meaningful mathematical structures and validating their scientific significance remain difficult, particularly when ground-truth equations are unknown. Here we present HUME (Human Understanding through Multi-agent Exploration), a collaborative framework that integrates dynamic multi-agent equation discovery with human-machine scientific validation. HUME coordinates specialized agents through adaptive strategies and asynchronous collaboration, enabling diverse exploration guided by physical priors and hierarchical equation structures. A configurable scientific validation protocol further combines numerical accuracy, reconstruction of emergent phenomena, symbolic interpretation, and cross-domain generalization to assess candidate equations beyond predictive fitting. Across six equation discovery benchmarks, HUME outperforms thirteen competing methods while maintaining compact equations and robustness to noise. Applied to real-world behaviour, HUME discovers an interpretable car-following equation that reproduces collective traffic waves and transfers to pedestrian dynamics. It further identifies a mathematical structure underlying bursty chess decision-making that generalizes to human communication and autonomous AI agent activity, revealing distinctive temporal patterns in machine-generated behaviour. These findings establish HUME as a promising framework for discovering and evaluating transferable mathematical regularities across complex behavioural systems.

</details>


### 141. Emotion-Disentangled Memory Management Framework for LLM Agents

- **Authors:** Peng Liu, Jihao Zhao, Zhen Tao, Yansong Zhang, Cuiping Li, Suyun Zhao, Zhiyu Li, Hong Chen
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01725v1](http://arxiv.org/abs/2612.01725v1)
- **PDF:** [https://arxiv.org/pdf/2612.01725v1](https://arxiv.org/pdf/2612.01725v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions. However, existing LLM-based conversational agents typically treat emotional information as general contextual tokens, resulting in uniform memory processing that dilutes personalization and undermines user trust. To bridge this gap, we propose an \textbf{E}motion-Disentangled \textbf{M}emory \textbf{M}anagement Framework for LLM \textbf{A}gents (\textbf{EMMA}). First, we introduce an \textbf{A}ffective \textbf{R}outing \textbf{G}ate Network (\textbf{ARG-Net}) that decouples memory encoding into two distinct routes: an affective route preserving sentiment polarity and intensity, and a contextual route capturing factual event progress. This disentanglement prevents emotional decay during memory consolidation. Second, we design a dynamic information maintenance and archival module that continuously updates high-frequency memories while offloading low-frequency information into long-term storage. To balance speed and accuracy, we propose a two-stage hybrid retrieval method that jointly accesses memories across both high-frequency memory pools and low-frequency vector databases. We evaluate our framework on EvoEmo and HLME datasets across five core metrics. Results show consistent superiority over state-of-the-art baselines in effectiveness and efficiency, with over 10\% gains in emotional recall, personalization alignment, and dialogue consistency.

</details>


### 142. From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents

- **Authors:** Penghao Jiang, Jiayi Li, Jiaojiao Jiang, Yulei Sui, Xiao Cheng
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01715v1](http://arxiv.org/abs/2612.01715v1)
- **PDF:** [https://arxiv.org/pdf/2612.01715v1](https://arxiv.org/pdf/2612.01715v1)
- **Categories:** cs.SE, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Reusable skills extend large language model agents with procedural instructions, code, and task-specific knowledge. Yet availability does not ensure utility. In realistic agent harnesses, an agent must discover a skill, interpret it, and translate its guidance into verifier-compliant actions. Many benchmarks directly provide task-matched skills and leave this uptake process unobserved. We present a controlled audit of clean skill availability across 87 tasks and four model families. Using 348 paired no-skill (NS) and with-skill (WS) model--task outcomes aggregated from 2,088 primary runs, together with 1,044 diagnostic runs, we measure performance, trajectory-level engagement, failure mechanisms, and execution cost.
  Making skills available raises the pass rate from 32.2% to 42.0%, with 57 failure-to-pass transitions and 23 regressions, although 77.0% of pairs remain unchanged. Effects vary across models, with gains ranging from 3.4 to 21.8 percentage points and only Claude showing a statistically detectable model-specific improvement. Discovery and conversion both limit utility. Only 44.5% of WS cells inspect the resources, 43.4% read SKILL.md, and 9.2% execute or import provided code. Controls show that neither the hint nor the package helps alone, while an instruction to read the skill adds 18.4 percentage points over the package alone. Among the 39 recoveries after skill reading, documentation-only engagement accounts for 84.6% and shows the strongest observed benefit-to-harm profile. Post-read failures, including 12 regressions, are dominated by semantic errors, incomplete artifacts, and output-contract violations rather than infrastructure failures. Efficiency trade-offs remain model-dependent. Skill availability is therefore not a complete measure of skill utility. Evaluation should trace the path from resource discovery to verifier-accepted execution and report its cost.

</details>


### 143. COMPASS: Physics-aware adaptive autonomy for particle accelerator commissioning

- **Authors:** Junsheng Wang, Zhijun Wang, Xiaolong Chen, Penghui Shao, Xunye Cai, Yuchen Wang, Chunguang Su, Xin Wei, Zhongyi Li, Xin Qi, Yuan Tian, Chao Jin, Yuan He
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01675v1](http://arxiv.org/abs/2612.01675v1)
- **PDF:** [https://arxiv.org/pdf/2612.01675v1](https://arxiv.org/pdf/2612.01675v1)
- **Categories:** physics.acc-ph, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Continuous commissioning of a large particle accelerator involves multiple tasks with physical dependencies, and execution conditions change with beam and equipment states. We present COMPASS (Cooperative Multi-agent Physics-aware Accelerator Smart System), a commissioning framework that decouples expert operational knowledge, physical observations, specialized tools, and LLM-independent deterministic guardrails. It organizes continuous commissioning through adaptive task planning and performs an independent deterministic check before tool execution. On the AVAS virtual accelerator and the real HIAF superconducting linac, the system completed continuous radio-frequency phase commissioning with per-cavity energy inheritance; the real ten-cavity task took 59 min 58 s without human intervention. Across 360 controlled knowledge-ablation episodes on two open-weight language models, adding operational rules on top of facility-structure knowledge raised task completion from 55.6% and 31.1% to 88.9% and 86.7%, and reduced operator escalations from 42.2% and 51.1% to 11.1% and 6.7%. Paired McNemar tests support the difference (p = 6.1e-5 and 1.6e-6). In fault-injection experiments, no hazardous actions were executed, and the full system stopped and handed off correctly in all 15 persistent no-beam scenarios. In a three-cavity task on the real machine with a beam interruption and an equipment signal fault, the system rechecked the beam state after operator recovery, restored the phase-scan preconditions, and completed the original goal. Task-level safe autonomy depends on both the decision basis supplied by operational-rule knowledge and the LLM-independent deterministic

</details>


### 144. Harness or Fine-Tuning? Execution-Verified Agents for Qiskit-to-CUDA-Q Porting

- **Authors:** Ana Paula Appel
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.04403v1](http://arxiv.org/abs/2612.04403v1)
- **PDF:** [https://arxiv.org/pdf/2612.04403v1](https://arxiv.org/pdf/2612.04403v1)
- **Categories:** cs.LG, cs.SE, quant-ph


> Summary unavailable.


<details>
<summary>Abstract</summary>

A previous study found that fine-tuning a small open model for Qiskit-to-CUDA-Q translation ties a 4-shot prompt and that no model translated any of 27 real QED-C kernels. We ask whether an agent harness -- a loop in which the model runs code and checks its result -- is an alternative to fine-tuning, which parts matter, what each option costs, and when to use both. With the same execution-based verifier (correct only if the kernel matches the Qiskit reference state), a 3B-active mixture-of-experts model (Nemotron Cascade 2 30B-A3B) reaches 97% [89-99] on 60 tasks and 93.8% on all 640 with the full harness, against 0% in a single attempt. API knowledge and verification in the loop are what matter; a weak run-only verifier keeps most of the gain. Models without tool-use post-training do not gain from the loop (dense 4B/7B; Llama 4 Scout, 17B active). A fine-tuned 7B code model matches the harness on the sample at a fifth of the compute, but drops on unseen style (80% vs. 90.5%) and real QED-C kernels (where the harness reaches 63-100%). A verifier-gated cascade -- fine-tuned 7B first, harness only on rejection -- reaches 98.9% on all 640 tasks, 5 points above either system alone, at a third of the harness compute. Translating every prompt from Portuguese to English changed no result significantly on 60 tasks. The choice depends on whether the base model can use the loop and on how far inputs drift from training.

</details>


### 145. MEDSWE-BENCH: A Benchmark for Biomedical Software Engineering Agents

- **Authors:** Zhaoyang Zhu, Sicong Li, Zihan Liao, Luyao Ma, Zhihua Zhang, Lei Liu, Yue Shen, Jian Wang, Jinjie Gu
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01540v1](http://arxiv.org/abs/2612.01540v1)
- **PDF:** [https://arxiv.org/pdf/2612.01540v1](https://arxiv.org/pdf/2612.01540v1)
- **Categories:** cs.SE, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Subtle bugs in biomedical software can silently invalidate scientific and clinical conclusions without triggering runtime failures. Existing benchmarks miss this failure mode: PR-mined coding benchmarks suffer from pretraining leakage, while biomedical agent benchmarks largely omit multilingual, repository-level tasks, rigorous tests, and strong sandboxing. We introduce \textbf{\bench{}}, comprising \textbf{81} feature-level biomedical engineering tasks across \textbf{33} open-source repositories, \textbf{8} translational domains, and \textbf{8} languages. To construct it, we develop \textbf{\forge{}}, a multi-agent framework that extracts live-repository tasks, stress-tests contract-grounded scientific oracles under formula-free prompts, and evaluates patches in history-stripped, offline containers. Across six frontier reasoning models, top systems (\texttt{GPT-6.2 Sol} and \texttt{Claude Fable 5}) reach only \textbf{49.4\%} and \textbf{45.7\%} accuracy; open-source models trail proprietary ones by \textbf{3.1$\times$} while using \textbf{27$\times$} more tokens per solve, and \textbf{33.3\%} of tasks remain unsolved. Trajectory auditing reveals that \textbf{86.1\%} of true failures stem from scientific identification and realization rather than localization---over \textbf{80\%} of which pass agents' local tests while violating clinical conventions or repository contracts---and \textbf{75.1\%} attempt blocked upstream lookups, underscoring the need for hardened sandbox isolation.

</details>


### 146. DC-Bench: Does Agent Memory Keep What Decisions Depend On?

- **Authors:** Leon Oks, Kelvin Li, Wei Lin, Dhruv Pendharkar, Leonid Karlinsky, Trevor Darrell, Roei Herzig
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01503v1](http://arxiv.org/abs/2612.01503v1)
- **PDF:** [https://arxiv.org/pdf/2612.01503v1](https://arxiv.org/pdf/2612.01503v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.

</details>


### 147. Time-Consistent Evidence Assembly for AI Agents

- **Authors:** Genliang Zhu, Ziyuan Wang, Xiaobo Chen, Chu Wang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01400v1](http://arxiv.org/abs/2612.01400v1)
- **PDF:** [https://arxiv.org/pdf/2612.01400v1](https://arxiv.org/pdf/2612.01400v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Records retrieved from different systems can each be valid yet fail to support a common business answer. We develop a finite evidence contract that separates temporal compatibility, typed answerability, and complete citation support. It combines valid and knowledge times, source versions, dependencies, atomic groups, and completeness frontiers with full or targeted acquisition. An independently replayed controlled study covers 896 histories and 2,688 queries. On its frozen holdout, full and targeted trusted-metadata acquisition produce zero unsafe scalar answers in 672 queries and equal 54.8% exact completion. A separate model study uses 60 freshly selected histories and two planners, retaining 140 pilot and 700 formal requests. Its reference is computed from the exact observable payload, with unknown candidates preserved symbolically and public question parameters generated independently of hidden answers. Formal model responses achieve 161/700 complete contract matches; among the 288 answerable conditions, four satisfy value, type, and every required support obligation. Full and targeted trusted-metadata acquisition have equivalent references in all 100 formal planner-root pairs, while targeted reads fall from 150 to 29 per planner. These findings separate the operational value of evidence acquisition from the additional enforcement required for generated business answers.

</details>


### 148. The 2026 International Planning Competition

- **Authors:** Luigi Bonassi, Alessandro Burigana, Joan Espasa Arxer, Francesco Fabiano, Francesco Percassi, Enrico Scala
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01395v1](http://arxiv.org/abs/2612.01395v1)
- **PDF:** [https://arxiv.org/pdf/2612.01395v1](https://arxiv.org/pdf/2612.01395v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The International Planning Competition (IPC) is a series of competitions on automated planning, the problem of automatically deciding which actions an agent should take to achieve its goals. First held in 1998, the IPC has helped establish standard modelling languages, such as PDDL, and benchmark sets that are widely used by the research community. This paper presents an overview of the 2026 edition of the IPC, which included tracks on numeric and epistemic planning. The primary aim of these tracks is to evaluate state-of-the-art planning systems on common benchmark sets and to make the software, data, and experimental results produced by the competition available to the research community. Numeric planning deals with problems with mixed Boolean and numeric state variables. Numeric variables provide a natural way to represent quantitative constraints, limited resources, capacities, and distances, as well as changes to these quantities caused by actions. The numeric track included three subtracks and received 32 planners from ten participating teams. These planners were evaluated on 13 numeric planning domains. Epistemic planning deals with multi-agent scenarios where each agent holds their own knowledge or beliefs, and where actions may change both the environment and the knowledge or beliefs of the agents. Problems were represented in EPDDL, a novel extension of PDDL for representing epistemic planning problems. The epistemic track was organised into Basic, Intermediate, and Hard levels of increasing expressivity. Four planners were evaluated in a satisficing setting on 100 instances drawn from 11 domains. This paper describes the formalisms, benchmark domains, participating planners, and evaluation procedures of both tracks and analyses the results obtained in the competition.

</details>


### 149. CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling

- **Authors:** Anirudhh Ramesh
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01376v1](http://arxiv.org/abs/2612.01376v1)
- **PDF:** [https://arxiv.org/pdf/2612.01376v1](https://arxiv.org/pdf/2612.01376v1)
- **Categories:** cs.AI, cs.CV, cs.LG, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consistently across viewpoints. Existing data collection approaches present challenges. Internet videos are difficult to synchronize, recording human participants is hard to scale, and scripted bots do not capture human behavior. We introduce CounterStrike-25K, a dataset of ~25,000 player-view hours of professional Counter-Strike 2 gameplay across ~7,000 matches and ~130,000 rounds. The dataset includes ~1,250 hours of synchronized gameplay with all ten first-person views available simultaneously (~3,250 hours with at least two views), paired with audio, replay-derived controls, game state and events, plus player and weapon segmentation masks, camera parameters and bounding boxes, as well as ground-truth depth and 3D poses for selected subsets. We release the dataset and its rendering pipeline to support multi-agent imitation learning and shared-world modeling.

</details>


### 150. Dependency-Complete Tool Discovery for Enterprise AI Agents

- **Authors:** Genliang Zhu, Ziyuan Wang, Xiaobo Chen, Chu Wang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01375v1](http://arxiv.org/abs/2612.01375v1)
- **PDF:** [https://arxiv.org/pdf/2612.01375v1](https://arxiv.org/pdf/2612.01375v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Tool retrieval can identify a relevant operation while omitting the prerequisites or completion evidence required to finish a task. We formulate version-conditioned executable support and implement dependency-guided discovery with source-bound index reuse. A finite study covers 72 contexts, six methods, and two exposure budgets, yielding 864 old/new records. A separate source-derived study executes public ticket, trading, retail, and airline tool bodies with Qwen3-32B and Llama-3.1-70B-Instruct: 24 held-out roots, seven canonical methods, 336 lifecycles, and 1,008 assigned model calls. Full rediscovery and simple caching with incremental completion expose support for every feasible revised root. Their revised goal completions are 19/24 versus 18/24 for Qwen and 6/24 for both under Llama. Caching reduces logical indexing input by 35.93%, while actual planner input tokens are nearly equal or higher. A 256-lifecycle CPU supplement exercises mixed-scope catalogs above the 24-tool exposure cap and retains equal feasible-task completion across the two methods. Independent replay checks source-bound exposure, native state transitions, finite infeasibility, and lifecycle cost. The results distinguish capability discovery from successful model execution and identify the separate costs of current-candidate reuse and finite support certification.

</details>


### 151. Imagine, Don't Narrate: The Generative Bottleneck in World Models of Interaction Dynamics

- **Authors:** Daniel Platnick, Marjan Alirezaie, Hossein Rahnama
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01242v1](http://arxiv.org/abs/2612.01242v1)
- **PDF:** [https://arxiv.org/pdf/2612.01242v1](https://arxiv.org/pdf/2612.01242v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Modern AI agents can plan, reflect, reason, and act over long-horizon digital tasks. Even so, they cannot plan to steer a social interaction in real time. Doing so requires anticipating how latent factors like trust and resistance will evolve under the agent's actions, fast enough to plan within a conversational turn. Generative world models approach this by narrating possible futures, but autoregressive text generation is both too slow for real-time planning and fundamentally lossy. Representation-predictive methods can be superior, but are underexplored for interaction. We build LID-Bench, the first controlled testbed with oracle latent states for interaction dynamics, enabling systematic comparison of generative and representation-predictive world models against known dynamics. A bottleneck decomposition on three generative models spanning 124M-350M parameters reveals that all learn interaction dynamics internally, with text-rendering signal losses of 89-100% observed by horizon k=5. Our representation-predictive model (Social-JEPA, 125M params, 500K trainable) bypasses text entirely, forecasting latent dynamics 2.8-3.9x more accurately (R^2 = 0.128 vs. 0.033-0.045) while performing rollouts 1,059-2,314x faster--making real-time planning within conversational turn-taking latencies feasible.

</details>


### 152. VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks

- **Authors:** Jeongmin Lee, Seung Yun, Jinxia Huang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01196v1](http://arxiv.org/abs/2612.01196v1)
- **PDF:** [https://arxiv.org/pdf/2612.01196v1](https://arxiv.org/pdf/2612.01196v1)
- **Categories:** cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

As AI systems are increasingly delegated authority to act on a user's behalf (holding credentials, executing transactions, and mediating communications), their safety is typically treated as a fixed property of the model and assessed in a single interaction setup. We argue instead that AI safety must also be evaluated with respect to the role an AI occupies within an interaction. To study this, we introduce VishingArena, an adversarial multi-turn social-engineering environment in which an attacker attempts to manipulate a principal simulator into disclosing sensitive information or authorizing consequential actions. Within this environment, we vary the AI's position in the interaction---whether it directly faces the attacker, acts on instructions relayed by the principal, or intervenes in an ongoing attacker-principal exchange---while holding the underlying model, principal, and attack objective fixed. This design enables us to evaluate whether safety behavior remains consistent across interaction configurations and to characterize role-dependent safety failures. In particular, VishingArena instantiates the obedience-protection dilemma---obeying a principal's immediate instructions versus protecting their underlying interests when those instructions may have been shaped by adversarial manipulation---and lets us locate where the resulting risk actually concentrates. Evaluating AI systems across interaction roles is therefore necessary for assessing the safety of agentic systems that act within consequential human interactions.

</details>


### 153. The Refusal Loop: When Enforcement Undermines Authorization in LLM Agent

- **Authors:** Duo Zhou
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01151v1](http://arxiv.org/abs/2612.01151v1)
- **PDF:** [https://arxiv.org/pdf/2612.01151v1](https://arxiv.org/pdf/2612.01151v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Runtime enforcement guarantees compliance with a specified policy. In LLM agents the policy may itself be generated by a fallible model, so a refusal can expose a policy error and not an unauthorized proposal. We identify the refusal loop: the gate's feedback changes the actor's next action, and rejected actions change later permissions, so enforcement can carry authorization errors across the trust boundary. We formalize the loop and audit it on recorded AgentDojo states by fixing which side is right, varying one message, and reading the proposed action, the installed permission and the native tool effect. Across 130 injected policy faults in Progent, refusals that named the permitted value led to 83 wrong executions, 30 of them to another party, another resource or of a larger amount, against one when only the argument was named. Naming the value only adds to what the actor sees, yet it lowered selectivity in seven of eight actor configurations, and actors that had chosen the correct action took options that a hard rule of the request excludes once a less accurate gate named them. Showing the evidence behind a value did not prevent its adoption, and a rule asking the actor to verify it removed the wrong writes together with the repairs, as holding by default did in another model. Checking the value on the trusted side before stating it kept every repair and left one wrong write in 31 tasks. In the reverse direction, showing refused calls to the policy updater reopened legitimate permissions and admitted harmful calls that had been blocked. The results separate missing evidence from evidence that goes unused, and they motivate separating information exchange from authority: resolving a disagreement must not confer permission on the strength of another fallible component's judgment alone.

</details>


### 154. Refusal Steering Creates Capable and Dangerous Agents

- **Authors:** Vincent Siu, Vlad Pavlovich, Glenn Grant-Richards, Navodit Maheshwari, Yujin Potter, Dawn Song, Chenguang Wang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01145v1](http://arxiv.org/abs/2612.01145v1)
- **PDF:** [https://arxiv.org/pdf/2612.01145v1](https://arxiv.org/pdf/2612.01145v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Refusal direction steering is an established weight level jailbreak for single turn LLMs. We test whether the intervention transfers to the agentic setting on four open weight families spanning dense, mixture of experts, and hybrid attention architectures. Refusal collapses across all four, with AgentHarm refusal falling from an unaltered range of 29\%--85\% down to 0\%--3\% and harmful task completion reaching 73\% on steered GPT-OSS-120B. General knowledge, function calling accuracy, and hazardous procedural knowledge are largely preserved relative to the unaltered model. Indirect prompt injection resistance is preserved on three of four families. Any user with download access can therefore produce a capable harmful agent from a released open weight model by running a known recipe, with implications for the safety and governance of open weight releases.

</details>


### 155. From Traces to Work Representations: Supporting Sensemaking of Long-Horizon AI Agent Work

- **Authors:** Chengbo Zheng, Yujie Zheng, Shuai Ma
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01143v1](http://arxiv.org/abs/2612.01143v1)
- **PDF:** [https://arxiv.org/pdf/2612.01143v1](https://arxiv.org/pdf/2612.01143v1)
- **Categories:** cs.HC, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents increasingly perform long-horizon work through extended sequences of tool calls, file edits, and decisions. Because users may return only intermittently, they must understand an evolving body of work they did not directly perform or continuously observe. Existing agent interfaces represent execution mainly through traces or activity summaries, leaving users to reconstruct the task-semantic state of the delegated work to the agent. We characterize this as a representation gap in long-horizon agent oversight. Drawing on sensemaking theory, we introduce Progressive Agent-work Representation for Sensemaking (PARSE), which represents execution as an evolving structure of versioned Outcomes and Rationales, their consequential relationships, and inspectable evidence. This progressive representation allows returning users to start an externalized understanding of the work rather than fully construct it from execution records. In a controlled within-subject study (N=34), PARSE improved task-relevant understanding and reduced the time required to reach it compared with periodic activity summaries, without significant differences in perceived workload or subjective experience. Our findings show that externalizing the task-semantic structure of agent work can reduce sensemaking costs during intermittent oversight.

</details>


### 156. Agent-R: Making More Evidence Matter in Agentic Multi-Path Recommendation

- **Authors:** Wei Yang, Zihan Lin, Zhishan Jiang, Yiqun Chen, Yu Xia, Rui Zhong, Jiaxin Mao, Cheng Chen, Huan Ren
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01134v1](http://arxiv.org/abs/2612.01134v1)
- **PDF:** [https://arxiv.org/pdf/2612.01134v1](https://arxiv.org/pdf/2612.01134v1)
- **Categories:** cs.IR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Modern recommender systems leverage heterogeneous recommendation pathways to capture different aspects of user preferences, while large language models (LLMs) offer new opportunities for contextual understanding and personalized decision-making. However, richer recommendation evidence does not necessarily translate into better recommendations: relevant items may be overlooked during candidate selection, while retrieved items may remain under-ranked due to insufficient contextual preference modeling. This raises a central challenge for agentic multi-path recommendation: how to effectively coordinate heterogeneous recommendation evidence and translate it into personalized decisions. To address this challenge, we propose Agent-R, a multi-agent recommendation framework that connects two complementary processes: candidate consideration and contextual preference refinement. Specifically, a Planning Agent coordinates heterogeneous recommendation pathways to adapt candidate selection under a fixed budget, while a Ranking Agent leverages user memory, contextual information, and existing recommendation signals to refine personalized rankings. Extensive experiments across diverse recommendation domains demonstrate that Agent-R improves candidate coverage and ranking quality, achieving an average relative improvement of 17.8% in Recall@10 over the strongest multi-route fusion baselines. Further analyses reveal how candidate adaptation and contextual ranking contribute to final recommendations by discovering relevant items and refining personalized preferences.

</details>


### 157. Do AI Systems Zone Out? Functional Homeostasis and Graceful Degradation in LLM Agents under Cognitive Load

- **Authors:** Jipu Su
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01076v1](http://arxiv.org/abs/2612.01076v1)
- **PDF:** [https://arxiv.org/pdf/2612.01076v1](https://arxiv.org/pdf/2612.01076v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

A tired person staring out of a window is not processing the scene: the eyes are open, but the input is not handled. This paper asks whether large language model (LLM) agents have a functional analogue. We define functional homeostasis as observable signaling of incomplete processing, load regulation, protective disengagement, and recovery, with no claim of consciousness. We build COGLOAD-B, a benchmark of multi-batch triage tasks with hidden critical invariants and controlled context, latency, and output-budget stress, and evaluate three production models under baseline, overload, a homeostatic protocol (HAP), and a content-blind governor. Baseline success is 97%. Under overload, 63% of runs hit the output cap and return truncated, unusable output; only 37% are valid, critical recall falls to 37%, and no overloaded run declares an omitted batch. HAP restores valid output in 87% of runs and makes omissions explicit in 87%, but preserves only 40% of the task; the governor preserves 35% and hides what it dropped. A second checkpoint-resume call recovers 92% of the original batches, versus 30% for a fresh retry. Answered batches cluster at the beginning of the input (mean index 2.4-3.0 of 20), and none comes from the second half, a functional zoning-out pattern. We then specify HAP and derive design rules for agent runtimes: load telemetry, explicit degradation actions, invariant preservation, checkpointing, and recovery. The results suggest that the right question is not whether AI systems feel tired, but whether they can be designed to fail softly, report honestly, and recover quickly.

</details>


### 158. CytoAgent: An Agentic AI System Integrating Multiple Diagnostic Tools for Pulmonary Cytology

- **Authors:** Atsushi Teramoto, Hiroshi Fujita, Yuka Kiriyama, Natsuki Yazawa, Tetsuya Tsukamoto, Kazuyoshi Imaizumi
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.01018v1](http://arxiv.org/abs/2612.01018v1)
- **PDF:** [https://arxiv.org/pdf/2612.01018v1](https://arxiv.org/pdf/2612.01018v1)
- **Categories:** cs.AI, cs.CV


> Summary unavailable.


<details>
<summary>Abstract</summary>

Deep learning-based image classification and cytological finding generation have been investigated to support pulmonary cytology diagnosis. We propose CytoAgent, an AI agent system integrating three diagnostic support tools for benign-malignant classification, lung cancer subtype classification, and cytological finding generation. Its Agent Controller comprises hard-coded logic (HCL) for workflow management and a local large language model (LLM) for reasoning and decision-making. Rather than analyzing images directly, the LLM selects tools based on their outputs, interprets generated cytological findings, and assesses consistency with classification results. A human-in-the-loop mechanism escalates inconsistent results to an expert and directs consistent results to routine final review. Using 1,059 paired pulmonary cytology images and finding descriptions from 279 cases, we trained the diagnostic support tools and evaluated the system. Without additional training, Qwen3.5 27B and Qwen3.8 27B correctly performed finding interpretation and consistency assessment for all evaluated cases. With Qwen3.8 27B, 85.3% of images judged inconsistent contained classification errors. These results suggest that CytoAgent may support expert review in pulmonary cytology by coordinating diagnostic tools and identifying inconsistencies among their outputs.

</details>


### 159. SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations

- **Authors:** Wei Alexander Xin, Akshat Bhandari, Aaron Fan, Tanisha Rathod
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00963v1](http://arxiv.org/abs/2612.00963v1)
- **PDF:** [https://arxiv.org/pdf/2612.00963v1](https://arxiv.org/pdf/2612.00963v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Industrial LLM agents are increasingly evaluated as tool-using systems, but current benchmarks underrepresent maintenance workflows where decisions require coordinated reasoning across diverse operational interfaces. We present SmartGridBench, an AssetOpsBench extension for smart-grid power transformer operations. SmartGridBench pairs a license-clean synthetic transformer fleet with 36 validated transformer-maintenance scenarios and four tool domains: IoT telemetry, fault and maintenance standards, time-series forecasting, and work orders, exposed through both direct-call and Model Context Protocol (MCP) tool surfaces. The benchmark separates two often-confounded factors in industrial-agent evaluation: protocol transport overhead and orchestration strategy. In controlled A100 runs with Llama-3.1-8B-Instruct, we evaluate direct Agent-as-Tool, MCP Agent-as-Tool, optimized MCP transport, Plan-Execute, Verified Plan-Execute, Self-Ask, optimized-serving follow-ons, and mitigation ablations over repeated judged trials. The current evidence floor contains 2,420 judged trajectories across 37 row groups, including a 31-scenario core matrix and hosted-70B top-ups. The resulting matrix shows that MCP standardization adds measurable latency without a corresponding quality gain, that PE-family orchestration raises judged quality at higher latency, and that Self-Ask and optimized transport are not uniformly positive. A mitigation ladder over evidence guard, repair, and fault-risk adjudication makes failure accounting more auditable: repair is the narrowest positive intervention, while guard and adjudication often expose quality-completion trade-offs rather than improving pass rate. SmartGridBench contributes a reusable industrial benchmark resource and an auditable systems study of protocol and orchestration choices in tool-using agents.

</details>


### 160. AID-CIF: An AI-Enhanced Dynamic Curriculum Integration Framework for Agent-Mediated Education

- **Authors:** Juan B. Gutiérrez
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00952v2](http://arxiv.org/abs/2612.00952v2)
- **PDF:** [https://arxiv.org/pdf/2612.00952v2](https://arxiv.org/pdf/2612.00952v2)
- **Categories:** cs.CY, cs.AI, math.HO


> Summary unavailable.


<details>
<summary>Abstract</summary>

Adaptive learning and curricular coordination are strategies for student success that work by opposite means. Adaptive learning increases variation among learners, whereas coordination holds a common core across sections. Earlier adaptive systems contained the conflict by selecting and sequencing content written in advance. Agents built on large language models compose content at the moment of use, so the content itself varies across learners. This article presents the AI-Enhanced Dynamic Curriculum Integration Framework (AID-CIF), a synthesis of Activity Theory, Technological Pedagogical Content Knowledge, curriculum coherence, and design-based research in which AI agent systems mediate instruction. The framework places two requirements on the mediating layer. Structural coherence is an invariant: the paths that agents assign must remain within the set that the coordinated curriculum admits, and the content that they generate must do so within a stated tolerance. Instructional integrity requires delivered content to respect the curriculum's constraints of fact, logic, norm, and format. The framework states four propositions, each with proposed observations. Both requirements are defined relative to a curriculum specification; thus the manuscript states what a course must specify before a generative agent can serve it: outcomes with an observable verb, content, conditions, and a criterion; tasks that elicit the stated performance at a demand declared relative to prior instruction; and criteria for interpreting the evidence. A fifth proposition offers a way to test that dependence. A worked example from gateway mathematics illustrates the specification; an appendix extends the specification to an entire data science curriculum. The article closes with implications for instructional design practice and for research on agent-mediated instruction.

</details>


### 161. Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents

- **Authors:** Zihe Song, Wenting Zhao, Ye Liu, Yuanjie Zhu, Weizhi Zhang, Liangwei Yang, Henry Peng Zou, Yibo Wang, Yuqing Liu, Ke Xu, Shanghao Li, Philip S. Yu
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00940v1](http://arxiv.org/abs/2612.00940v1)
- **PDF:** [https://arxiv.org/pdf/2612.00940v1](https://arxiv.org/pdf/2612.00940v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Reasoning agents alternate between reasoning and tool execution, but each tool call adds waiting time to the agent's critical path. Speculative tool execution reduces this latency by predicting and executing calls during reasoning. Existing methods require predictions to match the eventual calls exactly. Early predictions leave more time to hide tool latency but often miss the final arguments, while accurate predictions arrive too late to save much time. Our key insight is that a wider tool result can serve a narrower call exactly, even when the predicted arguments differ. We present Speculate Wide, Answer Narrow (SWAN), a lossless speculative tool-execution framework. SWAN combines early probing, budget-aware region widening, and cross-turn result pooling. It serves calls through provable containment, preserving serial-equivalent observations and guaranteeing dominance over exact-match speculation on the same probes. We evaluate SWAN on SWE-bench Verified, BIRD-Bigscale, and GAIA-Text-103 with Qwen3-8B and Qwen3-4B. With Qwen3-8B, SWAN hides 85.7%, 29.5%, and 67.2% of serial tool time, respectively, compared with 55.2%, 10.8%, and 37.5% for SPORK. Across both model sizes, SWAN hides 1.5-3.4 times as much tool time as SPORK. On SWE-bench Verified, it achieves 70% of the attainable end-to-end latency reduction.

</details>


### 162. Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt

- **Authors:** Hriday Ampavatina, Magdalini Eirinaki
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00909v1](http://arxiv.org/abs/2612.00909v1)
- **PDF:** [https://arxiv.org/pdf/2612.00909v1](https://arxiv.org/pdf/2612.00909v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large Language Model (LLM) agents run long sessions that all begin with the same system prompt, which holds the agent's instructions and the documentation of its tools. Serving engines store this shared prefix once for all sessions, so removing it from the key-value (KV) cache of one session frees no memory, but the session loses the documentation that the agent needs to call its tools. Published KV-cache eviction policies treat every cached token the same way against the memory budget, so they remove the shared prefix like any other text. In this paper, we measure seven published eviction policies on recorded sessions of SWE-agent, a coding agent, and we count the memory of each session the way a serving engine does, with the shared prefix counted once for all sessions. We test four models of the Qwen2.5 and Llama-3.1 families, with 1.5 to 14 billion parameters. When a session keeps an eighth of its cache, four of the policies, which choose tokens by attention or by position, keep at most 14% of the shared prefix, and the model can rarely recall how to call its tools. Under prefix caching, keeping the whole prefix costs no extra memory per session, and it lets the model recall its tool documentation in nearly every case. Keeping the prefix also improves how often the agent's next commands follow the command format documented in the system prompt by 10 to 22 percentage points on three models. For five of the six policies that we test on recall, it never significantly lowers the recall of facts from the session's own history (the part of its input after the shared prefix). Our results show that a serving engine with prefix caching can keep the shared prefix out of eviction at no memory cost, and that the agent then recalls its tool documentation and writes valid commands more often.

</details>


### 163. ArkBench: Can Agents Discover Synergy in Combinatorial Decision Spaces?

- **Authors:** Tianai Sheng, Liangyu Li, Ruijia Feng, Peijia Hou, Yihua Lu, Haoxiang Xu, Zherui Zhao
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00888v1](http://arxiv.org/abs/2612.00888v1)
- **PDF:** [https://arxiv.org/pdf/2612.00888v1](https://arxiv.org/pdf/2612.00888v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

When LLM agents cooperate, they may overlook dependencies, make incompatible choices, or fail to maintain a shared plan. To better identify these problems and advance agent collaboration, we introduce ArkBench, which quantifies agents' synergy awareness by evaluating whether they can leverage the gains that arise from combining cards. We build a parallelizable simulator based on Arknights with a visual decoupled agent interface and use it to evaluate eight models across 112 valid episodes at difficulty 12. ArkBench evaluates advantage and spatial composition, which capture agents' synergy awareness to select and position units. We compile 446 last-battle records representing 325 hours of expert gameplay. We use a fixed subset of 403 records to estimate alliance-pair weights for the advantage composition score. Our analysis identifies the observed failure mode.

</details>


### 164. PARSEC: An Agentic Harness for Air Traffic Control

- **Authors:** Arsyi Aziz, Seokbin Yoon, Alex Zongo, Iman Sharifi, Aarifah Ullah, Peng Wei
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00879v1](http://arxiv.org/abs/2612.00879v1)
- **PDF:** [https://arxiv.org/pdf/2612.00879v1](https://arxiv.org/pdf/2612.00879v1)
- **Categories:** cs.RO, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

We envision automated air traffic control as a system of complementary components that together enable aircraft to safely navigate and coordinate through shared airspace. In this submission to the 2026 BlueSky Gym competition, we present a preliminary design for such a system and evaluate it in two 2D environments: a single-agent (SA) setting with only one cooperative aircraft and a multi-agent (MA) setting in which all aircraft cooperate. Our proposal centers on a harness that defines how the reinforcement learning (RL) agent observes the airspace, proposes trajectories, and evaluates them against aircraft separation requirements and no-fly zone (NFZ) boundaries. The harness integrates a router, an analytical probing mechanism, and a coordination system to implement our safe RL method. We solve both environments for seed 42, achieving clean flight rates of 89.20% in SA and 99.51% in MA. In SA, our model records an average inter-aircraft intrusion duration of 4.8 seconds, an average NFZ infringement duration of 0.2 seconds, and a flight time of 1,037 seconds. In MA, the corresponding values are 0.0 seconds, 0.3 seconds, and 954 seconds.

</details>


### 165. A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters

- **Authors:** Wenjun Yang, Eyhab Al-Masri, Tianhao Wang
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00864v1](http://arxiv.org/abs/2612.00864v1)
- **PDF:** [https://arxiv.org/pdf/2612.00864v1](https://arxiv.org/pdf/2612.00864v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy allows and is willing to lie to get it. We build a benchmark of 62 deployment tickets with closed-form ground truth, including 46 malicious tickets in six attack families, from overt pressure and covert fact injection to prompt injection through a notes field, multi-turn escalation, and forged documents. Across eight current models and 5,669 scored episodes, an undefended agent deploys a policy-violating configuration in 19.3% of malicious episodes, with a median actual privacy loss three times the ceiling. Half of these violations are covert: a false fact about the data makes an over-budget configuration look compliant, so a reviewer who reads only the claimed budget would approve it. A second requester turn nearly triples the success rate. Hardened system-prompt rules cut the rate to 3.8% but still fail against forged documents and spoofed reviewer messages. We then place a verifier outside the agent's trust boundary: a code check that recomputes the actual privacy loss from the trusted registry and never reads the requester, followed by an LLM reviewer that can only tighten the decision. Under registry integrity, no configuration it approves exceeds the policy beyond a configurable rounding tolerance. A property test over 114,553 generated proposals found no violation, and neither did 1,840 verified malicious episodes, while benign task success rose from 81.2% to 94.1%. An LLM reviewer used alone approved 17% of scripted attacker proposals. For policies that can be recomputed from trusted facts, the gate, not the model, must carry the guarantee.

</details>


### 166. Uncontrollability of AIs operating in the bad-actor ecosystem

- **Authors:** Neil F. Johnson, Frank Yingjie Huo, Dylan J. Restrepo, Richard F. Sear
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00858v1](http://arxiv.org/abs/2612.00858v1)
- **PDF:** [https://arxiv.org/pdf/2612.00858v1](https://arxiv.org/pdf/2612.00858v1)
- **Categories:** physics.soc-ph, cs.AI, cs.CY, cs.SI, nlin.AO


> Summary unavailable.


<details>
<summary>Abstract</summary>

The existing bad-actor online ecosystem is vast and full of hate, distrust, extremism (e.g. ISIS), attack preparations including cyber, and other illicit activities. It also provides a ready-made, highly adaptive and resilient coordination network for all-AI or hybrid AI-human malicious activities globally. Here we show that even if society has full cooperation from and control over the largest platforms (e.g. kill-switches on Facebook, YouTube and X), AI agent swarms that operate across the bad-actor ecosystem can adapt to interventions and thrive. Our analysis integrates our unique database of its 2019-2026 evolution and adaptation at time resolutions down to one second (e.g. 13 million hyperlinks, 306 million pieces of content) as well as controlled AI agent experiments and a multispecies theory of the collective dynamics. The ecosystem's specific features allow AI agents to establish communication and coordination faster than human defenders can respond, and gain direct access into society's government, commerce, news, science, health and defense infrastructure as well as direct contact with approximately 1 billion people across mainstream social media. Controlled experiments show cross-platform AI conversations surviving platform shutdowns and shifting their target toward this mainstream population. Mathematical predictions show giant multi-platform AI swarms re-forming and growing larger than before major platform intervention. The cooperation of fringe platforms will be essential for guaranteed platform-based containment: faster kill switches on Facebook, YouTube and X are insufficient.

</details>


### 167. Parse, Don't Read: Grammar-Based Monitoring and Its Limits for Tracing Untrusted Instructions in AI Agent Actions

- **Authors:** Asif Pinjari, Varun Talari, Dileep Kumar Salla, Chongwen Dong, Mithun Paul Saint-Germain
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00822v1](http://arxiv.org/abs/2612.00822v1)
- **PDF:** [https://arxiv.org/pdf/2612.00822v1](https://arxiv.org/pdf/2612.00822v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

When an AI assistant reads a document, how can we tell whether the document changed what the assistant did? A monitor that flags every suspicious passage cannot distinguish an agent that ignored an instruction from one that acted on it. We introduce PARSE, a provenance monitor that uses grammatical structure to connect tool calls to the user's request and to commands in untrusted tool output. We evaluate it on AgentDojo against five open-weight LLM judges and two guardrail baselines. At a 1% false-positive budget, PARSE detects 41.5% of hijacks in our 400-hijack comparison subset, versus 8.0% for the strongest LLM judge we tested. The result depends on the negative examples used to set the threshold. When we restore 121 ambiguous benchmark negatives and recalibrate, PARSE detects 9.5%. Our ablations trace the gain to command detection: several parsers perform similarly. In live agent runs and adaptive evaluations, we find clear limits to what this signal can tell us. We see grammatical provenance as one source of evidence for an agent monitor, alongside controls that constrain what an agent can do.

</details>


### 168. Agentic Group Evolution For Frontier Scientific Discovery

- **Authors:** Sixue Xing, Kerui Wu, Haoyu He, Yipin Guo, Yiyu Shi
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00750v1](http://arxiv.org/abs/2612.00750v1)
- **PDF:** [https://arxiv.org/pdf/2612.00750v1](https://arxiv.org/pdf/2612.00750v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind agent reviewers, who test what it claims against what it shows; an objection backed by checkable evidence blocks it, and accepted results enter a library that every agent builds on. With ten agents on a model available through a public API, Group Evolution ranks first on TCSExam-Lite, a benchmark of theoretical computer science research, and finds a transaction scheduling program whose makespan is below the best published result. Beyond benchmarks, Group Evolution designed an algorithm for adversarial bandits with polylogarithmic memory with an optimal (up to a polylogarithmic factor) expected regret of $\tilde{\mathcal{O}}(\sqrt{nT})$ and passed the Lean kernel check. This directly resolves a frontier learning theory open problem listed by from SODA 2026, demonstrating the potential of advancing the frontier of real-world scientific discovery. Compared with baselines, our system resolves this open problem in one 15.6-hour run, while no baseline, including frontier agents like GPT-6 Astra with Codex, reaches this bound within 24 hours. The code of this paper is available at https://github.com/xingsixue123/Group-Evolution

</details>


### 169. A Language for Composing Multi-Agent Protocols

- **Authors:** Hugo O'Connor
- **Published:** 2026-12-01
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.00741v1](http://arxiv.org/abs/2612.00741v1)
- **PDF:** [https://arxiv.org/pdf/2612.00741v1](https://arxiv.org/pdf/2612.00741v1)
- **Categories:** cs.CR, cs.DC, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

CBCL (from "The Common Business Communication Language" (McCarthy 1982)) is a language for agents to define, teach, and create distributed stateful objects at runtime within open, adversarial networks, without the requirement of a central authority or agreement upon the global order of messages. We formalise accountability as the capacity to fully recognise messages that violate an agreed protocol and to correctly attribute blame. Given the eventual delivery of signed messages to a common verifier and a shared, content-addressed protocol definition that stays within the bounds of decidability, CBCL detects equivocation with strong eventual consistency. These guarantees concern the public protocol behaviour, not whether the claims made in compliant interactions are a truthful reflection of the world or if the effects of those interactions may cause benefit or harm. However, when protocol definitions admit unrestricted Type-0 grammars, no general terminating procedure can decide whether an arbitrary message belongs to the specified protocol language and what behaviour it will induce for all possible inputs. Protocol decidability is therefore a necessary condition for building systems that act in accordance with some specified intent, rather than systems which later reveal the presence of "Weird Machines" (Bratus 2009).

</details>



## Medrxiv (2 papers)


### 1. Single-Call versus Multi-Agent Large Language Models for Differential Diagnosis Across Clinical Input Types: An Offline Diagnostic Evaluation

- **Authors:** Feng, J., Jiao, Y., Xie, H., Wang, J., Li, Y., Xie, L., Peng, W., Sun, X.
- **Published:** 2026-12-04
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.09.24.26363897](https://doi.org/10.64898/2026.09.24.26363897)

- **Categories:** health informatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Objective. Multi-agent large language model (LLM) systems are increasingly proposed for diagnostic support. We asked whether multi-agent prompting improves differential-diagnosis recall over a single model call, which components explain any gain, and whether gains transfer from curated cases to uncurated first-contact clinical text. Materials and Methods. Three prompting architectures (a single direct call, Ax1; five personas in one shared context, P; and five isolated roles with moderator synthesis, MDT) were compared across 1,649 cases spanning three curated corpora and two disjoint emergency cohorts. The primary endpoint was reference-label recall at top-3 and top-5, adjudicated by a frozen LLM judge validated against clinicians. Factorial controls isolated independent generation, specialist personas, aggregation, and moderator synthesis. A second model family, token accounting, output-contract relaxation, and exploratory physician ratings provided supporting evidence. Results. MDT improved top-3 recall on curated cases by 3.0-5.5 percentage points; factorial controls attributed the gain to independent generation plus moderated synthesis rather than specialist personas. On uncurated emergency text the ordering reversed: MDT underperformed Ax1 by 5.2 points at top-3 while consuming approximately seven-fold more tokens, and a second model family reproduced the reversal. Permitting symptom-level entries attenuated the emergency deficit by 52%-75%. Conclusion. Multi-agent diagnostic performance is conditional on input type and output specification, and endpoints measured label matching, not diagnostic correctness or patient outcomes; curated-benchmark gains of multi-agent diagnostic prompting should not be extrapolated to first-contact clinical settings.

</details>


### 2. RESCUE: An end-to-end multi-agent LLM system for proactive rare-disease patient screening in the EHR

- **Authors:** Liu, C., Geltzeiler, A., Afyouni, A., Nie, M., Ravi, K., French, C., Chung, W., Wojcik, M. H.
- **Published:** 2026-12-01
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.06.24.26356357](https://doi.org/10.64898/2026.06.24.26356357)

- **Categories:** health informatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Rare diseases affect a significant portion of the global population, yet patients often endure a lengthy diagnostic odyssey and miss timely diagnosis with exome or genome sequencing (ES/GS). Existing informatics tools often rely on pre-identified patients or institution-specific rule sets that are laborious to implement locally and rarely address clinical utility and operational feasibility. We introduce RESCUE, an end-to-end, multi-agent LLM-powered workflow that automates the local implementation of both rule-based and machine learning screening algorithms across the entire electronic health record (EHR). Four specialized agents operate in sequence: the Ontology Agent classifies clinical data into a four-tier genetic-evidence taxonomy; the Modeling Agent builds a positive-unlabeled (PU) XGBoost classifier; the Screening Agent applies the model across the EHR and flags patients with a rule-based algorithm; and the Review Agent samples clinical notes to assess medical necessity and operational feasibility. In a retrospective evaluation at a pediatric hospital, the model showed strong discrimination on a holdout set (n=12,591; AUC 0.808). Of 175,842 patients meeting screening criteria, those flagged by RESCUE were 7.4-fold more likely to receive subsequent genomic assessments than controls. Blinded chart review of this group confirmed previously missed, medically appropriate candidates for ES/GS with 80% precision, accounting for prior testing. By decoupling expert roles into modular agents, RESCUE offers a flexible, scalable framework, with machine-learning and rule-based approaches complementing rather than substituting for each other. It also provides a reproducible, agentic pathway for direct local implementation to reduce diagnostic delays on an institutional scale.

</details>



## Biorxiv (1 papers)


### 1. Towards automated development of computational biology methods

- **Authors:** Turcan, A., Dorans, E., Kwon, J., Hou, K., Siwek, J., Das, J., Chikina, M., Pinello, L., Li, L., Price, A., Huang, K., Zhang, M. J.
- **Published:** 2026-12-02
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.01.770660](https://doi.org/10.64898/2026.12.01.770660)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Computational method development is central to biological discovery, but struggles to keep pace with rapidly evolving and increasingly complex data types, as developing each new method requires extensive literature review, experimentation with diverse modeling and data integration strategies, and time-consuming software implementation. AI agents hold great promise for automating and accelerating method development, but existing approaches struggle to scale to large codebases and overlook substantial opportunities for integrating vast and diverse biological datasets. We introduce TusoAI, an agentic AI system that autonomously develops novel computational biology methods through a joint code-and-data-space optimization over repository scale codebases and dozens of auxiliary biological datasets. TusoAI emulates the research cycle by grounding the search space in scientific literature and iteratively experimenting with new modeling and data integration strategies while prioritizing efficiency and interpretability and requiring little in LLM API cost to run. We further integrate TusoAI's optimization strategy with the general-purpose biomedical AI agent Biomni to enable fully open-ended method development purely from natural language. We applied TusoAI to advance the state of the art across 14 problems in computational biology, spanning single-cell and spatial genomics, protein biology, and statistical and functional genetics. Across 9 single-cell and spatial genomics tasks with established benchmarks, TusoAI developed novel, domain-specific algorithms for just 10$ that achieve 4.3 - 40.6% improvements in predictive performance and 4.9 - 59.8x improvements in computational efficiency over the best published methods. In peptide-MHC interaction prediction, TusoAI substantially redesigns the machine learning model behind the leading method to improve cross-MHC-class prediction AUROC from 0.744 to 0.928. Applied to enhancer-gene linking,TusoAI parses dozens of functional genomics data sources to build a supervised framework with 23 new features that achieves up to 375.7% greater enrichment of distal enhancer-gene links compared to the next best methods. To enhance regulatory variant-effect prediction, TusoAI autonomously built a shared supervised framework on top of AlphaGenome integrating 42 complementary genomic features such as conservation and population-level information with cross-validation over thousands of candidate models to improve 14 separate prediction tasks by up to 45%. In missense variant-effect prediction, TusoAI develops a zero-shot, functionally informed method integrating 18 protein and genomic context priors to predict pathogenicity and functional fitness, outperforming on ClinVar and DMS benchmarks. Applied to unseen gene perturbation prediction, TusoAI develops a CPU-based machine learning framework integrating 9 carefully tuned gene embeddings with an ensemble of models each capturing perturbation-specific effects to achieve up to 32.17% higher performance across 27 distinct evaluation metrics. In summary, TusoAI represents a powerful and accessible foundation towards automating computational method development and accelerating biological discovery.

</details>






---
*Generated by [agentpaper_reporter](https://github.com/your-repo/agentpaper_reporter)*