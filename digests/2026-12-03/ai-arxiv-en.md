# ArXiv AI Research Digest 2026-12-03

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-02 21:13 UTC

---

# ArXiv AI Research Digest
**2026-12-03**

## Today's Highlights

The ArXiv snapshot from December 1st reveals a field consolidating around robust evaluation and architectural efficiency. A dominant theme is the maturation of agent systems: research moves beyond capability demonstrations toward diagnosing failure modes (InSite-Bench, Soft Evasive Refusal), stabilizing training dynamics (Sequence-Level Score Centering), and bridging the gap between generalist agents and specialized deployments (Sage-Med-Harness, AutoCon). Concurrently, there is significant investment in making large models more practical, with papers addressing token efficiency (Shorter Sequences, Faster Models), multimodal retrieval (OpenEmbed), and the computational costs of long-horizon reasoning (Lumine 2). Security and alignment also feature prominently, with deterministic defenses against prompt injection (AETHON) and analyses of sycophancy in multi-turn dialogue (SwayBench). The day's output suggests a shift from "bigger is better" toward "smarter, safer, and more deployable."

## Key Papers

### 🧠 Large Language Models (architecture, training, alignment, evaluation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning](http://arxiv.org/abs/2612.02448v1) | Ruixiang Zhang et al. | This paper addresses the drift introduced in LLM reinforcement learning when rollout and training engines produce numerical differences. The authors propose Sequence-Level Score Centering (SLSC), which stabilizes policy gradients by centering scores across the entire sequence rather than independently per token. This method significantly improves the stability and performance of off-policy RL fine-tuning, offering a critical technical advance for aligning models with human feedback using reinforcement learning from human feedback (RLHF) style objectives. | |
| [Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](http://arxiv.org/abs/2612.02456v1) | John Lau et al. | Introducing InSite-Bench, a benchmark of 802 tasks designed to evaluate how effectively AI search agents acquire multimodal evidence. The study reveals that end-to-end evaluations mask failures occurring after source discovery, prompting the community to rethink how agent capabilities are measured. This work is essential for improving the reliability of AI assistants that must ground their reasoning in external evidence. | |
| [The Cross-Entropy Gap: Scaling Laws for Sign Descent and Gradient Descent](http://arxiv.org/abs/2612.02334v1) | Adélie Benhaim et al. | Investigating why optimizers like Adam perform well, particularly with heavy-tailed data. The authors provide scaling law analysis comparing sign-based descent (like Adam) against standard gradient descent, offering theoretical insights into the optimization dynamics that drive modern LLM training stability. | |
| [Evaluating Open-Ended Decision-Making with LLM-as-Environment](http://arxiv.org/abs/2612.02437v1) | Caroline Choi et al. | This study introduces the concept of "fuzzy decision problems" to analyze how LLMs handle long-term, open-ended decisions like career choices or business strategy. By framing these as sequential decisions with complex, un-specifiable outcomes, the paper provides a framework for understanding LLM reasoning in high-stakes, real-world scenarios beyond standard benchmarks. | |

### 🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [WASD: Writing Agents Steer Dreams](http://arxiv.org/abs/2612.02446v1) | Xi Lin et al. | Proposes a lightweight interface allowing agentic systems (with strong spatial/task reasoning) to reliably interact with robotic foundation models (RFMs). This integration aims to combine the best of both worlds: high-level planning from agents and low-level control from RFMs, addressing the current gap in deploying generalist agents in physical robotic environments. | |
| [SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents](http://arxiv.org/abs/2612.02447v1) | Minkyeong Jeon et al. | Introduces a training-free agent framework that delegates spatial reasoning to reduce decoding latency and tool-calling errors. The approach is specifically designed to make lightweight vision-language models (VLMs) more capable in 3D/4D reasoning tasks without the computational overhead of iterative planning. | |
| [Freehand: The Bitter Lesson Comes to Agent Harnesses](http://arxiv.org/abs/2612.02442v1) | Zezi Zeng et al. | Argues that mainstream agent harnesses overly prescribe task approaches via prompts and tool selection, contradicting The Bitter Lesson. The authors demonstrate that these rigid harness designs eventually stifle performance as models grow more capable, advocating for more flexible, data-driven agent architectures. | |
| [SwayBench: A Two-Way Benchmark for Sycophancy Across Multi-Turn Conversations](http://arxiv.org/abs/2612.02296v1) | Tanish Taneja et al. | Presents a benchmark of 1,000 items to measure "answer sycophancy"—the tendency of models to abandon correct answers when users push back. The study reveals a trade-off: models that never change their mind frustrate users, while those that always yield fail to maintain accuracy, highlighting the difficulty of aligning models with user deference. | |

### 🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights](http://arxiv.org/abs/2612.02432v1) | Yanqing Liu et al. | Releases OpenEmbed, a family of multimodal embedding models (0.8B-9B) that fully open-source their post-training data, recipes, and code. This addresses the industry trend of proprietary APIs and opens the door for reproducible research and custom applications in multimodal retrieval and search. | |
| [Shorter Sequences, Faster Models: Sequence Length Compression as a Stackable Primitive for LLM Training and Inference](http://arxiv.org/abs/2612.02368v1) | Marc Neumann | Proposes "sequence length compression" as a technique to improve LLM efficiency. Rather than just optimizing attention, this method reduces the actual number of tokens processed, acting as a "stackable primitive" that can be combined with other efficiency tricks to speed up both training and inference. | |
| [TextPredOpt: A Testbed for LLM Predict-then-Optimize with Textual Information](http://arxiv.org/abs/2612.02419v1) | Tinghan Ye et al. | Introduces a testbed for the "predict-then-optimize" paradigm, where LLM forecasts are mapped to decisions. The paper highlights that minimizing prediction loss does not always minimize decision cost, providing a framework for integrating textual context (like news or reports) into decision-making processes. | |
| [AETHON: Deterministic Pre-Inference Defense for LLM Prompt Injection](http://arxiv.org/abs/2612.02318v1) | Leonardo Bruscagini de Lima et al. | Proposes a deterministic, model-agnostic defense mechanism against prompt injection attacks. Unlike probabilistic approaches, AETHON operates pre-inference to distinguish between malicious injected prompts and legitimate user requests, offering a robust security layer for LLM applications. | |

### 📊 Applications (domain-specific, multimodal, code generation)

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](http://arxiv.org/abs/2612.02332v1) | Weihao Tan et al. | Introduces Lumine 2, an open agent capable of completing full-length modern AAA games in real-time from raw pixels. It combines a recent 24-hour history with episodic memory to generalize across seen and unseen game worlds, marking a significant step toward generalist AI for complex, long-horizon interactive tasks. | |
| [Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](http://arxiv.org/abs/2612.02356v1) | Jiashi Lin et al. | Presents a framework for scaling medical AI agents by introducing a co-evolving component ecosystem. This addresses the bottleneck of manual harness configuration, allowing agents to adapt to diverse biomedical tasks and clinical care scenarios more efficiently. | |
| [AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training](http://arxiv.org/abs/2612.02354v1) | Akshat Choube et al. | Describes AutoCon, a multi-agent system designed for autonomous post-training of clinical models. It operates under strict healthcare constraints (restricted internet, open-source tooling), aiming to reduce the manual effort required to adapt foundation models to specialized medical tasks. | |
| [FairSummEval: Unified Evaluator for Fairness in Abstractive Multi-document Summarization](http://arxiv.org/abs/2612.02306v1) | Olubusayo Olabisi et al. | Introduces a unified evaluator to assess fairness in abstractive multi-document summarization. As LLMs become primary summarization tools, this work addresses the need to evaluate and mitigate bias in how information is selected and omitted from summaries. | |

## Research Trend Signal

The ArXiv submissions from December 1st, 2026, signal a maturation phase for the AI field, moving decisively past the "scale-up" era of the previous decade. A primary trend is the **stabilization and efficiency of agent systems**. Researchers are actively tackling the "deployment gap"—the difference between impressive benchmark results and reliable real-world operation. This is evident in the simultaneous focus on technical fixes like Sequence-Level Score Centering to stabilize RL training and InSite-Bench to diagnose search agent failures. There is a clear move toward making agents more robust and predictable, rather than simply more capable.

Simultaneously, the **open science and safety** movement is gaining traction in the mainstream research consciousness. The release of OpenEmbed, which fully open-sources multimodal model data and recipes, contrasts sharply with the proprietary APIs of major labs, suggesting a push for greater reproducibility and accessibility. Security research is also evolving; the introduction of deterministic defenses like AETHON against prompt injection indicates that the community is treating LLM security as a solvable engineering problem rather than an inherent model limitation. Finally, the application of AI to specialized, high-stakes domains—particularly medicine via Sage-Med-Harness and AutoCon—demonstrates a shift toward "AI for Impact," where the complexity of the technology is being harnessed to solve specific, regulated professional problems, accompanied by a heightened concern for alignment and fairness (as seen in FairSummEval).

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*