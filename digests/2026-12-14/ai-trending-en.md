# AI Open Source Trends 2026-12-14

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-14 13:39 UTC

---

# AI Open Source Trends Report (2026-12-14)

### Step 1 (Filter)
From the provided data, I have selected projects clearly related to AI/ML. The following repositories are excluded as unrelated general tools, frontend frameworks, games, or adult content: `mksglu/context-mode`, `abhinavxd/libredesk`, `horizon-rust/horizon`, `twobirdsfly/Hentai-Park`, `qbittorrent/qBittorrent`, `Genymobile/scrcpy`. The remaining projects have been categorized below.

### Step 2 (Categorize) & Step 3 (Output Report)

#### 1. Today's Highlights
The AI open-source landscape today is dominated by **agentic workflows** and **infrastructure optimization**. The most significant momentum is driven by `NousResearch/hermes-agent` and `affaan-m/ECC`, both showcasing the community's focus on building robust, multi-model agent harnesses. Simultaneously, the emergence of `Graphify-Labs/graphify` and `VectifyAI/PageIndex` highlights a shift toward **knowledge graph** and **vectorless RAG** solutions, aiming to reduce reliance on traditional vector stores. Finally, `openai/openai-cookbook` and `openai/skills` indicate a sustained focus on practical API integration and tool usage patterns following recent OpenAI updates.

#### 2. Top Projects by Category

**🔧 AI Infrastructure**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | JavaScript | 322,709 (+563) | +563 since 2026-12-13 | An agent harness performance optimization system providing skills, instincts, memory, and security-first development for Claude Code, Codex, and Cursor. It stands out with massive total stars and strong daily growth, signaling a race to optimize the "plumbing" of AI coding agents. |
| **[Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)** | Python | 79,677 (+500) | +2,176 since 2026-12-06 | Provides free access to Claude Code, Codex, and other harnesses via a massive pool of 1.3B+ free tokens, now with native browser sessions. Its explosive popularity highlights the community's demand for accessible, high-capacity AI coding tools. |
| **[openai/openai-cookbook](https://github.com/openai/openai-cookbook)** | Jupyter Notebook | 77,964 (+70) | 🆕 first appearance | The official repository for examples and guides on using the OpenAI API. Its first appearance today suggests a fresh wave of developer onboarding or a response to recent API model releases. |

**🤖 AI Agents / Workflows**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Python | 272,035 (+676) | +642 since 2026-12-13 | "The agent that grows with you," emphasizing continuous improvement and scalability. The consistent daily star growth solidifies its position as a cornerstone framework for developers building long-term AI workflows. |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Dart | 53,182 (+2,377) | +2,377 since 2026-12-13 | "DeepSeek Harness" allowing local DeepSeek execution or remote computer control. The massive single-day delta (+2,377) indicates a sudden surge of interest in local DeepSeek integration and control. |
| **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** | JavaScript | 212,888 (+1,614) | +1,614 since 2026-12-13 | Aims to make AI agents "think like the laziest senior dev," focusing on minimizing code output. Its high total stars and consistent growth reflect a strong preference for efficiency and token optimization in agent design. |

**📦 AI Applications**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| **[openai/skills](https://github.com/openai/skills)** | Python | 29,675 (+99) | +3,084 since 2026-09-09 | The Skills Catalog for Codex, facilitating tool usage and function calling. The significant growth since September indicates an evolving ecosystem around Codex's capabilities and agent tooling. |
| **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** | Python | 160,809 (+685) | +685 since 2026-12-12 | Turns any codebase into a queryable knowledge graph, integrating with Claude Code and Cursor. It represents a trending move toward deterministic, AST-based RAG alternatives to vector search. |
| **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** | Python | 88,984 (+870) | +870 since 2026-11-29 | Provides a hosted web scraping and extraction API for AI agents, offering 1,000 free credits monthly. Its growth continues the trend of open-source tools bridging web data and LLM context. |

**🧠 LLMs / Training**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| **[pillowsofwind/Knowledge-Conflicts-Survey](🆕)** | N/A | 163 | 🆕 first appearance | The official repo for the EMNLP 2024 survey paper "Knowledge Conflicts for LLMs: A Survey." Its first appearance marks a growing academic and open-source focus on the specific failure modes of knowledge retention in large models. |
| **[AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)** | Rust | 40,568 (+553) | +571 since 2026-12-13 | A command-line tool to find which models run on your specific hardware. It addresses the practical deployment challenge of model compatibility and hardware optimization. |
| **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** | Python | 41,274 (+573) | +573 since 2026-11-22 | A "Document Index for Vectorless, Reasoning-based RAG." It is a key project for the emerging trend of reducing vector database dependency through logical reasoning and indexing. |

**🔍 RAG / Knowledge**
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** | Python | 88,984 (+870) | +870 since 2026-11-29 | (Also listed above under Applications) The definitive open-source crawler powering a hosted API for RAG pipelines, emphasizing free access and self-hosting options. |
| **[langgenius/dify](https://github.com/langgenius/dify)** | Python | 163,043 (+551) | +551 since 2026-12-06 | A collaborative workspace for building Agentic workflows and RAG pipelines. Its steady growth cements it as a production-ready platform for teams transitioning from prototype to deployment. |
| **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** | Go | 126,681 (+522) | +522 since 2026-12-11 | A local proxy for coding agents designed to shorten answers and reduce token output. It offers a lightweight solution to the context window bloat problem affecting many LLM workflows. |

#### 3. Trend Signal Analysis
Today's data reveals a clear pivot toward **infrastructure optimization and agent efficiency**. The most explosive growth is seen in agent harnesses (`ECC`, `ponytail`, `dsh-Go`) and tools designed to minimize token/context overhead (`caveman`, `llmfit`). The appearance of `Graphify-Labs/graphify` and `VectifyAI/PageIndex` signals a maturing interest in **alternative RAG architectures** that move beyond vector stores, leveraging knowledge graphs and logical indexing instead. Furthermore, the surge in `dsh-Go`'s stars correlates with the rising prominence of local DeepSeek models, suggesting a strong community push for local-first AI capabilities. The "first appearances" today—particularly the `Knowledge-Conflicts-Survey` and `openai/openai-cookbook`—indicate new academic scrutiny and developer onboarding waves, respectively, rather than the compounding growth seen in long-standing projects like `hermes-agent`.

#### 4. Community Hot Spots
*   **Agent Harness Optimization:** Projects like `ECC` and `ponytail` are attracting massive attention, reflecting the need to manage the growing complexity and cost of multi-agent systems.
*   **Vectorless RAG Innovation:** `Graphify` and `PageIndex` are gaining traction as developers seek to reduce the cost and latency associated with vector database infrastructure.
*   **Local DeepSeek Integration:** The explosion in popularity of `dsh-Go` demonstrates a strong developer desire to integrate and control local LLM instances, particularly DeepSeek, within personal workflows.
*   **Token-Efficient Workflows:** The focus on tools like `caveman` highlights a critical industry trend toward prompt engineering and proxy solutions that maximize context window efficiency.
*   **OpenAI Ecosystem Onboarding:** The activity around `openai/skills` and `openai-cookbook` suggests a continuous flow of new developers entering the OpenAI ecosystem following recent model and feature releases.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*