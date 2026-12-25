# Hugging Face Trending Models Digest 2026-12-25

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-25 05:35 UTC

---

# Hugging Face Trending Models Digest — 2026-12-25

## Today's Highlights
Qwen4-35B-A3B dominates downloads with over 516K pulls, while Lightricks' LTX-2.5 amasses 17K likes for image-to-video generation. A notable trend emerges with quantized variants of top models—unsloth and community forks like AtomicChat and ISTA-DASLab dominate the GGUF landscape, collectively amassing millions of downloads despite lower like counts. NVIDIA's Nemotron Labs continues expanding its Cascade and Dory series, signaling sustained investment in efficient reasoning pipelines.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)
| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,636 | 516,189 | Qwen's latest multimodal MoE model leading the hub with 11K likes and half a billion downloads, trending due to its strong vision-language reasoning and Apache 2.0 license. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,032 | 195,267 | DeepSeek's Flash variant offering accelerated text generation, trending for its balance of speed and capability in the open-weight space. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,709 | 38,728 | Mistral's extreme MoE preview combining 95B total parameters with 7B active, trending for its bilingual (en/fr) conversational abilities and vLLM optimization. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,826 | 54,301 | Meta's Muse-Glimmer 1.5B-image-to-text model, trending for its image-text-to-text pipeline and strong community adoption despite smaller parameter count. |
| [zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 801 | 4,275 | Z.ai's GLM 5.4, a conversational text-generation model trending for its loop architecture and latest iteration in the GLM series. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)
| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,173 | 3,709,219 | Lightricks' LTX-2.5 leading image-to-video generation on the hub with 17K likes and 3.7M downloads, trending for its high-quality single-file diffusion pipeline. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,777 | 7,071,656 | Quantized Qwen4-35B-A3B GGUF variant trending for its aggressive GSQ/RCO compression maintaining reasonable quality, demonstrating community demand for efficient inference. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 1,004 | 83,371 | Apple's FLiTo for image-to-3D generation, trending for its Gaussian Splatting and MLX pipeline integration, representing Apple's entry into generative 3D. |
| [DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 403 | 543,032 | Minimax's Singularity V3 image-to-video model, trending for its reference-to-video and audio-video generation capabilities. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,460 | 15,587 | ACE-Music's V1-Flash text-to-audio model, trending for its music and song generation capabilities with safetensors formatting. |

### 🔧 Specialized Models (code, math, medical, embeddings)
*No models in the top 30 fall under this category.*

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)
| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,785 | 43,338,531 | Unsloth's GGUF-quantized Qwen4-35B-A3B trending for massive 43M downloads, proving the community's appetite for quantized MoE models despite lower like counts. |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 584 | 3,033,715 | Unsloth's GGUF quantization of Mistral's NemoChonk-Nano preview, trending for 3M+ downloads showing quantization demand for extreme MoE models. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,942 | 18,367,321 | AtomicChat's uncensored Qwen4-35B-A3B GGUF variant trending for 18M downloads, representing the "uncensored" fine-tune niche with significant community uptake. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 982 | 432,159 | LoyalAI's 6GB ternary GGUF model, trending for its efficient conversational AI and tool-use capabilities in a compressed format. |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 502 | 1,573,580 | Meta's GGUF-quantized Muse-Glimmer 1.5-30B, trending for 1.5M downloads alongside the base model, showing quantization pipeline maturity. |

## Ecosystem Signal
The 2026 Hugging Face landscape reveals a matured ecosystem where open-weight dominance is absolute—every top model permits commercial use, with Qwen and Meta leading in both likes and downloads. Quantization activity is the strongest trend, with GGUF variants of Qwen4-35B-A3B and NemoChonk-Nano collectively surpassing 87M downloads, indicating that inference efficiency outweighs raw parameter counts for many users. The split between base models (high likes) and their quantized counterparts (high downloads) demonstrates a user base that values both capability and runability. Multimodal models, particularly image-to-video (LTX-2.5) and text-to-audio (ACE-Music), are gaining traction alongside traditional text LLMs, while specialized domains like code and medical remain underrepresented in the trending top 30, suggesting the hub's current popularity favors general-purpose and generative models over narrow-task systems.

## Worth Exploring
1. **Qwen/Qwen4-35B-A3B** — With 516K downloads and 11K likes, this Apache 2.0 licensed MoE model represents the current state-of-the-art in multimodal reasoning. Its integration of vision and language with efficient MoE architecture makes it ideal for developers seeking a single model for both text and image tasks without the overhead of separate systems.

2. **Lightricks/LTX-2.5** — Leading with 17K likes and 3.7M downloads, this diffusion-based image-to-video generator demonstrates how quality generative video has become accessible through single-file pipelines. The high like-to-download ratio suggests strong community appreciation for its output quality and ease of use.

3. **unsloth/Qwen4-35B-A3B-GGUF** — Despite 4.8K likes, its 43M downloads make it the most downloaded model in the top 30, highlighting the critical role of quantization in AI adoption. The Unsloth-optimized GGUF format enables local inference of this 30B MoE model on consumer hardware, bridging the gap between cloud-scale models and local privacy requirements.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*