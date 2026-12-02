# AI Open Source Trends 2026-12-03

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-02 21:13 UTC

---

Here is the structured AI Open Source Trends Report based on the 2026-12-03 data.

### Step 1 (Filter) & Step 2 (Categorize)
I filtered the data for clear AI/ML relevance and categorized the projects. Projects like `elementalsouls/Claude-BugHunter` and `jingyaogong/minimind` were included as core AI tools. General tooling or non-AI projects were excluded.

**Categories identified:**
*   **AI Infrastructure:** `firecrawl/firecrawl`, `openvinotoolkit/openvino`, `google-labs-code/stitch-skills`, `LibreChat-AI/LibreChat`
*   **AI Agents / Workflows:** `HKUDS/CLI-Anything`, `mvanhorn/last30days-skill`, `thedotmack/claude-mem`, `NousResearch/hermes-agent`, `siyuan-note/siyuan`
*   **LLMs / Training:** `jingyaogong/minimind`, `affaan-m/ECC`, `JuliusBrussee/caveman`
*   **RAG / Knowledge:** `LibreChat-AI/LibreChat`, `thedotmack/claude-mem`, `Graphify-Labs/graphify`, `Shubhamsaboo/awesome-llm-apps`

---

### 1. Today's Highlights
The AI open-source ecosystem today is dominated by **agentic infrastructure and training efficiency**. The most notable development is the continued surge of **Firecrawl**, which topped both the trending list and topic search with over 1,000 new stars, positioning itself as the "knowledge infrastructure" layer for AI agents. Simultaneously, the community is actively engaging with compact model training, exemplified by `minimind`'s claim that a 64M parameter LLM can be trained from scratch in just two hours. Finally, there is a clear momentum shift toward **Agent Memory and Persistence**, with projects like `claude-mem` and `siyuan` gaining significant traction, signaling a move beyond single-session interactions toward long-term AI context management.

### 2. Top Projects by Category

#### 🔧 AI Infrastructure
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 215,287 (+842) | +1,041 since 2026-12-01 | A knowledge infrastructure platform that connects AI agents to the web and Alexandria library, crucial for making agents "smarter" by grounding them in real-time data. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | 13,594 (+157) | +531 since 2026-11-29 | An open-source toolkit for optimizing and deploying AI inference, essential for deploying models efficiently on edge and cloud hardware. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | 15,656 (+399) | +514 since 2026-12-01 | A library of Agent Skills built for the Stitch MCP server, enabling compatibility with major coding agents like Claude Code and Gemini CLI. |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | TypeScript | 47,768 | 🆕 first appearance | A unified, self-hosted AI platform providing access to dozens of models and features like Agents, Subagents, and Code Interpreter, serving as a central hub for AI users. |

#### 🤖 AI Agents / Workflows
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | 69,904 (+578) | +658 since 2026-12-01 | "CLI-Anything: Making ALL Software Agent-Native," acting as a CLI-Hub that integrates various tools and agents directly into the command line. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 79,502 (+691) | +799 since 2026-12-01 | An AI agent skill that researches topics across Reddit, X, YouTube, and the web, synthesizing a grounded summary—highlighting the demand for automated research workflows. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 121,379 (+661) | +661 since 2026-11-30 | Provides persistent context across sessions for AI agents, compressing agent activity and injecting relevant context into future sessions, addressing the "context window" limitation. |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | TypeScript | 47,506 (+509) | +509 since 2026-10-30 | A privacy-first, self-hosted knowledge workspace designed for humans and AI agents to collaborate, blending note-taking with agent-native capabilities. |

#### 🧠 LLMs / Training
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 74,763 (+557) | +600 since 2026-12-01 | A tutorial and framework to train a 64M parameter LLM from scratch in approximately two hours, democratizing LLM training for researchers and hobbyists. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | 315,242 (+1,001) | +1,001 since 2026-12-01 | An agent harness performance optimization system focusing on skills, instincts, and memory for code agents like Claude Code and Cursor. |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Go | 124,446 (+679) | +679 since 2026-11-30 | A local proxy for coding agents that emphasizes "few token when few token do trick," optimizing answer size and tool output for efficiency. |

#### 🔍 RAG / Knowledge
| Project | Lang | Stars (total / today) | Since last report | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Python | 156,272 (+521) | +521 since 2026-12-01 | Turns any codebase or documentation into a queryable knowledge graph using deterministic AST parsing, offering a local, vector-store-free approach to RAG. |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | Python | 146,620 (+546) | +546 since 2026-11-29 | A curated collection of 100+ open-source AI agents, agent skills, and RAG applications, serving as a comprehensive directory for the AI engineering ecosystem. |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | TypeScript | 121,379 (+661) | +661 since 2026-11-30 | *(Also listed under Agents)* Provides persistent context compression and injection, acting as a long-term memory layer for RAG and agent workflows. |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | TypeScript | 47,768 | 🆕 first appearance | A unified platform featuring built-in RAG, web search, and multimodal capabilities, serving as a self-hosted alternative to proprietary AI interfaces. |

---

### 3. Trend Signal Analysis
Today's data reveals a distinct momentum toward **AI Infrastructure and Agent Orchestration**. The explosive growth of `firecrawl` (1,041 new stars) and `ECC` (1,001 new stars) underscores the community's focus on building the "plumbing" for AI—specifically, knowledge retrieval and agent performance optimization. Technically, there is a notable appearance of **Go** in the LLM training and inference space with `caveman`, indicating a shift toward systems-level optimization and compiled languages for agent proxies, complementing the Python-heavy SDK landscape. Perhaps the most telling trend is the dominance of **🆕 first appearances**, particularly `LibreChat` and `claude-mem`. While re-appearing projects signal compounding growth and maturation, first appearances represent new entrants addressing immediate pain points: `LibreChat` offers a unified self-hosted interface, and `claude-mem` tackles the critical issue of persistent agent memory. These newcomers suggest a maturing ecosystem where foundational infrastructure is being standardized, and attention is turning toward user experience and long-term context management.

### 4. Community Hot Spots
*   **Firecrawl as the "Web Brain" for Agents:** With +1,041 stars today, Firecrawl is becoming the de facto standard for connecting LLMs to the live web. Developers should focus here for building agents that need real-time information without hallucination.
*   **Agent Memory Solutions (`claude-mem`, `siyuan`):** The significant star gains on projects focused on persistent context indicate a market need for AI systems that "remember" across sessions. This is the next frontier for improving agent usefulness and reducing repetitive prompting.
*   **Compact LLM Training (`minimind`):** The continued popularity of tools that enable training small models from scratch suggests a push for privacy-preserving, on-device, or low-cost AI development, moving away from reliance on massive API calls.
*   **CLI-First AI (`CLI-Anything`):** The integration of AI directly into the command line via `CLI-Anything` reflects a trend toward reducing context switching and making software workflows natively agent-compatible.
*   **OpenVINO Optimization:** As models get smaller and more efficient, `OpenVINO` remains a critical tool for developers deploying inference in production, bridging the gap between research and hardware performance.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*