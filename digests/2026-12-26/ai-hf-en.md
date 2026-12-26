# Hugging Face Trending Models Digest 2026-12-26

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-26 05:31 UTC

---

# Hugging Face Trending Models Digest (2026-12-26)

## Today's Highlights

The trending leaderboard is currently dominated by **Qwen4-35B-A3B** variants, with both the official Qwen release and community GGUF quantizations amassing tens of millions of downloads. A significant split is emerging between pure transformer releases (led by DeepSeek-V4.1-Flash with 210K downloads) and quantized community variants (unsloth and ISTA-DASLab GGUF editions). In the multimodal space, **LTX-2.5** leads image-to-video generation with 17.3K likes, while **Flux** variants maintain strong footholds in image generation. Notably, the **Muse-Glimmer-1.5-30B** family demonstrates persistent community interest across multiple quantization formats (GGUF, NVFP4, GSQ-RCO), suggesting a mature ecosystem around this model architecture.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,738 | 536,454 | Qwen's latest multimodal MoE model leading the leaderboard with 11.7K likes and 536K downloads; trending due to its hybrid image-text-to-text capabilities and Apache 2.0 license enabling broad commercial adoption. |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,116 | 210,061 | DeepSeek's flash-optimized model achieving 5.1K likes and 210K downloads, notable for its balanced image-text-to-text performance and efficiency optimizations for research workflows. |
| [NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,786 | 47,052 | Mistral's experimental 95B parameter Nano model with 7B active parameters, trending for its vLLM integration and multilingual (en/fr) capabilities in the preview stage. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,300 | 3,746,539 | Lightricks' video generation model leading with 17.3K likes and 3.7M downloads, trending for its single-file diffusion architecture supporting text-to-video, image-to-video, and video-to-video transformations. |
| [Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,942 | 64,525 | Meta's image-text-to-text model with 1.9K likes and 64K downloads, trending for its conversational abilities and multiple quantization variants (GGUF, NVFP4) sustaining community engagement. |
| [Flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 5,853 | 1,142,575 | Black Forest Labs' Flux variant with 5.9K likes and 1.1M downloads, trending for its ComfyUI integration and image editing capabilities in the flux ecosystem. |

### 🔧 Specialized Models (code, math, medical, embeddings)

*No models currently fall under this category based on the provided dataset.*

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,823 | 44,439,967 | Unsloth's GGUF quantization of Qwen4-35B-A3B leading with 4.8K likes and 44.4M downloads, trending for enabling local inference of the massive MoE model on consumer hardware. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,999 | 18,919,426 | Community uncensored GGUF variant with 5.0K likes and 18.9M downloads, trending for its llama.cpp compatibility and removal of safety constraints for research flexibility. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,793 | 7,241,144 | Quantized Qwen4 variant with 2.8K likes and 7.2M downloads, trending for its GSQ-RCO quantization technique achieving significant size reduction while preserving capability. |

## Ecosystem Signal

The Hugging Face ecosystem in late December 2026 reveals a clear bifurcation between model families and their distribution channels. Qwen4 dominates the landscape with three distinct entries in the top 30, reflecting both the model's technical strength and the community's aggressive quantization efforts through unsloth and ISTA-DASLab. The platform shows strong momentum toward quantized formats—GGUF appears in 14 of the 30 trending models, with download counts ranging from hundreds of thousands to nearly 45 million for the unsloth Qwen4 quantization. Open-weight models collectively represent the majority of trending entries, though proprietary-adjacent models like NVIDIA's Nemotron variants and Apple's FLiTo maintain niche but significant positions. Quantization-focused communities (ISTA-DASLab, unsloth, AtomicChat) are driving the most substantial download volumes, suggesting that accessibility and local inference capability are now primary trending metrics alongside raw model capability. The prevalence of image-text-to-text pipelines (18 of 30 models) indicates a market shift toward multimodal systems that bridge vision and language, while video generation (LTX-2.5, Minimax-h3) represents the fastest-growing secondary pipeline.

## Worth Exploring

1. **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — With 44.4M downloads and 4.8K likes, this quantization enables running Qwen4's 35B MoE model on consumer hardware, making it the most practically accessible trending model for developers wanting to experiment with current-generation multimodal capabilities without enterprise GPU budgets.

2. **[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — Leading all models with 17.3K likes and 3.7M downloads, this single-file diffusion model represents the current state-of-the-art in accessible video generation, supporting end-to-end text-to-video, image-to-video, and video-to-video workflows without complex pipeline configurations.

3. **[DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)** — Featuring 5.1K likes and 210K downloads, this model exemplifies the "flash" optimization trend balancing performance with efficiency, offering strong image-text-to-text capabilities with a research-friendly Apache 2.0 license that encourages experimentation and fine-tuning.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*