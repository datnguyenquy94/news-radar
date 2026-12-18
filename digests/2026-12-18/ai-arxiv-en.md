# ArXiv AI Research Digest 2026-12-18

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-18 04:56 UTC

---

# ArXiv AI Research Digest
**2026-12-18**

## Today's Highlights
Research today reveals a strong focus on architectural efficiency and verification. Breakthroughs in Hyperdimensional Computing for edge deployment, the emergence of benchmarks for cryptanalysis, and new frameworks for model compression dominate. There is significant activity in test-time training dynamics, memory management for long-horizon agents, and domain-specific applications like traffic forecasting and medical diagnostics, reflecting a maturation of AI toward practical, verifiable deployment.

## Key Papers

### 🧠 Large Language Models
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance](http://arxiv.org/abs/2612.29021v1)** | Zhuotao Lian, Weiyu Wang, Toru Nakanishi et al. | Investigates whether LLM evaluators exhibit bias based on phrasing rather than semantic content. Finds systematic unfairness in high-stakes applications like candidate screening, demonstrating that surface-level tone variations can flip evaluation outcomes. | Critical for deploying LLMs in sensitive decision-making; exposes a blind spot in current alignment research where semantic invariance is not guaranteed. |
| **[Native-RUA: Learning to Use Robots Beyond Action Policies](http://arxiv.org/abs/2612.28879v1)** | Zidong Wang, Bolun Wang, Zile Wang et al. | Extends pretrained vision-language models to multi-turn robot control, enabling agents to revise plans when scene changes or motions fail. Bridges the gap between short-horizon VLA policies and long-horizon task execution. | Addresses the core limitation of current robot policies; enables more robust manipulation in unstructured environments where failure recovery is essential. |

### 🤖 Agents & Reasoning
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech](http://arxiv.org/abs/2612.28911v1)** | Project Alicization Team, Xiangxiang Ji, Chang Zeng et al. | Implements ALICE, a modular voice runtime with speculative speech drafting and external write-delegation. Handles sub-second interruptions while delegating longer tasks to external models. | Advances full-duplex voice interaction; solves the interruption/latency trade-off that has plagued voice assistants. |
| **[History-Aware and Scope-Constrained Skill Evolution for Coding Agents](http://arxiv.org/abs/2612.28888v1)** | Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu et al. | Tackles knowledge dilution in coding agents as repositories evolve. Proposes a framework that evolves skills while constraining scope to remain relevant to current codebases. | Extends the utility of coding agents in long-horizon software engineering; prevents the accumulation of obsolete or conflicting learned behaviors. |
| **[ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](http://arxiv.org/abs/2612.28817v1)** | Haoyuan Chen, Shuo Liang, Hexin Wang et al. | Introduces a physics-based benchmark spanning 12 scenes and 48 tasks to evaluate agent performance on abstract goal execution via visual interaction. | Provides a much-needed standardized evaluation for 3D embodied agents; moves beyond simplified 2D gridworlds to assess true spatial reasoning. |

### 🔧 Methods & Frameworks
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[MultiProjHD: Projection-Aligned Unsupervised HDC Ensembles for Efficient Edge Inference](http://arxiv.org/abs/2612.29011v1)** | Siddharth Sharma, Anya Wang, Tajana Rosing et al. | Proposes an unsupervised hyperdimensional computing ensemble method that improves clustering accuracy under tight resource constraints. Aligns projections to enable efficient ensemble voting. | Offers a compelling alternative to deep learning for edge devices; addresses the resource-accuracy trade-off in unsupervised settings. |
| **[SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads](http://arxiv.org/abs/2612.28884v1)** | Zhenyu Zhang, Zhichao Cao | Introduces a tokenizer that is bit-for-bit exact for LLM systems, sustaining corpus-scale throughput without maintaining state. Optimized for both batch and online token processing. | Critical infrastructure improvement; ensures KV cache integrity and router hashing consistency at scale, directly impacting LLM serving performance. |
| **[DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression](http://arxiv.org/abs/2612.28907v1)** | Yixiang Tang, Qi Hao, Pengyang Wang | Introduces a controller that selects a context retention budget per input, balancing cost reduction with evidence preservation. Uses differentiation to adapt budgets dynamically. | Directly addresses the "one-size-fits-all" limitation of existing compression; enables significant inference cost savings without accuracy loss. |

### 📊 Applications
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[DeFT: Learning Dynamic Deviations with Template Guidance for Traffic Forecasting](http://arxiv.org/abs/2612.28976v1)** | Qi Feng, Zidong Wang, Yujie Cui et al. | Models traffic flow as stable periodic patterns plus dynamic deviations, using template guidance to capture evolving deviations. Outperforms separate-component models. | Improves forecasting accuracy in intelligent transportation systems; captures the non-stationary nature of real-world traffic better than periodic baselines. |
| **[Chao Phraya ASR: Open Thai and Isan Speech Recognition from Public Data](http://arxiv.org/abs/2612.28904v1)** | Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon et al. | Presents a 618M-parameter speech recognizer for Thai/Isan, fine-tuned from Pathumma ASR on 15,074 hours of largely unlabeled public speech. | Fills a significant gap in ASR resources for Southeast Asian languages; demonstrates effective self-supervised pre-training on web/machine labels. |
| **[FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation](http://arxiv.org/abs/2612.28814v1)** | Xiao Chen, Xiangmeng Wang, Haitao Li et al. | Benchmarks the faithfulness of LLM-generated user profiles, verifying whether claims are supported by interaction histories and accurately capture user evolution. | Essential for trustworthy LLM-based recommenders; addresses the "hallucination" risk in profile generation that undermines user trust. |

## Research Trend Signal
The 2026 ArXiv snapshot illustrates AI's transition from raw capability scaling toward infrastructure hardening and verifiable deployment. A dominant thread is the management of context and memory: test-time training dynamics (Leger et al.), adaptive context compression (DiffContext), and long-term agent memory (MemDirector, SkillZip). Concurrently, there is a maturing focus on evaluation integrity—LLM evaluators showing tone bias (Lian et al.), hallucination detection in diffusion models (Di et al.), and faithfulness benchmarks for user profiles (FaithProfile-Bench). Domain-specific applications are becoming more specialized yet data-efficient, exemplified by the Thai ASR model trained on web-scale noisy labels. Finally, edge efficiency remains a practical concern, with Hyperdimensional Computing ensembles and sub-bit quantization methods targeting deployment constraints. Overall, the field is investing heavily in the "last mile" of AI: making models efficient, faithful, and adaptable in real-world settings.

## Worth Deep Reading

1. **[When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance](http://arxiv.org/abs/2612.29021v1)** — This paper is essential reading for anyone deploying LLMs in decision-support roles. It provides a rigorous empirical demonstration that surface-level linguistic variations can systematically bias high-stakes evaluations, challenging the assumption that LLMs treat semantic content uniformly. The findings have immediate implications for AI safety and prompt engineering.

2. **[Project Alicization Technical Report: Building ALICE](http://arxiv.org/abs/2612.28911v1)** — A practical and well-structured technical report on full-duplex voice AI. It moves beyond theoretical discussion to implement a modular runtime that solves the real-world tension between low-latency interruption handling and complex multi-turn reasoning. The "speculative drafting" and "write-delegation" mechanisms are particularly insightful for voice agent designers.

3. **[DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression](http://arxiv.org/abs/2612.28907v1)** — As context windows grow and inference costs become a bottleneck, this work offers a principled solution. The adaptive budget mechanism is elegantly simple yet effective, providing a framework that could be integrated into existing LLM serving pipelines to reduce costs without sacrificing answer quality. The differentiable controller design is also noteworthy for future research on resource-aware AI.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*