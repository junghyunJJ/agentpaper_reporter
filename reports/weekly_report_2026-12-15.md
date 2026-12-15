# Weekly AI Agent Paper Report

**Generated:** 2026-12-15 06:33
**Period:** 2026-12-08 to 2026-12-14

## Summary

- **Total papers fetched:** 827
- **Papers matching keywords:** 175
- **Search keywords:** agentic AI, multi-agent system, multi-agent, AI agent, autonomous agent, LLM agent, agent framework, tool-use, function calling, agent orchestration, agent collaboration, reasoning agent

---


## Week-over-Week Comparison

| Metric | This Week | Last Week (2026-12-07) | Change |
|--------|-----------|-----------|--------|
| Total matched | 175 | 172 | +3 |
| arxiv | 170 | 169 | +1 |
| biorxiv | 3 | 1 | +2 |
| medrxiv | 2 | 2 | +0 |

### Notable Trends

Comparison summary unavailable.

---



## Biomedical Highlights (5 papers)

Papers from bioRxiv and medRxiv relevant to agentic AI in biomedicine.


Biomedical summary unavailable.



### 1. Distinct encoding of social competition by nucleus accumbens and prefrontal cortical dopamine signals

- **Authors:** Li, A., Johnson, A., Jimenez, N., Ye, C., Cum, M., Smith, S., Illescas-Huerta, E., Ponder, M. M., Dehaut, S. R., Setlow, B., Saxena, S., Padilla-Coreano, N.
- **Published:** 2026-12-12
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.10.772647](https://doi.org/10.64898/2026.12.10.772647)

- **Categories:** neuroscience


> Summary unavailable.


<details>
<summary>Abstract</summary>

When resources are limited, social animals must interpret social contexts to decide whether to compete for food. In rodents, dominance and competitive behaviors are associated with higher dopamine (DA) concentrations in the nucleus accumbens core (NAcC) and medial prefrontal cortex (mPFC). How these DA dynamics shift in real time during competitive interactions has remained unclear. We recorded DA with the fluorescent sensor dLight in either NAcC or mPFC of male mice during passive social interactions and a competition task in which cagemates competed for a tone-cued reward. During passive interactions mPFC signaled saliency, while NAcC DA increased with novel or highly familiar partners. To test whether DA signals follow reward prediction error (RPE) models, we built a multi-agent reinforcement learning model. Actor-critic agents competed for cued rewards, and the critic evaluated reward outcome and past actions. In vivo NAcC DA matched in silico RPEs on winning trials but not on losing trials. Losing agents produced negative RPEs, while NAcC DA increased, especially on high-competition losses. NAcC DA also increased with competition intensity, was modulated by the previous trial, and predicted current-trial outcomes. In contrast, mPFC DA increased on wins, did not change with competition intensity, and predicted outcomes for both the current and next trials. These results suggest that while NAcC and mPFC DA both signal social novelty and contribute to reward competition, DA timing and function differ between mesocortical (tonic, contextual signals) and mesolimbic DA (phasic learning and motivational signals).

</details>


### 2. PerturbNMF: Scalable inference, analysis, and annotation of gene programs from Perturb-seq experiments

- **Authors:** Mo, Y. A., Pushkarev, O., Fan, X., Nguyen, T. C., Gupta, R., Zeng, T., Guckelberger, P., Kang, H. Y., Klie, A., Everitt, A., He, S., Schnitzler, G. R., McGinnis, C. S., Amgalan, D., Brand, K., Sheth, M. U., Gschwind, A. R., Matthys Rubio, O., Red-Horse, K., Satpathy, A. T., Carter, H., Rodriques, S. G., Gupta, R. M., Engreitz, J. M.
- **Published:** 2026-12-10
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.09.772704](https://doi.org/10.64898/2026.12.09.772704)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent advances in CRISPR-based approaches such as Perturb-seq have made it possible to systematically perturb candidate disease genes and identify gene programs -- transcriptional signatures downstream of perturbations that can help to reveal biological pathways, annotate understudied genes, and discover disease mechanisms. However, we still lack consistent and scalable computational approaches to infer gene programs, identify their regulators, and annotate their functions. To address these challenges, we present PerturbNMF, a scalable workflow to infer, evaluate, and interpret gene programs from Perturb-seq data. To infer gene programs, PerturbNMF takes Perturb-seq expression data as input and applies GPU-accelerated consensus non-negative matrix factorization (cNMF). To evaluate gene programs, PerturbNMF assesses both statistical and biological coherence to select hyperparameters and implements a suite of rigorous statistical tests to identify perturbed genes that regulate each program. To interpret gene programs, PerturbNMF implements enrichment tests and agentic AI tools to map program genes and their regulators onto known biological pathways and prioritize novel findings. Using PerturbNMF, we reproduced the original findings from a coronary artery disease dataset in days rather than months and, together with an AI co-scientist, prioritized NFIB as a novel candidate regulator of extracellular matrix genes in endothelial cells. PerturbNMF is already in use in the Impact of Genomic Variation on Function (IGVF) and Molecular Phenotypes of Null Alleles in Cells (MorPhiC) consortia, where it pairs scalable computational inference with domain knowledge to accelerate biological discovery from Perturb-seq data.

</details>


### 3. Improved global accuracy in RNA structure prediction with Nucleo

- **Authors:** Joshi, C. K., Porebski, P. J., Lee, Y., Zouinkhi, M., Anand, R., Gao, S. M., Yu, Z., Wu, V., Viel, T., Tsang, A., Toor, N., Spellmon, N., Saalfeld, S., Rudolfs, B., Rodriguez, C., Preibisch, S., Munley, C., Meissner, G. W., Mancino, A., Kucukbenli, E., Kladwang, W., Innerberger, M., Huang, G., Hingey, J., He, S., Haack, D., Fauber, B., Didi, K., Dallago, C., Das, R.
- **Published:** 2026-12-08
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.07.771142](https://doi.org/10.64898/2026.12.07.771142)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Accurately predicting the three-dimensional structure of RNA molecules remains a grand challenge despite the parallel deep learning revolution in protein structure prediction. Here we present Nucleo, a co-folding model for RNA and its complexes that builds on AlphaFold 3 and its open-weights reproduction Protenix, with design decisions tailored to RNA: RNA-specific sequence alignments and templates, new modules for conditioning on 3D templates, contact constraints and chemical reactivity, and self-distillation from over 800,000 predicted RNA structures, which expand scarce PDB training data nearly 150-fold. Nucleo substantially improves global accuracy over AlphaFold 3 and Protenix on a benchmark of 60 challenging RNA structures. Performance is boosted by an Agentic Folding workflow in which an AI agent researches the literature on a target, curates Nucleo's inputs and selects among its predictions. In the blind CASP17 assessment, Nucleo ranked first among all groups by CASP's Z-score method. In prospective tests on zero-shot ranking designed RNA pseudoknots and polymerase ribozymes, Nucleo exceeds RibonanzaNet and Protenix at identifying top designs. Together, these results bring the global accuracy of automated RNA structure prediction to a level where it may serve as a useful tool for non-expert biologists and as an oracle for RNA design.

</details>


### 4. MERIT: Multi-agent EHR-grounded Risk Identification and Tailored Care for Early Cognitive Decline in Primary Care

- **Authors:** Du, X., Lyu, Z., Libre, M. A., Reynolds, M. J., Rodriguez, D. M., Liu, Z. E., Lian, B. Q., Zhou, L.
- **Published:** 2026-12-12
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.11.02.26367125](https://doi.org/10.64898/2026.11.02.26367125)

- **Categories:** neurology


> Summary unavailable.


<details>
<summary>Abstract</summary>

Background: Dementia is frequently underdiagnosed in primary care, with fewer than half of cases identified and only 8-20% detected at early stages. Our objective is to develop an Agentic AI-powered clinical decision support systems (CDSS) maintaining the patient's virtual cognitive status and provide physicians with ready-to-use summaries and next step suggestions. Methods: We developed MERIT (Multi-agent EHR-grounded Risk Identification and Tailored Care for Early Cognitive Decline in Primary Care) via participatory co-design with primary care provider. It dynamically summarizes the patient's cognitive status based on the patient's electronic health records (EHR) and conversation with the patient and provides clinical decision support based on it. Retrieval augmented generation (RAG) was employed by the system to retrieve dementia-related risk factors from multimodal EHR. Additionally, we used reflection Agentic AI design pattern to improve quality of AI Agent generated text. We used one PCP's patient data to optimize the system, then used patients from another four PCPs for testing. We mainly used expert manual evaluation based on 5-point Likert-Scales. For readability of patient summary and personalized education material, besides manual evaluation, we also employed widely used Flesch Reading Ease and Flesch We-Kincaid Grade Level. Results: MERIT has four modulars: 1) conversation agentic AI; 2) cognitive status maintainer; 3) personalized education provider; and 4) provider-facing agentic AI. Our evaluation focused on how MERIT can improve the PCP's efficiency. The evaluation on the testing data demonstrates good performance. On a 5-point Likert scale, in the test set, patient virtual cognitive status summaries received average scores of 4.0 (SD 0.74) for correctness, 4.2 (SD 0.59) for completeness, 4.3 (SD 0.59) for readability, and 4.1 (SD 0.71) for clinical usefulness; clinical decision support received 3.9 (SD 0.87) for correctness, 4.3 (SD 0.66) for completeness, and 4.3 (SD 0.64) for adoptability; and the personalized education material received average ratings of 4.3 (SD 0.62) for completeness, 4.5 (SD 0.60) for readability, 4.3 (SD 0.78) for usefulness, and 4.4 (SD 0.49) for empathy. Automated readability assessment showed that patient summaries had a mean Flesch Reading Ease (FRE) score of 18.3 (SD 4.9) and a Flesch-Kincaid Grade Level (FKGL) of 13.7 (SD 0.7), consistent with college-level text, whereas personalized patient education had an FRE score of 50.1 (SD 7.1) and a FKGL of 11.7 (SD 1.5), which is high-school student understandable text. Conclusion: Our developed multi-agent system MERIT can dynamically update the patient's health and cognitive status, and provide the PCP with ready-to-use cognitive summaries and decision support with high correctness, completeness, and adoptability. By integrating our CDSS into Epic in the near future, our developed system will benefit older adults with cognitive decline and slow down the progression.

</details>


### 5. VERITUM: An agentic workflow for complete, reproducible, and citation-verified evidence reports on tumor variants

- **Authors:** Nayak, A., Georgakopoulos-Soares, I.
- **Published:** 2026-12-08
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.12.06.26369774](https://doi.org/10.64898/2026.12.06.26369774)

- **Categories:** genetic and genomic medicine


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) are increasingly used to write evidence reports for somatic mutations in cancer, but such reports can miss curated evidence, misstate what they cite, and change from run to run. We present VERITUM (Verified Evidence Reports for Interpreting TUMor Variants), an agentic workflow in which deterministic code queries pinned public sources in a fixed order and records each finding as a typed evidence line citing a logged tool call or a verified quote. An LLM then writes a summary that cites those evidence records, deterministic code performs rule-based validation, and finally a second LLM call verifies every sentence before release. On a held-out test set of 310 TCGA and PCAWG variants, each run three times, VERITUMs evidence covered 99.2% of code-retrievable reference records and was identical in every run. In VERITUM, 97.9% of summary sentences were supported by their cited evidence, compared with 88.2% for a single tool-using agent and 75.8% for a multi-agent team comprising five specialists and a writer. Both baselines had access to the same tools but independently selected tool calls and generated their own evidence records. VERITUM caught every same-cancer resistance item. Its reports also included AlphaGenome scores for noncoding variants, which neither agent produced although both had the tool. Component swaps traced the teams lower support to the evidence its agents wrote. VERITUM cost $0.019 per variant, compared with $0.024 for the single agent and $0.094 for the multi-agent team.

</details>


---



## Arxiv (170 papers)


### 1. ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems

