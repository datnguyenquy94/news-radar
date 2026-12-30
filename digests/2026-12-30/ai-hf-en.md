# Hugging Face Trending Models Digest 2026-12-30

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-30 05:53 UTC

---

# Hugging Face Trending Models Digest — 2026-12-30

## Today's Highlights

The trending leaderboard is currently dominated by **Qwen4** and **Muse-Glimmer** ecosystems, with Qwen4-35B-A3B variants alone accounting for multiple top-10 entries. Quantized releases (GGUF/GSQ-RCO) continue to drive massive download counts, evidenced by `unsloth/Qwen4-35B-A3B-GGUF` surpassing 48M downloads. Meanwhile, **Lightricks/LTX-2.5** leads all models in total download volume with nearly 4M downloads for its image-to-video pipeline, signaling sustained growth in generative video infrastructure. Not to be outdone, Telegram's `TinyASR` crack into the top 5 with over 2K likes despite zero recorded downloads, highlighting a trend toward lightweight on-device speech models.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 12,341 | 600,651 | A Mixture-of-Experts image-to-text model leading the leaderboard with 12K weekly likes, representing the newest generation of Qwen architecture with multimodal capabilities. |
| [meta-llama/Meta-Llama-3-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct) | meta-llama | 8,469 | 416,951 | The classic instruction-tuned Llama 3.8B remains a staple with strong conversational abilities and 8K+ likes, serving as a reliable baseline for research and development. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 3,190 | 57,587 | A sparse MoE model bridging the Nano and massive parameter scales, trending for its conversational image-text-to-text pipeline and vLLM optimization. |
| [openbmb/MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5) | openbmb | 392 | 43 | A compact any-to-any model optimized for feature extraction and on-device deployment, gaining attention for its multimodal versatility in a tiny footprint. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,256 | 589,574 | A ternary-weighted conversational model with tool-use capabilities, trending for its efficient 6GB footprint and unique architectural constraints. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 18,024 | 3,873,117 | The undeniable download king with nearly 4M downloads, leading the image-to-video and text-to-video diffusion revolution with its single-file pipeline. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,286 | 1,209,884 | A ComfyUI-optimized Flux 3 variant trending for image generation and editing, benefiting from the flux ecosystem's continued popularity. |
| [sand-ai/MAGI-2](https://huggingface.co/sand-ai/MAGI-2) | sand-ai | 536 | 80 | A text-to-video and audio-generation model representing the newer sand-ai pipeline, trending for its multimodal content creation capabilities. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 640 | 173,946 | A quantized (GGUF) text-generation model from NVIDIA's Nemotron Labs, trending for its on-device Llama.cpp compatibility and dory architecture. |
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 808 | 14,764 | A multilingual, on-device text-to-speech model with voice-cloning capabilities, gaining traction for its compact GGUF distribution. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,575 | 256,332 | A strong image-to-text and text-generation model from DeepSeek, trending for its hybrid reasoning and multimodal understanding capabilities. |
| [tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 695 | 9,351 | A Hunyuan-based text-generation model optimized for speed, trending for its efficient text-generation pipeline and Chinese language support. |
| [inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | inclusionAI | 600 | 5,308 | A Bailian MoE vision-language model with custom code integration, trending for its agentic conversational abilities and multimodal reasoning. |
| [ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 499 | 3,034,979 | A quantized (GSQ-RCO) version of DeepSeek-V4.1, trending for its massive download count despite moderate likes, showcasing the power of community quantization. |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 715 | 1,600,651 | A quantized Muse-Glimmer variant trending for its mixed-precision GSQ-RCO optimization, making 30B parameters accessible on consumer hardware. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 5,258 | 48,935,010 | The download juggernaut of the week with nearly 49M downloads, representing the unsloth-optimized Qwen4 MoE in GGUF format, trending for its accessibility and performance. |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 1,208 | 4,301,820 | A quantized Muse-Glimmer 30B model in GGUF, trending for making large multimodal models run on consumer hardware via the unsloth stack. |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,400 | 5,233,017 | An uncensored quantized variant of Muse-Glimmer, trending for its imatrix/GSQ-RCO quantization and the community interest in open-model flexibility. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,348 | 21,114,061 | An uncensored Qwen4-35B-A3B in GGUF, trending for combining the powerful Qwen4 MoE architecture with unrestricted access via the gguf format. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) | nvidia | 427 | 10,308 | A BF16 (Brain Float 16) release from NVIDIA's Nemotron Labs, trending for its low-precision text-generation pipeline and NVIDIA research focus. |

## Ecosystem Signal

The 2026-12-30 trending data reveals a **quantization-first momentum** reshaping the Hugging Face landscape. Model families built on MoE architectures—particularly Qwen4 and Muse-Glimmer—are achieving critical mass not through parameter count alone, but via efficient GGUF and GSQ-RCO distributions that enable 30B+ parameter models to run on consumer GPUs. This is quantitatively evident: `unsloth/Qwen4-35B-A3B-GGUF` alone accounts for ~49M downloads, while quantized variants of comparable models (ISTA-DASLab's DeepSeek and Muse-Glimmer GSQ-RCO releases) consistently pull 1-3M downloads with under 1K weekly likes, indicating that the user base is primarily practitioners seeking local deployment rather than research experimentation. 

Open-weight dominance is absolute in the top 30, with only proprietary pipelines like Telegram's TinyASR (which nevertheless cracks the top 5 via likes) representing the closed side. The quantization trend is particularly bifercated: GGUF formats lead in download volume (reflecting Llama.cpp ecosystem adoption), while GSQ-RCO mixed-precision variants are gaining traction among power users seeking optimized inference. Notably, the intersection of multimodal capabilities and quantization is emerging as the new frontier—`Lightricks/LTX-2.5`'s 3.8M downloads for image-to-video and the various Qwen4/Muse-Glimmer GGUF releases suggest that the community is actively bridging the gap between frontier multimodal models and local hardware constraints.

## Worth Exploring

1. **`unsloth/Qwen4-35B-A3B-GGUF`** (5.2K likes, 48.9M downloads): The definitive trending model of the period, this Qwen4 MoE in GGUF format represents the pinnacle of accessible multimodal AI. With 48.9M downloads, it exemplifies how quantization frameworks like unsloth are democratizing frontier models; worth studying for its architecture-scale efficiency and the unsloth optimization stack that enables MoE inference on consumer hardware.

2. **`Lightricks/LTX-2.5`** (18K likes, 3.87M downloads): The download volume leaderboard topper, this diffusion-based image-to-video model is essential for anyone exploring generative video pipelines. Its single-file architecture and 3.8M+ downloads make it the most accessible high-quality text-to-video/image-to-video model currently trending, worth examining for its pipeline simplicity and community adoption metrics.

3. **`ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF`** (499 likes, 3.03M downloads): A compelling case study in community quantization, this GSQ-RCO optimized DeepSeek variant demonstrates how specialized precision formats can unlock massive download numbers (3M+) even with modest like counts. Worth analyzing for its quantization methodology and the ecosystem shift toward hardware-optimized distribution over raw model scaling.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*