# ArXiv AI Research Digest 2026-12-26

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-26 05:31 UTC

---

### ArXiv AI Research Digest
**Date:** 2026-12-26

#### Today's Highlights
Today's arXiv dump reveals a strong focus on the intersection of reasoning, evaluation, and architectural efficiency. A central theme is the maturation of agentic systems, with several papers tackling the challenges of recursive self-improvement, harness evolution, and the safety of long-horizon task execution. There is also significant activity in optimizing inference and training efficiency, notably in the areas of quantization and attention mechanisms for long contexts. Finally, domain-specific applications in healthcare and finance demonstrate a push toward practical deployment of world models and multimodal agents.

#### Key Papers

**🧠 Large Language Models (architecture, training, alignment, evaluation)**
*   **Auditing LLM-as-a-Judge Biases in Decision Models** (Deng et al.): Recent decision models are LLMs trained to judge options, but this paper reveals significant biases related to answer position, majority opinion, and authority. It systematically audits these preferences, highlighting a critical risk in LLM-mediated decision-making where a cue moving past a probability threshold can alter outcomes, necessitating bias mitigation strategies.
*   **WAM Beats VLA on Most Tasks in a Controlled Comparison** (Wu et al.): This work presents a controlled comparison between Vision-Language-Action (VLA) models and World Action Models (WAMs) using comparable scale backbones (Qwen3-VL-8B vs. Wan2.2-TI2V-5B). It disentangles differences in backbone, expert, and data, suggesting that WAMs are currently more effective across most tasks, providing a clearer picture of the current state of robotic manipulation architectures.

**🤖 Agents & Reasoning (planning, tool use, multi-agent, chain-of-thought)**
*   **RSIBench: Can AI Agents Improve Their Own Harnesses?** (Zhang et al.): This paper investigates Recursive Self-Improvement (RSI) specifically through the lens of AI agent harnesses—the scaffolds governing prompts, planning, and tools. It proposes a framework for agents to improve their own harnesses, offering a plausible near-term pathway to realizing recursive self-improvement beyond simple model weights.
*   **Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents** (Xi et al.): Addressing the dangers of recursive self-improvement in clinical AI, this paper argues that a rising target score cannot reveal if an editing procedure breaks other decisions. It introduces "safety-gated" recursive self-improvement, a framework designed to prevent catastrophic cascading failures when agents rewrite their own programs for clinical decision support.
*   **RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents** (Li et al.): Focusing on the "harness" as the critical component for long-horizon LLM agent execution, this paper presents RSI-Galaxy. It addresses how agents can evolve, scale, and internalize their harnesses (prompts, planning, tools, memory) to improve reliability in complex tool-use environments.

**🔧 Methods & Frameworks (new techniques, benchmarks, efficiency improvements)**
*   **Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning** (Elsayed et al.): A novel architectural approach where an LLM writes a single algorithmic step into the weights of a block, and a looped transformer repeats that block. This method enables long algorithmic reasoning by leveraging the LLM's ability to explain algorithms better than execute them, potentially bypassing the execution limits of standard transformers.
*   **CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps** (Zhang et al.): This paper tackles the efficiency barrier in diffusion-based text generation. It demonstrates that Continuous Diffusion Language Models (CDLMs) can generate 1,000 tokens in only 16 steps, challenging the notion that iterative denoising is inherently slow and opening doors for parallel text generation.
*   **Patch-Conditioned Regression Recovery from Partial Success in Coding Agents** (Anh et al.): Coding agents are typically judged on final correct patches, but this paper investigates "partial success" states where an edit fixes the requested behavior but introduces regressions. It proposes a framework to recover from these intermediate states, improving the robustness of automated code repair.

**📊 Applications (domain-specific, multimodal, code generation)**
*   **CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows** (Wang et al.): Evaluates Multimodal Large Language Models (MLLMs) as agents for professional work using Computer-Aided Design (CAD) workflows. It bridges the gap between general multimodal capabilities and the reliable completion of expert-driven tasks, providing a benchmark for real-world productivity.
*   **WorldShop: Training-Free Scene Editing for Interactive World Models** (Akdemir et al.): Introduces WorldShop, a training-free method for editing scenes within interactive world models. It allows users to revise previously generated content, addressing the limitation of autoregressive models that make revision challenging once content has been "chunked" into the environment.
*   **MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions** (Yan et al.): Pairs logic puzzles with floor plans and written descriptions to test an agent's ability to reason across modalities. With 1,000 puzzles and verifiable solutions, it challenges agents to place persons correctly and identify culprits, testing spatial and semantic reasoning.

#### Research Trend Signal
The 2026 arXiv submissions signal a maturation phase for AI agents and world models. Rather than solely pursuing larger scales, the community is heavily invested in the "scaffolding" of intelligence—specifically, how agents retrieve memory, evolve their own harnesses, and maintain safety during recursive self-improvement. There is a distinct move toward **efficiency and robustness**: CDLM-Solver and Looped Weight-Space Programming address the computational costs of inference and reasoning, respectively. Simultaneously, there is a critical focus on **evaluation and alignment**, with several papers auditing judge biases and proposing safety-gated frameworks for clinical and general agents. This suggests a transition from "can we build it?" to "how do we build it safely and efficiently?"

#### Worth Deep Reading
1.  **Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents** (Xi et al.): This paper is essential reading for anyone working on AI safety and autonomous agents. It provides a necessary critique of the "target score" metric, demonstrating why it is insufficient for clinical AI where a correct edit in one area can invalidate others. The proposed "safety-gated" framework offers a rigorous approach to mitigating the risks of recursive self-modification.
2.  **RSIBench: Can AI Agents Improve Their Own Harnesses?** (Zhang et al.): A foundational paper for the emerging field of Recursive Self-Improvement (RSI). It moves the conversation beyond simple model fine-tuning to the improvement of the agent's entire operational scaffold (prompts, tools, memory). It is a must-read for understanding how future AI systems might autonomously enhance their own capabilities.
3.  **CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps** (Zhang et al.): For researchers interested in the future of text generation and inference efficiency, this paper is a breakthrough. It challenges the dominance of autoregressive decoding by showing that diffusion models can achieve high token throughput with minimal steps, potentially revolutionizing how we generate long-form content.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*