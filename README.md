# 🗣️ TTS模型发展史 · 从机械到智能

> 📘 28章 体系课 · 交互式 HTML 课程

> **English TL;DR:** An all-Chinese 28-chapter history-and-practice course on **text-to-speech (TTS)** — from mechanical and formant synthesis (DECtalk, Klatt) and concatenative (Unit Selection/PSOLA), through HMM/DNN parametric synthesis, to the deep-learning era: WaveNet, Tacotron 1/2, neural vocoders (WaveRNN/MelGAN), FastSpeech (parallel), VITS (VAE+GAN+Flow), Glow-TTS (normalizing flows), Grad-TTS (diffusion), and Flow-Matching models (Voicebox, F5-TTS) + zero-shot cloning (VALL-E, 3-second cloning). Covers evaluation (MOS/MCD/WER), deployment acceleration, multi-speaker, front-end text processing (text reg/G2P), zero-shot cloning, emotion/prosody control, multilingual, open-source ecosystems (Coqui/ESPnet/GPT-SoVITS), full-duplex multimodal systems (Moshi), and a capstone personalized voice assistant.

## 📖 课程简介

本课程沿 **TTS（语音合成）发展史**从机械合成讲到 2025–26 前沿：先厘清语音数字表示（采样率/频谱/Mel），再走过共振峰合成、拼接合成、HMM/DNN 统计参数合成三代数段；进入深度学习时代后逐项拆解 **WaveNet→Tacotron→神经声码器→FastSpeech→VITS→Glow-TTS→Grad-TTS→流匹配** 的技术跃迁，深入端到端一体化、扩散/归一化流与零样本语音克隆（VALL-E）。实践侧覆盖评测、部署加速、多说话人、文本前端、情感/韵律控制、多语言与开源生态，最终以训练自己的模型和个性化语音助手实战收束。

## 🚀 快速开始

```bash
open index.html   # macOS，纯静态即开即看
```

## 📂 项目结构

```text
tts-model-history-tutorial/
├── index.html / 01.html ~ 28.html / courses.json / theme.css
```

## 📖 章节分段

| 阶段 | 章节 | 核心 |
|------|------|------|
| **语音基础与早期合成** | 01–07 | 数字表示、共振峰、拼接、HMM/DNN 统计、总结 |
| **深度学习破晓** | 08–11 | WaveNet、Tacotron、神经声码器、FastSpeech |
| **端到端与新范式** | 12–14 | VITS、Glow-TTS、扩散模型 |
| **工程实践** | 15–18 | 评测、部署加速、多说话人、前端处理 |
| **前沿能力** | 19–22 | 零样本克隆、流匹配/语音箱、情感控制、多语言 |
| **生态与实战** | 23–28 | 开源生态、自训、A/B测试、全双工、前沿、个人助手项目 |

## ✨ 亮点

- 从机械/拼接到深度学习到流匹配 + 零样本克隆的完整发展史
- 实践闭环：评测 /A-B / 训练 / 部署 / 全双工（Moshi/GPT-4o）
- 2025–26 前沿（LongCat-AudioDiT、VoxCPM2）覆盖

## 🎯 前置知识

- 适合：语音 / 音频研究者、TTS 应用工程师
- 建议具备：Python + 基础深度学习与信号概念

## ✨ 特色

- 以「发展史 + 前沿 + 实操」三线并进
- 即开即用纯静态 HTML

---
*本课程由 `tts-model-history-tutorial/` 项目维护。*