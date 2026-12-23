# ArXiv AI Research Digest 2026-12-23

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-23 05:42 UTC

---

**ArXiv AI Research Digest**
*Compiled on 2026-12-23*

### 1. Today's Highlights
Today's arXiv dump reveals a strong focus on the practical deployment and alignment of large models. Significant progress is being made in **speculative decoding** (FuseSpec) to improve inference efficiency and **Mixture-of-Experts (MoE)** architectures (Nested-MoE) for managing memory budgets. There is also a growing concern regarding the **social impact** of AI, with several papers addressing demographic bias in text-to-image generation and the challenges of third-party privacy in conversational agents. Furthermore, the integration of **security reasoning** into coding agents (PurpAgent) and the development of **online monitors** for detecting AI scheming highlight a maturing focus on AI safety and reliability.

### 2. Key Papers

#### 🧠 Large Language Models (architecture, training, alignment, evaluation)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](http://arxiv.org/abs/2612.37744v1) | Chongjun Tu, Wei Cheng, Peng Ye et al. | Introduces a method to train a single Mixture-of-Experts model that can adapt to diverse memory budgets without requiring separate checkpoints or distorting pretrained projections, offering a more parameter-efficient approach to model serving. |
| [Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training](http://arxiv.org/abs/2612.37545v1) | Andrea Miele, Riccardo Tripodi, Robin Faro et al. | Presents Basil 1B, a billion-parameter diffusion-based language model trained from scratch for reasoning in math, code, and science, achieving strong performance with notably low resource costs (1,500 GPU-hours). |
| [FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding](http://arxiv.org/abs/2612.37709v1) | Marianne Arriola, Yonggan Fu, Nicolai Oswald et al. | Proposes FuseSpec, a speculative decoding framework where the target model itself handles both drafting and verification, eliminating the need for lightweight auxiliary drafters and improving proposal quality. |

#### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [PurpAgent: Integrating Security Reasoning into Coding Agents](http://arxiv.org/abs/2612.37651v1) | Yifeng Ding, Zhe Wang, Haoyu Zhai et al. | Addresses the security gap in LLM coding agents by introducing a framework that integrates security reasoning to detect and repair vulnerabilities within a limited execution budget. |
| [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](http://arxiv.org/abs/2612.37607v1) | Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al. | Proposes a mechanism for efficient key-value cache handoff in multi-agent LLM systems, solving the context-mismatch problem when agents share models to reduce redundant prefilling computations. |
| [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](http://arxiv.org/abs/2612.37536v1) | Heng You, Jinyi Liu, Haoran Li et al. | Introduces MemoraX-Text, a framework featuring dedicated memory writers that extract and organize information from interaction history, addressing the challenges of completeness and structural consistency in long-term agent memory. |

#### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](http://arxiv.org/abs/2612.37731v1) | Zhiyang Chen, Fan Long, Zhendong Su | Proposes a cost-effective method for compiler bug detection using LLM agents, specifically tackling the throughput paradox caused by naive CPU offloading by implementing CPU co-allocation strategies. |
| [RAP: Resolution-Aware World-Model Planning via Error-Guided Early Stopping](http://arxiv.org/abs/2612.37619v1) | Bo Yan, Qianhong Zhao, Peng Wang et al. | Introduces a world-model planning strategy that uses error-guided early stopping to prevent the diminishing returns of additional search rounds, improving the execution quality of candidate action sequences. |
| [Square-Root Bounds for Strong Regret and Violation in Linear CMDPs without Strict Feasibility](http://arxiv.org/abs/2612.37497v1) | Zihan Zhou | Provides theoretical bounds for strong regret and constraint violation in linear constrained Markov decision processes, addressing scenarios where the utility target equals the maximum attainable utility. |

#### 📊 Applications (domain-specific, multimodal, code generation)
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies](http://arxiv.org/abs/2612.37735v1) | Adnan Faisal, Shiti Chowdhury, Ajwad Abrar | Conducts a cross-model assessment of occupational stereotypes in text-to-image generation, evaluating biases across different models and proposing mitigation strategies for fairer representation. |
| [DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?](http://arxiv.org/abs/2612.37611v1) | Yuanyi Wang, Xuhuan Li, Pengkai Wang et al. | Introduces DeepSWE-Pro, a benchmark comprising 227 repository-level software engineering tasks focused on interdependent requirements, to evaluate coding agents' ability to handle long-horizon, complex codebases. |
| [AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](http://arxiv.org/abs/2612.37602v1) | Wangyu Feng, Ziyu Chen, Zheyuan Yang et al. | Presents AlienLab, a benchmark of 116 ray-traced 3D laboratories designed to evaluate AI agents' ability to discover new scientific laws through autonomous experimentation across physics, chemistry, and biology. |

### 3. Research Trend Signal
The 2026 arXiv submissions signal a maturation of the AI field, shifting from pure capability scaling toward **deployment efficiency, robustness, and societal alignment**. A dominant theme is the optimization of inference and training costs; papers like *Nested-MoE* and *FuseSpec* demonstrate a concerted effort to make large models more accessible and faster without retraining from scratch. Concurrently, there is a critical pivot toward **risk mitigation**, with significant work on detecting AI scheming (*Catching Schemers*), mitigating demographic bias in multimodal outputs, and securing code generation pipelines. Finally, the emergence of domain-specific benchmarks, particularly in scientific discovery (*AlienLab*) and software engineering (*DeepSWE-Pro*), indicates a move toward rigorous, task-oriented evaluation rather than generic capability tests.

### 4. Worth Deep Reading
* **[Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](http://arxiv.org/abs/2612.37744v1)**: This paper is essential for anyone deploying large-scale models in resource-constrained environments. It solves a critical infrastructure problem—how to serve one model across varying memory limits—potentially reducing the storage overhead of maintaining multiple specialized checkpoints.
* **[PurpAgent: Integrating Security Reasoning into Coding Agents](http://arxiv.org/abs/2612.37651v1)**: As LLM agents become central to software development, security vulnerabilities remain a blind spot. This work provides a practical framework for integrating security reviews into the agent loop, making it a crucial read for developers and security researchers focused on AI-assisted coding.
* **[Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies](http://arxiv.org/abs/2612.37735v1)**: With the pervasive use of T2I models in public-facing applications, understanding and mitigating bias is no longer optional. This cross-model assessment provides a comparative landscape of current failures and a starting point for developing fairer generative AI systems.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*