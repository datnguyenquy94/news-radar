# Hugging Face Trending Models Digest 2026-12-23

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-23 05:42 UTC

---

### Today's Highlights

The Hugging Face leaderboard for the week ending 2026-12-23 reveals a clear split between massive open-weight traffic and refined tooling. Qwen4-35B-A3B variants dominate download charts with tens of millions of pulls, reflecting the community's appetite for efficient MoE architectures. Meanwhile, specialized modalities like image-to-video and text-to-audio see steady engagement, and quantization formats (GGUF, GSQ-RCO) continue to drive accessibility for smaller deployments.

### Trending Models

🧠 **Language Models (LLMs, chat models, instruction-tuned)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,336 | 475,674 | A 35-billion-parameter MoE model leading the pack with over 475K downloads, praised for strong multimodal reasoning and instruction-following capabilities across 100+ languages. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,749 | 152,991 | The top-ranked full-size model with nearly 153K downloads, featuring a Flash attention variant that significantly accelerates inference for long-context tasks. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,641 | 41,164,875 | A quantized GGUF version of Qwen4 that has shattered download records, proving that quantized open-weight models can achieve mainstream adoption. |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 398 | 1,193,847 | A quantized release of the Muse-Glimmer architecture, gaining traction for its balance of performance and low VRAM requirements. |
| [Unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 475 | 2,649,940 | A quantized preview of the massive 95B parameter MoE model, demonstrating that even large Mixture-of-Experts models can be effectively compressed for consumer hardware. |

🎨 **Multimodal & Generation (image, video, audio, text-to-X)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,868 | 3,546,168 | The clear leader in video generation with over 3.5M downloads, offering state-of-the-art text-to-video and image-to-video capabilities in a single file format. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 5,596 | 1,044,155 | A Flux.1 model variant optimized for ComfyUI, reflecting the continued dominance of diffusion models in image editing and generation workflows. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,685 | 6,607,911 | A quantized Qwen4 variant using GSQ-RCO compression, trending for its efficiency in multimodal tasks while maintaining acceptable quality. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 885 | 68,196 | An innovative image-to-3D model leveraging Gaussian Splatting, attracting interest for rapid 3D content creation from single images. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,385 | 13,505 | A text-to-audio model specializing in music and song generation, seeing steady engagement from the creative AI community. |

🔧 **Specialized Models (code, math, medical, embeddings)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Pview-GGUF) | unsloth | 475 | 2,649,940 | See Language Models table. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 847 | 340,642 | A ternary quantized model designed for tool-use and conversational agents, notable for its tiny footprint and ability to run on 6GB consumer GPUs. |
| [Unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 755 | 2,018,639 | A popular quantized release of the Muse-Glimmer architecture, favored for its efficient inference and strong performance on image-text tasks. |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 835 | 2,160,199 | An uncensored quantized variant of Muse-Glimmer, trending for users seeking open-model alternatives without safety guardrails. |
| [Qwen/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 673 | 791,937 | A coding-distilled quantized Qwen4 model, gaining attention for its specific aptitude in programming tasks. |

📦 **Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,641 | 41,164,875 | See Language Models table. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,755 | 17,052,958 | A heavily downloaded uncensored quantized Qwen4, reflecting strong community demand for unfiltered open models. |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 258 | 38,854 | A niche but efficient quantized Muse-Glimmer release using GSQ-RCO compression techniques. |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 398 | 1,193,847 | See Specialized Models table. |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 755 | 2,018,639 | See Specialized Models table. |

### Ecosystem Signal

The 2026 Hugging Face landscape is characterized by a fierce quantization arms race. Qwen4 and Muse-Glimmer dominate the fine-tune and GGUF categories, with the unsloth organization alone accounting for over 41 million downloads of quantized models this week. This signals a maturing ecosystem where the primary bottleneck for AI adoption is no longer model capability but rather deployment accessibility. Open-weight models collectively outpace proprietary APIs in raw download volume, though the gap is narrowing as quantization makes smaller models viable for edge devices. Notably, the "Uncensored" tag persists as a high-engagement modifier, driving millions of downloads for variants like AtomicChat's Qwen4 release, suggesting a significant user segment prioritizes model freedom over built-in safety filters. Additionally, the migration from base models to quantized/ distilled versions is evident, with many top entries being community-maintained GGUF or GSQ-RCO offshoots of larger architectures.

### Worth Exploring

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — For anyone interested in video generation, this model is the current standard-bearer. With nearly 3.6 million downloads and a comprehensive feature set covering text-to-video, image-to-video, and video-to-video, it offers the most polished and accessible entry point into high-quality AI video creation today.

2. **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — A masterclass in quantization efficiency. It demonstrates that a 35B parameter MoE model can be compressed into a GGUF format that achieves tens of millions of downloads, making cutting-edge AI accessible on consumer hardware without sacrificing the multimodal capabilities that make Qwen4 notable.

3. **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)** — Essential for the ComfyUI ecosystem. As diffusion models remain the primary mode of AI image generation, this Flux.1 variant optimized for the popular ComfyUI workflow represents the cutting edge of open-source image editing and generation tooling.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*