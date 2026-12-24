# Hugging Face Trending Models Digest 2026-12-24

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-24 05:45 UTC

---

# Hugging Face Trending Models Digest — 2026-12-24

## Today's Highlights

The trending leaderboard is dominated by massive MoE (Mixture-of-Experts) architectures and highly optimized quantization packages. **Qwen4-35B-A3B** leads with over 11,500 likes and half a million downloads, cementing Qwen's position as the open-weight performance leader. Concurrently, the **Muse-Glimmer-1.5-30B** family continues its viral spread across multiple quantization formats (GGUF, NVFP4, GSQ-RCO), reflecting a strong community demand for portable, low-bit LLM deployment. In the generative media space, **Lightricks/LTX-2.5** remains a top performer with 17,000 likes, signaling sustained momentum in efficient single-file diffusion for image-to-video tasks. Meanwhile, MistralAI's **NemoChonk** series demonstrates the growing appetite for hybrid multimodal models, with the Nano-95B-A7B-Preview surpassing 2,500 likes despite its extreme parameter count.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,509 | 496,288 | A flagship Mixture-of-Experts model delivering strong reasoning and multilingual capabilities; trending due to its massive download count and apache-2.0 license enabling commercial use. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,889 | 175,509 | A high-throughput text-generation model optimized for speed; trending for its balance of performance and efficiency, reflected in its "Flash" moniker and high download-to-like ratio. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,876 | 17,709,500 | An uncensored, quantized variant of Qwen4 that has seen explosive adoption; trending primarily due to its 17.7M downloads, highlighting community appetite for unrestricted, locally run models. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,720 | 42,293,579 | The most downloaded quantized model on the list; trending due to the unsloth optimization stack which drastically reduces VRAM usage while maintaining quality. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,689 | 45,627 | An instruction-tuned model architecture; trending for its consistent appearance across multiple quantization and format categories, indicating a strong base model community. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,020 | 3,635,176 | A state-of-the-art single-file diffusion model for image and video generation; trending due to its exceptional like count and 3.6M downloads, praised for low VRAM requirements and high fidelity. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,569 | 34,632 | A hybrid image-text-to-text MoE preview; trending for its unique "Nano-95B" scaling strategy and multilingual support (en/fr), appealing to researchers exploring extreme parameter scaling. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 965 | 75,403 | An image-to-3D generation model; trending for representing Apple's continued investment in generative 3D content creation using Gaussian Splatting. |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 458 | 1,389,125 | A quantized variant of the Muse-Glimmer model; trending for its high download count (1.3M) within the GGUF format, making the model viable for consumer-grade hardware. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,434 | 14,596 | A text-to-audio and music generation model; trending for its specialized audio capabilities and the "Flash" suffix denoting a streamlined inference pipeline. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 3,840 | 28,114 | A 3D human mesh recovery model based on SAM and DINOv3; trending for its utility in computer vision pipelines for pose estimation and mesh reconstruction. |
| [google/embeddinggemma-biomed](https://huggingface.co/google/embeddinggemma-biomed) | google | 371 | 2,017 | A biomedical text embedding model; trending for its niche applicability in medical NLP and feature extraction tasks. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,737 | 6,850,627 | A highly quantized version of Qwen4 using GSQ and RCO schemes; trending for pushing the boundaries of low-bit inference, with nearly 7M downloads indicating strong community interest in efficient deployment. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 902 | 386,094 | A ternary-quantized conversational model; trending for its unique "loyal" architecture and ability to run on 6GB of VRAM, appealing to edge device users. |
| [meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) | meta-models | 337 | 22,615 | A NVFP4 quantized variant; trending as an example of modelopt-driven quantization becoming more prevalent in the ecosystem. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 537 | 2,878,471 | A quantized version of the massive MistralAI preview model; trending due to unsloth's optimization, making a 95B parameter model accessible via GGUF format. |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 847 | 2,408,280 | A community GGUF port; trending for its massive 2.4M downloads, demonstrating the unsloth team's ability to quantize popular models rapidly. |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 960 | 2,794,246 | An uncensored GGUF release; trending for its 2.7M downloads, reflecting the persistent demand for unfiltered, quantized language models. |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 358 | 304,744 | A specialized GSQ-RCO quantized model; trending for its technical focus on mixed-precision quantization research. |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 458 | 1,389,125 | The base GGUF port of the Muse model; trending as the foundational quantized version from which community variants like AtomicChat and ISTA-DASLab derive. |

## Ecosystem Signal

The 2026 trending data reveals a matured Hugging Face ecosystem where **open-weight dominance** is absolute, with every top model offering some form of quantized or fine-tuned derivative. **Qwen** and **Muse-Glimmer** families are the clear beneficiaries of this trend, collectively accounting for the majority of high download counts, driven largely by the **unsloth** and **GGUF** communities' efforts to lower the barrier to entry. Quantization activity is no longer a niche; models like Qwen4-35B-A3B and Muse-Glimmer-1.5-30B are being distributed in GGUF, GSQ-RCO, and NVFP4 formats simultaneously, indicating a shift toward "format-agnostic" model release strategies. Furthermore, the continued rise of **Mixture-of-Experts (MoE)** architectures—exemplified by the NemoChonk and DeepSeek entries—suggests that the community is prioritizing parameter-efficient scaling over monolithic dense models, a trend likely accelerated by hardware constraints and the need for cost-effective inference.

## Worth Exploring

1.  **Qwen/Qwen4-35B-A3B**: This model is essential studying for anyone tracking the state of open-weight LLMs. With nearly 500,000 downloads and 11,500 likes, it represents the current peak of MoE performance and multilingual capability. Studying its architecture and the unsloth-quantized variants provides a blueprint for how large-scale models are being made production-ready in 2026.
2.  **Lightricks/LTX-2.5**: For practitioners in generative media, this is the standout model of the week. Its 17,000 likes and 3.6 million downloads indicate it has become the de facto standard for efficient, single-file diffusion. It is worth exploring for its low VRAM footprint and high-fidelity image-to-video capabilities, which challenge the resource demands of traditional pipelines.
3.  **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF**: This model is a critical case study in the "uncensored" movement within the Hugging Face community. Despite being a quantized derivative, it has amassed 17.7 million downloads, proving that there is a massive, active user base prioritizing local, unrestricted AI capabilities over safety-tuned alternatives.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*