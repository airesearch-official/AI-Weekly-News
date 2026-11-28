# 🚀 AI Weekly News – November 26, 2026
**New #1 Open-Source Video AI, GLM 5.4, Realtime AI Waifus — HUGE AI NEWS**

📅 Published: November 26, 2026  
🎥 Watch the full video here:  
[![Watch on YouTube](https://img.youtube.com/vi/5IEKDR8TA3c/0.jpg)](https://youtu.be/5IEKDR8TA3c)

---

## 🔥 Overview
Open-source generative video reaches a historic watershed this week with the arrival of **MAGI-2**, Sand AI's 480B parameter frontier model that natively synthesizes synchronized 1080p video, dialogue with lip-sync, and audio in a single pass. Simultaneously, full-duplex conversational avatars cross into real-time interactive territory with **Duo v1**, enabling uninterrupted face-to-face interactions with AI characters and digital companions. 

Foundation models also take a dramatic leap in computational depth: Zhipu AI unveiled **GLM-5.4**, pioneering the *Loop Transformer* architecture (looping 28 layers twice across a 750B base) and the *Generalized Coding* paradigm, while Tencent introduced **HY4 Flash**, delivering 1M-context sparse MoE intelligence at 150+ tokens/sec. Ideogram released **Ideogram 4.6** with native 4K output and minimal multi-turn drift, Bria AI dropped **RMBG 3.0** built on an 8B generative diffusion backbone, Apple ML Research open-sourced **FastFrames** for <50ms interactive video generation, and researchers unleashed breakthroughs spanning one-step generation (**Jeveration**), speech isolation (**Inworld Voice Isolator**), game-playing generalist agents (**miHoYo Gamer**), and 3D humanoid body estimation (**FAB**).

Here’s the complete technical breakdown with verified source links and timestamps 👇

---

## 🎬 Open-Source Video Generation, Real-Time Diffusion & Interactive Filmmaking
- **Magi 2 (Sand.ai)**: Sand AI’s frontier open-weights video model featuring a 480B parameter Mixture-of-Experts architecture (28B active per token; 114B preview). Unlike pipeline models requiring detached audio synthesis, MAGI-2 generates native audiovisual content directly within a single backbone—producing lip-synced dialogue, foley, ambient sound, and score for clips up to 30 seconds at 1080p (25 fps). Supports omni-referencing with up to 20 media assets (images, video clips, and audio tracks), first/last frame constraints, and precise camera trajectory controls.
- **Apple FastFrames (Apple ML Research & Cornell)**: An open-source autoregressive video diffusion suite engineered to conquer decoding and KV-cache bottlenecks, achieving interactive frame rates under 50 ms. Features **FastFrames-S** (1.3B parameters, ~36 ms/frame on a single B200) and **FastFrames-L** (14B distilled from Wan2.1, ~45 ms/frame across 8 GPUs) for real-time physics-driven visual simulation and camera-conditioned control.
- **Sol³ / Sol3 (FofGofx et al.)**: A training-free video diffusion acceleration framework utilizing Gaussian-guided hierarchical sparse attention routing. By allocating fine-grained attention scope from blocks down to tokens using Gaussian distribution thresholds, Sol³ reaches ~86% attention sparsity and over 3× attention speedups on HunyuanVideo without model retraining.
- **Dreamverse Harness (Hao AI Lab, UCSD)**: An open-source, MIT-licensed agentic AI filmmaking studio in the FastVideo ecosystem. Bridges a visual asset canvas with a traditional NLE editing timeline, driven by an AI directing agent that breaks down scripts, schedules scenes, and maintains consistent character/location references. Supports append-only versioning and local DGX Spark or single-GPU recipes.
- **ReDiverse Distillation (UIUC, fal, Johns Hopkins)**: A pioneering methodology solving "diversity collapse" in few-step distilled diffusion and flow-matching models (Wan 2.1, MiniMax-H3, SDXL, SD3). Restores activation variance along teacher principal directions via small fine-tuned LoRAs (**ReDiverse-FT**) or training-free directional activation nudging (**ReDiverse-TF**).
- 🔗 [MAGI-2 Preview & Model Details](https://sand.ai/blog/magi-2-preview)
- 🔗 [Apple FastFrames Project](https://apple-aiml-research.github.io/ml-fastframes/)
- 🔗 [Sol³ Video Diffusion Acceleration](https://fofgofx.github.io/sol3/)
- 🔗 [Dreamverse Harness Project](https://haoailab.com/blogs/dreamverse-harness/)
- 🔗 [ReDiverse Distillation Project](https://rediverse-distillation.github.io/rediverse-distillation/)

---

## 🧠 Loop Transformers, Efficient MoE & Frontier Foundation Models
- **GLM-5.4 (Zhipu AI / Z.ai)**: Zhipu AI’s flagship foundation model introducing a groundbreaking **Loop Transformer** design. Built on a 750B base parameter scale, GLM-5.4 loops a shared block of 28 layers twice per forward pass, achieving the reasoning depth of a 2T–3T model without expanding memory footprint. Anchored on the *Generalized Coding* paradigm, the model employs code generation to solve multi-domain challenges in 3D modeling, CAD, game engines, and automated video editing across a 1M-token context window with 128K max output.
- **HY4 Flash (Tencent Hunyuan)**: Tencent's ultra-efficient multimodal Mixture-of-Experts foundation model. Packing 220B–224B total parameters while activating just ~12B per token (~11.3B text, ~0.43B vision), HY4 Flash integrates a 64B Engram memory module, LatentMoE compression, and the DFly2 speculative decoding drafter to sustain throughputs exceeding 150 tokens/sec across a native 1M context window.
- **SenseNova-Loop-9B (SenseTime)**: An open-weight multimodal model under Apache 2.0 demonstrating recycled depth scaling. Stores 32 physical decoder layers (~9B parameters) on disk but executes layers 4 through 27 a second time during inference, performing 56 layer calculations per token (~14.6B compute equivalent) via manifold-constrained hyper-connections (mHC) for complex multi-step reasoning and long-context agentic flows.
- **Sage S2.1 Flash (Shanghai AI Lab / InternLM)**: An open-source 320B parameter MoE scientific multimodal agent under MIT license. Integrates the *Sage SciPerception* framework unifying 10+ scientific data modalities (molecular graphs, crystals, protein structures, DNA/RNA sequences, mass spectrometry, XRD, EEG) and interacts dynamically with scientific tools like 3D Slicer, Blender, and CAD.
- 📖 [GLM-5.4 Architecture Announcement](https://z.ai/blog/glm-5.4)
- 📖 [Tencent Hunyuan HY4-Flash Research](https://hy.tencent.ai/research/hy4-flash)
- 📖 [SenseTime SenseNova-Loop-9B Release](https://www.sensetime.com/en/news/sensenova-loop-9b-release-20261118-1435)
- 🔗 [Sage S2.1 Flash Project Page](https://internlm.github.io/Sage-S2.1-Flash/)

---

## ⚡ Real-Time Full-Duplex Avatars, Audio Isolation & Embodied Game Agents
- **Duo v1 (Alibaba / inclusionAI)**: An open-source Reciprocal World Model (RWM) powering real-time, full-duplex interactive digital humans, avatars, and streaming AI waifus. Decouples reasoning into two synchronized pillars: *Intent* (continuous dialog comprehension, interruption handling, and turn-taking) and *Realization* (real-time generation of synchronized facial expressions, gestures, and voice) with low-latency streaming on vLLM-Omni and SGLang-Omni.
- **Inworld Voice Isolator (Inworld AI)**: An open-source 48 kHz studio-quality speech enhancement and background separation model released under Apache 2.0. Uniquely trained on 10,000 hours of multi-lingual speech to preserve subtle human nuances (breaths, whispers, laughter, sighing) while isolating voice from harsh noise and music. Provides dual checkpoints: offline 64M (`voice-isolator-v1`) and real-time streaming 58M.
- **miHoYo Gamer (miHoYo Honkai AI Team)**: A generalist vision-language-action foundation model developed by miHoYo's Honkai AI team in collaboration with NUS and Tsinghua. Interacts with complex 3D virtual environments purely as a human player: ingesting 5 FPS raw screen captures and emitting keyboard/mouse strokes to navigate open worlds, complete story quests, solve spatial puzzles, and execute combat mechanics in *Honkai: Star Rail*.
- 🔗 [Duo v1 Project Page](https://duo-v1.github.io/)
- 🔗 [Inworld Voice Isolator Open Source](https://inworld.ai/open-source#voice-isolator)
- 🔗 [miHoYo Gamer Project Page](https://mihoyo-gamer.github.io/)

---

## 🎨 High-Resolution Image Generation, Multi-Step Editing & Generative Vision
- **Ideogram 4.6**: Ideogram’s next-generation image synthesis and multi-turn editing model. Features native 4K output (up to 4096×4096) without external upscalers, dramatically suppressed pixel drift during sequential inpainting/outpainting edits, industry-standard typography rendering, and multi-image reference character consistency.
- **Jeveration (National University of Singapore)**: "System One Models Now Generate" — an open-source framework demonstrating instant, single-forward-pass image generation using a frozen Qwen3.5-4B VLM backbone with shared rank-256 LoRA adapters. Generates complete 512×512 images in ~78 ms on an NVIDIA H200, unifying text-to-image, depth-to-image, style transfer, and dense prediction without iterative diffusion steps.
- **RMBG 3.0 (Bria AI)**: Next-generation background removal and matting model built on an 8B generative flow-matching Diffusion Transformer (Fibo 2.0) distilled into a 4-step process. Solves notorious edge cases including stray hairs, semi-transparent fur, bicycle wheel spokes, chain-link fences, and multi-person group shots with 100% commercially cleared training data.
- **Selective Image Analogy / SIA (SIGGRAPH Asia 2026)**: A selective transformation framework enabling creators to choose specific edits from a demonstration "before/after" image pair and transfer only those selected attributes to a new image. Uses token-gated LoRAs and concept suppression vectors to dynamically isolate and apply edits.
- **Integral (KAIST & NAVER Cloud)**: An open framework turning pretrained Vision-Language Models into unified image understanding and generation engines. Bridges understanding and generation representations through *Abstraction Fusion* and *Block-wise Mixture-of-Tokens (MoT)* without degrading text-image comprehension.
- **Open Vision Banana / OVB**: An open-source research framework converting classical visual perception tasks (semantic/instance segmentation, depth estimation, surface normals) into conditional RGB generation tasks with test-time *legend ensembling* for robust zero-shot scene parsing.
- 🔗 [Ideogram 4.6 Models](https://ideogram.ai/models/4.6/)
- 🔗 [Jeveration Project Page](https://carol-lyh.github.io/Jeveration/)
- 🤗 [Bria AI RMBG-3.0 on Hugging Face](https://huggingface.co/briaai/RMBG-3.0)
- 🔗 [Selective Image Analogy Project](https://selective-image-analogy.github.io/)
- 🔗 [Integral Project Page](https://thejb.ai/integral/)
- 🔗 [Open Vision Banana Project](https://openvisionbanana.github.io/)

---

## 🧊 3D Human Pose Estimation, Film Blockouts & Embodied Robotics
- **FAB - Fast and Accurate Body Estimation (Jinkun Cao)**: A high-efficiency 3D human pose and mesh estimation framework. Instead of optimizing slow iterative parametric meshes, FAB directly predicts 3D skeleton joints and dense body surface points in real-time, enabling live teleoperation and motion retargeting onto humanoid robots like the Unitree G1.
- **MAVE (Chang et al.)**: An AI framework that reconstructs editable 3D Blender blockouts and frame-aligned conditioning videos directly from cinematic film footage. Combines metric observation, agentic Blender script generation, and evidence-based layout verification to automate pre-visualization and video diffusion conditioning.
- **Physical Agent**: An embodied AI research initiative examining native-distribution policy learning in robotic manipulation. Proves that training manipulation agents directly on natural visual distributions prevents catastrophic forgetting, preserving foundational reasoning and in-context adaptation.
- 🔗 [FAB Project Page (Jinkun Cao)](https://www.jinkuncao.com/FAB/)
- 🔗 [MAVE Project Page](https://yfchang-cv.github.io/MAVE/)
- 🔗 [Physical Agent Project](https://physical-agent-project.github.io/)

---

## 🚀 Wrap Up
This week demonstrates dramatic maturation across open-source video, foundation architectures, and interactive digital humans:
- **Open Video Hits 480B Parameters**: Sand AI’s MAGI-2 sets a new high-water mark for open-weights video by unifying high-resolution video and native audio into a single pass.
- **Revisiting Transformer Depth**: GLM-5.4 and SenseNova-Loop-9B establish that looped layers allow compact models to achieve deep multi-step reasoning without ballooning VRAM storage.
- **Real-Time Full-Duplex Reality**: Duo v1 and Apple FastFrames prove that conversational digital characters and physics-conditioned video are moving from slow batch renders to sub-50ms streaming interactions.
- **Single-Pass Generative Speed**: Jeveration and RMBG 3.0 show that intelligent VLMs and distilled diffusion can synthesize and parse high-resolution scenes in milliseconds.

👉 Which breakthrough are you most eager to test — MAGI-2, GLM-5.4, Duo v1, or Ideogram 4.6?

💬 Drop your thoughts in the video comments:  
[Watch the full video on YouTube](https://youtu.be/5IEKDR8TA3c)

---

## 🔗 Follow & Support
- 🐦 Twitter/X: [@airesearch_ai](https://x.com/airesearch_ai)  
- ☕ Support: [Ko-fi](https://ko-fi.com/airesearchs)  
- 🎥 Subscribe for more: [AI Research YouTube](https://www.youtube.com/@ReSearchAIs)

---

#AI #AINews #Magi2 #GLM54 #RealtimeAI #HY4Flash #Ideogram46 #RMBG3 #DuoV1 #FastFrames #OpenSourceAI #Robotics

👉 Browse all past episodes here: [AI Weekly News Archive](../../..)
