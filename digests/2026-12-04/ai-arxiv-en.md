# ArXiv AI Research Digest 2026-12-04

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-04 00:49 UTC

---

# ArXiv AI Research Digest
**2026-12-04**

---

## Today's Highlights

The ArXiv submissions from Dec 2-3, 2026, reveal a field maturing beyond pure capability gains toward robustness, efficiency, and trustworthiness. A notable shift is the emergence of "Neural Aerodynamics" evaluation frameworks (*AeroPartBench*) that expose fundamental flaws in how we benchmark physical predictions, alongside a surge in methods addressing the computational costs of large models (*Fast and Adaptive Visual Memory*, *Permuted Evolutionary Tuning*). Perhaps most significantly, the boundary between linguistic and physical reasoning blurs with *SpatialDarwin* applying evolutionary principles to spatial understanding and *Crashtral* bringing foundation models to vehicle safety simulation. The landscape also sees renewed focus on verification mechanisms, from *Additive write-time verification* correcting decoding errors to *LLM Judges* being scrutinized for what they actually measure in financial QA.

## Key Papers

### 🧠 Large Language Models (architecture, training, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Permuted Evolutionary Tuning Improves Protein Language Modeling for Variant Effect Prediction](http://arxiv.org/abs/2612.04304v1) | Saar Shoer, Etowah Adams, Robert Steele et al. | Explores how permuting model parameters during evolutionary training can improve protein fitness prediction, offering a novel approach to understanding protein landscape navigation that could accelerate drug design and variant effect analysis. | 
| [Free energy of single-layer neural networks: General bounds beyond convexity and an exact Gaussian-mixture formula](http://arxiv.org/abs/2612.04281v1) | Francesco Camilli, Pierluigi Contucci, Federica Gerace et al. | Derives variational upper bounds on free entropy for single-layer networks trained on Gaussian inputs, providing rigorous theoretical guarantees that extend beyond convex loss functions and hold uniformly across deterministic weight distributions. | 
| [Infinite Fourier Features: A Harmonic Generalization of Fourier Feature Networks](http://arxiv.org/abs/2612.04189v1) | Juan Molina, Francisco Sahli Costabal | Introduces Infinite Fourier Features ($\infty$FF), generalizing Fourier Feature networks by applying sine and cosine functions through learnable integral operators rather than fixed random projections, potentially improving coordinate-based neural representation frequency modeling. | 
| [What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA](http://arxiv.org/abs/2612.04322v1) | Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh et al. | Investigates LLM judge reliability using 19,269 financial QA items with verifiable calculation-based reference answers, revealing what these signals actually measure and exposing limitations in using judge agreement as a substitute for answer keys. | 
| [Generative Curriculum Learning](http://arxiv.org/abs/2612.04319v1) | Animesh Jha, Karthik Mohan, Haakon Mongstad et al. | Systematically implements representative curriculum learning approaches for LLM pretraining, addressing the inconsistent application of this intuitive technique despite its success in RL and human learning contexts. | 

### 🤖 Agents & Reasoning (planning, tool use, multi-agent)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Grounded Policy Learning for Computer Use Agents](http://arxiv.org/abs/2612.04357v1) | Hyunseo Yang, Byungwoo Jeon, Jinheon Baek et al. | Addresses the grounding problem in computer use agents, attributing ungrounded actions to the gap between plausible task-performing behavior and actual screen content, proposing methods to improve action grounding in multi-modal agents. |
| [EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying](http://arxiv.org/abs/2612.04361v1) | Qixin Xiao, Zhengjie Xu, Ye Li et al. | Proposes a hierarchical framework for two humanoids carrying long objects through unfamiliar rooms, organizing navigation, coordination, and stable support without relying on external tracking or prescribed motion guidance. |
| [AfterMath: Predicting 3D World Motion from Human and Robot Actions](http://arxiv.org/abs/2612.04328v1) | Suyu Ye, Yash Jangir, Tianmin Shu et al. | Studies action-conditioned 3D point trajectory prediction, predicting how world points move given initial images, 3D pointmaps, and intended human/robot motions, advancing physical intelligence anticipation capabilities. |
| [Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks](http://arxiv.org/abs/2612.04327v1) | Shubham Sanjeev Kolhe, Jie Fu | Develops CBF-based methods for enforcing safety and temporal constraints in robotic systems under metric temporal logic specifications, addressing the stringent timing requirements that have previously challenged feedback controller synthesis. |
| [SpatialDarwin: Harness Evolution for Spatial Reasoning](http://arxiv.org/abs/2612.04338v1) | Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani | Explores whether evolutionary principles can improve spatial reasoning in vision-language models, investigating if harnessing evolutionary dynamics can help models better combine visual evidence they already perceive. | 

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [FLIP: Fast and Accurate Global Lipschitz Estimation for Large Feedforward Networks](http://arxiv.org/abs/2612.04353v1) | Hongbo Chen, Zihao Ren | Proposes a fast method for global Lipschitz constant estimation in large feedforward networks, addressing the tradeoff between computational feasibility and tightness that has plagued existing robustness and generalization bound methods. |
| [Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts](http://arxiv.org/abs/2612.04348v1) | Adolfo Gonzalez, Victor Parada | Introduces a hybrid neural architecture designed to refine existing forecasts for multi-horizon demand, addressing temporal accuracy and cumulative volume estimation challenges even when forecasts are already available. |
| [Catalytic P systems with one catalyst are computationally complete](http://arxiv.org/abs/2612.04280v1) | Petr Sosík | Demonstrates that catalytic P systems with one membrane and a single catalyst, working in maximally parallel mode, can generate every recursively enumerable set of natural number vectors, settling a long-open question in membrane computing. |
| [Fast and Adaptive Visual Memory for Video and World Models](http://arxiv.org/abs/2612.04174v1) | Liyuan Zhu, Chao Liu, Julius Berner et al. | Presents CodecMem, a fast (100+ fps) adaptive codec for long-context video and world models, introducing the first motion-compensated tubelet codec designed specifically for generative video models. |
| [FLIP: Fast and Accurate Global Lipschitz Estimation for Large Feedforward Networks](http://arxiv.org/abs/2612.04353v1) | Hongbo Chen, Zihao Ren | Focuses on both fast and accurate global Lipschitz estimation for large feedforward networks, proposing methods that overcome the time-consuming or overly loose nature of existing approaches for robustness and control applications. |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](http://arxiv.org/abs/2612.04257v1) | Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze et al. | Introduces a foundation model for full-vehicle crash simulation, potentially replacing expensive explicit finite-element analysis that currently requires hours or days on hundreds to thousands of CPU cores per simulation. |
| [Anatomical Redundancy as a Label-Free Signal for Calibrating Mammography AI Across Sites](http://arxiv.org/abs/2612.04196v1) | Parham Shafie, Oscar Meruvia-Pastor, Edward Kendall et al. | Addresses mammography AI calibration drift across scanner changes and image processing differences, using anatomical redundancy as a label-free signal for site-invariant calibration without requiring years of follow-up data. |
| [Object persistence under correlated RGB-D misses: a matched-count study of evidence accumulation](http://arxiv.org/abs/2612.04232v1) | Abdul Basit, Ahbab Al Mohammad Siddiquee, Muhammad Shafique | Examines how robots should decide whether previously observed objects remain at remembered locations after consecutive RGB-D misses, accounting for correlated perception failures rather than treating misses as independent events. |
| [JeVLM: System 1.5 Made Easy for VLMs](http://arxiv.org/abs/2612.04177v1) | Shihua Zhang, Haiquan Lu, Xinchao Wang | Explores whether a single vision-language model can leverage both fast, intuitive "System 1" judgments and slower, deliberate "System 2" autoregressive reasoning, potentially unifying two previously separate architectural approaches. |
| [A Unified Framework for Open-Set Bengali Handwriting Analysis](http://arxiv.org/abs/2612.04190v1) | Arfatul Islam Asif, Sanjoy Das Joy, M. Shahidur Rahman | Provides a unified framework for writer verification, retrieval, clustering, and sequential multi-writer segmentation on Bengali script, addressing the limitations of closed-set frameworks for complex scripts. |

## Research Trend Signal

The ArXiv submissions from early December 2026 reveal several converging research directions. First, there's a pronounced shift toward evaluating and improving the *trustworthiness* of existing systems rather than pursuing ever-larger capabilities—witness the emergence of AeroPartBench exposing evaluation flaws in neural aerodynamics, and the renewed focus on LLM judge reliability in financial QA. Second, the boundary between linguistic reasoning and physical/or world modeling continues to blur, with SpatialDarwin applying evolutionary principles to spatial reasoning and Crashtral bringing foundation models to vehicle safety simulation. Third, efficiency and computational constraints are driving novel architectures, from CodecMem's 100+ fps video codec to FLIP's fast Lipschitz estimation, suggesting the field is maturing toward deployment-aware research. Fourth, there's growing interest in principled methods for guiding learning, whether through curriculum learning frameworks, evolutionary tuning permutations, or anatomical redundancy signals for calibration. Finally, the community appears increasingly concerned with the gap between model capability and practical utility, as evidenced by work on grounded policy learning, overthinking mitigation in reasoning models, and the fundamental question of how models should handle correlated perception failures.

## Worth Deep Reading

1. **FLIP: Fast and Accurate Global Lipschitz Estimation for Large Feedforward Networks** (Chen & Ren) — This paper is essential reading for anyone working with neural network robustness, as it directly addresses the critical bottleneck of estimating Lipschitz constants at scale. The proposed method bridges the gap between computationally feasible approaches and the tight bounds needed for rigorous robustness guarantees, potentially enabling more reliable safety certifications for large models.

2. **Grounded Policy Learning for Computer Use Agents** (Yang et al.) — Given the rapid deployment of computer-use agents in real-world settings, this work tackles a fundamental limitation: agents taking plausible but ungrounded actions. The paper's analysis of why these grounding failures occur and proposed solutions could significantly improve the reliability of AI assistants operating on desktop environments.

3. **SpatialDarwin: Harness Evolution for Spatial Reasoning** (Ram et al.) — This intriguing approach to improving spatial reasoning in vision-language models through evolutionary principles offers a potentially novel perspective on a persistent challenge. Whether the evolutionary framework provides genuine insight or merely a useful metaphor, the paper's experimental investigation into whether models "see the right evidence but combine it wrongly" is worth examining closely.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*