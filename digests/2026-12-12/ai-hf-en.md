# Hugging Face Trending Models Digest 2026-12-12

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-12 14:31 UTC

---

# Hugging Face Trending Models Digest (2026-12-12)

## Today's Highlights

The trending landscape is dominated by the Qwen4-35B-A3B family, with multiple quantization variants and fine-tunes occupying the upper echelons of the likes leaderboard. Multimodal capabilities are expanding rapidly, highlighted by Lightricks' LTX-2.5 setting new records for video generation likes. Meanwhile, specialized models in medicine (MedGemma) and efficient inference (GGUF-quantized Qwen variants) demonstrate a clear industry shift toward deployment-optimized and domain-specific AI.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 8,767 | 269,386 | The flagship Qwen4 MoE release, leading all models with massive weekly likes; a 35B parameter Mixture-of-Experts model supporting image-text-to-text pipelines. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,526 | 26,277,564 | The most downloaded Qwen4 variant, leveraging the unsloth optimization stack for GGUF quantization; balances accessibility with the strong capabilities of the base Qwen4-A3B. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 923 | 1,617,272 | A community fine-tuned version of Qwen4-35B-A3B focused on efficient inference; gaining traction for its Strata framework compatibility and MoE architecture. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,539 | 410,785 | An "abliterated" uncensored GGUF port of Qwen4-35B-A3B, reflecting ongoing community demand for unrestricted model variants and local deployment flexibility. |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 896 | 23,495 | A strong automatic-speech-recognition model from CohereLabs, trending for its high-quality transcriptions and integration of the latest cohere_asr_v2 architecture. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,304 | 3,191,351 | The clear leader in video generation this week, setting a new record for likes on image-to-video and text-to-video models; features advanced text-to-video and video-to-video capabilities. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 989 | 186,128 | An FP8 quantized version of the Qwen4-35B-A3B flagship, offering a balance between speed and precision; trending as a deployment-optimized pathway for the MoE model. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,184 | 38,963 | A transformer-based model for SVG generation and vector graphics, notable for its "Unlimited" branding and integration of deepseek_vl_v2 features for text-to-SVG conversion. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 337 | 1,251 | A text-to-audio and music generation model trending for its high-fidelity song generation capabilities within a very small download footprint. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 391 | 12,992 | An audio-to-audio and text-to-audio model from Google Magenta, gaining attention for its real-time processing abilities and TFLite optimization for edge deployment. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 772 | 12,582 | A specialized medical multimodal model (Gemma4-based) designed for any-to-any tasks involving medical imaging and text; trending for its niche but high-impact application in healthcare AI. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 1,280 | 42,273 | A MoE-focused text generation model that competes with larger models on efficiency; trending for its strong performance-to-size ratio and minicpm optimization. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,292 | 451,582 | A conversational image-text-to-text model that has rapidly gained community favor; trending for its "inkling2_loop" architecture and strong performance in multimodal dialogue. |
| [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B) | weightspacelabs | 369 | 2,468 | A compact foundation model and embedding space; trending within specialized circles for its unique parameter initialization and model-embedding focus. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 1,865 | 3,618,347 | A highly optimized GGUF quantization using GSQ and RCO techniques; trending for pushing the boundaries of quantized MoE performance and local inference efficiency. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,188 | 8,804,525 | An uncensored GGUF port that has garnered significant attention and downloads; representing a major trend in the "uncensored" and "abliterated" model sub-community. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 545 | 0 | An experimental recurrent-depth "looped" transformer variant of Qwen4; trending for its innovative architecture research and theoretical depth, despite zero downloads. |
| [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 688 | 3,620,596 | A basalt-inspired finetune of Qwen4-35B-A3B, trending for its specific fine-tuning direction and strong download numbers indicating active community experimentation. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 239 | 829 | A Swift (QLoRA-style) fine-tuned version of Qwen4-35B-A3B, trending as a lightweight adapter for rapid customization and instruction following. |

## Ecosystem Signal

The 2026-12-12 trending data reveals a matured Hugging Face ecosystem where **Qwen4-35B-A3B** serves as the central reference point, spawning a vast ecosystem of quantized ports, fine-tunes, and architectural variants. A dominant trend is the shift toward **deployment optimization**: the top downloaded models are overwhelmingly GGUF or GGUF-adjacent (ISTA-DASLab, unsloth, AtomicChat), indicating that researchers and developers prioritize local, low-VRAM inference over raw parameter count. This is complemented by a surge in **"abliterated" and uncensored variants** (SC117, orcarouter, AtomicChat), reflecting ongoing community tensions around model safety and openness.

Furthermore, **multimodality is becoming a standard expectation** rather than a differentiator; models like Lightricks' LTX-2.5 and Baidu's Unlimited-SVG are trending not just for their primary modality but for their versatility in cross-domain tasks (video editing, SVG generation). While proprietary models continue to set benchmarks, the open-weight dominance in the top 30—particularly in the LLM and quantization categories—signals a sustained momentum for accessible, customizable AI, with the MoE architecture of Qwen4 acting as the primary catalyst for both capability scaling and efficiency experimentation.

## Worth Exploring

1.  **Lightricks/LTX-2.5**: Worth studying for anyone interested in the current state-of-the-art for AI video generation. Its 15,308 likes and 3.1M downloads indicate it is the most popular video model on the hub this week, and its support for text-to-video and video-to-video makes it a versatile tool for content creation and research into temporal consistency.
2.  **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**: A critical model for practitioners looking to run large MoE models on consumer hardware. It demonstrates that the Qwen4 MoE architecture can be effectively quantized using GSQ/RCO without catastrophic loss of quality, making it a prime case study for efficient LLM deployment.
3.  **google/medgemma-2-E4B-it**: Worth exploring for its niche applicability in medical AI. As one of the few trending models focusing on the "any-to-any" medical domain with Gemini-style multimodal capabilities, it represents the growing specialization of open models for high-stakes professional sectors.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*