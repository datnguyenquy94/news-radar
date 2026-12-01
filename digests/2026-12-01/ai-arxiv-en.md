# ArXiv AI Research Digest 2026-12-01

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-01 15:37 UTC

---

### ArXiv AI Research Digest
**2026-12-01**

---

### 1. Today's Highlights
Today's release of 50 papers reveals a mature shift from raw capability scaling toward robustness, efficiency, and trust. Significant progress is evident in **multi-modal jailbreak detection** and **self-supervised anomaly modeling**, while the theoretical understanding of optimization—specifically the **Muon vs. SGD separation**—provides long-awaited clarity on LLM training dynamics. There is also a strong focus on **agent reliability**, with novel frameworks for **safe planning** and **tool-use evaluation**, alongside continued innovation in **parameter-efficient fine-tuning** and **low-resource deployment** strategies.

### 2. Key Papers

#### 🧠 Large Language Models (architecture, training, alignment, evaluation)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [When and Why Muon Wins: A Complexity-Theoretic Separation from SGD](http://arxiv.org/abs/2611.41906v1) | Hongyi Tao, Dingzhi Yu, Difan Zou et al. | Establishes a complexity-theoretic foundation for the superiority of Matrix-sign optimizers like Muon over SGD in LLM pretraining, resolving a long-standing theoretical gap and explaining empirical gains in training efficiency. | | [Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](http://arxiv.org/abs/2611.41874v1) | Ben Krause | Introduces Millie 2, enabling a 177B parameter LLM with a million-token context to run on a 12GB phone, achieving 14.1 tokens/s, marking a milestone in on-device inference and compact attention mechanisms. |
| [Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer](http://arxiv.org/abs/2611.41870v1) | Engin Deniz Alpman, Hüseyin Oktay Altun | Finds that linear probes trained on one LLM cannot reliably transfer to others, challenging the assumption that alignment equates to transferability and highlighting the fragility of safety monitoring across model families. | |

#### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](http://arxiv.org/abs/2611.41901v1) | Zisu Huang, Zicong Zhang, Jingwen Xu et al. | Proposes a data-centric recursive self-improvement loop for tool-using agents, solving the critical issue of preserving coherent environments across iterative behavior-to-data cycles. | | [Reciprocal World Models: Mutual Refinement of Planning and Imagination](http://arxiv.org/abs/2611.41827v1) | Yifei Dong, Fengyi Wu, Yetong Sha et al. | Introduces Reciprocal World Models, allowing emerging visual evidence to revise imagined action outcomes, addressing the fixed-action limitation in sequential planning and imagination. | | [Nothing Is Harder Than Nothing, Until You Write It Down: Absence Conventions in Stateful Tool Use](http://arxiv.org/abs/2611.41768v1) | Marek Šuppa, Jaroslav Kopčan | Reveals how LLMs fail at stateful function calling when fields are omitted, proposing LeaveItOutBench to standardize the handling of empty, null, and default values in tool use. | | [T-Lens: Explainable Tool-Call Withholding Beyond Uncertainty](http://arxiv.org/abs/2611.41747v1) | Carlo Malagnino, Xiaoyu Liang, Aliai Eusebi et al. | Addresses the tendency of LLMs to call tools unnecessarily, introducing a framework for withholding tool calls when no available tool can serve the request, improving reliability. | |

#### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](http://arxiv.org/abs/2611.41910v1) | Chenchen Jing, Hongli Guo, Huarong Jia et al. | Presents a self-supervised framework for detecting jailbreak attacks in MLLMs by modeling cross-modal deviations, addressing the scarcity of harmful data. | | [ASAP: Arbitrary-Step Safe Planning with MeanFlow and Control Barrier Functions](http://arxiv.org/abs/2611.41794v1) | Tzu-Yuan Huang, Yi Yue, Dai-Jie Wu et al. | Combines MeanFlow planning with Control Barrier Functions to provide the first principled, single-step safety enforcement mechanism for generative robotic planners. | | [Scaling Mixture-of-Experts Image Generators with Better Representations](http://arxiv.org/abs/2611.41781v1) | Junchen Liu, Wei Xiong, Ruofan Liang et al. | Investigates sparse MoE architectures for visual generators, demonstrating that better representations can be achieved without the density of current state-of-the-art models. | | [Prefix-LM: Prefix-Invariant Transformers for Width-Adaptive Progressive Inference](http://arxiv.org/abs/2611.41819v1) | Riccardo Zaccone, Avi Trost, Martín Bravo et al. | Introduces Progressive Inference, where compute is allocated based on token difficulty, allowing dynamic width adaptation during LLM generation to improve efficiency. | |
| [FLAME: Federated Laplace-Aligned Mixture of Experts for Personalized LLM Fine-Tuning](http://arxiv.org/abs/2611.41732v1) | Haotian Xiang, Heng Zhang, Ping Xu et al. | Proposes a federated fine-tuning method that aligns local experts via Laplace estimation, enabling personalized adaptation to heterogeneous client tasks with reliable uncertainty estimates. | |

#### 📊 Applications (domain-specific, multimodal, code generation)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Perception Before Simulation: Sketch-Based Generation of Multibody Simulation Code With Vision Language Models](http://arxiv.org/abs/2611.41871v1) | Tobias Möltner, Peter Manzl, Sebastian Weyrer et al. | Explores using VLMs to generate multibody simulation code from sketches, bridging the gap between human-friendly input and complex mechanical system modeling. | | [QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers](http://arxiv.org/abs/2611.41884v1) | Nasma Chaoui, Richard Khoury | Introduces a contrastive benchmark for evaluating regional linguistic variation in Quebec French, filling a gap in language technology diversity. | | [FormalGen: Agentic formalization and verification of physical mechanisms for compositional design](http://arxiv.org/abs/2611.41809v1) | Lee Marom, Markus J. Buehler | Introduces FormalGen, an agentic system for the formalization and verification of physical mechanisms, bridging AI reasoning with physical sciences design. | | [Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?](http://arxiv.org/abs/2611.41807v1) | Dimitrios Andreakis, Robert E. Blackwell, Anthony G. Cohn et al. | Finds that small LMs lag significantly behind large models on cardinal direction reasoning, posing a barrier for edge-deployed spatially-aware agents. | |

---

### 3. Research Trend Signal
The 2026 snapshot highlights a definitive maturation of the AI research landscape. The initial wave of "bigger is better" has settled into a focus on **robustness and safety**, evidenced by the proliferation of jailbreak detection (SelfGuard) and tool-use withholding (T-Lens). Concurrently, **theory is catching up with practice**, as seen in the rigorous complexity analysis of Muon optimizers. There is a simultaneous push toward **deployment efficiency**, with Millie 2 proving that massive context windows are viable on edge devices, and methods like Prefix-LM optimizing inference compute. Finally, the field is increasingly concerned with **agent reliability and loop integrity**, as EnvOpt and Reciprocal World Models tackle the cyclical challenges of self-improving systems and planning consistency.

### 4. Worth Deep Reading
*   **SelfGuard (arxiv.org/abs/2611.41910v1)**: Essential reading for anyone working with Multi-Modal LLMs. It moves beyond simple classification to a self-supervised deviation model, offering a much-needed solution to the "arms race" between jailbreak attacks and defenses in vision-language models.
*   **When and Why Muon Wins (arxiv.org/abs/2611.41906v1)**: A technical but crucial paper for LLM training practitioners. It provides the long-sought theoretical justification for the empirical success of Muon, explaining *why* matrix-sign methods outperform SGD and offering guidance for future optimizer design.
*   **EnvOpt (arxiv.org/abs/2611.41901v1)**: A forward-looking paper on the sustainability of AI development. It addresses the "data recursion" problem where agent behavior feeds back into training data; understanding this closed-loop optimization is vital for the long-term stability of recursive self-improvement systems.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*