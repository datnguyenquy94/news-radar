# AI Open Source Trends 2027-01-02

> Sources: GitHub Trending + GitHub Search API | Generated: 2027-01-02 05:45 UTC

---

# AI Open Source Trends Report – 2027-01-02

### Step 1 (Filter)
From the 12 trending repositories, the following 4 are clearly AI/ML-relevant: `unslothai/unsloth`, `huggingface/speech-to-speech`, `NVIDIA/SkillEvaluator`, and `AlexsJones/llmfit`. The remaining trending repos concern UEFI unlocking, shell skills, web scraping, OS vulnerability scanning, web browsers, and React components — all excluded as non-AI.

From the AI Topic Search (11 items), all are AI-relevant and included.

### Step 2 (Categorize)
Projects are grouped into: **AI Infrastructure**, **AI Agents / Workflows**, **LLMs / Training**, and **RAG / Knowledge**.

### Step 3 (Output Report)

#### 1. Today's Highlights
The AI open-source ecosystem today is dominated by LLM tooling and agent infrastructure. `unslothai/unsloth` leads with a massive +4,340 stars since early December, underscoring continued demand for efficient local model training and inference across diverse architectures. Hugging Face’s `speech-to-speech` repo signals a push toward open voice agent frameworks, while `NVIDIA/SkillEvaluator` highlights enterprise focus on AI agent quality and safety. The proliferation of RAG and agent harnesses (`firecrawl`, `affaan-m/ECC`, `paperclipai/paperclip`) reflects a maturing stack for building production-ready AI applications.

#### 2. Top Projects by Category

**🔧 AI Infrastructure**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | 86,674 (+200) | +4,340 since 2026-12-08 | A training and inference framework that supports GGUF, MLX, Qwen4.1, DeepSeek-V4.1, Gemma 4, FLUX and more, enabling local LLM and diffusion model execution with wide hardware compatibility. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 228,565 (+909) | +1,012 since 2027-01-01 | Knowledge infrastructure that connects AI agents to the web and Alexandria, its library of everything else, making agents smarter by bridging web data and model context. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 333,250 (+893) | +893 since 2026-12-31 | An agent harness performance optimization system providing skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond. |

**🤖 AI Agents / Workflows**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | --- | ---: | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 278,860 (+500) | +500 since 2026-12-31 | An agent framework designed to grow with the user, offering a modular, extensible architecture for building autonomous AI workflows and task automation. |
| [PaperclipAI/paperclip](https://github.com/paperclipai/paperclip) | TypeScript | 126,283 (+503) | +503 since 2026-12-31 | The open-source app widely used to manage agents at work, providing a unified interface for organizing, monitoring, and deploying AI agents across teams. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 128,231 (+503) | +503 since 2026-12-29 | A framework toward agentic finance research, enabling AI agents to perform market analysis, execute trades, and explore financial data with tool integration. |

**🧠 LLMs / Training**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | --- | ---: | ---: | :--- |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | Rust | 42,552 (+45) | +1,984 since 2026-12-14 | A command-line tool that aggregates hundreds of models and providers, allowing users to quickly find which models run on their specific hardware without manual configuration. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 365,132 (+1,051) | +1,331 since 2027-01-01 | A collection of shell scripts and utilities "for real engineers," amassing significant mindshare as a de facto infrastructure tool for AI/ML pipeline automation. |
| [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | Python | 6,019 (+177) | +2,139 since 2026-11-19 | A multi-tier framework for evaluating AI agent skills and plugins, featuring quality gates, security scanning, synthetic dataset generation, and live agent evaluation to measure skill impact on behavior. |

**🔍 RAG / Knowledge**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | --- | ---: | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 168,220 (+958) | +958 since 2026-12-31 | Turns any codebase — with docs, SQL schemas, configs, and PDFs — into a queryable knowledge graph, serving as a deterministic skill for Claude Code, Cursor, Codex, and Gemini CLI. |
| [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | Python | 41,485 | 🆕 first appearance | Converts books and documents into structured, on-demand Agent Skills, ready for study, reference, and application across AI agents, marking a new direction in knowledge-as-code for LLM contexts. |
| [langgenius/dify](https://github.com/langgenius/dify) | Python | 164,100 (+534) | +534 since 2026-12-23 | A collaborative workspace for building Agentic workflows and RICH pipelines with rich AI model and tool support, deployable on cloud, VPC, or self-hosted for team production use. |

#### 3. Trend Signal Analysis
Today’s hot list reveals that **LLM tooling and agent infrastructure** are capturing the bulk of community attention. The most explosive momentum belongs to training and optimization frameworks (`unslothai/unsloth` +4,340, `NVIDIA/SkillEvaluator` +2,139), indicating that developers are prioritizing practical deployment over model release. A new tech stack direction appearing for the first time is **knowledge-as-code for agents**, epitomized by `virgiliojr94/book-to-skill` and `Graphify-Labs/graphify`, which treat documentation and codebases as structured, queryable assets rather than passive text. The strong showing of `firecrawl/firecrawl` and `affaan-m/ECC` underscores a industry shift toward agent harnesses that handle web retrieval, memory, and security as first-class concerns. First appearances like `book-to-skill` signal nascent but fertile categories — these are new entrants that the ecosystem is actively experimenting with, whereas re-appearances (`unsloth`, `firecrawl`) represent projects that have compounded momentum over multiple reporting cycles, reflecting sustained developer investment.

#### 4. Community Hot Spots
- **unslothai/unsloth**: Essential for developers needing to train or run LLMs and diffusion models locally on consumer hardware; the +4,340 star delta since December signals a critical mass for local AI infrastructure.
- **Graphify-Labs/graphify**: Worth focus for teams building RAG pipelines that require deterministic, graph-based retrieval over codebases and documentation, avoiding vector store hallucinations.
- **NVIDIA/SkillEvaluator**: A must-watch for enterprises defining AI agent quality gates; its comprehensive security, semantic overlap, and synthetic evaluation features set a new standard for responsible agent deployment.
- **firecrawl/firecrawl**: The go-to connector for agents needing real-time web data; its integration with the Alexandria library makes it a foundational piece for knowledge-enhanced LLM applications.
- **virgiliojr94/book-to-skill**: A novel direction for converting static knowledge sources into actionable agent skills; worth monitoring as "knowledge-as-code" becomes a first-class AI primitive.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*