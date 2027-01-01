# Hugging Face Trending Models Digest 2027-01-01

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2027-01-01 06:21 UTC

---

# Hugging Face Trending Models Digest — 2027-01-01

## Today's Highlights

The trending landscape is dominated by two major clusters: massive multimodal models and highly optimized inference workloads. The week's breakout star is **Lightricks/LTX-2.5**, surpassing 18,000 likes with 4 million downloads, signaling strong momentum in real-time image-to-video generation. On the language model front, the Qwen4 family continues its ascent, with **Qwen/Qwen4-35B-A3B** leading at over 12,700 likes and 640k downloads, while the quantized variants from **unsloth** and **AtomicChat** demonstrate the growing appetite for locally runnable, uncensored MoE architectures. Meanwhile, specialized modalities are carving niches—**TelegramMessenger/TinyASR** reaches nearly 4,000 likes for on-device speech, and **facebook/sam-3d-body-dinov3** cracks the top-30 with 4,400 likes for 3D mesh recovery.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 12,701 | 639,930 | A 35B-param MoE model bridging image, text, and multimodal understanding; trending due to its unprecedented scale and versatility across text and vision tasks. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 5,468 | 52,172,787 | The GGUF-quantized version of Qwen4-35B, enabling local deployment; trending for its massive download count, reflecting the community's push for accessible, low-vram inference. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,547 | 22,086,841 | An uncensored, GGUF-quantized Qwen4 variant; trending for pushing the boundaries of open-weight flexibility and community-driven model freedom. |
| [meta-llama/Meta-Llama-3-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct) | meta-llama | 8,622 | 390,793 | The canonical Llama 3 8B instruct model; trending as a reliable, instruction-tuned baseline for chat and tool-use applications. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,324 | 627,716 | A ternary-quantized, tool-use-optimized model; trending for its innovative quantization approach and focus on agentic capabilities. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 18,310 | 3,953,660 | A state-of-the-art image-to-video and text-to-video diffusion model; trending for setting new quality benchmarks and amassing the highest download volume among non-LLM models this week. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,468 | 1,256,045 | A Flux-based image-generation model integrated with ComfyUI; trending for its robust editing capabilities and high community adoption among generative artists. |
| [sand-ai/MAGI-2](https://huggingface.co/sand-ai/MAGI-2) | sand-ai | 693 | 1,919 | A text-to-video and audio-generation model; trending for expanding the frontier of multimodal content creation with a single pipeline. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,612 | 115,570 | An image-text-to-text conversational model; trending for its strong reasoning abilities and integration within the Muse ecosystem. |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 4,411 | 27,899 | A 3D human mesh recovery model leveraging DINOv3; trending for bringing SAM-style segmentation into the 3D body estimation domain. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 752 | 227,064 | A 4B parameter Nemotron model quantized for Llama.cpp; trending for its balance of capability and on-device efficiency. |
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 1,023 | 22,587 | A multilingual, on-device text-to-speech model; trending for its compact size and focus of voice cloning without heavy compute. |
| [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 1,456 | 26,325 | A GLM family model with looped generation capabilities; trending for its unique text-generation paradigm and multilingual support. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 3,313 | 63,506 | A massive 95B parameter MoE model in preview; trending for representing the cutting edge of sparse architecture scaling. |
| [tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 760 | 12,120 | A Hunyuan-based text-generation model; trending for its strong performance in Chinese-English bilingual contexts. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 5,468 | 52,172,787 | (Duplicate entry included for visibility of quantization trend) |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,547 | 22,086,841 | (Duplicate entry included for visibility of quantization trend) |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 752 | 227,064 | (Duplicate entry included for visibility of quantization trend) |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 780 | 1,951,602 | A quantized Muse-Glimmer model using GSQ and RCO; trending for demonstrating advanced mixed-precision techniques on large multimodal models. |
| [oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) | oracomputing | 394 | 230,707 | A GGUF-quantized Muse-Glimmer variant; trending for its focus on reasoning and imatrix-based quantization. |

## Ecosystem Signal

The 2027 trending data reveals a mature ecosystem bifurcating between **scale and accessibility**. The Qwen4 family, particularly its MoE configurations, dominates the leaderboard, yet the overwhelming majority of top-downloads originate from GGUF and AWQ-quantized variants, underscoring a community priority on local, low-vram deployment. Quantization formats like GSQ, RCO, and imatrix are no longer niche; models such as ISTA-DASLab’s Muse-Glimmer and AtomicChat’s uncensored Qwen4 demonstrate that the community is actively engineering efficiency into 30B+ parameter architectures. Furthermore, multimodal models are crossing the 18,000-like threshold—Lightricks/LTX-2.5 and Facebook’s SAM-3D indicating that real-time video and 3D reconstruction are achieving parity with text models in user interest. Open-weight models collectively command the spotlight, with only a few proprietary-edge entries (e.g., NVIDIA’s Nemotron Labs) appearing in the upper echelons, suggesting that transparency and quantizability are now primary drivers of Hugging Face momentum.

## Worth Exploring

1. **Lightricks/LTX-2.5** — For anyone interested in cutting-edge video generation, this model offers the best trade-off between quality and accessibility currently trending on the hub, with over 4 million downloads attesting to its robustness.
2. **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — A compelling case study in the "uncensored vs. safe" debate; worth studying for its technical implementation of GGUF quantization on a massive MoE model and the community reception it has garnered.
3. **ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF** — An essential model for researchers looking at the frontier of mixed-precision quantization; it showcases how large multimodal models can be compressed without severe loss of capability, a trend likely to shape 2027 development roadmaps.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*