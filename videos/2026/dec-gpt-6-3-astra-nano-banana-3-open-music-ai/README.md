# 🚀 AI Weekly News – December 12, 2026
**OpenAI’s GPT-6.3 Astra, Nano Banana 3 & #1 Open Music AI — HUGE AI NEWS**

📅 Published: December 12, 2026  
🎥 Watch the full video here:  
[![Watch on YouTube](https://img.youtube.com/vi/Qe_IFBl0XVA/0.jpg)](https://youtu.be/Qe_IFBl0XVA)

---

## 🔥 Overview
Frontier flagships, native 8K layer editing, and local consumer-GPU audio and video breakthroughs take center stage this week. OpenAI released **GPT-6.3 Astra**, bringing native audio and video token perception, **Persistent Mode** (up to 24-hour background execution loops in Codex), 3× usage limits, and 25% faster API speeds ($8/M input, $40/M output). Google countered with **Gemini 4 Live** (0.39s first-audio latency, proactive video, 2,000+ preset voices) alongside **Gemini 4 Live Translate** across 70+ languages, and **Nano Banana 3**, introducing native 1K–8K image editing, RGBA transparency, 3–6 layer splitting, and layered SVG export.

In the open-source ecosystem, Ideogram dropped **Ideogram 4.6 Dev** (9.3B open-weights editor running in 24 GB VRAM), ACE Music unleashed **ACE-Music-V1-Flash** (up to 10-minute 48 kHz songs on 8 GB VRAM), AllenAI open-sourced **Molmo 3** (3D spatial VLMs) and **OLMicro**, NVIDIA dropped **SANA-Video 2.5** and **Mesh to Remember (M2R)**, Shengshu released **Vidu S3**, and researchers shipped advances spanning **BEN3**, **Unlimited-SVG**, **Amazon Ergo-1.0**, **Haru-122B**, **HoloSomaTracker**, and **LightNav-0.5**.

Here’s the complete technical breakdown with verified source links and timestamps 👇

---

## 🧠 Frontier Flagships, Agentic Coding & Open Foundation Models
- **GPT-6.3 Astra (OpenAI)**: OpenAI’s updated flagship foundation model succeeding GPT-6.2 Astra. Introduces **native audio and video token processing** (capturing speech tone, ambient audio, and subtle visual motion without intermediate transcripts) and **Persistent Mode** for autonomous background execution loops up to 24 hours in Codex. Delivers 3× usage limits in ChatGPT/Codex and 25% faster API throughput at **$8/M input, $40/M output**.
- **Amazon Ergo-1.0 (Amazon FMR)**: A **1.1-trillion-parameter MoE** (~55B active per token) open-weights coding and agentic reasoning model trained for software engineering, issue triage, and multi-step tool execution. Reaches **400 output tokens/sec** on Amazon Bedrock (up to **2,200 tok/s** in Turbo preview on Trainium) at $1/M input and $3/M output, with open weights released for self-hosting.
- **Molmo 3 (AllenAI)**: A fully open-source (**Apache 2.0**) family of vision-language models (**4B and 8B** built on Qwen3 + SigLIP 2) engineered for 3D perception, metric depth estimation, surface orientation, 3D bounding boxes, multi-view point tracking, and embodied affordance pointing (*DoPoints*).
- **OLMicro (AllenAI)**: A fully transparent suite of five small-scale hybrid base language models (**275M to 2.7B parameters**) combining 80% recurrent Gated DeltaNet layers with 20% full attention (no positional encodings), released alongside training code and every intermediate training checkpoint for scaling science.
- **VisionPsy2 / VisionSight 2 (Tether AI Research / QVAC)**: Sub-1B parameter on-device VLMs (**850M** and **490M** parameters) built on Qwen3.5-0.8B with progressive geometric pruning and GGUF quantizations for low-latency mobile and edge execution via `llama.cpp` and QVAC SDK.
- 📖 [Introducing GPT-6.3 Astra (OpenAI)](https://openai.com/index/introducing-gpt-6-3-astra/)
- 📖 [Amazon Ergo Announcement](https://www.aboutamazon.com/amazon-ergo)
- 📖 [Molmo 3 Announcement (AllenAI)](https://allenai.org/blog/molmo3)
- 🐙 [OLMicro on GitHub](https://github.com/allenai/olmicro)
- 🤗 [VisionPsy2 / VisionSight 2 Blog (Hugging Face)](https://huggingface.co/blog/qvac/visionpsy2-blog)

---

## 🎙️ Real-Time Voice, Full-Duplex Speech, Transcription & Music AI
- **Gemini 4 Live & Live Translate (Google)**: Real-time conversational audio-video model achieving **~0.39s first-audio latency**, configurable on-the-fly thinking, proactive video feeds, and **2,000+ preset voices**. Accompanied by **Gemini 4 Live Translate** for instant speech-to-speech interpretation across **70+ languages** with real-time speaker voice replication.
- **ACE-Music-V1-Flash (ACE Music)**: #1 open-source text-to-song model combining a looped Qwen3.5-2B transformer structure with a Diffusion Transformer (DiT). Generates up to **10 minutes of 48 kHz stereo audio** across 30 languages with vocals or instrumentals—running on **~8 GB VRAM** across NVIDIA, AMD, and Apple Silicon MLX (first audio in ~4s on an RTX 5090).
- **Haru-122B-A10B-Preview (higurashi-ai)**: An **Apache 2.0** open-weight full-duplex speech-to-speech dialogue model continually pretrained from Qwen3.5-122B-A10B (**122B total / 10B active**) on ~40M hours of audio. Processes simultaneous listening, speaking, interruptions, and voice cloning across 9 languages at ~7.5 Hz frame rates.
- **VelvetVoice (Yatharth Sharma)**: Ultra-lightweight 1-step flow-matching TTS engine running **60×–600× real-time on GPU** and **2×–20× on CPU** using 250 MB–2.5 GB RAM. Features zero-shot `.wav` voice cloning, natural-language style prompts, and neural text normalization.
- **MAI-Transcribe-2.5 (Microsoft AI)**: High-throughput multilingual speech-to-text model covering **65 languages** with code-switching, transcribing **1 hour of audio in under 6 seconds** (2× faster than v2) alongside multi-party speaker diarization and support for up to **10,000 custom bias keywords**.
- 📖 [Gemini 4 Live & Live Translate (Google)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
- 🐙 [ACE-Music-V1-Flash on GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash)
- 🤗 [Haru-122B-A10B-Preview on Hugging Face](https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview)
- 🐙 [VelvetVoice on GitHub](https://github.com/ysharma3501/VelvetVoice)
- 📖 [Microsoft MAI-Transcribe-2.5](https://microsoft.ai/news/mai-transcribe-2-5/)

---

## 🎨 Image Generation, Layer Splitting, Matting & Vector Graphics
- **Nano Banana 3 (Google)**: Google’s flagship image generation and editing model (`gemini-nano-banana-3`) scaling across **1K, 2K, 4K, and native 8K resolutions**. Introduces surgical object editing, native **RGBA transparent backgrounds**, **3–6 raster layer decomposition**, **layered SVG generation** with live text groups, and dense pixel-aligned depth/normal/instance maps.
- **Ideogram 4.6 Dev (Ideogram)**: A **9.3B-parameter** open-weights flow-matching Transformer image generator and multi-turn editor paired with Qwen-VL text encoding and ComfyUI support. Delivers crisp typography and consistent multi-turn edits locally on **24 GB VRAM** GPUs.
- **BEN3 - Background Erase Network 3 (Prama LLC)**: Compact **167M-parameter** foreground segmentation and video matting model pairing a DINOv3 visual encoder with a multi-hypothesis fusion architecture (~208 ms on an RTX 3090 under FP16). Open weights released under the **MIT license** for image and VP9 alpha video extraction.
- **Unlimited-SVG (Baidu ERNIE Team)**: Open-source (**MIT license**) MoE vision-to-vector model (~0.5B active per token) converting photos, UI mockups, logos, and CAD diagrams up to 2048×2048 into clean, editable **10,000+ token SVG code** with ComfyUI support.
- **AnyStitch (CUHK, Tsinghua, Shanghai AI Lab — SIGGRAPH Asia 2026)**: Open-source generative large-parallax image stitching framework combining feed-forward 3D depth/pose awareness (*HPRoPE*) with spatial autoregression to stitch multi-view street panoramas exceeding **100 megapixels** without ghosting artifacts.
- 📖 [Introducing Nano Banana 3 (Google)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- 🔗 [Ideogram 4.6 Dev Model Page](https://ideogram.ai/models/4.6-dev/)
- 🔗 [BEN3 Research Page](https://backgrounderase.com/research/ben3)
- 🔗 [Unlimited-SVG Project Page](https://unlimited-svg.github.io/)
- 🔗 [AnyStitch Project Page](https://cecret3350.github.io/AnyStitch/)

---

## 🎬 Joint Audio-Video Generation, Real-Time Avatars & Relighting
- **SANA-Video 2.5 (NVIDIA NVlabs)**: A **16B-parameter** open-weights joint audio-video generator pairing a 14B hybrid linear-attention video stream (3:1 linear-to-softmax) with a 2B audio stream. Generates **5–15s 768p (24 FPS)** multi-shot clips with synchronized stereo SFX, score, and English/Chinese dialogue—generating 5s clips in under 3s using 4-step distillation on GB200 hardware.
- **Vidu S3 (Shengshu / GensPI)**: Open-weights real-time **1080p** interactive video generation suite hosting **Avatar Pro & Mini** (lip-synced character video streams) and **Editing Pro & Mini** (real-time video style, clothing, and background editing) alongside LightVAE and Audio VAE components.
- **FiatLux (Guo et al.)**: Interactive video relighting framework utilizing pixel-aligned **Lightgrams** and interleaved RoPE video transformers trained via *Reciprocal Illumination Learning* to add, remove, or animate virtual light sources consistently in real-world footage.
- **TACO-Zero (KAIST VICLab & Adobe Research)**: Zero-shot multi-reference compositional video editing method that binds distinct video token regions to separate instructions and visual references, eliminating edit entanglement in frozen video editors.
- **RefocusCraft / ReFocusGraft (HITsz, OUC, SMU)**: Unified one-step video refocusing, defocus deblurring, and bokeh synthesis framework modeling direct local transitions guided by signed Circle-of-Confusion (CoC) maps.
- 🔗 [SANA-Video 2.5 Project Page](https://nvlabs.github.io/Sana/Video25/)
- 🤗 [Vidu S3 on Hugging Face](https://huggingface.co/GensPI/Vidu-S3)
- 🔗 [FiatLux Project Page](https://jasongzy.github.io/FiatLux/)
- 🔗 [TACO-Zero Project Page](https://kaist-viclab.github.io/taco-zero-site/)
- 🔗 [RefocusCraft / ReFocusGraft Project](https://generativeintelligence-hitsz.github.io/RefocusCraft/)

---

## 🧊 3D/4D Worlds, Spatial Assets & Robotics Navigation
- **Hy3D 3.6 / Hunyuan3D 3.6 (Tencent)**: Production-grade 3D asset generator scaling configurable mesh topology up to **2 million faces** with **8K PBR material maps** from text, single images, or multi-view photos—exporting clean GLB, FBX, OBJ, STL, and USDZ assets via Tencent Cloud Token Hub.
- **Mesh to Remember / M2R (NVIDIA SIL, SNU, Stanford)**: Real-time **720p ~40 FPS** causal video world model turning coarse untextured 3D meshes into persistent photorealistic worlds. Uses mesh faces as physical addresses for **surface-bound feature memory**, ensuring object appearance travels seamlessly across long rollouts and multi-agent views.
- **Mono4D (Tsinghua, vivo, PCL, HKU)**: Training-free framework lifting single-image feedforward 3D Gaussian Splatting models to coherent dynamic **4D scenes** from monocular video via static-dynamic decoupling and motion-aware Gaussian compression.
- **HoloSomaTracker (Amazon FAR)**: Open-source whole-body RL motion tracking framework for **Unitree G1** humanoid robots, converting human mocap and teleoperation streams into **50 Hz, 29-joint commands** for agile real-time locomotion and dancing.
- **LightNav-0.5 / LiteNav 0.5 (Light Origins)**: Open-weights generalist robot navigation model built on **Qwen3.5-4B** and trained on 20,000 hours across 10,000+ procedural and scanned worlds. Achieves 79.5% on R2R-CE and 85.3% on RxR-CE across pinhole, fisheye, and panoramic camera rigs.
- 📖 [Tencent Hy3D 3.6 Announcement](https://www.tencent.com/tencent-launches-hy3d-3-6-to-advance-professional-3d-asset-generation/)
- 🔗 [NVIDIA Mesh to Remember (M2R)](https://research.nvidia.com/labs/sil/projects/m2r/)
- 🔗 [Mono4D Project Page](https://muses0229.github.io/mono4d/page.html)
- 🔗 [HoloSomaTracker (Amazon FAR)](https://amazon-far.github.io/holosoma-tracker/)
- 📖 [LightNav-0.5 Blog (Light Origins)](https://www.lightorigins.com/en/blog/lightnav-0.5)

---

## 🚀 Wrap Up
This week showcases massive leaps across multimodal perception, controllable editing, and consumer-hardware audio/video AI:
- **Native Multimodal Flagships**: GPT-6.3 Astra and Gemini 4 Live process continuous audio and video directly as tokens while enabling 24-hour autonomous coding loops and sub-400ms live voice conversations.
- **Editable Layers & Open Weights**: Nano Banana 3 unlocks native 8K layer splitting and SVG output, while Ideogram 4.6 Dev and Unlimited-SVG bring high-precision editing and vectorization to local GPUs.
- **8 GB VRAM Music & 1080p Real-Time Video**: ACE-Music-V1-Flash, VelvetVoice, Vidu S3, and SANA-Video 2.5 shatter hardware barriers for studio music synthesis and joint audio-video streaming.
- **Persistent 3D/4D Worlds & Humanoid Control**: NVIDIA M2R, Hy3D 3.6, HoloSomaTracker, and LightNav-0.5 accelerate persistent geometry memory, 2M-poly assets, and agile embodied robotics.

👉 Which release are you diving into first — GPT-6.3 Astra, Nano Banana 3, Ideogram 4.6 Dev, or ACE-Music-V1-Flash?

💬 Drop your thoughts in the video comments:  
[Watch the full video on YouTube](https://youtu.be/Qe_IFBl0XVA)

---

## 🔗 Follow & Support
- 🐦 Twitter/X: [@airesearch_ai](https://x.com/airesearch_ai)  
- ☕ Support: [Ko-fi](https://ko-fi.com/airesearchs)  
- 🎥 Subscribe for more: [AI Research YouTube](https://www.youtube.com/@ReSearchAIs)

---

#AI #AINews #GPT63 #NanoBanana3 #Gemini4Live #Ideogram46 #ACEMusic #SanaVideo #ViduS3 #OpenSourceAI #Robotics

👉 Browse all past episodes here: [AI Weekly News Archive](../../..)
