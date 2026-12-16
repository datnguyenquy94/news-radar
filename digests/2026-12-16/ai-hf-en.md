# Hugging Face Trending Models Digest 2026-12-16

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-16 11:36 UTC

---

# Hugging Face Trending Models Digest — 2026-12-16

## Today's Highlights

The trending leaderboard is currently dominated by Qwen4-35B-A3B variants, which occupy 6 of the top 10 spots by likes, reflecting a strong week for MoE architectures and quantization tooling. New entrants include DeepSeek-V4.1-Flash-1214, which continues to gain traction with its flash-optimized pipeline, and Ideogram 4.6-dev, pushing the frontier of image-to-image editing. In the audio space, LTX-2.5 maintains significant momentum in video generation, while FishAudio's realtime1-mini-thinker signals growing interest in lightweight voice agents. The week also saw notable activity in uncensored and quantized variants of flagship models, indicating a maturing ecosystem around efficient deployment.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,039 | 331,870 | A 35B parameter MoE model leading the weekly chart with over 331K downloads, trending due to its strong multimodal capabilities and Apache 2.0 license enabling broad commercial adoption. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,073 | 31,858,394 | The most downloaded model this week, leveraging the unsloth optimization stack to make a 35B MoE model highly accessible via GGUF format, trending for its extraordinary download velocity. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,925 | 12,116,254 | An uncensored, quantized variant of Qwen4 that has rapidly gained community trust, trending for providing unfiltered output while maintaining the base model's reasoning abilities. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 1,157 | 2,022,576 | A specialized Strata-engine optimized version gaining attention for efficient inference, trending as a go-to for MoE users seeking reduced memory footprints. |
| [openbmb/UltraHouse-1](https://huggingface.co/openbmb/UltraHouse-1) | openbmb | 742 | 14,230 | An instruction-tuned model for household task planning, trending for its niche but growing applicability in robotics and domestic AI assistants. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,858 | 3,327,061 | The week's highest-liked model, a versatile diffusion model for image-to-video and text-to-video generation, trending for its state-of-the-art motion consistency and single-file ease of use. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,248 | 7,989 | A new diffusion model leading the image-to-image editing pack, trending for significant improvements in text rendering and layout control within generated images. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 915 | 6,745 | A text-to-audio and song-generation model gaining traction for producing high-fidelity music from lyrical prompts, trending as a creative tool for musicians and content creators. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 601 | 19,452 | An audio-to-audio and text-to-audio model from Google Magenta, trending for its real-time processing capabilities and low-latency audio transformations. |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 229 | 638 | A lightweight realtime voice-agent model, trending for its efficiency in on-device voice interaction and multimodal audio-text processing. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,524 | 499,565 | A conversational MoE model trending for its strong instruction-following and loop-based reasoning, positioning it as a versatile chat assistant. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,348 | 6,740,275 | An "abliterated," uncensored quantized variant of Qwen4, trending for users seeking maximum output freedom from the base model. |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 560 | 6,670 | A Turkish-language 9B base model, trending for its cultural and linguistic focus in the open-weight LLM space. |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,117 | 33,259 | An automatic speech recognition model, trending for its improved accuracy and robustness in diverse acoustic environments. |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 508 | 44,496 | A brain-decoding model for EEG/fMRI data, trending for its research utility in neuroimaging and cognitive science applications. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 426 | 1,966 | An uncensored, community-maintained variant of the DeepSeek-V4.1-Flash model, trending for providing unfiltered reasoning capabilities. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,348 | 6,740,275 | Listed here again for its extreme quantization and uncensored nature, trending as a primary resource for local, private LLM deployment. |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 377 | 20,800 | A quantized, uncensored DeepSeek variant using GSQ and RCO techniques, trending for balancing privacy with performance on consumer hardware. |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 422 | 107,592 | A quantization showcase aiming for a compact 10.6GB footprint, trending for demonstrating aggressive yet effective model compression. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,310 | 4,766,974 | A research-grade quantized version utilizing GSQ and RCO, trending for pushing the boundaries of MoE quantization fidelity. |

## Ecosystem Signal

This week's trending data reveals a pronounced momentum for Qwen4 MoE architectures, particularly the 35B A3B configuration, which dominates both likes and downloads charts. The unsloth-optimized GGUF quantized version stands out as the most-downloaded model overall, underscoring a industry shift toward efficient, local inference frameworks that bypass traditional PyTorch dependencies. There is a clear and growing trend toward "uncensored" and "abliterated" variants of top-tier models, reflecting user demand for unrestricted local AI experiences alongside the technical advancement of quantization techniques like GSQ and RCO that enable larger models to run on consumer hardware. While Qwen4 leads the pack, the presence of DeepSeek-V4.1-Flash variants and Ideogram 4.6 indicates a healthy diversification, with strong activity in multimodal generation and specialized fine-tunes for specific domains like audio and brain-decoding.

## Worth Exploring

1.  **Lightricks/LTX-2.5**: Worth studying for anyone interested in the current state-of-the-art for video generation. Its 15K+ likes and 3.3M downloads signal it is the community favorite for image-to-video and text-to-video tasks, offering a rare combination of high quality and single-file accessibility.
2.  **unsloth/Qwen4-35B-A3B-GGUF**: This model is essential for practitioners looking to deploy large-scale MoE models locally. It demonstrates how optimization layers can transform a 35B parameter model into a downloadable, runnable asset with 31M+ downloads, serving as a benchmark for future quantization efficiency.
3.  **thinkingmachines/Inkling-2-Mini**: A strong contender for those seeking a capable, conversational MoE model that doesn't require the overhead of the largest architectures. Its 4.5K likes and half-million downloads indicate it strikes a balance between capability and accessibility, making it ideal for chatbot experimentation.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*