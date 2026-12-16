# ArXiv AI Research Digest 2026-12-16

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-16 11:36 UTC

---

Here is the ArXiv AI Research Digest for 2026-12-15.

### Today's Highlights
Today's releases highlight a maturation of AI capabilities across physical interaction, safety, and architectural efficiency. Significant progress is being made in grounding models in physical realities through "Digital Twins" and "World Models," while new frameworks address the critical challenges of recursive self-improvement and agent memory management. There is also a strong focus on improving the efficiency and safety of Multimodal Models and Diffusion Transformers.

### Key Papers

#### 🧠 Large Language Models
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1)** | Boris Knyazev, Urban Lutz, Damian Falk et al. | Theta introduces a family of transformer autoencoders that learn directly from neural network weights rather than traditional data modalities. By encoding and decoding weights, it serves as a foundation model for understanding network architecture and function, potentially enabling new forms of meta-learning and model compression. |
| **[Tokenizer Choice and the Measured AdamW--SGD Gap in Small Language Models](http://arxiv.org/abs/2612.25092v1)** | Anastasiia Barkina, Arsenii Varaksin, Dmitrii Koptev et al. | This paper investigates how tokenizer choice impacts the performance gap between AdamW and SGD optimizers in small GPT-2 models. Findings suggest that token-frequency imbalance is a key factor in the observed optimization dynamics, providing crucial guidance for training efficiency in resource-constrained settings. |

#### 🤖 Agents & Reasoning
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1)** | Weiye Hu, Baijun Chen, Zhangzheng Tu et al. | This work introduces a benchmark to evaluate "Recursive Self-Improvement" (RSI) in embodied agents. It addresses the issue of narrow trajectory memorization by designing tasks that require agents to genuinely refine their code, skills, or memory iteratively, offering a critical testbed for the future of autonomous AI agents. |
| **[BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](http://arxiv.org/abs/2612.24958v1)** | Yanjing Yang, Lyuye Zhang, Shi Yan et al. | BoRSI proposes a "Brain-oriented" approach to recursive self-improvement, aiming to mitigate the interference between new task learning and prior knowledge. By structuring the improvement process around a conceptual "brain," the framework seeks to enable more robust and generalizable capability accumulation in general-purpose agents. |
| **[SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards](http://arxiv.org/abs/2612.25141v1)** | Viet Nguyen, Chi Tran, Anh Nguyen et al. | This paper tackles the alignment of Unified Multimodal Models (UMMs), which combine understanding and generation. It proposes a method using "Learned Refinement" and "Utility-Aware Rewards" to safely optimize both capabilities simultaneously, addressing the difficulty of preserving utility while improving safety. |

#### 🔧 Methods & Frameworks
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](http://arxiv.org/abs/2612.25139v1)** | Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo et al. | BanDiT presents a novel pruning method for Diffusion Transformers (DiTs) that allows for one-time pruning to achieve any target sparsity budget. Unlike existing methods that require separate weight corrections for each sparsity level, this approach significantly reduces inference costs and simplifies the deployment of efficient generative models. |
| **[ReSight: Agentic Tracking for Referring Video Object Segmentation](http://arxiv.org/abs/2612.25148v1)** | Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh et al. | This paper introduces ReSight, a tracker designed for Referring Video Object Segmentation that preserves target identity through complex scenarios like motion and occlusion. It addresses the persistent issue of mistaken associations in video segmentation, offering a more robust solution for visual tracking tasks. |
| **[PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](http://arxiv.org/abs/2612.25144v1)** | Yuze Cai, Zehao Wen, Justin Ely et al. | PokeBot is a framework that creates "Digital Twins" capable of interacting physics-ready simulations using only a phone and physical "pokes" with force readings. This approach bridges the gap between visual reconstruction and interaction physics, making real-world-to-simulation transfer more accessible and affordable. |

#### 📊 Applications
| Paper | Authors | Summary |
| :--- | :--- | :--- |
| **[CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context](http://arxiv.org/abs/2612.25099v1)** | Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani et al. | CPGLM proposes an agentic workflow large language model framework designed to assist in drafting Clinical Practice Guidelines (CPGs). By incorporating "Minimally Important Difference" context, it aims to improve the precision and clinical relevance of AI-assisted guideline development, reducing the burden of evidence retrieval and synthesis. |
| **[TNT: A Channel-Agnostic Transformer for Joint Sleep Staging and Arousal Detection from Any PSG Montage](http://arxiv.org/abs/2612.24876v1)** | Haoyang Zeng, Qichen Li, Kimia Ramezan et al. | TNT introduces a channel-agnostic transformer model capable of performing both sleep staging and arousal detection from any Polysomnography (PSG) montage. This flexibility addresses a major limitation of existing models that require fixed sensor setups, potentially making sleep assessment more scalable in clinical settings. |
| **[Digital personas, human biases: Measuring math-related gender biases and anxiety in LLMs](http://arxiv.org/abs/2612.25052v1)** | Luisa Porzio, Ali Aghazadeh Ardebili, Francesco Gariboldi et al. | This study investigates math-related gender biases and anxiety conveyed through the textual responses of LLMs when generating synthetic personas. It highlights the importance of evaluating model accuracy alongside the stereotypes present in output, offering insights into the cross-modal stability of such biases. |

### Research Trend Signal
The 50 submissions from today reveal a decisive shift toward **embodied intelligence and efficiency**. A dominant theme is the attempt to close the "reality gap" in AI; papers like *PokeBot* and *ReSight* demonstrate a drive to ground models in physical interactions and visual tracking, moving beyond static dataset learning. Simultaneously, the emergence of benchmarks like *RoboRSIBench* and *BoRSI* indicates that the AI community is actively wrestling with the controllability and safety of recursive self-improvement. There is also a clear trend toward "just-in-time" optimization, seen in *BanDiT*'s one-shot pruning and *Tokenizer Choice* analyses, suggesting that as models grow more capable, the focus is increasingly on making them deployable and efficient at the edge.

### Worth Deep Reading
1.  **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1)**: This paper is critical for anyone tracking the trajectory toward autonomous AI. It moves beyond simple success rates to measure an agent's ability to genuinely improve its own code and memory, offering a much-needed safeguard against trivial memorization loops.
2.  **[BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](http://arxiv.org/abs/2612.25139v1)**: For practitioners and researchers focused on deployment, this is a practical breakthrough. It solves the "one-size-fits-all" problem in model compression, allowing a single pruned model to serve diverse hardware budgets without re-training, which could significantly lower the cost of running Diffusion models.
3.  **[SafeUMM: Safety Alignment of Unified Multimodal Models](http://arxiv.org/abs/2612.25141v1)**: As multimodal models become the standard (combining vision and language), aligning them safely is paramount. This work's focus on balancing "Utility-Aware Rewards" with safety refinement provides a sophisticated framework for developers looking to deploy generative AI responsibly in mixed-ability tasks.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*