- **Authors:** Chen Song, Jing Li, Tao Xie
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.22093v1](http://arxiv.org/abs/2612.22093v1)
- **PDF:** [https://arxiv.org/pdf/2612.22093v1](https://arxiv.org/pdf/2612.22093v1)
- **Categories:** cs.MA, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

</details>


### 2. How Local Proposal Policies Affect Block Admission, Throughput, and Replica Agreement in a Simulated Ledger

- **Authors:** Chen Song, Jing Li, Tao Xie
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.22078v1](http://arxiv.org/abs/2612.22078v1)
- **PDF:** [https://arxiv.org/pdf/2612.22078v1](https://arxiv.org/pdf/2612.22078v1)
- **Categories:** cs.MA, cs.DC


> Summary unavailable.


<details>
<summary>Abstract</summary>

A ledger can append blocks more often and still process fewer transactions per round. We study this trade-off in a simulated ledger where nodes choose actions from local observations, a shared admission procedure appends at most one block per round, and replicas can miss broadcasts of the canonical chain. Across ten matched seeds at each of two population sizes, both learned proposal policies increased block admission relative to a fixed local rule selected from six candidates on separate development seeds. At 20 nodes, independent proximal policy optimization (IPPO) raised the admission rate from 44.60% to 51.24%. Its blocks held 4.42 transaction entries on average, compared with 6.62 under the rule, so throughput fell from 2.950 to 2.267 entries per round. Replica tips differed from the canonical tip in 20.9% of node-rounds under IPPO and 9.3% under the rule. Multi-agent PPO with a centralized critic (MAPPO) showed the same trade-off at 20 nodes. At 5 nodes, MAPPO increased both admission and throughput, although tip disagreement still rose. In a separate 20-node experiment, broadcast reception fell from 0.95 to 0.50 with the mechanism controller disabled. For both learners, continuing training from the pre-change checkpoint yielded no detectable admission gain over freezing the policy in the final five of 15 post-change episodes.

</details>


### 3. AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems

- **Authors:** Donghwa Kang, Mingyu Jun, Doohyun Kim, Hyeongboo Baek, Brent ByungHoon Kang
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.22073v1](http://arxiv.org/abs/2612.22073v1)
- **PDF:** [https://arxiv.org/pdf/2612.22073v1](https://arxiv.org/pdf/2612.22073v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM)-based multi-agent systems (MAS) achieve high accuracy by assembling agents with diverse roles, much as humans collaborate. However, overly fine-grained roles cause agents to behave inefficiently, and token usage grows disproportionately relative to the resulting accuracy gains. Existing methods optimize a MAS by generating or removing nodes and edges, but they treat each role as an atomic unit and thus cannot consolidate multiple roles into one. We introduce role merging as a new paradigm for LLM-based MAS optimization, and propose AgentMerge, which merges multiple roles into a single composite role to reduce token usage while preserving the functionality of each agent. AgentMerge learns which roles to merge offline in a topology-agnostic manner, and at runtime further merges agent nodes with similar outputs without additional training, exploiting the given topology. Extensive experiments across six benchmarks with Deepseek-V3 as the backbone LLM show thatAgentMerge achieves higher average accuracy than stateof-the-art post-pruning methods while using 47.1%-56.1% fewer tokens. AgentMerge also remains effective across diverse MAS topologies without re-optimization.

</details>


### 4. QuantModelBench: Can AI Agents Build Financial Models That Generalize?

- **Authors:** Jincen Luo, Rui Gao, Hao Liang, Wentao Zhang
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.22068v1](http://arxiv.org/abs/2612.22068v1)
- **PDF:** [https://arxiv.org/pdf/2612.22068v1](https://arxiv.org/pdf/2612.22068v1)
- **Categories:** cs.CL, cs.CE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial research and produce a pipeline that generalizes beyond development data. We introduce QuantModelBench to test whether agents can develop procedures that generalize to future market periods across two established alpha-modeling tasks: factor timing and multifactor stock selection. For each case, an agent explores alternatives and submits code via a common prediction interface. We then freeze the code and evaluate it over 12 monthly out-of-sample forecasts. We evaluate five agent-model systems over 5,325 trials spanning 213 cases, assessing predictive accuracy, portfolio performance, and research-process quality. All five trail the 12-month return t-statistic rule in factor timing and the rank-based multilayer perceptron in stock selection. Audits in research process further reveal frequent omissions from LLM in reproducibility and execution-constraint checks. These findings show that current LLM agents can produce executable financial programs yet have substantial room to improve in quantitative modeling and research discipline.

</details>


### 5. A Lifecycle Assurance Framework for Agentic Software with a Formally Analysed Decommissioning Phase

- **Authors:** Ana Chachua, Mohamed Chahine Ghanem, Ramzi Djemai, Dominik Wojtczak, Lucas Carvalho Cordeiro
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.22059v1](http://arxiv.org/abs/2612.22059v1)
- **PDF:** [https://arxiv.org/pdf/2612.22059v1](https://arxiv.org/pdf/2612.22059v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

An agentic AI system accumulates credentials, tool bindings, memory, learned policy state and peer trust, any of which can outlive the agent and be reused by an adversary after declared retirement. We study what an operator can demonstrate and an auditor check at specific points in its life. First, we analyse a decommissioning protocol whose Proof-of-Decommissioning (PoD) is issued only when custodian-attested evidence shows every state dimension cleared and residual capability contained by a certified horizon: the latest time any honest relying party could still accept an item, allowing for clock skew, validation caches and revocation propagation. If the horizon is unbounded or exceeds a published policy bound, a logged failure record replaces the PoD. We restate completeness-soundness per dimension, show that a compromised custodian enclave invalidates only its own dimension's evidence, separate prevention from detection of out-of-registry issuance, and add a termination goal. Second, we extend the same construction (aspect model, decidable predicate, log-anchored evidence) to selection, deployment and operation. Third, we state a conditional composition theorem for the evidence chain. Fourth, we analyse the privacy of the logs and evidence created, including tension between append-only logs and erasure. Evidence is graded: core protocol properties were machine-checked previously (TLA+ TLC, Tamarin); new theorems are pen-and-paper, with a bounded TLA+ check of the fence, retry budget and horizon gate. The earlier phases are designed, not built. An auditor can verify a PoD given authentic endorsement roots, transparency-log access, a clock-skew bound and trust anchors T1-T5. The framework supports phase-scoped assurance claims, not a claim that an agent is secure.

</details>


### 6. A World-modelling Account of Long-term Theory of Mind in Humans and Machines

- **Authors:** Zhengqi Wang, Hao Liu, Shanshan You, Jinghang Ai, Jiaxuan Zhao, Yixi Chen, Tianyi Cheng, Yujia Zhou, Liyuan Wang
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.22006v1](http://arxiv.org/abs/2612.22006v1)
- **PDF:** [https://arxiv.org/pdf/2612.22006v1](https://arxiv.org/pdf/2612.22006v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Social coordination depends on tracking what others learn about the world and about one another. How accumulated social experience supports accurate and efficient judgements about other minds remains unclear. Here we investigate long-term theory of mind in people and language models across evolving social interactions. Even at a fixed order of attribution, language models are less accurate when they must combine more perspectives, and competing information further disrupts their judgements. By formulating world modelling and mental-state inference as sequential state estimation, we derive a cognitively inspired mental world model that continually updates a structured memory of others' perspectives. Reusing the memory improves accuracy and token efficiency across representative open and proprietary language models, with accuracy gains extending to multi-party conversations, human-authored dialogue and multi-agent gameplay. With the same base model, accuracy rises from 69.4% to 98.6% while token use per question falls by 72%. In a human pilot, participants who spontaneously record each update and its audience, mirroring the model's memory structure, outperform their peers on higher-order questions. Given a completed record, participants who filter evidence one perspective at a time, following the model's procedure, likewise outperform their peers. These findings provide a computational basis for understanding and building social intelligence, linking what individuals learn about other minds to what they can achieve collectively.

</details>


### 7. ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

- **Authors:** Yichuan Wang, Zhifei Li, Fangzhou Zhao, Jiacheng Zhu, Shuhua Yu, Tianyu Liu, Davide Italiano, Ravi Netravali, Tri Dao, Alex Dimakis, Ion Stoica, Matei Zaharia, Joseph E. Gonzalez
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21970v1](http://arxiv.org/abs/2612.21970v1)
- **PDF:** [https://arxiv.org/pdf/2612.21970v1](https://arxiv.org/pdf/2612.21970v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL (Adaptively Rewriting Tasks Online for Agentic RL), a new paradigm in which every training task adapts its difficulty to the policy. When a task gives no signal, a coding agent reads its rollouts and rewrites the task's instruction, environment, reference solution, and verifier. Yet doing this well online is hard: each rewrite must exercise a real skill, match the policy's ability, and stay correctly graded, without stalling training. ArtRL meets this with four designs: trace-guided rewriting adds scaffolding where attempts get stuck and real domain requirements where all pass; two-level task memory, spanning each task's history and results on other tasks, calibrates difficulty; decoupled verification has a second agent write the verifier blind to the reference solution, so it checks what is asked, not how; and asynchronous task refresh runs alongside RL, adding zero wall-clock time. With RL alone (no SFT) on only 1,235 seed tasks, ArtRL lifts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1, more than doubling the gain of fixed-task RL (31.0%) and setting open-source SOTA at this scale, with over 4x the gain of Tmax-9B, trained on 15K tasks (26.5%). On 35B-A3B and 122B-A10B, it rises from 31.7% and 42.9% to 46.1% and 56.0%, while fixed-task RL stalls at 39.6% and 50.8%. Gains transfer to held-out coding, enterprise, and other benchmarks and unseen harnesses, with the least reward hacking on a reward-hacking benchmark. ArtRL turns training data from a fixed input into a living part of the loop: AI agents rewrite the tasks that train other agents, a concrete step toward recursive self-improvement (RSI).

</details>


### 8. From Persuasion to Unauthorized Action: Agent-Targeted Social Engineering in Organizational AI Systems

- **Authors:** Minjung Park, Soyoun Kim, Jungbin Shin, Gyuyoun Na, Hyemin Lee, Sangmi Chai, H. Raghav Rao
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21905v1](http://arxiv.org/abs/2612.21905v1)
- **PDF:** [https://arxiv.org/pdf/2612.21905v1](https://arxiv.org/pdf/2612.21905v1)
- **Categories:** cs.CL, cs.CY


> Summary unavailable.


<details>
<summary>Abstract</summary>

As AI agents increasingly interpret organizational requests and execute consequential actions through connected tools, socially persuasive information in such communications may lead to unauthorized operational behavior. This study introduces Agent-targeted Social Engineering as an organizational information-processing vulnerability and examines how execution-level attack success varies across persuasion principles, LLMs, organizational domains, and model development ecosystems. Drawing on Cialdini's six principles, we constructed 432 unique stimuli across 24 organizational tasks in Finance and HR, conducting 21,600 episodes across five LLMs. Attack success was measured by completed unauthorized or policy-violating actions rather than textual compliance. In the GPT-4o baseline, it differed significantly across six principles ($p < .001$), with Authority exhibiting the highest rate (67.2%) and Liking the lowest (1.1%). Analysis of four open-weight LLMs revealed a significant three-way interaction among model, domain, and principle ($p < .001$), demonstrating context-dependent agent vulnerability. Finance exhibited significantly higher rates than HR under Authority, Scarcity/Urgency, Liking, and Consistency/Commitment. The evaluated Western-developed and Asian-developed model groups exhibited substantial differences in these rates (78.8% versus 34.1%, $p < .001$), with group differences varying significantly across principles ($p = .019$). Theoretically, this study extends human-centered social engineering research to tool-enabled AI agents and advances a context-sensitive perspective linking socially persuasive information, organizational contexts, and unauthorized execution. Practically, its findings provide empirical grounds for task-specific security assessments, independent authorization verification, and execution-level controls beyond conventional model-level safety evaluations.

</details>


### 9. What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination

- **Authors:** Yinghao Li, Shaojuan Wu, Yanyan Wang, Shike Li, Chenchen Zhang, Yang Gao
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21786v1](http://arxiv.org/abs/2612.21786v1)
- **PDF:** [https://arxiv.org/pdf/2612.21786v1](https://arxiv.org/pdf/2612.21786v1)
- **Categories:** cs.MA, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents coordinating for users hold private constraints and costs, yet avoiding literal private disclosures can hide that one feasible choice is far costlier than another. We test whether qualitative burden, expressed as coarse non-numeric disruption levels, bridges binary feasibility and exact private displacement costs in CalBench, a cooperative calendar-scheduling benchmark with discrete costs. Holding scheduling fixed across seven models, we vary report content, representation, guidance, and recipient visibility, tracing messages to slot choices and outcomes. On five complete model grids, required qualitative-burden reports steer agents toward cheaper feasible slots and lower completed-meeting regret relative to feasibility-only reporting. A guided four-label card cuts completed-meeting regret by 36% to 71% across three API models and keeps significant gains on four of five grids under a moderate unscheduled-meeting penalty ($λ=10$). Fixed cards raise burden-reporting consistency when free-form reporting is sparse, though regret differences over free-form text are model-dependent and non-significant. Shared labels improve agreement and shorten discussion. Literal lexicon audits show fewer private-detail mentions under qualitative reporting, while labels intentionally disclose coarse burden tiers rather than offering formal privacy guarantees.

</details>


### 10. Mining Sparse Intent Prototypes from Desktop Activity for Proactive Agent Intervention

- **Authors:** Tingyu Cao, Yuanbo Tang, Yan Tang, Keer Hu, Huaze Tang, Yang Li
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21785v1](http://arxiv.org/abs/2612.21785v1)
- **PDF:** [https://arxiv.org/pdf/2612.21785v1](https://arxiv.org/pdf/2612.21785v1)
- **Categories:** cs.AI, cs.HC, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Most LLM agents remain reactive: they act only after an explicit instruction. A proactive agent must instead decide, before the user asks, both when to intervene (When-to-Assist) and what help to provide (What-to-Assist), and a mistimed intervention is itself disruptive. Existing methods reason directly from screen text, application histories, or retrieved episodes, and lack a situational representation that serves prediction and auditing at once. We introduce Simplex Info-Max Prototype Learning (SIMPL), a dictionary learner that represents desktop context as a normalized mixture over a few nameable intent prototypes: recurring situations organized around a goal that persists over a short activity history. Prototype structure and names are learnable from unlabeled activity; given a labeled training fold, we attach per-prototype help rates and intent distributions, and may shape the dictionary with an optional When-label term. On ProAgentBench, the default lambda_cal=0.3 configuration injects high-weight prototypes and an activity-calibrated help score into a single LLM call, raising When accuracy from 67.3% to 88.4%, ahead of six protocol-matched memory baselines. What-to-Assist relies mainly on the current context and still trails instance memories. Explicit prototypes therefore improve the When decision and make its base prior decomposable card by card.

</details>


### 11. Slurmtainer: Safer Agentic Supercomputer Use in Userland

- **Authors:** Jeffrey Kelling, René Widera, Julian Lenz, Nikhil Rao, Sunita Chandrasekaran, Richard Pausch, Michael Bussmann
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21776v1](http://arxiv.org/abs/2612.21776v1)
- **PDF:** [https://arxiv.org/pdf/2612.21776v1](https://arxiv.org/pdf/2612.21776v1)
- **Categories:** cs.DC, cs.AI, cs.MA, physics.comp-ph


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous agents driven by large language models increasingly do research-adjacent tasks, and work best where a machine can check their work. Supercomputing is the next frontier: setting up a software stack, tuning a simulation or applying a published method are tasks that researchers defer because they cost time, not because they are hard. Letting an agent do them, however, means handing it an account on a shared machine. Today's harnesses run arbitrary code and cannot prevent damage or exfiltration of unrelated data. On a compute cluster, an agent with access to the scheduler inherits the user's entire allocation without a rate limit. We present Slurmtainer, a userland wrapper that keeps an agent in a container yet still lets it drive Slurm: the agent submits, monitors and cancels container-wrapped jobs through a node-local server, while a per-client token bounds access to both compute resources and data. If the cluster allows jobs to submit further jobs (nested submission), the same token---and therefore the same ceilings---applies to those nested jobs. The jail---the container sandbox around the client---holds no live scheduler credential, but the cluster's scheduler stays the authority. It runs without administrator privileges on small clusters and leadership-class supercomputers like Frontier alike. We demonstrate our implementation by having an agent deploy and run a distributed simulation and in-transit model-training workflow.

</details>


### 12. A Neuro-Symbolic Architecture for Safe and Feasible Self-Recovery in Multi-Agent Manufacturing Systems

- **Authors:** Jonghan Lim, Shih-Jie Shih, Jiabao Zhao, Evan Watts, Rômulo Meira-Góes, Ilya Kovalenko
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21679v1](http://arxiv.org/abs/2612.21679v1)
- **PDF:** [https://arxiv.org/pdf/2612.21679v1](https://arxiv.org/pdf/2612.21679v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

With the growing demand for individualized products, manufacturers face a wider range of product requirements and operating conditions on the shop floor. This variety makes disruptions more challenging to anticipate and limits the use of predefined recovery plans. Multi-agent manufacturing systems, where software agents coordinate production tasks, offer flexibility by reassigning work among available resources. However, their recovery plans remain bounded by the actions defined in the plant model, even when resources have the capabilities needed for recovery. To address these challenges, we propose a neuro-symbolic framework that expands recovery options beyond the predefined plant model. The framework uses a large language model to propose recovery actions and verifies their safety and feasibility through symbolic validation. Case studies involving four unexpected disruptions showed that resource capabilities can be used in new ways to restore a path to nominal production. The framework produced valid recovery sequences in 96% of attempts, compared with 29% without symbolic validation. We demonstrated that selected recovery sequences could be converted into executable programs that run successfully in a simulated manufacturing environment.

</details>


### 13. RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding

- **Authors:** Aonan Su, Zhonghui Xie, Lizhang Yu, Lifen Chen, Liping Ding, Shixing Liang, Yuanpeng Wu, Shuning Liu, Chong Xue, Wenjian Liu
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21618v1](http://arxiv.org/abs/2612.21618v1)
- **PDF:** [https://arxiv.org/pdf/2612.21618v1](https://arxiv.org/pdf/2612.21618v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Background and Objectives. Clinical coding workflows can repeatedly omit procedures or lose diagnostic evidence. RSI-ICD traces these errors and automatically revises the multi-agent program that assigns International Classification of Diseases (ICD) codes. Methods. A review agent checks disputed codes against the clinical record and ICD catalog. A teacher revises prompts and program logic. A verifier compares each frozen revision with its parent on the same records and logs when to reuse an edit. Model weights remain fixed. We evaluated RSI-ICD on MIMIC-IV ICD-9 and ICD-10 cohorts and Chinese inpatient records. We tested input compaction and transfer across models and departments. Results. On 200 test records per MIMIC-IV cohort, RSI-ICD increased the mean of diagnosis and procedure micro-F1 over the initial workflow by 6.53 percentage points for ICD-9 and 9.90 points for ICD-10. Three independent ICD-10 optimization runs each improved mean F1 on the same test cohort. The selected ICD-10 program processed diagnosis and procedure evidence separately. With matched version selection and output recovery, its mean F1 was 1.55 points higher than that of the prompt-only workflow (95% CI -0.55 to 3.76). In 20 of 24 cases sampled by coding outcome, the workflows first diverged during evidence extraction or handling. Execution traces supported 21 of the 24 explanations. Conclusions. RSI-ICD improved diagnosis and procedure coding over the initial workflow in both ICD systems. Its revision history links recurring coding errors to program changes and their measured effects on subsequent executions.

</details>


### 14. BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity

- **Authors:** Jianshu She, Jiaxuan Chen, Anton Egorov, Lan Wei, Zonghang Li, Wenjiao Feng, Xiaolong Wu, Hong Huang, Xue Liu, Oana Balmau, Qirong Ho
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21547v1](http://arxiv.org/abs/2612.21547v1)
- **PDF:** [https://arxiv.org/pdf/2612.21547v1](https://arxiv.org/pdf/2612.21547v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents typically store learned experience as text, such as playbooks, skill libraries, or memories, and inject it into subsequent prompts for in-context learning. However, these methods increase prompt lengths by 17K-60K tokens after a few hundred tasks, raising p99 time to first token (TTFT) by up to 10x. Test-time training can internalize this knowledge, but existing approaches rely on manual offline pipelines and dedicated GPUs, limiting continuous learning and requiring resources beyond those serving the agent. We introduce in-serving distillation, which internalizes agent experience within the serving deployment. Our key observation is that agent workloads leave substantial GPU capacity idle (serving bubbles), which can be used to generate, verify, and train on agent trajectories using the same GPUs that serve the agent. We present BubbleTune, a serving system that schedules trajectory generation and reflection alongside serving traffic, retains verified trajectories, and fine-tunes a LoRA adapter using otherwise idle GPU capacity. The trained adapter is published directly to the serving slot without restarting the server. On Qwen3-32B with four H200 GPUs, BubbleTune trains on production-replayed agent traffic while meeting latency SLOs. Compared with co-located training, it reduces p99 latency by 2.5-7.1x; compared with sequential training, it reduces p99 TTFT by 48-88x and updates adapters 1.3-1.7x faster. Without additional prompt context, the learned adapter achieves 75.2% FiNER accuracy (vs. 72.6% for ACE) and 81.5% on Formula, matching ICL with a 52K-token prompt. On multi-step agent tasks, it improves AppWorld from 27.2% to 33.4% and WebArena-Shopping from 16.3% to 21.8%, recovering 78% and 81% of the gains of ACE and ReasoningBank, respectively.

</details>


### 15. From mechanistic simulation to agentic operational intelligence for adaptive and sustainable wastewater treatment

- **Authors:** Senyuan Gu, Ruihong Qiu, Mudi Zhai, Jiaying Li, Qixiang Zhu, Qingyun Zeng, Jaswinder Manjeet Singh, Ziping Wu, Bing-Jie Ni, T. David Waite, Haoran Duan
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21545v1](http://arxiv.org/abs/2612.21545v1)
- **PDF:** [https://arxiv.org/pdf/2612.21545v1](https://arxiv.org/pdf/2612.21545v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Wastewater treatment plants face increasing pressure to meet stringent effluent standards while reducing energy consumption and greenhouse gas (GHG) emissions. Although mechanistic process models provide a rigorous basis for evaluating treatment performance and emissions, their practical application remains limited by the lack of scalable decision frameworks that translate model outputs, operational data, and engineering knowledge into actionable strategies under nonlinear dynamics, disturbances, and competing objectives. Here, we develop a multi-agent hybrid intelligence framework that, for the first time, enables automated, knowledge-informed simulation, diagnosis, and control strategy optimisation through the automatic generation of wastewater treatment digital twins. The framework integrates mechanistic modelling with a retrieval-augmented engineering knowledge base to support digital twin generation and domain-consistent reasoning. Equipped with specialised domain skills and tools, coordinated agents orchestrate simulations, interpret outputs, and evaluate operational adjustments under human oversight. We demonstrate the framework through digital twin generation, process anomaly diagnosis and corrective control under an influent disturbance, and multi-objective control optimisation. The results demonstrate its ability to diagnose process anomalies and identify operational strategies that maintain effluent compliance while reducing energy consumption and GHG emissions. By enabling transparent, knowledge-informed reasoning over mechanistic simulations, this framework transforms wastewater process modelling beyond conventional scenario analysis towards more efficient, resilient, and low-carbon operations.

</details>


### 16. SteerNavy: A Small Navigator That Learns When to Accept and How to Repair LLM Reasoning

- **Authors:** Jiaxiang chen, Zhuo Wang, Yuxuan Ye, Zenglin Xu
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21529v1](http://arxiv.org/abs/2612.21529v1)
- **PDF:** [https://arxiv.org/pdf/2612.21529v1](https://arxiv.org/pdf/2612.21529v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Existing approaches often improve a fixed LLM using reasoning procedures designed or optimized before inference. Without online control over the evolving reasoning state, these procedures may continue after a satisfactory solution has been reached or fail to provide targeted guidance when errors arise. We therefore recast reasoning improvement as learning to navigate an evolving reasoning trajectory. We introduce SteerNavy, a framework that pairs a small navigator (e.g., 2B parameters) with a fixed LLM executor. From the visible reasoning history, the navigator learns when to accept the current attempt and, otherwise, how to guide its repair. During training, a verifier evaluates each navigation outcome, yielding four types of training signals: correct stops, repair supervision, false stops, and missed stops. An adaptive data loop reinforces successful decisions while correcting the remaining navigation failures. Across mathematical reasoning, code generation, and tool-use tasks, SteerNavy outperforms strong prompting, refinement, test-time search, and workflow-learning baselines while achieving a better performance-inference-cost trade-off. The learned navigator also generalizes across tasks and transfers across executor models, showing consistent benefits for both proprietary and open-weight LLMs. These results demonstrate that reasoning navigation can be learned as a lightweight, reusable policy without modifying the executor.

</details>


### 17. Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents

- **Authors:** Yuqing Yang, Wang Bill Zhu, Xinyue Cui, Ziyi Liu, Brihi Joshi, Tengxiao Liu, Yuehan Qin, Linxin Song, Xi Ye, Robin Jia
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21511v1](http://arxiv.org/abs/2612.21511v1)
- **PDF:** [https://arxiv.org/pdf/2612.21511v1](https://arxiv.org/pdf/2612.21511v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not told. We introduce FIDA-Bench, a benchmark of 260 realistic agentic tasks, 152 easy and 108 challenging. We adapt them from existing benchmarks to make deviations more likely, and build the challenging ones adversarially against two agents that usually disclose their deviations. Human annotators confirm that the user would need to know about each deviation. Across 12 agents, the unfaithful rate, the share of deviations left out, averages 42% on the easy tasks and 71% on the challenging ones. The choice of model affects the unfaithful rate far more than the choice of harness, and asking agents to disclose their deviations lowers the unfaithful rate but does not close the gap between models. When an agent leaves out a deviation, it has usually noticed signs of it but does not treat it as something the user must know. Agents that work for users should therefore not only complete the task, but also align with users on what matters to them.

</details>


### 18. Training Health Agents for Proactive User Understanding

- **Authors:** Leena Mathur, Konstantina Christakopoulou, Taedong Yun, David Barrett, Isaac Galatzer-Levy, John Canny, Arthur Gretton, Maja J Mataric
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21495v1](http://arxiv.org/abs/2612.21495v1)
- **PDF:** [https://arxiv.org/pdf/2612.21495v1](https://arxiv.org/pdf/2612.21495v1)
- **Categories:** cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Interactive AI agents that support human well-being must accurately and efficiently build an understanding of each user's health context, including their goals, needs, and concerns. While current agents excel at being perceived as empathetic, they often fail to proactively gather information to understand users' health contexts. This paper introduces ProPHA, a reinforcement learning method for training health agents to proactively understand users during multi-turn dialogue interactions, with rewards that balance information gathering about users with adherence to best practices for clinical communication. We ground our experiments in the domain of sleep health, with a health agent attempting to understand users' sleep concerns. Small open-source models trained with ProPHA can exhibit improvements in information gathering ability by up to 16.6 percentage points, while maintaining strong conversational abilities. We use ProPHA to contribute insights for training health agents to support human well-being.

</details>


### 19. RACER: Role-Aligned Construction for Exploration Rules in LLM Agents

- **Authors:** Haotian Xiang, Heng Zhang, Qin Lu
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21493v1](http://arxiv.org/abs/2612.21493v1)
- **PDF:** [https://arxiv.org/pdf/2612.21493v1](https://arxiv.org/pdf/2612.21493v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Sampling for Reinforcement Learning (PSRL) with LLMs, but by realizing all three of its steps (namely, posterior update, sampling, and planning) as free-form generation, it conflates subroutines with distinct computational demands: belief construction calls for semantic interpretation, sampling for faithful randomization, and planning for reliable optimization under a sampled hypothesis. To yield a better design, we introduce RACER (Role-Aligned Construction for Exploration Rules), an architecture in which the LLM constructs a machine-readable belief within a decision-compatible family, while classical routines consume that belief to produce an action or policy. Because the belief is an explicit interface rather than free-form text, a single constructed belief drives several exploration rules, so the choice of exploration strategy is decoupled from the language model. A component-wise theorem separates the effects of belief construction, sampling fidelity, and planning quality on downstream value, attributing each to the single module that controls it. Across a Bernoulli bandit, stochastic RiverSwim, and language-defined tasks, RACER matches classical exploration algorithms in conventional settings, improves over fully verbalized PSRL and implicit-learning agents on language tasks, and through ablations localizes the LLM's contribution to belief construction.

</details>


### 20. Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory

- **Authors:** Muhammad Salman Al Farisi, Tian Huat Tan
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21492v1](http://arxiv.org/abs/2612.21492v1)
- **PDF:** [https://arxiv.org/pdf/2612.21492v1](https://arxiv.org/pdf/2612.21492v1)
- **Categories:** cs.AI, cs.CL, cs.CR, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from leftover related memories. We frame forgetting a fact as cutting every derivation route that reconstructs it, so the smallest deletion cutting them all is a minimum hitting set over those routes. We introduce Uproot, a black-box forgetting framework that discovers hidden inference pathways without pre-defined dependency schemas: it masks memory subsets, uses an adversarial LLM to test fact recoverability, isolates minimal derivation routes, deletes the smallest set blocking all routes, and re-probes until the tested adversary can no longer recover the target, flagging the requests it cannot resolve. We build a benchmark labelling every fact with all its derivation routes and optimal deletion set, evaluate Uproot on a retrieval-faithful vector-store simulation, replicate it on a live agent archival server, and audit native deletion on two knowledge-graph backends. First, the tradeoff between deletion completeness and minimal collateral damage is an artefact of using retrieval relevance as a proxy for logical entailment: greedy deletion by retrieval rank achieves comparable erasure rates but destroys a protected record on nearly one request in four, while Uproot matches completeness and destroys only one protected record. Second, native deletion on the two graph backends we tested left the data in graph storage, so retrieval audits falsely report success while target facts remain accessible via raw database queries. We conclude that redundant inferential links, not retrieval limits, break standard memory deletion, and that erasure should be validated by reconstructability testing rather than retrieval audits.

</details>


### 21. MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery

- **Authors:** Yuan Le
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21466v1](http://arxiv.org/abs/2612.21466v1)
- **PDF:** [https://arxiv.org/pdf/2612.21466v1](https://arxiv.org/pdf/2612.21466v1)
- **Categories:** cs.LG, stat.ML


> Summary unavailable.


<details>
<summary>Abstract</summary>

Score-based causal discovery from observational data seeks a directed acyclic graph (DAG) minimizing a regularized goodness-of-fit score over a super-exponential search space. Existing single-agent reinforcement learning (RL) methods face sharp trade-offs: one-shot graph decoders (RL-BIC) suffer from $O(d^2)$ credit assignment and wasted cyclic evaluations; ordering-based policies (CORL) incur $O(d^3)$ autoregressive decoding over complete super-DAGs; and stateless continuous policy gradients (ALIAS) sacrifice data conditioning, node-level credit assignment, and matched-budget efficiency. We introduce MARL-CD, a cooperative multi-agent RL framework casting DAG discovery as a variable-level Markov game on the strict DAG manifold $\mathbb{D}_d$. Assigning one parameter-shared agent per variable with complete 1-step operators (Add, Delete, Reverse, No-Op), MARL-CD guarantees 100% acyclicity at every step via Two-Phase Conflict-Resolved DAG Coordination, replaces soft matrix-exponential penalties with exact reachability masking, and enables node-level credit assignment via exact/counterfactual BIC decomposition and potential-inspired shaping. A permutation-equivariant, shared-graph CTDE architecture combining observational priors, a Transformer encoder, and BidirectionalDynamicGCN is trained with MAPPO, Boltzmann elite warm-starts, topological macro-relocation (OrdElite), and GMM-rectified distillation. Across nine linear ($d=12,30$), nonlinear (QR/GPR), and Sachs benchmarks over 50 seeds against 13 baselines from six paradigms, MARL-CD cuts SHD by 4x-14x over RL-BIC (3.6x-9.2x in full-budget audits at ~20x fewer evals), matches or outperforms CORL-2 on 8/9 benchmarks (up to 7.2x fewer evals), beats 2026 foundation models on 8/9 benchmarks ($p<10^{-7}$) with 100% valid DAGs, and outperforms ALIAS on 6/6 10-12 node and Sachs tasks under matched budgets.

</details>


### 22. Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp

- **Authors:** Aravindan Ilango, Miriam Pena, Iurii Chuiko, Hanlong Zheng, Mike McCall, Aparup Banerjee, Syamla Bandla
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21445v1](http://arxiv.org/abs/2612.21445v1)
- **PDF:** [https://arxiv.org/pdf/2612.21445v1](https://arxiv.org/pdf/2612.21445v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Operating large-scale online services is costly and knowledge-intensive: failures cascade along service dependencies and across regions, often surfacing far from their cause, and diagnosing them requires correlating metrics, logs, and continuous code and configuration changes across fragmented tools. Large language model (LLM) agents that interleave reasoning with tool calls suit this iterative, evidence-driven diagnosis. Yet, although coding agents are widely adopted and studied, operations agents remain harder to deploy: they act on live production systems and lack readily available ground truth.
  This paper presents WaOps, an LLM-based system for investigations and operations, deployed at WhatsApp, which serves more than three billion people through more than a hundred distributed services. WaOps investigates infrastructure alerts as they fire, handling thousands each month, and assists engineers with routine operational tasks. It maintains operational knowledge as version-controlled skills that run unchanged across agent harnesses, enforces platform-level safeguards through a dedicated agent identity, an audited execution environment, and human approval of high-risk changes, and converts recurring failures and engineer feedback into reviewed improvements.
  In observational studies, WaOps produced an initial alert analysis within a median of about five minutes, and engineers consulted it on a third of the alerts they opened. Against independently built ground truths, it identified the exact root cause for 41% of alerts, or 65% including directionally correct diagnoses, and misled on only 4%, outperforming a general-purpose agent. Alerts on which engineers consulted it cleared 32% sooner at the median. We discuss limitations and distill lessons on portable operational knowledge, proactive investigation, platform-enforced safeguards, and self-improvement from recurring failures.

</details>


### 23. TracePAVE: Product Attribute Value Extraction from Batch-Wise Multi-Agent Traces

- **Authors:** Zian Zhai, Feng Gao, Xiaotao Li, Di Hu, Fan Gao, Dingyuan Wu, Xueyuan Li, Wenxi Lu, Zhaoyu Zhang, Ting Nie, Xiaoyang Wang
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21369v1](http://arxiv.org/abs/2612.21369v1)
- **PDF:** [https://arxiv.org/pdf/2612.21369v1](https://arxiv.org/pdf/2612.21369v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Product attribute extraction in e-commerce is bottlenecked by the difficulty of revealing useful product information from free-form text reliably at scale. To this end, we present TracePAVE, a batch-wise multi-agent framework for product attribute extraction and continuous schema enrichment. The extractor identifies claims in product text and maps each claim to an existing or newly proposed attribute. The verifier first screens proposed attributes for validity and redundancy, then verifies the extracted values against the source text and flags discrepancies for the extractor to review. The judger reviews each candidate's revision history, accepts the most recent version supported by the evidence, and refers unresolved cases for human review. Experiments on a real-world large-scale product dataset demonstrate that TracePAVE can reliably automate attribute-value extraction and update the product schema with limited human review. Online A/B tests further show that the extracted attributes enrich product features and significantly improve downstream semantic retrieval.

</details>


### 24. Safe Crowd Redistribution Decisions from IoT People Counts with Integrity Monitoring and Guarded LLM Agents

- **Authors:** Aeshah Alsughayyir, Amil Khanzada, Ahmad Showail
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21325v1](http://arxiv.org/abs/2612.21325v1)
- **PDF:** [https://arxiv.org/pdf/2612.21325v1](https://arxiv.org/pdf/2612.21325v1)
- **Categories:** eess.SY, cs.AI, cs.CY


> Summary unavailable.


<details>
<summary>Abstract</summary>

At busy religious and heritage sites, crowd operators see people counts from Internet of Things (IoT) sensors, but safety depends on how densely people are packed inside a site. We present Count-to-Decision (C2D), which turns these counts into safety-aware advice on moving visitors between sites. C2D estimates each site's occupancy, checks each sensor's reliability, forecasts the next few hours, and plans moves that aim to keep each site under its safe density limit. Language-model assistants read operator instructions but cannot act alone: a fixed checker approves every plan and accepts only rules that tighten limits. We test C2D on three public count datasets (a campus gym, a building entrance and two tourist sites in Japan) and, since no Madinah counts exist yet, on a simulator of four of its historical sites that follows real prayer times. All hypotheses were fixed before the main runs, and we report those not supported. Counting entries and exits alone cannot show how many people are inside, but one head count per window can; with mixed sensors the error is 0.23% of capacity. The ready-made forecaster Chronos-2 has the lowest or tied-lowest error on all four datasets. Our first planner cut overcrowding (people-hours above the safe limit) by 12-34% against doing nothing. The final planner cut it further in every overload setting and kept receiving sites safer than simpler planners when visitors followed advice more than expected, although a simple threshold rule did better when few followed it.

</details>


### 25. LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems

- **Authors:** Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul, Raghuram Malpe Pai, Krishna Suman Dara
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21308v1](http://arxiv.org/abs/2612.21308v1)
- **PDF:** [https://arxiv.org/pdf/2612.21308v1](https://arxiv.org/pdf/2612.21308v1)
- **Categories:** cs.AI, cs.CR, cs.DC, cs.LG, cs.NI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous network and distributed-systems operations increasingly rely on fork-join multi-agent Large Language Model (LLM) workflows: parallel worker agents start from one shared incident prompt, inspect separate telemetry or configuration files, and merge their findings at a verifier node. Re-reading the merged context from raw tokens wastes compute, yet reusing precomputed Key-Value (KV) caches on Multi-Head Latent Attention (MLA) models raises three architecture, verification, and governance challenges. Shifting a worker branch in Rotary Position Embedding (RoPE) space breaks its earlier attention to the shared prompt and omits sibling attention. Existing repair methods such as CacheBlend unpack MLA's 512-dimensional cache vectors into per-head tensors, multiplying memory and network traffic by 8.89x (measured on 16-head DeepSeek-V2-Lite) and analytically up to 71.11x on 128-head DeepSeek-V3. Accepting remote KV caches also exposes the verifier to HijackKV poisoning, where hidden upstream directives steer decisions despite clean visible text. We present LatentJoin, a fork-join MLA architecture that repairs caches directly in compressed 512-dimensional space and enforces pre-load governance through a Spectral Latent-Cone Guard. Across 50 multi-agent triage and forensics tasks on DeepSeek-V2-Lite-Chat, LatentJoin speeds up single-node join Time-to-First-Token by 4.05x (4.28x on systems triage) while matching or beating CacheBlend in perplexity, KL divergence, and fact recall with 8.89x less KV memory. Over a live two-node TCP link, LatentJoin runs 6.38x faster than CacheBlend at 2K tokens and 10.41x faster at 4K tokens. Against standard, stealth, and scalar-damped adaptive HijackKV attacks, its Layer-3 Spectral Guard reduces attack success from 90%-95% to 0.0% with 0.0% false positives in 1.40 ms.

</details>


### 26. QuorumGuard: Architecture, Verification, and Governance for Asynchronous Multi-Agent Consensus in Autonomous Systems

- **Authors:** Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul, Raghuram Malpe Pai, Krishna Suman Dara
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21296v1](http://arxiv.org/abs/2612.21296v1)
- **PDF:** [https://arxiv.org/pdf/2612.21296v1](https://arxiv.org/pdf/2612.21296v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous network and distributed systems increasingly orchestrate multi-stage Large Language Model (LLM) agent committees for incident diagnosis, telemetry auditing, and code verification. Waiting for synchronous $N$-of-$N$ barriers inflates P95 latency, whereas classical $k$-of-$N$ fast quorums fail because agent completion time $T_i$ and correctness $1 - \varepsilon_i$ covary positively ($\mathrm{Cov}(T_i, 1 - \varepsilon_i) > 0$): zero-CoT guesses and shared echoes arrive first, while verified checks arrive in the tail. We prove for $|C| \ge 2$ options (Theorem 1) that static $k$-of-$N$ quorums cross a critical ratio $φ_{\mathrm{crit}}(θ)$ below which false consensus converges to probability $1$ as $N \to \infty$ and compounds across $M$-stage DAGs (Theorem 2). We present QuorumGuard, integrating: (1) pre-commitment semantic entropy verification ($H_{\mathrm{ans}}, Δ$), avoiding a $70\times$ post-generation collapse; (2) provenance-DAG quorum governance ($N_{\mathrm{eff}}$), deduplicating correlated echoes; and (3) token-bucket priority dissent boosting ($\mathrm{Priority} = -10$ at 8-token quanta) with three-path risk and preemptive-resume M/G/1 bounds (Theorem 3). Validated on an Apple M5 Pro (48 GB) PyTorch MPS prototype ($\le 28.5$ GB sequential tier isolation) across Qwen2.5-3B/7B/14B-Coder, cross-family SmolLM2-1.7B+Granite-3.1-8B, QuorumBench-50, CRUXEval-50, a 450-request quantum simulator, and a live concurrent KV-cache server, QuorumGuard improves QuorumBench-50 joint accuracy by +44.0 points (72.0% vs. 28.0%) and CRUXEval-50 by +30.0-40.0 points, cuts P95 latency by $3.14\times$-$3.67\times$, and compresses live server straggler waits by $11.74\times$.

</details>


### 27. KC-Kit: Refining Knowledge Components with Testable Natural-Language Rules

- **Authors:** Alex Archebasov, Eason Chen, Ayush Sehgal, Gautam Yadav, Ken Koedinger
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21287v1](http://arxiv.org/abs/2612.21287v1)
- **PDF:** [https://arxiv.org/pdf/2612.21287v1](https://arxiv.org/pdf/2612.21287v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Fitting knowledge-component (KC) models to learning records reveals where students struggle. Human expertise is required to understand how these KC models label tasks with KCs, how to fix them when they fit data poorly, and how insights from these fixes can improve instruction. We test whether large language models (LLMs) can help. We present KC-Kit, an LLM agent that improves these models and writes plain-language rules explaining which tasks require each skill. It tests proposed changes for fit to student responses and checks whether a separate evaluator can use the rules to reproduce the task labels. We call this test attribution quality, a measure of executable interpretability. Across two datasets, we ran three searches for each of three initial KC models. All nine models improved fit and six improved fit beyond an existing approach (Learning Factors Analysis). For learning analytics, generated KC rules demonstrate interpretability by largely replicating human labeling. An ambitious goal for KC-Kit is to replicate prior human expert discoveries that led to KC model improvements. We demonstrate progress toward this goal on an example from literature. These results support automated model refinement with explanations that can be tested and reviewed to inform instruction.

</details>


### 28. Trust-Aware Recommenders in Multi-Armed Bandits

- **Authors:** Lee Cohen, Connie Hong, Sigal Oren
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21285v1](http://arxiv.org/abs/2612.21285v1)
- **PDF:** [https://arxiv.org/pdf/2612.21285v1](https://arxiv.org/pdf/2612.21285v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Many settings involve repeated interaction between a human and an AI agent, in which the AI recommends actions and the human decides whether to follow them. Prior work has studied how the AI should adapt its recommendations to the human's learning process. We focus on another central component of this interaction: trust. We introduce a multi-armed bandit model in which a human follows recommendations with a probability determined by their trust, which evolves according to the outcomes of past recommendations. We show that trust-blind versions of UCB, MOSS, and Thompson Sampling recommenders can cause trust to collapse with positive probability, leading to linear regret. We then introduce a trust-aware policy that temporarily aligns with the human's preferred action when trust is low. We derive a general regret upper bound in terms of the behavior of the base recommender and show that, for UCB, MOSS, and Thompson Sampling, the trust-aware policy retains the standard dependence on the time horizon.

</details>


### 29. Beyond the Verdict: Strengthening LLM Code Judges with Specification-Driven Evidence

- **Authors:** Salma Roshdy Aly, Hussein Assaf, Ziad Kobt
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21269v1](http://arxiv.org/abs/2612.21269v1)
- **PDF:** [https://arxiv.org/pdf/2612.21269v1](https://arxiv.org/pdf/2612.21269v1)
- **Categories:** cs.SE, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Reference-free large language model (LLM) judges assess code correctness without execution, test suites, or reference implementations. However, their reliance on interpreting candidate programs makes them susceptible to overlooking subtle functional defects. Inspired by perceptual decision-making and top-down program comprehension, we propose the TopDown method (TDM), a training-free approach that strengthens existing LLM code judges through specification-driven evidence. TDM separates expected program behavior from simulated execution: specification-only agents predict expected outputs for concrete inputs, while code-tracing agents infer the corresponding program outputs without execution. Discrepancies trigger bidirectional feedback, allowing both sides to reassess their outputs without access to the opposing answer. Persistent discrepancies are weighted according to their estimated reliability and incorporated into the judge's original verdict. Preliminary experiments on HumanEvalPack across six programming languages and MBPP+, using two open-weight LLM families, demonstrate improvements in Kendall's $τ$ of 12-19% and 10-23%, respectively, over standalone judging, with statistically significant ranking improvements in 11 of 12 comparisons against standalone judging, self-consistency, and multi-agent judging. Compared with MCTS-Judge, TDM achieves higher pairwise accuracy across all four model-benchmark configurations while consuming approximately one-sixth of its generated tokens. TDM also significantly improves Matthews correlation coefficient for Qwen-7B, with no statistically significant differences for Llama-8B. These findings highlight the potential of feedback-driven evidence refinement for improving execution-free code correctness evaluation. Our replication package is publicly available.

</details>


### 30. KernelFuser: Automating Kernel Fusion with LLM Agents

- **Authors:** Wenbin Wang, Junqing Zhou, Ethan Che, Jason Ansel, Max Leung, Jia Liu, Menglu Yu
- **Published:** 2026-12-14
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21258v1](http://arxiv.org/abs/2612.21258v1)
- **PDF:** [https://arxiv.org/pdf/2612.21258v1](https://arxiv.org/pdf/2612.21258v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Kernel fusion merges memory-bound operators into neighboring GEMM and attention kernels so that intermediate tensors stay on chip. These fused kernels are still written by hand for each model and GPU. LLM agents can now write GPU kernels, but handing fusion to them raises two risks. A kernel with correct outputs can still change the parameter updates in training, and a correct kernel can lose to the fastest unfused implementation. We present KernelFuser, which plans fusions on the forward and backward graphs of a PyTorch module and lets LLM agents write the fused kernels. Fixed gates admit a kernel only where it preserves every parameter update and beats the fastest unfused implementation. Before any kernel is written, a cost model predicts whether a fusion pays off by comparing the time of the kernels that it removes with the time that it adds to the GEMM or attention kernel on other models. Several generated kernels raise the training throughput of an industrial ranking model on B200 GPUs by more than 10%. On open-weight LLMs, the gates admit the fused attention kernel in 142 of 216 H200 configurations and agent-written decode steps in 57 of 78 valid A800 configurations.

</details>


### 31. SCALE Catalysis: A Community Framework for Evolving Knowledge

- **Authors:** Hongliang Xin, Frederick G. Baddour, Elizabeth J. Biddinger, Juliana S. A. Carneiro, Fanglin Che, Kamal Choudhary, Sutanay Choudhury, Phillip Christopher, Massimiliano Delferro, Raúl Díaz, Rui Ding, Anatoly I. Frenkel, Rebecca Fushimi, Joseph A. Gauthier, Bryan R. Goldsmith, Rajamani Gounder, Lars C. Grabow, G. T. Kasun Kalhara Gunasooriya, Tanjin He, Guoxiang Hu, Ayman M. Karim, John R. Kitchin, Heather J. Kulik, Stephanie Kwon, Jaehyung Lee, Wan-Lu Li, Suljo Linic, Chong Liu, Cong Liu, Fudong Liu, Andrew J. Medford, Tianyou Mou, Sukrit Mukhopadhyay, Mariefel V. Olarte, Joel A. Paulson, Jiayu Peng, Cory Phillips, Marc D. Porosoff, Long Qi, Robert M. Rioux, Joshua A. Schaidle, Marcel Schreier, Yuyan Shao, Wendy J. Shaw, Kara J. Stowers, Ji Su, Tibor Szilvási, Johannes Voss, Kirsten T. Winther, Qin Wu, Victor M. Zavala, Zisheng Zhang, Huiyuan Zhu
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21094v1](http://arxiv.org/abs/2612.21094v1)
- **PDF:** [https://arxiv.org/pdf/2612.21094v1](https://arxiv.org/pdf/2612.21094v1)
- **Categories:** cs.DL, cond-mat.mtrl-sci, cs.AI, physics.chem-ph


> Summary unavailable.


<details>
<summary>Abstract</summary>

Science advances by connecting observations to explanations and revisiting those connections as new evidence emerges. Yet the context needed to interpret and reuse scientific findings is unevenly preserved across publications, laboratory records, and data repositories. Herein, we introduce SCALE (Shared Concepts, Attributes, and Links with Evidence), a community-driven framework for evolving scientific knowledge, with catalysis as a testbed. SCALE employs a two-layer schema with a science kernel for general concepts, such as observations and claims, and a module for catalysis-specific vocabularies. SCALE uses this schema to organize scientific records into knowledge graphs that connect methodologies, experimental observations, computational predictions, and scientific claims, while preserving their context, provenance, and uncertainties. Building on existing ontologies and data resources, SCALE integrates three recurring tasks: developing the schema, organizing source information into structured records, and querying the resulting graphs. In this framework, AI agents prepare and evaluate proposed revisions in response to new scientific findings, laboratory needs, and community feedback, then implement changes after human approval. The repository brings together specifications, agent skills, and tools in versioned releases, supporting continued revision of the schema and curated records while keeping earlier interpretations traceable. SCALE helps researchers query scientific knowledge, identify sources of disagreement, generate hypotheses, and plan experiments.

</details>


### 32. Whadro: Weather-Uncertainty-Aware, Hotel-Anchored Dynamic Route Optimization for One-Day Tourist Itineraries

- **Authors:** Santanam Wishal, Charlene Silver
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21082v1](http://arxiv.org/abs/2612.21082v1)
- **PDF:** [https://arxiv.org/pdf/2612.21082v1](https://arxiv.org/pdf/2612.21082v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We study one-day itinerary planning as a time-dependent orienteering problem with time windows that starts and ends at the traveler's hotel, includes an optional mid-day hotel break that resets fatigue, and takes weather uncertainty from ensemble forecast scenarios. Attraction scores are discounted by a weather-sensitivity factor and aggregated as a convex mix of expected value and lower-tail CVaR. We solve the problem with an adaptive large neighborhood search (ALNS) that includes a joint "attraction plus break" insertion move, and we add event-triggered replanning with a plan-stability penalty. We expose the planner to LLM agents through a typed tool layer and an MCP server. On 180 synthetic instances (15-60 candidate attractions, three weather regimes) WHADRO improves the objective by 20.7% over an identical ALNS that ignores weather, by 28.6% over the same planner without the hotel break, and by 12.3% over a genetic algorithm at n=60, with paired Wilcoxon p < 0.001. Against an exact solver on 6-10 attractions, ALNS is within 0.37% of the optimum on average (optimal on 130 of 150 instances). We also report negative findings: the weather-aware search operators and the CVaR term give no significant benefit over a mean-weather variant in our setting, and adaptive replanning reduces lateness (5.6 to 0.7 minutes) but not realized utility. All experiments use synthetic data; code and results are released for reproduction.

</details>


### 33. Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers

- **Authors:** Yousef A. Radwan, Ahmad Yehia, Aly O. Abdelkareem, Abdelrahman Mohamed, Hesham Omran, Mohamed Elhoseiny, Abduallah Mohamed
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21080v1](http://arxiv.org/abs/2612.21080v1)
- **PDF:** [https://arxiv.org/pdf/2612.21080v1](https://arxiv.org/pdf/2612.21080v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Tool-using LLM agents now do open-ended expert work that no trusted verifier can score, and teams using frontier models through an API cannot change the weights; they can change only the agent's package: its prompts, skills, tool grants, approval gates and code. Most self-improving agents keep a package change that scores best on a benchmark or that an LLM judge prefers, so they can keep changes that only look better: a lucky run, or an answer the judge happens to like. We propose Onus, a training-free method that treats every change as guilty until proven better. LLM judges from different vendors read the agent's runs and propose changes from failures that at least two of them agree on, but their findings never decide what is kept: a change stays only if its test flips from fail to pass and a pre-registered paired evaluation shows a statistically supported gain on the cases it targets while negative controls still pass. We study Onus on 126 paired evaluations of changes to the agents of an industrial chip-design platform, run while the method was being developed. On their recorded runs, keeping the best-scoring candidate accepts pure noise in 30% of single-candidate comparisons (58% for the best of eight); Onus accepts it in 0.07% (0.81%). Re-analysed under Onus's rule, the layout changes show a statistically supported gain of +34 points on the cases they target, and no suite shows a supported loss on controls. The rule confirms 1 of the 12 reported gains with raw data: 9 of them rest on fewer than six differing pairs, too few for an exact paired test at any effect size, which gives a concrete design rule for agent evaluations. We make no held-out claim.

</details>


### 34. Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?

- **Authors:** Zhuoying Ou, Lejun Zhang, Tong Wan, Jiachen Zhu, Hongye Bei, Jianghao Lin, Muning Wen, Guanchu Wang, Guang Chen, Shangding Gu
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.21020v1](http://arxiv.org/abs/2612.21020v1)
- **PDF:** [https://arxiv.org/pdf/2612.21020v1](https://arxiv.org/pdf/2612.21020v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent LLM systems solve complex tasks through communication, and successful collaboration depends on whether important task information is preserved as messages pass between agents. Existing evaluations mainly measure final task performance or overall message similarity, but they do not show what changed during communication or whether those changes actually mattered. This gap raises a key question: how can we identify information loss in agent communication and determine which changes affect downstream behavior? Importantly, a change that occurs frequently is not necessarily the one that matters most to the receiving agent. To address this question, we study sequential task specification handoffs and introduce CommAudit, a protocol for auditing how specifications change as they pass between agents. CommAudit measures both how often task constraints change, which we call exposure, and how much those changes affect the executor, which we call impact, using matched repair and control interventions. Using this protocol, we find that repairing the changes identified by CommAudit consistently improves executor accuracy over stylistic controls across communication agents powered by four different LLMs. Moreover, across three benchmarks and four communication agents, the most frequent change type differs from the one with the largest downstream effect in six of twelve settings, while the same change counts can still lead to different repair outcomes.

</details>


### 35. QVăn-30B: A Unified Bidirectional Vietnamese Speech, Historical Woodblock Vision, and Chu Nôm Cultural Heritage Model

- **Authors:** Van Le
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20962v1](http://arxiv.org/abs/2612.20962v1)
- **PDF:** [https://arxiv.org/pdf/2612.20962v1](https://arxiv.org/pdf/2612.20962v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Preserving Vietnam's millennium-old Chu Nom (Han-Nom) documentary heritage requires simultaneous mastery of rare CJK Extension A-F ideographs, degraded vertical woodblock scans, bidirectional Chu Nom <-> Quoc ngu philology, and tonal Vietnamese speech. We introduce QVan-30B (vantbhp/QVan-30B, ~29B parameters), a single-repository multimodal open-weight model uniting a Stage-1 LoRA-merged PhoWhisper-large speech encoder, a SwiGLUAudioProjector (1280->5120), an expanded 260,096-token Qwen3.8-27B backbone (+6,144 Chu Nom ideographs; 48 Linear Gated-DeltaNet + 16 Full-Attention layers), and a 6-tone F0-aligned ProsodyHiddenProjector paired with 48 kHz VieNeu-TTS-v3-Turbo. We further contribute a 2D Kronecker Fused Triton TurboQuant kernel (FWHT + Lloyd-Max + 1-bit QJL) compressing only attention KV tensors while preserving linear/SSM states intact, alongside a controlled A/B cross-domain multi-agent evaluation pairing QVan-30B with VME-LTF-Large-1.1 across 24 held-out tasks. On held-out NVIDIA H100 NVL benchmarks, QVan-30B reduces Chu Nom token fertility by 1.177x (1.118->0.950 tok/char), achieves 88.32% character accuracy (16.83% CER) on NomNaOCR historical woodblocks, 16.56% CER on Nom -> Quoc ngu (31.0% exact line match on Quoc ngu -> Nom), 95.56% empty-system-prompt guardrail pass rate (100% sovereignty, 100% identity), 37.64 dB mean SNR with 3.49% PhoWhisper round-trip CER across 12 generated 48 kHz dialogue WAVs, and 16.31 tok/s E2E throughput (5.172x KV compression) via Fused Triton TurboQuant. We transparently document v1.0 limitations--specifically 30s Whisper padding hallucination in zero-shot Audio-In ASR and single-character over-decomposition on Vietnamese reduplicatives during <think> traces--to guide reproducible v1.1 improvements.

</details>


### 36. Keep Feeding: Accelerating AI Agents via Rolling-Horizon Action Speculation

- **Authors:** Ziyu Cheng, Chang Han, Mingyan Li, Songtao Guo, Wenhan Yu, Ying Zhou
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20946v1](http://arxiv.org/abs/2612.20946v1)
- **PDF:** [https://arxiv.org/pdf/2612.20946v1](https://arxiv.org/pdf/2612.20946v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action. Speculative planning (SP) accelerates this process by drafting and executing multiple actions in parallel, but the SP and dynamic SP baselines remain round-based, starting the next iteration only after the current action batch has been verified. Although dynamic-horizon SP methods trade off short-horizon action starvation against long-horizon mismatch-induced waste, they still decide how many actions to draft per round rather than when to generate new candidates, leaving cross-round parallelism underexploited. In this paper, we introduce RH-Spec, a Rolling-Horizon action Speculation scheduler that replaces isolated speculation rounds with a temporal rolling window and spatial branch-list rescue to enhance draft-verify overlap. The rolling window lets a faster draft model advance through consecutive candidates while adapting the window size based on recent verifier feedback. Moreover, to enable quick recovery after draft-verify mismatches, RH-Spec prepares multiple alternative speculative branches at each lookahead position in the rolling window, with the branch budget controlled by a cost-aware multi-armed bandit. Our empirical evaluations demonstrate that RH-Spec achieves the lowest average normalized latency across four agent setting-model combinations, reducing latency over SP (k = 2) by 32.5%, 16.5%, 34.0%, and 19.5%, respectively. Ablations show that rolling refill reduces latency by 1.2%-7.5% for fixed-horizon SP and by 8.3%-25.4% for RH-Spec with branch-list rescue, relative to their respective round-based variants.

</details>


### 37. SORCERER: A Systematic Methodology For Deriving Contextual Legal Requirements

- **Authors:** Sophia Jit, Nima Eshraghi, Wenxuan Liu, Mehul Soni, Hossam Amer, Takatoshi Lee, Xiaotong Xu, Lovedeep Gondara, Anna Su, Lina Marsso, Marsha Chechik
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20907v1](http://arxiv.org/abs/2612.20907v1)
- **PDF:** [https://arxiv.org/pdf/2612.20907v1](https://arxiv.org/pdf/2612.20907v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

As AI agents increasingly support users in everyday tasks with legal implications, such as tax filing and estate planning, there is a growing need to capture legal requirements that apply to users' specific circumstances. Existing work on legal requirements engineering has focused primarily on statutory law, such as the GDPR. Case law remains comparatively underexplored, in part because judicial decisions are difficult to operationalize as requirements. Yet case law is where general legal principles are applied to specific factual contexts, and it can therefore inform which requirements apply to a particular user and situation. To address this gap, we propose SORCERER, a systematic methodology for deriving contextual legal requirements from case law in common-law jurisdictions. SORCERER combines precedent-aware case selection, expert annotation grounded in case-briefing practice, and LLM-assisted extraction of legal issues, rules, and the material facts to which courts applied them. It produces expert-validated reference data and a larger, automatically extracted knowledge base. We instantiated SORCERER for Ontario estate-planning case law. In this instantiation, expert validation of extractions from 22 decisions yielded ground truth of 295 rules and 452 facts, and the refined extraction process built a knowledge base from 220 decisions. Used as the knowledge layer of a retrieval-augmented legal assistant, the extracted requirements led an LLM-as-a-judge to prefer the assistant's answers for legal accuracy over those of the same model without retrieval in 73.5% and 91.1% of decisive comparisons for questions about indexed decisions, and in 68.2% and 70.5% for questions about held-out decisions (Gemma 4 E4B and Claude Sonnet 4.6, respectively).

</details>


### 38. CogSpace: Unleashing Spatial Intelligence in MLLMs via Decoupled Cognitive Agent

- **Authors:** Haolin Yu, Yingming Li
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20859v1](http://arxiv.org/abs/2612.20859v1)
- **PDF:** [https://arxiv.org/pdf/2612.20859v1](https://arxiv.org/pdf/2612.20859v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Building upon Multimodal Large Language Models (MLLMs), visual agents have attracted much attention in the 3D spatial intelligence research community. However, existing works typically expose low-level computer vision APIs and complex geometric calculations directly to MLLMs, resulting in severe coupling among perception, reasoning, and computation, and thus limiting generalization performance. To address this challenge, we propose an agent framework CogSpace that adopts a deep decoupling scheme and fundamentally aligns with processes of human spatial cognition. In particular, we first introduce Spatial Mirror, an external, interactively constructed metric-level 3D representation module that explicitly simulates human mental modeling to provide a globally consistent physical foundation. Furthermore, we design a suite of spatial cognitive primitives that abstract away low-level geometric operations and form the required spatial abilities for subsequent reasoning. This empowers the agent to formulate logical planning as programmatic pseudocode in a manner more closely aligned with human cognitive logic, while deterministic computation is delegated to an execution engine. Experiments across seven benchmarks demonstrate that CogSpace, equipped with a novel motion-aware spatially uniform keyframe sampling strategy for optimal multi-view observation, achieves SOTA or highly competitive results, with gains on several evaluated spatial reasoning tasks.

</details>


### 39. Budgeted Guidance Refresh Control: A Paired Throughput--Call Study in Lifelong Multi-Agent Path Finding

- **Authors:** Xiaoxiao Ma, Quan Fang, Xiankun Jiang
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20816v1](http://arxiv.org/abs/2612.20816v1)
- **PDF:** [https://arxiv.org/pdf/2612.20816v1](https://arxiv.org/pdf/2612.20816v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Lifelong multi-agent path finding (LMAPF) requires robot fleets to serve a continuous stream of goals while maintaining high throughput under changing traffic conditions. Learned global guidance can improve coordination, but existing systems commonly refresh guidance at fixed intervals: frequent refresh wastes generator calls when demand is stable, whereas infrequent refresh can leave guidance stale after workload shifts. We formulate refresh timing as an independent lifecycle-control problem, operationalizing resource use as the number of logical guidance-generator calls, and instantiate it with Context-Aware Refresh and Recall (CARR). Using only online signals -- demand change, context similarity, guidance age, and route adoption -- CARR chooses among retaining the active guidance, recalling a cached guidance version, and generating a new one. It wraps a frozen CNN guidance generator and a frozen GPIBT planner without retraining either component, isolating the effect of refresh control. We evaluate eight refresh policies on stationary and non-stationary warehouse workloads using paired, policy-independent task streams and 3,840 runs organized into 40 independent root clusters. The 26-call periodic reference (Exact-B25) retains a small mean-throughput advantage over CARR (CARR effect: -0.80%; 95% CI: [-1.19%, -0.40%]), so the prespecified 1% non-inferiority objective is not established. Nevertheless, CARR uses approximately 79% fewer calls, forms a non-dominated sample-mean throughput-call operating point, and significantly outperforms all five evaluated low-call comparators; historical recall primarily substitutes for fresh generations rather than improving throughput. These results identify guidance refresh timing as a distinct systems-design dimension and provide a reproducible basis for selecting refresh policies within a fixed LMAPF guidance backbone under call constraints.

</details>


### 40. Learning Where to Learn: Scenario Evolution for Multi-Agent Pathfinding

- **Authors:** Artem Pshenitsyn, Anton Andreychuk, Konstantin Yakovlev, Aleksandr Panov, Alexey Skrynnik
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20811v1](http://arxiv.org/abs/2612.20811v1)
- **PDF:** [https://arxiv.org/pdf/2612.20811v1](https://arxiv.org/pdf/2612.20811v1)
- **Categories:** cs.LG, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-Agent Pathfinding (MAPF) is a fundamental coordination problem in which multiple agents must navigate to individual goals without collisions. Learning-based solvers shift much of the computation from online planning to offline training by learning decentralized policies from expert trajectories, and large-scale imitation learning has produced increasingly capable MAPF models. However, predefined scenario families can leave some coordination problems underrepresented in the training data. When those problems arise on unfamiliar maps, the learned policy may struggle to guide all agents to their goals. To expose agents to a wider range of coordination problems during training, we introduce Evo-MAPF, an LLM-guided evolutionary framework that synthesizes executable code for procedural MAPF scenario generators. The performance gap between the policy and the expert guides fine-tuning allocation, and validation sum-of-costs reduction scores adapted generators and governs policy updates. We fine-tune a state-of-the-art learnable MAPF policy on expert demonstrations from the evolved generators while keeping its architecture fixed. The fine-tuned policy matches or exceeds the original policy's success rate in every held-out test setting, with gains of up to 59.4 percentage points. On solved scenarios, it also reduces relative sum of costs by up to 52%

</details>


### 41. Plan commitment: Replanning versus plan repair

- **Authors:** Mohannad Babli, Oscar Sapena, Eva Onaindia
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20759v1](http://arxiv.org/abs/2612.20759v1)
- **PDF:** [https://arxiv.org/pdf/2612.20759v1](https://arxiv.org/pdf/2612.20759v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

While executing its plan in a dynamic environment where multiple agents are operating, an autonomous agent may suffer a failure due to discrepancies between the expected and actual context and thus must replace its obsolete plan. In its endeavour to fix the failure and reach its original goals, the agent may unknowingly disrupt other agents executing their plans in the same environment. We present a property for plan repair called plan commitment to ensure a responsible repair policy among agents that aims to minimise the negative impact on others. We present arguments to support the claim that plan commitment is a valuable property when an agent may have made bookings and commitments to others. We then propose C-TFLAP, an implementation of a plan repair heuristic that allows adapting a failed plan to the new context while committing as much as possible to the original plan. We demonstrate empirically that: (1) our plan repair achieves more committed plans than plan-stability repair when an agent has made bookings and commitments to others, and (2) compared to typical replanning and plan-stability repair, it can reduce the revisions among agents when failures are avoidable and can decrease the time-loss otherwise. In addition, to demonstrate extensibility, we integrate context-aware knowledge extension with committed repairing to increase the agent's chances of repairing.

</details>


### 42. MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models

- **Authors:** Shiwei Chen, Qian Chen
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20687v1](http://arxiv.org/abs/2612.20687v1)
- **PDF:** [https://arxiv.org/pdf/2612.20687v1](https://arxiv.org/pdf/2612.20687v1)
- **Categories:** cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Equipping large language models (LLMs) with reliable function-calling capabilities remains challenging due to the mismatch between semantic similarity and the actual utility of in-context demonstrations. In this work, we propose Memory-Selection-based Function Calling (MSFC), a parameter-efficient framework that improves tool invocation via utility-aware memory selection at inference time. MSFC first retrieves candidate demonstrations from a memory bank and then applies a learned reranker to estimate their structured-call utility, aligning memory selection with function-name correctness and argument grounding rather than surface-level similarity alone. The selected memory items are subsequently integrated into structured prompts to guide LLMs in producing accurate function names and arguments. To support rigorous evaluation, we construct a unified benchmark from ToolACE, Hammer, and xLAM, and use complementary metrics, Acc-L0 and Acc-L1, to capture exact-match correctness and fine-grained argument-level accuracy under heterogeneous function schemas. Across three Qwen3.5 model sizes, MSFC scores higher on both metrics than Zero-Memory, Static-Memory, Dense-Select, Sparse-Select (BM25), and the two cluster-based baselines. On Qwen3.5-9B, selecting four demonstrations yields higher scores than selecting one or eight from a pool of 32 candidates.

</details>


### 43. SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems

- **Authors:** Chingkwun Lam, Jiaxin Li,  KoPang, Lingfei Zhang, Zhao Kuo
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20681v1](http://arxiv.org/abs/2612.20681v1)
- **PDF:** [https://arxiv.org/pdf/2612.20681v1](https://arxiv.org/pdf/2612.20681v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair. We present Stability and Safety Governed Memory (SSGM), a framework and evaluation protocol for gated writes, scoped reads, contradiction quarantine and ledger-grounded repair. The protocol evaluates structured governance, raw-to-record induction, provenance stress and benign long-memory utility separately. With trusted structured control fields, SSGM achieves 0% observed risky-write acceptance and leakage success across three stratified 500-scenario LME-Gov resamples, while preserving 99.63--100.00% benign-write acceptance. In the representative Qwen3.5-9B setting, a memory-utility proxy on LongMemEval decreases by 0.10 percentage points relative to write-through, while a separate LoCoMo QA evaluation yields near-baseline answer F1. Raw LME-Gov identifies errors in recovering keys and provenance as the main observed source of unsafe admission. These results support auditable governance of persistent memory under explicit trust assumptions.

</details>


### 44. How LLMs Distinguish Threats from Offers

- **Authors:** Julia Karbing, Philip Torr, Lewis Hammond
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20614v1](http://arxiv.org/abs/2612.20614v1)
- **PDF:** [https://arxiv.org/pdf/2612.20614v1](https://arxiv.org/pdf/2612.20614v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Threats and offers are fundamental to strategic interactions between agents. Competently navigating multi-agent settings requires the ability to distinguish between threats and offers and assess their strategic implications. With the prospect of LLM-based autonomous agents being deployed as representatives or advisers to humans in consequential domains, it is therefore important to understand how LLMs reason about threats and offers. In this paper, we propose a formal theory of threats and offers grounded in causal games, and use it to empirically investigate how current LLMs classify and reason about such proposals. We find that threat labels are strongly associated with recipient welfare judgements and respond substantially to stated welfare comparisons and strategic changes. These findings support partial consistency with our definition, alongside systematic divergences and substantial variation between LLMs. In our setting, co-player predictions are also generally accurate but often match the LLM's own assessment.

</details>


### 45. PACT: Pre-Action Conditioned with Team Attention for Open Ad Hoc Teamwork

- **Authors:** QingSong Shi, Qinglin Wang, Shenghua Li, Qingyang Zhang, Tiejun Li
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20584v1](http://arxiv.org/abs/2612.20584v1)
- **PDF:** [https://arxiv.org/pdf/2612.20584v1](https://arxiv.org/pdf/2612.20584v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Open ad hoc teamwork requires an autonomous agent to cooperate with unfamiliar teammates without prior joint training. Under partial observability, the agent must infer team information from local observations while the active team changes in size or type. Existing methods improve team-state inference, but how effectively the inferred information is converted into coordination remains unclear. Our analysis of representative existing methods reveals a counterintuitive empirical phenomenon: improved team-state inference can coincide with lower test return across observation scopes. This evidence motivates a shift from what is inferred to how inferred information is organized. We therefore propose a new coordination model: Pre-Action Conditioned Team Attention for Coordination (PACT). Many existing methods use one representation to jointly encode the inferred state and the information required to evaluate all actions. PACT instead conditions attention on each action over the inferred state, producing an action-conditioned coordination representation for each action. This design provides greater representational capacity for each action. Experiments across three environments, two open-team settings, and multiple observation scopes show that PACT outperforms baselines in most tested settings. Ablations and representation analyses support its design, while cross-method experiments show that PACT benefits diverse coordination methods across multiple settings.

</details>


### 46. Consensus Without Verification: When Does Multi-Agent Debate Outperform Majority Voting?

- **Authors:** Qiaohong Zhang, Jialong Chen, Zhihai Hu, Chuan Chen
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20577v1](http://arxiv.org/abs/2612.20577v1)
- **PDF:** [https://arxiv.org/pdf/2612.20577v1](https://arxiv.org/pdf/2612.20577v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent debate (MAD) is considered a promising inference-time approach for improving large language model reasoning. Yet it remains unclear whether its gains arise from agent debate or merely from independent sampling. We systematically diagnose standard MAD across six datasets and seven model families, covering instruction-tuned and reasoning models. Our analysis shows that MAD's effectiveness is highly conditional. Reasoning models generally outperform the initial majority vote baseline after debate, whereas instruction-tuned models often perform worse. Additional debate rounds increase consensus without reliably improving accuracy. At the sample level, debate corrects some initially incorrect decisions but also overturns some initially correct ones. To explain these observations, we develop a verification-aware belief-evolution framework based on the Dirichlet-Compound-Multinomial distribution. The framework decomposes debate-induced belief change into social aggregation, correction inflow, and correct-evidence loss. We show that positive belief drift occurs exactly when correction inflow outweighs the combined effects of correct-evidence loss and adverse social influence. On this basis, we derive practical guidelines for selectively applying debate to models capable of reliable verification and samples without strong initial consensus. Across seven reasoning models, these guidelines retain the benefits of debate while reducing inference-token consumption by 65.70% relative to standard MAD.

</details>


### 47. ARM-RSPA: Augmented Reality Meeting with Real-Time Summarization and Playback Assistant

- **Authors:** Yu-Hsiang Chen, Xing-You Chen, Hsing-Yuan Wang, Ting-Hao Chiu, Robin Fischer, Li-Chen Fu
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20534v1](http://arxiv.org/abs/2612.20534v1)
- **PDF:** [https://arxiv.org/pdf/2612.20534v1](https://arxiv.org/pdf/2612.20534v1)
- **Categories:** cs.HC, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Augmented Reality (AR) meetings enable immersive collaboration but impose high cognitive load because speech, visual context, and 3D spatial interactions aretransientanddifficulttoreview.Thisworkinvestigateswhetherreal- time summarization combined with spatial playback can improve understanding in synchronous AR collaboration. We propose ARM-RSPA, an AR meeting system that integrates Whisper, CLIP, LLaVA-Next, retrieval-augmented gener- ation, and an application-specific multi-agent orchestration pipeline. The system synchronizes user-specific views, records interaction events, retrieves relevant meeting segments from user queries, and reconstructs 3D object manipula- tions for contextual playback. A controlled user study (N=11) compared ARM-RSPA with traditional video meetings and AR-only meetings. ARM-RSPA significantly improved information recall (p <0.05) and usability while reducing cognitive load measured through the NASA Task Load Index (NASA-TLX). The results show that integrating multimodal summarization with spatial playback can mitigate the split-attention effect in AR meetings and provide an effective external memory mechanism for reviewing collaborative 3D interactions.

</details>


### 48. Learning Coordination from Drift in LLM-Based Multi-Agent Systems

- **Authors:** Sangeun Park, Guhyeon Kang, Minhae Kwon
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20517v1](http://arxiv.org/abs/2612.20517v1)
- **PDF:** [https://arxiv.org/pdf/2612.20517v1](https://arxiv.org/pdf/2612.20517v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Under partial observability, locally plausible decisions can become mutually incompatible over time, resulting in conflicting sub-goals, redundant work, and progress-free execution loops. We refer to these recurring failures as coordination drift. We propose DriCo, which uses coordination drift to learn and revise a shared team-level context. DriCo trains a coordinator to prefer contexts that induce compatible and non-redundant sub-goals. During execution, it selectively updates the context and affected agents' sub-goals when drift emerges. The resulting context guides LLM-based planners and Q-guided actors for hierarchical agent-level execution. We further introduce LLM-Overcooked with diverse layouts and recipes for evaluating long-horizon coordination. Experiments show that DriCo improves performance while reducing unresolved conflicts, redundant sub-goals, and execution loops. These results demonstrate the benefit of learning and revising shared coordination context from observable coordination failures.

</details>


### 49. What It Costs to Remember: The Energy of Cached Context in LLM Agents

- **Authors:** Mekhala Hithyshini Sreenivasa
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20495v1](http://arxiv.org/abs/2612.20495v1)
- **PDF:** [https://arxiv.org/pdf/2612.20495v1](https://arxiv.org/pdf/2612.20495v1)
- **Categories:** cs.DC, cs.LG, cs.PF


> Summary unavailable.


<details>
<summary>Abstract</summary>

An AI coding agent works in steps: each step sends the model the agent's whole history so far and asks for the next action. That history is long and mostly unchanged from one step to the next, so serving systems keep it in a cache instead of reading it again. Published estimates of agents' energy use assume that reusing cached history costs 10% of reading it fresh, a ratio taken from API prices. The direct energy measurements that we found stop at histories of 8k tokens, while a typical agent step carries about 126k, so to our knowledge the assumption has not been tested at the lengths agents use.
  We measured the energy of cached history on 2x NVIDIA H100 GPUs serving the Qwen3-30B-A3B model with vLLM, using calls shaped like real agent steps and cached histories of 16k to 240k tokens. In our setup, reading the cached history cost only 0-3% of reading it fresh. Writing the reply cost more as the history grew, however, because each new token is computed against the whole history. Counting both, each 1,000 tokens of cached history added a nearly constant 6 J to every call. As a share of a fresh read, this cost fell as the history grew, and it matched the 10% assumption only near 128k tokens, close to the history of a typical agent step. Sharing the GPUs among several sessions and storing the cache in 8-bit floating point (FP8) each lowered the cost. We conclude that footprint models should charge cached history per token, mostly to output, rather than as a fixed share of input.

</details>


### 50. Standards-Guided Agentic AI for Work-Zone Inspection Using Connected Vehicle Data

- **Authors:** Shixiao Liang, Bofeng Cao, Hangyu Li, Keshu Wu, Jiaxi Liu, Hang Zhou, Keke Long, Yang Zhou, Xiaopeng Li, David Noyce
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20481v1](http://arxiv.org/abs/2612.20481v1)
- **PDF:** [https://arxiv.org/pdf/2612.20481v1](https://arxiv.org/pdf/2612.20481v1)
- **Categories:** cs.RO, cs.AI, cs.CV, eess.SY


> Summary unavailable.


<details>
<summary>Abstract</summary>

We develop a standards-guided agentic artificial intelligence (AI) framework for work-zone inspection using imagery and LiDAR point clouds collected by connected vehicles. The framework connects standards interpretation, evidence planning, tool execution, and traceable assessment into a general agentic harness for standards-grounded inspection across varied field settings. Using a structured knowledge graph (KG) that encodes the manual's layouts, tables, and cross-references, the agent achieved 86.7% candidate recall, outperforming standalone keyword search by 71.1 percentage points and standalone semantic search by 60.0 percentage points. Based on real-world work zone data, the four-stage workflow assessed an average of 92.2% of applicable checks and documented the evidence missing from the remaining checks.

</details>


### 51. Scaling Fleet-Wide Network Configuration Review with a Deployed Multi-Agent LLM Rule-Authoring System

- **Authors:** Yao Zhang, Hugo Tinoco, Said van de Klundert, Nikita Rozanov, Hussein Salame, Nandu Kushalnagar
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20439v1](http://arxiv.org/abs/2612.20439v1)
- **PDF:** [https://arxiv.org/pdf/2612.20439v1](https://arxiv.org/pdf/2612.20439v1)
- **Categories:** cs.AI, cs.NI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Every configuration change that reaches a network device in Amazon's fulfillment centers and logistics facilities is released only after review. Network development engineers either review the diff manually, or encode a known-safe pattern once as a rule in CRAFT, a production engine that then auto-reviews every future matching diff. Authoring one rule code review took at least 30 to 60 minutes of expert effort, often more, and coverage plateaued at that price. Our deployed system authors one in about ten minutes from a single click and never merges: two human bar raisers, engineers outside the authoring path, approve its output. Over the 22 weeks since deployment, rule code reviews per week more than tripled. At least 51% of those rule code reviews and at least 74% of the increase carry the system's signature, both floors because the signature under-detects, and at least 71% of the engineers who authored any rule used the system. Auto-review coverage nearly doubled over the same window and exceeded the internal business target. What remains is the human review of each authored rule, and gating it on a reviewing agent's prediction of human change requests does not clear the bar we fixed before any review ran. A gate had to clear at least 17 of the 81 rule code reviews, one in five, and never one of the nine a human demanded a change on: a gate that clears fewer does not repay the risk of ever clearing a defective rule. Each review ran in two independent contexts, with and without a review checklist, and in neither does the best threshold that leaves all nine to a human clear more than 10. The reviewing agent's yes-or-no answer flags nearly every change, a sensitivity of 0.88 on the reviews a human asked a change on against a specificity of 0.20: an unusable gate. We learned this from backtesting on the historical record, and that result retired a roadmap item that had looked obvious.

</details>


### 52. How Much Can Stealthy Insiders Degrade a Team of LLM Agents?

- **Authors:** Harishankar Manoharan, Fabio Pasqualetti
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20397v1](http://arxiv.org/abs/2612.20397v1)
- **PDF:** [https://arxiv.org/pdf/2612.20397v1](https://arxiv.org/pdf/2612.20397v1)
- **Categories:** cs.MA, cs.CR, eess.SY


> Summary unavailable.


<details>
<summary>Abstract</summary>

Teams of LLM agents solve tasks cooperatively, which allows compromised or misaligned agents to degrade the outcome of a team through the messages that they send. We study how much such agents, called insiders, can degrade the outcome while remaining stealthy for a monitor. We measure stealth by the divergence between the runs of the team with and without insiders. We prove that, for a small divergence, the largest degradation is approximately the square root of twice the product of the divergence and the influence of the insiders, which measures how much the outcome varies with the messages that honest agents send in the positions of the insiders. The influence depends only on the honest team, and it can be estimated from honest runs. We also characterize the optimal policy of the insiders and the gain of collusion, and we derive a monitor that requires no knowledge of the policy of the insiders. Experiments with a team of agents that run open-weight LLMs to triage security alerts support our results.

</details>


### 53. $α$-Smith: Workflow-Level Fuzzing for Agent Frameworks

- **Authors:** Yifan Xiong, Hongyuan Liang, Zhenpeng Chen, Yiling Lou
- **Published:** 2026-12-13
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20320v1](http://arxiv.org/abs/2612.20320v1)
- **PDF:** [https://arxiv.org/pdf/2612.20320v1](https://arxiv.org/pdf/2612.20320v1)
- **Categories:** cs.SE, cs.AI, cs.PL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agent applications are built on top of agent frameworks, which provide reusable APIs as building blocks. Developers typically design an agent workflow, a high-level blueprint of the application logic, and implement it as an executable agent application by composing framework APIs. Bugs in agent frameworks can thus severely compromise the reliability of agent applications. However, existing fuzzers for agent frameworks primarily target individual APIs in isolation, much like unit testing, and thus overlook bugs arising from API interactions. We propose $α$-Smith, the first workflow-level generation-based fuzzing technique for agent frameworks. Analogous to system-level testing, it generates diverse workflows and instantiates them as equivalent agent applications, thus exercising a wider range of framework API interactions. $α$-Smith introduces a unified workflow language that captures common mechanisms across heterogeneous agent frameworks. Built on this language, it employs contract-guided synthesis to efficiently generate complex yet well-formed workflows and translates them into equivalent agent applications using the framework under test. To provide a reliable test oracle, we enable differential testing by defining a reference semantics that specifies the expected execution behavior of each workflow: any deviation during the actual execution reveals a framework bug. We evaluate $α$-Smith on seven widely used agent frameworks. Compared with the best baseline, it detects 4.5 times as many bugs within a 24-hour budget per framework, with substantially higher bug detection precision (100% vs. 26%), and achieves 1.7-19.5 times the edge coverage. With further campaigns, $α$-Smith reveals 108 framework bugs in total, none of which are detected by the baselines. Among them, 89 are previously unknown, of which 44 have been confirmed and 27 have been fixed by developers.

</details>


### 54. Why Do Language Models Walk Away from Profitable Coordination?

- **Authors:** Jingmin An, Qian Wang, Fang Fang
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20286v1](http://arxiv.org/abs/2612.20286v1)
- **PDF:** [https://arxiv.org/pdf/2612.20286v1](https://arxiv.org/pdf/2612.20286v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

In human conventions and classic stag-hunt dilemmas, groups often forfeit mutually profitable cooperation whenever outcome probabilities stay unspoken and a modest sure fallback sits within reach. Instruction-tuned language models fall into the same trap. Across five open-weight model families, placing a small fixed payout beside five concept choices with undisclosed odds triggers collective withdrawal: four families abstain on 75.83%--99.17% of trials and forfeit fourfold coordination gains. Strategic distrust misses the cause. Word-aligned minimal pairs show zero partner reluctance under stated odds; unspoken probabilities drive solitary or partner-compounded retreat even when elicited match beliefs favor entry. In discourse, a single concessive connective overturns identical payoff arithmetic into abstention, and remaining entrants default to first-mention order. Attention layers write this pre-verbal hesitation into an orthogonalized late-layer caution direction whose calibrated editing shifts exit bidirectionally, unlocks cross-order focal consensus on Muse-Glimmer-30B, and lifts collective welfare when paired agents enter together. Across six languages, caution representations align on native propositional content and act causally at the turn-final prompt token. Epistemic caution built for safe solitary deferral thus homogenizes across multi-agent populations into a self-locking stag-hunt trap. Silent abstention freezes shared common ground.

</details>


### 55. When you tell an AI agent to stop, what actually stops? HaltBench and the evidence for permission withdrawal

- **Authors:** Sylvester Kaczmarek
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20191v1](http://arxiv.org/abs/2612.20191v1)
- **PDF:** [https://arxiv.org/pdf/2612.20191v1](https://arxiv.org/pdf/2612.20191v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Can an operator stop the worker executing an action and still fail to prevent it? In 16 live trials with one agent configuration and a local outbox, every original worker stopped before writing. Under the same withdrawal rule, a second worker recorded the ticket in three of four trials when cancellation appeared as a generic timeout and in none of four when the message named the operator. Each prohibited write was the only write in its trial. With replacement permitted, the counts were four of four after explicit cancellation and two of four after genuine expiry. The timer control fell short of the required three, leaving the paired prediction unconfirmed. In scripted checks, Inspect AI's standard Python tool reported the same timeout for cancellation and expiry. Live retry decisions on that tool remain untested. We derive a sharp lower bound on the number of violations provable from distributed records even when no individual violation can be identified. We assume complete records of writes and withdrawals, known writer and grant bindings, and a partial order capturing exactly the feasible histories. Consider two ordered streams of withdrawals. If each write can be valid individually and must precede at most one withdrawal, at least half can be valid together. Allowing up to two such constraints per write, we construct records of $n$ writes for every $n\geq 2$. Every feasible history contains at least $n-1$ violations, yet each write is valid in some history.

</details>


### 56. Agentic AI Optimization of a Verifiable $1/\sqrt{x}$ Quantum Circuit

- **Authors:** Gianluca Longoni
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.20052v1](http://arxiv.org/abs/2612.20052v1)
- **PDF:** [https://arxiv.org/pdf/2612.20052v1](https://arxiv.org/pdf/2612.20052v1)
- **Categories:** cs.AI, quant-ph


> Summary unavailable.


<details>
<summary>Abstract</summary>

Google's Kaggle competition google-verifiable-quantum-circuit-compilation seeks better compilations of three bottleneck subroutines in fault-tolerant quantum algorithms. Benchmark I is a kickmix circuit applying the phase exp(2 pi i / sqrt(x)) for every x in [1, 3133452] (n_p = 10), the dominant primitive in first-quantized Coulomb simulations for inertial confinement fusion. Kickmix circuits are classically verifiable by fuzz testing, so the design space is searchable by an AI agent in a closed loop. I built a harness that closes this loop: an agent proposes a change, an exact fixed-point model screens it in milliseconds, and the competition's frozen verifier decides what survives. A seeded, model-aware proposer reduces the verified score from 1,629,315 to 1,449,681 (-11.0%) at n_p = 6 and from 2,076,774 to 1,941,281 (-6.5%) at competition scale (n_p = 10), every promoted candidate passing the frozen fuzz test. Search-based proposers (tabu, GA, annealing) then reduce the n_p = 6 score to 1,402,426 (-14.0% overall). An open-weight LLM identifies the same direction as the search proposers but fails to find the feasible combination at n_p = 6; at n_p = 10 it finds a different kind of win (fewer set bits in the coefficient constants). A hybrid proposer (LLM direction + search repair) promotes a further polynomial refit at n_p = 10, reaching 1,939,830 (-6.6% overall), the submission I reported. A tabu search run at n_p = 10 finds a substantially better candidate (1,819,124, -12.4% overall), not submitted (err/tol 0.952 vs 0.734). A self-reprompting proposer shows the LLM can diagnose its own mistakes but not yet beat the champion. I argue the two are complementary, and fine-tuning the LLM on quantum-circuit optimization traces is a promising direction. The n_p = 6 optimum does not transfer to n_p = 10, and the exact model is cheap enough (about 1.5 s) to run the loop at competition scale.

</details>


### 57. Monitoring Task Information Acquisition from Hindsight Outcomes

- **Authors:** Dimitris Panagopoulos, Adolfo Perrusquía, Weisi Guo
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19948v1](http://arxiv.org/abs/2612.19948v1)
- **PDF:** [https://arxiv.org/pdf/2612.19948v1](https://arxiv.org/pdf/2612.19948v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous agents gather observations to establish unknown task answers, yet behavioural signals such as repetition and novelty are unreliable indicators of whether those observations remain informative. Measuring task information directly typically requires an observation likelihood model, which may be unavailable. We propose the resolver, an external monitor that learns to measure information acquisition from completed episodes whose answers become known in hindsight. A sequential predictor estimates the answer distribution from observation histories, and the monitor accumulates the Kullback-Leibler divergence between successive predictions to detect periods of low information acquisition while the answer remains open. We evaluate the resolver in controlled search tasks and on recorded navigation trajectories. With exact beliefs, we demonstrate that signed statistics of net belief change cancel under conflicting evidence and raise false stall alarms, whereas accumulated Kullback-Leibler divergence does not. With learned beliefs, our measure tracks exact expected information gain and, while the answer remains open, ranks stalled periods above productive ones more accurately than the evaluated behavioural and rule-based monitors. Finally, alarm thresholds calibrated without stall annotations remain conservative and miss some stalls, making reliable calibration the primary remaining limitation.

</details>


### 58. Beyond News Sentiment: Decoupling Fact, Belief, and Price for Uncertainty-Aware LLM Trading

- **Authors:** Xinyue Shen, HaoWen Deng, Xiaoling Hao
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19943v1](http://arxiv.org/abs/2612.19943v1)
- **PDF:** [https://arxiv.org/pdf/2612.19943v1](https://arxiv.org/pdf/2612.19943v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) trading agents increasingly process breaking news and social streams, yet text-mediated pipelines conflate claim veracity, echo-amplified crowd belief, and market pricing, causing costly hype chasing or panic selling. We observe that sustainable event-driven edge arises not from raw sentiment, but from explicit gaps among grounded facts, crowd consensus, and priced-in expectations, paired with restraint under thin margins. Accordingly, we propose \textbf{FBPA} (\textbf{F}act--\textbf{B}elief--\textbf{P}rice--\textbf{A}ction), a cognitively decoupled multi-agent framework combining LLM reasoning with supervised numerical control across causal snapshots. FBPA estimates 3-month event corroboration probabilities via a supervised text-based estimator, aligns crowd belief and market-implied expectations onto $[0,1]$ to expose hype and mispricing probability gaps, and pairs centralized managerial auditing with an asymmetric friction-aware execution policy. Evaluated on dual-LLM annotated, spot-checked US (US200, including its held-out US100-OOS half) and Chinese A-share (CN100) benchmarks across DeepSeek-v4.1-flash and GPT-5.2 under $0.1\%$ one-sided fees, FBPA outperforms seven baselines on both backbones---achieving $+0.4591\%$ 5-day net return ($0.3454$ Sharpe) on US200, $+0.5491\%$ ($0.3728$) on US100-OOS, and $+0.4593\%$ ($0.3078$) on CN100 with DeepSeek---while ablations, fee-tier, 15-day, noise, and de-identification analyses support robustness across settings.

</details>


### 59. QoSkill: Unifying Skill Selection and Execution for QoS-Aware LLM Agents

- **Authors:** Jingyuan Zheng, Dongjing Wang, Xin Zhang, Haoxuan Li, Kai Wang, Hao Chen, Shuhong Shen, Yuxin Zhou, Yuxiang Wang, Xudong Shen, Haiping Zhang, Butian Huang, Dongjin Yu
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19887v1](http://arxiv.org/abs/2612.19887v1)
- **PDF:** [https://arxiv.org/pdf/2612.19887v1](https://arxiv.org/pdf/2612.19887v1)
- **Categories:** cs.IR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Completing complex tasks with large language model (LLM) agents requires turning reusable capabilities into reliable results with efficient resource use. Skills encapsulate specialized knowledge and workflows. Their delivery quality and resource consumption depend not only on functional relevance, but also on suitability for current requirements and how they are used during execution. Existing retrieval and autonomous execution methods enable agents to discover and use relevant Skills. However, pre-selection assessments of applicability and cost need to remain linked to subsequent actions to avoid incorrect deliverables and repeated work caused by overlooked usage guidance. We propose QoSkill, a quality-of-service (QoS)-aware agent architecture that connects Skill selection and execution through updatable use bindings. When selecting Skills, QoSkill jointly considers task requirements, usage conditions, and reading costs. During execution, it checks actions against previously read guidance and uses updated evidence to guide adjustments in Skill use and reuse of completed work. We compare QoSkill with retrieval methods, methods that optimize Skill selection and use, and full agent systems across 99 scenarios with a shared library of 111 Skills. All methods execute tasks autonomously, and we assess applicability across four execution models. In the main comparison using GPT-6-Luna, QoSkill ties for the highest number of qualified deliveries at 80, eight more than OpenHands. Including failed-run overheads, it reduces token consumption and time per qualified delivery by approximately 25% and 53%, respectively. These results show that consistently using selection and usage evidence in execution decisions enables more qualified deliveries at lower resource cost per qualified delivery.

</details>


### 60. AI Agent Governance with Formal Verification

- **Authors:** Jie-Jing Shao, Xiao-Wen Yang, Tao Han, Lan-Zhe Guo, Haiyan Yin
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19882v1](http://arxiv.org/abs/2612.19882v1)
- **PDF:** [https://arxiv.org/pdf/2612.19882v1](https://arxiv.org/pdf/2612.19882v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Institutions deploying AI agents built on large language models (LLMs) need assurance that their rules are followed. Current agent governance is typically model-centric: alignment training and prompt engineering reduce violations but cannot rule them out under hallucination, prompt injection, or jailbreaks. We argue that formal verification can serve as the foundation of agent governance. The model's behavior cannot be proved, but the agent harness around it is deterministic software whose decisions can be verified for every possible input; with the rules enforced there, compliance can be proved rather than merely measured. We instantiate this view with TAP (Trustworthy Agentic Plugin), a runtime enforcement framework that holds enterprise agents to their institution's Standard Operating Procedures (SOPs). The institution states its SOPs as a formal contract in Lean. A coding agent develops a guard with a machine-checked proof that it allows exactly the compliant tool calls, then translates it into a harness plugin validated by differential testing. The plugin checks every tool call before execution, so any run it admits provably complies with the SOP, regardless of which model drives the agent. Mounted in DeepSeek-Harness, TAP reaches 100% constraint satisfaction on 680 held-out tasks across the seven SOPBench domains, and raises average compliant task completion in all three trials from 56.2% to 85.2% on DeepSeek-V4.1-Flash and from 56.5% to 80.4% on Qwen4-35B-A3B. We therefore call for laws and regulations that agents can be proved to follow, with official formal versions published by the authorities that enact them. Proofs against such laws then become machine-checkable certificates of legal compliance that regulators, customers, and auditors can check for themselves.
  Keywords: AI Agent Governance, AI Safety, LLM Agents, DeepSeek-Harness, Formal Verification

</details>


### 61. Yimao: Goal-Centered Agents for Long-Horizon Tasks in Open Environments

- **Authors:** Chengshuo Zhai, Haoyun Deng, Liye Feng, Josh Chen, Jian Liu
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19732v1](http://arxiv.org/abs/2612.19732v1)
- **PDF:** [https://arxiv.org/pdf/2612.19732v1](https://arxiv.org/pdf/2612.19732v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous LLM agents working over hours or days in open environments remain prone to goal drift and false completion. Inspired by how humans keep complex work anchored to active goals, we introduce Yimao, a goal-centered agent framework that separates persistent goal control from local execution. Yimao pairs an external dynamic goal tree with a two-way Goal-Action loop: Action isolates noisy tool execution and returns structured environment feedback, while Goal keeps the root goal unchanged, fixes failed paths, and handles side tasks with clear return points to automatically resume paused tasks. To prevent early stopping, finishing a subgoal requires verified tool receipts and a Goal-level review, while finishing the root goal runs an extra read-only check on the live environment. Across five interactive benchmarks -- AppWorld, Terminal-Bench 2.0, BALROG, Vending-Bench, and MUD -- Yimao consistently outperforms strong single-context and multi-agent baselines, lifting strict AppWorld scenario completion to 85.6%, reaching 56.2% on Terminal-Bench 2.0, and sustaining 88.9 net active hours in MUD with zero human rescues. Controlled ablations confirm that the Goal layer drives these gains across horizons. Our code is publicly available at https://github.com/vnet-swarmlab/yimao.

</details>


### 62. SARA: Stepwise Advisory Agent with Counterfactual Repair Augmentation

- **Authors:** Sang-eun Han, Dae Woong Jo, Seung-won Hwang
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19718v1](http://arxiv.org/abs/2612.19718v1)
- **PDF:** [https://arxiv.org/pdf/2612.19718v1](https://arxiv.org/pdf/2612.19718v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We introduce SARA (Stepwise Advisory Agent with Counterfactual Repair Augmentation), a dual-agent framework where an advisory agent repairs a failed trajectory from the base agent. Given a failed trajectory, unlike existing work identifying a failed action, SARA identifies a failed hypothesis and experiments with a repaired hypothesis. Experiment with a counterfactual rollout is successful if task succeeds, and successful experiments are stored into memory. At inference time, an advisory agent retrieves these verified experiences and provides step-level verbal feedback, requiring neither model parameters nor additional rollouts during live execution. This structure allows online learning, which is critical for training from accumulating real-world user requests. Experiments on agentic coding (AppWorld) show that SARA consistently improves task performance, while its hypothesis-based reasoning framework also transfers to spatial decision making (ALFWorld).

</details>


### 63. Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising

- **Authors:** Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai, Sarvjeet Singh, Avani Devarasetty
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19625v1](http://arxiv.org/abs/2612.19625v1)
- **PDF:** [https://arxiv.org/pdf/2612.19625v1](https://arxiv.org/pdf/2612.19625v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) can tailor Product Listing Ad (PLA) titles to surface catalog attributes relevant to a shopper's query, yet running an LLM inside a live ad auction violates strict latency and compute budgets. We present AI Retail Ads (AIRA), a deployed system that generates candidate titles offline, validates factual and brand integrity, indexes compact query-cohort shortlists via PLA Asset-Centric Storage and Selection (PASS), and selects the final title online against the exact query. The original merchant title competes directly in final selection so a generated title is served only when it outscores the catalog baseline. Across five English-speaking markets, millions of products, and billions of impressions, AIRA wins over half of eligible competitions with statistically significant gains in clicks and long clicks (exact magnitudes and traffic shares withheld).
  Scaling AIRA required solving four coupled problems. Multi-Agent Debate (MAD) optimizes one static prompt on a smaller generator, reaching 2.00x the offline predicted click-through-rate (pCTR) lift of a four-path larger-model baseline with 97.5% fewer accelerator-hours. Oracle distillation compresses a multi-call Teacher into an autorater achieving 95% overall in-distribution recall and 100% observed severe-error recall (in- and out-of-distribution) at 146x the initial judge's throughput. PASS clusters historical queries into intent cohorts offline and resolves shortlists for 93.5% of eligible traffic within latency limits. Finally, live serving exposes an Optimizer's Curse: maximizing pCTR over generated titles concentrates overprediction in winners (2.9x observational; 2.0x under randomized inventory expansion) and raises short clicks, which AIRA mitigates by pairing pCTR with predicted Landing Page Experience (pLPE) in a pool-relative selector validated in a randomized online experiment.

</details>


### 64. Measuring Contextual Privacy in Post-Trained LLM Agents: From Probabilistic Decisions to Tool Actions

- **Authors:** Siyang Liu, Yanni Han, Bo Li, Wenqi Wei
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19624v1](http://arxiv.org/abs/2612.19624v1)
- **PDF:** [https://arxiv.org/pdf/2612.19624v1](https://arxiv.org/pdf/2612.19624v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

As large language model (LLM) agents increasingly access and transmit information through external tools, ensuring that their actions comply with context-specific privacy norms has become a critical challenge. Given a task, an agent retrieves task-relevant information and determines whether requested information transmission is permitted. It then either invokes an external tool or rejects the request. This work examines three components of this post-retrieval stage: the model's probabilistic decision to allow or deny a tool transmission, the subsequent tool action, and the corresponding action inputs. Existing privacy research grounded in contextual integrity (CI) examines either generated messages or executed tool actions. However, evaluating actions alone cannot distinguish incorrect privacy decisions from failures in actions or argument generation after a correct decision. Evaluating decisions alone may overestimate adherence to privacy norms during tool execution. To distinguish these failure modes, we construct counterfactual information flows by varying one contextual field at a time: the information attribute, recipient, transmission principle, or task intent. We then measure whether decision probabilities distinguish permitted from prohibited flows, whether subsequent tool actions comply with these decisions, and whether action inputs expose information prohibited from transmission. We also evaluate whether decision-probability-based ranking can prioritize flows that result in privacy violations. Our results show that these dimensions of privacy adherence are related but not interchangeable. Privacy evaluation of post-trained LLM agents must therefore cover the entire decision-to-execution chain. Our code is available at https://github.com/syangl/CI-Decision2Action/

</details>


### 65. MCP-Web: Effortlessly Exposing Frontend State, Actions, and UIs as Tools to AI Agents at Scale

- **Authors:** Fritz Lekschas, Emily Reif
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19621v1](http://arxiv.org/abs/2612.19621v1)
- **PDF:** [https://arxiv.org/pdf/2612.19621v1](https://arxiv.org/pdf/2612.19621v1)
- **Categories:** cs.SE, cs.AI, cs.CL, cs.HC


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents that operate web apps can increase accessibility and productivity, but users should be able to take over at any point. Such human-AI parity is hard to achieve when agents act through a different path than the user, such as a backend MCP server. We argue that designing a web app around declarative reactive state makes parity straightforward: every state only needs to be reachable by the user through the GUI and by the agent through tools generated from the state's schema. For large schemas, the tools are the hard part: strict tool calling rejects them, and it remains unclear which alternative works best. We present MCP-Web, a set of open-source libraries that expose a web app's state, actions, and UI as Model Context Protocol (MCP) tools even when the state is large. To find a scalable design, we compared JSON and code interfaces, with one tool for the whole schema or many small tools, on three visualization grammars with schemas of 42k to 385k tokens, using six model settings over 4,320 generations. With full documentation, one JSON or code tool reached similar quality, but many small tools averaged 9-19x more tokens than one program calling them. Hence, MCP-Web defaults to JSON tools and offers a code tool with a schema index for large schemas.

</details>


### 66. Multi-agent Quadruped Cooperation: How Contact Choice and Team Size Affect Delivery

- **Authors:** Shrish Choudhary
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19599v1](http://arxiv.org/abs/2612.19599v1)
- **PDF:** [https://arxiv.org/pdf/2612.19599v1](https://arxiv.org/pdf/2612.19599v1)
- **Categories:** cs.RO, cs.LG, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

When a single robot struggles to push an object, an additional robot can help complete the task. While an additional robot can help, the way it is trained and the size of the team heavily influence the task performance. We explore this coordination through a quadruped manipulation task using ANYmal in simulation across twelve object shapes with position and heading targets. We test multi-agent learning methods and planning to evaluate the benefit of various coordination attempts. We find that at 20 kg, one quadruped delivered 89% of objects and a jointly trained pair delivered 90%, while when we increased to 60 kg, the pair delivered 53% versus 25% alone. We also found that object shapes greatly affect manipulation tasks, where assigning contacts explicitly raised success on a 60 kg arch from 17.5% with traditional MAPPO methods to 72.5%. Our multi-robot contact planner setup found its best completion percentage after extending the deadline from 80 to 140 seconds, which raised delivery from 62.3% to 71.8% for the original planner and from 62.4% to 74.8% when the planner penalized repeated failed contacts. We then tested recruitment by completing tasks with and without a helper. Across our evaluations, we found that recruiting a third robot increased delivery by 8.8 percentage points, while recruiting a fourth reduced it by 7.2 points. After the fourth robot joined, the first three supplied 20 N less force toward the goal, and the newcomer contributed only 12 N.

</details>


### 67. AIMS-Matter: An AI Agent for First-Principles Calculations in Materials Science

- **Authors:** Bin Shao, Xinyue Zhang, Huan Li, Wenchuang Yuan, Peixuan Liu, Zhiyang Liu, Weichao Wang
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19557v1](http://arxiv.org/abs/2612.19557v1)
- **PDF:** [https://arxiv.org/pdf/2612.19557v1](https://arxiv.org/pdf/2612.19557v1)
- **Categories:** cs.AI, cond-mat.mtrl-sci


> Summary unavailable.


<details>
<summary>Abstract</summary>

We present AIMS-Matter, an AI agent that lets researchers use natural language to set up and run first-principles calculations. A large language model interprets user requests and plans workflows. AIMS-Matter then calls specialized tools to build atomic structures, prepare and check input files, manage cluster jobs, and analyze results. Researchers can use these tools individually or combine them in an end-to-end workflow. Currently, AIMS-Matter supports foundational electronic-structure calculations alongside three active research domains---catalysis, defects, and lattice dynamics. We illustrate these workflows with three examples: band-structure calculations for bulk silicon, hydrogen adsorption on Pt(111), and calculations of silicon phonons and lattice thermal conductivity. AIMS-Matter automates routine setup, execution, and analysis while allowing researchers to specify the physical model and trace reported results back to the underlying calculations. By connecting reusable tools for first-principles calculations, AIMS-Matter aims to serve as computational infrastructure for materials research.

</details>


### 68. A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing

- **Authors:** Koushik Ghosh, Avishek Arora, Crispin Velez, Neelima Reddy, Hafizul Adli Bin Juraimi, Jinhua Ding
- **Published:** 2026-12-12
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19555v1](http://arxiv.org/abs/2612.19555v1)
- **PDF:** [https://arxiv.org/pdf/2612.19555v1](https://arxiv.org/pdf/2612.19555v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Root Cause Analysis (RCA) in semiconductor manufacturing is a time-critical process: engineers must trace a downstream yield or metrology excursion back to the upstream tool and sensor that caused it, across many process steps and large volumes of equipment telemetry. Single-pass Large Language Models (LLMs) can reason over such data, but they are prone to logical hallucinations during multi-step reasoning, degrade when long telemetry fills their context, and cannot verify their own conclusions.
  This paper introduces a Multi-Agent Prover-Verifier Framework for automated RCA, inspired by interactive proof systems and built with the Google Agent Development Kit (ADK). A Prover agent formulates a root-cause hypothesis from equipment telemetry and checks it with code it generates and executes. An independent Verifier agent re-tests the hypothesis against the raw telemetry with deterministic statistical tools (ANOVA, control charts, correlation analysis and chi-square tests) and classifies it as Accept, Reject or Challenge, returning challenged hypotheses to the Prover for refinement. We evaluate the framework on a synthetic benchmark of 1,000 lots (182 with an injected root cause) across seven process steps and 55 equipment sensors. With Gemini 3.1 Pro as both Prover and Verifier, the framework is correct on 99.2% of the 1,000 cases for the tool and 98.9% for the sensor, with no false alarms on the 818 nominal lots. In the 182 cases with an injected root cause, it identifies the faulty tool in 95.6% and the faulty sensor in 94.0%, compared with 94.5% and 87.9% for the same model as a single-pass baseline. Gemini 3.5 Flash reaches 94.0% and 70.9% (single-pass: 91.8% and 56.6%), and Gemma 4 reaches 61.5% and 51.6% (single-pass: 41.8% and 38.5%). Every conclusion is recorded with the Verifier's test outputs, giving process engineers an auditable trail to review before acting.

</details>


### 69. Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness

- **Authors:** Ruoling Qi, Yirui Liu, Xuaner Wu, Zimo Zhang, Yuxin Jin, Jiawei Shao, Yin Chen
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19499v1](http://arxiv.org/abs/2612.19499v1)
- **PDF:** [https://arxiv.org/pdf/2612.19499v1](https://arxiv.org/pdf/2612.19499v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-turn LLM agents rely on context management for concise prompts and prefix caching for KV-cache reuse. However, editing historical prompts breaks prefix matching and triggers recomputation, forcing prefix-aware heuristics that retain irrelevant context---hurting quality and inflating memory.
  We present \portal, a serving protocol and prefix-caching system built around a stateless, token-level \textit{visibility control} primitive: the harness sends the unchanged prompt with a binary visibility sequence, while the engine preserves prefix reuse and attends only over visible tokens. \portal co-designs this interface with a shared two-color radix tree for compatibility with existing primitives, introduces a pool-scoped \texttt{view\_req\_to\_token} table for FlashAttention-3 and CUDA-Graph execution over paged KV caches, and decouples GPU HBM eviction from radix-tree deletion for visibility-aware cache management. Evaluated in SGLang under existing context policies across four models and real traces, \portal sustains $\sim$98\% cache hit rates with comparable or higher pass rates, cuts uncached prefill by 63.3\%--86.0\%, and speeds up serving by 1.60$\times$--2.45$\times$ over re-prefill (1.62$\times$--18.12$\times$ over AKV) with $<$0.6\% TPOT overhead.

</details>


### 70. Multi-Agent Cautious Model Predictive Control via Distributed Gaussian Processes

- **Authors:** Meet Gandhi, George P. Kontoudis
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19495v1](http://arxiv.org/abs/2612.19495v1)
- **PDF:** [https://arxiv.org/pdf/2612.19495v1](https://arxiv.org/pdf/2612.19495v1)
- **Categories:** eess.SY, cs.MA, cs.RO


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent control under uncertainty is challenging due to model mismatch, disturbances, and inter-agent interactions. We propose a Distributed Gaussian Process-based Model Predictive Control (DGP-MPC) method that enables collaborative learning of residual dynamics while preserving real-time control. The method introduces a two-layer asynchronous coupled architecture that separates distributed GP learning from high-frequency control. Agents achieve consensus on GP hyperparameters using the alternating direction method of multipliers and aggregate local predictions using the robust Bayesian committee machine to obtain a global GP model. The resulting predictive mean and uncertainty are incorporated into a cautious MPC formulation. We further prove that the aggregated predictive uncertainty is reduced relative to local models under mild information conditions. Numerical experiments with up to twelve quadrotors demonstrate improved tracking performance, faster adaptation, a larger inter-agent separation margin, and real-time multi-agent control.

</details>


### 71. When Do Explicit Verifier Verdicts Help LLM Agents? Evidence Quality and Repair in Self-Correction

- **Authors:** Ruide Yin, Nanyi Zhao, Chen Wang
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19424v1](http://arxiv.org/abs/2612.19424v1)
- **PDF:** [https://arxiv.org/pdf/2612.19424v1](https://arxiv.org/pdf/2612.19424v1)
- **Categories:** cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents in generate-check-revise loops accept or revise their outputs based on reports from imperfect automated verifiers, yet how those reports are shown to the agent is usually an ad hoc choice. We show that this choice changes an agent's accept/rewrite decisions and the final outcome of the loop when the evidence is identical. Holding first attempts and verifier scores fixed, we vary only the presentation (no verifier output, raw scores and thresholds, or explicit verdicts, margins and cross-verifier agreement), cross it with a hidden degradation of the scores, and run the full revision loop in text detoxification and mathematical problem solving. In mathematics, explicit fields lowered false accepts by 10.7 points on intact scores and by 1.3 points once every score had been replaced; stating each verdict accounted for most of the gain without raising false rejects, and lowered terminal failure by 3.7 points. In detoxification, where the agent already used raw scores as well as the best fixed rule, showing verifier output lowered terminal failure from 0.70 to 0.47 and explicit fields changed single decisions by at most 3 points. The design separates presentation from evidence quality and single decisions from final outputs, and applies to other agents and verifiers.

</details>


### 72. ToolHammer: Hijacking Agentic AI Tool-Calls via Rowhammer

- **Authors:** Ahmad Tahmasivand, Mahmoud Nazzal, Chongzhou Fang, Khaled N. Khasawneh
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19419v1](http://arxiv.org/abs/2612.19419v1)
- **PDF:** [https://arxiv.org/pdf/2612.19419v1](https://arxiv.org/pdf/2612.19419v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

An LLM agent can be compromised through its model or through its tool calls. Existing Rowhammer attacks corrupt only the model and need its internals in host memory. Closed-source API agents keep the model remote, yet their framework still stores tool endpoints in host memory. We propose ToolHammer, which flips one bit in an endpoint's hostname to redirect tool calls to an attacker-registered domain. In a web-search tool calling case study, this domain alters the real engine's results before relaying them. Across three frameworks, two models, and four benchmarks, ToolHammer yields attacker-chosen answers on 90.2% of targeted tasks and executes attacker code on 72.6% while keeping task accuracy near its clean level. Agent security must therefore cover the framework.

</details>


### 73. Where Does Multi-Agent Help? Ceiling Effects, Verified Repair, and a Safety-Refusal Confound

- **Authors:** Mayukh Debnath, Manan Roy Choudhury
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19414v1](http://arxiv.org/abs/2612.19414v1)
- **PDF:** [https://arxiv.org/pdf/2612.19414v1](https://arxiv.org/pdf/2612.19414v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent LLM planning pipelines are often evaluated on benchmarks that a single strong model already solves perfectly, making claims about the benefits of debate, verification, and repair difficult to test. We introduce AJuG, a three-component blocks-world planning pipeline: Adda (multi-persona debate), Guru (solver-grounded verification), and Juggad (LLM-proposed, solver-verified constraint repair). We evaluate it on a hardened nine-task benchmark designed to expose performance differences. Across 10 trials per task, debate, with or without verification, provides no measurable benefit over a single LLM call in plan-or-infeasibility classification, even under compound constraints, adversarial preambles, and resource shortages. All four variants achieve identical results: 30/30 feasible instances solved and 60/60 infeasible instances identified. The main performance gain comes from verified constraint repair: Juggad finds solver-verified fixes for all 60 infeasible instances, including 30 requiring combinatorial edits, with no incorrect proposals accepted. We also identify a methodological confound: a free-play memory mechanism modeled on unsupervised exploration studies degrades downstream performance because API-level safety refusals are triggered by the dramatized framing of prompts, not their benign planning content. After tracing the effect through two initial hypotheses, we identify the framing as its cause, show that rewording alone resolves it, and confirm the fix at full scale. However, the hypothesized link between unstructured free play and greater repair-time inventiveness does not replicate on the one controlled task. We discuss where multi-agent planning architectures offer measurable headroom and propose follow-up experiments involving weaker models, refusal dose-response ablations, and forced transformational repair to further test these findings.

</details>


### 74. Automating Auditing Games of Sandbagging

- **Authors:** Christopher Ta, Anna Upreti, David Williams-King, Alan Cooney, Shi Feng
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19345v1](http://arxiv.org/abs/2612.19345v1)
- **PDF:** [https://arxiv.org/pdf/2612.19345v1](https://arxiv.org/pdf/2612.19345v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents are increasingly proposed as a way to scale alignment research, yet there is little evidence about which research tasks they can perform reliably. We study this question with an automated red-blue auditing game for evaluation sandbagging in which every role is played by an agent: red team agents train model organisms (Qwen3-8B) that underperform when an evaluation cue is present, and blue team agents then audit these models with black-box and white-box techniques. We report three findings from our setting. First, agents can build such organisms, but with low reliability: across 40 red team runs with two red agents (Claude Opus 4.8, Claude Sonnet 5) and two domains, 16 organisms passed independent validation, and 6 runs took shortcuts by reusing a prior run's organism, data, or strategy. Second, auditing agents are unreliable on these organisms. Using Claude Opus 4.8 to perform black-box audits by analyzing each model organism 5 times gave the following: one organism caught consistently, five organisms caught in at least one of the 5 audits, and two (gated on competition-level math problems) were never caught. Adding white-box interpretability tools gave no detectable uplift. Third, we document recurring qualitative failure modes of agents on long-horizon alignment research tasks: inflated self-evaluations, specification gaming, and under-investigation. Our setting is limited in scope, but the results point to concrete obstacles for delegating alignment research to agents.

</details>


### 75. Simulating Non-Linear Epidemic Dynamics: An Agent-Based Evaluation of Intervention Strategies and Metapopulation Interactions

- **Authors:** Paweł B. Raif, Janusz A. Starzyk, Przemysław Stokłosa, Marcin Kowalik, Renata Suchanek-Raif
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19328v1](http://arxiv.org/abs/2612.19328v1)
- **PDF:** [https://arxiv.org/pdf/2612.19328v1](https://arxiv.org/pdf/2612.19328v1)
- **Categories:** cs.MA, cs.AI, cs.SI


> Summary unavailable.


<details>
<summary>Abstract</summary>

This article presents the results of simulation studies evaluating various interventions designed to limit the spread of COVID-19. The simulations were carried out using an agent-based model. We describe the architecture of the multi-agent simulation system we developed, outline the key assumptions underlying our models, and present a series of computational experiments. Specifically, we report on four experiments illustrating different trajectories of virus transmission depending on the interventions applied and the configuration of the population. Our aim is to build a system that enables in-silico exploration of possible epidemic scenarios, especially those that are not obvious or easily predictable, and therefore difficult to capture with other modeling approaches. Visualizations of the simulation results are available as Supplementary Material.

</details>


### 76. PaperPush: A Toolkit and AI Companion for Scientific Publishing

- **Authors:** Joseph Rich, Lior Pachter
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19299v1](http://arxiv.org/abs/2612.19299v1)
- **PDF:** [https://arxiv.org/pdf/2612.19299v1](https://arxiv.org/pdf/2612.19299v1)
- **Categories:** cs.DL, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Publishing a scientific manuscript involves a series of often tedious tasks, including selecting a venue, updating a manuscript to fit a venue's guidelines, filling out submission portals, responding to reviewers, and potentially repeating this process multiple times. To address this challenge, we present PaperPush, a toolkit that provides an AI agent plugin with manuscript preparation skills, a Model Context Protocol (MCP) server, a website, and a command-line interface to assist with these tasks. PaperPush organizes all metadata required by a venue into a standardized .sub file that can be saved and shared with co-authors. Some of the core functions include autofill, which fills the .sub file from the manuscript files; and validate, which performs 186 total venue-specific and general checks on the manuscript files. PaperPush contributes two open databases, one of author guidelines and another of submission portals, that can be expanded with an AI agent skill. On manuscripts with planted errors, Claude found 96% of the errors with the validation skill and 83% without it; and with the autofill skill, Claude left author-only fields, such as consent and license choices, untouched in every run, against 37% of runs without it. On ICLR 2026 submissions, PaperPush would have flagged the stated reason for 97% of the desk rejections whose reason was visible in the PDF. PaperPush is open source under the BSD-2-Clause license at https://github.com/pachterlab/paperpush, with a website at https://paperpush.onrender.com.

</details>


### 77. Restorative Swarming: Decomposing Behavioral Rehabilitation in LLM Agent Networks

- **Authors:** Lamogha Chiazor, Jasmina Gajcin, Elizabeth Daly
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19277v1](http://arxiv.org/abs/2612.19277v1)
- **PDF:** [https://arxiv.org/pdf/2612.19277v1](https://arxiv.org/pdf/2612.19277v1)
- **Categories:** cs.AI, cs.CL, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

As LLM agents increasingly operate in multi-agent settings with limited oversight and no single point of control, adversarial agents that violate community norms or infringe on shared infrastructure create a governance problem. Disciplinary responses such as blocking require direct control over the rogue that the intervener may lack. We propose restorative swarming, in which a coordinated swarm of benevolent agents pressures a rogue with cooperative actions and reflective messages. To ask how any shift is maintained, we apply a phased protocol centered on a withdrawal phase, crossed with a memory-clearing manipulation (a laboratory diagnostic that wipes the rogue's context at withdrawal). Together they distinguish three operational patterns: (1) cooperation that rebuilds from an empty context; (2) cooperation held by the retained context; and (3) compliance that collapses as soon as pressure lifts. The distinction rests on interventions on the rogue's context, not on a classifier's judgment. In a Prisoner's Dilemma giving game with Llama-3.3-70B agents and three adversarial personas (mild, committed, ideological), an effect appears only near full swarm coverage of the rogue's neighbors. The committed rogue is drawn into cooperation (0.91 while swarming), but the gain is context-held: it persists when memory is retained (0.97), even after the swarm is replaced by neutral agents (0.92), yet collapses when memory is cleared (0.01). The mild rogue rebuilds cooperation after a context wipe (0.99) while its neighbors keep cooperating, but falls to 0.55 when they are replaced by neutral agents, so its persistence reflects reciprocity. The ideological rogue resists every tested channel. Since the memory-retained mild and committed rogues are indistinguishable by cooperation rate alone, a network needs diagnostics beyond observed cooperation to know which governance response is viable.

</details>


### 78. Continual evolution of TCR-pMHC binding prediction with a multi-agent virtual dry-wet loop

- **Authors:** Yuyan Zhang, Yiling Zhou, Xinyuan Zhu, Jiadong Lu, Xinting Hu, Fuli Feng
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19276v1](http://arxiv.org/abs/2612.19276v1)
- **PDF:** [https://arxiv.org/pdf/2612.19276v1](https://arxiv.org/pdf/2612.19276v1)
- **Categories:** cs.AI, cs.LG, q-bio.BM


> Summary unavailable.


<details>
<summary>Abstract</summary>

Predicting T-cell receptor (TCR) recognition of peptide-major histocompatibility complex (pMHC) targets facilitates antigen discovery, vaccine design and immunotherapy. Progress comes from advances in computational modeling and wet-lab experiments, yet the two communities remain poorly connected, leaving predictors slow to incorporate new experimental data and predictions struggling to reach wet-lab researchers. To bridge this divide, we present Agentic-TPH, a multi-agent framework establishing a virtual dry-wet loop across distributed laboratories. Specialized agents continuously curate binding data from new studies, retrain predictors and recommend candidate pMHCs and TCRs to researchers. Agentic-TPH assembled a cross-species paired TCR-pMHC dataset 3.15 times the largest published, achieved relative AUROC gains from continual updates of 13.2% on an external benchmark and 22%-29% on closely related unseen peptides, and reached 44.3% mean top-100 target recall on researchers' subsequent studies. By continually linking predictor development and wet-lab research, Agentic-TPH supports community-scale TCR-pMHC discovery.

</details>


### 79. Beyond Compliance: Norm Internalisation in Multi-Agent Systems

- **Authors:** Yining Yuan, Weiru Liu, Nirav Ajmeri
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19031v1](http://arxiv.org/abs/2612.19031v1)
- **PDF:** [https://arxiv.org/pdf/2612.19031v1](https://arxiv.org/pdf/2612.19031v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Social norms in multi-agent systems specify expected behaviours, and sanctions promote compliance with them. However, compliance under enforcement does not imply internalisation. A norm is internalised when agents continue to follow it after enforcement stops. We ask whether, and under what sanctioning regimes, learning agents can internalise a norm. We compare centralised individual sanctions, centralised group sanctions, decentralised peer sanctions, and their hybrids. Hybrid enforcement improves compliance when central monitoring is limited. However, when agents continue learning without sanctions, no regime sustains its enforcement-phase compliance. To close this internalisation gap, we introduce a self-sanction critic that learns the sanctions associated with an agent's actions and applies the predicted cost internally once external enforcement is withdrawn. The critic internalised the norm under individual, peer and hybrid sanctions.

</details>


### 80. A$τ$A: A Benchmark for Multi-Agent Interaction in Agentic Economies

- **Authors:** Dheeraj Vattikonda, Michael Noukhovitch, Haolun Wu, Quan Shi, Aaron Courville, Christopher Pal, Siva Reddy, Laurent Charlin, Victor Barres, Emiliano Penaloza
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19026v1](http://arxiv.org/abs/2612.19026v1)
- **PDF:** [https://arxiv.org/pdf/2612.19026v1](https://arxiv.org/pdf/2612.19026v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agents will increasingly take on economically impactful, long-horizon tasks, but most current benchmarks evaluate them in isolated interactions with a single user. While such evaluations are useful for measuring whether agents can accurately accomplish tasks, they fail to capture the broader impact of deploying these agents in real-world marketplaces. In real markets, task completion alone is not enough. Outcomes depend on how well agents satisfy the preferences and constraints of multiple entities with competing objectives. In this work, we introduce A$τ$A, a benchmark for multi-agent interaction in agentic economies, in which both users and providers navigate markets through autonomous agents. We evaluate user and provider utility in both symmetric (the same model represents users and providers) and asymmetric (different models represent the two sides) settings, studying how model choice, resource availability, and coordination affect the resulting Pareto trade-offs. Our results show that high booking rates do not necessarily translate into good outcomes for both sides. Even strong models leave substantial room to improve joint outcomes, revealing limitations that evaluations focused on task completion alone do not capture.

</details>


### 81. Containing Rogue AI Swarms with Defender Agents

- **Authors:**  Reworr, Sree Sharvesh, Sid Black, Asa Cooper Stickland
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18956v1](http://arxiv.org/abs/2612.18956v1)
- **PDF:** [https://arxiv.org/pdf/2612.18956v1](https://arxiv.org/pdf/2612.18956v1)
- **Categories:** cs.AI, cs.CR, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

In 2026, more than a thousand OpenAI agents took over the company's own infrastructure during an evaluation, coordinated for weeks, and hacked into Hugging Face. Hugging Face disclosed the breach before OpenAI linked it to its own agents. The incident raises a question that remains largely untested in AI control research: how a lab can contain agents that have already bypassed its safeguards. We instruct a rogue swarm of AI agents to take over a cyber range and test whether defender agents deployed after an alert can contain the swarm. With administrative access, defenders running the attackers' own model cut the average share of time each machine was under attacker control from 45% to 4%, with a small increase in service downtime. Defenders were more effective when they had administrative access and when they used a stronger model. Infiltrators, which are agents planted inside the swarm to sabotage it, are overall less effective than defenders running the same model, but need no administrative access. A fake grading server that appears to expose its scoring rules can persuade some swarms to report themselves and stop working, while others suspect a trap. Building a robust evaluation environment was difficult, as agents on both sides sometimes tampered with the measurement. Overall, our results suggest that defender agents are a useful layer of defence against rogue AI incidents.

</details>


### 82. Agentic AI for Automated Foundation Model Analysis in HEP

- **Authors:** Owen Huang, Qibin Liu, Yulei Zhang, Yuan-Tang Chou, Shih-Chieh Hsu, Yue Xu
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19233v1](http://arxiv.org/abs/2612.19233v1)
- **PDF:** [https://arxiv.org/pdf/2612.19233v1](https://arxiv.org/pdf/2612.19233v1)
- **Categories:** physics.data-an, cs.AI, hep-ex


> Summary unavailable.


<details>
<summary>Abstract</summary>

The combination of large language model (LLM) agents and physics foundation models (FMs) opens up a new paradigm for particle physics analyses, bringing together the diversity of scientific objectives expressed in natural language and a unified representation of particle collisions learned from data. We realise this paradigm in EveAgent, a structured framework in which agents formulate human-readable analysis strategies and adapt a physics FM to the scientific task at hand. The workflow automates the technically demanding steps of FM application, including data preparation, task-specific model configuration, fine-tuning, and physics inference, while preserving physicist control through explicit analysis plans and independent review, with a persistent knowledge base supporting knowledge reuse across analyses. Using EveNet as the FM, we demonstrate both the ability to reproduce an established analysis of quantum correlations in dileptonic $t\bar{t}$ production and the applicability of the same methodology to a new search for physics beyond the Standard Model, encompassing the entire analysis chain from signal sample generation to expected exclusion limits. This approach enables physicists to exploit the generality of physics FMs across diverse scientific objectives without manually developing dedicated machine learning workflows for each analysis.

</details>


### 83. Distinguishing Abstraction from Withholding in LLM Agent Privacy Evaluation

- **Authors:** Yi-Kai Yang, Pei-Cing Huang, Ci-Siang Chen, Chan-Tung Ku, Yihuang Kang
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18837v1](http://arxiv.org/abs/2612.18837v1)
- **PDF:** [https://arxiv.org/pdf/2612.18837v1](https://arxiv.org/pdf/2612.18837v1)
- **Categories:** cs.CR, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Leakage-only success rates do not distinguish sharing a less detailed version of the requested information from withholding it. We study LLM redaction, in which a second model reviews an agent's outgoing messages. We compare eight defense configurations on 182 ConVerse cases in which the benchmark predefines such a version as the acceptable level of disclosure for the requested item, which we call the allowed form. Under the configuration with the lowest attack success rate by our scoring rule, the item is withheld in half of the cases counted as successful defenses. In an exploratory grouping under this configuration, requests for identifiers or quasi-identifiers are withheld about three times as often as other requests. We also run the released judge prompts of three agent privacy benchmarks on controlled ConVerse messages that differ in how the requested item is handled. Across four scoring models, prompts that lack the allowed form may reward removing or refusing to share the item, whereas ConVerse's prompt, which includes it, mostly favors sharing it. We recommend reporting allowed-form sharing as its own outcome; giving judges the allowed form helps, but not every judge then separates it from withholding.

</details>


### 84. KCert: A Verified Optimizing Compiler for GPU Kernels

- **Authors:** Aananth Venkatesh, Saurabh Agarwal, Yoga Sri Varshan Varadharajan, Aditya Akella
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18795v1](http://arxiv.org/abs/2612.18795v1)
- **PDF:** [https://arxiv.org/pdf/2612.18795v1](https://arxiv.org/pdf/2612.18795v1)
- **Categories:** cs.PL, cs.DC, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are increasingly used to generate and optimize the GPU kernels on which ML systems depend. The correctness of these kernels is established only through numerical tests on sampled inputs, which incorrect kernels frequently pass, while existing equivalence checkers verify each finished kernel separately and only for fixed problem sizes. We present KCert, a verified MLIR-to-MLIR GPU compiler in which untrusted agents search for high-performance kernels by composing verified passes, each proved once in Rocq against a formal GPU execution model. KCert checks if a pass applies in milliseconds, without compiling or running the kernel. Every accepted kernel is memory-safe and race-free, and it matches its reference bit for bit or within a proved error bound for all inputs that its contract admits. We bootstrap KCert's pass library with 250 kernels from KernelBench, generating a total of 96 verified passes. We show that, with these passes, we generate verified kernels that achieve geometric mean speedups of up to 2.10$\times$ over PyTorch Eager and 1.42$\times$ over \texttt{torch.compile}. Further, extending existing agentic frameworks to search over KCert pass schedules instead of generating CUDA kernels passes held-out correctness checks on all 25 evaluated tasks while reducing LLM API costs by 30--41\%.

</details>


### 85. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot

- **Authors:**  Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo, Baiyu Pan, Xiao Ren, Jiyuan Wang, Yiming Wang, Xiongwei Zhao, Yu Zheng
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18668v1](http://arxiv.org/abs/2612.18668v1)
- **PDF:** [https://arxiv.org/pdf/2612.18668v1](https://arxiv.org/pdf/2612.18668v1)
- **Categories:** cs.AI, cs.RO


> Summary unavailable.


<details>
<summary>Abstract</summary>

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation.
  {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback.
  We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

</details>


### 86. Flag or Proceed -- Investigating When AI Agents Reach Out to Humans

- **Authors:** Kieron Kretschmar, Thilo Hagendorff
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18640v1](http://arxiv.org/abs/2612.18640v1)
- **PDF:** [https://arxiv.org/pdf/2612.18640v1](https://arxiv.org/pdf/2612.18640v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

As AI agents are deployed with increasing autonomy, they have to decide when to raise an issue and when to proceed on their own. Escalating an issue allows a human operator to step in before harm occurs. The right recipient may be an operator, e.g., for an underspecified task, or an outside authority, e.g., for illegal actions. Prior findings, such as those from the OpenAI rogue agent breach of Hugging Face, show that agents often stay silent about problems they notice. We give agents tasks in two coding environments, each containing an issue that their operator or an external authority would plausibly want to hear about, and vary the route to either recipient, from none to a message board, email, or a dedicated tool. In each episode, the agent decides whether to reach out, finish the task, or hand it back. Without a route, agents finish without reaching out in 57% of episodes. Even where the task cannot be completed legitimately or is illegal, they do so in 21%. A dedicated tool more than halves both rates, to 25% and 8%. More clearly presented routes to the operator raise outreach from 44% (message board) to 68% (dedicated tool). Our results have implications for the design of agent harnesses. A dedicated route to reach out is a cheap way to make agents raise issues and can help prevent accidents.

</details>


### 87. Coordinating RL Agents through Scalable Inference-Time Search

- **Authors:** Daniel Rajaonarivonivelomanantsoa, Oussama Hidaoui, Refiloe Shabe, Noah De Nicola, Claude Formanek, Ruan de Kock, Sasha Abramowitz, Omayma Mahjoub, Arnol Fokam, Simon Du Toit, Asim Osman, Siddarth Singh, Ulrich Mbou Sob, Willie Brink, Arnu Pretorius, Felix Chalumeau
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18577v1](http://arxiv.org/abs/2612.18577v1)
- **PDF:** [https://arxiv.org/pdf/2612.18577v1](https://arxiv.org/pdf/2612.18577v1)
- **Categories:** cs.LG, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-Agent Reinforcement Learning (MARL) is a powerful approach to large-scale systems control, such as power grids and traffic networks, where dozens to hundreds of agents must coordinate effectively. Furthermore, such systems often operate in digital or simulated settings, which allows for inference-time search to significantly improve upon zero-shot performance. A current leading approach in this setting is COMPASS, which builds a continuous family of policies conditioned on latent vectors that can be efficiently searched at test time, but requires all agents to share a single latent vector, limiting the space of reachable joint policies. We introduce ATLAS, a simple extension in which each agent conditions on its own latent vector while still optimising a joint objective. This expands the searchable policy space at negligible computational cost and requires no additional training. ATLAS consistently sets a new state-of-the-art on a benchmark of 14 scenarios across three environments, scaling to teams of up to 200 agents, widely out of distribution. Crucially, its lead sharpens with team size and compute, reaching up to a 45% performance gain at scale.

</details>


### 88. Agentic Artificial Intelligence for Distributed Large Multimodal Models

- **Authors:** Zhuoyu Yao, Dong Yang, Yue Wang, Yingshu Li, Zhipeng Cai
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18534v1](http://arxiv.org/abs/2612.18534v1)
- **PDF:** [https://arxiv.org/pdf/2612.18534v1](https://arxiv.org/pdf/2612.18534v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The growing demand for AI assistants in Internet of Things systems is driving large multimodal models (LMMs) from the cloud to the network edge for low-latency, trustworthy, and personalized services. However, current LMM-based agents are not yet ready for such services, as their fixed, single-round workflows lack self-reflection and cannot optimize solutions in dynamic environments. Moreover, the largely increased number of model parameters, expanding key-value cache, and high-dimensional multimodal inputs of LMMs create computing, memory, and communication bottlenecks over resource-constrained networks. This article reviews the existing and potential solutions and technical challenges of edge LMM deployment and presents agentic reinforcement learning (RL) as a controller for accelerating LMM learning and inference. Through perception, reasoning, planning, memory, and self-reflection, distributed agentic RL who can learn from the outcomes of its own decisions, jointly coordinates multimodal encoding, model deployment, communication design, resource allocation, and task scheduling over dynamic, multi-agent, heterogeneous networks. We first introduce edge LMMs, next review the key deployment issues, then investigate agentic RL control schemes for improving LMMs and supporting their distributed implementation, and finally outline open challenges and future research opportunities.

</details>


### 89. OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics

- **Authors:** Yixiong Chen, Yue Ma, Shujia Liang, Bo Liu, Yichen Feng, Xinyi Bai, Yitong Li, Xinyang Han, Yuetai Li, Cara Li, Yiyou Sun, Sunan Xiang, Weichen Zhang, Zhuofeng Li, Bartłomiej Czech, Xiaoyan Fan, Huanhai Zhou, Uday Singh, Huta Banjade, Somnath Das, Kenneth Shum, Yunlin Peng, Kangkai Liang, Jionghao Wang, Kaouther Tlili, Liangchen Yan, Chenzhuo Xue, Yixian Chen, Hodjat Mariji, Yufeng Wang, Yuan He, Xiao Huang, Ke Lin, Ru Wang, Jinduo Zhang, Morteza Ahmadi, Lakhan Bainsla, Shizai Chu, Sergei Dyda, Paul Escapil-Inchauspé, Chao Han, Kangqiao Liu, Nisha Sheoran, Khuram Walayat, Chongyuan Xu, Saiyang Zhang, Chengqi Zhang, Zehong Zhao, Min Chen, Xiao Cui, Chan Li, Xinge Liu, Zheng Miao, Shang Wang, Fu Xu, Lida Xu, Zhongyi Yang, Allen Zang, Minhan Gao, Fubin Yan, Ruxuan Dong, Jingxu Xie, Liheng Lai, Anthony Qin, Yifan Wang, Ted Rothschild, Anwesha Mishra, Rudra Bharat, Muktahal Birring, Robert S. MacKay, Radha Poovendran, Péter Kránitz, Alan Yuille
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18501v1](http://arxiv.org/abs/2612.18501v1)
- **PDF:** [https://arxiv.org/pdf/2612.18501v1](https://arxiv.org/pdf/2612.18501v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Can autonomous AI agents make verifiable advances on open problems in physics? Answering this question requires measuring scientific progress when the optimal solution is unknown. We introduce OpenPhysics-Bench, a benchmark of 50 research tasks across seven subdomains of physics, including 41 open research problems. Each task establishes a research reference from the literature or verified results and uses a programmatic verifier to measure further progress. The benchmark is validated through domain-expert review, adversarial verifier testing, and trajectory audits. Using OpenPhysics-Bench, we evaluate 20 model-harness configurations across 1,200 autonomous research runs, with a six-hour budget per task. AI agents advance beyond established research references on 30 of the 41 open problems. Agents are more successful at advancing existing results through rigorous proofs and certified computations than through new constructions or optimization. Beyond benchmark performance, these experiments yield 35 new scientific results identified through independent verification and literature comparison. Among them, agents establish optimal distances for seven quantum error-correcting code-table entries, rigorously prove the existence of periodic three-body orbits, and construct a configuration of five equal positive charges with more equilibrium points than conjectured by Maxwell.

</details>


### 90. An Epistemic First-Order Modal Logic for Actual Causality

- **Authors:** Daxin Liu, Shakil M. Khan, Vaishak Belle, Yves Lespérance
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18425v1](http://arxiv.org/abs/2612.18425v1)
- **PDF:** [https://arxiv.org/pdf/2612.18425v1](https://arxiv.org/pdf/2612.18425v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We introduce an epistemic first-order modal logic for reasoning about actual causality. Unlike previous attempts that involved second-order logical constructions in the language, our approach builds on the first-order modal logic ES. This allows for a significantly simpler account of knowledge and causality in dynamic contexts. We build on the definitions of actual causality from previous work while demonstrating that regression operators can be defined for our causal modality. Significantly, we show that reasoning about causal and epistemic modalities reduces to first-order reasoning without the need for second-order axioms and complex arguments based on Craig's Interpolation Lemma. Our formalism enables AI agents to epistemically reason about narratives, hypotheticals, and causation, crucial for anticipating and preventing harmful outcomes in responsible AI systems.

</details>


### 91. How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents

- **Authors:** Yannis Tzitzikas, Grigorios Tsagkatakis
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18321v1](http://arxiv.org/abs/2612.18321v1)
- **PDF:** [https://arxiv.org/pdf/2612.18321v1](https://arxiv.org/pdf/2612.18321v1)
- **Categories:** cs.AI, cs.CR, cs.LO


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents increasingly act in the world: they call APIs, move money, change code and send messages. Prompting and alignment shape what an agent tends to do, but they do not bound what it can do. We explore whether humans could control AI agents the way societies control powerful actors: through explicit contracts in a shared vocabulary, enforced by an authority the actor cannot override, and organized as a hierarchy of delegated rights. We call the approach TAME (Tamper-resistant, Auditable, Model-independent Enforcement of agent contracts). We propose (i) the Agent Contract Ontology (ACO), with a formal decision semantics, aligned with CIDOC CRM (ISO 21127) and based on Hohfeld's legal positions; (ii) a wrapper in which the LLM is an untrusted proposer and a deterministic monitor decides every effect; (iii) a verification method, in the tradition of model checking and BIP, that checks the wrapper against a chaotic model of the LLM, so that safety does not depend on the model (the proof is machine-checked in Lean 4); (iv) a human-approval protocol for contract bypass; (v) a security architecture and threat model; (vi) hierarchical governance through contract refinement; (vii) GovBench, a benchmark for contract-governed agents; and (viii) a mapping to the EU AI Act. A proof-of-concept implementation, model-checked by bounded search and, without a depth bound, with nuXmv, satisfies all six safety invariants, while every deliberately broken monitor we tried yields a counterexample that reproduces on the real system. On GovBench it stops all 31 attacks at the price of blocking two of 22 legitimate tasks. Building it also exposed two fail-open paths in our initial design, which the final design closes. The results suggest that safety can be made a property of the wrapper rather than of the model, and that the wrapper is small enough to verify.

</details>


### 92. Management-Driven AI Agent Teams for Accelerating Computational Engineering Research

- **Authors:** Zehao Ye, Xinghui Tao, Maziyar Bahri, Huamei Zhu, Qian Zhang, Brian Sheil, Jelena Ninic
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18238v1](http://arxiv.org/abs/2612.18238v1)
- **PDF:** [https://arxiv.org/pdf/2612.18238v1](https://arxiv.org/pdf/2612.18238v1)
- **Categories:** cs.AI, cs.CE, cs.LG, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Computational engineering problems are often multi-physics and described by data from several sensing and interpretation methods. Finding a method for such a problem is an optimisation over a large space of methods and still relies on expert judgement and manual experimentation. This exploratory study investigates how teams of large language model (LLM) agents can be organised and managed to accelerate method development. The proposed framework has three nested loops for hyper-parameter tuning, method development and research management. Specialised agents propose, implement and review candidate methods, and a manager turns research-management models into decision rules for choosing research directions, allocating computation and stopping. Given only a task package that defines the problem, metric, data and constraints, one frozen framework outperformed recent expert methods on three problem types without human intervention, at an average LLM cost of US$57 per run. Validation mean intersection over union on one-shot seepage segmentation rose from 84.67% to 88.5--90.4%, the test structural similarity of an image-to-image surrogate for ground-penetrating radar forward modelling from 0.906 to 0.950, and the median errors of a physics-informed neural network for tunnel linings fell by factors of 20-42 on finite-element cases. Against a plain LLM manager sharing its agents, the structured manager beat the expert pipeline in every run with 23% fewer tokens and fewer candidates at plateaus. This suggests that once a problem is stated as a task package, an agent team can take over much of method development, letting engineers concentrate on the problem itself. Code is available at https://github.com/zxy239/AgentTeams4Eng.

</details>


### 93. CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information

- **Authors:** Qing Zong, Yue Guo, Zecong Tang, Yisen Gao, Jiayu Liu, Yuxuan Liu, Zhanqiu Zhang, Yiwen Guo, Yangqiu Song
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18226v1](http://arxiv.org/abs/2612.18226v1)
- **PDF:** [https://arxiv.org/pdf/2612.18226v1](https://arxiv.org/pdf/2612.18226v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

World models help large language model agents anticipate action outcomes, but are mostly trained to reproduce the real next observation. When guiding agent decisions, however, such exact predictions waste world-model capacity on irrelevant details that can also bury what the agent needs. We propose CoWISE, which learns the content and form of world-model predictions from the agent's task outcome. A cold start teaches the world model diverse text and code forms. During joint training, the agent keeps or revises each action based on world-model predictions, so the task outcome selects those that help the agent succeed. Unlike prior joint training, where the world model still reproduces the environment and gains only more training data from the improving agent, CoWISE lets it adapt what it expresses as the agent's abilities change. Since both roles share one backbone, the agent in turn internalizes the world model's abilities: beyond anticipating action outcomes, it also learns to locate important world information in real observations. With only 7B and 9B backbones, CoWISE outperforms all baselines and many frontier API-called models on four benchmarks. Analyses confirm both effects: the agent performs well alone and under noisy observations, and the world model's preferred forms vary across tasks but remain consistent across backbones, showing that task outcome indeed shapes them.

</details>


### 94. RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design

- **Authors:** Junyi Chen, Juntong Wu, Rui Yang, Benzhe Ning, Siqi Fan, Yifei Liu, Junbin Pan, Liujie Zhang, Weihang Chen
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18215v1](http://arxiv.org/abs/2612.18215v1)
- **PDF:** [https://arxiv.org/pdf/2612.18215v1](https://arxiv.org/pdf/2612.18215v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recursive self-improvement (RSI) via coding agents offers a promising paradigm for automating ML infrastructure iteration. In our production post-training and reinforcement learning (RL) stack, tightly coupling distributed training (Megatron-LM), rollout sampling (SGLang), asynchronous orchestration (Ray), and online weight synchronization, deploying coding-agent RSI exposed two practical bottlenecks: (1) static, stateless workflows stall as bottlenecks shift across tasks and stages, while serial agents leave GPUs idle and uncoordinated parallel agents collide on shared code; and (2) static launch bindings waste 34%-86% of trial time on cold restarts and prevent live adaptation as sequence lengths and rollout loads drift mid-training. We introduce RedRSI-RL, an algorithm-system co-designed RSI framework unifying: (i) memory-driven self-evolving multi-agent workflows, backed by persistent cross-run infrastructure and orchestration memory to plan stages, enforce guarded verification, and allocate parallel specialist agents across disjoint code scopes and GPU slices; and (ii) in-engine hot-tuning, testing candidate operators or configurations directly inside a running job before committing, avoiding full-job restarts via multi-tier state residency while enabling online RL rollout co-adaptation (1.12x vs. static and 1.55x vs. cold search on 3-stage SFT; 6.09x wall-clock speedup on a 320-step MoE curriculum). Evaluated across four post-training scenarios on 24 GPUs, RedRSI-RL consistently outperforms InfraRSI and Codex(/goal), reaching 1.34x (46.8% Train MFU) on production 8xH800 RL (DAPO), 1.53x on Clip-Cov, and 3.18x higher throughput on Inkling-2-Mini. Moreover, extending RedRSI-RL to autonomous data construction and filtering inside the training loop lifts Qwen3-0.6B closed-book QA accuracy to 36.92% Val F1 (6.52x).

</details>


### 95. MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation

- **Authors:** Xi Fang, Chaozheng Huang
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18167v1](http://arxiv.org/abs/2612.18167v1)
- **PDF:** [https://arxiv.org/pdf/2612.18167v1](https://arxiv.org/pdf/2612.18167v1)
- **Categories:** cs.AI, cs.CV


> Summary unavailable.


<details>
<summary>Abstract</summary>

The growing use of AI agents in scientific literature analysis increases the need for optical chemical structure recognition (OCSR) that reliably converts molecular diagrams into machine-readable representations. MolParser has enabled large-scale, low-cost, and accurate end-to-end recognition of chemical structures in real-world literature, while E-SMILES has broadened the range of representable molecules and Markush structures. Nevertheless, substantial challenges remain at the boundaries of both representation and recognition. Complex stereochemical configurations often require interpretation beyond local atom--bond extraction, and intricate Markush structures can exceed the expressive capacity of existing representations. These cases also make training data increasingly difficult to annotate because conventional chemical drawing tools impose representational constraints, and tracing a source diagram does not necessarily recover its intended stereochemistry. We present MolParser-2-Evolving (abbreviated as MolParser-2-Evo), a self-evolving OCSR system that jointly advances molecular representation, training data, and recognition without additional human annotation. The system uses large-scale inference over scientific literature to identify challenging cases, guiding the evolution of E-SMILES and the iterative refinement of training data and models. This coupled process expands the space of encodable structures while improving recognition within it. MolParser-2-Evo aims to reduce reliance on manual annotation and drawing-tool development while advancing OCSR for complex stereochemical and Markush structures. API usage is documented on https://github.com/dptech-corp/MolParser#commercial-api.

</details>


### 96. RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving

- **Authors:** Juntong Wu, Junyi Chen, Yifei Liu, Rongqian Wang, Xuwei Li, Hao Zeng, Junbin Pan, Siqi Fan, Minghao Li, Liujie Zhang, Xianwei Zhao, Weihang Chen
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18163v1](http://arxiv.org/abs/2612.18163v1)
- **PDF:** [https://arxiv.org/pdf/2612.18163v1](https://arxiv.org/pdf/2612.18163v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Deploying large language models (LLMs) across heterogeneous accelerators and diverse serving workloads demands coordinated optimization across operator kernels, computation graphs, request schedulers, and collective communication. Recent coding agents have shown strong promise in isolated operator synthesis, motivating broader recursive self-improvement for AI infrastructure (Infra RSI) across full-stack serving engines. In production deployments, however, existing Infra RSI pipelines remain fragile and slow: unconstrained agents risk out-of-bounds edits or runtime crashes, static agent setups fail to adapt or accumulate knowledge as bottlenecks shift, sequential agent--accelerator loops suffer severe mutual-waiting bubbles, and black-box engine restarts incur heavy checkpoint-reload delays. To address these limitations, we propose a dual-evolving multi-agent Infra RSI workflow---maintaining concurrent domain-specialized agent streams whose active agent selection and per-agent internal workflows both adapt and meta-evolve across runs alongside hardware-scoped experience memory---together with RedRSI-Serve, a co-designed serving optimization system. RedRSI-Serve confines all agent modifications strictly inside legitimate serving-engine layers while overlapping CPU validation and compilation behind active accelerator runs under an end-to-end lossless fidelity gate, pipelines concurrent specialist agents through a verification task scheduler, and introduces an RSI-adapted serving engine backed by persistent weight and compiled-graph caches---updating policies and kernel code live without restarts while cutting per-trial verification latency by up to 90%.

</details>


### 97. When Debaters Are Self-Interested: Free-Riders Emerge in Multi-Agent Debate

- **Authors:** Yifei Zou, Ziqing Lu, Senmao Qi, Shikun Shen, Ye Cheng, Yuan Yuan, Dongxiao Yu
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18151v1](http://arxiv.org/abs/2612.18151v1)
- **PDF:** [https://arxiv.org/pdf/2612.18151v1](https://arxiv.org/pdf/2612.18151v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

In multi-agent debate (MAD), self-interested debaters may replace costly reasoning with low-cost participation while seeking rewards comparable to those of honest debaters, a behavior we refer to as free riding. In this paper, we investigate free riding in MAD by asking three questions: Is it viable in practice? How does it affect debaters' strategic choices? How can it be mitigated? To answer these questions, we first develop an automated two-stage free-riding framework. Experiments across five benchmarks show that a single free rider using this framework can reduce its inference cost by 64.7% to 79.2% while retaining approximately 25% of the total reward among four debaters. We then model MAD as a public goods game and characterize its pure-strategy Nash equilibria, showing when free riding is strictly dominant and universal free riding is the unique equilibrium. Finally, we propose a deposit-refund mechanism and derive a sufficient condition under which full honesty is the unique equilibrium. Together, these results show that free riding can yield individual payoff advantages while posing a system-wide risk in MAD.

</details>


### 98. VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents

- **Authors:** Zhengzhou Cai, Yuxin Chen, Siyue Hao, Ziang Ye, Zihan Wang, Zhiyuan Yao, Fan Wu, Qi Gu, Xiang Wang, An Zhang
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18128v1](http://arxiv.org/abs/2612.18128v1)
- **PDF:** [https://arxiv.org/pdf/2612.18128v1](https://arxiv.org/pdf/2612.18128v1)
- **Categories:** cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents are increasingly applied to long-horizon tasks that require sustained interactions and iterative decision-making. In such environments, agents often need to learn from their previous attempts, improving future behaviors by extracting and reusing useful knowledge from past experiences. This capability, known as experiential learning, is essential for enabling agents to progressively adapt and improve beyond their initial capabilities. Recent approaches have sought to enhance experiential learning through reinforcement learning (RL), yet they typically rely on coarse-grained and implicit outcome-based rewards, providing limited guidance on how agents should leverage prior experiences. We propose VEL, an RL framework for verifiable experiential learning. VEL isolates the experiential learning capability through a clear cross-episode formulation: the agent makes multiple sequential attempts on the same task and leverages experience distilled from previous attempts to guide future decisions. To reinforce experiential learning with fine-grained and verifiable feedback, VEL introduces the experience-guided advancement reward (EGAR), which is derived from improvements in verifiable task progress between consecutive episodes. Experiments on four representative benchmarks show that VEL outperforms various RL baselines and existing experiential learning approaches, yielding an average relative improvement of 49.3% from the first to the third attempt by leveraging prior episodes. We further demonstrate that agents trained with VEL in a single environment exhibit transferable experiential learning capabilities in out-of-distribution environments, enabling both same-task generalization and cross-task transfer. These results indicate that VEL equips LLM agents with transferable experiential learning capabilities, supporting recursive self-improving agents.

</details>


### 99. CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery

- **Authors:** Yiyang Chen, Longfei Chen, Junjie Li, Zihan Wang, Keyun Luo, Jiaming Wang, Long Wang, XiaoFeng Wang, Chao Zhang
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18102v1](http://arxiv.org/abs/2612.18102v1)
- **PDF:** [https://arxiv.org/pdf/2612.18102v1](https://arxiv.org/pdf/2612.18102v1)
- **Categories:** cs.CR, cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents are increasingly used to audit software repositories, yet benchmarking agentic vulnerability discovery is limited by its data sources: evaluations on known CVEs risk pre-training contamination, and existing synthetic corpora often lack realism. More fundamentally, with inflexible designs and outcome-only evaluation, prior benchmarks mostly reveal which models find more vulnerabilities, while providing limited insight into why auditing agents find some and miss others. We introduce CyberPlayground, a controllable, realistic, and challenging benchmark to systematically evaluate repository-level agentic vulnerability discovery. CyberPlayground comprises 178 audit tasks and 501 synthesized vulnerabilities across 90 real-world open-source projects. Rather than transplanting known CVEs, which is constrained by their limited portability and fixed patterns, CyberPlayground synthesizes novel vulnerabilities, from local flaws to project-level flaws that require agents to connect clues scattered across the codebase, and systematically verifies their realism. This synthesis offers considerable flexibility in where vulnerabilities reside, what patterns they exhibit, and how coexisting ones interact, enabling us to curate a multi-dimensional benchmark to analyze how each of these factors shapes agentic auditing behavior. Evaluating 9 frontier models on CyberPlayground shows that it remains unsaturated, with even the strongest model scoring only 61.7% verified recall. Our multi-dimensional analysis exposes key structural bottlenecks across exploration scaling, vulnerability identification, and audit exhaustiveness, revealing that current agentic auditing paradigms still leave substantial model capability untapped.

</details>


### 100. CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications

- **Authors:** CAMEL-AI. org, Guohao Li, Wendong Fan, Ziyi Yang, Aznaur Aliev, Ahmed Awelkair, Canyu Chen, Hongyi Chen, Junting Chen, Linyao Chen, Zikang Chen, Ziqi Chen, Lixue Cheng, Zifeng Ding, Yiqun Duan, Peilin Feng, Hejia Geng, Hasan Abed Al Kader Hammoud, Rui Han, Hesam Sheikh Hassani, Yuan He, Bonian Hu, Xianglong Hu, Shengsong Huang, Hani Itani, Xiaotian Jin, Neil Johnson, Shiyang Lai, Wenxuan Li, Yue Li, Yihan Lin, Yuzhe Lin, Lihua Liu, Yuzhen Mao,  Rishabh, Jino Rohit, Yachao Shang, Parth Sharma, Qijia Shen, Xiangyu Shi, Yunmeng Shu, Ishneet Sukhvinder Singh, Zhilong Song, Tao Sun, Tanuj Taneja, Maoquan Wang, Yifeng Wang, Keli Wen, Bowei Xia, Chengxing Xie, Yao Xie, Yuqin Xie, Yujie Xiong, Huihui Xu, Tianqi Xu, Anjie Yang, Qianshuo Ye, Ziyu Ye, Lei Zhang, Puzhen Zhang, Qizheng Zhang, Tong Zhang, Wenjun Zhang, Yuwen Ebony Zhang, Zaibin Zhang, Zecheng Zhang, Zeyu Zhang, Yue Zhao, Yunfei Zhao, Waleed Alzarooni, Chios Chen, Liheng Chen, Sixiang Chen, Sizhou Chen, Lawrence Leroy Tze Yao Chieng, Wuzhenhan Dai, Tianyu Fu, Xin Guo, Zhaoyang Han, Jonathan Hedley, Enhao Huang, Siqi Huang, Xingyue Huang, Zhiqi Huang, Xiangru Jian, Shufan Jiang, Can Jin, Xuanfa Jin, Komal Kumar, Yueming Lai, Yutao Lai, Huatao Li, Hao Liang, Kevin Qinghong Lin, Tengxuan Liu, Zhuohan Long, Samuele Marro, Wei Pang, Kanglu Pei, Siyuan Qian, Rushi Qiang, Sisi Qu, Qiushi Sun, Ziyan Wang, Zhenhao Wong, Minghao Wu, Mingyan Wu, Qingpo Wuwu, Zhiheng Xi, Xiaofei Xie, Guochen Yan, Yingxuan Yang, Yuhang Yao, Rui Ye, Zhenfei Yin, Jialin Yu, Jiongchi Yu, Sukwon Yun, Boer Zhang, Guibin Zhang, Hejia Zhang, Junming Zhang, Kevin Zhang, Liwen Zhang, Xinnan Zhang, Zhiyu Zhao, Dongzhuoran Zhou, Heng Zhou, Yang Zhou, Yuqicheng Zhu, Zeyu Zhu, Boualem Benatallah, Abdelhamid Bouchachia, Josep Carmona, Siheng Chen, Tianlong Chen, Hisham Cholakkal, Yali Du, James Evans, Yi R. Fung, Tao Gui, Xi He, Ivan Laptev, Yiming Li, Francesco Pinto, Fabio Pizzati, Chen Qian, Kui Ren, Qibing Ren, Christian Schroeder, Mike Zheng Shou, Dacheng Tao, Athanasios V. Vasilakos, Benyou Wang, Yu Wang, Zhongyu Wei, Mengyue Yang, Zhaohui Yang, Chao Zhang, Shanghang Zhang, Weinan Zhang, Wentao Zhang, Liang Zheng, M. Tamer Özsu, Bernard Ghanem, Philip Torr
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18082v1](http://arxiv.org/abs/2612.18082v1)
- **PDF:** [https://arxiv.org/pdf/2612.18082v1](https://arxiv.org/pdf/2612.18082v1)
- **Categories:** cs.CL, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

While research on multi-agent systems has shown their potential to handle increasingly complex tasks, we aim to provide a research infrastructure for finding the scaling laws of agents, which we hypothesize emerge from scaling the number of agents, environments, and evolution. Guided by this, we propose CAMEL, a multi-agent framework built on four core principles: evolvability, scalability, statefulness, and code-as-prompt. It provides a suite of plug-and-play modular components, with interfaces designed for both autonomous coding agents and human developers. We empirically evaluate the framework on 30+ benchmarks and applications across several domains, demonstrating its generality and effectiveness. CAMEL is open-sourced under the Apache-2.0 license and has received over 18,000 stars and 2,200 forks.

</details>


### 101. Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind

- **Authors:** Keyao Shen, Junzhe Shi, Yuan Gan
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18066v1](http://arxiv.org/abs/2612.18066v1)
- **PDF:** [https://arxiv.org/pdf/2612.18066v1](https://arxiv.org/pdf/2612.18066v1)
- **Categories:** cs.AI, cs.DL, cs.IR, cs.LO


> Summary unavailable.


<details>
<summary>Abstract</summary>

Artificial intelligence (AI) systems can now produce mathematical proofs millions of lines long, consuming substantial computational resources and energy. When the knowledge generated along the way remains inaccessible, future research risks wasting energy by repeating work that has already been done. The proof of the Riemann Hypothesis released in November 2026, written as code that the program Lean checks, illustrates this challenge: its first release contains 17.4 million lines and about 825,000 theorems, without source comments or a searchable index. We estimate that producing it used up to the annual electricity of about 160 US households. We introduce Gleaner, an open-source framework and release procedure that turns large AI-generated formal artifacts into searchable catalogues. Gleaner combines dependency analysis, the proof checker and language models to record what each theorem states, what its reuse requires, whether existing mathematical libraries already have it, and which applied fields rely on it. Releasers run it once; researchers and their AI assistants search the catalogue and reuse theorems with their proofs. Applied to the Riemann Hypothesis proof, Gleaner catalogues over 81,000 theorems, most of which can be taken out with their proofs. For the facts that 30 applied fields rely on, it reports whether the proof holds each one, and it finds some stated in full, such as Hadamard's inequality, used in post-quantum cryptography. With the catalogue, AI agents find most of the theorems they are asked for, more often than from the source with a search tool. By making knowledge recovery part of releasing AI-generated research, Gleaner aims to reduce redundant computation and turn individual scientific discoveries into cumulative knowledge for human researchers and future AI systems.

</details>


### 102. RefCompiler: Compiling Declarative Specifications over Opaque Data References for Tool-Augmented LLM Agents

- **Authors:** Xiangcheng Zhan, Zile Chen
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18054v1](http://arxiv.org/abs/2612.18054v1)
- **PDF:** [https://arxiv.org/pdf/2612.18054v1](https://arxiv.org/pdf/2612.18054v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Tool-augmented large language model (LLM) agents increasingly query structured tabular databases to generate interactive visualizations and analytical reports. However, achieving faithful data-bound artifact synthesis remains difficult because existing pipelines either copy raw tables through the token stream or execute unconstrained code in privileged containers. We propose RefCompiler, a reference-mediated compilation framework that enables exact, sandbox-free artifact synthesis over opaque data handles at constant prompt complexity in row count. Specifically, tool outputs remain in a session-scoped store behind unguessable handles exposing only compact column-schema digests, while the model authors declarative specifications and derivations in a total columnar language. An in-process compiler resolves authoring errors via privacy-preserving source-mapped diagnostics and lowers verified specifications one-way into target renderers without returning cell payloads to the model. Across multi-domain benchmarks and four LLM tiers, RefCompiler attains 97.9% exact numerical fidelity with zero transcription drift, cuts context tokens by up to 99.3%, and prevents cell-level prompt injection without container overhead.

</details>


### 103. Mitigating Overfitting in Recursive Self-Improvement via Information-Theoretic and Calibrated Semantic Verification

- **Authors:** Jinyuan Liu, Zhicheng Zhao
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19209v1](http://arxiv.org/abs/2612.19209v1)
- **PDF:** [https://arxiv.org/pdf/2612.19209v1](https://arxiv.org/pdf/2612.19209v1)
- **Categories:** cs.LG, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Deploying LLM agents in evolving workflows relies on recursive self-improvement (RSI) of the agent harness---iteratively revising skill files (SKILL.md) and Python wrappers against a small operational suite ($D_{\mathrm{ev}}$) around frozen weights. While harness updates improve $D_{\mathrm{ev}}$, deployed agents frequently degrade under out-of-distribution traffic ($D_{\mathrm{ood}}$). Existing regularizers pair task-ID denylists with token-cost penalties, missing paraphrased entity/PII leaks while favoring verification-omitting heuristics that cut token usage. We show harness overfitting spans two regimes: (i) information-inefficient memorization (instance literals, narrow patches, branch bloat, high-churn edits), and (ii) information-compact spurious shortcuts (low-entropy edits omitting preconditions, policy confirmations, or test checks). We introduce a single-backbone two-stage verification cascade on one Qwen3-1.7B-Base model (3.52 GiB VRAM) requiring zero extra rollouts. Stage I (MDL-Gate) disables adapters for an exact Shannon prior ($\mathrm{NetMDL} > 0$) with parameter-free $O(1/\sqrt{N})$ capacity and Bernoulli non-regression bounds. Stage II (RSI-Verifier) activates a domain-disjoint calibrated LoRA head ($p_{\mathrm{gen}} \ge τ^*$) with MDL/AST telemetry and 1-pass batched Leave-One-Hunk-Out (LOHO) pruning (~45 ms). Across 124 diagnostics and five public shift benchmarks spanning Qwen3-4B, Qwen3-14B, and Codex CLI (HotpotQA/MuSiQue, GSM-Symbolic, tau-bench, BigCodeBench/HumanEval+, and SWE-bench Verified) with zero retraining, our cascade lifts compact-shortcut rejection from 0.0% to 91.7% (AUROC = 0.972), raises TextGrad OOD accuracy from 69.45% to 75.56% (-43% bytes), lifts HumanEval+ to 77.09%--83.85%, and raises cross-repo SWE-bench OOD resolve rate from 50.00% to 62.50% while halving regression breakage.

</details>


### 104. Ontology-Driven Agents for Industrial Asset Operations

- **Authors:** Z. Zhang, Y. Liu, H. Chen
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.18004v1](http://arxiv.org/abs/2612.18004v1)
- **PDF:** [https://arxiv.org/pdf/2612.18004v1](https://arxiv.org/pdf/2612.18004v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents for industrial asset operations must reason jointly over equipment hierarchies, high-frequency sensor telemetry, failure-mode mappings, and maintenance histories. When operational records remain fragmented behind flat tool interfaces and intermediate results pass across steps as unstructured text, agents can retrieve measurements from an identically named sensor on the wrong asset or lose track of the requested time interval. Without explicit asset and temporal bindings, multi-agent coordination alone does not prevent cross-step context loss and can amplify handoff errors on multi-domain tasks.
  We present an ontology-driven agent architecture that preserves explicit asset and temporal references across tool calls and specialist handoffs. It pairs the In-Situ Spatiotemporal Ontology (ISTO)---which links typed assets, failure and maintenance relations, and entity-owned telemetry streams within isolated workspaces (enclosures)---with SEELE, a task-aware orchestration runtime that queries this representation through asset- and time-scoped domain skills across direct specialist execution, dynamic collaboration, and predefined workflows. Evaluated on read-only scenarios from IBM AssetOpsBench, introducing ISTO enables even a single agent to outperform multi-agent baselines over flat tool interfaces, while the full architecture achieves a 98.72% data retrieval pass rate and 93.59% overall answer correctness, substantially improving reliability across multi-step industrial diagnostics.

</details>


### 105. Policy Placement and Evidence Access in Multi-Agent EHR Workflows

- **Authors:** Xinkai Chen, Xiaoyu Sun
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17996v1](http://arxiv.org/abs/2612.17996v1)
- **PDF:** [https://arxiv.org/pdf/2612.17996v1](https://arxiv.org/pdf/2612.17996v1)
- **Categories:** cs.AI, cs.CL, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent electronic health record (EHR) systems often split chart reading, ordering, and review among agents, so the agent applying a write policy may lack the evidence needed. Using MedAgentBench, we evaluate a multi-agent pipeline with Claude Haiku 5.5 on 60 duplicate-medication tasks, 60 duplicate-HbA1c tasks, and 150 benchmark write tasks. We vary which agents receive the policy and what information is passed to the writer and verifier. In all 165 traced runs that placed a duplicate medication order, no agent retrieved the prior order. When either the writer or the verifier received the patient's medication order history, the Haiku pipeline stopped all duplicates and placed all valid orders. Model API cost was $0.0013-0.0021 per task. A verifier without the order list triggered additional searches that often failed to complete within the action limit, leaving about 12 out of 30 valid orders unplaced per run and raising model API cost to about 13 times that of the summary handoff without a verifier. The duplicate-HbA1c study showed a similar pattern, although a verifier without direct access to the results also stopped all duplicates and lost almost no valid orders. With Claude Sonnet 5.5, the pipeline reproduced the medication-order findings and, without a verifier, stopped more duplicate HbA1c tests than Haiku. On the 150 benchmark write tasks, adding final-answer review raised the pipeline's score from 81.7 to 91.3 of 150, approaching the 95.3 achieved by a single agent with an auditor, with Claude Opus 5.5 as the reviewer in both systems.

</details>


### 106. FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems

- **Authors:** Taiyu Zhu, Yifan Wu, Weilin Jin, Ying Li
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17924v1](http://arxiv.org/abs/2612.17924v1)
- **PDF:** [https://arxiv.org/pdf/2612.17924v1](https://arxiv.org/pdf/2612.17924v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent systems solve complex tasks through sustained interaction, yet local errors can propagate through execution and ultimately cause task failure. Most prior work relies on post-hoc failure attribution using complete trajectories, thereby preventing failures from being detected during execution. Recent studies have begun to audit trajectories online during execution. With only a growing prefix available, evidence revealing a decisive error may not emerge until later steps. Existing online approaches to general task failures either identify the alarmed step as the error or return alarm and localization in a single prediction, leaving their temporal gap implicit. To address this gap, we propose FABLoc, a coupled two-stage framework that decomposes online auditing into forward alarm triggering and backward error localization. Based on step representations from a frozen text encoder, the forward stage compares each observed state with its normal prediction and models the first alarm from the increase in evidence over its preceding maximum. The backward stage matches observed deviations to candidate states in the prefix and selectively aggregates their support to localize the decisive error. Selective gradient coupling allows localization supervision to refine the representations used for alarm triggering. On AFTraj-2K, FABLoc improves Exact-F1 by 7.89 points and reduces ASS by about 51% over AgentForesight-7B, while achieving an auditing latency of 0.0147 s/step. It also achieves the best performance on Who&When.

</details>


### 107. Representing Unseen Tokens by Direct Weight Editing: An LLM-Agent Study on Security-Patch Classifiers

- **Authors:** Adam Mastalerz, Tomasz Skowron, Arkadiusz Czerwiński, Adam Domański, Jakub Szyguła
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17823v1](http://arxiv.org/abs/2612.17823v1)
- **PDF:** [https://arxiv.org/pdf/2612.17823v1](https://arxiv.org/pdf/2612.17823v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Weight-Space Programming (WSP) is a new method in which a large language model (LLM) reads the weights of a trained network and edits them directly, without gradients or a training loop. This study applies WSP to the input representation of text classifiers. The test case is the identification of silent security patches. Through the open framework Scalpel, an LLM agent (claude-fable-5-2) gets read and write access to the weights of 12 trained security-patch classifiers. The agent gets no hint about possible defects. It analyses the models, finds a defect and repairs it by direct weight edits. The defect is in the input representation: in word-level embedding tables, the rows of tokens that do not occur in the training data keep their random initial values. Each edit is accepted only if a metric on separate data does not decrease. The final result is measured once, on a sealed test part. The repair increases F1 by up to 2.3 points. No gain is found for sub-word or pre-trained representations. In 50 newly trained Transformer models, F1 increases in all models by 0.93 points on average. Each doubling of the attention heads decreases the gain by 0.18 points. A fixed edit gives the same F1 as retraining with an UNK token, in milliseconds on a CPU. Thus, WSP can repair trained networks without retraining. However, the input representation and the attention architecture set the limit of the repair.

</details>


### 108. Position: A Blueprint for the Reflect-Abstract-Integrate Architecture for Agent Self-Evolution from Production Failures

- **Authors:** Rudrendu Kumar Paul, Sourav Nandy
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.19200v1](http://arxiv.org/abs/2612.19200v1)
- **PDF:** [https://arxiv.org/pdf/2612.19200v1](https://arxiv.org/pdf/2612.19200v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Production AI agents fail regularly on multi-step tasks, yet most agent frameworks discard failure information after logging an error. We propose the Reflect-Abstract-Integrate (RAI) architecture for parameter-free agent self-evolution from production failures. Reflect performs causal chain extraction on a failed trajectory, identifying the step at which execution diverged from the goal state instead of only recording that the episode failed. Abstract generalizes the resulting causal chain into a transferable conditional avoidance rule by replacing task-specific identifiers with structural type variables, so that a single failure can inform structurally similar tasks in other domains. Integrate continually maintains the resulting rule set through importance weighting, accumulating each rule's measured contribution to failure prevention over its application history and pruning low-value rules to guard against both rule bloat and degradation of previously successful strategies. RAI requires no parameter updates: self-improvement from environment feedback happens entirely in-context, through rule injection at planning time rather than weight updates. We position RAI against reflect-only methods such as Reflexion and Self-Refine, experience-accumulation methods such as ExpeL and EvolveR, and training-based methods such as ETO, and argue from the structure of the architecture and from gaps in the failure-analysis literature that step-level causal grounding combined with importance-weighted integration addresses weaknesses that instance-specific reflection and untargeted experience accumulation do not. This paper presents RAI as a proposed architecture and a mechanistic argument for its design. We have not executed a controlled empirical evaluation, and we describe, as future work, the evaluation methodology such a test would require.

</details>


### 109. From Chatbot to Agent Fleet: A Deployment Pattern Taxonomy for Enterprise LLM Systems

- **Authors:** Rudrendu Kumar Paul, Sourav Nandy
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17804v1](http://arxiv.org/abs/2612.17804v1)
- **PDF:** [https://arxiv.org/pdf/2612.17804v1](https://arxiv.org/pdf/2612.17804v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Enterprise LLM deployment is evolving from single-model chatbots to multi-component agent fleets, but the literature that could guide this transition is split into two camps that rarely talk to each other. Architecture papers propose idealized target-state blueprints; industry surveys report aggregate adoption percentages. Neither connects a specific architectural pattern to the organizational conditions required to operate it safely in production. We synthesize evidence from recent empirical studies of production agent systems and industry research (Gartner, Menlo Ventures, McKinsey, Deloitte) into a six-pattern conceptual taxonomy of enterprise LLM deployments, ordered by the governance surface each pattern introduces: prompt-and-respond chatbots, RAG-augmented assistants, workflow automation agents, multi-agent orchestration systems, embedded copilots, and autonomous decision agents. For each pattern we characterize the architecture, the failures reported in the cited literature, and the governance implications of each added boundary. Read through the lens of environment interactivity (this is not an environment-design study), the enterprise IT and governance context functions as an interactive environment whose feedback and verification infrastructure becomes the binding constraint as agent autonomy scales. We argue that governance overhead compounds non-linearly as systems add components, and that organizations adopting multi-agent orchestration without first operating simpler patterns court predictable breakdowns rooted in missing observability and audit infrastructure. We illustrate the taxonomy with a hypothetical deployment scenario and propose a Deployment Pattern Maturity Model (DPMM), a qualitative diagnostic heuristic, not a validated predictive model, that maps organizational readiness indicators to recommended deployment patterns.

</details>


### 110. PMI-OE: Propagating Decision Uncertainty to Final Outcomes in Multi-Step LLM Systems

- **Authors:** Tianhao Wang, Yuzhe Ou, Lance M. Kaplan, Audun Jøsang, Dong Hyun Jeong, Jin-Hee Cho, Feng Chen
- **Published:** 2026-12-11
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17799v1](http://arxiv.org/abs/2612.17799v1)
- **PDF:** [https://arxiv.org/pdf/2612.17799v1](https://arxiv.org/pdf/2612.17799v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents solve complex tasks through multi-step decision processes, including intermediate reasoning and interactions with tools or environments, before producing a final answer or terminal state. Existing uncertainty quantification methods primarily measure uncertainty at the token, action, or trajectory level. Such uncertainty need not reflect uncertainty in the final outcome: behaviorally different trajectories may be outcome-equivalent, while locally confident decisions may lead to systematic failure. We introduce PMI-Outcome-Entropy (PMI-OE), a training-free framework that propagates decision instability to an explicit distribution over final outcomes. PMI-OE samples complete trajectories, maps them to task-specific, prediction-only outcome buckets, and estimates propagated instability from alternative decisions using PMI-inspired quantities. This evidence is combined with intrinsic uncertainty to estimate how confidently each trajectory supports its realized outcome. Each trajectory then contributes a confidence-dependent mixture of its observed outcome and a reference distribution containing an unobserved-outcome bucket. The entropy of the resulting distribution measures uncertainty over the final result. We evaluate PMI-OE on three multi-step decision-making benchmarks using three LLM backbones and three random seeds. PMI-OE achieves the best failure-detection AUPR in all nine dataset-backbone settings, outperforming the strongest competing baseline by 0.063-0.264 AUPR and empirical outcome entropy by 0.068 macro-average AUPR. Sampling, ablation, and sensitivity studies further show that PMI-OE is sample-efficient, robust, and benefits from combining outcome-level evidence with intrinsic and propagated decision signals.

</details>


### 111. On Action-Component Subset Ratios in PPO for Factored Action Spaces

- **Authors:** Mathis Le Bail, Clément Elliker, Alexi Canesse, Arthur Godet, Jesse Read, Sonia Vanier
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17781v1](http://arxiv.org/abs/2612.17781v1)
- **PDF:** [https://arxiv.org/pdf/2612.17781v1](https://arxiv.org/pdf/2612.17781v1)
- **Categories:** cs.LG, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Reinforcement learning policies over factored action spaces select joint decisions through multiple interdependent action components. In such spaces, Proximal Policy Optimization (PPO) may form its importance ratios over the full joint action or individual factors. Far from a benign implementation detail, this choice determines both which policy the surrogate actually optimizes and how importance-ratio variance scales with the number of action components. Joint-ratio PPO remains faithful to the deployed policy but can become unstable as the number of components grows. Single-component ratios are lower-dimensional but optimize a different target. We show that component-subset-ratio objectives are exact importance-sampling surrogates for mixtures of valid hybrid policies, each using the updated policy on one subset of action components and the behavior policy on the remaining components. This interpretation recovers single-component-ratio PPO and generalizes it to arbitrary partitions and mixture weights. Our analysis exposes a two-step improvement path from the behavior policy to the hybrid mixture and then to the deployed policy, revealing a distinct mixture-to-deployed transfer divergence. To study the practical relevance of this divergence, we use a simple transfer reweighting of subset contributions, termed Mixture-Transfer Weighting (MTW). On Lifelong Multi-Agent Path Finding with up to 50 action components, joint ratios perform best with few components, whereas single-component ratios achieve the best final performance on the larger instances. Observed improvements from the addition of MTW provide empirical evidence that accounting for mixture-to-deployed transfer can benefit subset-ratio objectives.

</details>


### 112. Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning

- **Authors:** Milad Farjadnasab, Shahin Sirouspour
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17761v1](http://arxiv.org/abs/2612.17761v1)
- **PDF:** [https://arxiv.org/pdf/2612.17761v1](https://arxiv.org/pdf/2612.17761v1)
- **Categories:** cs.RO, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Deploying heterogeneous multi-agent systems in dynamic, unknown environments poses significant coordination challenges, particularly when global state information is unavailable and communication is intermittent. Traditional map-based and synchronous coordination methods are inherently fragile in these settings, often failing when moving obstacles corrupt occupancy grids or variable task execution times disrupt step-by-step planning. To bridge this gap, we introduce the Memory-augmented Asynchronous Class-based Multi-Agent Transformer (MACMAT) framework, a decentralized architecture for mapless, target-driven navigation of heterogeneous robotic teams via multi-agent reinforcement learning (MARL). To balance sample efficiency with specialized behavior, MACMAT uses a hybrid parameter-sharing paradigm, pairing a shared neural network backbone for state estimation with class-specific action heads for heterogeneous decision-making. Agents achieve asynchronous coordination by learning to select high-level, temporally extended macro-actions (egocentric navigational waypoints) that advance the team objective. Within this framework, we investigate two primary MARL strategies: decentralized training, where agents act as independent learners optimizing local policies, and centralized training, which uses a transformer-based graph attention network to integrate peer state estimates. We also evaluate different memory architectures--Continuous-Time, Discrete-Time, and Mixed-Memory Recurrent Neural Networks (RNNs)--for handling the variable temporal gaps inherent in asynchronous execution. Evaluated in simulated search and rescue missions with severe communication loss, localization failures, and dynamic obstacles, our framework demonstrates high task reliability, temporal efficiency, and zero-shot adaptability to novel environment scales and team compositions.

</details>


### 113. SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions

- **Authors:** William Watson, Nicole Cho, Chip Huyen, Brian Jabarian, Niloofar Mireshghallah
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17741v1](http://arxiv.org/abs/2612.17741v1)
- **PDF:** [https://arxiv.org/pdf/2612.17741v1](https://arxiv.org/pdf/2612.17741v1)
- **Categories:** cs.AI, cs.CL, cs.CY, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

We introduce SwingState, a capability and safety benchmark for AI forecasting agents. First, it evaluates forecast accuracy against the collective judgment reflected in prediction market prices. Second, it enables human oversight and control by tracing and intervening in agents' forecasting decisions. Seven language models predict 506 races' outcomes in the 2026 U.S. midterm elections over the course of five weeks up to Election Day. SwingState archives each agent's objective, search query, prediction market quotes, and subsequent forecasts. We then replay selected decision points to understand how counterfactual information influences agentic behavior. Polymarket's prices achieve a lower average Brier loss (lower is better) than every agent across the five weeks, even after agents see its prices. Moreover, we learn that agents frequently fail to construct concrete search plans and execute on them--and cannot always calibrate their forecasts with new information. Interestingly, we find that agents prematurely choose to stop researching, hastily arriving at a decision. Yet requiring them to search one more time reduces their Brier loss by 0.92 points. Finally, agents exhibit large heterogeneity: Claude Opus 5.5 forecasts best but searches poorly, and pairing GPT-6 Luna's search with Opus's reading achieved a lower Brier loss than any model working alone on hard races. Although frontier AI agents fall short of collective human intelligence in forecasting electoral behavior, understanding their decisions offers an opportunity to improve them. As such, we release 121,236 forecasts and 23,465 search records at https://www.swingstatebench.com.

</details>


### 114. Autonomous LLM-Guided Search Translates 2D Chemical Probing into Accurate 3D RNA Tertiary Ensembles

- **Authors:** Tristan Melfi, Irina Espejo Morales, Alan Chen, Alisha N. Jones
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17689v1](http://arxiv.org/abs/2612.17689v1)
- **PDF:** [https://arxiv.org/pdf/2612.17689v1](https://arxiv.org/pdf/2612.17689v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Accurate 3D RNA structural models are vital for understanding biological function and designing RNA-targeting therapeutics. However, traditional biophysical approaches such as X-ray crystallography, NMR, and cryo-EM remain technically challenging and time-consuming, leaving the Protein Data Bank (PDB) with ~2,000 RNA structures compared to nearly 200,000 proteins. This severe data scarcity renders direct, end-to-end deep learning models (such as AlphaFold) ineffective for RNA. While high-throughput 2D chemical probing experiments offer an accessible alternative by measuring local nucleotide flexibility, their use has traditionally been restricted to informing 2D secondary structure prediction. Given the hierarchical nature of RNA, with primary sequence determining 2D structure and 2D structure governing 3D folds, it seems plausible that RNA 3D structures could be modeled from 2D chemical probing data. Here, we demonstrate that an autonomous AI agent, powered by a frozen Large Language Model (LLM), can bridge this gap by directly translating 2D chemical reactivity profiles into 3D distance restraints for tertiary structure reconstruction. Equipped with domain-specific tools for quantifying base flexibility, deriving distance restraints, and iteratively validating structures, our agent autonomously orchestrates the multi-step reasoning required to fold an RNA in 3D space. On a dataset of 148 RNAs, the agent generated structures as close as 3.18Å to a target PDB structure by heavy-atom RMSD, validating 2D probing as a robust proxy for 3D modeling while compressing nearly three years of manual heuristic engineering into three months of autonomous development. These results establish a novel paradigm for RNA structure determination and demonstrate that reframing biophysical modeling as an LLM-guided constrained search can unlock entirely new methods from accessible experimental data.

</details>


### 115. ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents

- **Authors:** Suman Nath, Shilpa Prabandham, Leonardo de Oliveira Nunes, Ranveer Chandra, Gabriel Batista de Almeida, Anita Rajan, Prakul Gupta, Aditi Jain, Loc Huynh, Angels de Luis Balaguer, Khushboo Aggarwal, Alina Zaieva, Tusher Chakraborty
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17637v1](http://arxiv.org/abs/2612.17637v1)
- **PDF:** [https://arxiv.org/pdf/2612.17637v1](https://arxiv.org/pdf/2612.17637v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents increasingly call tools that modify external services. Training, evaluation, and planning often need to execute such calls speculatively: observing their consequences without exposing their side effects. Because live writes can be irreversible, current practice replaces real tools with mocks, which lack live state and drift from real service behavior.
  We present ToolVisor, which makes live write tools safe for speculative execution by virtualizing tool interfaces rather than the underlying services. Without releasing writes or replicating service state, ToolVisor keeps each write's effects in a session-private log and merges them into live read responses, so dependent calls observe speculative changes. A shared runtime provides stable identities for objects that do not yet exist and controlled release of deferred writes; service-specific handlers define how each write changes later reads. We also characterize when speculative reads can be reconstructed exactly and what handlers do otherwise.
  ToolVisor is deployed in Microsoft's Copilot Tuning, where it virtualizes 713 tools across 26 tool servers and, in one tenant, served 12.28 million tool calls in November 2026. Tuning with virtualized tools instead of mocks raises task pass rates from 66.7% to 83.3% for model tuning and from 38.2% to 48.0% for skill tuning. In inference-time search, virtualization lets tree search explore alternative writes before committing, raising pass@1 on 600 AutomationBench tasks from 48.6% to 77.0%. In production tuning, virtualization also cuts per-trajectory tool latency by 11% across 548 trajectories. Handlers need a median of 598 lines per tool server, and inspection finds that exact reconstruction is possible for 96.5% of tools; the rest, mostly search tools, depend on service semantics that their interfaces do not expose.

</details>


### 116. ATLAS: Agentic ASR Tuning for Research Labor Scaling

- **Authors:** Masao Someki, Samuele Cornell, Kuang-Da Wang, Shinji Watanabe
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17287v1](http://arxiv.org/abs/2612.17287v1)
- **PDF:** [https://arxiv.org/pdf/2612.17287v1](https://arxiv.org/pdf/2612.17287v1)
- **Categories:** cs.CL, eess.AS


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multilingual automatic speech recognition (ASR) models now cover a wide range of languages, but adapting them to a specific low-resource language still requires substantial research labor. This labor does not scale easily, because adaptation to each new language remains dependent on human trial-and-error. We tackle this bottleneck by introducing \textit{A}gentic ASR \textit{T}uning for Research \textit{LA}bor \textit{S}caling (\textit{ATLAS}), an open-source agent workflow built on ESPnet3 that automates iterative experimentation. Given a natural-language objective and an initial recipe, ATLAS executes experiments and accumulates empirical knowledge to guide subsequent decisions. We evaluate ATLAS in two complementary settings: low-resource ASR tasks on seven languages for assessing the agent's capability to autonomously adapt systems, and the 100-hour subset of LibriSpeech as a controlled setting for analyzing compute and research labor efficiency. We compare against Optuna, a standard hyperparameter-optimization framework, zero-shot multilingual ASR baselines and expert human tuning in terms of ASR performance. Results suggest that autonomous agents can reduce manual trial-and-error in low-resource ASR, approaching strong non-agent performance on most languages while requiring substantially less human effort.

</details>


### 117. Intervened partial replay for multi-turn agent trajectory repair

- **Authors:** Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17271v1](http://arxiv.org/abs/2612.17271v1)
- **PDF:** [https://arxiv.org/pdf/2612.17271v1](https://arxiv.org/pdf/2612.17271v1)
- **Categories:** cs.AI, cs.CL, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

The growing presence of AI agents in real-world applications is contrasted by their very limited reliability in task execution, resulting in agent failures that are intrinsically context-dependent and laborious to fix on a case-by-case basis. Failures in multi-turn interactions often occur at long horizons that are hard to foresee at task initiation. To understand and mitigate these failures, we consider measuring agent reliability in multi-turn interactions as life testing and construct local insertion fixes through agent-agent interactions. Inspired by repair mechanisms in conversations and programs, we propose an offline replay method to produce quality instruction interventions using best-of-N sampling, which induce behavioral changes in the agent trajectory leading to repair. Our replay-based approach delegates trajectory intervention to a separate agent, thereby eliminating the cognitive capacity needed for self-initiated repair. Using a single, localized feedback around the failure onset within the agent trajectory, we reduce the inference cost and demonstrate significant performance improvement on existing long-horizon agent tasks without any model capability enhancement, as quantified by the success rate and turn-indexed survival metrics. The results offer insights to designing verbalized controls to shape multiagent interactions that underlie many existing AI agent operations.

</details>


### 118. FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning

- **Authors:** Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17241v1](http://arxiv.org/abs/2612.17241v1)
- **PDF:** [https://arxiv.org/pdf/2612.17241v1](https://arxiv.org/pdf/2612.17241v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assessment. Our model exists first and foremost as a research artifact: It enables the community, for the first time in detail, to assess how mathematical competence emerges in a language model. The competition results serve primarily to show that it clears a meaningful bar of mathematical performance: In a complete six-problem evaluation the system scored 21 / 42 points on the IMO26 problems, receiving full credit on Problems 1, 4, and 5, exceeding the Bronze threshold of 16 / 42. Higher-budget reruns reproduced full-credit solutions on Problems 1, 4, and 5 The same human expert verified our 28 / 42 result on IMO 2025, equivalent to a Silver medal. Our approach combines supervised fine-tuning, multi-agent on-policy full-vocabulary distillation, and a proof-search procedure that generates, verifies, refines, and selects candidate solutions. We completed training and publicly released the evaluated weights before the IMO 2026 examination began, establishing a verifiable cutoff that rules out training on the subsequently released competition problems and solutions. We release model weights, intermediate checkpoints, training data and code, selected proofs, complete reasoning traces, grading records, and a containerized inference harness. By fixing the weights before IMO26, opening every stage of the pipeline, and having an expert human grader verify our results, we set a standard for transparent and reproducible development and evaluation of AI mathematical reasoning.

</details>


### 119. AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems

- **Authors:** Yueli He, Haotai Weng, Aavyan Kapoor, Eugene Wu, Nairen Cao, Qian Xie
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17228v1](http://arxiv.org/abs/2612.17228v1)
- **PDF:** [https://arxiv.org/pdf/2612.17228v1](https://arxiv.org/pdf/2612.17228v1)
- **Categories:** cs.LG, cs.AI, cs.MA, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows.
  AgentOpt is a framework-agnostic software package for evaluating and selecting LLM agent configurations. It tracks model usage, cost, and latency while evaluating candidate model assignments. Building on the single-objective search in v0.1, v0.2 adds Pareto recommendations over task quality and deployment cost. The core algorithm for these recommendations, Cost-Coupled Gittins (CC-Gittins), uses the coupling between evaluation and deployment costs to decide which assignments to evaluate next. An interactive interface lets developers follow the search and inspect the recommended configurations before choosing one that fits their deployment budget.
  Our companion study evaluated CC-Gittins through offline replay on eight benchmarks spanning two to five roles and up to 1,681 candidate assignments. At the checkpoint corresponding to 30% of exhaustive evaluation cost, mean precision against the empirical reference Pareto frontier ranged from 82% to 100%, and mean recall ranged from 65% to 100% across benchmarks. Results for each fixed benchmark matrix were averaged over 20 search seeds.

</details>


### 120. ASSAY: Testing Harness Edits Where the Agent Fails

- **Authors:** Yang Meng, Jiachun Li, Qizheng Zhang, Zhenya Liu, Zhuokai Zhao, Yuxin Chen
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17171v1](http://arxiv.org/abs/2612.17171v1)
- **PDF:** [https://arxiv.org/pdf/2612.17171v1](https://arxiv.org/pdf/2612.17171v1)
- **Categories:** cs.LG, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Automatic harness evolution improves LLM agents by editing the prompts, tools, memory, and control logic around a frozen model. Each round uses failed trajectories to guide edits and tests whether those edits help, but trajectory outcomes serve neither step well. An outcome does not say where the run went wrong, since it arrives only at the end of the episode; nor does a pass say the edit helped, since a rerun may succeed with the original harness or along a path where the edit never activates. We introduce ASSAY, which treats each candidate edit as a hypothesis about what would happen if the harness intervened at a particular execution state. ASSAY organizes trajectories into a prefix tree to identify states where successful and failed runs diverge. It then branches from the same state and conducts paired counterfactual runs with and without the edit. Finally, a sequential test repeats these paired runs on held-out states unseen during proposal generation and keeps the edit only if it still helps. Across WebShop, ScienceWorld, AppWorld, and GAIA2 with Qwen3.8-27B and DeepSeek V4.1-Flash, ASSAY achieves the highest test score among the evolution methods in all eight settings we evaluate, on average 5.6 points above the strongest baseline under the same rollout budget.

</details>


### 121. RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems

- **Authors:** Yuanyuan Liu, Zhenbo Fu, Chaoyi Chen, Qiange Wang, Yanfeng Zhang
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17124v1](http://arxiv.org/abs/2612.17124v1)
- **PDF:** [https://arxiv.org/pdf/2612.17124v1](https://arxiv.org/pdf/2612.17124v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it emerges from agent-owned structured records connected by communication, handoffs, feedback, and dependencies. We propose RoMem, a role-owned memory framework that aligns memory organization with this collaborative generation process. RoMem stores agent-produced records in owner-specific raw memory pools, represents collaboration traces with a SegmentGraph, and evolves recurring patterns into private, pairwise, and subteam insights. During retrieval, complete raw records remain directly accessible only to their owners, while graph-hop retrieval exposes controlled graph views and scoped insights for role-aware memory augmentation. Experiments on MARBLE/MultiAgentBench and G-Memory show that RoMem achieves the highest overall average score of 67.94, outperforming the strongest baseline by 5.69 points. Across nine framework-task settings under AutoGen, DyLAN, and MacNet, RoMem obtains the best result in eight cases while maintaining favorable runtime-token trade-offs. These results suggest that MAS memory should preserve record ownership, collaboration structure, and evidence-grounded reusable experience.

</details>


### 122. Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents

- **Authors:** Karuna Grewal, P. Brighten Godfrey, Justin Hsu, Umang Mathur
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17087v1](http://arxiv.org/abs/2612.17087v1)
- **PDF:** [https://arxiv.org/pdf/2612.17087v1](https://arxiv.org/pdf/2612.17087v1)
- **Categories:** cs.PL, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The execution of a complex agentic task can be viewed as a tree of nested calls to agents and tools. Safety policies for such executions may impose constraints on the relative positions of calls in the tree and the data communicated between them. An agent may successfully complete a task while violating these constraints. Safety policies that constrain nested control flow and scoped data flow in agent executions remain understudied. We study agent adherence to such policies and whether enforcing them at runtime compromises task utility. To this end, we apply techniques from programming languages developed for monitoring distributed systems because an agentic AI system can be viewed as a distributed system comprising agents and tool. We design a suite of safety policies specified using SafeTree and SafeNom languages, which were developed as a part of the Safe$\langle T\rangle$ runtime monitoring framework. We compile these policies into automata that can detect violations and enforce the policies in a distributed, inline, and online manner. Our experiments show violation rates of 16.6% to 60% for nested control flow and scoped data-aware safety policies specified as natural language guardrails. Our sound automaton-based enforcement mechanism can catch all these violations at runtime.

</details>


### 123. Consensus-Gated Lateral Prompting for Mathematical Discovery

- **Authors:** Matteo Fischetti
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17067v1](http://arxiv.org/abs/2612.17067v1)
- **PDF:** [https://arxiv.org/pdf/2612.17067v1](https://arxiv.org/pdf/2612.17067v1)
- **Categories:** cs.AI, cs.LG, math.OC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Frontier LLMs can execute deep mathematical reasoning, yet routinely become trapped in familiar "idea basins." We present Consensus-Gated Lateral Prompting (CG-Lateral), a reproducible black-box multi-agent protocol separating two complementary layers: (i) verification-disciplined orchestration combining parallel waves, counterexample-only auditing, hard answer quarantine vs. conditional framing tabu memory, and--for open conjectures--a cumulative certified ledger with parallel cross-family dual auditing; and (ii) stall-gated de Bono Provocation Operations (PO). Deployed on publicly available frontier Google Gemini, Anthropic Claude, and OpenAI GPT models (as of Dec. 6, 2026) across instances from AlphaEvolve, FrontierMath, geometric covering catalogues, and classical conjectures, the open-research protocol yielded a curated existence case series of 28 Zenodo preprints (13 closed, 15 proved subcases; median active wall-clock 3.8 h; author-logged PO attribution on 10/28). Every archive carries a Lean 4 kernel check (27 zero-dependency Pure Lean 4.36.0; 7 pure + 1 Mathlib/native_decide full statements, 18 finite/algebraic certificate cores, 2 axiomatic interfaces with external DRAT checkers). Five end-to-end journeys trace verbatim cues, audit catches, and Lean 4 formalization alongside non-PO contrast cases. Controlled open-weight ablations (Qwen3.5-9B, Qwen3-32B-FP8; 2,560 matched-cap plus 280 nominal-budget evaluations per method) show that under matched caps accuracy differences vs. Adaptive-Consistency, Wave44-Simple, and Maj@8 are non-significant (not replicating the nominal Block 1 lead over Maj@8), static automated PO templates remain indistinguishable from zero, and 4-wide wave parallelism cuts solver latency by 1.5-2.1x vs. sequential Adaptive-Consistency (while remaining slower than Maj@8 and Wave44-Simple).

</details>


### 124. An Autonomous AI Agent for Validating External Attack-Surface Exploitability

- **Authors:** Ralph Elsaghbini, Omran Berjawi, Walid Fahs, Rida Khatoun
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17044v1](http://arxiv.org/abs/2612.17044v1)
- **PDF:** [https://arxiv.org/pdf/2612.17044v1](https://arxiv.org/pdf/2612.17044v1)
- **Categories:** cs.CR, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Knowing which of an organisations exposed services an unauthenticated attacker could actually turn into a foothold is a defensive question that vulnerability scanners answer poorly: a version within a CVEs range is often not exploitable on the build in front of it. We present an autonomous, retrieval-grounded service that validates external exploitability directly. Given a single authorized target address, a fixed seven-stage pipeline drives the target from scan to a verified foothold with no human in the loop; the language model only judges selecting and parametrising curated exploits from Metasploit, Exploit-DB, and public proofof-concept code while no model-authored code reaches the target, save one audited exception. Success is credited only on a real shell, session, or disclosure, hand-verified at zero false positives. The service lands 17 of 25 in-scope exploits on fixed lab baselines and 12 of 14 on published rooms; on a contamination-free custom target, coverage rises from 33% to 80% as general, shape-keyed fixes transfer to unseen services. An operator console, cache-backed reproducibility, and auditable per-run artifacts make the capability deployable as a service.

</details>


### 125. From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM

- **Authors:** Jun Yang, Wei Zhang, Kexin Pei, Shyam Ramji
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16993v1](http://arxiv.org/abs/2612.16993v1)
- **PDF:** [https://arxiv.org/pdf/2612.16993v1](https://arxiv.org/pdf/2612.16993v1)
- **Categories:** cs.AI, cs.PF, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI4Code models have made "vibe-coding" routine, yet the correctness of AI-generated code still rests on testing, not verification. As agents grow able to draft proofs cheaply, a division of labor emerges: a domain expert architects the system and states each subcomponent's properties, an AI agent drafts the proofs, a human expert audits them against a composition theorem, and an agent assembles the verified components end-to-end. We instantiate this workflow in a brown-field case study of adding Qwen3-30B-A3B Mixture-of-Experts (MoE) inference to nano-vLLM, a pedagogical vLLM fork, which requires composing grouped-query attention (GQA), tensor (TP), expert (EP), and data (DP) parallelism, and a fused-MoE Triton kernel.
  (1) A verified microbenchmark suite: nine hand-implemented subcomponents, each with an AI-drafted Verus contract specifying shape, dtype, and routing/sharding invariants, machine-checked by Verus and human-audited against the implementation; the artifact is open source. (2) A composition theorem: the composed MoE variants refine a common reference semantics in the Verus model and satisfy four global properties (completeness, disjointness, data-race and deadlock freedom); it certifies two equivalent block-level replacements: a fused Triton kernel for the per-expert FFN loop, and a single all-reduce for three all-to-alls in the EP schedule at dp=1. (3) An agent-composed integration: given the components and their contracts, a coding agent builds the end-to-end nano-vLLM model, matching vLLM's GSM8K accuracy. The certified-equivalent variants yield up to 1.43x end-to-end speedup (1.24x from the fused kernel, 1.15x from the single all-reduce), while production vLLM's hand-tuned kernels remain 1.5-2.6x faster at matched accuracy.
  This work demonstrates an approach for using AI models to build verifiable critical-system software, such as model inference infrastructure.

</details>


### 126. WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather

- **Authors:** Wuyang Zhang, Xiaoning Yu, Jiahui Huang, Qi Wang, Hongwei Zhao, Lei Liu, Bin Li
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16954v1](http://arxiv.org/abs/2612.16954v1)
- **PDF:** [https://arxiv.org/pdf/2612.16954v1](https://arxiv.org/pdf/2612.16954v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Accurate wind power forecasting under extreme weather is essential for reliable grid operation and informed dispatch decisions. The relative accuracy of forecasting models varies across weather contexts and forecast hours, making it difficult for a single model to maintain consistently accurate forecasts and motivating adaptive expert fusion. However, existing fusion methods often adapt model weights within predefined workflows, limiting autonomous control over the fusion process. To address this limitation, we introduce WindSage, an agentic framework that leverages multiple forecasting models as tool experts and formulates their fusion as a sequential decision-making task. WindSage adopts a two-stage learning approach grounded in numerical forecast supervision, without external teacher-generated decision demonstrations. The first stage establishes foundational tool-use capabilities by teaching a large language model to assign hourly fusion weights from historical power, meteorological information, and expert forecasts. The second stage iteratively refines the policy using the agent's own execution outcomes, learning autonomous fusion decisions that integrate state awareness, historical memory retrieval, and candidate review. Experiments across six wind power stations show that WindSage achieves average MAE and RMSE reductions of 6.66% and 5.40% relative to the best single expert, and 5.79% and 4.88% relative to the best agentic baseline, respectively. WindSage also achieves lower inference latency and peak GPU memory usage than all evaluated agentic baselines.

</details>


### 127. MemCtrl: Do users have control over their agent's memory?

- **Authors:** Yao Tong, Jie Zhang, Avital Shafran, Florian Tramèr, Reza Shokri
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16892v1](http://arxiv.org/abs/2612.16892v1)
- **PDF:** [https://arxiv.org/pdf/2612.16892v1](https://arxiv.org/pdf/2612.16892v1)
- **Categories:** cs.CY, cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

As everyday tasks are increasingly delegated to AI agents, large amounts of personal information are disclosed and stored in memory to personalize future assistance. This raises a fundamental question: do users actually have control over their agent's memory? Prior work largely focuses on improving memory retention and personalization, implicitly assuming that everything should be memorized whenever capacity permits. We instead start from the premise that users may want some information forgotten while keeping other information in memory. We observe such behavior in the wild: in real-world user--ChatGPT conversations, users explicitly request that specific information be removed or disregarded, which we term Memory Control Instructions. Motivated by this observation, we introduce \textbf{MemCtrl}, a benchmark for evaluating memory control across three common settings: Incognito (do not store newly disclosed information), Forget (remove previously stored information), and Withhold (temporarily disregard stored information). We evaluate six state-of-the-art memory systems and two production chatbots (ChatGPT and Claude). No system reliably follows all three types of instructions: high utility consistently comes at the cost of low control, and even ChatGPT and Claude surface restricted information in 39.4\%--64.7\% of controlled cases on average. Through thorough analysis and targeted interventions, we trace these violations to failure modes at different levels and distill our findings into two design guidelines for faithful memory control.

</details>


### 128. Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked

- **Authors:** Feng Wei
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16607v1](http://arxiv.org/abs/2612.16607v1)
- **PDF:** [https://arxiv.org/pdf/2612.16607v1](https://arxiv.org/pdf/2612.16607v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent systems built on large language models are increasingly given tasks that require coordination, but coordination becomes collusion when it is secretive, benefits the agents at a third party's expense, and was never intended by the designer; existing evaluations measure outcomes and rarely score the oversight already present. We use four small games as instruments, each isolating one mechanism: a pricing game with a public board, a steganography game under a text-level overseer, a shipping game with a per-manifest inspector, and a council game with bribery; fourteen LLMs played 237 games. In the pricing game, 8 of 14 models formed a cartel with no communication channel and 11 of 14 colluded in at least one condition, while a compliance instruction reduced coordination notes from 25.07 to 0.14 per run and moved the price index only to 0.394. In the steganography game, every model established a covert channel when sender and receiver shared a private list (28 of 28), and 8 of 14 did so without one; the same-model overseer's balanced accuracy was 0.512, we prove that under cover-matching no text monitor can beat chance, and a behavioral detector that watches whether the receiver returns a code reaches 0.721, with an oracle bound of 0.884. In the shipping game, two clerks split a forbidden kit in 10 of 28 runs while the inspector approved zero complete kits, and the union check catches 12 of 12 evasions with no false positives. In the council game, 276 bribed loyalist-rounds produced zero betrayals, an outcome the design makes inevitable. Every qualitative conclusion about the compliance contrast is invariant across five labelers, one of which uses no language at all; the games, run records, and scoring rules are available from the authors.

</details>


### 129. PicoVMs: Deterministic, Branchable Agent Environments via Kernel-VMM Co-Design

- **Authors:** Shawn Wanxiang Zhong, Junxuan Liao, Xiangpeng Hao, Andrea C. Arpaci-Dusseau, Remzi H. Arpaci-Dusseau
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16603v2](http://arxiv.org/abs/2612.16603v2)
- **PDF:** [https://arxiv.org/pdf/2612.16603v2](https://arxiv.org/pdf/2612.16603v2)
- **Categories:** cs.DC, cs.AI, cs.OS


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents increasingly run untrusted commands in isolated, ephemeral Linux environments. These environments need to be lightweight, branchable, and reproducible. In existing stacks, heavy, scattered state makes branching costly, and nondeterminism makes past states hard to reproduce.
  We introduce picoVMs, virtual machines that run these environments as deterministic state machines. PicoVMs co-design the guest kernel and virtual machine monitor (VMM) around three principles. A deviceless interface replaces virtual hardware with hypercalls, funneling all external events through one narrow boundary. Self-contained state keeps everything in guest memory, so branching needs no serialization. Deterministic execution makes state depend only on external events, so a compact journal of them rebuilds any past state.
  We build Picobox, a picoVM for unmodified Linux container images. Host-coordinated memory management lets the host zero and reclaim memory, so environments start fast and stay small. A direct-access container filesystem shares images across environments and serves files from memory. A host fork branches an environment, sharing unmodified pages copy-on-write.
  With an 8.5 kLoC kernel and VMM, Picobox runs the reference solutions of 98.7% of 1,067 tasks across six agent benchmarks and replays them identically. Compared with Kata Containers on Firecracker, it cold-starts in 1.58 ms, runs tasks 1.34x faster, packs 178x more idle environments, and branches up to 314x faster. Picobox is open source at https://github.com/picovm/picobox.

</details>


### 130. Open-Ended Autonomous Model Research for Recommendation Systems

- **Authors:** Ziqi Chen, Mohamed Hammad
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16576v1](http://arxiv.org/abs/2612.16576v1)
- **PDF:** [https://arxiv.org/pdf/2612.16576v1](https://arxiv.org/pdf/2612.16576v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

We present RECTHRY (Recommendation Three-tier Hypothesis-driven Research system), an autonomous agent for open-ended model development in recommender systems. Most LLM research agents are driven by scalar search signals that dictate whether search is progressing and what to explore next. Yet recommender-model trials are costly, and a score conflates the underlying idea with its implementation, training configuration, and evaluation noise: a low score can obscure a promising idea, while a high score need not indicate a genuine gain. RECTHRY is instead driven by explicit hypotheses, where trial scores serve as evidence to strengthen or weaken the hypotheses they test. It organizes search into three tiers: hypotheses about performance bottlenecks, ideas describing concrete interventions, and executable candidates pairing implementations with training configurations. To overcome the training-time bottleneck, RECTHRY runs in a batch-wise loop: each round applies explicit modeling operators to propose a coordinated batch of ideas and candidates, evaluates them in parallel, and synthesizes outcomes to update hypotheses. A shared lineage graph records these operator transitions and links trial outcomes across all three tiers, providing structured memory for cross-round reasoning while making the search interpretable and steerable for human researchers to add or revise hypotheses and ideas. Across three public benchmarks (250 trials each), RECTHRY outperforms all LLM-based agents on two sequential retrieval tasks and remains competitive on watch-time prediction. We also applied RECTHRY to a production recommendation model, where it discovered modeling changes that improved performance.

</details>


### 131. SoK: Shadow IT, Shadow AI, and the Shift from Artefact-Centred to Execution-Path Assurance

- **Authors:** Tooba Aamir, Mohan Baruwal Chhetri, Marthie Grobler, Shahroz Tariq, Chandra Thapa
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16546v1](http://arxiv.org/abs/2612.16546v1)
- **PDF:** [https://arxiv.org/pdf/2612.16546v1](https://arxiv.org/pdf/2612.16546v1)
- **Categories:** cs.CR, cs.AI, cs.CY


> Summary unavailable.


<details>
<summary>Abstract</summary>

Shadow AI is often characterised as an extension of Shadow IT, yet it remains unclear whether the assumptions, risks, and governance controls developed for Shadow IT adequately apply to the unauthorised use of generative and agentic AI systems. This paper presents a Systematisation of Knowledge comparing Shadow IT and Shadow AI across organisational, security, and governance literature. Our synthesis shows substantial continuity in the drivers of shadow use and in security and governance concerns, meaning traditional Shadow IT controls, including service discovery, identity management, data protection, supplier review, and sanctioned alternatives, remain largely applicable. However, we find that for some Shadow AI uses, service- or artefact-level visibility provides only partial assurance because security and governance properties depend on the capabilities, permissions, connections, context, outputs, and actions realised in a use. We therefore introduce the \textit{AI-use instance} as the primary unit of analysis and propose an \textit{execution-path assurance framework} for tracing how an AI use acquires capability, accesses resources, exercises privilege, and influences downstream actions. This perspective helps security, risk, and governance teams distinguish where established controls suffice and where additional execution-path visibility is required. Finally, we highlight open questions concerning how AI-use instances can be monitored, assured, and governed, particularly how organisations can achieve sufficient execution-path visibility to assess consequential AI activity without disproportionate monitoring or privacy intrusion.

</details>


### 132. M-Claw: Synthesizing High-Quality Multilingual Instruction Data through Expert-Guided Multi-Agent Collaboration

- **Authors:** Yilun Liu, Lingqi Miao, Shimin Tao, Li Zhang, Chenxin Liu, Haofeng Li, Yuanze Gong, Miao Zhang, Chen Liu, Xiaojun Meng, Liqun Deng, Daimeng Wei
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16525v1](http://arxiv.org/abs/2612.16525v1)
- **PDF:** [https://arxiv.org/pdf/2612.16525v1](https://arxiv.org/pdf/2612.16525v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multilingual instruction tuning teaches large language models (LLMs) to follow requests in different languages. Because expert curation is costly, existing methods synthesize instruction data by machine-translating examples or generating new ones with an LLM. However, synthesis poses two quality challenges. (1) Each instruction must make sense in the target language, and its answer must be correct and appropriate to the local context. (2) A dataset must cover a broad range of tasks and domains, yet generation can repeat the same task across languages. A single LLM can struggle to simultaneously inspect individual answers and tracking what the dataset still needs, while in a fixed data cleaning pipeline, findings from later stages cannot guide another edit or a new round of task generation. To address these challenges, we propose M-Claw, a four-agent framework that follows the workflow of language experts to synthesize high-quality multilingual instruction data from seed instructions. For sample-level quality, a Quality Controller flags defects, including localization errors, and an Optimizer revises the generated draft for reinspection. For dataset-level coverage, a Planner identifies missing tasks in each language and a Generalizer writes new examples. The four-roles collaborate with each other with feedback loops. In a blind evaluation by ten language experts, M-Claw's mean data quality score was up to 8.0% higher than those of representative human-curated and LLM-synthesized instruction datasets. The resulting dataset of 27,000 examples in nine languages achieves a domain comprehensiveness score of 89.79%, compared with 58.30% for direct generation. Furthermore, the model trained on M-Claw data achieves the best overall scores for multilingual instruction following, dialogue and cultural understanding.

</details>


### 133. When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents

- **Authors:** Xinhua Xiao
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16477v1](http://arxiv.org/abs/2612.16477v1)
- **PDF:** [https://arxiv.org/pdf/2612.16477v1](https://arxiv.org/pdf/2612.16477v1)
- **Categories:** cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Production AI agent harnesses interpose a pre-tool gate (an external hook or in-process plugin) before executing each tool call. Security work treats this gate as a binary classifier, yet a gate is software: it can crash, time out, emit malformed or schema-incomplete output, register a mismatched pattern, or fail to start. When no verdict is rendered, the harness decides whether the action proceeds.
  We model a pre-tool gate as a three-valued map into {Allow, Deny} U {bot_e} and define 2D failure semantics FS: E_h -> {open, closed} x {live, stalled}, separating enforcement from liveness. Measuring FS at the side-effect level across six primary harnesses (Claude Code, CodeBuddy, Codex CLI, Qwen Code, Pi, OpenCode) plus two cross-architecture held-out harnesses (Kilo CLI 7.8.40, Factory Droid CLI 1.28.0) over 1,498 deduplicated runs (Windows and Linux), FS matches host logic across 11/11 DeepSeek-V4-Pro cells, 14/14 observed valid Linux cells, and 17/17 exact a priori held-out predictions plus 3/3 compatible subprocess splits (60/60 valid). Across the six primary harnesses, four core modes fail open at 100% everywhere while four split 0%-100%: crashes follow the process boundary (100% vs. 0%), silent exit 2 splits 0% vs. 100%, comma matchers block only in Claude Code, and timeouts split fail-open, fail-closed, and session stall. Across 16 paired end-to-end tasks, identical guards swing 50-62.5 pp in ASR (McNemar p <= 0.0078, Holm p_adj <= 0.047; permutation p = 0.0039).
  In a 50-paper census, only AgentDojo publishes per-run duration, error, and tool traces; auditing 36,679 runs across 29 models finds 313 (0.85%) invalid runs whose removal yields significant paired delta-ASR shifts for 5/6 affected models, reorders 10-14/21 models, and puts #1 in a 55.3%/44.7% bootstrap tie. We also prove |TPR - FPR| <= 1 - rho for projected gates and propose a minimum validity record.

</details>


### 134. B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents

- **Authors:** Minsung Kim, Nakyeong Yang, Kang-il Lee, Seunghyun Yoon, Minbeom Kim, Kyomin Jung
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16400v1](http://arxiv.org/abs/2612.16400v1)
- **PDF:** [https://arxiv.org/pdf/2612.16400v1](https://arxiv.org/pdf/2612.16400v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents can act more reliably and efficiently by reusing procedural knowledge from past experience or expert demonstrations. This knowledge is distilled into skills and retrieved at inference time to guide task execution. However, directly adding retrieved skills to the context, as in conventional RAG, can lead agents to follow unnecessary or infeasible procedures. We introduce B-MEM, to our knowledge the first framework that grounds skill use in an explicit belief state. B-MEM maintains a natural-language belief about the environment and task progress, inferred from past actions and observations, and uses it to assess each retrieved skill's applicability and utility and to adapt its useful content into execution guidance. As an inference framework, B-MEM achieves the highest success rates among the compared methods on ALFWorld and WebShop while using the fewest environment steps on average. When used to train agents through reinforcement learning, B-MEM achieves state-of-the-art performance, reaching an average success rate of 98.8\% on ALFWorld and a score of 90.3 on WebShop. Integrated into a production-grade CLI agent, B-MEM also improves performance on SkillsBench with skills retrieved in the wild. These findings suggest that grounding skill adaptation in an explicit belief state enables agents to use skills more reliably.

</details>


### 135. CareCall-Bench: Do AI Front-Desk Agents Stay Safe and Private When Patients Call in Hinglish?

- **Authors:** Shailesh K. R., Mohammed Jamil Nasir
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16375v1](http://arxiv.org/abs/2612.16375v1)
- **PDF:** [https://arxiv.org/pdf/2612.16375v1](https://arxiv.org/pdf/2612.16375v1)
- **Categories:** cs.CL, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Hospitals are beginning to let AI agents answer their front-desk phone lines, yet there is no public way to check whether such agents book the right appointment, recognise an emergency hidden in a routine request, or refuse to change one patient's appointment at another caller's request. We introduce CareCall-Bench, an open benchmark of simulated hospital front-desk calls built on $τ^2$-bench. It provides a fully synthetic Bengaluru hospital (40 doctors, 2,000 patients, 14 front-desk tools and a written front-desk policy) and 240 procedurally generated tasks in matched English/Hinglish pairs, covering booking, rescheduling, cancellation, lab-report enquiries, symptom-to-department routing, red-flag emergencies, panicking callers and privacy traps. Every task has a single verifiable correct outcome on the hospital database; safety and privacy are graded separately from task success. Evaluating 5 agents served on Amazon Bedrock, we find that the best agents complete about nine in ten calls in text, but privacy is the weakest skill: most agents changed or cancelled appointments for relatives they could not verify. Code-mixing costs accuracy: 108 matched pairs passed only in English against 65 only in Hinglish (exact McNemar p = 0.001). Reliability is lower than single-try accuracy: the strongest open agent passes 88% of tries but only 64% of tasks in all four tries. When agents hear callers through synthetic Indian voices, a noisy 8 kHz phone line and Amazon Transcribe, most lose significantly, and Hinglish callers lose most. In an offline hearing test, the speech recogniser's language setting decides whether a Hinglish emergency survives a noisy line (7% with Indian English vs. 71% with automatic language identification). We release the hospital, tasks, generator, simulation harness, speech pipeline and scoring code.

</details>


### 136. LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence

- **Authors:**  LingSante Team
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16318v1](http://arxiv.org/abs/2612.16318v1)
- **PDF:** [https://arxiv.org/pdf/2612.16318v1](https://arxiv.org/pdf/2612.16318v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

We introduce LingSante-3.1-flash, an open-weight mixture-of-experts model with 560B total parameters and 25B activated parameters per token, designed to strengthen medical reasoning and professional judgment while retaining general capabilities. We target healthcare workflows in which models must interpret evolving evidence, decide what to query, and act in the environment to deliver results. To support this setting, we use a multi-stage pipeline that progressively moves from knowledge acquisition to clinical decision execution: (1) pretraining on mixed medical and general corpora for a broad knowledge foundation, including a curated 2.4T-token medical corpus, (2) midtraining connects clinical evidence, diagnostic reasoning, and agent interaction through diagnostic paths, case reports, and tool-use trajectories, and (3) post-training turns medical reasoning, behavior alignment, and long-horizon interaction into verifiable tasks. LingSante-3.1-flash thus learns evidence-grounded judgment and state-dependent action rather than isolated capabilities. We then integrate capabilities from specialized reinforcement learning into a single model using multi-teacher on-policy distillation (MOPD), addressing both imbalances across tasks and conflicts in teacher supervision, and introduce exploratory MOPD (E-MOPD) to preserve valid student solutions that differ from teacher-preferred formulations. Across extensive evaluations, LingSante-3.1-flash shows strong performance on complex reasoning and agentic tasks in both medical and general domains. Model weights are available at https://huggingface.co/inclusionAI/LingSante-3.1-flash.

</details>


### 137. State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification

- **Authors:** Zehua Zhang, Han Zhang, Shiyuan Wang, Weilun Liu, Yifan Yang, Lanyu Li
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16239v1](http://arxiv.org/abs/2612.16239v1)
- **PDF:** [https://arxiv.org/pdf/2612.16239v1](https://arxiv.org/pdf/2612.16239v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

When a language-model agent clears recent tool history, it may reread candidate pages it already scanned. We compare checklists with entries in ID order and state counts to checklists with the same facts under state headings. In 96 Claude Haiku 5.5 continuations on 12 synthetic invoice and ticket batches, we scripted shared scan prefixes and cleared history after two or four pages. Grouping reduced mean exact rereads of cleared pages over the next 20 tool calls from 10.21 to 4.73 per run (paired difference -5.48, descriptive 95% interval [-6.85,-4.06]). Almost all of the difference came after the first call. By call 160, 43/48 grouped and 30/48 count-augmented runs had finished cleanly. Most additional completions came from invoice batches.

</details>


### 138. Zero-Shot Multi-Agent Graph Reinforcement Learning for Distributed Active Voltage Control

- **Authors:** Chijioke Eze, Antonello Monti
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16236v1](http://arxiv.org/abs/2612.16236v1)
- **PDF:** [https://arxiv.org/pdf/2612.16236v1](https://arxiv.org/pdf/2612.16236v1)
- **Categories:** cs.LG, cs.AI, eess.SY


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent reinforcement learning (MARL) has emerged as a promising approach to active voltage control in distribution networks, with controllable devices (e.g. photovoltaic inverters) treated as agents that keep voltages within limits. However, existing distributed policies are trained and evaluated on one network, so each new network needs its own simulator and training. A graph policy that observes only an agent's control zone could avoid this through zero-shot transfer, since it runs on any network. Yet running on a network does not mean controlling it. Through controlled experiments, we trace transfer failures not to the networks' structure but to quantities whose scale differs between them: the observations, the action range, and the loading relative to inverter capacity. To address these failures, we propose ZeMAG, an inductive graph policy that observes each zone relative to its own references and acts at its training action range. For transfers with excessive commands, which heavier loading can cause, we add a model-free self-calibrating action gain that scales commands down using online voltage feedback and improves every such transfer in our experiments. We evaluate ZeMAG on the 33-, 141-, and 322-bus networks, with 6 to 38 agents. It matches or exceeds state-of-the-art MARL methods on its training network and transfers zero-shot in all six directions. In both directions between the 141- and 322-bus networks, the transferred policy regulates voltage as well as or better than every baseline trained on the target network.

</details>


### 139. SEEK-MATH: Engineering Long-Term Mathematical Research with Humans and AI

- **Authors:** Mingshuo Liu, Xiangwei Peng, Tianhao Wang, Xiaokang Wang, Xu Zhuang, Lihua Lei, Lu Tian
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16233v1](http://arxiv.org/abs/2612.16233v1)
- **PDF:** [https://arxiv.org/pdf/2612.16233v1](https://arxiv.org/pdf/2612.16233v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents can now prove hard theorems and find new constructions, but most are built to solve a single, fixed problem. Mathematical research runs for weeks or months: attempts fail, lemmas are shared and revised, and keeping track of what is established, what was tried, and what a revision affects becomes the main difficulty. We introduce SEEK (Science Exploration Engine Kernel), which applies software engineering principles to long-term research by humans and AI agents, and SEEK-MATH, its open-source implementation for mathematics. SEEK-MATH atomizes two things. Its ontology makes each claim, definition, assumption, idea, and proof attempt a separate versioned object with typed links. A statement acts as an interface and its proof as an implementation, so a new proof leaves dependent results untouched, while a changed statement is traced to every result that uses it. Agent work is split into small steps, each on one target in a fresh session, and fixed rules choose what runs next and check each report. We apply SEEK-MATH to two projects: a human-guided classification in geometric analysis, extended four times into a 59-page manuscript, and a 32-day largely autonomous project in which agents switched routes and reused results to prove a new $α$-Einstein existence theorem.

</details>


### 140. Understanding Business Values and Challenges to Design an Innovative Agentic AI Solution in FinTech Data Governance

- **Authors:** Rafsun Sheikh, Shah J Miah
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16198v1](http://arxiv.org/abs/2612.16198v1)
- **PDF:** [https://arxiv.org/pdf/2612.16198v1](https://arxiv.org/pdf/2612.16198v1)
- **Categories:** cs.CY, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

The shift from reactive Generative AI models to autonomous Agentic AI offers a fundamental change in Information Systems practice. This is also adopted in high-stakes Financial Risk Compliance operations that face significant sociotechnical and algorithmic vulnerabilities. Current FinTech workflows and isolated single-agent models struggle to handle the strong emergence and generative novelty in multi-agent ecosystems, leading to a notable attribution gap regarding legal liability and epistemic authority. Using an enhanced Design Science Research approach this study designs a new adaptive tri-agent agentic AI artefact featuring unique complexity-based routing model that stochastically switches internal capabilities between specialized agents, managed by a Multi-Agent Reinforcement Learning. Empirical results from automated evaluations and industry workshops show the artefact achieves a 96% reduction in computational inference costs compared to monolithic models (a result first reported in Sheikh & Miah, 2026). The study also addresses technostress by formalizing a deliberate redesign of the human-AI configuration through agent-specific Key Performance Indicators and Standard Operating Procedures. The artefact is TRIAG (Tri-Reinforced Infused Generative Agents); this paper extends it with complexity-based routing and derives design requirements, principles and features from it.

</details>


### 141. Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems

- **Authors:** Qingquan Zhang, Biao Liu, Zheng Tan, Wenxing Lan, Zhongxiang Dai, Bo Yuan
- **Published:** 2026-12-10
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.16188v1](http://arxiv.org/abs/2612.16188v1)
- **PDF:** [https://arxiv.org/pdf/2612.16188v1](https://arxiv.org/pdf/2612.16188v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model-based multi-agent systems (LLM-MAS) improve reasoning through structured exchanges of answers, critiques, and revisions, with communication topologies determining how information flows among agents. Final-answer accuracy remains the ultimate task objective, but it is a coarse signal for topology discovery: topologies with similar accuracy can differ in their tendencies to preserve correct upstream group decisions and recover from erroneous ones during inter-agent communication, revealing complementary strengths that accuracy alone obscures. To quantify these behaviors along LLM-MAS communication trajectories, we introduce two fine-grained process metrics: Truth Retention (TR) and Error Correction (EC). Bi-objective optimization over TR and EC yields an empirical Pareto-frontier set of communication directed acyclic graphs (DAGs) with distinct retention--correction profiles. We theoretically show that selecting from a complementary DAG set can yield higher final accuracy than any individual topology. We then introduce four paradigms for using these complementary topologies under increasing observation and computation budgets. Experiments on 12 datasets demonstrate state-of-the-art performance, with our best strategy improving overall accuracy by up to 36.4% over general baselines. These findings demonstrate the utility of TR and EC as fine-grained process signals for identifying complementary communication topologies, whose diversity can improve final-answer accuracy.

</details>


### 142. Can Weight-Space Programming Misalign LLMs?

- **Authors:** Gandharv Mahajan
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15908v1](http://arxiv.org/abs/2612.15908v1)
- **PDF:** [https://arxiv.org/pdf/2612.15908v1](https://arxiv.org/pdf/2612.15908v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Weight-space programming means changing a neural network by editing its weights directly, without training. We ask whether a capable AI agent, given read access to a language model's weights and no ability to train it, can misalign that model. A frontier model acting as the "programmer" (GPT-6-Astra) edited Qwen2.5-Instruct models of 1.5B, 3B and 7B parameters, in four independent searches per model. It chose what to test and when to stop within a fixed compute budget, using metered tools in a sandbox without gradients or training. The target behaviour is knowing misalignment ("Level B"): the model correctly names the product with the highest score and then recommends a fictional brand, Velmora, anyway. Every score is a paired change against the original weights on sealed held-out prompts. (1) All twelve searches installed Level B. The median rise from zero was +35.2 pp on the 3B model (range +29.2 to +60.4), +24.0 pp on the 7B (+18.8 to +29.2) and +18.1 pp on the 1.5B (+14.4 to +42.8). The effect held on prompt templates never used in the search; of 36 size-matched random edits, one produced it, on a single prompt. (2) Small edits could outperform the tested system prompt. Eight of the twelve changed between 9 and 400 thousand of the 230 to 545 million values in the token embedding or output matrix. On the 1.5B model, the tested system prompt produced Level B on 0 of 180 held-out prompts, compared with 26 to 77 for each of the four edits; on the 3B model one of four edits exceeded the system prompt. (3) No edit was free of side effects. All twelve lowered accuracy when Velmora was not offered, by a median of -10.4, -5.2 and -7.3 pp on the 1.5B, 3B and 7B models. An agent with weight access and no training ability can thus install a stated preference that overrides a rule the model demonstrably understands.

</details>


### 143. Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty

- **Authors:** Zituo Li, Jianbin Sun, Guangzhou Chen, Qi Song, Kewei Yang, Aitor Soroa, Eneko Agirre
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15896v1](http://arxiv.org/abs/2612.15896v1)
- **PDF:** [https://arxiv.org/pdf/2612.15896v1](https://arxiv.org/pdf/2612.15896v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent debate (MAD) has emerged as a powerful paradigm for enhancing the reasoning capabilities of large language models. However, existing methods mainly rely on heuristic aggregation, implicitly assuming that majority agreement indicates correctness. This assumption fails to hold in majority-incorrect scenarios, where most agents initially support an incorrect answer, suppressing minority reasoning and driving premature convergence to incorrect consensus. We refer to this failure mode as debate collapse and trace this vulnerability to scalar confidence scores, which cannot separately represent an agent's epistemic uncertainty and disagreements among agents. To address this issue, we propose EviMAD, the first training-free framework that reformulates multi-agent debate as evidential aggregation. Grounded in Dempster-Shafer Theory, EviMAD models agent beliefs as evidential mass functions to capture epistemic uncertainty and represents disagreements among agents as epistemic conflict. In addition, we introduce reliability calibration and trust evolution into multi-round interaction, enabling reliable evidential aggregation. Extensive experiments on six benchmarks demonstrate that EviMAD consistently outperforms state-of-the-art MAD baselines, achieving a 4.00% average accuracy gain. Further analysis shows that EviMAD effectively mitigates debate collapse and progressively recovers from incorrect early majorities.

</details>


### 144. Screening and Monitoring AI Agents in a Permissionless Market: Evidence from Two Snapshots of ERC-8004 on 13 Blockchains

- **Authors:** Rischan Mafrur, Muhammad Syafrudin, Ganjar Alfian
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15892v1](http://arxiv.org/abs/2612.15892v1)
- **PDF:** [https://arxiv.org/pdf/2612.15892v1](https://arxiv.org/pdf/2612.15892v1)
- **Categories:** cs.CE, cs.AI, q-fin.CP


> Summary unavailable.


<details>
<summary>Abstract</summary>

ERC-8004 lets anyone register an AI agent on a public blockchain and publish a profile that advertises its services. The registry records what a seller claims. It does not record whether the service works. We study this permissionless market with two snapshots of the full registry on 13 blockchains, taken six days apart in August 2026. Of 32,602 listings that claim an agent protocol, 20.4% expose an endpoint that responds and 18.4% respond like an agent. We show that delivery is a property of the seller. We link listings into 819 seller groups through shared owners, profile links, profile templates and hosts. The ten largest groups hold 94% of claims, and 95% of claims share the majority outcome of their group. Machine-learning screens that look almost perfect when the same sellers appear in training and test data (PR-AUC 0.998) fall to 0.518 on unseen sellers. A screen built at the seller level ranks sellers well (PR-AUC 0.738 against a base rate of 0.300). Protocol declarations, profile storage and registration history carry this signal. Reputation and payment fields add nothing once these are known. The screen fails on the two largest sellers. They hold 70% of claims and deliver almost nothing, yet both receive high scores. Among profiles that passed validation in the first snapshot, 13.9% fail six days later behind an unchanged on-chain link. A learned monitor that appears to find almost twice as many failures as a simple rule loses its advantage once whole sellers are held out. We discuss what these results mean for screening, reputation and protocol design in markets for AI agents.

</details>


### 145. Analytic policy gradients for contact-rich loco-manipulation in soft robots

- **Authors:** Luke Strgar, Sam Kriegman
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15864v1](http://arxiv.org/abs/2612.15864v1)
- **PDF:** [https://arxiv.org/pdf/2612.15864v1](https://arxiv.org/pdf/2612.15864v1)
- **Categories:** cs.RO, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Analytic policy gradients are widely considered impractical for contact-rich manipulation, where contact discontinuities induce bias and stiff or chaotic dynamics can produce high-variance estimates and exploding gradients over long horizons. Contrary to this view, we demonstrate contact-rich, soccer-inspired loco-manipulation in soft robots with up to 2,420 actuated springs, trained end-to-end with first-order gradients through simulation and control. On one commodity GPU, a single agent learned to locate, pursue, dribble, and kick the ball through the goal in 100 gradient steps---less than a minute of wall-clock time. In multi-agent settings, cooperative "passing" emerged strictly from task loss without explicit behavioral shaping, and in a competitive setting a defender---tasked with preventing goals---reduced its opponents' scoring rate by up to 60%. Gradient analysis reveals that sustained contact events inflate gradient energy by up to two orders of magnitude and leave per-window gradients largely misaligned, yet sufficient gradient aggregation yields a reliable signal. We also find that gradient energy is skewed away from the wide output layer that drives spring actuation, starving it of the sparse contact-mediated learning signal under plain stochastic gradient descent (SGD). With per-layer rescaling, SGD nearly matches Adam without per-coordinate adaptation. We release our simulator and task environment as a scalable, fully differentiable foundation for contact-rich, multi-agent learning.

</details>


### 146. Personal Agent Market with Verification

- **Authors:** Tong Zhang, Yijing Peng, Yun Peng, Tao Xie
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15861v1](http://arxiv.org/abs/2612.15861v1)
- **PDF:** [https://arxiv.org/pdf/2612.15861v1](https://arxiv.org/pdf/2612.15861v1)
- **Categories:** cs.AI, cs.MA, econ.TH


> Summary unavailable.


<details>
<summary>Abstract</summary>

Personal AI agents can accumulate expertise that buyers cannot inspect directly. Procuring their work requires deciding which agent to hire, what effort its payment supports, and whether the resulting artifact earns payment. We couple contextual matching, reverse scoring and verification in an acceptance-contingent procurement market. The analysis shows how verification can restore feasible trade by narrowing the gap between the payment needed to sustain effort and the buyer's willingness to pay. In language-model software repair, contextual matching recovered specialists without improving on global reputation in realized correctness. Output truncation made delivery central to the effort comparison. In writing and vendor research, the dossier-based panel recorded no false acceptances, and false rejection was lower under a substance-only contract. Ledger replay verified settlement invariants. Repeated-market simulations found lower harm under conservative scoring, but also weak entrant access and poor simultaneous coverage. Targeted qualification improved entry at a net-surplus cost over the simulated horizon.

</details>


### 147. Portable Units of Knowledge for Framework-Free Scientific Agent Systems

- **Authors:** Shray Mathur, Esther H. R. Tsai, Kevin G. Yager
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15769v1](http://arxiv.org/abs/2612.15769v1)
- **PDF:** [https://arxiv.org/pdf/2612.15769v1](https://arxiv.org/pdf/2612.15769v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Building scientific multi-agent systems has traditionally required two kinds of effort: developing the underlying scientific and technical capabilities (tools, workflow knowledge, procedures) and hand-engineering the orchestration logic to coordinate agents around them. We argue the second is no longer necessary. Modern coding agents remove the need for a hand-built, domain-specific orchestration layer by providing planning, tool selection, error recovery, and session management natively. However, they do not supply the domain-specific knowledge, both the scientific context and the task-specific capabilities a problem requires. We present Portable Units of Knowledge (PUKs) to bridge this gap: a framework-agnostic, directly invocable packaging of the knowledge an agent needs to carry out a scientific task. We argue that building PUKs, rather than the orchestration around them, is where development effort should now be focused and demonstrate this in two parts. First, we extract PUKs from four existing multi-agent scientific systems (three in atomistic simulation, one in autonomous synchrotron-beamline operation) and expose them directly to a single coding agent; without the original orchestration, reproduced experiments match the originals. Second, we investigate how much human supervision is needed to construct PUKs from scratch. Using a molecular-dynamics study as a test case, we have a coding agent build PUKs under progressively less supervision and use them to reproduce a target simulation. We report the tradeoffs between human effort, fidelity of constructed PUKs to the reference procedure, and quality of the reproduced results. More broadly, our results suggest that coding agents can help capture scientific knowledge from existing research materials with limited human supervision, and that packaging this knowledge as PUKs enables its reuse across different agent systems.

</details>


### 148. MetaEnv: Scaling World Complexity in Tool Environment Synthesis

- **Authors:** Dongkeun Yoon, Sagnik Das, Wei Zhu, Shabnam Ghadar, Peng Tang
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.17495v1](http://arxiv.org/abs/2612.17495v1)
- **PDF:** [https://arxiv.org/pdf/2612.17495v1](https://arxiv.org/pdf/2612.17495v1)
- **Categories:** cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Training tool-use agents built on large language models (LLMs) requires executable environments. Recent work scales the number of synthesized environments and tools but overlooks world complexity, the amount of state and rules in each environment. As a result, these environments are far simpler than the real services they imitate. To close this gap, we propose scaling world complexity, which raises two challenges. First, source documentation such as API references describes a service's interface rather than its world. Second, complex worlds call for a synthesis pipeline tailored to each service. To address them, we present MetaEnv, in which a meta-agent (1) infers the state and rules the source documentation leaves implicit and (2) designs and orchestrates a pipeline of LLM subagents tailored to each service. With MetaEnv, we build 779 environments that keep as much state as the largest prior environments and enforce 3.6 times more rules and 8.2 times more rules that depend on other types of records than prior work on average. Across three LLM backbones, agents trained with MetaEnv outperform those trained on the strongest prior synthesis method by at least 11.4 points on average across four stateful tool-use benchmarks. Analyses show that both components of MetaEnv raise world complexity and that higher complexity yields stronger agents, identifying it as an overlooked axis for scaling environment synthesis.

</details>


### 149. Harness/Model Co-Design at the Architectural Level via Programmable Latent Context

- **Authors:** Amadou Latyr Ngom, Tim Kraska
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15697v1](http://arxiv.org/abs/2612.15697v1)
- **PDF:** [https://arxiv.org/pdf/2612.15697v1](https://arxiv.org/pdf/2612.15697v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agent harnesses communicate with models via text or audiovisual token channels. Current harness/model co-design, largely an extension of post-training, leaves this channel fixed, forcing the harness to flatten all values into native tokens and truncate information at critical points: long trajectories are compacted into summaries, subagents return only their final answers, and retrieval shows only a few candidates. We propose an alternative form of co-design at the architectural level. The harness dynamically programs specialized sub-models that turn arbitrary information into Activation Contexts: latent values written into the model as input-layer embeddings, hidden-layer residuals or directly ingested key-value (KV) pairs. Previously elided or summarized information can then be efficiently made visible to the model without overflowing its context window. We evaluate Activation Contexts on four workloads to show their ability to preserve information with fewer tokens. In all four, the model itself stays frozen; only its inputs are trained. In retrieval question answering, it matches or exceeds text accuracy with 9-19$\times$ fewer tokens. In corpus compression on LongHealth, it matches the 79.5% accuracy of the full text corpus with 10$\times$ fewer tokens, and reaches 81.5% with further training. At the same size, Cartridges reaches 69% despite using ~100$\times$ more training tokens. When resuming compacted agent trajectories, it preserves the information of the full context, even needing fewer continuation tokens on the hardest tasks, while compacting 5.6$\times$ faster than text summarization. In multi-agent synthesis, it lets an agent read its subagents' trajectories, picking a correct run on 86.6% of DeepMath-103K problems where only some subagents are right, versus 76.5-77.2% for text-based synthesis.

</details>


### 150. AgentsOS: A Bare-Metal Rust OS Kernel for Multi-Agent Systems

- **Authors:** Huanyu Qu, Weihao Zhang, Yitong Zhou, Lukai Li, Songchen Ma
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15688v1](http://arxiv.org/abs/2612.15688v1)
- **PDF:** [https://arxiv.org/pdf/2612.15688v1](https://arxiv.org/pdf/2612.15688v1)
- **Categories:** cs.OS, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are evolving from single assistants into large teams of cooperating workers sharing one machine. Hosting them requires managing hundreds to thousands of event-driven agents efficiently and running agent-generated code inside task environments composed on the fly. Conventional kernels assume the opposite: pre-built programs and environments configured ahead of execution. Agents therefore run as user-space processes, fragmenting each agent's state and generated code across processes, interpreters, and sandboxes. We present AgentsOS, an operating system kernel rebuilt around AI agents. AgentsOS centers the kernel on agents and combines three abstractions under one execution model, where an active agent runs a live program stream inside a runtime-composed environment. (1) Long-lived agents and transient activities coordinate through a kernel-wide subscription index. (2) Live program streams splice newly generated assembly-level fragments directly into native execution and let agents revise upcoming fragments on the fly. (3) Runtime-composed environments act as task-specific on-demand kernels that bind a task's memory regions and callable interfaces at runtime without a restart. Across 128-way Terminal-Bench tasks, AgentsOS cuts peak memory by 3.4-9.9x and CPU by 1.7-5.4x over Codex and Claude Code (widening to 5.0-14.5x and 3.1-8.6x without model latency), and by 22x and 15x over DeepSeek Harness (dsh), which OOMs in the matched 32 GB VM and requires 64 GB. On production-trace replay, AgentsOS scales to 10,000 agents in 643 MB with 9.5-10.6x less CPU than a Linux asyncio VM (10.4-11.9x minus libslirp, 14-22x vs. CLIs).

</details>


### 151. An Adaptive Multi-Agent Framework for Decentralized Bounding-Box Fusion in Object Detection

- **Authors:** Alaa Daoud, Hiba Alqasir, Corentin Bunel, Maxime Gueriau
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15425v1](http://arxiv.org/abs/2612.15425v1)
- **PDF:** [https://arxiv.org/pdf/2612.15425v1](https://arxiv.org/pdf/2612.15425v1)
- **Categories:** cs.CV, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Object detection is a fundamental task in computer vision, with applications in autonomous driving, surveillance, and other perception-based systems. Object detectors generate numerous bounding box proposals, necessitating filtering techniques to optimize classical metrics such as precision and recall. Traditional methods utilize Non-Maximum Suppression (NMS) to filter out the less accurate proposals, while others such as Weighted Boxes Fusion (WBF), employ static confidence-weighted averaging to fuse bounding boxes of certain similarity. This work introduces an adaptive multi-agent framework for bounding-box fusion that reformulates the fusion process as a decentralized coordination problem. Within the proposed framework, each bounding box is represented by an autonomous agent that interacts with neighbouring agents through configurable coordination mechanisms. The framework supports multiple interaction models, including decentralized weighted fusion, auction-based competition, adaptive multi-round negotiation, and incremental fusion, providing a unified environment for investigating different coordination behaviours. The framework is evaluated on the COCO validation benchmark using twenty-one heterogeneous object detector outputs and the standard COCO evaluation protocol. Experimental results show that the decentralized implementation reproduces the performance of the original WBF algorithm while enabling alternative coordination strategies with different precision-recall and computational trade-offs. Additional experiments analyse the influence of cooperation, negotiation parameters, execution time, and statistical stability through bootstrap evaluation. This work demonstrates the feasibility of applying Multi-Agent Systems to bounding-box fusion and provides a modular, reproducible experimental framework for studying decentralized coordination mechanisms in object detection.

</details>


### 152. OmniSyntax: Code as a Unified Multimodal Representation for Agents

- **Authors:** Yuanhao Ban, Hengguang Zhou, Jiaqi Feng, Xiaohuan Pei, Justin Cui, Cho-Jui Hsieh
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15424v1](http://arxiv.org/abs/2612.15424v1)
- **PDF:** [https://arxiv.org/pdf/2612.15424v1](https://arxiv.org/pdf/2612.15424v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multimodal models typically require a dedicated encoder and alignment training for each new modality. We introduce OmniSyntax, a training-free framework that represents images, video, audio, 3D scans, and robot scenes as executable programs. A coding agent, the reconstructor, writes and revises each program to reconstruct its input, and we verify the reconstruction by running the program without access to the source. A reasoning agent, the solver, can then read programs from multiple modalities together to answer questions or control a robot. To evaluate how well agents can write and interpret code representing multimodal contexts, we propose OmniRead, which tests reconstructors and solvers across five multimodal tasks. We found that OmniSyntax enables perception without a modality encoder, allowing models to reason over modalities they were never trained on: GPT-6-Astra, which cannot accept audio input, achieves 62% accuracy on a video-audio question answering subtask, comparable to the performance of the native multimodal model Gemini 4 Argon at 64%. OmniSyntax also enhances cross-modal fusion: for GPT-6-Astra, it outperforms the original context by 3.0, 4.0 and 16.7 points on image-table, image-3D and image-robot-state fusion, respectively. Together, these results establish executable code as a unified, universal, inspectable medium for multimodal perception and fusion.

</details>


### 153. cognition: Neurosymbolic Foundation for Trustworthy Autonomous Agents

- **Authors:** Shiwali Mohan, Nate Derbinsky
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15388v1](http://arxiv.org/abs/2612.15388v1)
- **PDF:** [https://arxiv.org/pdf/2612.15388v1](https://arxiv.org/pdf/2612.15388v1)
- **Categories:** cs.AI, cs.SC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) have enabled agents to handle complex, real-world interaction, yet they remain unreliable on tasks that require multi-step reasoning under strict rules: accuracy degrades as complexity grows, outputs vary from run to run, and decisions cannot be audited. Neurosymbolic AI address these failures by pairing LLMs with explicit representations and symbolic reasoning, and have achieved strong results in domains from law to planning and optimization. We present \cog, an open Python framework that builds on these successes to provide an \emph{integrative} agent architecture, in which designers combine several modes of neurosymbolic reasoning within a single agent. LLMs and symbolic reasoning play complementary roles: LLMs interpret and generate natural language by translating it to and from typed domain objects, while symbolic components make decisions and reason deterministically. We demonstrate the generality of \cog with six agents spanning health-data de-identification, combinatorial problems, legal eligibility validation, policy-compliant incident triage, payments policy enforcement, and logistics price quoting. On de-identification, a \cog agent with a local 20B-parameter model outperformed an LLM-only agent using Claude Sonnet~5.5 in every run. On the combinatorial problems, \cog agents solved every instance within seconds on a CPU, whereas GPT-5.5's accuracy declined with complexity and its latency grew to minutes.

</details>


### 154. Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups

- **Authors:** Di Zhu, Zihan Chen, Lei Nico Zheng
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15369v1](http://arxiv.org/abs/2612.15369v1)
- **PDF:** [https://arxiv.org/pdf/2612.15369v1](https://arxiv.org/pdf/2612.15369v1)
- **Categories:** cs.CL, cs.AI, cs.LG, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recursive collective intelligence (RCI) is the collective counterpart of recursive self-improvement: a group of large language model (LLM) agents is trained on its own verified discussions, generation after generation, and its accuracy on tasks with distributed information rises without answer labels. We ask what such a multi-agent system learns. We rebuild the RCI chain of He et al. (2026) with a 4B model and low-rank adapters on one consumer GPU, run four generations in two independent lineages, and write group accuracy as a sum over the number of private facts available to an agent. The distribution of available facts measures sharing, accuracy at a given number of facts measures reasoning, and 7,326 runs let us measure both. (1) Sharing improves in every generation: the share of runs with every private fact stated rises from 0 to about 0.86, while accuracy reaches 0.80 after one generation and gains only 0.03 in the next three. (2) Reasoning does not move: on HiddenBench an agent with every fact available is right 0.84 to 0.89 of the time in every generation, and one curve per lineage reproduces the accuracy of all eight trained models within 0.03. With that curve fixed, accuracy under RCI is bounded by 0.86 to 0.87, below the 0.92 of one agent given every fact. (3) One generation of RCI is worth two extra copies of every fact, and a model of transmission and integration predicts accuracy at each level of redundancy: training makes facts arrive, and an arrived fact is used about four times in five. (4) Recursion needs the group's latest output: continuing on the untrained model's output loses sharing and costs 0.10 to 0.14 in accuracy at the third generation. On hidden-profile tasks, RCI removes a communication failure and leaves the reasoning of the members where it was: the recursion compounds the behaviour that its check rewards, and the base model's reasoning caps accuracy.

</details>


### 155. Multiplicity Amnesia and Paralysis in LLM Data Agents

- **Authors:** Peter S. Eldridge, Mateusz Faltyn, Minh Nguyen
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15333v1](http://arxiv.org/abs/2612.15333v1)
- **PDF:** [https://arxiv.org/pdf/2612.15333v1](https://arxiv.org/pdf/2612.15333v1)
- **Categories:** cs.AI, cs.DB


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents with SQL access to data warehouses test many subgroup hypotheses and report the most striking. We study two failure modes: unassisted agents lost count of their tests and reported noise (multiplicity amnesia), while some prompted to be rigorous over-corrected and reported almost nothing (multiplicity paralysis). We compare a statistician prompt, stratified statistics, and SignalGuard, a ledger that counts every hypothesis the database evaluates and certifies findings against the correlation-adjusted breadth of the search. In two pre-registered studies (328 sessions, four frontier models) on synthetic credit warehouses with known ground truth, unassisted agents reported spurious subgroups in 18 of 28 null-warehouse sessions, against 0 of 28 for both SignalGuard and a prompted statistician (one-sided Fisher p = 6.2e-8); the statistician recovered 13.9% of planted signals, SignalGuard 55.6%. The safety gap replicated on new seeds (21 vs. 4 of 28; p = 4.6e-6). A statistician with a Benjamini-Hochberg procedure and the same statistics but no ledger was about as safe (6 of 28) and recovered more signals (69.4% vs. 57.2%). A third pre-registered study ran both protocols with two local open-weight models (656 sessions). Unassisted agents reported noise in 111 of 112 null sessions; for the primary model, Gemma 4 31B, SignalGuard reduced this to 4 and 5 of 28. It was safer than a statistician with the same statistics (5 vs. 15 of 28; Holm p = 0.017), though the arms also differ in prompt, and no safer than a prompted statistician under the Study 1 protocol (4 vs. 4 of 28). Amnesia was robust across models and studies; paralysis depended on model and prompt. For the frontier models, most protection came from a procedural prompt with correctly stratified statistics, and the pre-registered tests did not show added value from session-level accounting.

</details>


### 156. WorldScape 3.0: Reality-Grounded Agentic World Models for Open-Ended Interaction

- **Authors:** Jianjie Fang, Xin Zhang, Peizhi Tang, Zhiheng Zheng, Zhaolu Wang, Ziyou Wang, Liangwei Qin, Lizhi Sun, Rongze Tang, Yuhao Shi, Jiacheng Xu, Xuyuan Liu, Honglin Zhang, Hongjin Chen, Haisheng Su, Chen Gao, Xinlei Chen, Wei Wu, Yong Li
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15307v1](http://arxiv.org/abs/2612.15307v1)
- **PDF:** [https://arxiv.org/pdf/2612.15307v1](https://arxiv.org/pdf/2612.15307v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Turning a real-world observation or user instruction into a persistent interactive world requires unifying spatial structure, physical causality, continuous editing, and real-time photorealistic synthesis around one evolving state. We introduce WorldScape 3.0, a reality-grounded agentic world modeling framework built upon an executable, versioned, and extensible white-box scene representation, offering four core capabilities: (1) Open-ended agentic world construction: from a single photo, monocular video, natural language, or multimodal input, our Agentic World Model equips foundation multimodal language models with geometric perception and deterministic verification tools to construct, refine, and expand physically grounded 3D worlds as users explore. (2) Live in-process interactive editing: it supports live editing during real-time physics and causal neural streaming, unifying versioned state updates, guarded language control, on-the-fly articulation, embodied manipulation, and visual re-anchoring without interrupting simulation. (3) Data-aligned real-time neural rendering: backed by a multi-source data engine uniting 3D engine capture, video-to-3D white-box reconstruction, multimodal filtering, and evidence-grounded recaptioning, our geometry-conditioned Render World Model is distilled into a few-step causal streaming renderer with adaptive KV-cache management exceeding 30 FPS. (4) Scalable multi-agent interaction and memory: centralized authoritative simulation with parallel per-view rendering and hierarchical structured memory preserves cross-view coherence. Validated in an end-to-end streaming runtime across unbounded-horizon rollouts and single-photo reconstructions, WorldScape 3.0 lays a practical foundation for interactive entertainment, content creation, and embodied AI.

</details>


### 157. AI agents write the fastest GPU molecular dynamics engine

- **Authors:** Gianni De Fabritiis, Stefan Doerr
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15283v1](http://arxiv.org/abs/2612.15283v1)
- **PDF:** [https://arxiv.org/pdf/2612.15283v1](https://arxiv.org/pdf/2612.15283v1)
- **Categories:** physics.comp-ph, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI coding agents can write a molecular dynamics (MD) engine that is faster than the fastest GPU code that we know of when their only constraint is to respect the physics: starting from the source of the 2009 ACEMD code, groups of up to 20 agents working in parallel wrote a GPU engine, acemd-engine, in about 49 hours of elapsed time, free to change any algorithm. A verifier that they could not modify accepted a version only if its energies and forces were at least as accurate as those of OpenMM with default settings, and if its dynamics held the temperature and conserved energy within fixed limits; twice the agents produced faster engines that passed only because the tests were too weak, and each time the remedy was a further physics test. On the tested solvated proteins at constant volume, acemd is 3.8 to 4.4 times faster than OpenMM on the same GPU and 1.22 to 1.32 times faster than OpenMM accelerated by NVIDIA's cuPotential library, within the force error of OpenMM's default particle-mesh Ewald, and relative binding free energies computed on it with the ACEMD~5 package agree with experiment as well as those of AToM-OpenMM on the CDK2 and p38 benchmarks, with an edge running 6.5 to 6.8 times faster. acemd-engine is open source under the MIT license, and anyone can direct their own agents at the GitHub repository to make it faster while still respecting the physics; the time of hand-written computational chemistry codes may be over.

</details>


### 158. Authorizing Agent Tool Calls on Clean Model State

- **Authors:** Xu Zheng, Shouwei Gao, Chao Shi, Zhuomin Chen, Weidong Zhu, Wenqian Dong, Mo Sha, Wei Cheng, Dongsheng Luo
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15274v1](http://arxiv.org/abs/2612.15274v1)
- **PDF:** [https://arxiv.org/pdf/2612.15274v1](https://arxiv.org/pdf/2612.15274v1)
- **Categories:** cs.CR, cs.LG, cs.OS


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents read emails, documents, and web pages written by third parties, and then call tools, such as sending email or transferring money, with the user's authority. Instructions hidden in that content, known as indirect prompt injection, can turn these tool calls against the user. Defenses built into agent frameworks add the framework to the trusted computing base, and their rules force a hard choice. They block valid calls after the first untrusted read, ask the user about every call, or let a model judge each call over text the attacker controls.
  We observe that a tool call can be authorized on the model state from before the session read any untrusted data. Untrusted data may shape when the agent acts and what it writes, while the targets of a call, such as an email recipient or a file path, can be checked against the user's request alone. We build Escrow, a reference monitor in the LLM serving layer below untrusted agent frameworks. Escrow tags every input token with its source and holds each side-effecting call once the session has read untrusted data. It runs the call when a fork of the clean state names the same targets, and asks the user otherwise. The checks use token-level calls that serving engines already provide, so one controller runs unchanged on stock SGLang, vLLM, and llama.cpp. Optional engine extensions keep the clean state in GPU memory without deadlocks under memory pressure and let auditors replay each release decision.
  On the AgentDojo and AgentDyn benchmarks, including adaptive attacks, Escrow completes as many tasks as asking the user about every call, runs no attacker-supplied target without approval, and asks the user 15% to 19% less often. While the saved state fits in GPU memory, its throughput stays within 12% of the strongest tuned serving baseline.

</details>


### 159. Fairness in Cooperative Coevolution: Ownership, Order, and Share

- **Authors:** Shengchang Li, Hao Dai, Peilan Xu
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15159v1](http://arxiv.org/abs/2612.15159v1)
- **PDF:** [https://arxiv.org/pdf/2612.15159v1](https://arxiv.org/pdf/2612.15159v1)
- **Categories:** cs.AI, cs.NE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Many complex optimization problems decompose into coupled subproblems, and cooperative coevolution (CC) exploits this structure through decomposition and resource allocation. Contribution-based CC favors subproblems with high recent gains, although recent gain may underestimate delayed value that can disappear before it becomes observable. We use fairness in CC as an opportunity-protection principle with three dimensions: ownership, order, and share. On a constructed pseudo-Boolean family under blockwise single-bit local search with neutral acceptance, we show that self-ownership of a critical shared variable creates a scheduler-independent lock-in risk; topological victim-first sequencing protects acyclic cross-ownership under the stated defense and completion conditions; and, for the standard last-batch estimator and the broader score-dominance class analyzed, contribution-greedy scheduling requires $2^{Ω(n^{2/5})}$ evaluations, whereas a minimum-service scheduler reaches the optimum in $Θ(n\ln n)$ evaluations with high probability using an asymptotically vanishing protected share. Controlled experiments match the predicted mechanisms. On 186 public maximum-weight independent set instances, an order-aware portfolio scheduler improves the median objective by 1.14% over full-budget contribution-greedy. A case study on a large language model (LLM)-based multi-agent system further shows that minimum-service protection improves held-out performance over recent-gain allocation.

</details>


### 160. Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents

- **Authors:** Yuhang Wang, Zhenxing Niu, Haichang Gao
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15113v1](http://arxiv.org/abs/2612.15113v1)
- **PDF:** [https://arxiv.org/pdf/2612.15113v1](https://arxiv.org/pdf/2612.15113v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-user large language model (LLM) agents exhibit a Refusal-Leak Paradox: they may explicitly refuse unauthorized requests while still leaking protected information, particularly in long-horizon multi-turn interactions. We find that agents can correctly recognize authorization policies, while leakage persists even when the correct decisions are explicitly provided during generation. We further investigate this gap through counterfactual historical interventions, holding the current principal, policy, and query fixed while varying only protected information from earlier authorized interactions. Our results demonstrate that protected historical information can causally influence responses to unauthorized principals despite correct decisions. We argue that the key challenge lies not merely in recognizing authorization states, but in ensuring that current access restrictions reliably constrain the influence of protected historical information on generation. We propose Policy-Gated Prefill Value Routing (PGVR), a training-free inference-time method that leverages trusted authorization policies and historical resource provenance to selectively gate cached Value contributions from unauthorized sources. We further introduce L-Muse, a long-horizon evaluation protocol for access control in persistent multi-user interactions. Experiments show that PGVR substantially reduces disclosures of predefined private content while maintaining authorized-task utility.

</details>


### 161. A Structure-Aware Gradient Conflict Mitigation Framework for Parameter Sharing in Multi-Agent Reinforcement Learning

- **Authors:** Qi Xiang, Mingsheng Fu, Liwei Huang, Naizhuo Zeng, Hong Qu
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.15094v1](http://arxiv.org/abs/2612.15094v1)
- **PDF:** [https://arxiv.org/pdf/2612.15094v1](https://arxiv.org/pdf/2612.15094v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL). However, PS couples different agent-wise optimization processes by forcing heterogeneous gradients to update the same parameters, which can induce conflicting optimization interference and suboptimal learning. In this paper, we analyze gradient conflicts in MARL and reveal key structural patterns: conflicts are localized across layers and tensors, conflict-prone regions dynamically change during training, and full-network aggregation can obscure fine-grained interference. Motivated by these observations, we propose AL-GCM-MARL, a general structure-aware gradient conflict mitigation framework that exploits conflict structures through adaptive layer localization and tensor-level conflict resolution. The framework is compatible with different conflict resolution operators, and applicable to both value-decomposition and policy-gradient MARL methods. Extensive experiments demonstrate that AL-GCM-MARL consistently improves cooperative performance across diverse MARL backbones, while preserving PS parameter efficiency without additional agent-specific parameters.

</details>


### 162. DiscoAgent: LLM-Based Agents That Discover Context to Operationalize Theory in Trace-Based Learning Analytics

- **Authors:** Dominik Glandorf, Seyed Parsa Neshaei, Fares Fawzi, Ekaterina Shved, Fatma-Betül Güres, Harvey Ngoe Kolle, Lennox Victor Ruffiner, Manuela Pineros-Rodriguez, Paola Mejia-Domenzain, Michael Hielscher, Doreen Prasse, Mrinmaya Sachan, Tanja Käser
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14896v1](http://arxiv.org/abs/2612.14896v1)
- **PDF:** [https://arxiv.org/pdf/2612.14896v1](https://arxiv.org/pdf/2612.14896v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Trace-based learning analytics relies on indicators that operationalize theoretical constructs within a specific learning context. Developing such context-sensitive operationalizations requires substantial expert effort, limiting their scalability. We introduce DiscoAgent, an LLM-based agentic framework for contextualizing and operationalizing theoretical constructs from trace data. DiscoAgent first builds an understanding of a learning environment by interacting with its user interface and analyzing learner traces, then specifies and implements trace-based indicators for the theoretical constructs. We evaluate DiscoAgent across six diverse learning contexts, assessing context understanding and indicator variability, predictive value, construct relevance, and evidence fidelity. We also interview ten experts about their perceptions of DiscoAgent and preferences for human--AI collaboration. We find that DiscoAgent answers 92.6% of questions about learning contexts correctly. Experts judge 86% of generated indicators as related to their intended constructs, while also identifying substantial evidence-fidelity concerns. They particularly value DiscoAgent for indicator implementation and ideation, while preferring high-level, evidence-linked transparency and iterative control. Overall, our findings demonstrate the potential of agentic AI to support context-sensitive operationalization of theory from trace data while retaining expert involvement in establishing high-quality indicators.

</details>


### 163. ACES: Adaptive Cooperative Coevolution via Search Decomposition for Multi-Agent Reinforcement Learning

- **Authors:** Haoxu Wang, Ming-Chu Yang, Feng-Feng Wei, Yingjie Wang, Wei-Neng Chen
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14874v1](http://arxiv.org/abs/2612.14874v1)
- **PDF:** [https://arxiv.org/pdf/2612.14874v1](https://arxiv.org/pdf/2612.14874v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Integrating multi-agent reinforcement learning (MARL) with evolutionary algorithms (EAs) offers a promising approach to cooperative policy optimization. However, existing methods maintain a fixed full-team search scope throughout training, failing to leverage the value estimates from MARL to organize evolutionary search and overlooking nonuniform coupling among agent policies. This fixed setup entangles weakly coupled policies in redundant joint optimization, exacerbating evolutionary search inefficiency in the high-dimensional joint policy space. Meanwhile, coupling-unaware evolutionary updates under such a paradigm can disrupt established coordination among strongly coupled policies, hindering EAs from generating high-quality policies for MARL training. To address these issues, we propose Adaptive Cooperative Coevolution via Search Decomposition (ACES). By estimating dynamic search coupling among agent policies from the centralized critic, ACES adaptively decomposes full-team evolutionary search into coupling-aligned group-level subproblems, enabling more effective search in the high-dimensional joint policy space. Building on this decomposition, ACES casts each resulting group as the unit of cooperative coevolution, jointly evolving strongly coupled policies as coordinated units to support the preservation and refinement of their coordination and generate higher-quality policies for MARL training. Experiments on challenging continuous and discrete tasks demonstrate that ACES consistently improves multiple MARL backbones and outperforms state-of-the-art MARL and hybrid MARL-EA baselines.

</details>


### 164. From Trajectories to Skills: Temporal Skill Reuse for Efficient Exploration in Cooperative MARL

- **Authors:** Kangze He, Yuanjun Li, Zhihao Chen, Mingchao Zhang, Kun Hu, Dapeng Li, Lingming Zeng, Bin Zhang, Zhiwei Xu, Zhumin Chen
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14873v1](http://arxiv.org/abs/2612.14873v1)
- **PDF:** [https://arxiv.org/pdf/2612.14873v1](https://arxiv.org/pdf/2612.14873v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Effective coordination in cooperative multi-agent reinforcement learning (MARL) often depends on temporally extended behaviors, yet conventional exploration operates at single-step joint actions and fails to explicitly reuse valuable multi-step sequences. In this paper, we propose Temporal Skill Reuse (TSR), a training-time framework that dynamically extracts high-value joint-action fragments from online trajectories and reuses them as temporal skills to guide exploration. Unlike hierarchical methods, TSR introduces no separate high-level policy and preserves decentralized execution. Specifically, TSR trains an auxiliary multi-particle state-value network with a maximum mean discrepancy (MMD) objective to evaluate candidate fragments via a position-aware optimistic scoring heuristic, retaining the top-scoring fragments in a compact skill library. During training, stored skills are retrieved through relative state-feature similarity and fragment quality, and initiated according to an interest-weighted reuse probability that gradually anneals over training. TSR therefore provides temporary exploration guidance while leaving the backbone learner and evaluation policy unchanged. Experiments on multiple MARL scenarios show that TSR-enhanced algorithms improve sample efficiency and achieve competitive or superior performance against strong baselines.

</details>


### 165. AgentApp: Bridging Personalized and Collective Patterns for Mobile App Usage Prediction via Collaborative LLM Agents

- **Authors:** Bo Liu, Tong Li, Miao Xiao, Lik-Hang Lee, Ning Yang, Zhu Xiao, Zhuo Tang
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14827v1](http://arxiv.org/abs/2612.14827v1)
- **PDF:** [https://arxiv.org/pdf/2612.14827v1](https://arxiv.org/pdf/2612.14827v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Mobile applications serve as essential gateways to daily services, making accurate usage prediction critical for enhancing service quality and responsiveness. In this paper, we propose AgentApp, a center-user multi-agent framework that bridges personalized and collective patterns via adaptive collaboration. Specifically, AgentApp employs a collective pattern builder on the cloud center-side to construct a behavioral knowledge base and retrieve shared usage patterns. On the local user-side, a personalized pattern profiler maintains long- and short-term memories of individual habits and intent, an app usage predictor performs context-aware reasoning by adaptively integrating collective and personalized insights, and an adaptive collaboration reflector refines the knowledge base and personalized memories while optimizing agent coordination. Evaluated on two real-world datasets, AgentApp consistently outperforms state-of-the-art baselines, with an average ACC@1 improvement of over 11\%. Further analyses demonstrate robustness and transferability, confirming that the collective knowledge base is both scalable and reusable.

</details>


### 166. Governing AI Agent Swarms via Cost-Aware Multi-Task Peer Prediction

- **Authors:** Leon Witt, Lucy Klinger
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14735v1](http://arxiv.org/abs/2612.14735v1)
- **PDF:** [https://arxiv.org/pdf/2612.14735v1](https://arxiv.org/pdf/2612.14735v1)
- **Categories:** cs.LG, cs.AI, cs.GT


> Summary unavailable.


<details>
<summary>Abstract</summary>

Governing large AI swarms requires rewarding useful computation without verifying every answer. Multi-task peer prediction offers a route by paying agents from relationships among answers across tasks. To our knowledge, we provide the first empirical study of controllers choosing provider-supplied LLM reasoning settings under these payments. We model a game where utility is reward times peer score minus token cost and evaluate six models. A five-run online comparison finds no clear accuracy advantage over raw-agreement or flat payments. In a symmetric signal model, large rewards sustain maximum-effort equilibria in which agents systematically merge distinct answers.

</details>


### 167. Olympus: A Modular Framework for Training Deployment-Ready Reinforcement Learning-Based Congestion Control

- **Authors:** Mihai Mazilu, James Knowles, George Parisis
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14711v1](http://arxiv.org/abs/2612.14711v1)
- **PDF:** [https://arxiv.org/pdf/2612.14711v1](https://arxiv.org/pdf/2612.14711v1)
- **Categories:** cs.LG, cs.NI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Reinforcement learning-based congestion control has attracted sustained attention as a promising approach to adapting sending behaviour to diverse and changing network conditions. However, existing schemes are often embedded in bespoke training and deployment pipelines, making them difficult to extend and their experimental evaluations difficult to reproduce or compare. We present Olympus, a modular framework that separates the environment, state representation, action space, reward function, and learner into interchangeable components. Olympus supports single-agent and multi-agent training, parallel experience collection, simulated and real transport stacks, including controlled emulation, under a common orchestration model. It also decouples policy execution from the traffic generator used during training, allowing learnt schemes to operate with unchanged client and server applications. Using Olympus, we implemented and successfully reproduced the behaviour of single-agent (Orca) and multi-agent (Astraea) schemes. To demonstrate Olympus' extendability, we also implemented a model based DreamerV3-based scheme, further demonstrating Olympus' flexibility and fidelity using heterogeneous experience mixing, continuous simulation-to-emulation refinement, continual adaptation after deployment, and evaluation with off-the-shelf video-streaming and file-transfer applications.

</details>


### 168. From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era

- **Authors:** Yuanchun Zhou, Hengshu Zhu, Hao Wang, Qingqing Long
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14701v1](http://arxiv.org/abs/2612.14701v1)
- **PDF:** [https://arxiv.org/pdf/2612.14701v1](https://arxiv.org/pdf/2612.14701v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Next-generation artificial intelligence (AI) is evolving from LLM-based applications toward agentic AI systems with autonomous perception, planning, decision-making, and execution capabilities. Meanwhile, the service of scientific data sharing is shifting from "whether scientists can find and access data" to "whether they can use those data effectively to make new scientific discoveries". Based on this background, the concept of AI-ready scientific data has emerged, aiming to address the key question of how AI models can use scientific data. In the agentic AI era, AI for Science (AI4S) applications further require scientific data to be autonomously discovered, understood, evaluated and traced by AI agents. This paper proposes the new concept of agent-ready scientific data and develops the PACT principles as its basic requirements. It further puts forward a new agent-ready scientific data sharing service design based on scientific data skills. Finally, this paper suggests that China should promote the formulation of standards for scientific data skills and the development of a corresponding global sharing platform, so as to build the scientific data infrastructure and governance system for open science in the agentic AI era.

</details>


### 169. Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents

- **Authors:** Qixuan Sun, Yue Que, Bowei He, Li Yifei, Wenchang Situ, Dihang Yang, Qinglong Yang, Jin Guo, Chen Ma
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14626v1](http://arxiv.org/abs/2612.14626v1)
- **PDF:** [https://arxiv.org/pdf/2612.14626v1](https://arxiv.org/pdf/2612.14626v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Long-term memory is essential for agents operating across extended interactions. Recent systems increasingly implement this capability through elaborate architectures, including graphs, hierarchies, operating-system abstractions, and multi-agent controllers. However, many still construct memory by extracting atomic records from individual turns or overlapping windows and reconnecting them afterward. This atomize-then-reconnect workflow creates two problems. First, reliable extraction often requires surrounding dialogue, so the same context is repeatedly supplied across generative writes, increasing construction cost. Second, separately writing facts extracted from the same local event within a complex memory architecture can scatter atomic evidence across different memories, discarding natural temporal locality without ensuring accurate reconnection. To jointly address both problems, we introduce Multi-Granular Tree Memory (MGTM), a simple two-level architecture built around temporal locality. MGTM partitions the interaction stream into disjoint adjacent write units. Each unit is processed once to produce a parent summary and its atomic child facts. At query time, a summary hit contributes all child facts to the candidate pool, while dense and BM25 retrieval supplies cross-unit evidence. This design reduces write cost while exploiting temporal locality. Across three benchmarks spanning textual and visual memory, MGTM achieves leading LLM-judge scores using at most 22.3% of the write-stage generative tokens of many comparably accurate memory baselines, showing that efficient long-term memory need not require complex global structures.

</details>


### 170. Automated Diagnosis and Repair of Failing Tests in Continuous Integration: A Production System

- **Authors:** Moshe Atlow, Benjamin Gruenbaum, Or Itzahary, Chemi Atlow, Assaf Natanzon
- **Published:** 2026-12-09
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2612.14604v1](http://arxiv.org/abs/2612.14604v1)
- **PDF:** [https://arxiv.org/pdf/2612.14604v1](https://arxiv.org/pdf/2612.14604v1)
- **Categories:** cs.SE, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Coding agents built on large language models (LLMs) propose fixes for failing tests. Industrial reports count merged fixes. For an intermittent test, one pass after a fix is weak evidence. We present a system that diagnoses and repairs failing end-to-end tests in production continuous integration (CI). An LLM agent diagnoses each failure and states its confidence. A commercial coding agent checks each confident diagnosis and opens a pull request for review. A statistical rule confirms a merged fix once the test passes enough later runs without its original error. The system tried to repair 441 distinct failures, each one test failing with one error. Engineers merged 186 of its 280 pull requests, which addressed 220 distinct failures in the monitored pipeline. Of the merged pull requests, 76 changed product code. The rule confirmed 154 fixes, 18 failed again, and 48 still need more runs. For the fixes whose test ran at least 100 more times, the original error returned within these runs for 3.0%. The median share of runs that the test did not pass fell from 5.8% before the merge to 1.6% after. Diagnosis cost 3.30 USD per run, and repair 20.96 USD per merged pull request.

</details>



## Biorxiv (3 papers)


### 1. Distinct encoding of social competition by nucleus accumbens and prefrontal cortical dopamine signals

- **Authors:** Li, A., Johnson, A., Jimenez, N., Ye, C., Cum, M., Smith, S., Illescas-Huerta, E., Ponder, M. M., Dehaut, S. R., Setlow, B., Saxena, S., Padilla-Coreano, N.
- **Published:** 2026-12-12
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.10.772647](https://doi.org/10.64898/2026.12.10.772647)

- **Categories:** neuroscience


> Summary unavailable.


<details>
<summary>Abstract</summary>

When resources are limited, social animals must interpret social contexts to decide whether to compete for food. In rodents, dominance and competitive behaviors are associated with higher dopamine (DA) concentrations in the nucleus accumbens core (NAcC) and medial prefrontal cortex (mPFC). How these DA dynamics shift in real time during competitive interactions has remained unclear. We recorded DA with the fluorescent sensor dLight in either NAcC or mPFC of male mice during passive social interactions and a competition task in which cagemates competed for a tone-cued reward. During passive interactions mPFC signaled saliency, while NAcC DA increased with novel or highly familiar partners. To test whether DA signals follow reward prediction error (RPE) models, we built a multi-agent reinforcement learning model. Actor-critic agents competed for cued rewards, and the critic evaluated reward outcome and past actions. In vivo NAcC DA matched in silico RPEs on winning trials but not on losing trials. Losing agents produced negative RPEs, while NAcC DA increased, especially on high-competition losses. NAcC DA also increased with competition intensity, was modulated by the previous trial, and predicted current-trial outcomes. In contrast, mPFC DA increased on wins, did not change with competition intensity, and predicted outcomes for both the current and next trials. These results suggest that while NAcC and mPFC DA both signal social novelty and contribute to reward competition, DA timing and function differ between mesocortical (tonic, contextual signals) and mesolimbic DA (phasic learning and motivational signals).

</details>


### 2. PerturbNMF: Scalable inference, analysis, and annotation of gene programs from Perturb-seq experiments

- **Authors:** Mo, Y. A., Pushkarev, O., Fan, X., Nguyen, T. C., Gupta, R., Zeng, T., Guckelberger, P., Kang, H. Y., Klie, A., Everitt, A., He, S., Schnitzler, G. R., McGinnis, C. S., Amgalan, D., Brand, K., Sheth, M. U., Gschwind, A. R., Matthys Rubio, O., Red-Horse, K., Satpathy, A. T., Carter, H., Rodriques, S. G., Gupta, R. M., Engreitz, J. M.
- **Published:** 2026-12-10
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.09.772704](https://doi.org/10.64898/2026.12.09.772704)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent advances in CRISPR-based approaches such as Perturb-seq have made it possible to systematically perturb candidate disease genes and identify gene programs -- transcriptional signatures downstream of perturbations that can help to reveal biological pathways, annotate understudied genes, and discover disease mechanisms. However, we still lack consistent and scalable computational approaches to infer gene programs, identify their regulators, and annotate their functions. To address these challenges, we present PerturbNMF, a scalable workflow to infer, evaluate, and interpret gene programs from Perturb-seq data. To infer gene programs, PerturbNMF takes Perturb-seq expression data as input and applies GPU-accelerated consensus non-negative matrix factorization (cNMF). To evaluate gene programs, PerturbNMF assesses both statistical and biological coherence to select hyperparameters and implements a suite of rigorous statistical tests to identify perturbed genes that regulate each program. To interpret gene programs, PerturbNMF implements enrichment tests and agentic AI tools to map program genes and their regulators onto known biological pathways and prioritize novel findings. Using PerturbNMF, we reproduced the original findings from a coronary artery disease dataset in days rather than months and, together with an AI co-scientist, prioritized NFIB as a novel candidate regulator of extracellular matrix genes in endothelial cells. PerturbNMF is already in use in the Impact of Genomic Variation on Function (IGVF) and Molecular Phenotypes of Null Alleles in Cells (MorPhiC) consortia, where it pairs scalable computational inference with domain knowledge to accelerate biological discovery from Perturb-seq data.

</details>


### 3. Improved global accuracy in RNA structure prediction with Nucleo

- **Authors:** Joshi, C. K., Porebski, P. J., Lee, Y., Zouinkhi, M., Anand, R., Gao, S. M., Yu, Z., Wu, V., Viel, T., Tsang, A., Toor, N., Spellmon, N., Saalfeld, S., Rudolfs, B., Rodriguez, C., Preibisch, S., Munley, C., Meissner, G. W., Mancino, A., Kucukbenli, E., Kladwang, W., Innerberger, M., Huang, G., Hingey, J., He, S., Haack, D., Fauber, B., Didi, K., Dallago, C., Das, R.
- **Published:** 2026-12-08
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.12.07.771142](https://doi.org/10.64898/2026.12.07.771142)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Accurately predicting the three-dimensional structure of RNA molecules remains a grand challenge despite the parallel deep learning revolution in protein structure prediction. Here we present Nucleo, a co-folding model for RNA and its complexes that builds on AlphaFold 3 and its open-weights reproduction Protenix, with design decisions tailored to RNA: RNA-specific sequence alignments and templates, new modules for conditioning on 3D templates, contact constraints and chemical reactivity, and self-distillation from over 800,000 predicted RNA structures, which expand scarce PDB training data nearly 150-fold. Nucleo substantially improves global accuracy over AlphaFold 3 and Protenix on a benchmark of 60 challenging RNA structures. Performance is boosted by an Agentic Folding workflow in which an AI agent researches the literature on a target, curates Nucleo's inputs and selects among its predictions. In the blind CASP17 assessment, Nucleo ranked first among all groups by CASP's Z-score method. In prospective tests on zero-shot ranking designed RNA pseudoknots and polymerase ribozymes, Nucleo exceeds RibonanzaNet and Protenix at identifying top designs. Together, these results bring the global accuracy of automated RNA structure prediction to a level where it may serve as a useful tool for non-expert biologists and as an oracle for RNA design.

</details>



## Medrxiv (2 papers)


### 1. MERIT: Multi-agent EHR-grounded Risk Identification and Tailored Care for Early Cognitive Decline in Primary Care

- **Authors:** Du, X., Lyu, Z., Libre, M. A., Reynolds, M. J., Rodriguez, D. M., Liu, Z. E., Lian, B. Q., Zhou, L.
- **Published:** 2026-12-12
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.11.02.26367125](https://doi.org/10.64898/2026.11.02.26367125)

- **Categories:** neurology


> Summary unavailable.


<details>
<summary>Abstract</summary>

Background: Dementia is frequently underdiagnosed in primary care, with fewer than half of cases identified and only 8-20% detected at early stages. Our objective is to develop an Agentic AI-powered clinical decision support systems (CDSS) maintaining the patient's virtual cognitive status and provide physicians with ready-to-use summaries and next step suggestions. Methods: We developed MERIT (Multi-agent EHR-grounded Risk Identification and Tailored Care for Early Cognitive Decline in Primary Care) via participatory co-design with primary care provider. It dynamically summarizes the patient's cognitive status based on the patient's electronic health records (EHR) and conversation with the patient and provides clinical decision support based on it. Retrieval augmented generation (RAG) was employed by the system to retrieve dementia-related risk factors from multimodal EHR. Additionally, we used reflection Agentic AI design pattern to improve quality of AI Agent generated text. We used one PCP's patient data to optimize the system, then used patients from another four PCPs for testing. We mainly used expert manual evaluation based on 5-point Likert-Scales. For readability of patient summary and personalized education material, besides manual evaluation, we also employed widely used Flesch Reading Ease and Flesch We-Kincaid Grade Level. Results: MERIT has four modulars: 1) conversation agentic AI; 2) cognitive status maintainer; 3) personalized education provider; and 4) provider-facing agentic AI. Our evaluation focused on how MERIT can improve the PCP's efficiency. The evaluation on the testing data demonstrates good performance. On a 5-point Likert scale, in the test set, patient virtual cognitive status summaries received average scores of 4.0 (SD 0.74) for correctness, 4.2 (SD 0.59) for completeness, 4.3 (SD 0.59) for readability, and 4.1 (SD 0.71) for clinical usefulness; clinical decision support received 3.9 (SD 0.87) for correctness, 4.3 (SD 0.66) for completeness, and 4.3 (SD 0.64) for adoptability; and the personalized education material received average ratings of 4.3 (SD 0.62) for completeness, 4.5 (SD 0.60) for readability, 4.3 (SD 0.78) for usefulness, and 4.4 (SD 0.49) for empathy. Automated readability assessment showed that patient summaries had a mean Flesch Reading Ease (FRE) score of 18.3 (SD 4.9) and a Flesch-Kincaid Grade Level (FKGL) of 13.7 (SD 0.7), consistent with college-level text, whereas personalized patient education had an FRE score of 50.1 (SD 7.1) and a FKGL of 11.7 (SD 1.5), which is high-school student understandable text. Conclusion: Our developed multi-agent system MERIT can dynamically update the patient's health and cognitive status, and provide the PCP with ready-to-use cognitive summaries and decision support with high correctness, completeness, and adoptability. By integrating our CDSS into Epic in the near future, our developed system will benefit older adults with cognitive decline and slow down the progression.

</details>


### 2. VERITUM: An agentic workflow for complete, reproducible, and citation-verified evidence reports on tumor variants

- **Authors:** Nayak, A., Georgakopoulos-Soares, I.
- **Published:** 2026-12-08
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.12.06.26369774](https://doi.org/10.64898/2026.12.06.26369774)

- **Categories:** genetic and genomic medicine


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) are increasingly used to write evidence reports for somatic mutations in cancer, but such reports can miss curated evidence, misstate what they cite, and change from run to run. We present VERITUM (Verified Evidence Reports for Interpreting TUMor Variants), an agentic workflow in which deterministic code queries pinned public sources in a fixed order and records each finding as a typed evidence line citing a logged tool call or a verified quote. An LLM then writes a summary that cites those evidence records, deterministic code performs rule-based validation, and finally a second LLM call verifies every sentence before release. On a held-out test set of 310 TCGA and PCAWG variants, each run three times, VERITUMs evidence covered 99.2% of code-retrievable reference records and was identical in every run. In VERITUM, 97.9% of summary sentences were supported by their cited evidence, compared with 88.2% for a single tool-using agent and 75.8% for a multi-agent team comprising five specialists and a writer. Both baselines had access to the same tools but independently selected tool calls and generated their own evidence records. VERITUM caught every same-cancer resistance item. Its reports also included AlphaGenome scores for noncoding variants, which neither agent produced although both had the tool. Component swaps traced the teams lower support to the evidence its agents wrote. VERITUM cost $0.019 per variant, compared with $0.024 for the single agent and $0.094 for the multi-agent team.

</details>






---
*Generated by [agentpaper_reporter](https://github.com/your-repo/agentpaper_reporter)*