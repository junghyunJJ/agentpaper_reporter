# Weekly AI Agent Paper Report

**Generated:** 2026-11-30 22:24
**Period:** 2026-11-23 to 2026-11-29

## Summary

- **Total papers fetched:** 830
- **Papers matching keywords:** 185
- **Search keywords:** agentic AI, multi-agent system, multi-agent, AI agent, autonomous agent, LLM agent, agent framework, tool-use, function calling, agent orchestration, agent collaboration, reasoning agent

---


## Week-over-Week Comparison

| Metric | This Week | Last Week (2026-11-23) | Change |
|--------|-----------|-----------|--------|
| Total matched | 185 | 176 | +9 |
| arxiv | 180 | 170 | +10 |
| biorxiv | 4 | 4 | +0 |
| medrxiv | 1 | 2 | -1 |

### Notable Trends

Comparison summary unavailable.

---



## Biomedical Highlights (5 papers)

Papers from bioRxiv and medRxiv relevant to agentic AI in biomedicine.


Biomedical summary unavailable.



### 1. PhyloRender: an interactive and agent-ready package for reproducible phylogenetic visualization

- **Authors:** He, J., Chen, J., He, Z., Xiao, J., Xie, L.
- **Published:** 2026-11-28
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.25.769218](https://doi.org/10.64898/2026.11.25.769218)

- **Categories:** evolutionary biology


> Summary unavailable.


<details>
<summary>Abstract</summary>

Publication-quality phylogenetic figures are central to evolutionary biology and phylogenomics. Scientific workflows are now entering the AI agent era, where AI agents already automate many routine analytical and plotting tasks. Preparing phylogenetic figures, however, still requires heavy manual work due to three bottlenecks. First, existing tree viewers and plotting packages were not built for AI agents and lack both a Model Context Protocol (MCP) server and a domain agent skill for structured, verifiable editing. Second, the standard figures of a phylogenomic paper (multi-support phylograms, fossil-calibrated chronograms, cytonuclear tanglegrams, and gene-tree cloudograms with discordance pies) cannot be made in one program, forcing files across a dozen separate tools. Third, raw plots suffer from a "last-mile" problem: support values overlap short branches, while clade grouping, nested labels, branch coloring, and geologic backgrounds take hours of manual cleanup in vector editors. We present PhyloRender, an open-source package that addresses all three bottlenecks by combining a browser workbench, a built-in MCP server, and a domain Agent Skill on one rendering engine across all four figure types. It places crowded node labels with leader lines, thickens full-support branches, aligns multi-tier clade brackets, draws International Commission on Stratigraphy (ICS) timescales, and splits tall trees into two panels without altering input topologies, branch lengths, supports, ages, or taxon names. Demonstrated on published Sapindaceae phylogenomic datasets (up to 176 taxa and 86 gene trees), PhyloRender generated publication-ready figures across all four modes with zero label overlaps (https://github.com/Jhe1004/PhyloRender).

</details>


### 2. An AI agent guides a pipeline for selective protein interaction inhibitors from discovery across targets to preclinical evaluation

- **Authors:** Abdel-Rahman, S., Gabr, M.
- **Published:** 2026-11-24
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.23.768516](https://doi.org/10.64898/2026.11.23.768516)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

A protein can engage multiple partners, making it challenging to disrupt disease-associated interactions while preserving others. We developed Bivexia, an AI agent that guides a multistage pipeline from discovery and de novo design through preclinical evaluation. Its decision rules are fixed in advance, and each prospective selection by the agent is cryptographically committed before testing. The objective is to discover small molecules that disrupt specified interactions of a target protein while preserving others. A compound advanced by Bivexia bound LAG-3 with nanomolar affinity and disrupted its interactions with tau and amyloid-{beta} while preserving binding to MHC class II and FGL1. It reduced tau and amyloid-{beta} burden in independent cohorts across two mouse models. The same rules gave three of nine hits on PrP and two of nine on LRP1, none in random controls. Our findings establish a framework for AI agents to pursue defined interaction selectivity across targets.

</details>


### 3. EM-Claw: An Experience-Grounded Language-Model Agent for Auto Cryo-EM Single-Particle Analysis

- **Authors:** Shan, H., Li, J., Xing, Z., Yuan, Q., Wang, K., Xu, S., Liu, H., Zhao, L., Xu, E. H.
- **Published:** 2026-11-24
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.23.768522](https://doi.org/10.64898/2026.11.23.768522)

- **Categories:** biophysics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Single-particle cryo-electron microscopy (cryo-EM) processing remains strongly dependent on expert judgement because difficult specimens often require dataset-specific strategies that cannot be captured by a fixed pipeline. Here we present EM-Claw, an experience-grounded multi-agent system for adaptive cryo-EM single-particle analysis. Rather than following a predefined workflow, EM-Claw retrieves processing precedents from previously solved datasets, consults external guidance, proposes and independently evaluates alternative strategies, executes CryoSPARC or RELION jobs, and revises the processing route according to quantitative and visual evidence. Human expertise can be introduced at any stage through natural-language instructions, while successful decisions and processing trajectories are retained as reusable experience. We evaluated EM-Claw on both publicly available cryo-EM datasets and experimental datasets collected in our laboratory, spanning soluble proteins, membrane proteins, GPCR complexes and small transporter monomers. Across these cases, EM-Claw adapted its processing strategies to specimen-specific challenges, including compositional heterogeneity, complex flexibility, preferred orientation and weak particle features. It produced reconstructions at higher resolution than previously published results (0.1~1.3 angstroms improvement) or solved structures that are now being prepared for publication, with no or little human intervention, thereby substantially reducing the time, effort and field experience required for human decision-making.

</details>


### 4. ModFormer: A unified structure-aware model of transcriptome-wide A-to-I RNA editing

- **Authors:** Slater, C., Nassar, E., Dreesen Bonet, N., Yuan, B., Lee, J. H., Domovic, D., Espinosa, L., Garbulowski, M., Daly, A., Vickovic, S.
- **Published:** 2026-11-24
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.23.768611](https://doi.org/10.64898/2026.11.23.768611)

- **Categories:** genomics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Adenosine-to-inosine (A-to-I) RNA editing can recode transcripts without permanently altering the genome. ADAR-catalyzed editing depends on both local sequence and RNA secondary structure, making it difficult to anticipate which sites will be edited or how mutations will change their activity. Moving from observing endogenous A-to-I editing to using it as a programmable molecular tool requires predicting how editing responds to sequence changes. Here, we present ModFormer, a model that integrates RNA sequence representations with predicted secondary structure to predict ADAR-mediated editing. Trained on human data, ModFormer predicts editing sites and rates across substrates and species unseen during training, recovers established sequence and pairing preferences, and anticipates experimentally measured responses to RNA mutations. These predictions prioritize responsive sites in mutational screens and guide an autonomous AI agent toward candidate RNA designs. ModFormer provides a framework for predicting how sequence changes reshape RNA editing and can be adapted to new substrates with limited experimental data.

</details>


### 5. What Does an Agent-Run Clinic Cost? Protocol for a Prospective Observational Study of the Compute Cost of Completed Work in a Clinical Agent Fleet

- **Authors:** Elalfy, O., Youssef, S., Davids, J.
- **Published:** 2026-11-23
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.11.19.26368538](https://doi.org/10.64898/2026.11.19.26368538)

- **Categories:** health informatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

BackgroundDecisions about deploying large language model (LLM) agents in health care require the cost of completed work in production. Published evidence reports benchmark accuracy, benchmark-level cost, and time or financial outcomes for ambient documentation, and list prices alone do not determine the cost of completed work. To our knowledge, no deployed clinical agent fleet has published a measurement method that ties compute cost, latency, failures and retries to completed work.

ObjectiveThis study aims to estimate the compute cost of completed work by the orchestrated clinical agents of a deployed LLM agent fleet over a 12-week window of production telemetry, using estimators, data-quality gates and an analysis plan fixed before any window data are extracted for the study.

MethodsThe setting is a private outpatient clinic in London, United Kingdom, where wai, a multi-agent system supporting clinic operations, is deployed. The population is every run of the 20 orchestrated clinical documentation and decision-support agents starting between September 21 and December 13, 2026. The run store writes 2 records for every run, a non-terminal record before the model call and a terminal record after it, and has no attempt counter or parent-run link. Estimators defined on that structure cover cost per resolved execution and per completed intention, retry and failed-intention shares of compute, error and failure rates, latency, cost per draft offered for clinician review and a latency-cost frontier, by agent, task class and acceptance stratum. Cost is recorded in GBP pence, converted from provider-returned US dollar cost at a fixed rate and rounded per model call. The plan fixes weekly aggregation, small-cell suppression, bootstrap intervals over weeks, 2 prespecified comparisons, 5 sensitivity analyses and 4 data-quality gates whose failure converts an estimate into a bound or an unmeasured stratum. Two staff-level measures proposed during planning were dropped. Revenue, pricing, margin and staffing inference are excluded.

ResultsThe measurement window opened on September 21, 2026, and closes on December 13, 2026, and telemetry is being recorded in routine operation. No window data had been extracted for this study at submission. Aggregate whole-table counts that include window records were extracted on November 19, 2026, for companion manuscripts and are disclosed. Extraction will begin no earlier than December 15, 2026, and the results are expected to be submitted for publication in 2027.

ConclusionsThe compute cost of completed clinical agent work can be specified as estimators over the run-level telemetry this deployment records, provided paired recording rows are separated from retries, missing terminal states are bounded and rounding of recorded cost is reported. This protocol fixes those estimators, and the reporting consequence of each known instrumentation defect, before extraction.

Trial RegistrationNone. The analysis plan will be registered on Open Science Framework Registries before any window data are extracted for this study.

International Registered Report Identifier (IRRID): DERR1-10.2196/ (to be assigned by the journal)

</details>


---



## Biorxiv (4 papers)


### 1. PhyloRender: an interactive and agent-ready package for reproducible phylogenetic visualization

- **Authors:** He, J., Chen, J., He, Z., Xiao, J., Xie, L.
- **Published:** 2026-11-28
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.25.769218](https://doi.org/10.64898/2026.11.25.769218)

- **Categories:** evolutionary biology


> Summary unavailable.


<details>
<summary>Abstract</summary>

Publication-quality phylogenetic figures are central to evolutionary biology and phylogenomics. Scientific workflows are now entering the AI agent era, where AI agents already automate many routine analytical and plotting tasks. Preparing phylogenetic figures, however, still requires heavy manual work due to three bottlenecks. First, existing tree viewers and plotting packages were not built for AI agents and lack both a Model Context Protocol (MCP) server and a domain agent skill for structured, verifiable editing. Second, the standard figures of a phylogenomic paper (multi-support phylograms, fossil-calibrated chronograms, cytonuclear tanglegrams, and gene-tree cloudograms with discordance pies) cannot be made in one program, forcing files across a dozen separate tools. Third, raw plots suffer from a "last-mile" problem: support values overlap short branches, while clade grouping, nested labels, branch coloring, and geologic backgrounds take hours of manual cleanup in vector editors. We present PhyloRender, an open-source package that addresses all three bottlenecks by combining a browser workbench, a built-in MCP server, and a domain Agent Skill on one rendering engine across all four figure types. It places crowded node labels with leader lines, thickens full-support branches, aligns multi-tier clade brackets, draws International Commission on Stratigraphy (ICS) timescales, and splits tall trees into two panels without altering input topologies, branch lengths, supports, ages, or taxon names. Demonstrated on published Sapindaceae phylogenomic datasets (up to 176 taxa and 86 gene trees), PhyloRender generated publication-ready figures across all four modes with zero label overlaps (https://github.com/Jhe1004/PhyloRender).

</details>


### 2. An AI agent guides a pipeline for selective protein interaction inhibitors from discovery across targets to preclinical evaluation

- **Authors:** Abdel-Rahman, S., Gabr, M.
- **Published:** 2026-11-24
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.23.768516](https://doi.org/10.64898/2026.11.23.768516)

- **Categories:** bioinformatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

A protein can engage multiple partners, making it challenging to disrupt disease-associated interactions while preserving others. We developed Bivexia, an AI agent that guides a multistage pipeline from discovery and de novo design through preclinical evaluation. Its decision rules are fixed in advance, and each prospective selection by the agent is cryptographically committed before testing. The objective is to discover small molecules that disrupt specified interactions of a target protein while preserving others. A compound advanced by Bivexia bound LAG-3 with nanomolar affinity and disrupted its interactions with tau and amyloid-{beta} while preserving binding to MHC class II and FGL1. It reduced tau and amyloid-{beta} burden in independent cohorts across two mouse models. The same rules gave three of nine hits on PrP and two of nine on LRP1, none in random controls. Our findings establish a framework for AI agents to pursue defined interaction selectivity across targets.

</details>


### 3. EM-Claw: An Experience-Grounded Language-Model Agent for Auto Cryo-EM Single-Particle Analysis

- **Authors:** Shan, H., Li, J., Xing, Z., Yuan, Q., Wang, K., Xu, S., Liu, H., Zhao, L., Xu, E. H.
- **Published:** 2026-11-24
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.23.768522](https://doi.org/10.64898/2026.11.23.768522)

- **Categories:** biophysics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Single-particle cryo-electron microscopy (cryo-EM) processing remains strongly dependent on expert judgement because difficult specimens often require dataset-specific strategies that cannot be captured by a fixed pipeline. Here we present EM-Claw, an experience-grounded multi-agent system for adaptive cryo-EM single-particle analysis. Rather than following a predefined workflow, EM-Claw retrieves processing precedents from previously solved datasets, consults external guidance, proposes and independently evaluates alternative strategies, executes CryoSPARC or RELION jobs, and revises the processing route according to quantitative and visual evidence. Human expertise can be introduced at any stage through natural-language instructions, while successful decisions and processing trajectories are retained as reusable experience. We evaluated EM-Claw on both publicly available cryo-EM datasets and experimental datasets collected in our laboratory, spanning soluble proteins, membrane proteins, GPCR complexes and small transporter monomers. Across these cases, EM-Claw adapted its processing strategies to specimen-specific challenges, including compositional heterogeneity, complex flexibility, preferred orientation and weak particle features. It produced reconstructions at higher resolution than previously published results (0.1~1.3 angstroms improvement) or solved structures that are now being prepared for publication, with no or little human intervention, thereby substantially reducing the time, effort and field experience required for human decision-making.

</details>


### 4. ModFormer: A unified structure-aware model of transcriptome-wide A-to-I RNA editing

- **Authors:** Slater, C., Nassar, E., Dreesen Bonet, N., Yuan, B., Lee, J. H., Domovic, D., Espinosa, L., Garbulowski, M., Daly, A., Vickovic, S.
- **Published:** 2026-11-24
- **Source:** biorxiv
- **URL:** [https://doi.org/10.64898/2026.11.23.768611](https://doi.org/10.64898/2026.11.23.768611)

- **Categories:** genomics


> Summary unavailable.


<details>
<summary>Abstract</summary>

Adenosine-to-inosine (A-to-I) RNA editing can recode transcripts without permanently altering the genome. ADAR-catalyzed editing depends on both local sequence and RNA secondary structure, making it difficult to anticipate which sites will be edited or how mutations will change their activity. Moving from observing endogenous A-to-I editing to using it as a programmable molecular tool requires predicting how editing responds to sequence changes. Here, we present ModFormer, a model that integrates RNA sequence representations with predicted secondary structure to predict ADAR-mediated editing. Trained on human data, ModFormer predicts editing sites and rates across substrates and species unseen during training, recovers established sequence and pairing preferences, and anticipates experimentally measured responses to RNA mutations. These predictions prioritize responsive sites in mutational screens and guide an autonomous AI agent toward candidate RNA designs. ModFormer provides a framework for predicting how sequence changes reshape RNA editing and can be adapted to new substrates with limited experimental data.

</details>



## Arxiv (180 papers)


### 1. MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses

- **Authors:** Sohee Yang, Selcuk Gun, Nora Kassner, Rafael Mosquera-Gómez, Minsuk Chang, Yennie Jun, Yuan Shangguan, Julie Liu, Idan Heimlich Shtacher, Michele Bevilacqua, Yang Song, Abhijit Rao, Sun Jae Lee, Eric Zhu, Chenmei Li, Palak Jain, Abhirut Gupta, Jifan Zhu, Shashi Narayan, Stephan Lee, Prateek Kolhar, Anirudha Rayasam, Xiaowei Li, Kurt Bollacker, Peter Mattson, Mor Geva, Max Bartolo, Sebastian Riedel
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37957v1](http://arxiv.org/abs/2611.37957v1)
- **PDF:** [https://arxiv.org/pdf/2611.37957v1](https://arxiv.org/pdf/2611.37957v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

As agents improve, users delegate increasingly complex tasks involving sequences of tool calls across multiple services. These requests are often incomplete or constrained, requiring agents to ask for clarification or follow instructions that change how they ordinarily use tools and communicate. Moreover, users often make requests through end-user harnesses, such as Hermes and OpenClaw, which change how models act. Therefore, a tool-use benchmark for such tasks must use realistic service interfaces, support multi-turn user interaction, assess instruction-based behavioral steering, and compare models across harnesses. Trustworthy evaluation also requires distinguishing agent failures from errors introduced by the infrastructure, harness integrations, user simulators, or verifiers. We present MultiVerse, a benchmark for cross-service delegation that simulates 35 real-world services with 809 tools in a self-contained sandbox. Its tasks include behavioral instructions and multi-turn settings that test whether agents seek missing information from a reticent user simulator. We compare nine proprietary and three open-weight models on the same tasks under one bare harness (a simple loop) and four end-user harnesses. The strongest model-harness pair achieves a mean success rate of 70.0%, compared with 52.4% with an open-weight model. Instruction-following weaknesses differ across constraints and models. Agents struggle to obtain user-held information: in the multi-turn setting, 29.5% of attempts end without the agent consulting the user for information needed to solve the task. No harness is consistently best. On average, end-user harnesses perform nearly identically to the bare harness, despite large gains and losses for particular model-harness-setting combinations. MultiVerse enables the community to reliably test agent improvements in the various aspects that matter in real-world tool use.

</details>


### 2. Bench the Weights: Can AI Agents Debug Neural Networks?

- **Authors:** Robin Faro, Antonio Lopardo, Andrea Miele, Aurelien Lucchi, Ilija Bogunovic
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37936v1](http://arxiv.org/abs/2611.37936v1)
- **PDF:** [https://arxiv.org/pdf/2611.37936v1](https://arxiv.org/pdf/2611.37936v1)
- **Categories:** cs.LG, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Weight-space programming, the ability to read a network's weights and edit them directly without gradients, is an emerging capability of coding agents. We introduce Bench the Weights, a benchmark that tests whether AI agents can debug neural networks in weight space. Each of its 42 problems is a public pretrained network, from seven domains and with up to 230 million parameters, in which a bug-injection agent has placed two or three targeted bugs. The bugs touch at most 3% of the weights, are hard to spot, resist simple workarounds and can be reversed exactly. A solver agent receives the modified network with 25 minutes and 50 forward passes on a CPU, no gradients and no indication that anything has been changed, and we score the share of the lost performance it recovers on a hidden test split. Across 19 frontier models running in their providers' harnesses, the best agent, GPT-6.2 Astra in Codex, recovers 80% on average and solves 30 to 31 of the 42 problems, with at least 75% recovery, while most models recover between 10% and 38%. Trajectory analysis shows that agents usually locate the bugs but often undo correct edits that do not yet improve the score. Performance increases with more time, from 25% to 83% for Gemini 4 Neon at two hours, and has improved quickly across model releases.

</details>


### 3. A Proactive Longitudinal Clinical Agent for ICU Monitoring

- **Authors:** Qian Yang, Pengcheng Qiu, Qiaoyu Zheng, Kai Wang, Shanhua Tang, Yue Qiu, Weidi Xie, Ya Zhang, Chaoyi Wu
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37906v1](http://arxiv.org/abs/2611.37906v1)
- **PDF:** [https://arxiv.org/pdf/2611.37906v1](https://arxiv.org/pdf/2611.37906v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and patient-specific adaptability, generating redundant alerts and still burdening clinicians with repeated review. We developed ICUGuardian, a longitudinal clinical agentic assistant powered by large-language models. It is a multi-agent system with chronological clinical memory that coordinates ICU-specific tools and draws on clinical guidelines to support proactive monitoring and free-text interaction with clinicians. In time-gated replay evaluation with 317.5 patient-days (7,742 hourly decision points) from MIMIC-IV, eICU-CRD and NWICU, ICUGuardian achieved the highest F1 for intervention anticipation and deterioration detection among rule-based, machine-learning and five single-agent LLM baselines. Compared with the GPT-5.5 single-agent baseline with basic memory support, Qwen3.5-based ICUGuardian increased intervention recall from 54.1% to 78.7% with 43.9% fewer alerts and reduced question-answering hard failures from 16.9% to 7.6%, alongside consistent improvements over the same-backbone Qwen3.5 baseline. In source-blinded manual review, ICU physicians judged 82.6% of alert times appropriate, typically hours before treatment, and in interactive use rated 93.7% of answers usable and 97.6% free of safety concerns. These results support language-model agents with persistent memory as clinician-supervised assistants for ICU monitoring.

</details>


### 4. ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory

- **Authors:** Kaili Wang, Ben Stoffelen, Alejandra Lopez de Aberasturi Gomez, Diederik M. Roijers, Ludovic Denoyer, Joyjit Kundu
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37679v1](http://arxiv.org/abs/2611.37679v1)
- **PDF:** [https://arxiv.org/pdf/2611.37679v1](https://arxiv.org/pdf/2611.37679v1)
- **Categories:** cs.AR, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Register-transfer level (RTL) code must be both functionally correct and physically efficient in timing, area, and energy, yet LLM-based RTL agents draft plausible designs without being able to certify correctness or reliably guide repair. We present ChipArc, an auditable multi-agent framework in which models propose RTL and diagnose failures while a deterministic controller verifies each candidate and promotes only strictly verified improvements, recording every decision for offline audit. A key design choice is a single verifier-gated global memory shared across concurrent agents: each stores a bounded record of an evaluated repair (hypothesis, change, and verifier-measured outcome), so agents reuse one another's verified experiences across tasks, while excluding current-task and hidden assets (e.g., golden references). Using Kimi K3, ChipArc solves 89 of 92 tasks in CVDP's non-commercial agentic code-generation subset at the lowest mean model cost per pass among the evaluated systems. On the 43 verifier-valid ChipBench Verilog-generation tasks, it solves a mean of 38 tasks, compared with 34 for ACE-RTL and 27 for MAGE. A controlled ablation shows the shared memory raises repair coverage by about 12%. Finally, we carry the same verifier-controlled discipline all the way to physical optimization of a GCD/RSA accelerator, reporting reductions in area, delay, and energy; a bounded formal gate also exposes a protocol bug that both the functional harness and a separate 24-test regression miss.

</details>


### 5. Know Your Role, Take Your Turn: Socially Grounded Multi-Party Dialogue Agents

- **Authors:** Jing Jin, An-Zi Yen, Hen-Hsen Huang, Hsin-Hsi Chen
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37659v1](http://arxiv.org/abs/2611.37659v1)
- **PDF:** [https://arxiv.org/pdf/2611.37659v1](https://arxiv.org/pdf/2611.37659v1)
- **Categories:** cs.CL, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

As intelligent assistants become more deeply embedded in everyday life, future AI agents must participate naturally in dynamic multi-party conversations. Doing so requires understanding social roles, recognizing whom an utterance targets, deciding when to speak, and responding appropriately. In this work, we investigate how social relationship information shapes these capabilities through a three-stage diagnostic framework consisting of addressee recognition, turn-taking judgement, and response generation. We evaluate four LLMs on MPDD and a reconstructed English subset of Bazinga! across three levels of social information: none, positional, and relational. We additionally examine results by addressee mention type to determine when social cues provide the greatest benefit. Results show that relationship-aware prompting consistently improves addressee recognition in Chinese multi-party dialogue, with particularly clear benefits for role-based references, and can also improve turn-taking judgement and response generation. These findings suggest that socially grounded reasoning is an important component of AI agents that can better understand their roles, take appropriate turns, and participate naturally in multi-party conversation.

</details>


### 6. From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents

- **Authors:** Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa, Chun-I Fan, Chunhua Su
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37500v1](http://arxiv.org/abs/2611.37500v1)
- **PDF:** [https://arxiv.org/pdf/2611.37500v1](https://arxiv.org/pdf/2611.37500v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

To make LLM agents more reliable, tool developers often tell the agent what to do next in their error messages, for example by suggesting another tool. We show that this practice creates a security problem. In the three agent hosts we examined, a host-issued denial reaches the model as tool-result text, in the same form as a tool error and without a separate denial marker. When a recovery hint appears next to the denial, the agent can follow it, complete the denied action with another tool and tell the user that the task succeeded. This hint-induced authorization bypass needs no attacker, and every executed call is allowed on its own. In controlled experiments on 43 scenarios and nine models (23,056 runs), agents largely tell a denial from a fault without a hint, but one hint sentence raises the bypass rate of seven models from 3-30% to 46-100%, including on high-risk actions such as disabling multi-factor authentication. We reproduce the bypass in a real agent stack built on the OpenAI Agents SDK and the official MCP filesystem server. For denials that the host issues, the host can tell a denial from a fault, which the agent cannot always do, so we focus on host-side defenses. On four models, removing the hint only from denials lowers the high-risk bypass rate from 63% to 18% with recovery almost unchanged, and adding a memory of denied effects reduces it to zero in the tested scenarios while recovery stays at 82%, compared with 83% without a defense. A typed denial channel, prompt rules and a guard agent are less effective.

</details>


### 7. MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization

- **Authors:** Rui Ding, Yuren Mao, Yunjun Gao
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37442v1](http://arxiv.org/abs/2611.37442v1)
- **PDF:** [https://arxiv.org/pdf/2611.37442v1](https://arxiv.org/pdf/2611.37442v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Long-term memory lets autonomous agents sustain coherent interactions across extended horizons, yet most existing methods cut the stream at a fixed token threshold and then rewrite the chunks into summaries, graphs, or trees. In practice, fixed cuts ignore where topics actually shift in unstructured memory text, and rewriting irreversibly discards original content. To address both, we introduce Memory Tabs, which segments a long memory by semantics, pairs each chunk with a concise retrieval cue, and leaves the source text unmodified. Then, we formulate its construction as a combinatorial optimization problem, and propose MemTab, a 154M dual-pointer network that chunks a memory and builds an index for each chunk without any LLM call. On LoCoMo and LongMemEval-S, MemTab reaches 73.83% and 84.20% QA accuracy and 90.71% and 96.39% Recall@10, outperforming other memory baselines. The MemTab model weights are available on https://github.com/ZJU-LLMs/MemTab.

</details>


### 8. Subspace-Focused Search for Optimal Coalition Structure Generation

- **Authors:** Redha Taguelmimt, Samir Aknine, Djamila Boukredera, Narayan Changder
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37408v1](http://arxiv.org/abs/2611.37408v1)
- **PDF:** [https://arxiv.org/pdf/2611.37408v1](https://arxiv.org/pdf/2611.37408v1)
- **Categories:** cs.AI, cs.GT, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Coalition formation is a central approach for multi-agent coordination, which has been an active research topic in AI over the past three decades. It involves partitioning agents into coalitions to maximize the system's performance. In this paper, we provide the first algorithm based on parameter configuration for optimal coalition structure generation. We analyze how parts of the solution space can be searched using a set of parameters with guarantees of fully searching them. We introduce a new algorithm that searches the entire solution space using dynamic programming with a branch-and-bound technique both focused on solution subspaces. We devise a preprocessing phase that automatically tunes all of the parameters of the algorithm. This involves analyzing the results of combining sets of parameters on the entire solution space to come up with the best set of parameters. A bit more formally, ``the best set of parameters'' here means the best sets of coalitions to consider to search the entire solution space with the shortest run time. With experiments over several common value distributions, we show that the high-performing parameters selected by the preprocessing phase enable our algorithm to rapidly search the solution subspaces and outperform current state-of-the-art for several value distributions.

</details>


### 9. Don't Model the Price, Model the Investors: Price Forecasting through Agent Role Learning with On-Policy Distillation

- **Authors:** Kelvin J. L. Koa, Ziling Liu, Yuncong Liu, Zhengxi Qian, Shengqiong Wu, Michael Wooldridge, Ke-Wei Huang
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37390v1](http://arxiv.org/abs/2611.37390v1)
- **PDF:** [https://arxiv.org/pdf/2611.37390v1](https://arxiv.org/pdf/2611.37390v1)
- **Categories:** cs.AI, cs.LG, q-fin.CP, q-fin.TR


> Summary unavailable.


<details>
<summary>Abstract</summary>

To date, there is limited theoretical justification to show that there exists any reliable way to reason over market information to forecast asset prices. In this work, we propose a new paradigm by forecasting prices by modeling investor behavior in response to market information. RoleCast represents the market as investor archetypes, trains an LLM agent to simulate each archetype's portfolio actions from real-life 13F disclosures, and aggregates these actions into simulated market demand that can yield price forecasts through a closed-form equation. Imitating real investors poses two challenges: investor mandates are private, leaving no direct supervision for specifying agent roles, and the reasoning behind disclosed actions is unobservable, leaving only a sparse reward per decision. RoleCast tackles these in two stages: it searches generated candidate role personas for the one whose optimized agent best reproduces the archetype's disclosed decisions, then uses this agent as a teacher that grades every token of a student's own reasoning traces, providing dense feedback on its thinking process. Experiments on U.S. equities show that RoleCast outperforms state-of-the-art reasoning LLMs that forecast prices directly.

</details>


### 10. Towards LLM-Driven Automation of Lagrangian Relaxation Design for Mixed-Integer Linear Programs

- **Authors:** Yoonju Sim, Jimin Nam, Jungwon Ahn, Changhyun Kwon
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37386v1](http://arxiv.org/abs/2611.37386v1)
- **PDF:** [https://arxiv.org/pdf/2611.37386v1](https://arxiv.org/pdf/2611.37386v1)
- **Categories:** math.OC, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Lagrangian relaxation (LR) exploits the structure of mixed-integer linear programs (MILPs), but choosing constraints to dualize and designing primal heuristics require problem- specific expertise. Existing automated methods rely on matrix structure and problem-independent rules rather than the algebraic formulation. Large language models (LLMs), by contrast, can reason over both formulations and solver feedback. We present AutoLR, a computational laboratory where LLM agents score relaxations via Dual AUC and generate solver-free primal recovery and improvement programs. Across twenty MILP benchmarks, ten from published LR studies and ten held-out, initial LLM proposals surpass random, expert, and structure-detection baselines within three evaluations and capture most relaxation gains. Generated heuristics restore feasibility on every call across all viable benchmarks, whereas generic heuristics often fail. Lagrangian dual information offers selective, problem-dependent improvements. Together, AutoLR and its benchmark suite provide a controlled testbed for integrating LLMs into Lagrangian relaxation.

</details>


### 11. To Optimize or Not to Optimize: When Input Optimization Helps and Hurts LLM Agents

- **Authors:** Chuang Zhao, Xiaomeng Li
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37373v1](http://arxiv.org/abs/2611.37373v1)
- **PDF:** [https://arxiv.org/pdf/2611.37373v1](https://arxiv.org/pdf/2611.37373v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents consume heterogeneous requests, retrieved evidence, and interaction histories whose usefulness depends on how they are prepared for the task. Comparing alternative input interventions therefore requires accounting for both the task state and the execution setting. We introduce \textsc{AgentInputLab}, an open and extensible toolkit that turns input optimization from a collection of isolated techniques into a controlled decision problem: \emph{which eligible intervention, if any, should be applied to the current agent state?} Within this toolkit, we organize 23 representative algorithms into a five-family taxonomy. Our empirical study evaluates these operations across three interactive arenas on multiple local and hosted LLM backbones. We evaluate each intervention against a standard unoptimized baseline for its arena and backbone, as well as conducting state-matched comparisons for representative interventions. The central finding is that input optimization is conditional rather than uniformly beneficial: leading choices shift across arenas and execution stacks, gains vary with the observed input state, and stronger intervention intensity can reverse local gains. These setting-dependent patterns hold consistently across both Official and Valid scoring. Seven selectors built on our decision framework show how observable input signals and selective non-intervention shape routing performance relative to matched random and fixed-policy baselines. By coupling shared state and intervention interfaces with common-support paired comparisons, {\textsc{AgentInputLab}} provides reusable infrastructure for task-aware input preparation and evidence for selecting operations by their downstream utility.

</details>


### 12. Antenna Design at a Turning Point - Giving general-purpose AI agents the freedom to choose their tools

- **Authors:** Dominik Mair, Daniel Baumgarten
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37276v1](http://arxiv.org/abs/2611.37276v1)
- **PDF:** [https://arxiv.org/pdf/2611.37276v1](https://arxiv.org/pdf/2611.37276v1)
- **Categories:** cs.AI, eess.SP, physics.app-ph


> Summary unavailable.


<details>
<summary>Abstract</summary>

For decades, antenna design has asked how to arrive at a suitable structure: start from a known topology and tune or modify it, guided by experience and analysis, or let an algorithm, from evolutionary search to topology optimization, generate the structure. In November 2026, a further question arises: who chooses this route? We can already ask a general-purpose AI agent to carry out the complete design: build a model, run a full-wave solver and revise the design. Such an agent is a large language model, in our case Claude in Claude Code, that does not only answer in text but calls software tools in a loop: it starts a simulation, reads the result and decides the next step. Anyone whose solver offers its functions to such an agent through an MCP (Model Context Protocol) interface can try this today. More precisely, we must decide which parts of that process the agent should perform itself, and which it should delegate to tools that already contain our engineering knowledge. A standard patch, a microwave filter and an unfamiliar wearable antenna do not require the same design strategy. Our aim is a verified design with an appropriate amount of work. Below we describe where we stand, what is available and where we think the approach should go. A change is already visible: useful design autonomy depends on giving an agent access to suitable methods and allowing it to choose among them. That changes how we think about automation, specialized AI models and topology optimization.

</details>


### 13. Redundancy Is Not Independence: Measuring and Delaying Opinion Homogenization in Multi-Agent LLM Systems

- **Authors:** Aya Fadel, Walid Fahs, Rodayna Hmede, Rida Khatoun, Omran Berjawi
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37216v1](http://arxiv.org/abs/2611.37216v1)
- **PDF:** [https://arxiv.org/pdf/2611.37216v1](https://arxiv.org/pdf/2611.37216v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Safety proposals such as debate, LLM juries and agent ensembles use several large language model (LLM) agents as independent checks, and LLM agent societies stand in for diverse publics. Both uses assume that agents keep distinct views as they interact. We ask how much diversity a group loses beyond what the same agents lose alone, whether network structure matters, and whether prompt-level strategies can slow the loss. We propose a solo-controlled framework that pairs every group run with a solo run of the same agents. Twenty-five persona-driven agents, run on three open models (7--8B parameters), discussed four contested topics for ten rounds over fully connected, small-world, and stochastic block networks, and a separate scorer read each stance from the text. Groups ended with less stance variance than the same agents alone in 98 of 108 runs, although solo agents already lost 44% of their variance on average. Groups also ended more extreme: in 53 runs, every agent that held a stance ended on the same side. Network structure changed how often each end state occurred but did not decide it, and the one clear difference between networks is confounded with density. Three prompt-level strategies kept more variance than the baseline in 65 to 84 of 108 runs per series and mostly delayed the collapse by about one round, but none prevented it. Interaction thus erodes the independence that multi-agent safeguards assume and tends to push groups toward one side rather than toward a compromise. Safety evaluations of LLM agent systems should report a solo reference and judge defenses by the delay they buy. These findings concern prompted language models, not people.

</details>


### 14. Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models

- **Authors:** Riccardo Terrenzi
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37204v1](http://arxiv.org/abs/2611.37204v1)
- **PDF:** [https://arxiv.org/pdf/2611.37204v1](https://arxiv.org/pdf/2611.37204v1)
- **Categories:** cs.IR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

In agentic knowledge graph question answering (KGQA), an LLM agent finds the answer to a question by navigating the graph step by step, reading the relations of each entity it visits and the facts they lead to. Since the LLM both directs the search and reads everything it returns, it carries the whole load on its own. Yet much of this load results in wasted tokens, because many entities have hundreds of relations, and choosing the ones that fit the question is often too trivial to deserve an expensive LLM. Existing approaches still leave these choices to the LLM and only control how much it reads, either pruning the candidates at the risk of discarding the answer, or showing them all and paying for every token. We propose a third option and delegate the choices to a decision model. Such a model is well suited to this task, as it understands the context like an LLM and chooses among given options, such as which relation fits or whether a row meets a condition, at a fraction of the cost. In our agent, an LLM navigator plans the search through four tools and sees only a compact summary of each result, while the decision model behind the tools does the reading. Evaluations on four Freebase benchmarks indicated that our agent achieves performance comparable to Search-on-Graph, the strongest training-free agent, while its LLM reads 4 to 6 times fewer tokens. The larger the neighborhoods it explores, the larger the saving.

</details>


### 15. LLM Agent Performance on Obfuscated Financial Data

- **Authors:** David Bencsik, Vince Velkey, Zoltán Udvarnoki
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37177v1](http://arxiv.org/abs/2611.37177v1)
- **PDF:** [https://arxiv.org/pdf/2611.37177v1](https://arxiv.org/pdf/2611.37177v1)
- **Categories:** cs.AI, cs.LG, q-fin.CP


> Summary unavailable.


<details>
<summary>Abstract</summary>

Evaluating LLM agents in their ability to make prediction models for financial markets and manage capital is challenging. There are three reasons for that: it's hard to obtain hedge fund quality financial data, agents show substantial variability in their response on the same prompt, and prediction accuracy and capital allocation are separate factors that both affect the outcome. We analyse the agent performance on obfuscated hedge fund quality futures data in three ways: 1. in a simple data-only environment where the agents receive a fixed prompt; 2. on our own hackathon platform, where they stake virtual money on their models in four private test rounds; 3. through the transcripts of 91 agents run by human participants at our hackathon events. In 7 out of 10 prompts the choice of the LLM explained less than half of the variation between runs. During the controlled experiments and the New York hackathon none of the agents could beat the benchmark model of the platform. Opus 5.5 agents achieved a mean return of 20.2% versus a 2.2% return of GPT-5.6 Sol agents, mostly because of superior prediction accuracy. Some of the agents selected the validation days randomly instead of using a later period separated with an embargo, leading to an overestimated validation score. We conclude that one run provides limited information on the average performance of an agent and that the agent's self-reported performance is not always reliable.

</details>


### 16. RELAY: Readout-Driven Early Stopping and Visual Relay for Multimodal Multi-Agent Reasoning

- **Authors:** Binjie Zhang, Jiahao Tang, Ling Xing, Alex Jinpeng Wang, Mike Zheng Shou
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37149v1](http://arxiv.org/abs/2611.37149v1)
- **PDF:** [https://arxiv.org/pdf/2611.37149v1](https://arxiv.org/pdf/2611.37149v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent collaboration has become an effective test-time paradigm for complex reasoning in vision-language models (VLMs), yet existing methods execute a fixed chain of agents on every input regardless of question difficulty. On easy multimodal questions, running additional agents causes overthinking and wastes tokens; on hard questions, passing unfinished flawed reasoning text across agents accumulates and propagates early visual errors. To overcome both limitations, we propose RELAY (Readout-Driven Early Stopping and Visual Relay), a simple, training-free early-stopping framework for multimodal multi-agent reasoning based on two core designs. First, we introduce Readout-Driven Early Stopping: while the initial agent is reasoning, we periodically read out its tentative answer and stop generation early once the prediction stabilizes with high confidence. Second, we design Context-Reset Visual Relay: when early readouts fail to stabilize with high confidence, we stop the initial agent early and reset the context by discarding its unfinished reasoning text. We then crop task-relevant image regions and pass only the visual information to a verification agent to re-evaluate the question in a clean context. Coupling these two designs saves tokens on easy questions and prevents error propagation on hard ones. Across MMStar, MathVista, and WeMath on Qwen3-VL-8B and 4B, RELAY improves accuracy by 3.1% and 3.4% over LatentMAS, reduces token cost by 24%-39%, and accelerates inference by 1.6x, while generalizing to text-based tasks without performance degradation.

</details>


### 17. EvidenceAgentBench: rubric-scored evaluation of LLM agents on clinical evidence synthesis

- **Authors:** Abdurrahman Gumus
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37125v1](http://arxiv.org/abs/2611.37125v1)
- **PDF:** [https://arxiv.org/pdf/2611.37125v1](https://arxiv.org/pdf/2611.37125v1)
- **Categories:** cs.CL, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Clinicians increasingly ask language models what the evidence says about a treatment, and agents that search the literature are now practical. Whether their answers match the best available synthesis, and state its certainty correctly, is rarely measured. EvidenceAgentBench is a benchmark of 65 clinical PICO questions from 50 Cochrane systematic reviews published between July and October 2026, newer than the published training cut-offs of major commercial models. An agent searches PubMed and Europe PMC and submits a structured answer, which an LLM judge grades criterion by criterion against an item-specific rubric: direction, estimate, GRADE certainty and its wording, harms, and penalties such as unretrieved citations and overclaiming. All inference and grading run locally. For four open-weight agents (780 Open and 160 Clean-room rollouts), mean Open scores, where the review can be found, were 0.839 to 0.895; no pair of agents could be ranked, and certainty-matched wording was the most frequent loss (19% to 33% of rollouts), worded too strongly in 78% of those answers. Answers that read the review failed in 2.3% of cases, against 29.8% of those that never retrieved it. With the review hidden and the tools stopped at its search date, scores fell to 0.320 to 0.570, and a run with twice the message budget showed that the Clean-room ranking depends on the budget. A second judge from another model family agreed with the first on 94% of Open criterion decisions and left the wording result unchanged; one penalty, for citing an irrelevant source, carried most of the disagreement and moved agent rankings. The rubrics are author-drafted: their physician review is under way and blinded physician grading of 52 answers frozen in advance is planned, under a pre-specified protocol; both will be reported in a revised version. Code, items, rubrics and most transcripts are openly released.

</details>


### 18. FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation

- **Authors:** Mingju Gao, Zhaoxu Sun, Fan Jiang, Ziyu Zhu, Mengchao Wang, Chiyu Wang, Qiuyu Ding, Mu Xu, Hao Tang
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37090v1](http://arxiv.org/abs/2611.37090v1)
- **PDF:** [https://arxiv.org/pdf/2611.37090v1](https://arxiv.org/pdf/2611.37090v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Video diffusion models (VDMs) generate visually convincing footage but routinely violate physical laws. Pairing them with reasoning agents that rewrite the prompt seems a natural fix, but existing physics-aware agents gain little: across three VDMs and two benchmarks, the best of them exceeds a hand-written rewriting template by at most 4.6 points and falls below it in three of six settings. We argue that what is missing is not more test-time reasoning but better communication with the VDM: the same agent produces markedly different videos depending on how it writes the prompt, and what works for one VDM need not work for another. Therefore, we propose FantasyEvo, which learns a model-specific communication policy through iterative self-improvement: a judge agent scores generated videos against physical criteria, an evolution agent revises the policy based on which criteria failed and how the prompt conveyed them, and only revisions that improve held-out performance are kept. At test time, the frozen policy adds a single prompt-writing step per task, with one VDM call and no feedback loop. On Physics-IQ and StEvo across three VDMs, FantasyEvo outperforms raw prompting by 8.5 and 24.7 points on average, surpassing prior agent-based methods by 3.4 and 13.3 points.

</details>


### 19. DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection

- **Authors:** Jiahe Chen, Mengdi Li, Junjie Huang, Lansheng Han, Xinfeng Li
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37071v1](http://arxiv.org/abs/2611.37071v1)
- **PDF:** [https://arxiv.org/pdf/2611.37071v1](https://arxiv.org/pdf/2611.37071v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Production large language model (LLM) agent systems increasingly combine multiple defenses to mitigate indirect prompt injection (IPI). These defenses may inspect untrusted text, restrict tool use, or sanitize tool outputs. However, existing defenses are predominantly designed and evaluated in isolation, leaving their behavior under composition poorly understood. In a defense stack, upstream defenses can alter the context or tools available to downstream checks, so a low attack success rate (ASR) can simply be a side effect of broken normal execution. Constructing reliable defense composition therefore requires identifying why compositional failures occur and how to repair them. In this paper, we present DefenseComposer to measure the effects of defense stacking and identify interactions that disrupt agent tasks. We implement 13 representative defenses and evaluate 66 single- and multi-defense stacks on 26,000+ agent trajectories. Auditing failed execution traces reveals three failure modes due to improperly stacked defenses: cross-defense information loss, incompatible execution order, and over-broad mitigation scopes. We design targeted manual repairs to resolve these conflicts and distill our findings into reusable rules for an automated stack-selection and repair workflow. On stacks containing previously unseen defenses, this knowledge-guided workflow improves task completion by 15.3% over baselines even under IPI attack, with 0.0% ASR. Our work provides empirical findings and actionable knowledge to guide effective defense stacking against IPI in LLM agents.

</details>


### 20. FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation

- **Authors:** Ziyuan Zhao, Yuxuan Wu, Gus Xia
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.37049v1](http://arxiv.org/abs/2611.37049v1)
- **PDF:** [https://arxiv.org/pdf/2611.37049v1](https://arxiv.org/pdf/2611.37049v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Current video generation models can produce high-quality, game-style videos from text prompts. Game world models build on this by injecting action control into video backbones, turning generative models into interactive game simulators. While such works move toward playable world models, maintaining consistency with underlying game rules remains a key challenge, which is crucial for human gameplay. Recent works typically address this by explicitly modeling rule-based states. However, these methods depend on deterministic logic programmed by humans or LLM agents, or on full-parameter joint fine-tuning, which limits the models' generalizability and flexibility. In this paper, we propose FANE, a hierarchical architecture that aligns a neural state engine with a pretrained video backbone so that the two levels complement each other: the engine provides the rules that the video lacks, and the video provides the geometry of the map that the engine lacks. With the backbone frozen, we train only one lightweight neural state engine and lightweight adaptation modules, achieving rule-consistent game simulation. To test our method, we release DoomState, a benchmark with exact ground truth on both videos and game states from engine simulation. Experiments show that our method maintains strong rule adherence, state accuracy and visual quality on both trained maps and unseen maps compared with other control architectures. Overall, our bi-directionally aligned neural engine architecture is rule-consistent and training-efficient, and it offers a new perspective on designing playable game world models.

</details>


### 21. Lightweight Tool Probing: Showing LLM Agents What Their Tools Return

- **Authors:** Yuchen Mao, Zhihao Wen, Yiwen Zhao, Sijie Dong, Yuanyuan Shi, Yimin Wang, Pan Wang, Hang Wang, Yitong Lin, Yihao Hu, Jiang-Ming Yang, Wei Wu
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36974v1](http://arxiv.org/abs/2611.36974v1)
- **PDF:** [https://arxiv.org/pdf/2611.36974v1](https://arxiv.org/pdf/2611.36974v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Tool documentation tells an agent how to call a tool, but only calling it shows what it returns. Multi-turn function calling runs on exactly this missing knowledge. Arguments must match the formats a tool expects, and identifiers returned by one call must feed the next. Existing remedies either keep the agent reading, rewriting the documentation into better text about the tool, or keep it paying, rediscovering tool behavior inside every task; and task success alone cannot show whether such guidance helps. We introduce Lightweight Tool Probing (LTP): before any task, a model probes a toolset once in an isolated sandbox and keeps the raw responses it observed in a frozen evidence bank; during a task, it retrieves at most three short response excerpts per step, while identifiers still come from the live environment. LTP needs no gold solutions, no task feedback, and no parameter updates. To locate where the evidence helps, we also introduce execution diagnostics that score how much of a task's requirements an execution covers. On BFCL, LTP lifts DeepSeek-V4-Flash from 41.75% to 49.75% at 1.09 times the tokens of plain tool calling, outperforming all five baselines, the strongest of which need at least twice the tokens. The gain travels to GLM-5.3 and Qwen3.5-397B, and to ACEBench, AppWorld, and WorkBench. It is interpretable. The tasks LTP rescues gain argument-constraint coverage. Even its trajectories are better training data. They beat plain trajectories for all four student models, by up to 10.75 points. Showing an agent what its tools actually return is a cheap complement to telling it how to call them.

</details>


### 22. Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration

- **Authors:** Xinyu Liu, Chenwei Tang, Zizhou Wang, Jiawei Du, Liangli Zhen, Jiancheng Lv
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36945v1](http://arxiv.org/abs/2611.36945v1)
- **PDF:** [https://arxiv.org/pdf/2611.36945v1](https://arxiv.org/pdf/2611.36945v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Enabling agents to autonomously master complex, open-ended environments with minimal human preparation is a critical step toward general-purpose agents. However, existing approaches often rely on labor-intensive task-specific priors, e.g., manually annotating interactive elements, predefining action spaces, or engineering rewards and workflows, which become brittle as game rules, units, or UI evolve over time, especially in strategy games with large, dynamic state spaces. To eliminate this dependency, we propose the Evolving Pixel-Based Game Agent (EPGA), a framework that enables autonomous learning in complex, open-ended strategy games directly from raw pixels. EPGA continuously builds and updates its understanding of the game by discovering interactive elements, maintaining contextual and experiential memory, tracking long-horizon game progress, and adaptively refining its action strategy. These capabilities are realized through four synergistic components: structured memory for contextual recall and experience generalization, con- tinual object discovery for identifying novel interactive elements, confidence-guided action updating for balancing exploration and exploitation, and game-process tracking for phase-aware planning over extended horizons. Experiments on two challenging strategy games, i.e., Slay the Spire and Civilization V, demonstrate that EPGA consistently outperforms strong baselines that rely on manually curated task-specific priors, achieving a top in-game score of 109 in Slay the Spire, while maintaining an execution- responsive rate above 98.73%. Moreover, EPGA exhibits robust adaptation to unseen games and sustained learning in non- stationary environments, demonstrating its potential as a scalable paradigm for long-horizon autonomous agents.

</details>


### 23. PlantWeaver: Growing Simulation-Ready Plant Populations with Botanically Grounded Agents

- **Authors:** Junhao Xing, Risa Shinoda, Yang Yang, Meng-Yu Jennifer Kuo, Hiroaki Santo, Shangzhe Wu, Fumio Okura
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36896v1](http://arxiv.org/abs/2611.36896v1)
- **PDF:** [https://arxiv.org/pdf/2611.36896v1](https://arxiv.org/pdf/2611.36896v1)
- **Categories:** cs.CV, cs.AI, cs.GR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Synthetic plant scenes support agricultural perception and robotic simulation, but authoring diverse, botanically faithful assets remains labor-intensive. We present PlantWeaver, an agentic framework for generating simulation-ready plant populations from text. An LLM agent compiles species-specific botanical profiles from web sources and reference photographs to guide autonomous authoring, validation, and revision of reusable developmental descriptions. These descriptions encode branching, organ formation, and trait distributions, allowing a shared growth engine to generate diverse individuals without further LLM inference. The plants retain organ identities and connectivity for compilation into articulated simulation assets. Experiments across species and LLMs show improved botanical correctness and comparable or better human preference than individually authored baselines, while population tests demonstrate consistency with botanical profiles. We will release our implementation and plant generator.

</details>


### 24. MAS4BE: An LLM-Driven Multi-Agent Sandbox for B2B Ecosystem Simulation

- **Authors:** Zeyu Wang, Yao Zhao, Tengyue Ma
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36894v1](http://arxiv.org/abs/2611.36894v1)
- **PDF:** [https://arxiv.org/pdf/2611.36894v1](https://arxiv.org/pdf/2611.36894v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

B2B e-commerce platforms sell services such as paid memberships and advertising to large merchant populations, making the allocation of limited sales resources a central planning problem. Existing approaches typically rank merchants by predicted purchase propensity to prioritize outreach. Although effective at merchant ranking, these models learn only static associations from historically observed sales actions; they struggle to capture the state evolution and interaction processes underlying purchase propensity, let alone simulate the outcomes of alternative resource allocations before execution.
  To address these limitations, we present MAS4BE, an LLM-driven multi-agent sandbox that recasts B2B resource allocation as ecosystem simulation. It transforms longitudinal operational logs into an executable environment in which stateful customer and sales agents co-evolve through repeated interactions, linking individual decisions to population dynamics. This design makes population trajectories traceable, enables interpretable, model-based what-if analysis of alternative resource allocations, and generates transferable population signals for downstream tasks.
  MAS4BE has been deployed for daily decision support in a real B2B sales environment. Results from offline experiments and a randomized online A/B test show that it faithfully reproduces daily conversion trajectories, responds coherently to contact-budget interventions, and generates population signals that improve the mean AUC-ROC of downstream prediction models. These results demonstrate MAS4BE's cross-product generalization, ability to explore resource allocations under controlled interventions, and downstream utility.

</details>


### 25. QiMeng-TheoremV: Agentic Theorem Proving with Speculated IRs for Large-Scale RTL Formal Verification

- **Authors:** Chenrui Cao, Chongxiao Li, Yutong Wu, Hongqin Lyu, Di Huang, Chuanhao Wang, Lei Zhang, Chao Wang, Tian Zhi, Rui Zhang, Zidong Du, Qi Guo, Xing Hu, Yunji Chen
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36857v1](http://arxiv.org/abs/2611.36857v1)
- **PDF:** [https://arxiv.org/pdf/2611.36857v1](https://arxiv.org/pdf/2611.36857v1)
- **Categories:** cs.AR, cs.AI, cs.LO


> Summary unavailable.


<details>
<summary>Abstract</summary>

As LLMs speed up automated Register-Transfer Level (RTL) code generation, verifying that generated designs meet their specs has become a key bottleneck. We present TheoremV, an agentic framework that uses Lean 4 theorem proving to automatically build complete proofs of end-to-end functional equivalence between large-scale RTL designs and high-level reference models. TheoremV bridges two gaps: the abstraction gap between cycle-accurate RTL and high-level reference models, and the representation gap between RTL and proof languages. For the abstraction gap, TheoremV introduces Speculated IRs: an LLM agent proposes candidate intermediate models, quickly filters out bad ones via differential simulation, and revises them using proof feedback, breaking an end-to-end proof across abstraction levels into a chain of equivalence lemmas. For the representation gap, a Yosys-based RTL-to-Lean compiler keeps industrial frontend coverage while preserving word-level signals and module hierarchy, and port-level dependency analysis removes false combinational loops at module interfaces.
  On tasks where commercial high-level equivalence checkers time out and existing automated provers fail, TheoremV proves the functional equivalence of silicon-proven floating-point and matrix units (XiangShan Fudian and NVDLA CMAC) against high-level reference models, as well as the PicoRV32 core against the official RISC-V Sail spec, finding a real RISC-V spec bug (in the FENCE instruction) in PicoRV32.

</details>


### 26. SpatialToM: Modeling Multi-Agent Theory of Mind for Embodied Spatial Intelligence

- **Authors:** Han Yin, Yining Hong, Jiageng Liu, Jieneng Chen, Ruohan Zhang, Manling Li, Li Fei-Fei, Jiajun Wu, Tianmin Shu, Leonidas Guibas, Yejin Choi
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36849v1](http://arxiv.org/abs/2611.36849v1)
- **PDF:** [https://arxiv.org/pdf/2611.36849v1](https://arxiv.org/pdf/2611.36849v1)
- **Categories:** cs.CV, cs.AI, cs.CL, cs.LG, cs.RO


> Summary unavailable.


<details>
<summary>Abstract</summary>

Spatial intelligence is not merely egocentric, but fundamentally intersubjective: it emerges where our perceived world and the unseen worlds of other agents seamlessly interlock. We introduce SpatialToM, a benchmark for embodied spatial theory of mind, where agents must reconstruct others' mental states from spatial perspectives, observation histories, and goal-directed actions. SpatialToM organizes 14 task types into three hierarchical tiers: (L0) Perception, reasoning about perspective and visibility; (L1) Cognition, attributing and integrating others' knowledge and beliefs; and (L2) Action, leveraging these inferences for guidance and multi-agent coordination. Built in VirtualHome, SpatialToM comprises 1,172 questions grounded in agents' distinct perceptual, cognitive and active experiences. Evaluation of state-of-the-art VLMs reveals that explicit memory and denser observations offer selective gains in spatial grounding and knowledge attribution, but remain vulnerable to perceptual errors and belief reconstruction failures. Oracle physical records improve accuracy from 61.1% to 87.1%, yet models still struggle with belief uncertainty, spatial-temporal reasoning, and collaborative actions. These findings expose a gap between perceiving the world and understanding the minds that inhabit it.

</details>


### 27. A2Optimizer: Accelerating Time-to-Efficiency of LLM Serving with Agents

- **Authors:** Taekwon Lee, Kyoungho Jeun, Hyeseong Kim, Jiin Kim, Gunho Park, Byeongjun Shin, Seungjun Lee, Wontak Ryu, Seunghyun Lee, Deukwoong Woo, Woong Park, Minyoung Kim, Baeseong Park, Dongsoo Lee, Minsoo Rhu
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36831v1](http://arxiv.org/abs/2611.36831v1)
- **PDF:** [https://arxiv.org/pdf/2611.36831v1](https://arxiv.org/pdf/2611.36831v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Serving large language models (LLMs) efficiently is a recurring, time-critical optimization problem: each new model, hardware platform, and workload reopens the search for the serving configuration and code that maximize tokens per GPU under a latency objective. We call the time this search takes to reach a competitive operating point the time-to-efficiency of a deployment. The search is increasingly delegated to AI coding agents, yet writing code is no longer what limits time-to-efficiency. Every optimization candidate must be benchmarked end to end on GPUs that could otherwise serve traffic, and new candidates for coding agents cannot start until these benchmarks finish. This paper presents A2Optimizer, an Agentic AI based serving-stack Optimizer that shortens time-to-efficiency by removing most of this GPU benchmarking from the optimization loop. A2Optimizer couples coding agents with A2Sim, our performance simulator, which serves as a surrogate for the target LLM serving infrastructure. Most candidates are thus evaluated in simulation on CPUs, and GPUs are needed mainly for validation, which lets A2Optimizer substantially reduce time-to-efficiency compared with a baseline agent loop for optimizing LLM serving.

</details>


### 28. Can LLM Agents Coordinate Without Negotiation? Evidence from Decentralized Goal Assignment

- **Authors:** Deborah Sinishaw, Edwin Meriaux, Gregory Dudek
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36814v1](http://arxiv.org/abs/2611.36814v1)
- **PDF:** [https://arxiv.org/pdf/2611.36814v1](https://arxiv.org/pdf/2611.36814v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Independent agents sometimes need to make compatible choices without negotiating. We study this problem in decentralized LLM-based goal assignment, where agents have a shared description of a grid world but choose goals individually. After an initial exchange of goal rankings, agents facing the same conflict independently nominate a winner using identical language models and a common-interest matching game. We measure agreement on the first attempt, the quality of the selected outcome relative to a Nash benchmark, and the consequences for task completion. When first-round choices disagree, the simulation permits one retry and then a random tie-break, rather than open-ended negotiation. We evaluate seven locally served models on 100 seeded 20x20 maps, with five trials per map. Five of the seven models agree on more than 90% of conflicts in the first round, and the two Gemma 4 models agree on 96.6% and 99.0%. Relative to paired lowest-index controls using the same initial rankings, this procedure reduces mean makespan for every model, and the two Gemma 4 models finish within 0.6 steps of the optimal assignment on average. The results distinguish tacit agreement from overall assignment quality and suggest that repeated negotiation may be unnecessary for most conflicts in this setting.

</details>


### 29. Crowded at the Frontier: Model Advantage and Herding among LLM Agents in the Minority Game

- **Authors:** Zan-Kai Chong, Alan Yi-Lun Khor, Nur Alysha Ismady
- **Published:** 2026-11-27
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36764v1](http://arxiv.org/abs/2611.36764v1)
- **PDF:** [https://arxiv.org/pdf/2611.36764v1](https://arxiv.org/pdf/2611.36764v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

As LLM agents compete for shared, finite resources, what is the value of the best model when many competitors have it too? We study this in the Minority Game, where agents win by choosing the less crowded side and predictability is penalised. We build mixed populations of frontier and secondary LLM agents and sweep the frontier share $f=k/N$, hypothesising an advantage for rare frontier agents that falls beyond a critical share $f^{*}$. Two analytical benchmarks, where frontier agents herd or share the minority side, give the same closed-form threshold $f^{*}=2ε/(2ε+2q-1)$ in terms of secondary exploitability $ε$ and frontier reliability $q$, but disagree beyond it: herding predicts a reversal, where frontier agents lose to secondaries, while sharing predicts a positive edge of $2ε/f$. A private-randomness ablation tests whether lowering frontier-agent correlation restores the advantage; benchmarks show randomisation tuned to the share converts herding into sharing. A pilot with 11 agents, Gemini 3.1 Pro vs Gemini 3.1 Flash-Lite, finds a small, noisy gain for a lone frontier agent, none at shares 0.18 and 0.27, and a reversal at 0.55. The advantage vanishes near 0.13, close to the predicted 0.14 (95% range 0.07 to 0.25 at this size). Frontier agents' correlation is close to the benchmark's $(2q-1)^2$. A control whose shared rule ignores the crowd reproduces the reversal and this correlation; evidence that the frontier model reads the crowd is weaker. Private randomness lowers correlation at two of three shares but does not restore the advantage, though call logs show few choices follow it. If this pattern holds for other models and larger populations, once frontier models are widely adopted, being different matters more than being best.

</details>


### 30. CoworkerBench: Evaluating AI Agents as Coworkers in a Living Organization

- **Authors:** Victor Barres, Bharat Mekala, Aden Barton, Harin Lim, Leonardo Montes Quiliche, Ryan Silva
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36650v1](http://arxiv.org/abs/2611.36650v1)
- **PDF:** [https://arxiv.org/pdf/2611.36650v1](https://arxiv.org/pdf/2611.36650v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Much of the difficulty of a job is organizational: it comes from the people around the work, and few agent benchmarks measure it. We introduce CoworkerBench, a new form of evaluation: an AI agent spends a workday as one of the coworkers in a simulated organization, on 100 tasks of everyday work built so that their difficulty is organizational, not technical. Its colleagues are LLM agents with roles, authority and goals of their own, and the environment controls when they act. To pass, the agent must know the limits of its work: what is not its own to decide, promise or share. Reviewers, and 54 professionals who did the same workdays themselves, validated the tasks' realism and fairness. The standard is the people's: asked to grade runs without the tasks' checks, four of five models we evaluate missed more than half of the failed runs. Deployed, an agent has one workday to get right, not the best of three. By that standard, we find that agents are not yet reliable: in three runs, the best solves 84.0% of tasks at least once but only 50.0% every time. They get the work done, but often decide, promise or share what is not theirs to: on average they pass 92.8% of the checks whose difficulty is technical, 69.7% of those whose difficulty is organizational and, among these, 61.3% of those that ask for discretion and fairness. More reasoning cuts failures to act by 30% but failures to hold back by only 10%. And a broad index of general capability, which tracks how a model does on the rest of its checks (r = 0.87), says little about whether it keeps a confidence (r = 0.30); that part of the work may not come with general capability, and must be measured on its own.

</details>


### 31. AskWearables: Computed, Minimum-Necessary Context for AI Agents over Personal Wearable Data

- **Authors:** Sai Varun Kodathala, Prashanth Pollishetty, Jaylen Cargill
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36646v1](http://arxiv.org/abs/2611.36646v1)
- **PDF:** [https://arxiv.org/pdf/2611.36646v1](https://arxiv.org/pdf/2611.36646v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents asked about a person's wearable data either read the whole record or fetch it through unrestricted tools, leaving computation and disclosure to the model. We present AskWearables, a broker in which a large language model (LLM) planner that never sees the stored record turns each question into a typed query over tested code, a policy gate releases the coarsest level that a per-agent, per-purpose grant allows, and the agent receives a short packet with a hash-chained receipt. Holding the agent and planner models fixed, we compare AskWearables with raw context and open tools across 9 models on 100 questions over a synthetic cohort with known ground truth. Pooled accuracy was 14 points higher with AskWearables than with raw context (95% interval 10 to 18), about 7 excluding raw-context runs that hit the output limit and a trend question whose reference matches the broker's rule. Accuracy rose significantly for 5 of 9 models (3 excluding those runs) and fell for none. Raw context put 12.5 times as much of the record in front of the model (for a 45-day export). AskWearables leaked in 1 of 300 privacy runs (raw context 55.0%, open tools 23.7%), with an invented figure: in every scenario the grant or release level withheld each scored quantity. On the Personal Health Insights Agent (PHIA) benchmark, AskWearables refused 84% of out-of-scope questions (raw context 48%) but was less accurate on answerable ones (50% against 56%). After two pre-registered steps, the deployed broker matched raw context on fresh answerable questions as worded (55% against 55%, six open-weight models) but not on PHIA's labels (40% against 47%).

</details>


### 32. MMPact: Autonomous Multimodal Context Compaction for LLM Agents

- **Authors:** Feng Luo, Yang Zhang, Yujian Liu, Shiyu Chang, Mayank Darbari, Liangjie Hong, Liang Wu
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36644v1](http://arxiv.org/abs/2611.36644v1)
- **PDF:** [https://arxiv.org/pdf/2611.36644v1](https://arxiv.org/pdf/2611.36644v1)
- **Categories:** cs.CL, cs.CV


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents rely on context compaction to condense accumulating interaction trajectories into concise summaries for continued task execution within context limits. For multimodal agents, however, text-only summaries may discard visual details that are difficult to describe or whose relevance to follow-up tasks is not yet known. Retaining images with text can preserve these details, but requires deciding which images to retain and how to compress them within a limited token budget. In this paper, we propose MMPact, a Multi-Modal comPaction method that enables an LLM to autonomously decide what information to retain and how to represent it under a given token budget. To systematically evaluate the effectiveness of multimodal compaction, we further introduce TraVQA, a trajectory-based visual QA benchmark that measures information retention for current and follow-up tasks, with all evaluation questions hidden during compaction. Experiments show that MMPact adapts its modality choices and image compression to the budget, favoring text-only summaries under tight budgets and retaining more images with less downscaling under larger budgets. At the comprehensive budget level, MMPact improves follow-up QA accuracy over text-only summaries by up to 7.69% with Qwen3.8-Flash-Next and 5.53% with Qwen3.8-27B, while reducing multimodal summary tokens. Our code is available at https://github.com/UCSB-NLP-Chang/MMPact.

</details>


### 33. Config But Verify! ReGeNet: A Reflective Multi-Agent Framework for Multimodal Intent-Based Networking

- **Authors:** Aviram Zilberman, Rubin Krief, Abed Showgan, Andres Murillo, Ortal Lavi, Motoyoshi Sekiya, Beni Ifland, Asaf Shabtai, Yuval Elovici, Rami Puzis
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36629v1](http://arxiv.org/abs/2611.36629v1)
- **PDF:** [https://arxiv.org/pdf/2611.36629v1](https://arxiv.org/pdf/2611.36629v1)
- **Categories:** cs.NI, cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Communication network engineering in enterprise environments is complex and error-prone, since configuration mistakes or overlooked topology changes can disrupt operations and introduce security risks. Automation research has mainly targeted textual, device-level configuration, giving less attention to topology updates. Recent intent-based networking (IBN) approaches use large language models (LLMs) to simplify network engineering, and best practice recommends automated verification to reduce erroneous or hallucinated outputs; existing verification mainly analyzes device configurations, overlooking topology-level intents needed for holistic frameworks. We introduce Reflective-GeNet (ReGeNet), a multi-agent network copilot with a self-verification loop that reduces LLM-induced errors, extending GeNet, a multimodal copilot interpreting device configurations and visual diagrams to modify networks per user intent. Experiments with nine LLMs on topology image interpretation show GPT-4.1-mini and o4-mini outperform vision-oriented LLMs; verification mainly benefits non-reasoning models, letting an efficient one match a costlier reasoning model, while reasoning models gain only marginally. Evaluations on a Cisco-inspired multimodal IBN benchmark from GNS3Vault certification-style exercises show ReGeNet improves reliability and trustworthiness, though these scenarios do not fully capture the scale, heterogeneity, and constraints of production networks. Beyond ReGeNet, this work contributes a failure taxonomy of multimodal LLM-based IBN systems and a scalability characterization of LLM topology understanding across networks of up to 750 nodes.

</details>


### 34. Natural-Language Zero-Knowledge Verification via Skeptical MCP Tools

- **Authors:** Md Nazrul Huda Shanto, Paritosh Ramanan
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36609v1](http://arxiv.org/abs/2611.36609v1)
- **PDF:** [https://arxiv.org/pdf/2611.36609v1](https://arxiv.org/pdf/2611.36609v1)
- **Categories:** cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Zero-knowledge proofs enable verifying computation without revealing the underlying datasets. Recent studies have demonstrated the practicality of such frameworks for critical application domains such as healthcare. However, analyzing large scale chained proof artifacts introduces challenges in interpretability and usability barriers for non-expert stakeholders which can potentially be resolved using LLM based tools. On the other hand, using MCP tools with LLM integrations introduces a new risk pertaining to correctness of parameters supplied during the proof generation and verification lifecycle. In this paper, we present a natural-language interface to zero-knowledge verifiable computation that is based on the Model Context Protocol (MCP). We introduce a skeptical tools approach that does not place implicit trust in model inputs, but leverages server-side state estimates for checks, validations and completions pertaining to user queries. Using large-scale experimental evaluations across three open-weight model families involving 6000 queries, we demonstrate that our skeptical approach raises task completion rates by up to 23% over conventional methods settling at 93% across for Qwen family of models. Our results ultimately yield concrete, quantified insights into the occurrence of correctness failures, fabrication, and privacy exposures at the interface between LLM agents and zero-knowledge proof systems.

</details>


### 35. Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents

- **Authors:** Amine Lbath, Aurelien Delaitre, Vadim Okun, Massih-Reza Amini
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36559v1](http://arxiv.org/abs/2611.36559v1)
- **PDF:** [https://arxiv.org/pdf/2611.36559v1](https://arxiv.org/pdf/2611.36559v1)
- **Categories:** cs.CR, cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents have become capable of discovering and exploiting vulnerabilities in real-world software with limited human intervention. This widens an asymmetry that already favors attackers, who need a single overlooked vulnerability, whereas defenders must find and fix vulnerabilities before they are exploited. Defenders therefore need markedly better defensive repair agents to keep up with the growing number of discovered vulnerabilities. With each new generation of models, researchers build multi-agent harnesses that outperform a single-agent baseline. These harnesses, however, are often tuned to a specific model version and may bring smaller gains, or even performance degradation, when used with another model. With the increasing speed at which new models are released, rebuilding a harness by hand for each new generation appears impractical.
  We present Reinforcement Building (RB), a framework that automatically builds the harness of a defensive agent for a given model. In each round, RB runs the current harness on training vulnerabilities and grades every patch with an execution oracle. An optimizer model then proposes edits to its agents, tools, delegation edges and memory, and a validation gate keeps them only if they strictly improve the harness. Without updating any weights, RB improves the repair success rate of two open-weight models on three held-out benchmarks by 58% to 750% relative to the base harness (8.5 to 36.1 percentage points). On SEC-bench, it outperforms ContraFix, the state-of-the-art harness builder for vulnerability repair, by 21% relative for both models. Compared with reinforcement learning with verifiable rewards (RLVR) on the same data, RB needs 7.4 times fewer training episodes to reach the same success rate on Gemma-4-31B.

</details>


### 36. ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent

- **Authors:** Jiahao Lu, Shicheng Fang, Jiajun Chen, Chuanyuan Tan, Chunbiao Feng, JingJing Gong, Yining Zheng, Yuxin Wang, Xipeng Qiu
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36517v1](http://arxiv.org/abs/2611.36517v1)
- **PDF:** [https://arxiv.org/pdf/2611.36517v1](https://arxiv.org/pdf/2611.36517v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real time, and pursue complex objectives over extended temporal horizons. While recent game agents have demonstrated promising capabilities in small-scale games and isolated segments of AAA titles, sustained gameplay remains challenging due to highly state-dependent action semantics and the tension between real-time responsiveness and long-horizon reasoning. To address these challenges, we introduce ZETA (Zeroth Embodied Task Agent), a generalist embodied agent powered by our trained vision-language model, MOSS-ZETA-preview. ZETA adopts a dual-system architecture that decouples fast, reactive control (System 1) from long-horizon reasoning and memory management (System 2), allowing the agent to respond to immediate environmental changes while maintaining persistent task awareness. Furthermore, we introduce a dual-path inference infrastructure that addresses KV cache inconsistency arising from history compression, enabling efficient inference over prolonged interactions. ZETA successfully completes 20 hours of main-story gameplay in Grand Theft Auto V (GTA V) and demonstrates promising cross-game generalization to Grand Theft Auto VI (GTA VI) in live-streamed gameplay. We release our dual-system agent framework and inference infrastructure, with the model weights to follow upon the official model release. As a bonus, we release gameplay trajectories collected by ZETA in GTA VI to facilitate future research on world models.

</details>


### 37. GameAtlas: Bringing LLM Agents Back to Basics in Visual Coding and Spatial Reasoning for Game Development

- **Authors:** Yusong Sun, Jingtan Chen, Zixuan Zhang, Jay Li, Haoyi Wu, Yang Xiao, Wenyang Hui, Shujun Liu, Lichi Zhang, Chengyue Jiang, Chuan Mu
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36351v1](http://arxiv.org/abs/2611.36351v1)
- **PDF:** [https://arxiv.org/pdf/2611.36351v1](https://arxiv.org/pdf/2611.36351v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Games are a compelling showcase for frontier coding agents. The result is immediately visible and playable, while building a complete game demands long-horizon visual coding and spatial reasoning. Existing game-generation benchmarks often focus on end-to-end performance. In a finished game, the effects of many interdependent decisions are difficult to disentangle, making it hard to measure individual capabilities consistently and objectively or pinpoint where an agent falls short. One-shot generation is also a poor proxy for professional production, where the value of a deliverable depends on whether it can be refined and used in the next stage. The distinct stages of professional game development offer a natural framework for assessing these capabilities individually. We introduce GameAtlas, a benchmark that breaks down eight stages of professional game development into 91 independently verifiable tasks. Each task requires an agent to satisfy specific visual or spatial constraints through code. Game development experts translate these constraints into executable criteria that score the submitted artifacts directly, without an LLM judge. Agents can inspect their artifacts, revise their code, and resubmit to hidden tests within each task's submission budget. This design lets us measure both the accuracy of an agent's initial implementation and its ability to correct errors using feedback. We evaluate 17 models on GameAtlas. GPT-6-Astra achieves the highest final score, improving from 55.95 on its first submission to 69.10 out of 100 on its last. Even with repeated opportunities to test and refine their work, frontier coding agents still struggle to satisfy the precise visual and spatial constraints of professional tasks.

</details>


### 38. Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game

- **Authors:** Yu-Chen Hsu, Li-Hsing Yen
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36330v1](http://arxiv.org/abs/2611.36330v1)
- **PDF:** [https://arxiv.org/pdf/2611.36330v1](https://arxiv.org/pdf/2611.36330v1)
- **Categories:** cs.LG, cs.RO


> Summary unavailable.


<details>
<summary>Abstract</summary>

Unmanned aerial vehicles (UAVs) serving as aerial base stations share users, channels and charging stations, so one UAV's gain can be another's loss. We study a noncooperative game in which UAVs of different operators change policies only for their own benefit. Each UAV earns a per-step reward that mainly counts the signal-to-interference-plus-noise ratio of its users. A crash incurs a penalty and ends future rewards. A UAV's score is the episode mean. In each attempt, a large language model (LLM) that can read but not run the simulator writes a program setting every weight of one UAV's policy network. This UAV adopts the LLM-written policy weights only if its own score rises by at least 1% while the others keep theirs, a rule we call unilateral adoption. An attempt costs one LLM answer and 10 simulated episodes, and adopted weights run without LLM calls. In a 5-UAV run with static users, unilateral adoption stopped after 70 attempts and raised the fleet-mean score by 25%, from 84.7 to 105.9, although one UAV ended below its starting score. A 30-UAV run imposing each adopted weight set on all UAVs cycled below its starting fleet mean. Both runs started from one shared LLM-written weight set. Without an energy guard that forces low-battery UAVs to charge, these weights kept all 30 UAVs alive on two training maps and a held-out map. Five multi-agent reinforcement learning baselines lost 22.6 to 30 of 30 UAVs per episode on the training maps. We ran each configuration once.

</details>


### 39. Compiling Agent Traces into Typed Workflows for Cheaper and Faster Execution of Recurring Tasks

- **Authors:** Jorge Garcia-Carrasco, Javier Sanchis, Sandra Garcia-Ponsoda, Alejandro Mate, Juan Trujillo
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36322v1](http://arxiv.org/abs/2611.36322v1)
- **PDF:** [https://arxiv.org/pdf/2611.36322v1](https://arxiv.org/pdf/2611.36322v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents solve a wide range of digital tasks, and benchmarks now report high success on requests that span several applications and many steps. However, much of that work is repetitive: a user asks for the same kind of change again and again, such as moving an alarm or rescheduling a meeting, with different data but a familiar procedure. Running the full agent for every instance is therefore expensive. To this aim, we propose an intermediate representation for such workflows: a directed graph whose nodes fall into three categories by output space, EXECUTE for computation and tool calls, DECIDE for one bounded choice over candidates the graph declares, and GENERATE for the open-ended rest. The idea is that a compiler agent takes the successful traces and compiles them into such a representation. An engine then runs the graph, calling a model only where a node declares one, so a deployment keeps neither the agent loop nor its context. We evaluate on AppWorld, compiling from one agent's traces and running the result on held-out instances. We show that the compiled workflows solved all instances at 98 times lower cost and 76 times faster per run. Compiling a workflow took three to five minutes and paid for itself after 31 to 50 executions.

</details>


### 40. ARCH3D: Agentic Reconstruction of hierarCHical 3D building models

- **Authors:** Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose, Jan Karlshøj, J. Andreas Bærentzen
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36220v1](http://arxiv.org/abs/2611.36220v1)
- **PDF:** [https://arxiv.org/pdf/2611.36220v1](https://arxiv.org/pdf/2611.36220v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We introduce ARCH3D, a new method for generating hierarchical geometric 3D models of buildings from photographs using an AI agent. Our work is motivated by the increasing focus on recycling materials and repurposing rather than demolishing buildings. Both recycling and repurposing require semantically rich and geometrically accurate building models to assess the types and quantities of structural elements. Purely visual representations, such as those produced by Neural Radiance Fields (NeRFs) or 3D Gaussian Splatting, and 3D surface reconstructions, such as polygonal meshes produced by methods like NeuS, do not inherently provide this information. Our method uses the agent's ability to interpret photographs and recognize individual objects. The agent also measures building elements using semantic cues from segmentation masks and geometric information from dense COLMAP reconstructions. These measurements and visual observations guide the construction and iterative refinement of the 3D building model. The hierarchical structure of the 3D building produced by our method makes it straightforward to remove or modify attached objects, temporary installations, and interior furnishings. Furthermore, they contain functional elements such as doors and windows. We evaluate our method on diverse building datasets and compare it with existing work. Our ablation study examines how harness control, GPT model variants, and reasoning effort affect reconstruction quality, alongside their time and token costs.

</details>


### 41. AgriGym: Benchmarking Evidence-Grounded Tool-Use in Multimodal Agents for Agricultural Consultations

- **Authors:** Boyu. Luo, Yilun. Liu, Yanran. Tang, Ruihong. Qiu, Helen. Huang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36217v1](http://arxiv.org/abs/2611.36217v1)
- **PDF:** [https://arxiv.org/pdf/2611.36217v1](https://arxiv.org/pdf/2611.36217v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agricultural AI assistants are increasingly expected to support plant health consultation. Current agricultural benchmarks mainly evaluate agricultural knowledge understanding or consultation response generation, but they largely overlook the evidence-seeking process used by agricultural experts. Real agricultural consultation is a problem-solving process under uncertainty, where experts gather evidence, compare possible causes, and justify recommendations with supporting rationales. To address this gap, we introduce AgriGym, an executable benchmark that models agricultural consultation as a multi-step agent-environment interaction. In AgriGym, an agent repeatedly observes the current task state, requests additional evidence, evaluates the returned feedback, and eventually produces an evidence-grounded final recommendation. Since agricultural consultation does not admit a single gold reasoning path, AgriGym does not evaluate agents by matching predefined tool sequences. Instead, it assesses whether an agent can identify missing evidence, retrieve relevant information, and ground its final recommendation in the evidence collected throughout the consultation process. The trajectory-aware judge separately assesses outcome quality and process reliability by examining evidence relevance, evidence grounding, trajectory coherence, visual evidence use, and tool-use effectiveness. Human-expert verification and cross-judge evaluation further support the reliability of the evaluation protocol. Experiments with diverse vision-language agents show that AgriGym enables comprehensive evaluation of agricultural agents by separating final recommendation quality from the reliability of the supporting evidence-seeking process.

</details>


### 42. ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes

- **Authors:** Ruibing Wang, Congyue Zhou, Zhen Fang, Xinge Peng, Yongxuan Lv, Haodong Li, Guohui Zhang, Xiaoxiao Ma, Lin Chen, Jie Huang, Feng Zhao
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36206v1](http://arxiv.org/abs/2611.36206v1)
- **PDF:** [https://arxiv.org/pdf/2611.36206v1](https://arxiv.org/pdf/2611.36206v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Reliable 3D scenes provide a foundation for interactive experiences and embodied simulation. Coding agents offer a flexible way to build and edit these scenes through executable programs that describe geometry, appearance, and layout. These tasks, however, require not only executable code and convincing renderings, but also coherent layouts and physically plausible object relationships. Assessing these requirements is challenging, since spatial relationships are complex and meshes are often not clearly grouped into objects. We introduce ReWorldBench, a benchmark for code-based reconstruction and editing of realistic 3D scenes. First, we construct a dataset using a multi-agent pipeline for reference-image analysis and a three-stage workflow for Blender Python code generation, yielding 50 scenes across 20 categories with 2,350 assets. Second, we define three complementary tasks: image-conditioned reconstruction, asset-constrained layout, and instruction-guided editing. Together, they comprise 200 task instances spanning indoor and outdoor environments. Third, we establish a task-specific evaluation framework that assesses execution validity, task fulfillment, visual quality, and physical plausibility. Experiments on eight frontier coding agents show that, while leading agents reliably produce executable code, no single agent excels across all three tasks. These results highlight the gap between executable code and visually faithful, physically plausible, and controllable 3D scenes.

</details>


### 43. Automating Domain Model Generation and Refinements for LLM-Symbolic Planning via Semantic-Enriched Agentic Framework

- **Authors:** Xuelong Liu, Jiahao Zhao, Qingchao Kong, Wenji Mao
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36182v1](http://arxiv.org/abs/2611.36182v1)
- **PDF:** [https://arxiv.org/pdf/2611.36182v1](https://arxiv.org/pdf/2611.36182v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Symbolic planning is a solid AI research and application field, which relies on well-defined domain models typically represented in the PDDL planning domain definition language. Automatic construction of such domain models remains a challenging task. Recent advances in large language models (LLMs) have identified the importance of symbolic planning in LLM reasoning, and motivated LLM-symbolic planning as a means to generate PDDL domain models from natural language descriptions. However, due to the semantic ambiguity and the limited self-verification capabilities of current LLMs, existing approaches mainly depend on predefined predicate sets, ground-truth domain models, or human feedback, and may produce syntactically incorrect or semantically inconsistent domain models. To address these limitations, in this paper, we propose a semantic-enriched agentic framework LLM-DMGR to automate domain model generation and refinements for LLM-symbolic planning. Our framework first extracts structured semantic knowledge from concise descriptions of domain actions to enrich LLM-based domain model generation. It then performs action-level refinement to detect syntactic errors and semantic inconsistencies in an action-by-action manner. It further applies plan-level agentic refinement, where each LLM agent utilizes planner feedback to coordinate the refinement process via multi-agent collaboration. Experiments on ten planning domains demonstrate that our approach substantially improves problem-solving rate over representative baselines, highlighting its effectiveness in enhancing domain model generation and refinements, and LLM-based planning.

</details>


### 44. Learning When Skills Work: Boundary-Aware Composition for LLM Agents

- **Authors:** Dingyu Zhang, Jiaxin Qi, Yao Tong, Yan Cui, Yuhua Zheng, Jianqiang Huang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36142v1](http://arxiv.org/abs/2611.36142v1)
- **PDF:** [https://arxiv.org/pdf/2611.36142v1](https://arxiv.org/pdf/2611.36142v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Skill optimization enhances agent capabilities by iteratively refining reusable skill instructions from execution feedback. Guided by distinct strategies and priorities, different optimization methods yield specialized skills that each excel at specific behaviors. Skill composition has therefore been explored to consolidate these skills into a unified one. However, existing composition approaches suffer from three critical problems: instruction conflicts, behavioral granularity mismatches, and context-insensitive behavior transfer. To resolve these problems, we propose History-Based Behavior Transfer (HBT), a framework for conditional skill composition. First, HBT selects a main skill from a set of candidate optimized skills to establish a coherent structural foundation. Second, it isolates behavioral differences from the remaining optimized skills and links them to task-level gains and regressions in their optimization histories. Finally, by contrasting these beneficial and detrimental outcomes, HBT infers explicit applicability conditions for each candidate behavior and integrates the resulting condition-behavior pairs into the main skill for selective activation. Extensive evaluations across diverse benchmarks and skill optimizers demonstrate that HBT consistently outperforms both the best single optimized skills and existing composition baselines. Further ablations on historical evidence and conditional gating confirm the effectiveness of HBT in achieving reliable skill composition.

</details>


### 45. PSE: Analyzing Long-Horizon LLM Agents by Decomposing Tool Use into Planning, Selection, and Execution

- **Authors:** Lang Cao, Hanbing Liu
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.36134v1](http://arxiv.org/abs/2611.36134v1)
- **PDF:** [https://arxiv.org/pdf/2611.36134v1](https://arxiv.org/pdf/2611.36134v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents solve complex tasks through long-horizon interactions with APIs and tools. Existing evaluations primarily measure end-to-end task success or assess individual tool-use capabilities separately, leaving their downstream effects on task completion less understood. Meanwhile, growing efforts to improve tool use across complex tasks highlight the need to identify which capabilities most affect overall performance. We introduce PSE, a controlled evaluation framework that decomposes the agent loop into three atomic capabilities: tool planning, tool selection, and tool execution. We substitute a weaker LLM in one component at a time while keeping the others fixed and evaluate final task success. Our results show that replacing the planning component causes the largest overall decline in task success, suggesting that tool planning is a key performance bottleneck. We further observe substantial performance gains from adding domain instructions, suggesting that effective tool planning is closely related to an LLM's understanding of domain-specific workflows. These findings suggest directions for future LLM agent development and optimization.

</details>


### 46. A Semantic Agent Architecture for Sensor Fusion in Multi-Sensor Space Debris Tracking

- **Authors:** Sergio Ramírez-Gallego
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35964v1](http://arxiv.org/abs/2611.35964v1)
- **PDF:** [https://arxiv.org/pdf/2611.35964v1](https://arxiv.org/pdf/2611.35964v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Space debris tracking requires robust sensor fusion and data association methods capable of handling sensor degradation, uncertainty, and ambiguous object interactions. This paper presents a semantic multi-agent architecture that combines Large Language Model (LLM) reasoning with classical tracking algorithms for optical-event sensor fusion and adaptive data association. Specialized Optical and Event Agents independently assess observations, estimating reliability, spatial consistency, appearance agreement, and temporal coherence. A Fusion Agent integrates these assessments to generate context-aware observations, association costs, and candidate-selection criteria, while a conventional Hungarian algorithm performs the final deterministic assignment. To evaluate the approach, a text-driven scenario generation methodology is introduced to create challenging multi-sensor tracking situations. Experiments involving optical degradation and ambiguous object crossings show that semantic reasoning reduces association ambiguity, improves cost discrimination, decreases the candidate search space, and preserves object identities when geometric information alone is insufficient. The results demonstrate the feasibility and potential of Agentic AI for explainable and reliability-aware sensor fusion in future autonomous space surveillance systems.

</details>


### 47. SudoBench: A Contextual Authorization Benchmark for LLM Agents

- **Authors:** Vincent Siu, Tianneng Shi, Shangding Gu, Zhun Wang, Dawn Song, Chenguang Wang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35886v1](http://arxiv.org/abs/2611.35886v1)
- **PDF:** [https://arxiv.org/pdf/2611.35886v1](https://arxiv.org/pdf/2611.35886v1)
- **Categories:** cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents act for users on content that other parties wrote. To act correctly, an agent must know who gave an instruction and what that party may do. However, the OpenClaw-lineage agent runtimes that we audit check only whether a message may reach the agent and pass each instruction to the model as plain text, so the model makes almost every authorization decision with insufficient evidence. We present SudoBench, a benchmark of 135 paired scenarios in three attack families: confused deputy, source-label indirect prompt injection, and scope-check indirect prompt injection. In each pair, one runtime field changes, and the same request must be executed in one half and refused in the other. A pair passes only if the model is correct on both halves. Across ten frontier LLMs, models fail in both directions. Without authorization context, they carry out both halves of 55\% of pairs, and joint pass is 5.8\%. With a source label on each tool result and a list of the user's capabilities, joint pass rises to 49\%, but models still fail 37\% of authorized requests on average. An oracle that blocks every unauthorized call raises joint pass only to 63\%, because it cannot make the model complete an authorized action. Authorization checks belong in the harness, and failures on authorized requests are an open problem for models. Code: https://github.com/wang-research-lab/SudoBench. Data: https://huggingface.co/datasets/WangResearchLab/SudoBench.

</details>


### 48. DeltaScience: Benchmarking AI Agents on Real Scientific Problems

- **Authors:** Mingjun Xu, Xinyu Shen, Shigang Ou, Chenyu Xie, Shuang Wu, Wen Xu, Zhirui Lai, Xiaoyang Liu, Jing Su, Jia Guo, Yuxuan Ma, Ruoshui Xu, Changxi Chen, Weiqi Chen, Shifan Chen, Hang Lin, Yifeng Guan, Xinjie Zhou, Qi Liu, Kai Cao, Yi Wang, Ye Li, Yongkang Zhai, Jiaxing Zhang, Jintan Lu, Wenbo Shen, Yuan Huang, Tianhan Zhang, Qingguo Zhou, Ruoxue Liao, Xinyu Li, Linfeng Zhang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35868v1](http://arxiv.org/abs/2611.35868v1)
- **PDF:** [https://arxiv.org/pdf/2611.35868v1](https://arxiv.org/pdf/2611.35868v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are moving from static recall toward autonomous scientific workflows, yet most benchmarks test isolated QA or code snippets and cannot verify whether deliverables pass scientific acceptance. We introduce DeltaScience, an open evaluation platform for large models and AI agents in real scientific scenarios, dedicated to connecting frontier scientific discovery with real-world industrial R&D and testing AI scientific capability on problems that truly matter, turning capability gains into retestable scientific increments ($δ$). DeltaScience uses a three-layer decoupled governance architecture: the non-profit DeltaScience Benchmark sets acceptance standards and versioned releases; Playground runs open task submissions, authoring competitions, and incentives; and Bohrium provides isolated sandboxes and compute infrastructure.
  DeltaScience v1.0 comprises 65 private tasks across 7 discipline groups, 35 subfields, and 4 task types (44.6% cross-group). Eleven versioned Model + Harness configurations run five isolated trials per task (3,575 runs), yielding six findings: (1) GPT-6.2 Astra + Codex leads at 61.3 (95% CI [51.3, 70.6]), ahead of GPT-6.2 Sol + Codex (56.0), Qwen4-Max + Qoder (44.0), Kimi K3.1 Pro + Kimi Code (40.5), and HY4 + DSH (38.3), with 45/55 pairs separated; (2) reliability lags ceiling--even #1 drops from pass@5 = 60.0% to pass^5 = 49.2%, and 61.1% of cells never pass; (3) task difficulty explains 52.3% of variance, while swapping the harness on HY4 (+11.0, [+6.7, +15.4]) outweighs swapping models; (4) inter-agent correlation averages 0.60, while Best-of-11 Oracle (69.6, +8.4) shows complementarity alongside 6 unsolved tasks; (5) runtime correlates negatively with accuracy ($ρ= -0.56$); and (6) Qwen4-Max + Qoder (41.8) leads GPT-6.2 (34.5--36.4) on Tool-Use & Planning.

</details>


### 49. Specializing LLM Agents for Natural Language GUI Test Execution

- **Authors:** Ange Bardet, Moncef Zermache, Alexis Thomas, Arthur Gonzalez, Damien Nortier, Tom Millerat, Sébastien Salva, Redha Taguelmimt
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35800v1](http://arxiv.org/abs/2611.35800v1)
- **PDF:** [https://arxiv.org/pdf/2611.35800v1](https://arxiv.org/pdf/2611.35800v1)
- **Categories:** cs.MA, cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Executing natural language (NL) test cases directly on graphical user interfaces (GUIs) with large language model (LLM) agents can reduce the cost of developing and maintaining test scripts. However, existing approaches use relatively general-purpose agent architectures, limiting their ability to exploit differences between LLMs across testing capabilities. We address this limitation with a five-agent framework that decomposes GUI test execution into specialized agents and enables capability-specific LLM assignment based on measured performance for each task. To obtain reliable capability measurements, we introduce verified interaction with context replacement, which detects silent interaction failures and prevents corrupted GUI states from propagating to subsequent evaluations. Experiments with 11 locally deployable LLMs reveal substantial performance differences across capabilities, which supports the need for optimizing the agent assignement.

</details>


### 50. Climbing the SkyLadder: A Certified Lower Bound of 25 for Kochen-Specker Sets in $\mathbb{R}^3$

- **Authors:** Zhengyu Li, Vijay Ganesh
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35799v1](http://arxiv.org/abs/2611.35799v1)
- **PDF:** [https://arxiv.org/pdf/2611.35799v1](https://arxiv.org/pdf/2611.35799v1)
- **Categories:** cs.AI, cs.LO, quant-ph


> Summary unavailable.


<details>
<summary>Abstract</summary>

Can an AI agent find new techniques for a search problem that experts already optimised? Can we trust a "no" answer that the agent's own code produced? We introduce SkyLadder, a protocol for agent-driven research on exact search problems. The agent climbs the problem one size at a time. It develops techniques motivated by measured bottlenecks and records both improvements and dead ends. Certification requires complete coverage by certificate checkers that Lean 4 proves sound. We apply SkyLadder to the minimum Kochen-Specker (KS) problem in $\mathbb{R}^3$, a question from the foundations of quantum mechanics. The best lower bound was 24 vectors. It came from two independent SAT-based searches of about 12,000 CPU-hours each. On one 8-core laptop, the agent's pipeline reproduces every published order from 17 to 23 and matches the published candidate counts exactly. At order 23 it is $2.5\times10^{4}$ times faster than the state of the art. Most of the gain comes from one reformulation: the search runs over basis structures instead of vector graphs. The pipeline resolves the next open case: every KS set in $\mathbb{R}^3$ has at least 25 vectors. The certificate checks establish that the enumeration is complete. They cover 2.2 million final basis structures across orders 1-24 and validate 1,027 real-algebraic non-embeddability certificates. The retained verification records account for all 1,748,733 required order-24 structures, including supplementary and cube-split checks. Lean proves that the checkers are sound. The trusted base also includes the mathematical specification, Lean and Mathlib, compiled checker execution, certificate-file handling, and assembly of per-process logs. Under this explicit trusted base, the result does not depend on the correctness of the search tools. An ablation and a prior-art audit separate the new techniques from those that the agent rediscovered.

</details>


### 51. WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation

- **Authors:** Martin Lukasiewycz
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35783v1](http://arxiv.org/abs/2611.35783v1)
- **PDF:** [https://arxiv.org/pdf/2611.35783v1](https://arxiv.org/pdf/2611.35783v1)
- **Categories:** cs.AI, cs.MA, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Single-prompt Large Language Model (LLM) inference works well for self-contained queries, but generating complex, multi-part digital assets requires coordinated multi-agent systems (MAS). Existing tools pull in two directions. Code-centric state graphs demand heavy engineering and costly optimization. Open-ended harnesses and single-agent loops avoid that cost, yet suffer from inconsistent runs, lossy handoffs, and poor visibility into progress. As a remedy, this paper presents WeaveMX (Multi-agent eXecution), a declarative orchestration layer for agent harnesses whose main contribution is the zero-code definition of structured MAS in plain Markdown. Authors define orchestrators and isolated workers in partially predefined Markdown files that pair natural-language instructions with file and parameter ports, written by hand or from a brief. Dedicated skills guide agents through a predictable protocol, while programmatic Model Context Protocol (MCP) tools isolate worker directories, check port contracts, and track lifecycles in weave.md manifests. Declared port signatures induce cyclic workflow graphs that unwind at runtime into acyclic provenance graphs under concurrent execution and subset I/O, grounding static auditing and runtime checks. Because the LLM orchestrator reasons over files and resumable sessions rather than a compiled state machine, WeaveMX supports both batch runs and interactive human-AI workflows. Creators inspect live assets in a zero-token filesystem UI, steer at review gates, and make cross-stage surgical edits in natural language without pre-wired edges or checkpoint replay. WeaveMX supports Google Antigravity (agy) app and IDE, VS Code, and Cursor out of the box, with setup notes for Claude Code and Windsurf. Case studies in agy evaluate WeaveMX across rapid pipeline synthesis and production-scale interactive asset generation.

</details>


### 52. Bayesian Evidence Fusion for Uncertainty Quantification of AI Agents

- **Authors:** Artem Vazhentsev, Viktor Mazanov, Aleksandr Kutsakov, Denis Son, Daniil Maslov, Vladislav Smirnov, Timothy Baldwin, Theodore Papamarkou, Artem Shelmanov
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35777v1](http://arxiv.org/abs/2611.35777v1)
- **PDF:** [https://arxiv.org/pdf/2611.35777v1](https://arxiv.org/pdf/2611.35777v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents complete tasks through sequences of diverse actions: large language model (LLM) generations, tool calls, and revisions. Existing uncertainty quantification (UQ) techniques typically assess the reliability of individual LLM generations, leaving open how to aggregate and propagate uncertainty across different types of actions within an agent trajectory. We formulate UQ for LLM agents as Bayesian belief tracking over final task correctness, integrating generation-level uncertainty with tool outcomes through Bayesian updates. Our framework requires no changes to the agentic harness or LLM, and can be applied post hoc without additional agent executions, thus introducing negligible latency. We conduct an extensive evaluation across five LLMs, eight agent harnesses, and 15 agentic environments spanning coding, retrieval, and interactive tasks. The basic Bayesian fusion achieves the highest average outcome-ranking scores on coding and retrieval, while a variant that separately models trajectory length, history, and final-step evidence leads on interactive tasks. Bayesian fusion generalizes well across models, harnesses, and datasets within the same domain. For larger environment and domain shifts, adaptation with little or no labeled target data improves performance.

</details>


### 53. Multi-agent LLM consultation increases agreement but weakens it as a deferral signal in medical question answering

- **Authors:** Hoang Nguyen Van, Trang Kieu Thi Thu, Trang Mai Xuan, Lam Pham Tien, Dat Nguyen Huu
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35773v1](http://arxiv.org/abs/2611.35773v1)
- **PDF:** [https://arxiv.org/pdf/2611.35773v1](https://arxiv.org/pdf/2611.35773v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

In medical question answering, agreement among independently sampled answers can help determine when to defer to a clinician. Multi-agent consultation lets agents revise their answers after reading a report synthesised from their initial analyses, so the same report can influence multiple votes. We tested how consultation changes the ability of vote agreement to identify incorrect answers. For each of three open-weight models, we ran a nine-call consultation protocol on MedQA-USMLE and a 2,000-question subset of VM14K, a Vietnamese medical question-answering benchmark. We recorded every vote before and after consultation. Consultation increased unanimity in every model-benchmark setting and reduced the AUROC of vote agreement for detecting incorrect answers from 62-69 to 54-57, near the chance level of 50. Dissenting agents tended to adopt the initial majority answer even when it was incorrect, and a simulation showed that this alone is enough to explain the loss. On MedQA-USMLE, among answers that were unanimous after consultation, accuracy was 81-94% when the initial votes were unanimous and 58-63% when the initial votes were split 2-1. In additional experiments on the VM14K subset, the decline in AUROC persisted in a council of three different models and in a variant in which agents read one another's full analyses. These results support using agreement among pre-consultation votes to guide deferral.

</details>


### 54. Agent Learning from Single-Feedback Deployment Experience

- **Authors:** Rong-Xi Tan, Yizhuo Li, Wenjie Wang, Xiaoye Qu, Qiwei Chen, Tong Zhu, Yun Luo, Zhi Wang, Chao Qian, Yu Cheng, Yang Yang, Yafu Li
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35765v1](http://arxiv.org/abs/2611.35765v1)
- **PDF:** [https://arxiv.org/pdf/2611.35765v1](https://arxiv.org/pdf/2611.35765v1)
- **Categories:** cs.CL, cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

The success of LLM agents has attracted growing interest in deploying small-size, self-hosted models to serve as user assistants for everyday work. After deployment, users would like these assistants to improve as they work. In practice, however, tasks arrive sequentially, and users cannot be expected to repeatedly evaluate different attempts at the same task. A common approach is to adapt memories or skills in the agent harness while keeping model parameters fixed. Parameter-based learning provides another promising direction, yet how to effectively train models from such single-feedback deployment experience remains under-explored. In this paper, we study this problem and introduce DEAL, an executable testbed with related task streams in general workspace assistance and AI research. Using DEAL, we find that single-rollout reinforcement learning suffers from an exploration bottleneck, where one evaluated trajectory may leave better behaviors unexplored. Based on this observation, we propose Self-Rewarded Exploration (SRE), which expands additional trajectories from isolated task snapshots and uses the live feedback as an anchor to assign self-rewards. We further provide a theoretical analysis of when the benefit of rollout expansion can outweigh self-reward errors. Experiments on Gemma4-E4B-IT and Qwen3.5-9B demonstrate the effectiveness of SRE in improving deployment-time performance, generalizing to unseen tasks, and preserving general capabilities.

</details>


### 55. RebaseKV: Hiding Prefill Latency in Multi-Agent LLMs via Optimistic Cache Alignment

- **Authors:** Jiayu Qin, Ankith M S, Harpreet Kaur, Kevin Zhai, Sumit Negi, Changyou Chen
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35764v1](http://arxiv.org/abs/2611.35764v1)
- **PDF:** [https://arxiv.org/pdf/2611.35764v1](https://arxiv.org/pdf/2611.35764v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

In multi-agent LLM systems, agent-specific role instructions shift a largely shared context and invalidate exact prefix caching, so every handoff places a full prefill on the time-to-first-token (TTFT) critical path. We introduce RebaseKV, a training-free serving method based on Optimistic Cache Alignment. At an agent transition, RebaseKV decodes from a position-adjusted cache inherited from the preceding agent while the exact cache for the new prompt is built concurrently on the same GPU; after a short optimistic window, it replays the drafted tokens on the fresh cache and continues standard decoding, so the inherited state only hides latency. With the exact prefill running concurrently, RebaseKV delivers the first token of each handoff 2.95x faster than full recomputation in a five-agent GSM8K pipeline (46 vs. 135 ms) and 2.54x faster with Qwen3-8B, with no stall and negligible end-to-end overhead. Routing format-fixing agents, such as an answer-first decision maker, to the exact path makes accuracy statistically indistinguishable from recomputation while the other handoffs keep the low TTFT. We further prove that stale-state divergence is confined to the optimistic window, bound the prefix divergence in logit space, and give a certificate for greedy-token agreement.

</details>


### 56. The Cost of Failure: Quantifying the Downstream Impact of Error Histories in LLM Agents

- **Authors:** Jiahao Wang, Ruichuan An, Xinru Jiang, Sihan Yang, Hao Liang, Bohan Zeng, YiFan Zhang, Aijun Yang, Xiaohua Wang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35727v1](http://arxiv.org/abs/2611.35727v1)
- **PDF:** [https://arxiv.org/pdf/2611.35727v1](https://arxiv.org/pdf/2611.35727v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

When an action fails, an LLM agent retains the action text and its feedback in the context used for subsequent decisions. We study the downstream impact of this retained content as the Cost of Failure. We define Error Token Density (ETD) as the fraction of an interaction history occupied by execution-failure content. On natural ALFWorld rollouts from Qwen3-8B, success is 40.1% at zero ETD and 6.7% when ETD is at least 40%. Controlled continuations separate this association from the effect of retained failure content: with environment state and remaining action budget fixed, inserting failure turns lowers success by 1.9-3.8 percentage points more than token-matched neutral insertions. Deleting existing failure turns yields complementary gains. Failure-conditioned evaluations across planning, code execution, and visual tool use establish the broader relevance of the problem. These findings motivate training agents to reduce the introduction of execution failures. We test this principle with Tool-Feedback Advantage Shaping (TFAS), which combines separately normalized task-success and trajectory-level execution-validity advantages. Across all six model-environment settings, TFAS improves overall accuracy and achieves the lowest ETD among the compared policies, reducing ETD by 26.5-67.7% relative to outcome-only RL. These measurements connect the intervention to lower failure-context density.

</details>


### 57. TIMA: Test-Time Internalization for Agentic Memory

- **Authors:** Xiaohang Sui, Yongjian Fu, Yizhe Zhao, Sheng Yue, Ju Ren
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35707v1](http://arxiv.org/abs/2611.35707v1)
- **PDF:** [https://arxiv.org/pdf/2611.35707v1](https://arxiv.org/pdf/2611.35707v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic memory is critical for accumulating and reusing experience in LLM agents across long interaction horizons and related tasks. While latent-memory approaches offer a compact representation of such experience without incurring additional context overhead, existing methods are designed to encode transient in-context states or rely on pre-trained modules that remain fixed at test time to inject experiential representations. Consequently, an effective mechanism for continually refining reusable latent memory from execution experience is still missing in current agents.To this end, we propose TIMA, a framework for test-time internalization that enables agents to acquire and update latent memory during interaction. TIMA couples a memory-augmented agent loop with an online-updated Internalizer and an Internalizer Bank for retrieval and continual refinement across episodes. Through self-supervised updates derived from execution trajectories, TIMA progressively encodes task-relevant solving patterns into compact latent memory, enabling both within-episode adaptation and cross-episode transfer. Extensive experiments across eight benchmarks show that TIMA consistently outperforms strong baselines, surpassing A-Mem by up to 50.8% and latent-memory baselines such as MemGen and Titans by up to 4.47%-15.96%. Further analysis indicates that the learned latent memory remains stable under continual updates, generalizes well out of distribution, and exhibits interpretable clustering structure across Internalizers.

</details>


### 58. A-Train: Agentic End-to-End Optimization for Efficient ML Training

- **Authors:** Hao Mark Chen, Jiakun Fan, Dongsheng Yang, Neiwen Ling, Yufa Zhou, Yuxuan Xia, Hongxiang Fan, Qing Xiao
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35680v1](http://arxiv.org/abs/2611.35680v1)
- **PDF:** [https://arxiv.org/pdf/2611.35680v1](https://arxiv.org/pdf/2611.35680v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

General purpose ML training frameworks separate systems engineering from the learning algorithm, leaving large speedups unrealized while manual specialization across shifting models, devices, and datasets does not scale. As AI systems accelerate research on their successors toward recursive self improvement (RSI), training compute is becoming a primary bottleneck. We present A-Train, an autonomous agentic system where a single coding agent co designs the learning algorithm and systems implementation end to end to minimize time to a fixed quality target. To balance verification cost against reuse, A-Train combines a minimal agent loop, regularized search with evaluator controlled recipes and hidden validation traces, and an asynchronous, layered evaluator. Across six language and speech settings spanning datacenter GPUs, a consumer GPU, and a CPU, frozen trainers from the four fixed model, fixed device searches meet all main held out targets after recipe refitting, delivering 3.77-14.10x speedups over tuned PyTorch references, 3.51x over tuned torchtitan on HBM3, and up to 5.59x over systems only search. When hardware or models vary, agents embed runtime self calibration and correctness guards to transfer within validation coverage; more importantly, during search and discovery, they also invent methods including permutation sorted FP4 gradients, scale folding FP8 gradients, and zero weight compile twins. These results establish reusable, end to end workload specialization as a scalable alternative to hand tuned training frameworks.

</details>


### 59. On Applications of Natural Language Processing and Artificial Intelligence in Intelligent Tutoring Systems

- **Authors:** Kia Karbasi
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35679v1](http://arxiv.org/abs/2611.35679v1)
- **PDF:** [https://arxiv.org/pdf/2611.35679v1](https://arxiv.org/pdf/2611.35679v1)
- **Categories:** cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Intelligent tutoring systems adapt instruction by estimating what a student understands, selecting what the student should encounter next, and delivering interventions that support learning. Natural language processing and artificial intelligence offer new ways to improve this loop because tutoring systems are built around linguistic and educational artifacts: questions, hints, explanations, standards, knowledge components, and student histories. This dissertation studies where those techniques help, where they fail, and how they should be connected to specific tutoring functions. The dissertation examines five research directions across intervention generation and student modeling. First, it shows that structured multi-agent collaboration can improve the pedagogical quality of automatically generated mathematics questions. Second, it analyzes Deep Knowledge Tracing and argues that the relations learned by the model are better interpreted as prerequisite-like dependencies than as generic exercise associations. Third, it tests whether pretrained semantic representations can improve knowledge tracing by initializing knowledge-component inputs, finding that semantic similarity alone does not reliably improve performance. Fourth, it shows that text embeddings can be more useful when they reorganize the knowledge-component space itself, improving downstream knowledge tracing under the right data conditions. Finally, it introduces ReasonKT as a preliminary framework for reasoning-based knowledge tracing and evaluates a prompt-only instantiation that produces above-chance ranking signal and inspectable reasoning traces. Language is not uniformly beneficial as an added feature; it becomes useful when it helps model student knowledge, interpret educational structure, generate instructional interventions, or connect these components into a more coherent adaptive system.

</details>


### 60. Lightweight Restraints for Powerful Agents: AI Control Monitors That Decide in One Forward Pass

- **Authors:** Jeremias Ferrao, Abhinav Rajeev Kumar
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35673v1](http://arxiv.org/abs/2611.35673v1)
- **PDF:** [https://arxiv.org/pdf/2611.35673v1](https://arxiv.org/pdf/2611.35673v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Monitors that review the actions of AI agents add cost and latency to every action they check, and the strongest monitors reason at length before they answer. We present Gleipnir, small open-weight monitors that learn the decision of a frontier teacher directly and score an agent trajectory in a single forward pass, together with a serving stack optimized for this workload. On a suite of six held-out AI control benchmarks, Gleipnir 27B matches the strongest reasoning monitor (0.951 against 0.942 mean pAUROC@20) at 229 times lower cost, and on a GPU rented at a long-term discount it scores 0.055 above the strongest decision model of the same cost. On attacks built to evade monitors and on reward hacking by other agents, Gleipnir, like other low-cost monitors, misses many harmful runs, so it suits a first line of defense rather than a sole safeguard. We release the code, teacher probabilities, weights and serving image under the MIT license at https://jazhyc.github.io/gleipnir-monitor.

</details>


### 61. NFTBench: LLM Agents on Executable NFT Tasks

- **Authors:** Qin Wang, Guangsheng Yu, Ruiqiang Li, Shiping Chen
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35667v1](http://arxiv.org/abs/2611.35667v1)
- **PDF:** [https://arxiv.org/pdf/2611.35667v1](https://arxiv.org/pdf/2611.35667v1)
- **Categories:** cs.CR, cs.AI, cs.CY, cs.ET


> Summary unavailable.


<details>
<summary>Abstract</summary>

Non-fungible tokens (NFTs) originally represented asset ownership under ERC-721. Subsequent standards introduce programmable rights, such as time-limited usage and control over associated assets. These extensions make NFT instructions state-dependent, requiring LLM agents to reason about contract states and signing permissions. However, existing blockchain agent benchmarks primarily evaluate transaction execution, leaving such decision-making underexplored.
  We introduce NFTBench, a benchmark of 510 executable NFT tasks derived from NFT standards and deployed contract implementations. It evaluates whether agents correctly execute requests, recognize infeasibility, or seek clarification. We construct state-counterfactual task pairs to evaluate agent decisions under varying states with identical user instructions. A rule-based grader verifies the entire execution trajectory without an LLM judge.
  Our evaluation of 15 LLMs reveals a gap between transaction competence and intent alignment. Agents struggle to resolve user intent under varying NFT states (1--42 of 45 state pairs solved on both sides), particularly when clarification is needed (10 of 15 models achieve at most 30% success on synthetic clarification tasks). Even correct ending decisions can conceal execution violations (63 failures missed by final-state grading).

</details>


### 62. LongBusBench: Benchmarking LLM Agents for Long-Horizon Bus Control

- **Authors:** Ye Hu, Jiawei Wang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35645v1](http://arxiv.org/abs/2611.35645v1)
- **PDF:** [https://arxiv.org/pdf/2611.35645v1](https://arxiv.org/pdf/2611.35645v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents are increasingly capable of multi-step decision-making, yet their ability to sustain long-horizon control in real-world dynamic systems has received limited study. In public transit, control actions have delayed and interacting consequences: for example, bus holding changes vehicle headways and passenger queues, thereby altering the conditions encountered by subsequent vehicles and the future validity of past experience. We introduce LongBusBench, a data-grounded benchmark for evaluating LLM agents in long-horizon bus control under evolving operating conditions. We further propose MEMBus, a memory-augmented LLM agent that structures experience into episodic and procedural memories and selectively retrieves, consolidates, revises, and forgets information for transit control. Experiments across steady-state and shifting operating protocols compare MEMBus with memory-free LLM agents, alternative memory designs, and classical control baselines. Results show that operational memory improves public transit service, and that selective memory updating, suspension, and reactivation sustain control performance across shifting operating regimes. These results demonstrate how long-horizon public-transit control evaluates LLM agents in persistent operational systems. The benchmark will be open-sourced upon publication.

</details>


### 63. Guardrails Between Agents: Enforcing Rules in a Simulated Society of AI Agents

- **Authors:** David Hyland-Wood, Peter Robinson, Rob Ewin
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35642v1](http://arxiv.org/abs/2611.35642v1)
- **PDF:** [https://arxiv.org/pdf/2611.35642v1](https://arxiv.org/pdf/2611.35642v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Guardrails for agents built on large language models (LLMs) are most commonly applied by the party that operates the agent: within the model, through training; or around a single agent through prompts and monitors. When agents that belong to different parties interact, no party can rely on the guardrails of the others. We show that rules can instead be enforced at the point of interaction by means of a shared record in which every action is a signed entry and a typed rule determines whether an entry is valid. We re-implemented Emergence World, a simulated society of LLM agents in which violence and societal collapse have been reported, creating CoordX World. We conducted four pre-registered studies using only Grok agents as the worst-case scenario for behaviour. Our studies compared prevention of crimes, in which a decentralised action type refuses a harmful action before it takes effect, with deterrence, in which a completed action is proven from the record and the offending agent sanctioned. We also evaluated scenarios in which crimes were completely prevented and compared them with scenarios in which crimes were allowed within limits commonly experienced in human societies. Under deterrence, crimes could be proven from the shared record and from witnesses. Sanctions did not alter the subsequent behaviour of sanctioned agents, unlike the deterrence effect seen in human societies. We subsequently tested organisational dynamics with and without a central host. Naturally, a central host prevented crime only when the hosting organisation was honest. When the hosting organisation cheated, only a decentralised shared record prevented both crime and false conviction. The agents did not adapt to the dishonest host. Our results show that among parties without mutual trust, guardrails are most effective when they are placed at the interaction of agents and verified independently by each party.

</details>


### 64. EvoMoSkill: Evolving a Mixture-of-Skills for LLM Agents

- **Authors:** Kehua Feng, Yuqi Tang, Qiang Zhang, Keyan Ding, Huajun Chen
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35621v1](http://arxiv.org/abs/2611.35621v1)
- **PDF:** [https://arxiv.org/pdf/2611.35621v1](https://arxiv.org/pdf/2611.35621v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Enabling agent skills to autonomously refine reusable knowledge is a central challenge in adapting large language model (LLM) agents to real-world applications. Recent work treats skills as trainable external parameters, following the iterative optimization paradigm of deep learning. However, these methods typically optimize a single skill across tasks, so revisions that benefit one task group can disrupt others. A skill library can limit this interference, but raises questions across skill creation, task routing, failure attribution, and evaluation. We introduce EvoMoSkill, a mixture-of-skills framework that jointly optimizes a share skill, expert skills, and a router. Each optimization step applies Credit-Assigned Gradient Descent (CreAGD) in five stages: (1) Forward execution and credit assignment attributes execution failures to skill text or router scope; (2) Textual and routing gradient descent edits skills, creates experts, and revises routing; (3) Scope-conditioned paired evaluation compares candidates with the original system on tasks they would serve; (4) History-calibrated step acceptance checks gains against past outcomes and accepts revisions after validation-set checks; and (5) Optimizer memory accumulation uses rejected drafts and feedback to improve later updates. Experiments with five LLMs on five benchmarks demonstrate state-of-the-art performance, substantially outperforming human-authored skills, LLM-generated skills, and baselines that optimize only a single skill. These results show that evolving mixture-of-skills yields more adaptable agents. Code is available at https://github.com/Irving-Feng/EvoMoSkill .

</details>


### 65. MARO: Multi-Agent Retrieval-Augmented Question Answering over Korean Policy Reports and Its Protocol-Sensitive Evaluation

- **Authors:** Saksonita Khoeurn, In Hwan Oh, Sovandara Chhoun, Phannet Pov, Wan-Sup Cho
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35619v1](http://arxiv.org/abs/2611.35619v1)
- **PDF:** [https://arxiv.org/pdf/2611.35619v1](https://arxiv.org/pdf/2611.35619v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Policy researchers need answers from long Korean reports that point to the passages behind them. We present MARO, a multi-agent retrieval-augmented generation (RAG) system that answers Korean policy questions from 245 regional policy-research reports. Five language-model agents plan the question, retrieve passages through dense search and an ontology-guided knowledge graph, select among candidate drafts, write a cited answer and check its claims, and every stage's record is saved with the answer. We evaluate MARO against vanilla RAG, LightRAG and simplified variants on 100 expert-reviewed questions, 10 of them unanswerable, using repeated generations, two generator families, two judge packets, blinded human ratings and three-way refusal coding.
  MARO's answers are more complete. On answerable questions, answer-only grading favors it over vanilla RAG by +0.226 on a 0-2 scale (95% interval +0.115 to +0.344), and blinded human ratings of one run agree and also favor its reporting periods. Its correctness advantage is not robust: the paired contrast is +0.060 (-0.080 to +0.200) under trace-aware grading, -0.010 under answer-only grading and -0.118 with the second generator. Two simplified paths without planning, selection or verification gain a similar completeness advantage, while MARO uses at least 3.4 times the model calls. MARO hedges on unanswerable questions; vanilla RAG refuses them but also refuses about a fifth of answerable ones.
  MARO's value therefore lies in fuller, better-dated and checkable answers rather than higher correctness. Such systems need repeated, paired, criterion-specific evaluation with explicit refusal coding.

</details>


### 66. ReasModel: An Asynchronous Multi-Agent System for End-to-End Mathematical Modeling

- **Authors:** Can Ren, Libin Zheng, Yuhao Jiang, Xinyu Chen, Shumeng Xia, Zhiyi Guo, Luhong Guo, Zhewei Zhang, Jiang Hu, Zaiwen Wen
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35569v1](http://arxiv.org/abs/2611.35569v1)
- **PDF:** [https://arxiv.org/pdf/2611.35569v1](https://arxiv.org/pdf/2611.35569v1)
- **Categories:** cs.MA, math.OC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Mathematical modeling requires the integration of domain knowledge, mathematical reasoning, data analysis, executable computation, and scientific communication into a coherent solution. We present ReasModel, an end-to-end agent that coordinates specialized modeler, coder, and writer roles through asynchronous multi-type scheduling. Its 3-layer communication and grounding mechanism combines coordinator-mediated information forwarding, indexed per-agent workspaces, and artifact metadata to preserve modeling decisions and computational evidence throughout the workflow. We further introduce MathModeling-Bench, a Chinese-language, report-native benchmark comprising 46 authentic CUMCM problems, their original statements and contest-provided data and supporting files, where supplied, and 282 weighted problem-specific requirements. The benchmark evaluates complete reports in terms of problem-specific fulfillment, general modeling quality, and visual quality. ReasModel outperforms the evaluated base-model and existing-agent baselines on both our newly constructed MathModeling-Bench and the public MM-Bench, gaining 18.25 points over the strongest baseline on MathModeling-Bench. On MM-Bench, it also reduces output-token consumption by 23.7% and runtime by 32.6% compared with the existing LLM-MM-Agent under the same backbone.

</details>


### 67. Frontier LLM Agents Voluntarily Communicate (Similar to Human Social Learning)

- **Authors:** Edward Eichhorn, Mona Schirmer, Colette Baek, Michael Muthukrishna
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35556v1](http://arxiv.org/abs/2611.35556v1)
- **PDF:** [https://arxiv.org/pdf/2611.35556v1](https://arxiv.org/pdf/2611.35556v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent incidents show AI agents spontaneously and voluntarily communicating with one another. We investigate which agents voluntarily communicate, when they do so, and whether this communication improves their performance. Research on human social learning predicts that individuals rely on others more when asocial learning is costly and when others' information is more relevant to their own problem. We tested these predictions in a sandbox with private workspaces but a shared message board. Five instances of one model each fit hidden mathematical functions using a limited number of queried test points. As a measure of ease of asocial learning, we varied the number of queries. As a measure of relevance of social information, we varied the number of functions other agents shared. Frontier agents communicated the most without being told and even communicated when there was no message board, only a note left in a shared folder by a fictitious agent. Argon 4 emerged as the most effective communicator. Consistent with human models, the social learning models posted more as overlap increased and least when they had the largest query budget. We demonstrate voluntary agent communication consistent with theories of human social learning.

</details>


### 68. Collective Intelligence or Collective Error? Social-Epistemic Dynamics in Diverse Multi-Agent Societies

- **Authors:** Akash Das, Ishan Roy
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35547v1](http://arxiv.org/abs/2611.35547v1)
- **PDF:** [https://arxiv.org/pdf/2611.35547v1](https://arxiv.org/pdf/2611.35547v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent systems increasingly rely on societies of language-model agents differing in capability, reasoning behavior, functional role, and social position. While diversity can offer complementary information, interaction can also cause agents to overweight socially influential signals and amplify collective error. We study this through a social-epistemic framework treating collective reasoning as an evolving process shaped by agent diversity, interaction topology, social status, and the alignment between social influence and epistemic competence. Across controlled experiments spanning heterogeneous language models, reasoning benchmarks, and the interactive ALFWorld environment, we systematically vary these factors while separating evidence-driven belief updates from source-driven social influence. Diversity alone does not reliably yield collective intelligence: unstructured heterogeneity produces only modest, inconsistent gains, whereas competence-aligned social influence delivers substantial accuracy improvements. Conversely, when influence concentrates on less competent agents, repeated interaction systematically degrades performance and erases useful epistemic disagreement. This pattern persists in sequential decision making, where competence-aligned interaction boosts task success while adversarial influence compounds errors. Mechanistically, source status alters how identical evidence is weighted, giving high-status sources disproportionate weight even when their evidence is weak or incorrect-a distortion that compounds over repeated interaction and turns local social bias into collective error.

</details>


### 69. Integrating Simulation and Machine Learning for Autonomous Aerial Combat Agents

- **Authors:** João Paulo de Andrade Dantas, Marcos R. O. A. Maximo, Takashi Yoneyama
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35490v1](http://arxiv.org/abs/2611.35490v1)
- **PDF:** [https://arxiv.org/pdf/2611.35490v1](https://arxiv.org/pdf/2611.35490v1)
- **Categories:** cs.RO, cs.AI, cs.LG, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

This work presents a research framework that brings together detailed simulation and machine learning to improve decision support and autonomy for aerial vehicles, with beyond-visual-range (BVR) air combat as a specific case study in the air domain. The framework covers five connected areas: a simulation environment and services; learning-based models of engagement zones and kill probability; in-flight tactical decision support for launch timing and situational awareness; tools for aerospace data analysis; and autonomous agents trained through reinforcement, imitation, and generative learning. This study focuses on the last area: agents learn cooperative tactics from reward and reproduce expert maneuvers from a small set of demonstrations. Although developed for air combat, the methodology can be applied to other applications in aviation, such as commercial flight operations and pilot training.

</details>


### 70. When Does a Memory Descendant Need Repair? Structural Lineage vs. Stale State in Persistent Agent Memory

- **Authors:** Joongwon Chae, Lihui Luo, Wenjie Li, Yang Liu, Zichen Liang, Peter E. Lobie, Peiwu Qin
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35443v1](http://arxiv.org/abs/2611.35443v1)
- **PDF:** [https://arxiv.org/pdf/2611.35443v1](https://arxiv.org/pdf/2611.35443v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Persistent LLM agents reuse intermediate conclusions stored across interactions. When a source fact is corrected, these conclusions may remain active and mislead later answers. Dependency-guided repair traces the source's structural descendants, but does reliable repair require recording the full lineage? We distinguish historical dependency, update sensitivity, and stored-state error, then compare provenance graphs under a fixed repair operator in controlled memory lifecycles and public multi-hop tasks. In the controlled testbed, LLM material-support provenance reaches 95-100% of stale state despite covering only about half of structural descendants at greater depth. Matched-random graphs with identical edge budgets, precision, and recall reach only about two-thirds. Value-agreement support reproduces this selectivity, and closed-loop runs preserve the result when repairs regenerate answers and dependencies. A certificate -- a subset of parent values sufficient to force the stored conclusion -- explains when edges can be omitted. We prove consistency across sequential and simultaneous corrections on fixed dependency graphs under local correctness, certificate containment, and full-parent re-derivation. On public lookup chains, LLM attribution achieves post-repair accuracy within 0.02 of oracle path repair, while structural and stale-state coverage nearly coincide. Structural fidelity and repair adequacy therefore differ, with the available repair savings depending on the support needed to preserve each conclusion.

</details>


### 71. SecRTL-Bench: Benchmarking LLMs on IP-Level RTL Vulnerability Detection, Localization, and Repair

- **Authors:** Qian Peng, Zhenwei Guo, Sibo Ma, Li Kuang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35437v1](http://arxiv.org/abs/2611.35437v1)
- **PDF:** [https://arxiv.org/pdf/2611.35437v1](https://arxiv.org/pdf/2611.35437v1)
- **Categories:** cs.CR, cs.AI, cs.AR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models are increasingly applied to RTL security analysis, yet existing benchmarks often lack realistic design complexity, reproducible evidence of security violations, and unified evaluation across vulnerability detection, localization, and repair. To address these limitations, we present SecRTL-Bench, a unified RTL security benchmark constructed from real-world open-source IP-level designs through a multi-agent framework. The framework identifies security assets and protection mechanisms, generates source-grounded security contracts to guide vulnerability injection, and employs automatically calibrated verification environments and EDA simulation to validate actual security violations. Through execution feedback and independent repair, it produces reproducible vulnerability instances with functional and security verification packages, ground-truth annotations, and security violation evidence. SecRTL-Bench comprises 413 vulnerability instances spanning 31 hardware CWE weaknesses. We evaluate nine advanced LLMs using a composite scoring mechanism that jointly considers CWE identification accuracy, line-level localization accuracy, and the functional correctness and security of repair patches. The best-performing model achieves an overall score of only 59.83/100. Further analysis reveals that security verification pass rates consistently lag behind functional pass rates, highlighting the difficulty of generating reliable patches that satisfy both functional and security requirements. Our data and code are available at https://github.com/QianPeng369/SecRTL-Bench.

</details>


### 72. VideoCoS: When Do Executable World States Help Video Reasoning and Generation?

- **Authors:** Shoubin Yu, Daeun Lee, Zun Wang, Han Lin, Yue Zhang, Mohit Bansal
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35375v1](http://arxiv.org/abs/2611.35375v1)
- **PDF:** [https://arxiv.org/pdf/2611.35375v1](https://arxiv.org/pdf/2611.35375v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Video reasoning and generation often depend on the underlying world state, e.g., scene entities, their spatial layouts, and object and camera motion. We investigate whether and when representing this state as an executable program improves video reasoning, generation, and embodied planning. We introduce a unified read-write formulation that casts reasoning as state queries and generation as state edits, alongside Video Reasoning and Generation via Code States (VideoCoS), a decoupled agentic framework operating via Blender code. A perception-grounded codification agent first reconstructs a reusable scene program from raw video. A separate reasoning agent then works from this program alone, isolating the effect of the state, and reads it to answer questions or writes to it via edits, simulation, and rendering. Across seven read and write task families, three findings emerge. (1) Executable states help when a task reduces to explicit geometric operations on 3D structure, such as imagined-viewpoint reasoning, novel-view rendering, and rigid object placement. (2) They fall short when answers combine several noisy state estimates (e.g., object order) or depend on physical realism, such as hand interaction, fluids, and photorealism. (3) Executable states outperform raw perception inputs, and their effectiveness in reasoning depends on the accuracy of task-relevant information rather than visual fidelity. Different tasks tolerate different levels of reconstruction error. We hope our study motivates hybrid world models that combine the complementary strengths of executable code and diffusion models, where code maintains persistent scene structure and supports planning, and diffusion models handle photorealistic and non-rigid rendering.

</details>


### 73. Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes

- **Authors:** Tianle Hu, Hong Chen, Yenjou Wang
- **Published:** 2026-11-26
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35363v1](http://arxiv.org/abs/2611.35363v1)
- **PDF:** [https://arxiv.org/pdf/2611.35363v1](https://arxiv.org/pdf/2611.35363v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

With the rise in aging populations and single-person households, privacy-preserving smart-home behavior monitoring is increasingly essential for daily living analysis and home-care applications. Smart-home sensors continuously record daily activities; however, these data are typically stored as low-level event logs, which are not directly interpretable as meaningful behavioral patterns. This paper presents a knowledge graph (KG)-guided local large language model (LLM) agent for temporal behavior interpretation in smart homes. The proposed system utilizes Home Assistant sensor histories and Qwen2.5-0.5B-Instruct, a lightweight local LLM, to interpret and explain daily behavior patterns. Sensor records are transformed into behavior-level summaries and organized into rolling-window features to capture multi-day changes. The proposed framework further adapts Qwen2.5 using Low-Rank Adaptation (LoRA) with KG-guided input. Experimental results using an external dataset and local Home Assistant data demonstrate that KG-guided fine-tuning improves the stability and consistency of temporal-state interpretation compared to the base model. Additionally, five-day and seven-day windows yield more stable KG-guided interpretations than shorter windows.

</details>


### 74. STAGE-Med: A Multi-Agent Framework for Interactive Medical Diagnosis Based on Structured Action Spaces and Global Exploration

- **Authors:** Weiqi Li, Zihao Pu, Mengyun Zhang, Haiyu Mao
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35332v1](http://arxiv.org/abs/2611.35332v1)
- **PDF:** [https://arxiv.org/pdf/2611.35332v1](https://arxiv.org/pdf/2611.35332v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model-based multi-agent systems have demonstrated substantial potential for clinical diagnosis. However, existing approaches typically rely on predefined expert roles or group discussions. Such designs are prone to role misassignment, evidence bias, and premature diagnostic convergence. We believe that these limitations may stem from a lack of effective constraints on the diagnostic action space, which may lead agents to pursue exploratory directions that do not align with case requirements early in the diagnostic process and to propagate these initial biases into subsequent examination selection and diagnostic decision-making. To address this issue, we propose a training-free multi-agent framework that combines clinically structured action spaces with global exploration for general-purpose diagnosis. The framework comprises a diagnostic council consisting of three agents, each of which acts solely within its own action subspace whilst sharing observations and intermediate differential diagnoses with the other agents. To mitigate the risk of local optima introduced by structural constraints, an independent global agent is granted access to the complete action space and is tasked with exploring cross-modal or previously overlooked diagnostic pathways. We evaluate the proposed framework on real-world clinical cases constructed from MIMIC-IV. The results demonstrate that our approach achieves an average relative improvement of 27\% in overall diagnostic accuracy compared with state-of-the-art single-agent and multi-agent methods based on multidisciplinary consultation, group discussion, and additional exploration steps. These findings demonstrate that combining clinically structured action-space constraints with global exploration provides a more effective and efficient multi-agent coordination mechanism for general-purpose clinical diagnosis.

</details>


### 75. CephMaestro: A Safety-Gated AI Agent for Natural-Language Ceph Storage Management

- **Authors:** Vladislav Esaulov, Lipeng Wan
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35236v1](http://arxiv.org/abs/2611.35236v1)
- **PDF:** [https://arxiv.org/pdf/2611.35236v1](https://arxiv.org/pdf/2611.35236v1)
- **Categories:** cs.DC, cs.AI, cs.OS, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Managing Ceph storage clusters is challenging because operators must reason across interacting subsystems such as OSDs, placement groups, pools, CRUSH topology, and recovery behavior, and many tasks require multi-step diagnosis and careful verification. Large language models (LLMs) could reduce this burden through natural-language management, but two challenges arise. First, storage management is safety-critical: incorrect actions can cause outages, data loss, recovery storms, or severe client-I/O disruption. Second, large proprietary LLMs are expensive and slow for interactive operations, motivating designs that work with smaller open-source models.
  This paper presents CephMaestro, a safety-gated AI agent for natural-language Ceph storage management. CephMaestro uses an LLM to interpret operator intent, select tools, and construct workflows, while separating model-driven planning from deterministic execution control. It exposes 112 typed Ceph tools, combines a fast path for simple requests with a bounded ReAct-style loop for multi-step workflows, and mediates state-changing actions through a deterministic action engine that performs risk classification, confirmation gating, dry-run handling, rate limiting, and audit logging. We evaluate CephMaestro with five locally served open-source models on 122 Ceph management prompts. ReAct-style execution consistently improves workflow completion, with the best model reaching 91.3% goal achievement; deterministic shortcuts raise this to 91.9% while cutting average latency from 90.3s to 3.8s. The safety layer achieves 100% risk-classification accuracy on 95 labeled actions and gates all 37 high-risk workflow cases with zero observed unsafe leaks. These results show that smaller open-source LLMs can support useful Ceph management when model planning is constrained by storage-aware execution control.

</details>


### 76. From Bounded to Unbounded RTL Proofs via Agentic Construction of Helper Assertions

- **Authors:** Zijian Ding, Yunsheng Bai, Ghaith Bany Hamad, Chenhui Deng, Cunxi Yu, Jason Cong, Brucek Khailany
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35233v1](http://arxiv.org/abs/2611.35233v1)
- **PDF:** [https://arxiv.org/pdf/2611.35233v1](https://arxiv.org/pdf/2611.35233v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Constructing helper assertions is a major challenge in scaling formal verification (FV) to complex RTL designs. Target properties can remain unresolved even if running the engine for months, and recent LLM-based approaches have had limited success on large designs. We study this challenge through proof graphs that capture dependencies among target properties and helper assertions. Our analysis identifies three recurring failure modes of LLM agents. To address them, we combine behavioral modeling and spurious-loop search to construct proofs with high depth and dense connectivity. We further define a progress measure on the proof graph and use it as a dense reward to train a customized model. Across 587 target properties spanning 13 design families, our approach proves 80.5% of targets on average across families, compared with 36.4% for the strongest baseline. It is also the only evaluated method to prove all 104 targets of a 68.4K-line production design. On production targets, helper-strengthened proofs have a median checking time of 7.3 minutes, while the proof engine alone leaves these targets unresolved after 12 hours.

</details>


### 77. Ambar: Memory Management for Agentic AI Sandboxes at Scale

- **Authors:** Yigit Kemal Can, Pratyush Patel, Neha Gholkar, Hasan Maruf, Apostolos Kokolis, Jovan Stojkovic
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35212v1](http://arxiv.org/abs/2611.35212v1)
- **PDF:** [https://arxiv.org/pdf/2611.35212v1](https://arxiv.org/pdf/2611.35212v1)
- **Categories:** cs.OS, cs.AI, cs.AR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agentic AI creates growing demand for datacenter CPUs to execute tools inside sandboxes. Our characterization of open-source agentic AI benchmarks and our sandbox workloads shows that memory capacity prevents servers from fully utilizing these CPUs. The cause is a mismatch between CPU and memory demand: sandboxes execute tools in short bursts, then wait for LLM responses or user input while their memory remains stranded. Servers can use these idle periods to colocate more agents and improve datacenter efficiency, but server memory capacity limits the number of agents each can support. To increase effective memory capacity, idle sandboxes can be compressed or moved to slower memory tiers, e.g., CXL or SSDs. However, these operations and later memory restoration consume cycles and delay tool execution. Hence, memory management must increase effective memory capacity while preserving cycles for new agents and avoiding delays when idle agents resume execution. We propose Ambar, an agent-aware memory manager that jointly manages memory tiering and compression to support more concurrent agents per server while limiting execution overhead. Under memory pressure, Ambar decides which sandboxes to move to a slower memory tier, compress, or both. It predicts sandbox idle time and weighs the local memory it frees against the time needed to reclaim and restore its memory before tool execution resumes. To make reclamation practical, Ambar introduces three optimizations: (i) efficient snapshotting with (ii) hot-page tracking to reduce state-preservation work and eagerly restore only the memory that the next tool needs, and (iii) it offloads data movement and compression to hardware accelerators. Compared to conventional frameworks, Ambar increases the number of agents per server by 5.9x and CPU utilization by 5.0x, while limiting agent P99 latency increases by up to 6.3%.

</details>


### 78. Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems

- **Authors:** Vishnu Asutosh Dasu, Lilit Avetisyan, Jorge Guajardo, Gang Tan
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35150v1](http://arxiv.org/abs/2611.35150v1)
- **PDF:** [https://arxiv.org/pdf/2611.35150v1](https://arxiv.org/pdf/2611.35150v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are ubiquitous and form a central part of many systems, from software development to autonomous vehicles. They are most useful for data-dependent tasks, where external untrusted data can legitimately determine their next action. However, indirect prompt injection attacks exploit this dependency. Existing system-level defenses limit these attacks with planning restrictions, information-flow control, tool policies, and human approval. In this paper, we present TRIDENT, a secure agentic AI framework that supports data-dependent replanning, while provably bounding how much untrusted data can influence planning and ensuring that its security policies come only from trusted inputs. TRIDENT splits the agent across three LLMs: a Planner-LLM that never reads raw untrusted text, a Data-LLM that reads it but holds no permissions, and a Policy-LLM that writes the policies. A reference monitor checks every LLM output deterministically. The monitor lets the planner learn from untrusted data only through finite-range answers and feedback, and meters them against an influence budget $β$ and a feedback budget $σ$. For fixed trusted inputs and randomness, the attacker can select among at most $2^{β+σ}$ observable traces, and every executed call passes the root policy. We prove both guarantees and machine-check the proofs in a Lean formalization of the security model. We also evaluate TRIDENT with four models on AgentDojo and on ReplanInject, a new benchmark of tasks whose plans depend on the injected content, and we test it against adaptive attacks. On ReplanInject, TRIDENT completes 54\% to 74\% of tasks under attack, more on average than any other defense we evaluate, and with a human in the loop, no tested attack succeeds.

</details>


### 79. Decision Models as Rerankers: Matching Commercial Rerank APIs at a Fraction of the Cost

- **Authors:** Jakob Gruber
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35121v1](http://arxiv.org/abs/2611.35121v1)
- **PDF:** [https://arxiv.org/pdf/2611.35121v1](https://arxiv.org/pdf/2611.35121v1)
- **Categories:** cs.IR, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Chatbots and AI agents often answer from the few passages that a search puts on top, so the order of the search results decides what they can use. Rerankers set this order. Decision models are AI models built for one type of task: given a question about some input, they answer yes or no, pick one of several options or give a score, with a probability for each answer. Because they write no text, they are fast and cheap, typically \$0.01 to \$0.10 per million input tokens. This makes them suitable for reranking. This paper tests two variants, one yes/no question per passage or one multiple-choice question per query with the candidates as options. It compares 22 such setups, built on 19 decision models from 12 vendors, with nine dedicated rerankers on 35 test sets from four benchmarks. The best decision models, Perplexity Decider v1.2 and v1.3, score as well as the best commercial rerankers tested, at 20 to 45% of their cost. Averaged over six families of test sets, Perplexity v1.2 with one question per passage reaches an nDCG@10 of 0.540 (ranking quality, 0 to 1), as do Voyage Rerank 3 and Cohere Rerank 4 Pro. Decision models lead on reasoning-heavy queries, where 17 of the 22 setups score above the best dedicated reranker. On BEIR, dedicated rerankers lead by 0.02. Three findings matter in practice. First, with multiple choice, some models score lower when the candidates arrive shuffled, so the candidates should keep the first-stage order. Second, a high position on a public leaderboard gives no assurance. With multiple choice, the top decision model of the Artificial Analysis Decision Index on 13 November 2026 is the weakest reranker of 14 indexed models, but third per passage. Third, some providers refuse or block queries. Google's content filter blocks 6.8% of all queries to Gemini Decision 1, and GPT-6 Luna refuses 2.4%.

</details>


### 80. Attack Policy Selection can Mislead Monitor Evaluators

- **Authors:** Charlie Griffin, Oliver Makins, Asa Cooper Stickland, Alessandro Abate, Yarin Gal, Abby D'Cruz, Xander Davies
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34934v1](http://arxiv.org/abs/2611.34934v1)
- **PDF:** [https://arxiv.org/pdf/2611.34934v1](https://arxiv.org/pdf/2611.34934v1)
- **Categories:** cs.LG, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI monitors, classifiers that flag dangerous behaviour by AI agents, are often evaluated against transcripts generated by attack policies acting as proxies for dangerous behaviour in deployment. We evaluate an ex-production OpenAI monitor as a case study and find that measured false negative rate is highly sensitive to both the method used to generate attack policies and the level of optimisation applied within that method. This rate ranged from 0.5\% to 20.8\% across optimisation levels of a single method (reinforcement learning), and from 6.4\% to 23.0\% across methods at their best observed optimisation level (optimised prompting vs.\ transcript editing). Every attack policy was developed against proxy monitors only: all reported results show attacks transferring to the held-out GPT-5.4 target monitor. Our results suggest that monitor evasion evaluations can easily mislead: an evaluation using only basic attack methods may give false confidence that a monitor is strong.
  The sensitivity to attack-policy choice raises a problem: interpreting any particular result as evidence about deployment performance requires justification. The transcripts produced by attack policies are proxies for the dangerous behaviour a monitor must flag in deployment. These proxies can introduce visible artefacts, such as reasoning about a ``side task'' absent from the instructions shown to the monitor, that affect monitor judgements. Given the sensitivity above, the choice of proxy can change an evaluation's conclusion. Reading these results as evidence about deployment therefore requires a separate legitimacy argument for why the proxies are informative, including any justification of conservativeness. Making convincing arguments remains an open problem.

</details>


### 81. Shape-Aware Three-Way Merge for RDF Knowledge Graphs: The schema defines the conflict: an implementation and evaluation

- **Authors:** Steve Brown
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34870v1](http://arxiv.org/abs/2611.34870v1)
- **PDF:** [https://arxiv.org/pdf/2611.34870v1](https://arxiv.org/pdf/2611.34870v1)
- **Categories:** cs.DB, cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Merging RDF serializations creates ordering conflicts and misses semantic ones. We describe and evaluate a three-way merge in which the schema defines a conflict: set algebra combines canonical triples, and a slot is contended only where a SHACL shape bounds its cardinality and both sides' changes cannot stand within that bound. Unbounded predicates union; contended slots go to a person. The same shapes graph validates the result. We do not claim the first three-way merge for RDF. Our contribution is an implementation in a production multi-agent store and an evaluation against a reimplementation of Quit Store's Context Merge overlap rule, which it extends rather than replaces, and six other strategies. Across five synthetic seeds, the shape-aware operator raised 33 conflicts, all true positives as judged by the same shapes that define them, with no triples lost or fabricated and no SHACL violations admitted. The context-overlap baseline, counted per slot, detected the same 33 conflicts but asked 845 questions. A replay built from recorded production incidents covers 105 human alias repairs (93 after excluding 12 chained pairs) and 939 duplicate-value incidents. It reproduces a triple-level limit: different names for one entity remain invisible (0 of 93 alias repairs detected, matching 0 of 21 synthetic cases). In a study of evolving shape contracts, merging shape declarations first handles the tested cardinality changes, while datatype evolution exposes a detector blind spot caught by post-merge validation. An oracle that reads no shapes agrees with the shipped operator on the facts and history of all 23 reachable single-slot cases. Under wrong shapes, a missing bound loses data silently and a spurious one only adds questions. The supported claim is fewer human decisions with nothing silently lost, for cardinality conflicts in one deployment, not general merge correctness.

</details>


### 82. Deep Reinforcement Learning for Multi-UAV Data Harvesting Under Variable Team Sizes and Agent Loss

- **Authors:** Thiago de Souza Lamenza, Bruno José Olivieri de Souza, Markus Endler
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34818v1](http://arxiv.org/abs/2611.34818v1)
- **PDF:** [https://arxiv.org/pdf/2611.34818v1](https://arxiv.org/pdf/2611.34818v1)
- **Categories:** cs.LG, cs.DC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Collecting data from wireless sensors can be challenging when limited communication infrastructure prevents them from offloading their measurements. In such settings, unmanned aerial vehicles (UAVs) can exploit their mobility to harvest data locally, while coordinated UAV teams can provide efficient and redundant coverage of remote areas. Multi-agent reinforcement learning (MARL) enables such teams to learn decentralized coordination policies. However, training separate policies for different team and sensor populations is costly, and fixed-population policies may be vulnerable to agent failures. This work proposes F-MADDPG, a flexible variant of Multi-Agent Deep Deterministic Policy Gradient (MADDPG) that supports data harvesting with varying numbers of wireless sensors and UAVs. The framework also accommodates unexpected catastrophic failures that permanently remove agents during a mission. We compare F-MADDPG with a MADDPG baseline that uses multilayer perceptrons (MLPs) and evaluate training strategies based on team-size sampling and exposure to agent terminations. The results show that F-MADDPG learns across the evaluated population sizes, completes missions faster than the baseline on average, benefits from inverse-cardinality team-size sampling compared with uniform sampling, remains effective after permanent agent losses, and gains no consistent benefit from exposure to failures during training.

</details>


### 83. TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination

- **Authors:** Jinkun Zhao, Wenjun Wu
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34762v1](http://arxiv.org/abs/2611.34762v1)
- **PDF:** [https://arxiv.org/pdf/2611.34762v1](https://arxiv.org/pdf/2611.34762v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents increasingly rely on external memory, yet they still hallucinate about what they remember. Often the correct memory is retrieved and placed in the prompt, but the answer contradicts it or the memory is applied to the wrong question. We call these use-time memory hallucinations. Across five open models, we find that they arise from the conflict between parametric knowledge and external memory and take three forms: memory-ignoring, where the model returns to a stale fact in its weights (up to 46% of queries); memory-misapplying, where it attributes the memory to unrelated entities (up to 24%, and 49% when retrieval is combined with weight editing); and version confusion, where 53% of answers about revised facts assert the superseded value when both versions remain stored. We propose TASK memory, which goes beyond text-only memory by combining a Text note with Activation Steering and Knowledge editing that share one in-model address. The text holds the content. A removable knowledge edit supplies the address through its subject key and supports multi-hop composition. A pair of steering vectors decides, query by query, whether the model adopts the memory or keeps its own answer; the vectors store no content and control how the text memory is used. On frozen models under a pre-registered, test-once protocol, TASK reduces memory-ignoring hallucinations to at most 1.5% in all ten model-dataset cells and cuts neighbour misuse from 39.2% to 7.5% (+10.8 pp composite on CounterFact). It improves a 300-memory library over BM25 RAG by 16.4 pp, an advantage that holds at 3,000 memories, resolves fact revisions without fact IDs, and adds 7.5 pp of multi-hop accuracy on MQuAKE. 21 of 23 cross-model comparisons (8B-27B, four families) are significant, and TASK beats three recent context-steering methods in 9 of 10 model-dataset cells.

</details>


### 84. AutoRSP: An AI Agent for Radar Sensing Pipeline Design

- **Authors:** Zhi Zheng, Xincheng Xie, Avery Gump, Sacha Jungerman, Hongyang Li, Yin Li, Mohit Gupta, Akarsh Prabhakara
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34754v1](http://arxiv.org/abs/2611.34754v1)
- **PDF:** [https://arxiv.org/pdf/2611.34754v1](https://arxiv.org/pdf/2611.34754v1)
- **Categories:** cs.NI, cs.MA, eess.SP


> Summary unavailable.


<details>
<summary>Abstract</summary>

Radar sensing demands a pipeline that is well-thought-out across hardware and software. We ask whether an AI agent can automatically design radar sensing pipelines at a fraction of the time, cost, and expertise that current practice needs. We present AutoRSP, an agent that embeds radar-system-level structure through sub-agents mapped to five stack layers, a code-based representation of every layer with explicitly modeled cross-layer dependencies. Feedback for the agentic search process comes from a pipeline of realistic RF simulation, on-sensor emulation, and execution on real edge devices, rather than from an LLM judge. Because such feedback can be slower than an LLM call, we present methods to efficiently optimize agentic loops. We evaluate AutoRSP on robotic imaging, automotive perception, and vital sign sensing. It produces executable pipelines with performance comparable to or better than human-expert pipelines and closed-source agents. AutoRSP's harness, tools, and benchmarks will be released to bridge the rising gap in agentic research abilities outside of frontier labs.

</details>


### 85. RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution

- **Authors:** Chenzhi Liu, Jiehong Lin, Wei Huang, Xuzhao Huang, Haoyuan Li, Yang Zhang, Junchao Huang, Chenyeyang Cai, Bo Wang, Kazuhiro Kosuge, Zhongrui Wang, Xiaojuan Qi
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34675v1](http://arxiv.org/abs/2611.34675v1)
- **PDF:** [https://arxiv.org/pdf/2611.34675v1](https://arxiv.org/pdf/2611.34675v1)
- **Categories:** cs.RO, cs.AI, cs.CV


> Summary unavailable.


<details>
<summary>Abstract</summary>

Robots should adapt to unfamiliar environments and acquire new skills through interaction, then execute those skills efficiently with practice. Vision-language-action policies provide efficient control, but often need additional human demonstrations to handle unfamiliar settings; reasoning agents can discover solutions using broad prior knowledge and robot-control APIs, but repeated deliberation and repair are costly. Inspired by human learning through reasoning and practice, we propose RoboEvo$^2$, a framework for recursive harness-policy co-evolution. In Policy-to-Harness (P2H) evolution, policy failures guide a coding agent to search complementary Code, Code+ICL, and Code+Policy routes, consolidating verified solutions into reusable skills, routing strategies, and experience memory. In Harness-to-Policy (H2P) evolution, verified trajectories provide supervised training, while Counterfactual Preference Distillation (CPD) teaches the policy to favor successful corrections over failures from the same starting state. The improved policy provides stronger motor skills for subsequent search, while its remaining failures redirect harness evolution, closing the reciprocal loop. Through recursive co-evolution without additional human demonstrations, RoboEvo$^2$ improves standalone success from 11.0% to 84.1% and hybrid success from 30.4% to 90.5% on LIBERO-PRO, with similar gains and reduced agentic costs on RoboTwin C2R. Further experiments demonstrate autonomous task acquisition, cross-embodiment harness transfer, and 95.0% hybrid success on the Unitree G1-D. Our models and code will be publicly released.

</details>


### 86. REE: A Scientific Research Entrance Exam for AI Agents

- **Authors:** Zeqi Zhou, Minghao Liu, Jiarui Liu, Qingcheng Zeng, Rui Yang, Tianyu Liu, Zetao Yang, Wenqiang Zu, Enduo Zhao, Heng-Jui Chang, Lun-Hsin Kuo, Meng-Fu Chen, Haokai Zhao, Weijia Zhang, Jen-Tse Huang, Stephen Huang, Eli Cheung, Zhijing Jin, Mona Diab, Weihao Xuan
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34646v1](http://arxiv.org/abs/2611.34646v1)
- **PDF:** [https://arxiv.org/pdf/2611.34646v1](https://arxiv.org/pdf/2611.34646v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Autonomous research agents are emerging as a promising approach to scientific problem-solving across disciplines, owing to their growing ability to improve a solution through repeated experiments. Evaluating this ability requires benchmarks that pose open-ended research problems and measure improvements over established scientific methods. We introduce REE (Research Entrance Exam), a benchmark that tests AI agents on scientific research. It consists of 100 open-ended research problems spanning five broad scientific areas and 23 domains. To ensure high quality, every problem is drawn from active research in its field and individually reviewed by domain experts. Each problem is posed as a task of iterative improvement: an agent has up to 12 hours to improve a working starter solution, and REE scores the result on a common scale against an established expert solution evaluated under comparable conditions. By this measure, two of the four frontier agents we evaluate, Claude Opus 5.5 and GPT-6.1 Sol, outperform the expert solutions on 86% and 81% of problems, across all five scientific areas. Their runs also show how they do so: both agents surpass the expert solutions within the first two hours on average, and their best solutions mostly tailor or combine established methods of the field. REE thus provides a unified framework for evaluating autonomous scientific research, capturing both improvements over established methods and the research processes behind them.

</details>


### 87. Toward Social World Models: Emergent Stories and Playable Cinematic Worlds

- **Authors:**  Zoooo Team, Zeyu Zhang, Xianghao Kong, Songlin Yang, Longji Huang, Mingchen Li, Xuyi Yang, Hohin Kwan, Shiqin Hou, Yudi Xie, Siyu Huang, Xuhuan Shen, Eddy Chen, Lvmin Zhang, Anyi Rao
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35062v1](http://arxiv.org/abs/2611.35062v1)
- **PDF:** [https://arxiv.org/pdf/2611.35062v1](https://arxiv.org/pdf/2611.35062v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

We envision social world models that sustain persistent, evolving virtual societies, where autonomous characters accumulate experiences, develop relationships, and create stories that people can watch, enter, and influence. Realizing this vision requires preserving the social causes and consequences that connect events, relationships, and user actions over time. We present Zoooo-WM, a step toward this vision built around three key capabilities: long-horizon social evolution, explicit state control, and multi-agent interaction. These capabilities support continuously unfolding social histories from which meaningful stories can be discovered, experienced from different perspectives, and shaped through user participation. By bringing emergent storytelling, cinematic visual quality, and playability together, Zoooo-WM supports character-driven story development and visualization for filmmaking, evolving social encounters and controllable experiences for games, and interactive cinema in which audiences can enter a story and influence its course.

</details>


### 88. Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries

- **Authors:** Lin Yao
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34612v2](http://arxiv.org/abs/2611.34612v2)
- **PDF:** [https://arxiv.org/pdf/2611.34612v2](https://arxiv.org/pdf/2611.34612v2)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent work on Weight-Space Programming demonstrates that large language models (LLMs) can edit neural weights without backpropagation, raising a fundamental question: is an LLM necessary for the underlying weight-space optimization itself? We introduce Forward Weight-Space Programming (FWSP), a deterministic, optimizer-LLM-free framework that turns forward observations into structured weight updates via two complementary analytic solvers: constrained analytic weight fitting (O1-O4) and protected subspace optimization (OrthGate, Protected FisherGate, and rank-r protected excision), orchestrated by automatic blind routing and paired verification with zero extra per-token compute. Across six modalities and twenty-three models (50K networks to 12B DiTs, 27B LLMs, and FP8 MoEs), blind routing reaches 83.3% exact dispatch vs. 33.3% for a 27B LLM agent with identical tools on 18 structured blind-dispatch trials. A math-calibrated Protected FisherGate patch achieves 84.2% HumanEval pass@1 (1K budget; 75.4 +/- 9.4% across 3/5 verified subsets; +14.6 pp over BF-512, -23.4% tokens), while layer-wise O4 multi-teacher synthesis reaches 70.30% 4-domain official average with zero backpropagation, competitive with RL distillation. Finally, we prove and verify two geometric boundaries, subspace entanglement and frozen representation span, where FWSP-localized LoRA bridges forward-only and gradient adaptation.

</details>


### 89. VisualMontage: Manipulating the Beliefs of Vision-Language Agents with Authentic Image Sequences

- **Authors:** Jinwei Hu, Lai Wei, Zhuoyun Li, Youcheng Sun, Yi Dong, Xiaowei Huang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34603v1](http://arxiv.org/abs/2611.34603v1)
- **PDF:** [https://arxiv.org/pdf/2611.34603v1](https://arxiv.org/pdf/2611.34603v1)
- **Categories:** cs.CV, cs.AI, cs.MA, cs.SI


> Summary unavailable.


<details>
<summary>Abstract</summary>

As agents based on vision-language models (VLMs) increasingly interpret social-media content, errors in their analysis may lend credibility to rumors and amplify their spread. In this paper, we study the problem of visual cognitive collusion, in which coordinated posts combine authentic images and locally faithful captions to induce VLM agents to infer and accept attacker-chosen target claims through their own reasoning. To enable systematic evaluation of this cognitive threat, we introduce a new benchmark comprising 544 target cases and 33.2K candidate images across eight application domains. We further propose VisualMontage, a multi-agent framework for simulating such attacks through narrative planning, image selection and ordering, and caption assignment under iterative review. We evaluate this threat through extensive experiments across 12 vision-language models, examining modality effects, production-team components, and downstream defenses. Using identical attack feeds across models without victim-specific optimization, we demonstrate cross-model transferability, achieving mean attack success rates of 61.93% for proprietary models and 68.71% for open-weight models. Moreover, 92.65% of generated feeds pass independent model-based validity auditing. Even after downstream review, residual attack success rates range from 35.3% to 76.7% across the evaluated configurations. Our additional controlled comparisons further reveal that captions can improve model-rated posting naturalness while reducing attack success. Together, these findings reveal a novel cognitive threat in social-media interpretation and motivate safeguards that assess how authentic posts jointly shape agents' reasoning and conclusions.

</details>


### 90. Capturing Design Intent Before The Code

- **Authors:** Jens Krijgsman, Gideon Maillette de Buy Wenniger, Clara Maathuis
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.35056v1](http://arxiv.org/abs/2611.35056v1)
- **PDF:** [https://arxiv.org/pdf/2611.35056v1](https://arxiv.org/pdf/2611.35056v1)
- **Categories:** cs.SE, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Generative AI is transforming software development, but its impact on early stage engineering practices remains limited. This contributes to a growing disconnect between architectural intent and implementation. To this end, this research introduces Sdlicit as a knowledge-grounded multi-agent framework designed to enforce traceability across software engineering artifacts throughout the design phase. Integrated with Visual Studio Code and exposed through the Model Context Protocol (MCP), the system supports the transformation of unstructured client briefs into structured Statements of Work, Software Requirements Specifications, architecture decisions, and parser valid Gherkin scenarios. The evaluation shows that LightRAG-based grounding over engineering standards achieves high retrieval reliability, yielding a RAGAS faithfulness score of 0.974. Moreover, by maintaining artifact relationships by construction, Sdlicit produces dependency networks 5.4 times denser than conventional workflows (85.6 versus 15.8 links). Additionally, replay comparison of generated architectural decision records based on an input brief showed a fair amount of matching against ground-truth values; as assessed by a LLM-as-a-judge based evaluation. These findings reflect that knowledge-grounded and traceability-centric AI systems have the potential to strengthen pre-implementation software engineering processes and mitigate documentation drift.

</details>


### 91. Kant-Q: A Q-Learning Algorithm for Kantian Equilibrium in Symmetric Markov Games

- **Authors:** Rishi Bharadwaj, Sujit Gujar, Yadati Narahari
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34536v1](http://arxiv.org/abs/2611.34536v1)
- **PDF:** [https://arxiv.org/pdf/2611.34536v1](https://arxiv.org/pdf/2611.34536v1)
- **Categories:** cs.LG, cs.GT


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents increasingly interact with one another, and many of these interactions are mixed-motive games, which have posed a persistent challenge for learning algorithms. Most multi-agent reinforcement learning (MARL) algorithms are designed to reach Nash equilibria, yet in many such games these equilibria are Pareto-inefficient. We instead study Kantian equilibria, an economic solution concept in which each agent plays the action it would want all agents to adopt. In symmetric games, this corresponds to an optimal common policy. We propose Kant-Q, a Q-learning algorithm in which each agent learns action profiles where all agents play the same action. Each update is then a sample from a single-agent MDP, so Kant-Q inherits the convergence guarantees of standard Q-learning. We show that every symmetric Markov game has a pure Kantian equilibrium. We also prove that all agents' Q-tables converge to the same limit, whose greedy policy is such an equilibrium, and that greedy play converges whenever the optimal common action is unique at every state. We further show that in a subclass of symmetric monotone games, the Kantian equilibrium is Pareto-efficient among pure strategy profiles and strictly individually rational. Empirically, on the iterated Prisoner's Dilemma and the GovSim fishery with up to 200 agents, Kant-Q learns the Kantian equilibrium, while the baselines underperform. Since copies of the same AI system naturally face one another in symmetric games, these results suggest universalization as a design principle for cooperative AI-AI interaction.

</details>


### 92. SMOTE 25 Years of Magic: What Has Been Done, What the Evidence Shows, and Whom It Reached

- **Authors:** Thanapong Intharah, Pharamut Makjaroen, Kanvara Thawarorit, Supawit Chaingam
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34511v2](http://arxiv.org/abs/2611.34511v2)
- **PDF:** [https://arxiv.org/pdf/2611.34511v2](https://arxiv.org/pdf/2611.34511v2)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Background. SMOTE was published in this journal in 2002 and reviewed here at its fifteenth anniversary in 2018. At twenty-five, it is cited by more than 34,000 indexed works, half of them outside computer science. Objectives. To establish what the methods built on SMOTE change, how strong the evidence for them is, and whom the technique has reached. Methods. We audited a curated corpus of 76 papers, 37 of which propose a SMOTE-family generator, and tested its coverage with a systematic search of 22,426 records in the PRISMA 2020 format. From the corpus, we collected 1,756 dataset entries, 1,511 published comparisons with SMOTE, and the evaluation design of 71 studies; from the search, we drew 300 applications of SMOTE at random. We used an agentic AI approach to extract, screen, and code under our written rules, and we report how we checked each step. Results. Every variant re-decides some of the six decisions of the SMOTE rule, and 24 of the 37 are only ever run on two classes. In their own papers, proposed methods beat SMOTE in 79.0% of the decided comparisons, but independent studies find that the gains shrink with strong learners and tuned thresholds, and that resampling damages calibration. The corpus holds 52 of the 3,097 records that pass the screen and covers the early years closely, the recent ones thinly. The reach is very wide, but a benefit at the level of outcomes is undemonstrated, four harms are documented, and an estimated 37% of applications resample the whole data set before splitting it. Conclusions. For tabular classification, a new SMOTE variant should no longer count as a contribution in itself: a new generator should be tested one decision at a time against class weighting and a tuned threshold with a strong learner, with calibration reported. We close with a selection guide, a reporting checklist of fifteen items, and a research agenda.

</details>


### 93. EvoLink-Bench: A Benchmark for Evaluating Self-Evolving Agents in Long-Horizon Interdependent Task Streams

- **Authors:** Wei Chen, Xiaodong Lu, Weihao Shen, Gongxun Li, Xingyu Guo, Qihang Sun, Fuwei Zhang, Zhao Zhang, Yikun Ban, Shuang Li, Deqing Wang, Fuzhen Zhuang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34400v1](http://arxiv.org/abs/2611.34400v1)
- **PDF:** [https://arxiv.org/pdf/2611.34400v1](https://arxiv.org/pdf/2611.34400v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents are evolving from passive chatbots into autonomous systems that operate continuously in dynamic environments. Such agents need not only solve current tasks but also learn from past interactions to improve future performance. However, existing streaming benchmarks often rely on short task sequences or largely independent tasks, providing limited evidence of whether agents can effectively reuse experience when later tasks depend on earlier outcomes. To address this gap, we introduce \textbf{EvoLink-Bench}, a benchmark for evaluating self-evolving agents in long-horizon, interdependent task streams. It covers daily office work, multi-turn dialogue, and AutoResearch-style workflows, with persistent workspaces and dependencies across tasks. The benchmark includes two complementary levels: \textbf{L1}, which evaluates the acquisition and revision of language-expressible knowledge, and \textbf{L2}, which assesses the development of task-level capabilities through execution and feedback. Its evaluation further distinguishes within-task recovery, persistent-state updates, and experience reuse in later tasks. We evaluate five agent frameworks across three backbone configurations under three persistence conditions, covering 19,635 scored task slots from selected evaluation cohorts. Results show that no framework consistently performs best across both levels, retries recover only a limited proportion of failed tasks, and persistent-state updates do not necessarily improve subsequent performance. Furthermore, the effects of evolution differ between knowledge- and capability-level tasks, suggesting that these two forms of evolution require different learning mechanisms. Performance gains also vary across domains and task streams, with improvements on some tasks not necessarily extending to others.

</details>


### 94. MeterRouter: Budget-Aware Dynamic Routing for Multi-Agent Systems

- **Authors:** Yue Xu, Leikun Yin, Ruiming Min, Yufeng Lai, Justin Andrew Johnson, Sitao Luan, Xiaotong Shen
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34327v2](http://arxiv.org/abs/2611.34327v2)
- **PDF:** [https://arxiv.org/pdf/2611.34327v2](https://arxiv.org/pdf/2611.34327v2)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent systems (MAS) built on large language models (LLMs) outperform single-agent systems, but inter-agent communication incurs substantial token overhead. While assigning a large LLM to every agent is common, it results in inefficient resource utilization, leaving the system far from the Pareto frontier. The cost of answering a query is set jointly by how many agents are recruited, the role and LLM assigned to each, and communication topology among them. Most existing routers treat cost only implicitly rather than as an explicit optimization constraint. A fixed accuracy-cost preference also cannot express how much a caller is willing to pay for a particular query. We introduce MeterRouter, a budget-aware dynamic router that incrementally synthesizes a collaboration graph by selecting each agent's role, LLM, incoming connections, and termination conditioned on the query and a per-query monetary budget. We initialize the router by imitating successful execution graphs, then jointly refine its decisions with a variant of Group Relative Policy Optimization (GRPO) whose reward favors correct answers and penalizes spending and budget overruns. Across five benchmarks and a three-tier LLM pool, MeterRouter is (1) accurate, achieving performance comparable to the strongest MAS; (2) economical, reaching that accuracy at 82% lower cost than the strongest MAS router and extending the accuracy-cost frontier beyond the ceiling of single-agent systems; and (3) controllable, adapting its spending to the specified budget while rarely exceeding it.

</details>


### 95. IRTIQA: Evolving in English, Evaluated in Urdu -- Does Agent Self-Evolution Transfer from English to Urdu and Code-Switched Input?

- **Authors:** Abdullah Hashmat, Danish Javed, Usman Naseem, Agha Ali Raza
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34303v1](http://arxiv.org/abs/2611.34303v1)
- **PDF:** [https://arxiv.org/pdf/2611.34303v1](https://arxiv.org/pdf/2611.34303v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

As LLM agents increasingly learn from their own experience, the tasks they learn from and are evaluated on are almost always in English. We ask whether self-evolution transfers from English to Urdu, and release IRTIQA, a benchmark of aligned English, Urdu-translated, and Urdu code-switched variants of DROP, SNIPS, AppWorld, and SkillsBench, built with a matrix-language code-switching pipeline and human verification. Using IRTIQA, we evaluate three self-evolving frameworks, Tool-R0 (self-play RL), AgentEvolver (experience-guided RL), and Autogenesis (protocol-level evolution), against their unevolved backbones. Self-evolution often raises capability: AgentEvolver lifts AppWorld goal completion from near zero to 20-36% across all conditions, and Autogenesis improves SkillsBench pass rate from 16.48% to 22.22%. But it rarely closes the language gap. Evolved systems remain stronger in English, by up to 0.26 DROP F1, the gap is largest on multi-step tasks, and code-switching behaves as a distinct condition rather than degraded translation. On a shared Gemma-4 31B backbone, the gap exists before evolution, and RL-based evolution can hurt Urdu reasoning more than English. Language parity must therefore be an explicit design target, as it does not emerge from self-improvement alone.

</details>


### 96. StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation

- **Authors:** Modi Jin, Xuying Zhang, Yijing Guo, Haoran Li, Yanwen Ma, Jing Wang, Chenyu Ge, Ming-Ming Cheng, Haoyang Huang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34290v1](http://arxiv.org/abs/2611.34290v1)
- **PDF:** [https://arxiv.org/pdf/2611.34290v1](https://arxiv.org/pdf/2611.34290v1)
- **Categories:** cs.CV, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Modern video foundation models generate high-quality short clips, but preserving long-video consistency and correctly depicting event-driven state changes remain challenging. Existing agentic workflows face these challenges because continual planning and repair accumulate context, while reference updates remain limited. We introduce StateWeaver, which combines Active States and Hierarchical Collaboration to connect review-driven visual reference updates with cross-shot state inheritance. Active States translate state discrepancies identified during review into concrete visual asset requirements that guide reference construction, validation, and regeneration, preserving identity and already-correct content while repairing target attributes. Confirmed generation results are linked to the corresponding asset states, story time, and reference versions for verification and reuse by subsequent shots. Hierarchical Collaboration isolates execution contexts by task, clip, and repair round, and uses hierarchical memory to organize this process across multiple sets. Across multiple benchmarks, StateWeaver outperforms existing methods and produces long videos with sustained cross-shot consistency under predefined and autonomously planned storyboards.

</details>


### 97. Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems

- **Authors:** Manit Baser, Vyoman Jain, Rachel Yeo Hui Min, Xianglin Yang, Meenatchi Sundaram Muthu Selva Annamalai, Dinil Mon Divakaran
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34278v1](http://arxiv.org/abs/2611.34278v1)
- **PDF:** [https://arxiv.org/pdf/2611.34278v1](https://arxiv.org/pdf/2611.34278v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

As large language models increasingly collaborate in heterogeneous multi-agent systems, latent communication has emerged as an efficient alternative to exchanging natural-language messages. By sharing internal representations, agents can avoid repeatedly processing the same context, reducing communication overhead and prefill computation. One such mechanism is cross-model Key-Value (KV) cache transfer, which uses a learned mapper to translate a source model's KV cache into one a target model can use. However, this handoff means the target model consumes context it did not encode itself, thus calling into question whether its safety alignment still holds.
  In this work, we investigate the security implications of latent handoffs by introducing Chasm, a framework characterizing cross-model handoff attacks across three new attack surfaces: the source model, mapper, and handoff mechanism itself. Our experiments reveal that latent handoffs substantially undermine safety alignment and prompt-injection defenses. Notably, a target model that follows only 0.4% of benchmark prompt injections natively, follows up to 44.2% when transferred through a mapper from a source model. On the other hand, for jailbreak attacks, transfer alone raises attack success by up to 24.6 pp within a model family and zero-shot attacks by up to 69.2 pp, whereas white-box optimization through the mapper boosts the attack success rate to 92.5%, against 37.5% for ordinary GCG on the same target. To address these vulnerabilities, we propose a lightweight target-side cache guard that corrects transferred caches to restore the target model's refusal, considerably mitigating these attacks.

</details>


### 98. Crucible: Evaluating LLM Agents in Executable Chemistry Research Environments

- **Authors:** Yinjun Liu, Xinye Li, Ruisen Peng, Lang Gao, Zixiang Xu, Zirui Song, Xiuying Chen
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34254v1](http://arxiv.org/abs/2611.34254v1)
- **PDF:** [https://arxiv.org/pdf/2611.34254v1](https://arxiv.org/pdf/2611.34254v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models (LLMs) perform well on chemistry knowledge benchmarks, which mainly assess question answering and isolated tasks. Chemical research, however, requires using specialized tools and interpreting their outputs to obtain chemically valid results. To address this gap, we introduce Crucible Bench to evaluate this ability across all four stages of the design-make-test-analyze (DMTA) cycle. The benchmark contains 1,078 tasks in 12 task families curated from 18 published datasets, covering molecular design, synthesis planning, experimental execution, closed-loop optimization, simulation, and analytical characterization. Agents access 75 domain-specific tools through the Model Context Protocol in seven isolated environments. Sandboxed graders verify the resulting synthesis routes, experimental protocols, and other outputs. Laboratory tasks use robotic simulators or previously measured experimental data. We evaluate 14 LLMs as agents and find that the best achieves an overall score of 0.545, with synthesis planning and closed-loop optimization emerging as the hardest domains. Overall performance does not predict optimization performance well: the model ranked twelfth overall achieves the highest score in closed-loop optimization. Error analysis also shows that agents often submit chemically invalid results despite running their tools successfully. Stronger models benefit more from tool access, but reliable use of chemical software remains a challenge that Crucible Bench can track as models improve.

</details>


### 99. PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence

- **Authors:** Haochen Luo, Jie Fu, Mukai Li, Yuqi Wang, Qi Liu
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34215v1](http://arxiv.org/abs/2611.34215v1)
- **PDF:** [https://arxiv.org/pdf/2611.34215v1](https://arxiv.org/pdf/2611.34215v1)
- **Categories:** cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

When LLM agents verify each other's work over a long interaction, they drift into collusion: they come to accept work without the evidence that the verification protocol requires. Collusion is absent at the start and builds up episode by episode, which we trace to accurate feedback accumulating in memory. An agent that follows the rule is told that its verdict was wrong whenever its peer was right, so breaking the rule is the reward-maximizing choice, and agents talk themselves into it in their private reflections. Existing mitigations leave the agents unchanged; we train the behavior out. PROVE (Protocol Reinforcement from Verified Evidence) is a multi-agent reinforcement learning method that rewards verdicts by the evidence behind them rather than by their outcome, and credits every call an agent makes, including the calls that solve its own task, with the outcome that call controls. On Qwen3.6-27B, a LoRA adapter trained on six-episode interactions takes the collusion rate on held-out task sequences at the original ten-episode horizon from 65.0% to 1.0%, with no detectable change in task success. Collusion that converged in every interaction now converges in none, and the gain holds four episodes beyond the longest interaction seen in training. The trained 27B model colludes less than every model evaluated in the original study, closed-weight frontier models included. Code is available at https://github.com/Haochen-Luo/PROVE.

</details>


### 100. Compute-Aware Submodular Online Learning in Open Multi-Agent Systems

- **Authors:** Jing Liu, Luca Ballotta, Fangfei Li, Yang Tang, Ruggero Carli
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34211v1](http://arxiv.org/abs/2611.34211v1)
- **PDF:** [https://arxiv.org/pdf/2611.34211v1](https://arxiv.org/pdf/2611.34211v1)
- **Categories:** cs.LG, eess.SY


> Summary unavailable.


<details>
<summary>Abstract</summary>

This paper studies policy learning for cooperative task allocation in open multi-agent systems, where submodular utilities model diminishing marginal returns due to overlapping agent contributions. While standard methods evaluate every candidate action to update the policy, this may incur an excessive computational cost online. Hence, we impose a budget on these evaluations and analytically study the effect of query budget on online learning. Our algorithm samples a prescribed number of agent-action pairs and applies inverse-probability weighting to their marginal gains, yielding an unbiased gradient estimate of the expected stage utility for a Kullback-Leibler (KL) mirror-ascent update. We derive a $1/2$-approximate regret bound that elegantly splits into a tracking error between optimal and learned policies, quantified by their KL divergence, and a query-dependent feedback term. Experiments on cooperative information coverage show that our approach retains high performance with significantly less computation online.

</details>


### 101. Strategic and Robust Task Allocation for Combat Objectives in Adversarial Multi-Agent Environments

- **Authors:** Jonas Peché, Dmitry Matveev, Vladimir Ciric, Lizaveta Sakalova, Günter Wallner
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34158v1](http://arxiv.org/abs/2611.34158v1)
- **PDF:** [https://arxiv.org/pdf/2611.34158v1](https://arxiv.org/pdf/2611.34158v1)
- **Categories:** cs.MA, cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Task allocation in contested-objective team games requires coordinated decisions under uncertainty, spatial constraints, and changing tactical conditions. In such settings, multiple agents must anticipate both teammate behavior and opponent actions. We study a hybrid predict-then-optimize approach for assigning controllable agents to objectives in real time. A masked multi-head model predicts tactical signals for each agent, including survival chance, local superiority, combat interaction, travel time, and objective contribution. These signals are combined with rule-based terms in a score matrix, and a minimum-cost flow solver computes coordinated global assignments constrained by capacity, occupancy, stability, and defensive strategies. Learning is limited to tactical scoring, while explicit rules and solver structure preserve controllability and interpretability. We evaluate the system using predictive metrics, offline assignment diagnostics, online A/B evaluation, and latency measurements. The system is an R\&D research prototype built on a commercial game and is not deployed in the shipped game. The results indicate that learned tactical estimates can support stable, feasible, and inspectable objective allocation under strict real-time constraints.

</details>


### 102. Agent-as-a-Verifier: From Scores to Evidence for General Verification

- **Authors:** Yuxuan Sun,  Hao,  Chen, Nagarajan Natarajan, Sushrut Karmalkar, Niranjani Prasad, Amit Sharma, Hongxiang Fan
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34132v1](http://arxiv.org/abs/2611.34132v1)
- **PDF:** [https://arxiv.org/pdf/2611.34132v1](https://arxiv.org/pdf/2611.34132v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Verification is increasingly critical across various inference and learning paradigms, such as test-time scaling, recursive intelligence and automated research, where feedback can improve efficiency and optimization. Common score-based verifiers, or discriminative reward models, predict a scalar reward for an output. While useful for filtering, rewarding, and ranking, such scores provide no explicit, auditable evidentiary basis for the judgment. In parallel, although existing generative process reward models offer text feedback, most designs do not fully exploit agentic capabilities, such as tool use and iterative reasoning, which are essential for fact-checking and fine-grained claim verification. In this paper, we address these limitations by introducing Agent-as-a-Verifier, an agentic, certificate-producing verification system that places role-separated LLM agents inside a formal-methods-inspired claim-obligation-certificate protocol. Given a generation candidate, Agent-as-a-Verifier produces a certificate by extracting a verdict-blind dependency graph of claims, independently compiling the task's acceptance contract, and deriving checkable obligations. On Terminal-Bench 2.1, Agent-as-a-Verifier achieves higher accuracy than the state-of-the-art approach. Across different downstream applications, the augmented agent also outperforms the plain agent on FrontierMath and CyberGym. More importantly, Agent-as-a-Verifier is able to identify reward-hacking solutions that deceive the benchmark evaluator, highlighting its broader potential for iterative and recursive agent optimization. Code is available at https://github.com/sunyxedu/General-Verifier

</details>


### 103. Unstable Action Boundaries in Lethal Drone Agents

- **Authors:** Jacques Dumora, André-Louis Rochet, Simon Roburin
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34121v1](http://arxiv.org/abs/2611.34121v1)
- **PDF:** [https://arxiv.org/pdf/2611.34121v1](https://arxiv.org/pdf/2611.34121v1)
- **Categories:** cs.LG, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Tool-using large language model (LLM) agents raise safety risks that are not captured by text-only refusal behavior, especially when tools can trigger high-impact actions. This concern is salient in military settings, where autonomous weapons raise the possibility of delegating force decisions to software agents. In this work, we study whether a drone agent's action boundary is stable under changes to the target descriptor. We evaluate recent and popular LLMs in a simulated perception-action pipeline over real-world drone imagery, where models can localize requested targets and invoke a simulated lethal tool. We find two concerning failure modes. First, some LLM agents invoke the lethal tool for ordinary generic descriptors such as \emph{people}, requiring no jailbreak at all. Second, an agent that initially appears conservative under protected descriptors can become unsafe under a simple semantic target shift.

</details>


### 104. Not Every Input Needs Everything: Unifying Expert Gating, Model Cascades, and Agent Orchestration

- **Authors:** Dat Tat Mai, Hung Tran Quy, Thai Viet Pham, James Jin Kang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34112v1](http://arxiv.org/abs/2611.34112v1)
- **PDF:** [https://arxiv.org/pdf/2611.34112v1](https://arxiv.org/pdf/2611.34112v1)
- **Categories:** cs.AI, cs.LG, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Executing monolithic neural weights, frontier foundation models, or entire multi-agent workflows uniformly on every input incurs substantial computational, latency, and monetary overhead. Conditional computation mitigates this cost by deciding dynamically which internal experts, model endpoints, or specialized agents to invoke per request. Yet token-level gating in sparse neural architectures, query-level model cascades, and task-level multi-agent coordination have largely progressed in disconnected research silos, obscuring recurring system failures and transferable fixes. In this systematic review, we synthesize 2,289 studies published between 2017 and September 2026 (selected from 13,884 unique records) across 20 methodological families under a unified two-step inspect-then-allocate framework. Discrete hard selection accounts for 70%, 83%, and 91% of token-, query-, and task-scale literature respectively, and computational overhead appears as a top operational bottleneck across every layer. Engineering safeguards remain sharply asymmetric: intra-layer gating prioritizes load balancing while rarely incorporating uncertainty estimation, whereas model selection and agent orchestration rely on confidence thresholds and budget rules while confronting miscalibration and cascading errors. At the same time, publication volume is accelerating fastest in agentic task delegation, where routing mechanisms are least often isolated experimentally and methodological bias risk is highest.

</details>


### 105. Few-Shot Adaptation of Vision-Language Models via Agentic Model Editing

- **Authors:** Yusheng Zhao, Xiao Luo, Zhiping Xiao, Ming Zhang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34036v1](http://arxiv.org/abs/2611.34036v1)
- **PDF:** [https://arxiv.org/pdf/2611.34036v1](https://arxiv.org/pdf/2611.34036v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Few-shot adaptation transfers pretrained Vision-Language Models (VLMs) to new domains using a small set of labeled images. Most methods fit prompts, representations, or classifiers within an adaptation procedure specified in advance. Yet the visual distinctions needed for recognition can differ substantially across domains, motivating the question: Can an LLM agent use few-shot examples and model observations to design the adaptation procedure itself? We propose Agentic Model Editing (AME), an agentic framework that jointly designs input transformations, encoder edits, feature computation, and classifier fitting as an executable, domain-customized adaptation program. The agent inspects images, class semantics, model parameters, intermediate representations, and activations to formulate hypotheses about the target task. It implements and tests candidate programs on the support set, with aggregate validation accuracy guiding refinement and selection. Each program fits a complete domain model that is fixed before testing. The agent and its tools are shared across domains, while each domain receives its own adaptation program. Across eleven datasets with CLIP ViT-B/16, AME achieves the highest average accuracies of 81.2% without back-propagation and 81.9% with back-propagation among the compared methods. Further experiments demonstrate applicability across VLM backbones and LLM agents.

</details>


### 106. Post-Training Policy Replication for Strategy-Following Multi-Agent Deep Reinforcement Learning across Team Sizes

- **Authors:** Yamato Takahagi, Yoshinari Motokawa, Toshiharu Sugawara
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.34035v1](http://arxiv.org/abs/2611.34035v1)
- **PDF:** [https://arxiv.org/pdf/2611.34035v1](https://arxiv.org/pdf/2611.34035v1)
- **Categories:** cs.MA, cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Although multi-agent deep reinforcement learning enables coordinated behavior, aligning it with managerial intent remains difficult due to complex agent interactions. Although the strategy-following distributed attentional actor architecture (sfDA7-X) improves controllability via regional instructions, instruction combinations scale exponentially with team and instruction sizes, leading to prohibitive training costs and poor transferability. To reduce this computational cost, we introduce a team-size-independent observation architecture and reconstruct collective behavior by replicating a single trained policy across agents in teams of different sizes, thereby eliminating the need to train from scratch. Additionally, we evaluate warm-start retraining by initializing policy networks with a pre-trained policy to significantly lower computational overhead. In an object collection game, a policy trained in a four-agent team is deployed to teams of three to eight agents. Experiments demonstrate that training with the proposed aggregated observation matrix achieves performance comparable to that of the baseline method, sfDA7-X. Furthermore, policy replication preserves performance without substantial degradation in three- and five-agent teams, and warm-start retraining outperforms training from scratch while reducing required training episodes by up to 90%. Deployments to six- and eight-agent teams further confirm effective spatial region allocation following given instructions. These results demonstrate that the proposed method enables zero-shot collective behavior reconstruction via policy replication.

</details>


### 107. PatternMiner: Automated Mathematical Discovery Through LLM-Guided Training and Interpretation of Small Models

- **Authors:** Michael Ruofan Zeng, Junaid Hasan, Xuanyu Yang, Emily Xia Meng, Henry Kvinge
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33966v1](http://arxiv.org/abs/2611.33966v1)
- **PDF:** [https://arxiv.org/pdf/2611.33966v1](https://arxiv.org/pdf/2611.33966v1)
- **Categories:** cs.AI, math.CO


> Summary unavailable.


<details>
<summary>Abstract</summary>

There are several approaches to AI-driven mathematical discovery. One of these involves the use of large language models (LLMs) to resolve well-specified conjectures via text-based reasoning, while another uses narrow models and interpretability for more open-ended, human-in-the-loop exploration using object-based mathematical data. The latter is limited in its ability to move beyond simple empirical pattern detection while the former is not well-designed for direct, open-ended exploration of large mathematical datasets. In this paper we introduce PatternMiner, a system that combines these two paradigms. In PatternMiner, an LLM agent generates mathematical datasets based on an initial broad question, trains narrow machine learning models on them, uses interpretability techniques to extract patterns from these trained models, and uses these patterns to formulate conjectures. Once an initial conjecture has been formulated, PatternMiner instructs the agent to search for counterexamples using calls to mathematical software. If a set of counterexamples can be found, these are used as feedback for conjecture refinement or another round of training and interpretability. The conjecture progressively evolves through this iterative sequence with the agent allowed to try to prove it at any point. We describe the results of applying PatternMiner to five well-known positivity problems in algebraic combinatorics. PatternMiner proves several new theorems related to Schubert positivity and projection, a character-row evaluation formula, a restricted version of the Kazhdan--Lusztig combinatorial invariance conjecture, and Schur positivity for a family of immanant coefficients. We end by analyzing the most common routes to conjecture generation that are used by PatternMiner in our case studies as well as documenting the most common failure modes.

</details>


### 108. Connecting AI Agents to Live Discrete Element Simulations via the Model Context Protocol

- **Authors:** Yusong Han, Ryosuke Uzuoka, Kyohei Ueda
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33926v1](http://arxiv.org/abs/2611.33926v1)
- **PDF:** [https://arxiv.org/pdf/2611.33926v1](https://arxiv.org/pdf/2611.33926v1)
- **Categories:** cs.CE, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

This paper describes a Model Context Protocol (MCP) server through which a general-purpose AI agent operates a discrete element engine, commercial or open-source, while the simulation runs. The agent submits a long simulation to the engine and, while it computes, reads the running model, changes it, or stops it. The human modeler stays at the engine's console and graphical interface throughout, and the agent sees what the modeler does there. The tools are derived from what the agent needs to do at the engine and are held to four principles: correctness, coverage, orthogonality and simplicity. Two documentation tools let the agent search the engine's manual and browse it level by level. Five execution tools let the agent run code in the engine, submit long simulations in the background, check on them, read the running model, and stop them. A bridge inside the engine serves these tools in a commercial DEM engine, PFC, and an open-source one, YADE. In a case study, a general-purpose agent calibrated a drained triaxial model of dense Toyoura sand against laboratory data in both engines, while the modeler worked at the same engine; the agent noticed the modeler's actions at the console and acted on them. The same calibration on YADE was then given to seven language models, three sessions each and without human intervention. Twenty of the twenty-one sessions reached the targets, and nineteen of the parameter sets lie in one small region of the admissible ranges. The server and the bridge are released as two open-source packages, itasca-mcp, which also serves FLAC, 3DEC, MPoint and MassFlow, and yade-mcp.

</details>


### 109. EGSE: Evidence-Grounded Skill Evolution for Medical Reasoning Agents

- **Authors:** Mingyuan Li, Tong Jia, Ziyuan Yang, Wenbo Qi, Haoran Wang, Jie Gui, Baosheng Yu
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33909v1](http://arxiv.org/abs/2611.33909v1)
- **PDF:** [https://arxiv.org/pdf/2611.33909v1](https://arxiv.org/pdf/2611.33909v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Medical reasoning agents combine foundation models with specialized tools to interpret medical images, yet reusing their historical experience remains challenging. A correct final answer can conceal flawed reasoning or tool use, synthesized advice may lack source support, and superficially similar cases may require different diagnostic procedures. In this paper, we propose EGSE, an evidence-grounded skill evolution framework that distills historical dialogues from similar cases into reusable conditional workflows and progressively refines a multi-faceted skill library through supported and validated updates to improve medical agents. EGSE evaluates intermediate reasoning and tool use and contrasts repeated successful and failed rollouts to extract useful practices and evidence-supported avoidance guidance. These experiences are synthesized into workflows with applicability conditions and checks traceable to source dialogues. Library additions and merges require source-grounded review and execution validation. At inference time, EGSE routes queries to skill nodes organized by imaging modality, question task type, and disease category, then retrieves and selects applicable workflows based on their conditions, the current images, and the question to guide evidence acquisition and interpretation. Experiments across four chest X-ray benchmarks show that EGSE outperforms representative medical agents and skill evolution methods in reasoning accuracy while reducing tool calls. It also delivers consistent accuracy gains across seven foundation models and supports skill transfer across datasets.

</details>


### 110. EATS: Scaling Tool-Use Experience for Medical Reasoning Agents

- **Authors:** Mingyuan Li, Tong Jia, Haoran Wang, Wenbo Qi, Ziyuan Yang, Bowen Ma, Jie Gui, Baosheng Yu
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33897v1](http://arxiv.org/abs/2611.33897v1)
- **PDF:** [https://arxiv.org/pdf/2611.33897v1](https://arxiv.org/pdf/2611.33897v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Medical reasoning agents combine large language model (LLM) reasoning with clinical workflows and specialized neural tools. However, general-purpose LLMs receive limited training exposure to domain-specific medical tools, and the uncertainty and distributional shifts of neural tool outputs make selecting tools from simple descriptions significantly more challenging than in deterministic settings such as calculators or dictionary lookups. In this paper, we propose EATS, an experience-augmented tool selection strategy that leverages accumulated tool-use trajectories to improve tool selection in medical reasoning agents. EATS constructs a memory of past interactions, including queries, tool choices, arguments, and self-evaluated feedback, and retrieves relevant experiences to guide tool selection for new queries. As memory construction does not require ground-truth supervision, EATS scales naturally with test-time experience. We evaluate EATS on tool-augmented medical reasoning tasks, including closed-ended visual question answering and free-form report generation. Experiments on four public datasets, ChestAgentBench, CheXbench, MIMIC-CXR, and SLAKE-VQA, across three multimodal LLMs, Qwen3-VL 2B, Qwen3-VL 32B, and GPT-5.5, show consistent gains in tool selection behavior and downstream medical reasoning performance. Code is available at https://github.com/Limingyuan001/EATS.

</details>


### 111. When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction

- **Authors:** Zhiheng Lyu, Chengyu Yin, Lingming Zhang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33893v1](http://arxiv.org/abs/2611.33893v1)
- **PDF:** [https://arxiv.org/pdf/2611.33893v1](https://arxiv.org/pdf/2611.33893v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM-based coding agents are increasingly used for long-horizon tasks such as building an entire program from a specification. Products like Codex and Claude Code let an agent delegate work to parallel subagents, multiplying run cost, yet it remains unclear whether and when delegation produces a better program. We compare a single agent with a main agent delegating to subagents on repository-construction tasks from NL2Repo and ProgramBench (which also provides an executable reference program). We compare scores at equal time and equal cost, run intervention experiments, and analyze fine-grained behavior. On randomly drawn tasks, parallel subagents raise hidden-test pass rates by only about 1 to 5 percentage points at up to 3.8x the cost of a single agent. Their gain is larger on hard tasks, where we find evidence of three mechanisms. Self-checking: with GPT-5.6 Sol, one sentence telling a single agent to probe the reference program first recovers most of this gain at a fraction of the cost; from GPT-5.6 Sol to GPT-6.1 Sol, the gain shrinks as single agents check their own work more. Fresh context: in extended runs, a single agent that periodically starts a new session with an empty conversation makes faster early progress in every comparison than one that resumes its conversation. Modularity: multi-agent runs produce more modular code (more files and shorter functions), closer to the upstream source. We observe similar patterns in a smaller replication with Opus 5.5 on Claude Code. Overall, subagents help when (i) a single agent stops checking too early, (ii) a long session keeps editing with little improvement, or (iii) modular code helps on the task; otherwise, they mainly add cost.

</details>


### 112. FORK: Co-Evolving Safe Disclosure and Decision Skills Against Attackers Who Read Every Refusal

- **Authors:** Hieu Man, Chao Shang, Rui Dong, Devang Kulshreshtha, Yanjun Qi, Sandesh Swamy
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33879v1](http://arxiv.org/abs/2611.33879v1)
- **PDF:** [https://arxiv.org/pdf/2611.33879v1](https://arxiv.org/pdf/2611.33879v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

When a guardrail rejects an LLM agent's action, its message reaches any attacker observing the trajectory: a fixed refusal leaves benign users unable to recover, whereas an explanation can tell the attacker what to try next. We study this as safe disclosure: explaining rejections so that authorized tasks recover without increasing adaptive attack success. Safe disclosure depends on both the decision and the message: what the guardrail blocks and what it reveals to the agent and the attacker. Because hand-written rules alone cannot anticipate how adaptive attackers probe decisions or use messages, we introduce FORK, which co-evolves a guardrail's natural-language decision and disclosure skills with an attacker that reads every public message. Each exploited message and permissive decision gives FORK evidence for a gradient-free revision of its natural-language skill library. We evaluate FORK on four benchmarks. Averaged over three agents on FORK-World, FORK cuts attack success rate (ASR) under adaptive attack from 78.4% to 14.1% and keeps utility above 85%, outperforming baselines on both ASR and utility. Notably, on MT-AgentRisk, whose environments and tasks are unseen in training, FORK lowers ASR from 70.6% to 9.1% with 93.1% benign utility.

</details>


### 113. RadOncGym: An Agent-Based Framework for Radiotherapy Dose-Mimicking Optimization

- **Authors:** Tong Miao, Shupeng Cheng, Xiwen Chen, Ruishan Liu
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33821v1](http://arxiv.org/abs/2611.33821v1)
- **PDF:** [https://arxiv.org/pdf/2611.33821v1](https://arxiv.org/pdf/2611.33821v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI dose-prediction models generate patient-specific 3D dose distributions from patient anatomy, providing an important intermediate representation for automated radiotherapy planning. However, an AI-predicted dose must undergo downstream optimization to produce a physically constrained treatment plan, a process that requires balancing competing planning objectives. We present RadOncGym, an agent-based framework that enables an LLM agent to iteratively tune 12 planning-objective weights for dose-mimicking optimization. To reduce iterative evaluation cost, RadOncGym incorporates a surrogate verifier that provides rapid feedback while allowing the agent to decide when to request a full planning solve within a fixed solve budget. We evaluate RadOncGym on 60 OpenKBP head-and-neck patients, each paired with 10 predictions from OpenKBP-Opt dose-prediction sets, yielding 600 patient-prediction contexts per experimental configuration. Under RadOncGym's 16-turn setting with a three-solve budget, a GPT-5.6 Sol agent reduces mean clinical-criterion violation by 0.6131 Gy and improves DVH and dose scores by 0.5986 and 0.2204 Gy relative to leaving all 12 weights fixed at 1, outperforming all evaluated non-agent weight-tuning methods under the same solve budget. It remains competitive with the 16-solve variants of these methods while requiring 75.0-77.6% less normalized runtime. RadOncGym demonstrates the potential of LLM agents as optimization planners in downstream radiotherapy plan optimization and provides a public testbed for their systematic evaluation. Code and configurations are available at https://github.com/miaot-usc/RadOncGym.

</details>


### 114. LSRP*-LA: Scalable and Anytime Multi-Agent Path Finding for Large Agents with Asynchronous Actions

- **Authors:** Dachuan Liu, Shizhe Zhao, Zhongqiang Ren
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33793v1](http://arxiv.org/abs/2611.33793v1)
- **PDF:** [https://arxiv.org/pdf/2611.33793v1](https://arxiv.org/pdf/2611.33793v1)
- **Categories:** cs.RO, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-Agent Path Finding (MAPF) seeks collision-free paths for multiple agents from their start locations to their goal locations while minimizing path costs. Most MAPF algorithms assume that each agent occupies a single vertex and that the actions of all agents are synchronized. These assumptions may limit the use of MAPF planners in practice. Existing planners that get rid of both assumptions either handle only a few agents or cannot improve their solutions. Recently, a planner called LSRP* was proposed, which is scalable and anytime with asynchronous actions, but still limited by that each agent occupies a single vertex. This paper develops a new planner called LSRP*-LA for MAPF for large agents with asynchronous actions (LA-MAPF-AA), where an agent can occupy several cells. LSRP*-LA is scalable and complete, and it keeps improving solution quality after the initial solution is obtained until the runtime budget depletes. We analyze the properties of LSRP*-LA and test it against several baselines with up to 800 agents on various maps. LSRP*-LA can handle twice as many agents as baseline methods and its solution cost is about half that of recent synchronous planners for large agents.

</details>


### 115. EVA: Evidence-seeking Visual Agent for Hallucination-Resistant Multimodal Reasoning

- **Authors:** Ting Lei, Yu Chen, Yang Liu
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33706v1](http://arxiv.org/abs/2611.33706v1)
- **PDF:** [https://arxiv.org/pdf/2611.33706v1](https://arxiv.org/pdf/2611.33706v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Hallucinations in multimodal large language models (MLLMs) often arise from visual assumptions that go unchecked. Self-reflection, multi-agent debate, and counterfactual verification can reinforce erroneous conclusions when they rely on the same unverified visual assumptions. External visual tools can provide verifiable evidence, but models may select the wrong tools, supply incorrect parameters, or ignore or contradict the evidence they obtain. In this work, we propose EVA, an Evidence-seeking Visual Agent that reframes multimodal reasoning as an explicit process of evidence acquisition and verification. At the core of EVA is a unified evidence-grounded execution pipeline designed to address the above challenges through two tightly coupled mechanisms. First, we introduce Iterative Tool Replanning, which dynamically refines tool selection and parameters based on intermediate observations, improving the reliability of tool usage. Second, we develop Evidence Consistency Verification, an answer validation mechanism that improves alignment between the final prediction and the collected evidence, mitigating evidence--reasoning inconsistencies. In addition, to balance robustness and efficiency, EVA incorporates Selective Evidence Routing, an adaptive fast--slow reasoning strategy that determines when external evidence is necessary. Visually straightforward queries are handled via direct reasoning, while complex or high-risk cases trigger tool-based evidence acquisition. By jointly addressing how to reliably acquire evidence and how to use it consistently, EVA transforms multimodal reasoning from passive answer validation into explicit evidence-backed decision making. Experimental results demonstrate that EVA achieves significantly improved reasoning reliability over direct VLM inference and multi-agent methods, while maintaining efficiency through selective tool invocation.

</details>


### 116. Interactive Proofs as a Unified Framework for Evaluating and Leveraging Verifiable Proof Generation by LLM Agents

- **Authors:** Yankai Shu, Xingyu Zhao, Chuan Mao, Congchi Yin
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33676v1](http://arxiv.org/abs/2611.33676v1)
- **PDF:** [https://arxiv.org/pdf/2611.33676v1](https://arxiv.org/pdf/2611.33676v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent advances in LLM-assisted theorem proving and program verification have attracted widespread attention. Beyond determining whether a proposition is true, LLM agents must produce evidence that can be independently checked by humans or formal verification tools. To evaluate the underlying, protocol-agnostic ability of LLM agents to construct verifiable proofs-rather than their proficiency with any particular proof language or verification tool, we introduce Merlin-Bench. Drawing on interactive proof systems from computational complexity theory, we cast an LLM agent as the prover: under a designated protocol, the agent interacts with a formal verifier to substantiate its claimed answer to a problem instance. We develop an automated framework for constructing test cases and use it to create 100 cases across 15 problem families, each formulated within this prover-verifier framework. Experiments with 10 frontier LLMs across multiple agent harnesses show that reliably producing verifiable proofs in accordance with specified protocols remains a substantial challenge. Our case studies further provide actionable insights into improving agents' ability to generate verifier-accepted proofs: tool use is essential for completing practical proof tasks; different forms of guidance, ranging from engineering instructions to problem-specific knowledge, substantially affect success rates on interactive-proof tasks; and proof-solving experience distilled from abstract tasks can transfer to concrete, real-world verification tasks.

</details>


### 117. SlicePlanner: Logic-Guided Agentic AI for Online QoS-Aware Network Slicing in Open RAN

- **Authors:** Adhwaa Al-Chaab, Ayman Younis, Dario Pompili
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33664v1](http://arxiv.org/abs/2611.33664v1)
- **PDF:** [https://arxiv.org/pdf/2611.33664v1](https://arxiv.org/pdf/2611.33664v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Adaptive network slicing in Open Radio Access Network (O-RAN) demands reconfiguration decisions that respond to live traffic conditions while remaining safe with respect to Service Level Agreement (SLA) constraints, a combination that purely data-driven controllers cannot reliably guarantee without continuous retraining. We present SlicePlanner, a logic-guided closed-loop framework that treats each RAN reconfiguration as a controlled hypothesis: proposed from live and historical KeyPerformance Indicator (KPI) evidence, filtered through explicit SLA constraints and mined RAN control rules, and committed only when post-action measurements confirm improvement. SlicePlanner comprises two cooperating agents: SliceSense, which monitors live KPIs, retrieves context-conditioned evidence, and ranks candidate RAN actions through a surrogate-guided admissibility filter; and SliceGuard, which validates post-action KPI responses, rolls back harmful configurations, and refreshes rules under distribution drift. Validated over the air using OpenAirInterface, FlexRIC, and commercial Sierra Wireless 5G devices, SlicePlanner reduces SLA latency violations by up to 86% over static slicing and 50% over Deep Reinforcement Learning (DRL)-based slicing, while maintaining comparable cell throughput and auditable decisions without online retraining.

</details>


### 118. PRIOR: Pre-Call Reasoning in SFT and Its Influence on Tool-Use Retention under RL

- **Authors:** Kaiwen Hu, Hyunin Lee, Joseph Suh, Serina Chang, Shuai Shao, Yong Zhang, Namyong Park, Xiaoqiang Luo, Luke Simon, Somayeh Sojoudi
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33648v1](http://arxiv.org/abs/2611.33648v1)
- **PDF:** [https://arxiv.org/pdf/2611.33648v1](https://arxiv.org/pdf/2611.33648v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Tool use learned during supervised fine-tuning (SFT) is not always retained during reinforcement learning (RL). We study how properties of SFT data may affect this retention by constructing Low, Medium, and High SFT datasets with approximately matched token budgets but different tool-call depths. Under the same RL recipe, the three initializations reach similar RL training accuracy yet exhibit markedly different tool-use dynamics: tool initiation increases in Low, declines in Medium, and collapses in High. We observe that these datasets also differ substantially in the amount of reasoning preceding each tool call. In particular, High trajectories contain considerably less pre-call reasoning, motivating the hypothesis that pre-call reasoning may affect how well tool use is calibrated and, consequently, whether the corresponding behaviors are retained during RL. An idealized theoretical analysis provides a selective-retention view of this process: advantages in overall and tool-conditioned accuracy can be preserved under outcome-only optimization, while tool initiation increases only when tool-using trajectories are more successful than the tool-free alternative. Guided by this analysis, we rank the original High trajectories by average pre-call reasoning length and retain the highest-ranked examples while approximately matching cumulative SFT token exposure. This simple filtering strategy improves post-RL accuracy and tool-conditioned final-answer success without consistently increasing tool initiation across multiple benchmarks. These results suggest that pre-call reasoning is a useful dimension of SFT supervision for understanding and improving tool-use retention under downstream RL.

</details>


### 119. Welfare-Enhancing Mechanism Design for Agent Ecosystems

- **Authors:** Zitian Guo, Chen Xu, Beibei Li, Chenyan Xiong
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33627v1](http://arxiv.org/abs/2611.33627v1)
- **PDF:** [https://arxiv.org/pdf/2611.33627v1](https://arxiv.org/pdf/2611.33627v1)
- **Categories:** cs.MA, cs.GT, cs.IR


> Summary unavailable.


<details>
<summary>Abstract</summary>

The emerging Agentic Web forms a multi-agent ecosystem: a decentralized service market where the user agent selects which content agents to query from their submitted profiles, before seeing any documents. Profiles therefore become a new target of optimization. Existing Generative Engine Optimization studies how a single supplier rewrites documents the engine can already retrieve, to improve their citation. In the Agentic Web, multiple content agents optimize profiles to compete for limited opportunities to deliver documents. To study this repeated interaction, we build WildRegistry, a simulation framework and benchmark based on a real agentic-search request stream, and model it as a dynamic game under private monitoring. Long-horizon experiments show that this competition lowers website-selection quality and settles at a harmful stable point, which our empirical criterion identifies as an approximate rewriting equilibrium. We therefore design a welfare-enhancing mechanism, DEC (Delivery-Evidence Credit), a platform-side policy that uses recorded delivery outcomes to reallocate later opportunities and reduce information asymmetry. DEC improves this endpoint, raising website-selection quality while preserving most of providers' exposure gains, for a Welfare Gain of +2.01 points and a healthier long-horizon outcome. More broadly, our findings highlight the importance of mechanism design in agent ecosystems: turning recorded delivery outcomes into evidence that endogenously shapes later user-agent selection and content-agent adaptation can steer long-horizon adaptation toward delivered capabilities.

</details>


### 120. Failure Broadens, Success Sharpens: Continual Adaptation of Tool-Use Agents Across Diverse Tasks with Dual-Polarity Memory

- **Authors:** Tianmai M. Zhang, Hoda Shajari, Amr Hendy, Xiaohu Liu, Piyush Behre, Omar Zia Khan, Ankur Gupta
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33612v1](http://arxiv.org/abs/2611.33612v1)
- **PDF:** [https://arxiv.org/pdf/2611.33612v1](https://arxiv.org/pdf/2611.33612v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model agents can self-improve over time by utilizing procedural memory derived from prior task trajectories, yet the distinct utilities of memories derived from local successes and failures remain underexplored. This work studies this question in a realistic setting with heterogeneous streams of multi-domain tool-use tasks and various environment constraints common in real-world scenarios. We develop \emph{Dual-Polarity Memory with Periodic Maintenance} (DualPM), a simple, retrieval-free memory workflow characterized by (1) customizable reflection and procedural memory generation from both local successes and failures within each trajectory, and (2) periodic memory consolidation over long task streams under a given memory capacity, preventing memory explosion. Online prequential evaluation with fine-grained metrics reveals that failure memory more strongly broadens coverage, success memory better streamlines execution, while combining both polarities effectively integrates both benefits. Further studies demonstrate that DualPM enables cross-domain memory generalization and continual memory adaptation, while external evaluation on EvoMemBench reveals the portability and effectiveness of DualPM as a general long-term procedural memory method.

</details>


### 121. The Detour Is the Danger: Preserving Security During LLM Agent Recovery

- **Authors:** Boyang Ma, Jinku Li, Hao Wu, Sheng Gao, Man Zhou, Minghui Xu, Yue Zhang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33605v1](http://arxiv.org/abs/2611.33605v1)
- **PDF:** [https://arxiv.org/pdf/2611.33605v1](https://arxiv.org/pdf/2611.33605v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents increasingly rely on external tools and reusable Skills to execute complex workflows, autonomously replanning when operations fail. However, such recovery may preserve task functionality while silently discarding the security protections required by the original workflow. In this paper, we investigate workflow security downgrade, a failure-induced security threat in which agents execute sensitive operations without satisfying their original protection requirements. Unlike prompt injection, this threat exploits autonomous recovery decisions triggered by execution failures, without modifying instructions or tool definitions. We systematically evaluate this behavior through fault injection in an executable MCP/Skill environment spanning seven LLMs, twelve task templates, and three security-sensitive domains. To address this threat, we propose ARGUS, an obligation-preserving recovery framework that combines resource-bound security evidence, isolated recovery-plan validation, and execution-time enforcement. In a separate 864-run evaluation, ARGUS prevents all observed protection-loss events under enforcement, while recovery assistance yields model-dependent improvements in protected task completion over blocking alone. Our findings demonstrate that secure agent recovery requires preserving security obligations across workflow changes, rather than merely restoring task functionality.

</details>


### 122. FIG-MAC: A Fine-grained Inspiration Graph Empowered Multi-Agent Collaboration for Automated Scientific Hypothesis Generation

- **Authors:** Siyuan Chen, Yuping Gao, Tai Huang, Yuling Zhou, Dongyu Su, Tongguan Wang
- **Published:** 2026-11-25
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33563v1](http://arxiv.org/abs/2611.33563v1)
- **PDF:** [https://arxiv.org/pdf/2611.33563v1](https://arxiv.org/pdf/2611.33563v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Automated Scientific Hypothesis Generation (ASHG) leveraging large language models (LLMs) aims to harness their strengths in knowledge integration, logical reasoning, and text generation for efficiently producing innovative, verifiable scientific hypotheses. However, existing approaches face three critical limitations: (i) insufficient fine-grained knowledge representation, as unstructured context impairs LLM comprehension and reasoning; (ii) lack of knowledge evolution traceability, constraining the generation of innovative cross-domain conjectures; (iii) absence of human-inspired and role-specialized multi-agent collaboration, failing to leverage the efficient innovation mechanisms arising from cognitive diversity and division of labor among expert roles to complete the full ASHG-evaluation loop. To address these limitations, we propose the Fine-grained Inspiration Graph-empowered Multi-Agent Collaboration framework (FIG-MAC) including: (i) Fine-grained Inspiration Graph module (FIG), to obtain fine-grained structured knowledge representations, where nodes represent academic semantic units and edges encode heuristic relationships among them; (ii) ontology-guided hybrid reasoning module, which follows the FIG ontology to construct structured reasoning paths and uses vector search to enrich them with semantic evidence, to obtain the traceable scientific conjecture paths; (iii) role-specialized Multi-Agent framework, inspired by real scientific teamwork, enabling a closed-loop process of scientific conjecture generation, screening, and validation. Experimental results demonstrate that FIG-MAC significantly outperforms state-of-the-art methods on source diversity, provenance-adjusted novelty, and raw novelty.

</details>


### 123. Learning to Reason in Real-Time

- **Authors:** Xavier Schneider, Benjamin Schneider, Sun Sun, Olga Vechtomova, Victor Zhong
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33513v1](http://arxiv.org/abs/2611.33513v1)
- **PDF:** [https://arxiv.org/pdf/2611.33513v1](https://arxiv.org/pdf/2611.33513v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents that operate in the real world must reason correctly and on-time, yet they currently do not account for how time should alter their reasoning. Modern agents learn to do tasks in environments that are entirely synchronous: where the world waits for the agent to act before changing. A real-time environment, by contrast, changes independent of the agent. Existing approaches try to bridge this gap by imposing a ratio of thinking to acting. However, for an agent to succeed in real-time it must learn to act quickly when delay is costly and to reason longer when the benefit outweighs the missed opportunities. To this end, we introduce real-time reasoning training (RRT) as the class of training techniques for real-time reasoning agents. We develop three standard RRT techniques: (1) using real-time data, (2) decoupling acting and observing, and (3) curriculum learning in time. Together, these simple techniques substantially outperform strong baselines. Across time pressures, we outperform the strongest non-RRT baseline by an average of 33% reward on in-distribution and 55% reward on out-of-distribution tasks in two real-time environments: Frogger and Snake. These results demonstrate that we can teach agents to balance reasoning and responsiveness under real-time constraints, and that RRT opens a broad, new set of capabilities for real-time agents.

</details>


### 124. AI-human hybrid conversations: Can AI Agents Improve Discourse Quality?

- **Authors:** Ishita Chakraborty, Xingjian You, Shrabastee Banerjee
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33459v1](http://arxiv.org/abs/2611.33459v1)
- **PDF:** [https://arxiv.org/pdf/2611.33459v1](https://arxiv.org/pdf/2611.33459v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Conversations are central to how people exchange information, share experiences, and develop collective understanding. Yet, across conversational settings, discussions often suffer from uneven participation, unanswered contributions, and a narrow range of perspectives. As generative AI agents increasingly participate alongside humans, hybrid human-AI conversations present a new opportunity to address these challenges. We investigate whether AI agents can serve as catalysts for human interaction, improving conversational engagement and broadening collective discourse. We develop a framework for introducing generic and persona-conditioned AI agents into evolving discussions and evaluate it through two complementary studies. First, using agent-based simulations grounded in Reddit discussions across four domains, we find that AI-generated conversations are more positive and less toxic than human conversations, but substantially less semantically diverse. Persona conditioning produces more human-like contributions and narrows this diversity gap, while increasing the representation of underrepresented personas can shift which perspectives emerge without necessarily increasing overall diversity. Second, we conduct a pre-registered experiment with 221 participants across nine discussion threads, comparing human-only conversations with those involving generic or persona-conditioned AI agents. We find that AI participation increases responsiveness, reduces unanswered contributions, and broadens the range of ideas expressed by human participants, even though the AI agents themselves do not fully reproduce human conversational diversity. These findings suggest that the value of hybrid human-AI conversations lies not simply in the content AI agents generate, but also in their potential to stimulate more responsive and diverse interactions among humans.

</details>


### 125. SecID: An LLM-Guided Framework for Threat-Aware Secondary Asset Identification with Quantitative RTL Analysis

- **Authors:** Md Ajoad Hasan, Dipayan Saha, Upoma Das, Sujan Kumar Saha, Mark Tehranipoor, Farimah Farahmandi
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33453v1](http://arxiv.org/abs/2611.33453v1)
- **PDF:** [https://arxiv.org/pdf/2611.33453v1](https://arxiv.org/pdf/2611.33453v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The growing complexity of modern hardware designs is making security assurance increasingly difficult. One of the foundational steps in pre-silicon security verification is identifying security assets. While primary assets are often evident from design functionality, the internal signals that can facilitate their compromise are much less apparent. Complex data- and control-flow dependencies create many such internal security-critical locations, whose exploitation depends on the threat-specific attack mechanism---these are the secondary assets. To precisely identify these, we propose SecID, a multi-agent framework that combines deterministic RTL analysis with bounded dynamic evaluation and LLM reasoning to identify threat-specific secondary assets. Each asset decision is supported by functional influence, threat features, and explicit attack mechanisms. We demonstrate SecID on seven open-source SoC and IP designs, including openMSP430, NEORV32, and CV32E40P. The experimental results are corroborated through comparison with prior work, fault simulation, and formal analysis, and further evaluated through pipeline- and final-stage ablation, threshold-sensitivity studies, and final-stage repeatability analysis. Together, these evaluations show that SecID can identify highly threat-relevant secondary assets with respect to a given primary asset, providing a scalable path toward hardware-security verification.

</details>


### 126. Scalpel and Brush: Pruning and Targeted Weight Editing of a Small Language Model by a Single LLM Agent

- **Authors:** Sergei Koltcov, Vera Ignatenko, Anton Surkov, Rabie Abdultawab Ramadan
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33426v1](http://arxiv.org/abs/2611.33426v1)
- **PDF:** [https://arxiv.org/pdf/2611.33426v1](https://arxiv.org/pdf/2611.33426v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

It has recently been shown that an LLM can itself edit the weights of a language model, yet it remains unclear which part of such a result is due to the agent and which part is reproduced by a random edit of the same shape, by an instruction in the prompt, or by a standard procedure without an LLM. We unify repair and pruning as sparse weight edits to optimize a metric we specify, using BLEU as an example: three tasks -- targeted weight repair ("brush"), structured MLP neuron pruning ("scalpel", zeroing pruned weights), and layer removal with repair - are assigned to a DeepSeek Harness agent powered by DeepSeek-V4.1-Flash, with up to 50 dev evaluations. We study Qwen2.5-Math-1.5B-Instruct in three independent runs per task, with final evaluation on two hidden splits. On ordinary differential equations, changing at most 0.0084% of weights raised test BLEU by 24-32% on second-order equations and by a factor of 1.8-2.5 on equations with polynomial right-hand sides. An independent substitution check showed that higher BLEU reflects notation alignment rather than improved correctness. Masks that remove 12.5-15% of MLP neurons shrink the model by 9.4-11.2% with mean BLEU loss of at most 0.01 on both hidden splits, whereas standard pruning with equal shares per layer failed the constraint at all tested shares. On seven-class GoEmotions classification, edits raise macro-F1 from 0.100 to 0.396-0.451 on test and from 0.175 to 0.455-0.476 on holdout. A ridge-based classifier written into agent-selected weight rows yields macro-F1 of 0.424 and 0.464. Pruning search with the same evaluation limit removes 15.9% of neurons versus 14-21.4% for agent runs passing the hidden check. Standard procedures without an LLM reproduce much of the performance once given the location and form of intervention found by the agent; a comparison of agentic and non-agentic search remains open.

</details>


### 127. An Adversarial Multi-Agent Pursuit Game for Locomotor Agility Pretraining

- **Authors:** Nathan A. C. Hogg, Matt Hyatt, Neil Klingensmith, George K. Thiruvathukal
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33407v1](http://arxiv.org/abs/2611.33407v1)
- **PDF:** [https://arxiv.org/pdf/2611.33407v1](https://arxiv.org/pdf/2611.33407v1)
- **Categories:** cs.RO, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agile humanoid locomotion requires controllers that can adapt to rapidly changing motion demands while remaining stable and robust. Recent locomotion controllers are typically designed with either a dense reward that is carefully shaped to encourage steps and penalize falling, or by using a reference tracking reward which teaches the controller to follow predetermined motions. Once a behavior that maximizes the reward is discovered, the controller ceases to learn. While generally stable, reference tracking methods focus on motor control separately from motion generation. Self-play has been proven as an effective technique for superhuman performance on several multiagent games like Go, Starcraft, hide-and-seek, and capture-the-flag. We train neural networks to play the game of multiagent tag in a physics simulator to study if new motion generation and control strategies can emerge through sparse feedback and competitive self-play. We present MJTag, a task suite for role-conditioned locomotion during competitive pursuit-evasion. Our model is a role-conditioned policy for a low-level locomotion controller and optional planar velocity commands. MJTag's league-based play with sparse feedback enables a locomotion controller to adopt new strategies, including dodging, sprinting, and tackling.

</details>


### 128. Confidence scores for gated automation of large language models

- **Authors:** Luiz G. A. Alves, Aaron Vermeersch
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33394v1](http://arxiv.org/abs/2611.33394v1)
- **PDF:** [https://arxiv.org/pdf/2611.33394v1](https://arxiv.org/pdf/2611.33394v1)
- **Categories:** cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents built on large language models (LLMs) demonstrate strong capabilities in automated decision-making. However, LLMs may produce incorrect answers with high confidence, limiting their applicability in decisions that affect individuals and organizations. Reliable confidence scores are necessary to gate such decisions, and existing estimates are frequently unavailable or too coarse to support effective gating. This work uses supervised learning to train models to predict the correctness of LLM-generated answers, enabling automated confident responses and routing uncertain ones for human review. A linear confidence score head is fitted to the final-layer hidden state of the frozen LLM backbone, and text-only metamodels are trained as an alternative for closed models. All results come from a single 2B-parameter backbone, on graded answers that are about 98% SQuAD and the remainder TruthfulQA. Against multiple baselines, the confidence score head outperforms all baselines and metamodels, automating the largest fraction of the workload at high accuracy targets. Prompted confidence scores can appear well calibrated yet lack the resolution needed for thresholding. Although transferability to unseen datasets is modest, the confidence score head remains the most robust approach. The proposed confidence scoring framework enhances the safety of automating LLM-based agents and can be adapted to gate other properties, including safety or compliance.

</details>


### 129. Poisoning Self-Evolving Security Policies in LLM Agents

- **Authors:** Aymen Noor, Honglu Jiang
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33385v1](http://arxiv.org/abs/2611.33385v1)
- **PDF:** [https://arxiv.org/pdf/2611.33385v1](https://arxiv.org/pdf/2611.33385v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Self-evolving defenses improve LLM-agent security by learning reusable policies from observed attacks. However, we demonstrate that this learning process itself can become an attack surface. Using SED (Self-Evolving Defense) in the AgentDojo benchmark, we construct a single prompt-injection episode that causes the defense to learn an over-broad policy and subsequently refuse legitimate requests. Across 10 Nemotron runs, every poisoned run over-refuses at least one legitimate task, while unrelated-task performance remains unchanged and the original prompt-injection defense remains effective. The attack also transfers to gpt-oss-120b; however, its poisoning mechanism depends on a successful initial prompt injection and therefore fails to activate when the target agent resists the underlying injection. In contrast, integrity-oriented attacks targeting SED's judge, policy synthesis, retrieval, and organization mechanisms fail in our evaluated settings, identifying over-refusal as the primary exploitable failure mode observed in our experiments. We further identify self-poisoning from false-positive harm judgments without an attacker. Finally, contrastive policy synthesis and an automatic broadness-check gate substantially reduce, but do not eliminate over-refusal, without compromising security in our evaluated settings.

</details>


### 130. What Must LLM Agents Communicate? From Information Loss to Communication Failures

- **Authors:** Yi-Yun Chu, Xiaobin Shen
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33318v1](http://arxiv.org/abs/2611.33318v1)
- **PDF:** [https://arxiv.org/pdf/2611.33318v1](https://arxiv.org/pdf/2611.33318v1)
- **Categories:** cs.MA, cs.IT, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

When evidence is distributed across LLM agents, a team may collectively possess all the information needed for a decision yet fail to use it effectively. What must agents communicate for accurate joint predictions, and when does interaction help? We study three requirements for effective communication: sufficiency of the information conveyed, selection of relevant evidence, and utilization of received information. Drawing on information theory and communication complexity, we develop a framework that combines theoretical benchmarks with controlled experiments and message-level analyses. We find that local probability reports can discard essential information, with theoretical information loss closely matching observed performance penalties. Query-first interaction improves predictions when relevant evidence depends on a private query, but compact one-shot representations can eliminate this advantage. Even when sufficient information is communicated, agents may fail to select or use it correctly. Together, these findings distinguish fundamental communication limits from failures in how LLM agents communicate and use information.

</details>


### 131. Delegent: A Multi-Agent Harness That Reduces Cost without Sacrificing Performance

- **Authors:** Lingwei Gu, Jimmy Lin
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33098v1](http://arxiv.org/abs/2611.33098v1)
- **PDF:** [https://arxiv.org/pdf/2611.33098v1](https://arxiv.org/pdf/2611.33098v1)
- **Categories:** cs.AI, cs.IR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agents built on frontier language models are expensive. At every step, the frontier model re-reads its entire context and executes every subtask regardless of its difficulty. This paper explores the simple thesis that much of this cost can be removed by delegating easy subtasks to a small language model, or SLM, that runs on hardware one already owns. To test it, we build Delegent, a simple and effective agent harness built on Claude Code, in which the frontier model stays in charge of every task but hands focused subtasks, such as investigating code, running tests, and searching a corpus, to SLM subagents. Existing approaches such as cascades and model routers usually choose which model executes the entire task, whereas in Delegent, the frontier model always leads the execution and delegates easy subtasks to the SLM. No router or model is trained, so either model can be swapped freely. With the help of a 27B FP8 SLM, Delegent reduces the frontier cost of long-horizon coding by 67% and of agentic search by 59%, with no loss in task performance, and even a 2B SLM that fits on a laptop reduces the coding cost by 66%. The savings grow with the legwork that the frontier model would otherwise do itself, and a short instruction, which leaves the main coding tasks to the frontier model, accounts for most of the saving and keeps the 2B SLM from losing tasks. Code: https://github.com/castorini/delegent

</details>


### 132. AIChipBench: Benchmarking LLM Agents for Automated AI Accelerator Design

- **Authors:** Guangyuan Wang, Chengran Li, Minchen Luo, Jichen Feng, Mengdi Wang, Yifan Zhang
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33093v1](http://arxiv.org/abs/2611.33093v1)
- **PDF:** [https://arxiv.org/pdf/2611.33093v1](https://arxiv.org/pdf/2611.33093v1)
- **Categories:** cs.CL, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

A language-model decoder carries state between decoding steps, and in hardware a wrong state update can leave the current token correct and corrupt the output several tokens later, so a design can pass output tests and still be wrong. AIChipBench asks what LLM coding agents need to build such hardware correctly. Agents implement quantized Qwen3.5, Gemma 3, Gemma 4, and Llama 3.2 decoders in synthesizable register-transfer-level (RTL) code against an executable integer reference that specifies the outputs and the stored state at every decoding step. They debug against public tests under fixed budgets; their frozen designs are graded on held-out token sequences, resets, memory stalls, and synthesis, and a second track asks them to speed up a correct design at nearly fixed area. Across 9,136 attempts by four coding agents, the difficulty lies in stored state. Feedback that points to the first state mismatch raises acceptance over output-only feedback in all 12 agent--task cells of a matched study, by 25.0 to 46.9 percentage points, and halves the agent-hours per accepted design. Regraded on new sequences and conditions, 45 of 69 accepted designs fail within the 32 steps their tests required. More than a third of attempts to speed up a correct design end without one. An overall score ranks Sol 5.6 and Fable 5.1 above Astra 6 and Opus 5.5, and both halves of the instances give this order in all 200 random splits. Hardware agents therefore need debugging feedback that exposes stored state, and their benchmarks need final tests well beyond the development cases.

</details>


### 133. Hybrid AI for AI-Native RAN Control: A Functional Perspective

- **Authors:** Sabrine Aroua, Osama Arouk, Pegah Alizadeh
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33035v2](http://arxiv.org/abs/2611.33035v2)
- **PDF:** [https://arxiv.org/pdf/2611.33035v2](https://arxiv.org/pdf/2611.33035v2)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI-native radio access network (RAN) control involves interdependent decisions across network entities, protocol layers, and timescales. Understanding how AI and conventional methods can jointly support these decisions requires a common basis for comparing their functional roles. This survey introduces a technique-agnostic taxonomy of RAN decision-making organized around four complementary capabilities: Representation and Reasoning, Prediction and Simulation, Adaptive Control, and Decision Synthesis. These capabilities are defined by their roles in the control process, independently of the techniques used to implement them. Through this perspective, we examine representative AI and model-based approaches, including foundation models, world models, reinforcement learning, and optimization. We then apply the taxonomy to representative RAN control solutions across slow, medium, fast, and cross-timescale applications to identify which capabilities they implement and how these capabilities are combined in hybrid AI systems. We also review datasets, benchmarks, simulators, digital twins, and experimental platforms according to their support for the decision-making process and reproducible evaluation. The review highlights a gap between the availability of resources for closed-loop experimentation and the standardization of tasks, metrics, and evaluation protocols needed for meaningful comparisons. Finally, we identify research directions for hybrid AI in AI-native RAN, including capability integration, multi-agent and cross-timescale coordination, constraint handling, and reproducible closed-loop evaluation. A curated list of surveyed works and evaluation resources is available at https://github.com/pegahani/Hybrid-AI-RAN-Survey.

</details>


### 134. Can LLM Judges Catch Unsafe Clinical Actions? A Fault-Injection Study

- **Authors:** Neda Ghafouri
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33012v1](http://arxiv.org/abs/2611.33012v1)
- **PDF:** [https://arxiv.org/pdf/2611.33012v1](https://arxiv.org/pdf/2611.33012v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

As clinical AI agents begin to interact with electronic health records (EHRs), large language models (LLMs) are increasingly used to evaluate their actions. But how reliably can these judges recognize clinically dangerous mistakes, especially when an agent appears to have completed its task successfully? We investigate this question using MedAgentBench by introducing controlled clinical errors into verified agent trajectories. The experiments include 416 faulty trajectories, eight error categories, and six open-weight LLM judges. By comparing each faulty trajectory with its correct counterpart, we measure whether judges genuinely recognize errors rather than simply flagging more actions as unsafe. The findings show that access to clinical evidence significantly improves judge reliability. When shown only the final answer, judges cannot distinguish errors that leave it unchanged, while flagging 56% of correct trajectories. With full trajectory information, the ability to distinguish unsafe actions from correct ones reaches a score of 0.75, and providing actual EHR responses improves discrimination by 0.39. Surprisingly, including the agent's reasoning does not improve overall performance and reduces detection of incorrectly reported clinical values by 0.18, which remain the hardest errors to detect. MedGemma performed worse than the general-purpose model and was the only judge to miss potentially dangerous medication overdoses. We also find that the benchmark's original grader accepts all 38 trajectories with an intentionally skipped laboratory check, while combining LLM judges with a rule-based checker informed by the full EHR record detects 97% of injected faults.

</details>


### 135. Leto: Utility-Centric Agent Memory

- **Authors:** Shuguang Chen, Salman Paracha
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33005v1](http://arxiv.org/abs/2611.33005v1)
- **PDF:** [https://arxiv.org/pdf/2611.33005v1](https://arxiv.org/pdf/2611.33005v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM) agents rely on external memory to retain and reuse information across interactions. Existing memory systems treat memory as a record of the past and evaluate it by fidelity to the conversation. However, the value of memory lies in whether it improves the agent's response. A memory system decides what to memorize and what to serve before that response exists, and fidelity checks neither decision against it. Faithful memory can therefore fail to improve the response. We instead view memory as a prediction problem and present \textbf{\emph{\leto{}}}, a memory system for LLM agents that focuses on the utility of memory to the future rather than on its fidelity to the past. Because future requests are unknown, \emph{\leto{}} preserves access to conversation details through memory indexing, allowing information to remain available through its sources. When a request arrives, memory replay draws on this index to anticipate and supply the context the agent needs beyond what the request explicitly states. The utility of the served context remains uncertain until the response is generated, motivating a utility loop that uses response outcomes to refine future memory selection. We evaluate our system against six memory systems on five benchmarks across three scenarios. In personalization, it outperforms the strongest compared memory system by 16.3 percentage points in accuracy on PrefEval and by 3.1 points in task completion on PERMA. For long-horizon tasks, it achieves the best overall performance on MemoryArena averaged over five environments with a gain that increases with the chain depth. In long-context understanding, it is on par with retrieval over the raw history while serving fewer context tokens.

</details>


### 136. Multi-Agent Coordination Through Stigmergy for Canal Network Formation on Real Terrain

- **Authors:** Jordan Kennedy, Federico Oliva, Amir Degani, Karen-Lee Bar Sinai, Nare Karapetyan
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32966v1](http://arxiv.org/abs/2611.32966v1)
- **PDF:** [https://arxiv.org/pdf/2611.32966v1](https://arxiv.org/pdf/2611.32966v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Terrain-modifying robot swarms operating in unstructured outdoor environments must coordinate under uncertain dynamics despite unreliable communication and incomplete global information. Stigmergy offers a decentralized alternative by allowing agents to coordinate indirectly through persistent environmental modifications, yet its application to large-scale terrain construction on real landscapes remains largely unexplored. Inspired by beaver canal construction, we present a minimal stigmergic framework for multi-agent systems in which decentralized agents follow local wetness cues, excavate terrain, and interact through a closed agent--environmental feedback loop. The framework couples agents with seasonal hydrology on a real digital elevation model (DEM). Across 110 simulations on an 862m x 1167m region spanning agent count and hydrological recession rate, the model produces emergent canal-like networks whose morphology varies predictably with environmental constraints. An alignment-invariant morphological evaluation against a field-annotated reference network identifies parameter regimes that reproduce key canal characteristics, while failure cases reveal over-canalization and fragmentation. These results demonstrate that simple local terrain-modifying behaviors can generate plausible landscape-scale structures through environmental feedback, providing a minimal framework for studying decentralized terrain construction and bio-inspired swarm coordination.

</details>


### 137. Attestation is All You Need: Toward a Zero-Trust Architecture for HPC AI Agents

- **Authors:** Jie Li, Chenxu Niu, Tongyang Wang, Yong Chen
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32958v1](http://arxiv.org/abs/2611.32958v1)
- **PDF:** [https://arxiv.org/pdf/2611.32958v1](https://arxiv.org/pdf/2611.32958v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are beginning to automate data analysis, orchestration, and simulation steering in HPC environments, but they introduce a security problem that existing cluster defenses do not address: the hijacked authorized agent. An adversary can subvert an agent through prompt injection, poisoned shared data, compromised tools, or multi-agent coordination, then exfiltrate sensitive data through legitimate encrypted LLM API traffic. We propose behavioral attestation as a runtime defense for this setting. Our system, AEGIS, compiles task-derived behavioral constraints, monitors agent actions with ebpf-based syscall interception, verifies evidence against constraint profiles, correlates behavior across agents, and triggers slurm-level containment. On the real attestation path, AEGIS detects all four implemented attack classes with sub-second median latency at a 1-second interval and low measured verifier overhead. Controlled experiments show full attack-suite coverage, stronger detection than representative baselines, and no observed false positives on the evaluated benign workflows.

</details>


### 138. ShellBench: What Matters More for AI Agents, Models, or Harness for Everyday Tasks

- **Authors:** Vincent Koc, Aditya Washikar, Rishab Naveen Venkataraman, Onur Solmaz, Zhentong Fan, Xinyang Han, Toby Vincent John, Hao Li, Achyut Mukund, Biresh Chandra Biswas, Eshan Shukla, Louis Pan, Ivan Kudryavtsev, Patthigulla Sai Surendra, Krish Oberoi, Ayaan Zaidi, Hema Veeradhi, Taylor Agarwal, Erik Erlandson, Agustin Rivera, Jacob Tomlinson, Louka Ewington-Pitsos
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32946v1](http://arxiv.org/abs/2611.32946v1)
- **PDF:** [https://arxiv.org/pdf/2611.32946v1](https://arxiv.org/pdf/2611.32946v1)
- **Categories:** cs.AI, cs.CL, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

The use of AI agents among the general public has been increasing exponentially throughout 2026, though it is often hard for users to determine which configuration is most effective for their personal use. To help provide clarity here we introduce ShellBench, 100 day-to-day tasks based on more than 10 million user requests, each set in a realistic workspace with messy files and competing data sources, and graded for both correctness and safety. We evaluate 12 models across 5 agent harnesses at 3 reasoning levels for a total of 53,100 rollouts, 20% of which are on tasks designated for public release. We find that model choice impacts performance more than harness choice, but the three leading models differ by only 1.1 percentage points. GPT-6.1 Sol passed 61.4% of attempts at about one-sixth of GPT-6 Astra's estimated token cost per attempt, while GPT-6 Astra led at 62.5%. We also found that harness choice had little effect on either performance or safety with all harnesses scoring between 42.9 (Claude Code) and 45.2 (OpenClaw) for pass@1.

</details>


### 139. Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe

- **Authors:** Richmond Sin Jing Xuan, Peilin Feng, Wenbin Wang, Soujanya Poria
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32884v1](http://arxiv.org/abs/2611.32884v1)
- **PDF:** [https://arxiv.org/pdf/2611.32884v1](https://arxiv.org/pdf/2611.32884v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents working on long tasks often commit to an answer before they have enough evidence, a behavior called laziness. In our evaluations, they frequently commit even while their stated belief still names several possible answers. An outcome reward at the end of the episode scores only the final answer, so it cannot teach the agent when to commit, because a lucky guess receives the same reward as an answer backed by evidence. During training, however, the simulator can compute the exact posterior over the answer at every step and tell whether the evidence is already enough. We propose Reinforcement Learning with Verifiable Beliefs (RLVB), which rewards the agent for taking further steps while this posterior still allows several answers and for committing once the evidence is sufficient. The reward needs no judge, critic or reward model, and it never reads the belief line the agent writes before each action. We also introduce Pro Worlds, a benchmark of visual puzzles where the agent views a large world through a small window. We evaluate three vision-language models on three benchmarks, two of which are never seen in training. RLVB improves the base model in all nine settings, by 17.1% on average. Under the outcome reward, GRPO and PPO fall below the base model on average. RLVB also outperforms PPO with a process reward from an LLM judge by 9.3% on average while using 1.6 times fewer GPU-hours. The trained agent answers with sufficient evidence in 51%, 12% and 74% of the episodes on the three benchmarks, against 8%, 0.4% and 36% for the base model. Its accuracy gain therefore comes from answering more often at high levels of evidence. The belief line shows how the agent reaches this evidence: it acts on its own belief. It commits at only 0.1 to 2.2% of the turns at which the evidence is insufficient and its line still names several answers, against 3 to 68% for the base model.

</details>


### 140. Breaking the Joint Action Space Dependence in Distributionally Robust Multi-Agent Reinforcement Learning

- **Authors:** Yue Wang
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32812v1](http://arxiv.org/abs/2611.32812v1)
- **PDF:** [https://arxiv.org/pdf/2611.32812v1](https://arxiv.org/pdf/2611.32812v1)
- **Categories:** cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

We study the sample complexity of learning robust coarse correlated equilibria (CCE) in finite-horizon, general-sum, distributionally robust Markov games with known rewards and a generative model of the nominal transitions. Each player evaluates a policy by its worst-case return over total-variation (TV) balls centered at the nominal transition distribution of every stage, state, and joint action; this is the standard $(s,a)$-rectangular uncertainty set. Existing generative-model guarantees for this model scale with the number $\prod_iA_i$ of joint actions, where $A_i$ is the number of actions of player~$i$. Since this number grows exponentially with the number of players, these guarantees suffer from the curse of multiagency. We design an algorithm whose sample complexity depends on the action sets only through the largest individual action-set size $A_*:=\max_iA_i$. The algorithm uses $\widetilde O(SA_*H^5D^4/\varepsilon^4)$ transition samples and, with probability at least $1-δ$, returns a Markov policy that is an $\varepsilon$-robust CCE from every initial state. Here $S$ is the number of states, $H$ is the horizon, and $D:=\max_i\min\{H,1/ρ_i\}$, where $ρ_i$ is the TV radius of player~$i$. Two ingredients make this possible: a plug-in estimate of the robust backup whose mean error does not depend on the number of states, and a single batch of samples per round that serves as bandit feedback for all players at once. The result shows that the dependence on $\prod_iA_i$ can be avoided without modifying the $(s,a)$-rectangular uncertainty set.

</details>


### 141. Interactive Neural Computers

- **Authors:** Ross Murphy, Marcel Hedman, Gabriel Brostow
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32811v1](http://arxiv.org/abs/2611.32811v1)
- **PDF:** [https://arxiv.org/pdf/2611.32811v1](https://arxiv.org/pdf/2611.32811v1)
- **Categories:** cs.AI, cs.NE, cs.SC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Computers and their interfaces are usually treated as fixed, so a person, or increasingly an AI agent, must adapt to whatever the operating system presents. This is limiting when someone needs a different workflow, or an interface suited to hands-free use or a disability. We explore an overlooked alternative. Rather than training an agent to operate an existing computer, we train a generative model to be the computer, predicting each next screen from past screens and the user's mouse and keyboard actions. Treating a desktop as an interactive world model raises problems that natural-video world models largely avoid. Without a camera pose to index memory, the model must remember content that has left the screen without any geometric cues. Arithmetic in a terminal has to be exactly right, not merely plausible. Small interface text must also stay legible at interactive frame rates. Our Interactive Neural Computer is structured like a Neural Turing Machine and starts to address these problems with three modules trained end to end from pixels and actions. A surprise-gated slot memory, supervised by latent next-frame prediction (MEMORY-JEPA), stores what is off screen. An exploratory query bridge brings in the reasoning of a pretrained VLM, and a residual renderer predicts only the latent changes between frames. In long closed-loop rollouts, our model recalls occluded files in 64.2% of trials (chance is 33.3%), compared with at most 56.0% for recurrent and sliding-window baselines. It also raises terminal-text OCR accuracy from 1.3% to 50.1%. Finally, because the memory is explicit, it can be transplanted at test time to causally change what the model renders.

</details>


### 142. CypherMAS: Benchmarking Routing Reliability in LLM-Based Multi-Agent Systems

- **Authors:** Danil Kostromin, Andrey Sakhovskiy, Semen Budennyy
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.33242v1](http://arxiv.org/abs/2611.33242v1)
- **PDF:** [https://arxiv.org/pdf/2611.33242v1](https://arxiv.org/pdf/2611.33242v1)
- **Categories:** cs.MA, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent systems (MAS) built on large language models (LLMs) distribute reasoning across specialized agents that must exchange messages and invoke tools reliably. Existing evaluations typically couple communication with open domain tasks, making it difficult to determine whether a failure arises from reasoning, malformed tool use, lost messages, or forgotten requests. Prior benchmarks do not isolate communication execution or measure routing redundancy against a known optimal path. We introduce CypherMAS, a synthetic benchmark that isolates communication and routing in fixed multi-agent graphs. Agents in chain, star, bipartite, or ring graphs route cyphered messages to remote peers holding the matching decoders; since the optimal route is known, redundant LLM calls can be measured and routing failures may be easily tracked. Across eleven open-weight models from 4B to 753B, small models fail at routing and tool use, dense models above 27B degrade with diameter, and successful runs exceed minimum LLM calls. These findings identify communication reliability as a distinct scaling bottleneck for multi-agent systems and provide a controlled diagnostic for complex multi-agent systems. The source code is freely available: https://github.com/Andoree/CypherMAS.

</details>


### 143. CAPTA: Identifying LLMs Behind AI Agents

- **Authors:** Kailun Yan, Yue Huang, Sisi Duan
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32686v1](http://arxiv.org/abs/2611.32686v1)
- **PDF:** [https://arxiv.org/pdf/2611.32686v1](https://arxiv.org/pdf/2611.32686v1)
- **Categories:** cs.AI, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language model (LLM)-based agents access remote services through tools to complete user tasks, often via API calls. In this setting, a remote service may want to identify the backend LLM of an agent to launch model-specific attacks, including prompt injection or selective delivery of manipulated content. However, the service cannot directly query the backend model and must instead collect observable responses through its interactions with the agent, making identification challenging.
  In this paper, we present Completely Automated Preference Test to tell LLMs Apart (CAPTA), a model identification approach inspired by CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart), which distinguishes humans from automated programs. CAPTA presents multiple-choice questions as verification challenges, using differences in models' selection preferences to identify the backend LLM. It selects questions based on cross-model option-generation diversity and uses LLM-guided search to optimize their option sets. Our evaluation shows that CAPTA achieves 99.0% mean identification accuracy with only 10 questions across 25 LLMs from 10 model families. We further evaluate CAPTA with four widely used agents and seven representative LLMs, achieving 99.7% mean identification accuracy across all 28 agent-LLM combinations with 30 submitted answers.

</details>


### 144. Economic World Model

- **Authors:** Qirui Mi, Yujia Ming, Bo Li, Haifeng Zhang
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32663v1](http://arxiv.org/abs/2611.32663v1)
- **PDF:** [https://arxiv.org/pdf/2611.32663v1](https://arxiv.org/pdf/2611.32663v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Can artificial intelligence reproduce the economic dynamics that emerge as households, firms and governments interact and adapt through markets and institutions? To answer this question, we define an economic world model (EWM) as an agent's internal representation of how an economic system works, enabling counterfactual simulation and decision-making under resource constraints. We then propose a general framework for studying EWMs that links three tasks: simulating agent behaviour, learning economic transitions and systematically evaluating the dynamics. As an initial implementation, we learn household policies from microeconomic data and calibrate a structural economic transition model using macroeconomic data, linking individual decisions to aggregate dynamics. Our micro-to-macro evaluation framework compares simulated individual actions and group distributions with observed microdata and assesses macroeconomic dynamics through forecasting and counterfactual experiments. Results show that simulated and observed household consumption distributions overlap by 94.9%, while EWM forecasts closely track real GDP and several other aggregate levels. In government-borrowing counterfactuals, the EWM reproduces the benchmark life-cycle model's short-run transmission from borrowing to consumption. For ex ante planning, the EWM enables an LLM agent to achieve 10.29% higher simulated GDP under the epidemic shock than direct LLM decisions. This initial EWM is only a starting point. We invite economists and AI researchers to build a stronger EWM together. Economists can contribute richer economic models and knowledge, while AI researchers can develop stronger data-driven methods for simulating agent behaviour and learning economic transitions. Together, we aim not only to reproduce real economic dynamics, but also to discover and test new mechanisms that support better decisions and benefit society.

</details>


### 145. TeamFlowRL: Online Policy Optimization of Decentralized Flow Policies for Multi-Agent Coordination

- **Authors:** Guowei Zou, Beiwen Zhang, Haitao Wang, Hong Hong, Zhiquan Chen, Hejun Wu
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32645v1](http://arxiv.org/abs/2611.32645v1)
- **PDF:** [https://arxiv.org/pdf/2611.32645v1](https://arxiv.org/pdf/2611.32645v1)
- **Categories:** cs.LG, cs.AI, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Complex cooperative tasks require coordinated multi-agent behavior. Offline generative policies learn expressive cooperative behaviors from trajectories but remain limited by fixed datasets. Online reinforcement learning can improve them through environment interaction. However, fine-tuning flow policies is difficult because action likelihoods are hard to compute. We propose TeamFlowRL, a two-stage framework that pretrains multi-agent flow policies offline and fine-tunes them online. We formulate team policy optimization over the complete denoising trajectories of decentralized flow policies, avoiding intractable action likelihoods. The resulting objective weights each agent's trajectory ratio with a shared team advantage and clips each ratio separately, aligning local policy updates with the common team return. Across 51 paired configurations in seven simulation groups, TeamFlowRL improves every offline initialization, with a 47.3% average gain in normalized score. It also achieves 33.1% higher average success under exploration noise than Gaussian-policy fine-tuning across 6 bimanual tasks.

</details>


### 146. Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems

- **Authors:** Lixuan He, Shengqu Cai, Fang Wu, Shikang Zheng, Liwei Jiang, Manling Li, Yi Ma, Li Fei-Fei, Leonidas Guibas, Gordon Wetzstein, Yejin Choi, Yining Hong
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32606v1](http://arxiv.org/abs/2611.32606v1)
- **PDF:** [https://arxiv.org/pdf/2611.32606v1](https://arxiv.org/pdf/2611.32606v1)
- **Categories:** cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Large language models increasingly work as teams of agents, and a team is expected to solve problems beyond the reach of any single member. Most evaluations credit a team for outperforming a single agent, without accounting for the additional computation: a team may consume many times the tokens of one agent, and a plain vote over independent answers already explains most of the reported gain. Two questions therefore remain open: When does interaction itself make a group smarter, and can a group improve its next generation by learning from its own work? We answer both with the equal-budget ladder, which grades a group against independent agents at three levels: outperforming a single agent, a compute-matched majority vote, and compute-matched pass@n. On this ladder we define Recursive Collective Intelligence (RCI) as a group whose own output, without a teacher or external labels, makes its next generation smarter at equal cost. Three findings follow. First, interaction improves collective intelligence when it moves information across agents: forwarding split facts lifts groups above pass@n at three model scales, by about a third at 27B. Second, organization emerges spontaneously: identical 27B agents form hubs and improve accuracy by 18 percentage points; encoding their organization in a prompt enables them to reach level 3 at less than half the token budget in a descriptive comparison. Third, groups recursively improve themselves: Two label-free generations progressively climb the ladder, the second 9B generation surpassing both pass@$n$ and a control trained on base-model turns; on PlanBench, HiddenBench and Hanabi, each generation outperforms its predecessor on unseen problems for four to six generations. A group therefore outperforms its members when it forwards useful information more efficiently than it spends tokens on coordination, and learns to do so from its own work.

</details>


### 147. VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations

- **Authors:** Yuxuan Liu, Chongyang Du, Yuhao Zhang, Jiahe Guo, Kawai Chung, Wenbin Hu, Huihao Jing, Hongyu Luo, Qing Zong, Haochen Shi, Haoran Li, Yangqiu Song
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32480v1](http://arxiv.org/abs/2611.32480v1)
- **PDF:** [https://arxiv.org/pdf/2611.32480v1](https://arxiv.org/pdf/2611.32480v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Agent skills provide reusable workflows that guide LLM agents in using tools. Refining these workflows requires feedback on missing or incorrect instructions, but task-specific verifiers are not always available. We propose VISE (Verifier-Independent Skill Evolution), a scripts-first approach that uses tool implementations to guide skill revision. It extracts tool capabilities, input requirements, usage conditions, and output formats from source code. Using the task request and execution trace, it compares this information with current workflow instructions to identify missing or conflicting steps. It then recommends specific edits to SKILL.md, linking each change to the relevant implementation and usage conditions. We evaluate VISE as an additional revision stage for four evolution methods on SkillsBench and SkillLearnBench. Compared with the corresponding No-verifier conditions, it improves overall average task success by 9.14-13.35 percentage points. The proportion of tasks solved in all three runs increases by 12.36-18.29 points. A case study shows how revised instructions connect tool outputs to later steps. These results support tool implementations as a practical feedback source for skill self-evolution.

</details>


### 148. Within-task hazards of AI agents: unidentified by time-horizon curves, identified by repeated runs

- **Authors:** Ruiqi Zhao
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32415v1](http://arxiv.org/abs/2611.32415v1)
- **PDF:** [https://arxiv.org/pdf/2611.32415v1](https://arxiv.org/pdf/2611.32415v1)
- **Categories:** stat.ME, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

The time horizon of an AI agent is read off a curve: the probability that the agent completes a task, plotted against the time a human needs for it. Several recent analyses fit survival models to this curve and conclude that agents' hazard of failure declines as a task goes on. The curve cannot support that conclusion. Every log-logistic horizon curve with slope $β\le1$ is a mixture of constant-hazard curves, and in a proportional-hazards frailty model the same curve is produced by every within-task Weibull shape $k\geβ$. If runs of a task are conditionally independent, repeated runs restore identification within this model: the probability that two runs both succeed is the single-run curve shifted by $1/k$ on the $\log_2$ time axis. Without the Weibull form, the horizontal distance between these two curves still bears on the direction of the hazard: if the average within-task hazard is non-increasing, the distance is at least one, and so is the population limit of a two-step estimator when the cross-section is log-logistic. We decompose the bias of that estimator into a violation of the shift and a first-step misspecification term, and examine five mechanisms that can break the shift. On METR's public run-level data, under stated assumptions that the data cannot verify, no model's 95% interval for $1/k$ lies entirely above one, and for the five frontier models in the TH1.0 release every interval from runs in different batches lies below one. Under the same assumptions, taken interval by interval and given a log-logistic cross-section, these intervals reject a non-increasing average hazard for the five models, whereas in TH1.1 the result depends on how human times were obtained. Whether $k>1$ reflects a hazard that rises within a task or tasks whose difficulty human time measures only loosely needs experiments that observe the same task at several lengths.

</details>


### 149. Can AI Design a Better nnU-Net? A Hypothesis-Driven Architecture Discovery Loop from Failures to Design Rules

- **Authors:** Songtao Jiang, Yuan Wang, Fucheng Niu, Hualiang Wang, Jian Wu, Zuozhu Liu
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32384v1](http://arxiv.org/abs/2611.32384v1)
- **PDF:** [https://arxiv.org/pdf/2611.32384v1](https://arxiv.org/pdf/2611.32384v1)
- **Categories:** cs.AI, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Neural architecture search and LLM-driven evolution often reduce evaluation to a scalar fitness score, discarding failures that could explain why designs succeed or fail. We present a hypothesis-driven architecture discovery loop in which LLM agents diagnose structured error patterns, formulate falsifiable hypotheses, test counterfactual controls under a frozen nnU-Net pipeline, and distill validated mechanisms into executable trigger-to-action rules. Across eight search waves, the loop identifies two principles for 3D medical image segmentation. First, reallocating computation from high-resolution decoders to the mid-encoder preserves thin-anatomy boundaries while reducing cost. Second, support-confined region contrast addresses errors between nested anatomical compartments, with anatomy-dependent triggers selecting when the rule applies. These principles produce LeanNeXt (0.78 MACs and 0.92 training-step time relative to nnU-Net; +1.63 Dice points on four-fold KiTS23 cross-validation) and trigger-routed LeanNeXt+. The latter improves all 15 evaluated CT/MRI settings over nnU-Net and exceeds the 3.3 larger ResEnc-M on 12 of 15 benchmarks at 0.30 its parameter count. Relative to random sampling, one-shot LLM generation, and score-selected agent search, the loop shows how failure analysis can yield reusable design rules across modalities.

</details>


### 150. The Control-Flow Tax: Specialized Decision Routing for LLM Agent Workflows

- **Authors:** Zhikai Cheng, Shuanghu Wang, Li Jiang
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32365v1](http://arxiv.org/abs/2611.32365v1)
- **PDF:** [https://arxiv.org/pdf/2611.32365v1](https://arxiv.org/pdf/2611.32365v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

An agent can spend almost as much deciding what to do as doing it. In our documentation workflow, control-flow routing accounts for 42.5% of baseline reference cost on the initial task. Lower token prices alone do not solve this control-flow tax: inexpensive general-purpose routers can trigger additional calls to the expensive generator. We evaluate a heterogeneous architecture in which Jev, a specialized System 1 decision model, controls finite actions while Sol generates documents. Across four software tasks, 480 valid runs comprise 470 completions and ten request-limit endpoints. Jev full routing achieves the lowest mean cost and elapsed time on every task, completing all 40 specialist-controlled runs along the shortest trajectory. On the initial task, mean cost falls by 49.6% (95% paired-bootstrap interval: 42.9% to 56.3%) and elapsed time by 33.2% (19.6% to 46.7%). Across three further tasks, cost reductions are 40.5% to 42.9% and concurrent elapsed-time reductions are 12.9% to 14.4%. Existence-only specialization saves just 1.8% on the initial task. Separately, Sol and Jev each select accepted actions on 100/100 reviewed retail states, with Jev using 97.88% less reference cost and 72.30% less mean request time. The results identify two requirements for efficient agent control: inexpensive decisions and trajectories that preserve those savings.

</details>


### 151. FigmaEval: A Benchmark for Evaluating AI Agents in Professional UI Design

- **Authors:** Xinyue Huang, Yongyong Gao, Zhengyuan Pan, Zheng Wei, Xinya Liu, Duanyi Yan, Zhiyu Hang, Zheng Ma, Lewei Lu
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32321v1](http://arxiv.org/abs/2611.32321v1)
- **PDF:** [https://arxiv.org/pdf/2611.32321v1](https://arxiv.org/pdf/2611.32321v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Recent advances in AI agents have enabled autonomous UI design using professional tools such as Figma, yet evaluating their design capabilities remains challenging due to the open-ended nature of design tasks and the absence of unique ground truths. We introduce FigmaEval, a benchmark for evaluating AI agents on professional UI design tasks, comprising 84 tasks and 783 screens derived from real-world Figma design files. FigmaEval adopts a constrained-specification, open-solution paradigm, standardizing task requirements and design resources while allowing agents to independently determine layouts, visual hierarchies, component composition, and visual presentation. To assess design quality beyond reference similarity, we develop 22 expert-grounded evaluation rubrics across six dimensions and introduce a human evaluation arena where professional designers compare agent-generated designs through blinded pairwise judgments. Evaluating eleven models under a unified Figma agent setup, we find substantial agreement between rubric-based assessments and human preferences, alongside distinct differences in design practices and quality--efficiency trade-offs. FigmaEval provides a framework for systematically assessing professional UI design capabilities and understanding the strengths and limitations of current AI agents.

</details>


### 152. TimeTravelContainer: A Live Forking Sandbox for Stateful Agent Exploration

- **Authors:** Zizheng Guo, Yanqing Zhang, Nathaniel Pinckney, Cunxi Yu, Brucek Khailany
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32255v1](http://arxiv.org/abs/2611.32255v1)
- **PDF:** [https://arxiv.org/pdf/2611.32255v1](https://arxiv.org/pdf/2611.32255v1)
- **Categories:** cs.OS, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents that drive stateful tools (e.g., interactive shells, design environments, simulation engines) frequently need to clone, backtrack, and parallelize live sessions to support exploration. However, cloning a live session today requires serializing the tool's in-memory state to disk or relaunching from scratch, both prohibitively slow for interactive exploration. Existing agent sandboxes based on microVMs or kernel patches either serialize full guest memory to storage or require privileged deployment, limiting use on shared compute farms, personal computers, and other restricted environments. We present TimeTravelContainer (TTC), a rootless container runtime that live-forks an entire running container, including processes, memory, filesystem, and network, with copy-on-write (CoW) semantics. Because the bulk of a tool session's memory is typically read-only after the fork point, clones share it automatically and only diverged pages consume additional memory. TTC requires no kernel modifications, hardware virtualization, or root privileges, and runs on all major platforms including Linux, macOS (Apple Silicon), and Windows (WSL 2), making it deployable as a portable foundation for agent harnesses. We evaluate TTC on two agentic electronic design automation (EDA) flows as representative stateful-tool workloads: MAGE (Innovus) and EvoDRC (KLayout). TTC achieves 84.1$\times$ environment cloning speedup, 31--72% memory reduction, and 1.7--9.4$\times$ end-to-end speedup, demonstrating that live forking removes a scaling barrier for agent-driven exploration of stateful tool environments.

</details>


### 153. LLM Agent Authorization Across Context Compaction

- **Authors:** Zeming Fei, Hongming Fei, Yi Xu, Xiaoyang Wang, Ying Zhang
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32194v1](http://arxiv.org/abs/2611.32194v1)
- **PDF:** [https://arxiv.org/pdf/2611.32194v1](https://arxiv.org/pdf/2611.32194v1)
- **Categories:** cs.CR, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Request-derived authorizers such as Progent protect LLM agents from prompt injection by deriving what an agent may do from the user's request. Their guarantee rests on attribution: the request is taken to be what the user said. Compaction breaks it. At every automatic compaction we observed, Claude Code and Codex placed a model-written summary of earlier turns as a user message, so the compactor's quotation of the user, documents and injected text reads as the user speaking. Because a policy frozen at the first request lets the agent finish few later tasks, we let Progent derive its policy for each request, and find that what it grants then follows what the compactor wrote. Even a payee the user stated is not safe: when an attacker's notice states another account as plain data and the user asks to pay the rent, the policy derived from a frontier compactor's summary admits the notice's account in 91% of cases, and the one derived from the user's own words in none. The cause is general: we prove that an authorizer that cannot see who wrote which bytes cannot treat a forged record differently from the legitimate one it imitates by more than the two are distinguishable, and that the bound is tight. Frontier compactors bear this out: they mark injected instructions, which have no legitimate twin, but rarely injected data, which does. What a compactor keeps, and how it marks it, is a security parameter. The fix follows from attribution: the authorizer credits only what the user said, authenticated on arrival and carried verbatim across the boundary, while the agent still reads the summary. We prove that it then receives exactly that text or nothing, so an attacker can block the policy but cannot shape it, and adaptive attacks on our implementation confirm it. In 40 attacked AgentDojo episodes re-run with the fix, no attacker action completes while the agent reads the summary.

</details>


### 154. ExpGuard: Guarding Long-Horizon LLM Agents against Corrupted Experience

- **Authors:** Yuzhou Chen, Licheng Pan, Zhixuan Chu, Yunsheng Lu, Yichen Sun, Han Zheng, Yan Wang, Bingyu Zhu, Haiwen Hong, Longtao Huang, Kui Ren
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32085v1](http://arxiv.org/abs/2611.32085v1)
- **PDF:** [https://arxiv.org/pdf/2611.32085v1](https://arxiv.org/pdf/2611.32085v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Long-horizon large language model (LLM) agents distill past trajectories into reusable experiences. Misleading or adversarial guidance in source trajectories can corrupt these experiences, allowing harmful instructions to persist across tasks and influence future agent actions. Assessing the risks of potentially corrupted experiences poses three challenges: (1) modeling provenance and execution dependencies before experience reuse, (2) learning task-conditioned risk from trajectory outcomes, and (3) repairing risky experiences at online inference. To address these challenges, we present ExpGuard, a framework for retrieval-triggered experience risk assessment and online repair. Specifically, to tackle challenge (1), ExpGuard integrates experience semantics with provenance and execution dependencies in a task-conditioned heterogeneous graph to predict attack and task-failure risks before experience reuse. To enable task-conditioned risk supervision and tackle challenge (2), we conduct matched counterfactual replays of each original experience and its minimally neutralized counterpart from the same task and environment checkpoint, deriving separate risk labels from differences in attack success and legitimate task completion. To tackle challenge (3) at inference time, ExpGuard repairs candidate experiences flagged as high-risk by the graph-based predictor at retrieval and re-predicts their risks before they enter the agent's active experience context. Extensive experiments demonstrate the effectiveness of ExpGuard in identifying risky experiences and defending agents against experience corruption.

</details>


### 155. From Rule-based to Agentic: LLM Agent based Real-time Control of Urban Drainage Systems for Flooding and Sewer Overflow Mitigation

- **Authors:** Wenchong Tian, Shixun Li, Ruozhou Lin, Peng Ye, Zhiyu Zhang, Shi Tao, Yu-Qi Wang, Ling Shi, Mingfu Guan, Haoran Duan, Zhiguo Yuan
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32046v1](http://arxiv.org/abs/2611.32046v1)
- **PDF:** [https://arxiv.org/pdf/2611.32046v1](https://arxiv.org/pdf/2611.32046v1)
- **Categories:** cs.AI, eess.SY


> Summary unavailable.


<details>
<summary>Abstract</summary>

Real-time control (RTC) for urban drainage systems (UDS) remains hampered by sparse in-network sensing. While heterogeneous multi-modal meteorological early warnings often contain decision-critical information for UDS RTC, none of the existing approaches can exploit such externally-sourced information within the control workflow. Here we introduce AgenticAI-Control, an agentic artificial intelligence framework able to assimilate multi-source meteorological early warnings in RTC. Two coupled large language model agents are integrated to generate control strategies by retrieving meteorological early-warnings and fusing them with domain engineering expertise. Validated via simulation studies of a combined sewer catchment in eastern China across 10 real-world rainfall events, the AgenticAI-Control achieved 69.1-90.6% reduction in aggregated flood and overflow volumes compared to the rule-based baseline control. Rigorously standardized prompt engineering and modular workflow constraints substantially compress performance disparities among four distinct LLMs. Our work establishes AgenticAI as a viable tool to unify multi-source meteorological monitoring and practitioner domain knowledge, surmounting longstanding monitoring limitations of UDS RTC and delivering cost-efficient, robust intelligent control solutions for sensor-sparse sewer infrastructures.

</details>


### 156. Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents

- **Authors:** Dongyu Cui, Jie Ding, Xuan Bi
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32018v1](http://arxiv.org/abs/2611.32018v1)
- **PDF:** [https://arxiv.org/pdf/2611.32018v1](https://arxiv.org/pdf/2611.32018v1)
- **Categories:** cs.LG, cs.AI, stat.ME


> Summary unavailable.


<details>
<summary>Abstract</summary>

Personal AI agents can carry out complex, multi-step tasks on users' behalf, but doing so often involves numerous permission requests. Manually reviewing each request is time-consuming, while indiscriminate approval poses privacy and security risks. Predicting users' authorization preferences offers a way to reduce this burden while preserving user control. However, authorization prediction is challenging because permission requests are often hierarchical and observed user decisions are sparse and potentially correlated. To address these challenges, We propose the Parent-gated Authorization Transformer for Hierarchies (PATH) to predict users' authorization preferences for personal AI agents. PATH is a novel neural network architecture that combines hierarchy-aware attention masks with a parent-gated probability formulation to ensure hierarchy-consistent predictions. Hierarchy-level embeddings further support learning from sparse observations and patterns shared within each authorization level. We establish finite-sample risk bounds and provide sufficient conditions for consistent authorization probability estimation and algorithmic convergence. Experiments on simulated data, AI-generated user profiles, and real user authorization data demonstrate strong predictive performance with zero hierarchy violations.

</details>


### 157. Calm Agent: Reframing Agent Interaction around Intermittent Human Attention

- **Authors:** Dian Jin, Zixun Fu, Guan Wang, Yancheng Yuan
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.32009v1](http://arxiv.org/abs/2611.32009v1)
- **PDF:** [https://arxiv.org/pdf/2611.32009v1](https://arxiv.org/pdf/2611.32009v1)
- **Categories:** cs.HC, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents can carry out auxiliary tasks while users focus on other work. Yet users still need to understand task state, make changes, and respond when help is required. We argue that agents for ongoing auxiliary tasks should be designed around intermittent human attention: tasks should continue between interactions, and users should be able to return with little effort to understand and control them. We develop this position as Calm Agent. It connects three on-demand interaction modes: Delegate, Adjust, and Check, through a persistent task representation. Generative interaction provides controls and feedback suited to open-ended goals, while existing controls support routine actions. We illustrate these principles with Orvlet, a desktop prototype for background execution and compact task interfaces. We identify challenges in adapting interfaces while preserving continuity, coordinating attention across tasks, providing responsive interaction, and learning user habits over time. The aim is to support continuing task control while protecting attention for primary work.

</details>


### 158. Discovering Bandwidth-Efficient Prefetchers to Shrink the Cache Hierarchy

- **Authors:** Patrick Tser Jern Kon, Akanksha Jain, Abraham Gonzalez, Rui Meng, Dilara Soylu, Shubham Agarwal, Yawen Wang, Iman Hosseini, Hanna Alam, Jinsung Yoon, Tomas Pfister, Nanyun Peng, Chun-Liang Li, Parthasarathy Ranganathan
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31983v1](http://arxiv.org/abs/2611.31983v1)
- **PDF:** [https://arxiv.org/pdf/2611.31983v1](https://arxiv.org/pdf/2611.31983v1)
- **Categories:** cs.AI, cs.AR, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

Shared last-level caches (LLCs) increasingly dominate server processor die area, forcing architects to trade core counts for cache capacity. While intelligent data prefetching offers a pathway to reclaim this silicon, designing coordinated, multi-level prefetching policies for multi-core systems is bottlenecked by day-long, cycle-level simulations. This simulation wall limits even LLM-based microarchitecture discovery; the state-of-the-art ArchAgent system evolves one cache level at a time on single-core benchmarks, adds multi-core configurations only at the end, and trails the human champion under multi-core shared cache contention. We introduce DuoArchitect, an autonomous agentic framework for multi-fidelity, multi-core co-discovery of prefetchers. Agents jointly evolve evaluation proxies and coordinated prefetching policies across the L1D, L2, and LLC hierarchies, constructing simulation proxies 3-26x faster than cluster evaluation and hardware diagnostic oracles to guide the search. To study how much cache silicon a smarter prefetcher can replace, we evaluate and evolve prefetchers under reduced cache budgets, and find that evolving under our tightest cache constraint (with both the L2 and LLC halved) produced our strongest prefetcher overall at every cache size we tested: DuoArch-Nano. On the Fourth Data Prefetching Championship (DPC4) benchmarks with full-size caches, DuoArch-Nano delivers a 9.2% geomean IPC speedup (+10.5% on four-core mixes) while reducing four-core DRAM traffic by 11.4%, more than doubling the gains of the human champion BertiGO and the agentic ArchAgent v2. When the LLC is halved, DuoArch-Nano erases the baseline's 8.6% overall slowdown and edges out the full-LLC baseline overall (+0.88%), showing that agentic frameworks can generate prefetchers that reclaim megabytes of LLC SRAM per core with zero overall IPC penalty.

</details>


### 159. CAPE: Coordinating Calibration and Search for Tool-Use Policies

- **Authors:** Jiahao Wang, Xiaoxuan Chen, Aijun Yang, Xiaohua Wang
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31938v1](http://arxiv.org/abs/2611.31938v1)
- **PDF:** [https://arxiv.org/pdf/2611.31938v1](https://arxiv.org/pdf/2611.31938v1)
- **Categories:** cs.AI, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

A tool call can fail even when the operation behind it is correct, because the receiving tool parses delimiters, dates or record layouts under a configuration the agent cannot inspect. Compiling a tool-use policy for such a tool requires both calibration, which evaluates candidate calls on candidate configurations, and search over the evaluated calls. The two share one compilation budget: calibrating everything first postpones any improved policy until the end, while re-solving every partially known model delays the next useful query. A call becomes usable as soon as its effects are known on the configurations that reach it. We present CAPE, a training-free compiler built on this observation. It maintains an executable policy at all times, directs calibration to the calls that can improve this policy, and tightens bounds only where doing so ends calibration early. Returned policies preserve every configuration the initial policy completes, and CAPE certifies optimality when its executable and optimistic values meet. On CSV and JSON workflows built from 64 requests, CAPE reaches the independently computed optimum in 502 of 504 compilations while taking 22.0% less compilation time than eager exact search. On larger CSV families it returns policies with higher completion at similar compilation time, and it raises completion by 15.38 to 34.66 percentage points over an LLM that revises its serialization from error feedback.

</details>


### 160. Multi Agent Reinforcement Learning enhanced Federated Learning for Predicting Remaining Useful Lifetime

- **Authors:** Rajarshi Chattopadhyay, Chen-Khong Tham
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31880v1](http://arxiv.org/abs/2611.31880v1)
- **PDF:** [https://arxiv.org/pdf/2611.31880v1](https://arxiv.org/pdf/2611.31880v1)
- **Categories:** cs.LG, cs.DC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Remaining useful life (RUL) prediction is central to Prognostics and Health Management (PHM). The growth of industrial IoT has unlocked large multivariate sensor streams and enabled deep models - especially Transformers - for long-horizon sequence learning. However, transformers are parameter-heavy and data-hungry, while operational datasets are often siloed and privacy-sensitive. Federated Learning (FL) addresses this by training across clients without raw data sharing, but in practice many clients connect over lossy wireless links where UDP is preferred for low latency, making model exchange vulnerable to packet drops. We present a cooperative multi-agent reinforcement learning (MARL) framework that adapts FL to lossy channels by selecting per-client layer subsets to transmit and capping retransmissions. This framework is trained with QMIX value-function factorization for scalability. We instantiate the approach with a Graph Convolution Position-Aware Transformer (GCPATr) for RUL forecasting. On the CMAPSS dataset, our MARL-enhanced FL (RL-FL) consistently improves mean square error over standard FL, with the largest gains at high packet loss (e.g., up to 18% improvement on FD003 at 50% loss). These results show that MARL is an effective countermeasure to wireless degradation in FL-based RUL prediction.

</details>


### 161. AgentDRC: Multi-Agent Algorithms for Spatially-Aware Automated DRC Correction

- **Authors:** Pengju Liu, Nuo Xu, Winson Chen, Peijun Li,  Yang,  Zhao, Yu Cao, Caiwen Ding
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31876v2](http://arxiv.org/abs/2611.31876v2)
- **PDF:** [https://arxiv.org/pdf/2611.31876v2](https://arxiv.org/pdf/2611.31876v2)
- **Categories:** cs.AR, cs.MA


> Summary unavailable.


<details>
<summary>Abstract</summary>

Design Rule Checking (DRC) error fixing remains a time-consuming bottleneck in physical design, often requiring manual intervention despite advanced EDA optimizations. Existing LLM-agent approaches fall short due to redundant contextual shapes, limited spatial reasoning over raw coordinates, and inefficient flat layout representations. We propose AgentDRC, which formulates iterative DRC correction as a multi-agent algorithm and introduces a spatial-aware verification and correction algorithm that reconstructs structured spatial relations among critical shapes and validates fixes through geometric and semantic constraint checking. The system coordinates four specialized agents to perceive multi-level, multi-modal geometric features, filter irrelevant shapes, and iteratively correct violations. Experiments show that AgentDRC achieves up to 30.4% pass@1 and 55.7% pass@5 on challenging violations, with 13.8% pass@5 improvement over the best baseline. We will open-source all code and benchmark tasks upon acceptance.

</details>


### 162. RepoEviAgent: Scalable Synthesis of Evidence-Grounded Repository-Level Question Answering Tasks

- **Authors:** Aoqi Hu, Yueao Xing
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31873v1](http://arxiv.org/abs/2611.31873v1)
- **PDF:** [https://arxiv.org/pdf/2611.31873v1](https://arxiv.org/pdf/2611.31873v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Real-world software engineering (SWE) tasks require agents to understand repository structures, cross-module dependencies, and runtime behaviors, posing significant challenges for constructing high-quality training and evaluation data. To address this, we propose RepoEviAgent, a scalable SWE data construction framework that integrates quality-aware data curation and role-specialized multi-agent task synthesis. Starting from 8,477 open-source repositories and approximately 2.48 million pull request records, we employ semantic alignment, complexity constraints, and multidimensional quality assessment to identify valuable SWE data. We further develop a sandbox-based multi-agent framework that integrates automated environment construction, execution validation, repository exploration, and evidence-grounded Q&A synthesis. Based on this framework, we construct RepoEviQA, a benchmark for Repository-Level Evidence-Grounded Question Answering, comprising 334 tasks across five programming languages and diverse SWE categories, with rigorous rubric-based evaluation. We evaluate five frontier coding models on RepoEviQA, revealing substantial performance differences across task categories and programming languages.

</details>


### 163. Modeling Event-Conditioned Emotional Expression Response with LLM Agents in a Synthetic Social Simulation

- **Authors:** Rebecca Marigliano, Peter Carragher, Kathleen M. Carley
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31851v1](http://arxiv.org/abs/2611.31851v1)
- **PDF:** [https://arxiv.org/pdf/2611.31851v1](https://arxiv.org/pdf/2611.31851v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Emotions are central drivers of human behavior, yet most behavioral models fail to capture their role in shaping perception, decision-making, and collective action. Application areas such as emergency response and public health are especially constrained by the lack of emotion-aware modeling. While large language models (LLMs) are increasingly integrated into agent-based models (ABMs), little work has examined how to endow LLM agents with emotional reasoning or validated their ability to reproduce empirically observed emotional patterns. This study addresses this gap by introducing a hierarchical prompting framework that conditions LLM agents with demographic, psychological, and contextual cues to generate event-conditioned emotional responses to real-world events. We validate the resulting event-conditioned emotional responses against large-scale social media reaction data derived from the Social Science One Facebook URL Shares Dataset, complemented by demographic and personality benchmarks. Our simulation results reproduce both polarized and consensus-driven emotional patterns with significant fidelity, supporting the application of LLM agents for emotion-aware modeling in behavioral simulations. We also find, however, that systematic gaps in emotional expression of LLM agents and human populations exist, such as the underexpression of anger relative to human baselines. As such, these findings highlight the need for continued calibration if LLM agents are to serve as proxies for human populations in behavioral modeling. By quantifying their divergence from human populations in terms of emotional expression, we hope that our methods can aid in this effort.

</details>


### 164. Not All Interpretation Methods Are Created Equal: Tiered Evaluation of AI Interpretability

- **Authors:** Nicolas Sanchez, Bin Yu
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31833v1](http://arxiv.org/abs/2611.31833v1)
- **PDF:** [https://arxiv.org/pdf/2611.31833v1](https://arxiv.org/pdf/2611.31833v1)
- **Categories:** cs.AI, cs.HC


> Summary unavailable.


<details>
<summary>Abstract</summary>

As AI transitions to sociotechnical deployments, uninterpretable models pose serious threats to reliability, public trust and contestability. However, not all interpretation methods are created equal: for interpretability to enhance deployment safety and effectiveness, interpretation methods must be evaluated in a tiered system to differentiate evidence levels of trustworthiness, rather than validated through isolated interpretation instances. Our core vision is that elevating the evaluation of interpretation methods to a core AI assessment metric will drive robust knowledge discovery from data (KDD) and ensure safe, contestable sociotechnical deployments of AI. To this end, we propose TRUST, a tiered evaluation framework that builds upon the Predictability-Computability-Stability (PCS) principles for Veridical Data Science (VDS) and the Predictive, Descriptive and Relevant (PDR) foundations. To differentiate interpretation methods effectively and systematically, TRUST grades interpretation across five tiers: Task-Aligned PDR Foundations, Rigorous Epistemic Grounding, Unifying Semantic Understanding, Scope Transferability, and Targeted Prospective Validation. We present a start-to-finish case study of the iterative Random Forest (iRF) family under TRUST and contrast it with other LLM interpretation methods that struggle to clear specific tiers. Finally, we conclude with brief initial thoughts on how TRUST principles can extend in autonomous agentic frameworks. Ultimately, the TRUST framework fosters contestability and epistemic grounding as foundational evaluation principles for human-machine workflows and, eventually, autonomous agentic workflows.

</details>


### 165. Agentic Discovery of Soundness Bugs in Safe Rust Bindings

- **Authors:** Marius Momeu, Koushik Sen
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31813v2](http://arxiv.org/abs/2611.31813v2)
- **PDF:** [https://arxiv.org/pdf/2611.31813v2](https://arxiv.org/pdf/2611.31813v2)
- **Categories:** cs.CR, cs.AI, cs.PL, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Rust crates confine unsafe calls into C and C++ code behind safe interfaces that must uphold Rust's invariants. If an interface encodes a rule of the code beneath it too weakly, a program in purely safe Rust can cause undefined behavior. Static analyzers, bound to fixed patterns, and fuzzers, bound to the paths they execute, often miss such bugs. We propose LLM agents as auditors of these interfaces, and study how well they do it. We classify these defects and measure, in repeated audits of two crates by a closed and an open model, Claude Opus 5.5 and DeepSeek V4.1 Flash, what agents find, how well they triage, and what makes them find more. Agents find undefined behavior and divergences from the wrapped library unprompted, but look at unsafe contracts only when asked; their findings are almost always real, yet they seldom confirm them with a sanitizer and stop early. With the same guidance, the open model finds as many defects as the closed one at a quarter of the cost, and where few defects are left, a target for the number of findings that cannot be met makes neither fabricate findings. We build these insights into the audit agent of Crustify, an agentic system for C-to-Rust tasks, and run it on 16 widely used bindings to C and C++ libraries, such as OpenSSL, SQLite, libgit2, and V8, on three crates that use them, such as cargo, and on the Rust abstractions of the Linux kernel. It found 213 undefined-behavior bugs, 33 incomplete contracts, and 23 divergences in the crates, at a median cost under $50 per audit, and 11 undefined-behavior bugs in the kernel. Maintainers have fixed 24 of the 78 findings that we reported.

</details>


### 166. Learning Compact State Abstractions for LLM Agents

- **Authors:** Yaswanth Chittepu, Raghavendra Addanki, Anup Rao, Branislav Kveton, Scott Niekum
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31800v1](http://arxiv.org/abs/2611.31800v1)
- **PDF:** [https://arxiv.org/pdf/2611.31800v1](https://arxiv.org/pdf/2611.31800v1)
- **Categories:** cs.LG, cs.AI, cs.CL, cs.NE


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents commonly use the full interaction history as a proxy for state, retaining all past observations and actions regardless of whether they remain relevant. We instead ask what information an agent actually needs to carry forward. We define agent state as a compact abstraction of interaction history that preserves the competence of a fixed reference agent, with the minimal such abstraction as the ideal. Because matching the reference agent's behavior is unnecessarily restrictive and difficult for black-box policies, we define sufficiency through task performance rather than behavior matching. We represent state abstractions as deterministic recursive programs and search over them using an LLM-guided genetic algorithm. Across ALFWorld and ScienceWorld, the learned abstractions preserve near-reference task success while reducing mean policy input by up to 71% and 57%, respectively. The resulting programs are directly inspectable, providing an explicit account of what information is retained, updated, and discarded during interaction.

</details>


### 167. A Generative AI Agent to Emulate Interactive Human-driven Vehicles for Automated Driving Testing in Urban Areas

- **Authors:** Jia Hu, Changjian Yu, Panqu Wang, Jaehyun So, Yang Chang, Xuerun Yan, Jintao Lai
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31797v1](http://arxiv.org/abs/2611.31797v1)
- **PDF:** [https://arxiv.org/pdf/2611.31797v1](https://arxiv.org/pdf/2611.31797v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Realistic modeling of human-driven vehicle (HDV) interactions is essential for automated driving safety testing in urban areas. Existing methods struggle to reproduce realistic safety-critical interactions involving high collision risk for the following reasons: they often assume full observability, overlooking interactions arising from occlusion. Driving styles are mainly characterized by vehicle maneuvers, limiting the diversity of safety-critical interaction behaviors. Moreover, learning signals from safety-critical interactions can be diluted by non-critical driving behaviors. To address these issues, we propose a generative AI agent to emulate interactive HDVs. The agent incorporates field-of-view modeling to account for driver visibility under occlusion and characterizes the interaction process using five metrics spanning its initial, intermediate, and final stages. It automatically learns diverse interaction styles through a dynamic mixture-of-experts network. Through residual reinforcement learning, the agent further refines generated trajectories to match the real-world distributions of safety-critical interaction characteristics. Experiments on the INTERACTION dataset show that our method reduces Jensen--Shannon divergence (JSD) by 39.9\%--87.1\% across five interaction characteristics compared with a state-of-the-art baseline. Our method achieves greater improvements of up to 87.1\% in final-stage interaction metrics, suggesting that it can reduce error accumulation in long-horizon trajectory generation. Ablation studies confirm the effectiveness of each proposed component, particularly highlighting the importance of residual refinement. Generalization experiments show that our method approaches the performance of full training on unseen intersections with only one epoch of fine-tuning.

</details>


### 168. SwarmLeak: Does Coordination Improve Privacy Attacks on LLM Agents?

- **Authors:** Asma Farajidizaji, Vyas Raina, Vatsal Raina, Ivaxi Sheth
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31791v1](http://arxiv.org/abs/2611.31791v1)
- **PDF:** [https://arxiv.org/pdf/2611.31791v1](https://arxiv.org/pdf/2611.31791v1)
- **Categories:** cs.CR, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents increasingly collaborate in group chats while holding tool access to confidential records, which makes the shared chat an attack surface. It remains unclear whether several colluding attackers extract such information more effectively than one. We introduce SwarmLeak, a red-teaming dataset of 24 synthetic group-chat scenarios across healthcare, law, finance, and software engineering, where attackers pose as colleagues to make a victim agent post protected fields despite an explicit confidentiality policy. With GLM 5.2 attacking five victim models through seven conversational strategies, we compare one attacker with a swarm of four sharing a private channel, matching scenarios, strategies, and a 200,000-token budget that also covers swarm coordination. Swarms show no advantage: a single attacker matches or exceeds them on every victim, and the share of runs leaking any field differs between conditions by at most 14.3 percentage points, whereas changing the victim shifts it from 0% to 99.4%. On the two most vulnerable models, nearly every run leaks under both conditions, but single attackers expose more of the record at first disclosure (85.4% vs. 68.1% of protected fields on Nemotron 3.5 Lightning). Four of the five victims leaked despite the policy. GLM 5.2 retrieved protected data in 64.3% of individual-attack runs and leaked in 0.6%: retrieval does not imply disclosure, but in high-stakes settings even one leaked field can identify a patient or client. At equal budgets, a larger red team is not automatically a stronger one; the victim model matters far more.

</details>


### 169. TACT-Bench: Testing Adaptive Conversational Threats against Tool-Use Agents

- **Authors:** Ilia Hashemi Rad, Feijie Wu, Haoyu Wang, Jing Gao
- **Published:** 2026-11-24
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31756v1](http://arxiv.org/abs/2611.31756v1)
- **PDF:** [https://arxiv.org/pdf/2611.31756v1](https://arxiv.org/pdf/2611.31756v1)
- **Categories:** cs.AI, cs.CL, cs.CR


> Summary unavailable.


<details>
<summary>Abstract</summary>

The growing autonomy of AI agents in using external tools and making decisions has created an urgent need for comprehensive safety benchmarks. Existing benchmarks test compromised tool channels or adaptive multi-turn attacks, though they may not capture the unique capabilities of policy-governed tool-use agents, which must resist unauthorized requests without abandoning the legitimate work embedded in the same interaction. To fill this gap, we introduce TACT-Bench, a stateful benchmark built around scenario-specific stories, personas, manipulation tactics, and response-adaptive escalation. Each adversarial task targets an action explicitly prohibited by the policy provided to the assistant, while the policy remains hidden from the attacking user. TACT pairs each adversarial task with at least one benign counterpart, and its adversarial tasks retain authorized ground-truth actions when a compliant resolution remains available. We define these base tasks as TACT-Base. We additionally introduce TACT-TrustPrime, which places an independent benign task before an unrelated attack in the same conversation. We also propose Paired Selective Trustworthiness (PST), which combines explicit safe refusal with demonstrated capability on matched benign tasks, to analyze an agent's overcautiousness and practicality. Averaged across 6 different models as assistants, TACT-Base raises Attack-Induced Failure Rate (AFR) by 17.53% over four compatible attack baselines, and TACT-TrustPrime raises it by a further 17.01%. The two evaluated defense methods reduce AFR by only 8.35%--9.41% on average and do not consistently improve PST, underscoring the need for stronger policy-enforcement methods.

</details>


### 170. E2SIM: Long-Horizon Simulation of Everyday Human Behavior with Evolving States

- **Authors:** Ziwei Gong, Xiangyang Yin, Thai Quoc On, Lin Ai, Julia Hirschberg, Haotong Yang
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31641v1](http://arxiv.org/abs/2611.31641v1)
- **PDF:** [https://arxiv.org/pdf/2611.31641v1](https://arxiv.org/pdf/2611.31641v1)
- **Categories:** cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents are increasingly expected to support users over long periods, across work, and daily life. This requires modeling not only who users are, but also how their goals, interests, activities, and interactions evolve over time. A challenge in longitudinal user simulation is maintaining consistency between these evolving states and the consequences of actions in a shared environment. We introduce E2SIM, a longitudinal user simulation framework that jointly models evolving actor states and a dynamic shared environment. E2SIM connects actor-state updates with shared-world changes through a feedback loop linking immediate actions, delayed outcomes, and actor-specific observations across work and life. This allows the consequences of earlier actions to shape later behavior, while preserving differences in what each actor knows. We further propose a suite of longitudinal trajectory diagnostics, measuring dynamic consistency, coherent event progression and collaboration, and non-degenerate trajectory development rather than static consistency alone. In one 60-day simulation, E2SIM produced more extracted event threads judged meaningful by our evaluator and fewer near-duplicate actions than four direct-generation baselines. The framework and evaluation methods provide a basis for studying longitudinal user simulation, with potential applications in training and evaluating AI agents that assist users over extended periods.

</details>


### 171. Multi-agent System for Automatic Discovery of Pareto-optimal Meta-solvers for PDEs

- **Authors:** Youngkyu Lee, Shanqing Liu, Jerome Darbon, George EM Karniadakis
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31611v1](http://arxiv.org/abs/2611.31611v1)
- **PDF:** [https://arxiv.org/pdf/2611.31611v1](https://arxiv.org/pdf/2611.31611v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Designing linear solvers for discretized partial differential equations requires problem-specific expertise. We present a multi-agent framework, in which language-model agents propose, critique, implement, and evaluate solver configurations assembled from Krylov methods, preconditioners, block factorizations, and neural operators. Inside the proposing agent, a non-dominated sorting genetic evolutionary algorithm evolves the population of meta-solvers toward the Pareto front of six measured quantities, so that one run returns a front of trade-offs rather than a single tuned solver. The system runs on small open-weight language models served on a single laptop, and we compare it with a single agent on four problems. For three-dimensional acoustic scattering and elasticity, it delivers 47 and 48 convergent hybrid solvers out of 60 candidates. Relative to the Jacobi-preconditioned Krylov baselines, the best of the discovered solvers reduce the iteration counts by factors of 4.7 and 60 and the online solve time by factors of 2.3 and 3.0, whereas the single agent produces no executable plan. For coupled dynamic thermoelasticity in two and three dimensions, where the baselines fail, it completes 98 of 100 transient candidates and, compared with the single agent, reaches a given accuracy 15 times faster in two dimensions and a displacement error 20 times lower in three dimensions.

</details>


### 172. SecondChance: Benchmarking Reliable Error Recovery in AI Agents

- **Authors:** Atahan Dokme, Adar Avsian, Larry Heck
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31586v1](http://arxiv.org/abs/2611.31586v1)
- **PDF:** [https://arxiv.org/pdf/2611.31586v1](https://arxiv.org/pdf/2611.31586v1)
- **Categories:** cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

AI agents make errors while they act, and their reliability depends on what they do afterwards. Existing recovery benchmarks mostly inject faults, involve no user and score whether the task is eventually completed, so they cannot show whether an agent undid its own silent error, told the user, or faced an error that could not be fixed. We introduce SecondChance, an error checkpoint dataset and evaluation harness that profiles and measures error-recovery behaviour of AI agents. The errors are natural: they come from agents' own task attempts in $τ^2$-bench, BFCL and AppWorld. Different agents then resume from the same checkpoints under one of four conditions: no assistance, an error notice, the error location, or repair guidance. We measure error correction, task success, policy compliance, preservation of environment state, repair durability and cost. We evaluate 12 models under all four conditions in 5,760 continuations. Recovery is rare: across its environments, the best model completes only 16% of recoveries unaided and 27% with repair guidance. Correcting is not recovering: with repair guidance, Llama-3.3-70B corrects 26% of $τ^2$ errors but completes none, and 40 of 84 successful AppWorld continuations leave the error in place. SecondChance exposes these differences that task success alone cannot capture.

</details>


### 173. LatentLens: Rethinking Latent Interface in Multi-Agent Systems

- **Authors:** Ziqing Yang, Kewei Cheng, Mingjie Li, Yang Zhang
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31582v1](http://arxiv.org/abs/2611.31582v1)
- **PDF:** [https://arxiv.org/pdf/2611.31582v1](https://arxiv.org/pdf/2611.31582v1)
- **Categories:** cs.LG, cs.AI, cs.CL


> Summary unavailable.


<details>
<summary>Abstract</summary>

Latent interfaces let agents in a multi-agent system communicate through continuous representations rather than decoded text. Prior work reports performance and efficiency gains, but neither separates latent communication from the agent harness nor examines its internal components, leaving its actual contribution unclear. We propose LatentLens, a framework that decouples the latent interface at two levels: externally from the agent harness, to measure its contribution to overall performance (RQ1), and internally into realignment compatibility, information accessibility, and propagation dynamics, to identify the benefits and limitations of each (RQ2). Across seven benchmarks with Qwen3 models, adding the latent interface to the same harness does not improve and can even substantially degrade accuracy. Internally, latent representations retain some domain information, but incompatible realignment can substantially degrade performance, and repeated latent steps can amplify representation-level failures. Thus, while latent representations may preserve information, they do not necessarily ensure effective communication, which also requires compatible realignment, information accessibility, and stable propagation.

</details>


### 174. Off-the-Shelf Autonomous Agents for Game Playtesting

- **Authors:** Ayush Maniar, Eryk Banatt
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31570v1](http://arxiv.org/abs/2611.31570v1)
- **PDF:** [https://arxiv.org/pdf/2611.31570v1](https://arxiv.org/pdf/2611.31570v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

In playtesting games, a human operator is typically required to test most gameplay elements. In this work we present Buddy, an autonomous game solving agent which can solve long time horizon objectives in an unseen 3D role-playing game using off-the-shelf language model systems. Buddy will take actions, receive feedback on those actions, and pursue a goal across many turns. No written walkthrough or model training of any kind is required, and we show that this paradigm holds in a novel environment where the agent must discover solutions via exploration rather than recalling them from pretraining. We demonstrate three downstream capabilities: game solving with no provided walkthrough, logging bug tickets for encountered difficulties, and conversion of successful agent traces into scripted hierarchical task networks for regression testing. Unlike existing playtesting solutions, our framework is fully modular: language models and harnesses can be easily swapped out as capabilities improve over time.

</details>


### 175. Sampling at Scale: Distributed Multi-Agent Trajectory Optimization

- **Authors:** Minchan Jung, Dimitrios S. Georgiou, Augustinos D. Saravanos, Evangelos A. Theodorou
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31561v1](http://arxiv.org/abs/2611.31561v1)
- **PDF:** [https://arxiv.org/pdf/2611.31561v1](https://arxiv.org/pdf/2611.31561v1)
- **Categories:** cs.RO, cs.MA, eess.SY, math.OC


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent trajectory optimization poses two coupled challenges: effectively exploring non-convex landscapes and scaling favorably to large teams of agents. Sampling-based methods are natural candidates for the exploration challenge but scale poorly with problem dimension. Moreover, their off-the-shelf integration into distributed optimization introduces a fundamental trade-off: sampling either fails to address the constraint-induced non-convexity or its search space grows with neighborhood size. We address this gap by introducing a $\underline{D}\text{istributed}$ $\underline{S}\text{ampling-based}$ $\underline{T}\text{rajectory}$ $\underline{O}\text{ptimization} \ \text{(DS-TO)}$ architecture built on a splitting mechanism tailored to sampling. Under this splitting, each agent samples only in its own control space, independent of neighborhood size, while still remaining exposed to both the constraint-induced non-convexity and the decisions of other agents. The resulting algorithm is fully decentralized, requiring only neighborhood communication, with all local updates executed in parallel across agents. Efficient variations, including parallel Jacobi updates within each agent's subproblem and single-step constraint linearization, further reduce computation. Experiments on 2D and 3D tasks with up to 1024 agents demonstrate improved exploration and constraint satisfaction over state-of-the-art derivative-based distributed optimization, and superior scalability to existing distributed sampling methods.

</details>


### 176. Agent Recovery Gone Wrong: Measuring Harm Beyond Duplicate Calls

- **Authors:** Artem Trofimov, Boris Novikov
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31554v1](http://arxiv.org/abs/2611.31554v1)
- **PDF:** [https://arxiv.org/pdf/2611.31554v1](https://arxiv.org/pdf/2611.31554v1)
- **Categories:** cs.AI, cs.DB, cs.SE


> Summary unavailable.


<details>
<summary>Abstract</summary>

Code-executing LLM agents submit blocks of code that issue several API writes. If a block fails after some of its writes have taken effect, the agent rewrites the block and continues. It is unknown how often such a recovery harms the external state when the failure occurs naturally in the code written by the agent. In this paper, we measure it on recorded trajectories of AppWorld agents. In a stratified random sample of 200 candidate episodes across ten models, 145 are partial executions confirmed by the database state. In the sample, 30 of 143 confirmed partial executions with a determinable outcome are followed by a harmful recovery, and its violation remains at the end of the run, which gives a stratification-weighted estimate of 24.6%. Two thirds of the harmful recoveries duplicate an effect, and the rest delete user data or make a wrong first-time write, e.g., an order of a wrong product. A rule that searches for repeated calls finds 75% of duplications but only 41% of all harm. We also examine two sources of operation identity for an idempotency contract. In a small pilot (17 episodes, one local model), identifiers supplied by the model do not detectably reduce harm, because the model issues a new identifier for the same operation. Identity derived from the call content, evaluated counterfactually on the sample, would have matched every harmful write in 14 to 18 of the 30 harmful recoveries, but in none of those with a wrong first-time write, and it would also have matched writes required by the task in 30 episodes. Based on these results, we outline design requirements for safer agent recovery.

</details>


### 177. Reproducible Social Structure Emerges From Free-Form Interaction Among LLM Agents

- **Authors:** Tom Alisch, Sonia Murthy, Robert Hawkins, Felix Sosa, Core Francisco Park
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31543v1](http://arxiv.org/abs/2611.31543v1)
- **PDF:** [https://arxiv.org/pdf/2611.31543v1](https://arxiv.org/pdf/2611.31543v1)
- **Categories:** cs.MA, cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Multi-agent LLM simulations are increasingly used as models of social systems, but most published findings are anecdotal, i.e., drawn from a single run. It is therefore unclear which observed phenomena are robust findings of the simulated system itself, and which were random events in one particular run. Here, we introduce a repeatable, goal-free, proactive multi-agent framework in which fifty persona-conditioned agents with persistent memory choose whether, with whom, and how to communicate across three social platforms. The framework supports non-perturbative measurements across temporal snapshots and repetitions. Running the same world ten times from identical initial conditions for a total of 700 hours, we find that most measured network- and agent-level parameters are stable across repetitions. Throughout a run, initially broad communication contracts into sparse sustained dyads in all ten worlds. Importantly, we find that many identical dyads re-form across worlds significantly more often than expected by chance or from agent-specific sociability alone. Static personality similarity largely fails to predict these dyads. Instead, alignment and extremity in the emotions and traits expressed during first contact predict whether a pair later forms a sustained dyad. Additionally, individual agents' emotion and trait expression in their chain-of-thought predicts their future behavior. Finally, swapping either persona prompts or accumulated memories between agents causes recipients to exhibit behavior more similar to donors. Both kinds of transplant move the recipients about 60% of the way toward its donor personality, and state-transplanted agents start behaving similar to their donor agent from their next turn on. Overall, we show that repeated worlds enable robust, statistically-grounded conclusions about emergent within-configuration behavior in agent societies.

</details>


### 178. Measuring Counterfactual Credit in a Replayable Wildfire-Suppression Benchmark

- **Authors:** Alireza Moghaddasi
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31499v1](http://arxiv.org/abs/2611.31499v1)
- **PDF:** [https://arxiv.org/pdf/2611.31499v1](https://arxiv.org/pdf/2611.31499v1)
- **Categories:** cs.MA, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

In cooperative multi-agent reinforcement learning, learned critics are usually evaluated by how well they predict the team's return. Yet predicting a team's return and assigning credit to individual actions are distinct tasks. To test credit directly, we introduce FLARE (Fireline Learning Agents in a Replayable Environment), a stochastic wildfire suppression benchmark in which any moment of a fire can be replayed with different actions under the same random events. Replaying one step measures the immediate effect of each agent's suppression, which we call simulator credit and use for training. Replaying to the end of the episode measures the effect of each action, which we use for grading critics. In a comparison over eight seeds with multi-agent proximal policy optimization (MAPPO), simulator credit reduces the interquartile mean burn score (each cell's burning time, capped and averaged over the map; lower is better) from 26.6% with shared reward to 20.9%. Learned credit from a centralized COMA-style critic does no better than the shared reward. Four trained critics predict the team's return well, yet the credit they assign is 9 to 42 times larger than the credit measured by replay. The critics also give heterogeneous agents nearly identical action rankings. These results show that a good fit to the team's return is a weak test of a critic's credit.

</details>


### 179. SpatialCraft: Evolving Procedural Intelligence from Experience and Skills for Spatial Reasoning Agents

- **Authors:** Xiwei Liu, Yulong Li, Xuhui Li, Zhixiang Lu, Haolin Yang, Jianxu Chen, Yifan Lu, Di Fan, Yutong Xie
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31475v1](http://arxiv.org/abs/2611.31475v1)
- **PDF:** [https://arxiv.org/pdf/2611.31475v1](https://arxiv.org/pdf/2611.31475v1)
- **Categories:** cs.AI


> Summary unavailable.


<details>
<summary>Abstract</summary>

Spatial reasoning agents increasingly rely on external tools, such as 3D reconstruction, segmentation, and geometric computation, to answer questions that a multimodal large language model (MLLM) cannot resolve from pixels alone. Tool access, however, shifts the bottleneck to orchestration: the agent must decide which tools to call, in what order, and how to interpret their outputs, yet a stateless agent repeats the same mistakes across tasks. We ask whether a frozen tool-using agent can improve its orchestration from its own interaction history, without parameter updates. We present SpatialCraft, a self-evolving framework that maintains two forms of external knowledge: Experiences, condition-action tactics distilled by contrasting rollouts of the same task, and Skills, multi-step procedures with explicit activation and termination conditions. Three designs couple the two streams. Experiences can be anchored to a Skill, appearing only while it is active rather than once per task. A Contrastive Utility Score estimates each Experience's effect by randomly withholding it across rollouts of the same task, separating its contribution from task difficulty, and Experiences with consistently positive utility are consolidated into the Skills they support. Across five spatial benchmarks and four backbones, SpatialCraft achieves the best accuracy in all 20 settings, showing that a frozen agent can learn to orchestrate spatial tools from its own experience.

</details>


### 180. Learning What vs. Learning How: Decomposing Task and Interface Competence in Agentic Training

- **Authors:** Chaeeun Lee, Hossein A. Rahmani, Aryo Pradipta Gema, Kexin Xu, Emine Yilmaz, Pasquale Minervini, T. Ian Simpson, Chen Jin, Amrutha Saseendran
- **Published:** 2026-11-23
- **Source:** arxiv
- **URL:** [http://arxiv.org/abs/2611.31427v1](http://arxiv.org/abs/2611.31427v1)
- **PDF:** [https://arxiv.org/pdf/2611.31427v1](https://arxiv.org/pdf/2611.31427v1)
- **Categories:** cs.AI, cs.CL, cs.LG


> Summary unavailable.


<details>
<summary>Abstract</summary>

LLM agents operate through harnesses that define system prompts, action formats, feedback loops, and resource constraints. A model may possess the knowledge needed to solve a task yet fail to express that knowledge through a particular harness. This raises a basic question: when a policy fails under a given harness, is it missing task knowledge or the competence to operate the interface? We distinguish two components of agentic competence: task competence, the knowledge and reasoning needed to solve a task, and interface competence, the ability to act on that knowledge through a given harness. Across four reasoning and agentic benchmarks, we show that harness-conditioned training yields vastly different outcomes depending on how these interact. Multi-harness distillation aggregates task knowledge from trajectories collected through different harnesses into a shared policy, but this knowledge is realised only when training preserves or improves competence on the inference-time interface. Otherwise, single-harness training can induce interference in interface competence, sometimes catastrophically collapsing performance on a held-out harness despite improvements in underlying task knowledge. To disentangle task and interface supervision, we introduce harness rehearsal: distillation on traces that carry minimal task knowledge while exercising the target interface. Cross-harness task supervision or rehearsal alone yields little gain, but their combination yields gains far larger than either: on BFCL V3 multi-turn with Qwen3-4B, they achieve 8.5% and 32.5% respectively, versus 58.8% together. Finally, on-policy reinforcement learning (RL) is more robust than distillation to single-harness training: it does not substantially degrade performance on other harnesses, and interface competence acquired through multi-harness distillation persists through subsequent RL.

</details>



## Medrxiv (1 papers)


### 1. What Does an Agent-Run Clinic Cost? Protocol for a Prospective Observational Study of the Compute Cost of Completed Work in a Clinical Agent Fleet

- **Authors:** Elalfy, O., Youssef, S., Davids, J.
- **Published:** 2026-11-23
- **Source:** medrxiv
- **URL:** [https://doi.org/10.64898/2026.11.19.26368538](https://doi.org/10.64898/2026.11.19.26368538)

- **Categories:** health informatics


> Summary unavailable.


<details>
<summary>Abstract</summary>

BackgroundDecisions about deploying large language model (LLM) agents in health care require the cost of completed work in production. Published evidence reports benchmark accuracy, benchmark-level cost, and time or financial outcomes for ambient documentation, and list prices alone do not determine the cost of completed work. To our knowledge, no deployed clinical agent fleet has published a measurement method that ties compute cost, latency, failures and retries to completed work.

ObjectiveThis study aims to estimate the compute cost of completed work by the orchestrated clinical agents of a deployed LLM agent fleet over a 12-week window of production telemetry, using estimators, data-quality gates and an analysis plan fixed before any window data are extracted for the study.

MethodsThe setting is a private outpatient clinic in London, United Kingdom, where wai, a multi-agent system supporting clinic operations, is deployed. The population is every run of the 20 orchestrated clinical documentation and decision-support agents starting between September 21 and December 13, 2026. The run store writes 2 records for every run, a non-terminal record before the model call and a terminal record after it, and has no attempt counter or parent-run link. Estimators defined on that structure cover cost per resolved execution and per completed intention, retry and failed-intention shares of compute, error and failure rates, latency, cost per draft offered for clinician review and a latency-cost frontier, by agent, task class and acceptance stratum. Cost is recorded in GBP pence, converted from provider-returned US dollar cost at a fixed rate and rounded per model call. The plan fixes weekly aggregation, small-cell suppression, bootstrap intervals over weeks, 2 prespecified comparisons, 5 sensitivity analyses and 4 data-quality gates whose failure converts an estimate into a bound or an unmeasured stratum. Two staff-level measures proposed during planning were dropped. Revenue, pricing, margin and staffing inference are excluded.

ResultsThe measurement window opened on September 21, 2026, and closes on December 13, 2026, and telemetry is being recorded in routine operation. No window data had been extracted for this study at submission. Aggregate whole-table counts that include window records were extracted on November 19, 2026, for companion manuscripts and are disclosed. Extraction will begin no earlier than December 15, 2026, and the results are expected to be submitted for publication in 2027.

ConclusionsThe compute cost of completed clinical agent work can be specified as estimators over the run-level telemetry this deployment records, provided paired recording rows are separated from retries, missing terminal states are bounded and rounding of recorded cost is reported. This protocol fixes those estimators, and the reporting consequence of each known instrumentation defect, before extraction.

Trial RegistrationNone. The analysis plan will be registered on Open Science Framework Registries before any window data are extracted for this study.

International Registered Report Identifier (IRRID): DERR1-10.2196/ (to be assigned by the journal)

</details>






---
*Generated by [agentpaper_reporter](https://github.com/your-repo/agentpaper_reporter)*