# Hugging Face Trending Models Digest 2026-12-20

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-20 04:38 UTC

---

# Hugging Face Trending Models Digest (2026-12-20)

## Today's Highlights

The trending leaderboard is currently dominated by the newly released **Qwen4-35B-A3B** family, with the base model and multiple quantization variants sweeping the top ranks. Notably, unsloth's GGUF distributions of Qwen4 and DeepSeek-V4.1-Flash have amassed millions of downloads, underscoring a massive shift toward locally runnable, memory-efficient models. In the generative media space, **Lightricks/LTX-2.5** leads image-to-video models with over 16k likes, while **ACE-Music/ACE-Music-V1-Flash** showcases the growing capability of open music generation. The ecosystem also sees continued momentum for uncensored and specialized fine-tunes, with several "abliterated" and "uncensored" variants cracking the top 30.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,770 | 423,983 | A Mixture-of-Experts model leading the current trend, notable for its massive 423k+ downloads and state-of-the-art image-text-to-text capabilities. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,411 | 37,639,329 | The most downloaded model on the board, leveraging the GGUF format to enable massive parameter counts on consumer hardware. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,387 | 15,230,957 | A highly popular uncensored variant of Qwen4, trending due to its restrictive removal and high download count of 15M+. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 1,799 | 15,516 | A massive 95B parameter MoE model preview, trending for its conversational abilities and multilingual support (en, fr). |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 506 | 1,469,690 | A GGUF-quantized version of the highly liked DeepSeek-V4.1-Flash, bridging the gap between top-tier performance and local execution. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,380 | 3,407,951 | The top image-to-video model, leading the diffusion trend with over 3.4M downloads and 16k likes. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,228 | 10,868 | A specialized model for music and song generation, trending for its ability to produce high-fidelity audio from text prompts. |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 411 | 1,856 | A real-time voice agent model optimized for low-latency audio-text interactions, notable for its "realtime" pipeline tag. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,411 | 10,028 | A leading text-to-image and image-editing model, trending for its latest diffusion architecture and ComfyUI integration. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 552 | 0 | An experimental image-to-3D model utilizing Gaussian Splatting, trending for bridging 2D inputs and 3D outputs. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 541 | 468,812 | A coding-distilled variant of Qwen4, trending for its focus on software development and Fable-5 integration. |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 671 | 4,604 | A small but capable model for robotics and GUI agents, trending for its "computer use" and "browser use" capabilities. |
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | naklecha | 326 | 4,601 | A text-to-speech model utilizing the MLX framework, trending for its high-quality speech synthesis on Apple silicon. |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 288 | 480,233 | A quantized version of the massive NemoChonk model, making a 95B parameter MoE accessible via GGUF. |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 578 | 4,414 | A Qwen4-MoE based model tagged with "clef," likely representing a specialized or research-focused variant. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 352 | 134,024 | A GGUF quantization of the Muse-Glimmer model, trending for making a 30B parameter conversational model lightweight. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,515 | 6,040,017 | A highly quantized Qwen4 variant using GSQ and RCO techniques, trending for its mixed-precision efficiency. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 666 | 6,925 | An uncensored fine-tune of DeepSeek-V4.1, trending for providing an unrestricted alternative to the base model. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,584 | 8,787,759 | An "abliterated" (uncensored) Qwen4 model, trending for its massive 8.7M downloads and focus on removing safety guardrails. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 576 | 219,511 | A ternary quantized model designed for conversational tool-use, trending for its unique 6GB memory footprint. |

## Ecosystem Signal

The 2026 trending data reveals a definitive consolidation around the **Qwen4-MoE** architecture, which occupies the majority of the top spots for both base models and quantized variants. A clear trend is the "quantization gold rush," with the unsloth and GGUF ecosystems collectively driving the most downloads on the platform, making high-end LLMs viable on consumer GPUs. There is a significant divergence between "likes" (community enthusiasm/visibility) and "downloads" (practical utility), with quantized models like `unsloth/Qwen4-35B-A3B-GGUF` achieving tens of millions of downloads despite moderate like counts, prioritizing function over fashion. Furthermore, the "uncensored" and "abliterated" tag has become a major driver of traction, with several models cracking the top 30 solely due to their unrestricted nature, indicating a persistent demand for open, boundary-pushing AI despite platform policy shifts. Lastly, the media verticals (video and audio) are gaining traction, with Lightricks and Fishaudio representing the leading edge of open generative media.

## Worth Exploring

1.  **`unsloth/Qwen4-35B-A3B-GGUF`**: This model is the standout choice for anyone looking to run a state-of-the-art LLM locally. With nearly 38 million downloads, it represents the pinnacle of the current GGUF optimization wave, allowing the Qwen4 MoE architecture to run on hardware that would normally be insufficient for its size. It is the most practical entry point to the Qwen4 ecosystem.
2.  **`Lightricks/LTX-2.5`**: For researchers or creators in the generative video space, this is the definitive model to study. It not only leads in likes (16k) but also in absolute download volume (3.4M), signaling a mature and widely adopted diffusion pipeline for image-to-video tasks that outperforms many proprietary alternatives.
3.  **`SC117/Qwen4-35B-A3B-abliterated-UD-GGUF`**: This model is essential for understanding the current "alignment wars" on Hugging Face. With almost 8.8 million downloads, it exemplifies the high demand for uncensored models. Studying this file provides insight into the community's methods for quantization (UD) and the cultural push toward removing safety constraints from top-tier open models.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*