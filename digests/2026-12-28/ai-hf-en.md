# Hugging Face Trending Models Digest 2026-12-28

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-28 05:51 UTC

---

# Hugging Face Trending Models Digest (2026-12-28)

## Today's Highlights
The Hugging Face leaderboard is currently dominated by Qwen4 and Muse-Glimmer families, while quantization variants (GGUF) continue to drive massive download volumes. Lightricks' LTX-2.5 leads the multimodal space with over 3.7M downloads, reflecting the surging demand for efficient video generation. Meanwhile, niche but significant growth is seen in specialized models like TinyASR and neutts-mini-1, highlighting diversification beyond pure text generation.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 12,006 | 567,520 | A MoE model pushing multimodal capabilities with image-text-to-text pipelines, trending due to its massive download count and integration of the latest Qwen4 architecture. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,959 | 46,486,217 | The most downloaded model overall this week, a GGUF-quantized version of Qwen4 that enables local inference, trending due to its accessibility and the unsloth optimization. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,147 | 535,811 | A ternary quantized model focusing on conversational tool-use, trending for its unique 6GB size efficiency and commitment to on-device AI. |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 1,238 | 22,136 | NVIDIA's cascading architecture model, trending for its text-generation pipeline and representation of continued enterprise LLM investment. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,206 | 83,905 | A large 30B parameter multimodal model, trending due to strong likes and downloads, bridging text and image understanding. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,631 | 3,776,294 | Leads the category with its image-to-video and text-to-video diffusion pipeline, trending due to its high download volume and status as a flagship video generation model. |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 1,091 | 3,765,139 | A quantized version of the Muse-Glimmer model, trending for making large multimodal models run locally via GGUF format. |
| [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 605 | 1,166,392 | A quantized variant utilizing GSQ and RCO techniques, trending for its mixed-precision approach to the popular Muse-Glimmer architecture. |
| [Zyphra/ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small) | Zyphra | 278 | 91,850 | An any-to-any model focusing on text-to-audio, trending for its compact size and versatility in audio generation tasks. |
| [neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 461 | 9,539 | A text-to-speech model focused on multilingual and on-device capabilities, trending for its speech and voice-cloning features. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,343 | 235,891 | A Flash iteration of DeepSeek V4.1, trending for its text and image-text generation capabilities and representation of the latest DeepSeek reasoning advances. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,987 | 52,407 | A massive mixture-of-experts model preview, trending due to its nano-95B scale and image-text-to-text pipeline. |
| [ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 363 | 2,319,254 | A quantized DeepSeek variant, trending for applying GSQ/RCO quantization to a major reasoning model. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,884 | 7,684,527 | A quantized Qwen4 variant, trending for making the latest Qwen architecture accessible via efficient quantization. |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 12,006 | 567,520 | (Also appears here as the base model for quantizations) A MoE model with image-text capabilities, trending as the foundation for many GGUF variants. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 308 | 528,057 | A quantized NemoChonk preview, trending for applying specialized quantization to a massive MoE model. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,151 | 19,971,665 | An uncensored GGUF release of Qwen4, trending for its massive downloads and the "uncensored" tag which drives community interest. |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,260 | 4,688,284 | An uncensored quantized multimodal model, trending for pushing the boundaries of open model customization. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 475 | 122,439 | A 4B parameter Nemotron model in GGUF format, trending for bringing NVIDIA's research to the local inference crowd. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) | nvidia | 328 | 7,023 | A BF16 version of the Dory2 model, trending for mixed-precision research and NVIDIA's ongoing lab releases. |

## Ecosystem Signal
The week's data reveals a strong consolidation around the Qwen4 and Muse-Glimmer families, with the "quantization layer" becoming the primary driver of download volume. Specifically, the unsloth/Qwen4-35B-A3B-GGUF model alone garnered nearly 46 million downloads, underscoring a definitive shift toward local, low-footprint inference. While proprietary models like those from NVIDIA and Telegram see steady, smaller engagement, the open-weight ecosystem is thriving on efficiency; the proliferation of GGUF and GSQ-RCO variants indicates that the community prioritizes runnable models over raw parameter counts. Furthermore, the emergence of "uncensored" fine-tunes, such as those from AtomicChat, suggests a growing niche interest in model customization and alignment research, alongside the mainstream push for multimodal capabilities in video and audio generation.

## Worth Exploring
*   **unsloth/Qwen4-35B-A3B-GGUF**: This model is the standout choice for anyone looking to run a state-of-the-art LLM locally. With nearly 46 million downloads, it represents the practical peak of current GGUF optimization, making cutting-edge MoE architecture accessible without enterprise-grade hardware.
*   **Lightricks/LTX-2.5**: For creators and developers interested in the next generation of media, this model is essential. It leads the multimodal space with a robust image-to-video and text-to-video pipeline, and its 3.7 million+ downloads signal a rapid adoption rate for AI-aided video production.
*   **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**: This is a prime example of the week's quantization trend. It provides a highly efficient, quantized path to the Qwen4 architecture, making it an ideal study case for how the community is adapting large MoE models for diverse hardware constraints.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*