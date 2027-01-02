# Hugging Face Trending Models Digest 2027-01-02

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2027-01-02 05:45 UTC

---

Here is the structured Hugging Face Trending Models Digest for 2027-01-02.

### Today's Highlights

The trending landscape is dominated by two major clusters: **massive MoE inference** and **real-time media generation**. The Qwen4 and Nemotron families are driving unprecedented download volumes through GGUF quantization, making large-scale models accessible on consumer hardware. Simultaneously, Lightricks LTX-2.5 and ByteDance DreamLite2 showcase the rapid advancement of diffusion-based video and image models, with LTX-2.5 surpassing 4 million downloads. Open-source voice cloning (neuphonic/neutts-mini-1) and speech recognition (TelegramMessenger/TinyASR) also see significant traction, highlighting a trend toward on-device AI.

### Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 5,565 | 53,237,403 | A quantized version of Qwen4's massive MoE architecture, trending due to its record-breaking download count, which demonstrates the community's shift toward GGUF for local inference. |
| [meta-llama/Meta-Llama-3-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct) | meta-llama | 8,706 | 379,067 | The enduring benchmark for instruction-tuned LLMs, maintaining high engagement due to its balance of size and performance. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 811 | 243,592 | A compact 4B parameter model quantized via GGUF, trending for making Nemotron's research accessible on consumer-grade hardware. |
| [pewdsiepie/Ajax-9B-GGUF](https://huggingface.co/pewdsiepie/Ajax-9B-GGUF) | pewdsiepie | 352 | 574 | A niche but curious entry, an agent-oriented model quantized to GGUF that has captured community interest despite low download numbers. |
| [Agnes-AI/Agnes-3.1-Flash](https://huggingface.co/Agnes-AI/Agnes-3.1-Flash) | Agnes-AI | 337 | 98 | A specialized MoE model trending for its small footprint and agnes_moe architecture, appealing to researchers looking for efficient routing. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 18,492 | 3,978,334 | The clear leader in video generation, trending due to its high download count and support for image-to-video and text-to-video tasks. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,568 | 1,260,314 | A ComfyUI-optimized Flux model trending for its high-fidelity image generation and editing capabilities. |
| [ByteDance/DreamLite2](https://huggingface.co/ByteDance/DreamLite2) | ByteDance | 209 | 0 | A text-to-image model from ByteDance trending for its integration with the Diffusers library, representing the latest in rapid image synthesis. |
| [sand-ai/MAGI-2](https://huggingface.co/sand-ai/MAGI-2) | sand-ai | 767 | 3,198 | A text-to-video and audio-generation model trending for its multi-modal capabilities in a single pipeline. |
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 1,115 | 24,637 | A multilingual, on-device text-to-speech model trending for its gguf format, which enables local voice cloning. |

#### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 1,342 | 22,745 | A reasoning-focused text-generation model trending for its "looped" architecture, designed for complex problem-solving. |
| [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 1,504 | 28,564 | An image-text-to-text model trending for its glm_loop architecture, which emphasizes iterative generation. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,696 | 120,281 | A large conversational image-text model trending for its muse_glimmer architecture and strong performance on benchmarks. |
| [riverai-org/River-1-Base](https://huggingface.co/riverai-org/River-1-Base) | riverai-org | 434 | 15 | A base text-generation model with minimal downloads, trending primarily due to its custom_code pipeline and niche academic interest. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,819 | 289,252 | A high-performance image-text-to-text model trending for its speed and efficiency in text generation tasks. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 566 | 1,403,637 | A heavily quantized (GSQ/RCO) variant of the massive NemoChonk model, trending for pushing the boundaries of mixed-precision inference. |
| [oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) | oracomputing | 449 | 256,388 | A quantized GGUF version of Muse-Glimmer, trending for making a 30B parameter model viable for local runtimes like llama.cpp. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 5,565 | 53,237,403 | Listed here again due to its dominant position in the quantization space, representing the gold standard for GGUF adoption. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,642 | 22,673,218 | An uncensored GGUF variant of Qwen4, trending for users seeking open-weight models without restrictions. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 811 | 243,592 | Reappears in this category due to its specific focus on GGUF quantization for local deployment. |

### Ecosystem Signal

The 2027 trending data reveals a mature ecosystem where **scale is no longer the primary bottleneck**, but rather **deployment efficiency**. The Qwen4 and Nemotron families dominate the leaderboards, not merely due to parameter count, but because of the successful quantization into GGUF format, which has democratized access to models with billions of parameters. This is evidenced by `unsloth/Qwen4-35B-A3B-GGUF` crossing 53 million downloads, a testament to the community's appetite for local inference.

There is a clear bifurcation in model families: the "MoE giants" (Qwen4, NemoChonk) are winning on raw capability and quantized accessibility, while diffusion-based models like `LTX-2.5` and `DreamLite2` are winning on media generation throughput. Furthermore, the rise of specialized agents and uncensored variants (`Ajax-9B-GGUF`, `AtomicChat`) suggests a growing diversification of use cases, moving beyond general-purpose chat toward specific personas and constrained behaviors. Open-weight models are firmly establishing a parallel infrastructure to proprietary APIs, driven by the GGUF standard.

### Worth Exploring

1.  **`Lightricks/LTX-2.5`**: Worth studying for anyone interested in the current state-of-the-art for local video generation. Its 4+ million downloads indicate a stable, reliable pipeline that bridges the gap between research demos and production-ready media creation.
2.  **`unsloth/Qwen4-35B-A3B-GGUF`**: A critical model for understanding the "Quantization Era." It is worth trying to understand how a 35B parameter MoE model can be compressed into a format that runs efficiently on consumer GPUs, representing a shift in the cost-benefit analysis of AI deployment.
3.  **`neuphonic/neutts-mini-1`**: Worth exploring for developers looking to integrate on-device voice capabilities. Its reliance on the GGUF format and multilingual support makes it a versatile tool for offline applications where connectivity is limited.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*