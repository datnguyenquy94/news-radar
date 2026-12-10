# Hugging Face Trending Models Digest 2026-12-10

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-10 14:06 UTC

---

# Hugging Face Trending Models Digest (2026-12-10)

## Today's Highlights

The trending landscape is dominated by the release of Qwen4-35B-A3B and its variants, with the base model securing over 7,700 likes and spawning a vibrant ecosystem of quantized and specialized derivatives. Multimodal capabilities are surging, highlighted by Lightricks' LTX-2.5 achieving 15,000+ likes for image-to-video generation, while specialized models in medical imaging (Google MedGemma) and ASR (CohereLabs) demonstrate the platform's diversification beyond general-purpose LLMs. The quantization sector remains highly active, with multiple Qwen4-35B-A3B GGUF variants cracking the top 30, indicating strong community demand for locally runnable, efficient models.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 7,741 | 214,555 | The flagship Qwen4 MoE release dominating the leaderboard with 7,741 weekly likes, featuring image-text-to-text capabilities and a 35B parameter Mixture-of-Architecture design that sets new performance benchmarks. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,112 | 22,053,345 | The most downloaded model in the top 30 with over 22 million downloads, providing a GGUF-quantized version of Qwen4-35B-A3B that enables local inference with significant speed improvements. |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | OpenUncensored | 688 | 10,747 | An uncensored variant of Qwen4-35B-A3B attracting 688 likes, representing the growing community interest in unfiltered model variants while maintaining the base model's image-text capabilities. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,274 | 325,826 | An abliterated GGUF variant receiving 1,274 likes, demonstrating community-driven modifications to remove safety guardrails while converting to the efficient GGUF format. |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 728 | 15,019 | A state-of-the-art automatic speech recognition model with 728 likes, showcasing Cohere's expansion into audio processing with high-quality transcription capabilities. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,037 | 3,133,647 | The clear leader in media generation with 15,037 weekly likes, offering comprehensive video manipulation capabilities including image-to-video, text-to-video, and video-to-video transformation. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 874 | 156,790 | An FP8 quantization of the Qwen4-35B-A3B base model with 874 likes, providing a low-precision version that maintains quality while reducing memory footprint for deployment. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 785 | 9,906 | A specialized medical multimodal model with 785 likes, combining vision and language capabilities for healthcare applications and demonstrating Google's focus on domain-specific AI. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 1,056 | 24,835 | A document understanding model with 1,056 likes, specialized in converting documents to structured data and representing IBM's enterprise-focused AI offerings. |
| [Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage) | Cactus-Compute | 779 | 133,492 | An image-to-text and object detection model with 779 likes, featuring zero-shot object detection capabilities and serving as a versatile vision-language system. |

### 🔧 Specialized Models (code, math, medical, embeddings)

*No models in the top 30 fall under this category.*

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 1,359 | 2,238,683 | A specialized quantization model with 1,359 likes, employing GSQ and RCO mixed-precision techniques to optimize Qwen4-35B-A3B for resource-constrained environments. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,913 | 39,690 | A text-generation focused model with 2,913 likes, representing Amazon's venture into specialized LLM applications with conversational capabilities. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 794 | 1,325,352 | A Strata-optimized Qwen4-35B-A3B variant with 794 likes, showcasing community-driven optimization techniques for improved inference efficiency. |
| [ jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 549 | 3,040,247 | A basalt-tuned Qwen4-35B-A3B model with 549 likes, representing fine-tuning experiments on the base architecture for specific use cases. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 466 | 0 | A looped-transformer variant with 466 likes, experimenting with recurrent depth techniques to enhance model capabilities through iterative processing. |

## Ecosystem Signal

The Qwen4-35B-A3B family dominates the current Hugging Face ecosystem, accounting for seven of the top 30 trending models and demonstrating the powerful network effects of a single base model release. This MoE architecture has spawned an extraordinary variety of derivatives—from GGUF quantizations unsupported by the original release (unsloth's 22M+ downloads) to abliterated variants, Strata optimizations, and basalt fine-tunes, reflecting intense community engagement with model accessibility and customization. Quantization activity is particularly noteworthy, with GGUF format variants collectively representing significant download volumes, suggesting that the community prioritizes local, efficient inference over cloud-based solutions. Meanwhile, the success of Lightricks' LTX-2.5 (15,000+ likes) indicates a parallel trend toward multimodal generation capabilities, while specialized models in medical imaging and ASR demonstrate Hugging Face's expanding horizons beyond general-purpose language modeling. The presence of both open-weight models and quantized versions side-by-side highlights a maturing ecosystem where accessibility and performance optimization are equally valued alongside raw model capability.

## Worth Exploring

1. **Lightricks/LTX-2.5** — With 15,037 weekly likes and 3.1M+ downloads, this model represents the pinnacle of current image-to-video generation capabilities on Hugging Face. Its comprehensive suite of video manipulation features (image-to-video, text-to-video, video-to-video) makes it an essential study for anyone researching contemporary generative video models, and the high download count suggests it has found practical utility beyond mere curiosity.

2. **unsloth/Qwen4-35B-A3B-GGUF** — The 22+ million downloads on this GGUF-quantized Qwen4 variant make it the most actively consumed model in the current top 30, serving as a critical case study in how the community bridges the gap between cutting-edge MoE architectures and locally runnable formats. Despite the base model's licensing restrictions, the unsloth team's successful GGUF conversion demonstrates sophisticated technical competence and the community's prioritization of inference accessibility.

3. **Qwen/Qwen4-35B-A3B** — As the foundational model driving much of the current ecosystem activity, this release with 7,741 likes and 214K downloads warrants attention not just for its intrinsic capabilities as a 35B parameter MoE model, but as the catalyst for the diverse derivative works appearing throughout the leaderboard. Understanding its architecture and performance characteristics provides essential context for evaluating the numerous fine-tunes, quantizations, and specialized variants that have emerged in its wake.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*