<div align="center">

<img src="assets/banner.png" alt="Awesome Skydive Banner" width="100%" />

# Awesome Skydive [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**A curated list of resources, open-source projects, real-world showcases, and best practices for [OpenAI Skydive](https://openai.com/index/meet-skydive/) — OpenAI's real-time audio-visual computer-use agent for macOS.**

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/Ruiqi-Yan/Awesome-Skydive/pulls)
[![Platform](https://img.shields.io/badge/Platform-macOS%2026%2B-black?style=flat-square&logo=apple)](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)
[![Model](https://img.shields.io/badge/Powered%20by-GPT--6.1%20Terra-10a37f?style=flat-square&logo=openai&logoColor=white)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)
[![Last Updated](https://img.shields.io/badge/Updated-Dec%202026-blue?style=flat-square)](#)

<p>
  <a href="#-official-resources">Official Docs</a> ·
  <a href="#-at-a-glance-specs--architecture">Architecture</a> ·
  <a href="#-open-source-alternatives">Open-Source Alternatives</a> ·
  <a href="#-companion-tools-clients-mcp--skills">Tools & MCP</a> ·
  <a href="#-research-deep-dives--benchmarks">Research</a> ·
  <a href="#-featured-showcases--use-cases">Showcases</a> ·
  <a href="#-reviews-guides--media">Reviews</a> ·
  <a href="#-best-practices--safety-playbook">Best Practices</a>
</p>

<img height="26" src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" alt="Waving Hand" /> Welcome to open a PR if you want to add new projects, demos, or tips!

</div>

---

## Legend

| Tag | Meaning |
|:--|:--|
| `macOS` / `Win` / `Linux` / `iOS` / `Android` | Supported operating system(s) |
| `[EN]` / `[ZH]` | Primary language of an article, video, or community thread |
| **Native Client** | Connects directly to official OpenAI Skydive |
| **OSS Alternative** | Independent open-source voice + screen computer-use agent inspired by Skydive |
| **Companion / Bridge** | CLI, MCP server, wake-word trigger, mobile remote, or OS fix extending Skydive |

---

## 🏛️ Official Resources

| Resource | Type | Highlights |
|:--|:--|:--|
| [**Meet Skydive**](https://openai.com/index/meet-skydive/) | Launch Blog | Official announcement (Dec 14, 2026): **17× faster** (Default) / **26× faster** (Fastest) action response, OSWorld 2.1 results (~2 min vs ~11 min), architecture overview, and safety stack. |
| [**Using Skydive on your Mac**](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) | Help Center | Complete setup guide, macOS permissions, shortcuts, custom instructions, usage notices (10%–90%), 50% pause behavior, and credit billing rules. |
| [**Skydive Feature Docs**](https://learn.chatgpt.com/docs/features/skydive) ([`.md`](https://learn.chatgpt.com/docs/features/skydive.md)) | ChatGPT Learn | Concise interactive walkthrough, voice/typing controls, mouse speed & focus configuration, and plain-Markdown documentation. |
| [**GPT-6.1 Terra System Card: Skydive Appendix**](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive) | Safety & Alignment | Deployment Safety Hub addendum covering Skydive's real-time safeguards, auto-review compliance, monitorability, prompt injection robustness, and preparedness evals. |
| [**GPT-6 Astra Announcement**](https://openai.com/index/gpt-6-astra/) | Model Family | Background on the GPT-6 model family powering Skydive's computer-use speed and alignment breakthroughs. |
| [**ChatGPT Desktop App for macOS**](https://learn.chatgpt.com/docs/app) | Download | Official desktop client required to run Skydive (macOS 26+ required). |
| [**OpenAI Launch Thread on X**](https://x.com/OpenAI/status/2132557293476823050) | Official X Post | *"You speak. Skydive does."* Official launch video, speed benchmarks ([tweet](https://x.com/OpenAI/status/2132557295125139942)), and rollout details ([tweet](https://x.com/OpenAI/status/2132557299093017008)). |
| [**OpenAI Developer Community Thread**](https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315) | Official Forum | Community Q&A, early feedback, and developer discussions on the official OpenAI forum. |

---

## ⚡ At a Glance: Specs & Architecture

### Why Skydive Is 17×–26× Faster

Unlike legacy computer-use agents that stall in a slow turn-based *capture screenshot → upload → wait → click* loop, Skydive streams a **continuous live desktop video feed** and **real-time microphone audio** directly to **GPT-6.1 Terra**, enabling it to begin acting while you are still speaking and respond to mid-task interruptions instantly.

```mermaid
flowchart LR
    subgraph Legacy["Legacy Computer Use (~11 min / OSWorld task)"]
        direction LR
        S1["Take Screenshot"] --> S2["Upload & Wait"] --> S3["Plan Next Step"] --> S4["Single Action"] --> S1
    end

    subgraph Skydive["OpenAI Skydive (~2 min / OSWorld task · 17×–26× Faster)"]
        direction LR
        V["Live Desktop Video Stream"] --> M["GPT-6.1 Terra<br/>Real-Time Streaming Inference"]
        A["Continuous Voice / Text Stream"] --> M
        M --> G["Real-Time Safety Stack<br/>(Block / Review Sensitive Actions)"]
        G --> E["Live Cursor, Typing &<br/>On-Screen Overlay Annotations"]
        U["User Mouse Move / Voice Steer / Esc × 2"] -.->|"Instant Override"| E
    end
```

### Plans, Speeds & Key Controls

<table>
<tr>
<td width="54%" valign="top">

**Availability & Weekly Allowances** *(macOS 26+)*

| Plan | Model Speed | Allowance* | Regions |
|:--|:--|:-:|:--|
| **Pro 100** | Default | 5 hrs / week | Global (excl. EEA, UK, CH) |
| **Pro 200** | Default | 10 hrs / week | Global (excl. EEA, UK, CH) |
| **Pro 500** | Default | 25 hrs / week | Global (excl. EEA, UK, CH) |
| **Pro 500** | Fastest (26×) | 2.7 hrs / week | Global (excl. EEA, UK, CH) |
| **Business Premium** | Default | 5 hrs / week | Global (incl. EEA, UK, CH) |

<sub>*Shared with ChatGPT Work & Codex. Paid overflow: 50 credits/min (Default) or 500 credits/min (Fastest).</sub>

</td>
<td width="46%" valign="top">

**Essential Shortcuts & Controls**

| Action | Control |
|:--|:--|
| Open / Minimize Skydive | `Control + Space` *(default)* |
| Switch Voice ↔ Typing | `Command + D` |
| Instant Emergency Stop | Press `Esc` twice (within 1s) |
| Take Over Immediately | Move physical mouse / type |
| Stop Listening (Save Quota) | Click **Waveform** / Mute mic |
| Quit Completely | Right-click Dock icon → **Quit** |
| Settings & Custom Rules | `Settings → Integrations → Skydive` |

</td>
</tr>
</table>

---

## 🛠️ Open-Source Alternatives

Within 48 hours of Skydive's launch, the open-source community built a wave of cross-platform, model-agnostic, and local-first alternatives supporting OpenAI, Anthropic, Gemini Live, DeepSeek, Ollama, and local VLA models.

| Project | Platforms | Stack / Models | Highlights | Stars |
|:--|:--|:--|:--|:-:|
| [**walidboulanouar/freefall**](https://github.com/walidboulanouar/freefall) | `macOS` (`Win`/`Linux` preview) | Swift + Python · Any model / Ollama | Viral #1 OSS Skydive alternative (*"Talk, it clicks"*); dual-tier fast decision + planner model, dry-run mode, Keychain storage, scripted demo. | ![Stars](https://img.shields.io/github/stars/walidboulanouar/freefall?style=flat-square) |
| [**Anil-matcha/open-skydive**](https://github.com/Anil-matcha/open-skydive) | `macOS` | Swift + Python · API / Codex / Claude CLI | Voice-and-screen agent that works with API keys, local models, or existing ChatGPT/Claude subscriptions via CLI without API keys. | ![Stars](https://img.shields.io/github/stars/Anil-matcha/open-skydive?style=flat-square) |
| [**saadkamal/opensky**](https://github.com/saadkamal/opensky) | `macOS` `Win` `Linux` | ChatGPT / Gemini Live / Ollama + Whisper | Cross-platform desktop control by voice or text with cloud streaming models or fully offline local Ollama + Whisper execution. | ![Stars](https://img.shields.io/github/stars/saadkamal/opensky?style=flat-square) |
| [**milind-soni/tiptour-macos**](https://github.com/milind-soni/tiptour-macos) | `macOS` | Native macOS DMG | Lightweight voice-driven macOS desktop control alternative with ready-to-install DMG releases. | ![Stars](https://img.shields.io/github/stars/milind-soni/tiptour-macos?style=flat-square) |
| [**molly554/whiteboard-ai-tutor**](https://github.com/molly554/whiteboard-ai-tutor) | Cross-platform | Claude / Gemini / DeepSeek | Open-source interruptible whiteboard tutor inspired by Skydive's live on-screen drawings, benchmarked across 288 runs & 64 blind-reviewed boards. | ![Stars](https://img.shields.io/github/stars/molly554/whiteboard-ai-tutor?style=flat-square) |
| [**icodehq/icode-dive**](https://github.com/icodehq/icode-dive) | `macOS` `Win` `Linux` | Local-first runtime | Local-first, cross-platform open-source computer-use runtime inspired by Skydive. | ![Stars](https://img.shields.io/github/stars/icodehq/icode-dive?style=flat-square) |
| [**EschatiaLabs/localdive**](https://github.com/EschatiaLabs/localdive) | `macOS` `Win` `Linux` | 100% Local (Deixis + sherpa-onnx or VoxCPM + Local LLM) | The #1 fully local, free and open source alternative to OpenAI Skydive. Modular audio computer-use stack (decision model + clicker + local ASR/TTS); run all 4 components or standalone clicker. | ![Stars](https://img.shields.io/github/stars/EschatiaLabs/localdive?style=flat-square) |
| [**TianyuCodings/NanoSkydive**](https://github.com/TianyuCodings/NanoSkydive) | `macOS` `Linux` | ~900 lines · 2 Vision Models | Minimalist educational implementation: two off-the-shelf vision models + one tiny loop driving desktops, web pages, or robot arms. | ![Stars](https://img.shields.io/github/stars/TianyuCodings/NanoSkydive?style=flat-square) |
| [**lymvista/DeskDive**](https://github.com/lymvista/DeskDive) | `Linux` `Win` `macOS` | Rust (16 MB binary) · Any model + MCP | Ultra-lightweight Rust alternative featuring `<6 ms` screen capture, DeepSeek / Gemini Live / Ollama support, and stdio MCP. | ![Stars](https://img.shields.io/github/stars/lymvista/DeskDive?style=flat-square) |
| [**elreco/opendive**](https://github.com/elreco/opendive) | `Windows` `macOS` `Linux` | Cua Driver · ChatGPT · Gemini Live · Ollama | Control desktop apps by voice or text. Supports local transcription with Whisper and background actions in a selected window. | ![Stars](https://img.shields.io/github/stars/elreco/opendive?style=flat-square) |
| [**Steelman-Labs/open-skydive**](https://github.com/Steelman-Labs/open-skydive) | `macOS` | Local VLA | Open-source voice control analog to Skydive exploring local Vision-Language-Action (VLA) execution. | ![Stars](https://img.shields.io/github/stars/Steelman-Labs/open-skydive?style=flat-square) |
| [**zicojiao/opendive**](https://github.com/zicojiao/opendive) | `macOS` | Open-source desktop agent | Clean open-source reimplementation of Skydive's real-time macOS computer-use experience. | ![Stars](https://img.shields.io/github/stars/zicojiao/opendive?style=flat-square) |
| [**Valen-Team/open-skydive**](https://github.com/Valen-Team/open-skydive) | `macOS` `Win` `Linux` | Local ASR + OCR | Cross-platform desktop steering & on-screen annotation with local ASR, OCR, and explicit click approval gates. | ![Stars](https://img.shields.io/github/stars/Valen-Team/open-skydive?style=flat-square) |
| [**demeyer1/Autobot**](https://github.com/demeyer1/Autobot) | `macOS` | ChatGPT & Codex Harness | Voice-delegated agent harness for ChatGPT & Codex on Mac with task resumption and verification. | ![Stars](https://img.shields.io/github/stars/demeyer1/Autobot?style=flat-square) |
| [**weishuyue/SkydiveKit**](https://github.com/weishuyue/SkydiveKit) | `macOS` | Rust + Tauri | Experimental Rust/Tauri computer-use kit with interruptible actions, stale-screen checks, and a zero-key playground. | ![Stars](https://img.shields.io/github/stars/weishuyue/SkydiveKit?style=flat-square) |
| [**abuzar0013/spacedive**](https://github.com/abuzar0013/spacedive) | `macOS` | Native Swift · Gemini Live API | Native Swift voice + screen agent for macOS powered by the Gemini Live API (BYOK). | ![Stars](https://img.shields.io/github/stars/abuzar0013/spacedive?style=flat-square) |
| [**Rikinshah787/open-skydive**](https://github.com/Rikinshah787/open-skydive) | `macOS` | Rust · Gemini Live / OpenAI Realtime / MCP | Real-time Rust computer-use agent with `42 ms` on-device reflexes, skills, MCP, and multi-model support. | ![Stars](https://img.shields.io/github/stars/Rikinshah787/open-skydive?style=flat-square) |
| [**ThinkFlowLab/openSkydive**](https://github.com/ThinkFlowLab/openSkydive) | `macOS` `Win` `Linux` | Any model, cloud or local · MCP | The openSkydive agent streams your screen and makes **147 correct clicks/min at 396 ms**, about 71% of Skydive-level speed and 6× a screenshot-loop agent. Talk or type a task, any model; it asks before send/delete/pay, `Esc Esc` stops it, and Claude Code, Codex & Cursor can hand it tasks over MCP. Duplex voice is next ([site](https://thinkflowlab.ai/openskydive/)). | ![Stars](https://img.shields.io/github/stars/ThinkFlowLab/openSkydive?style=flat-square) |
| [**lancelin111/open-skydive**](https://github.com/lancelin111/open-skydive) | `macOS` 14+ | Swift 6 + Python · Any OpenAI/Anthropic-compatible streaming VLM | Sub-100ms real-time stack on Freefall: Shadow KV visual cache, zero-wait Micro-DSL streaming, local Guardian safety gate, MCP server. Self-reported 93.9 ms median first-action on a self-hosted A100, 96% KV hit, 0.012 ms safety gate (MIT). | ![Stars](https://img.shields.io/github/stars/lancelin111/open-skydive?style=flat-square) |
| [**tony-sha/opendive**](https://github.com/tony-sha/opendive) | `macOS` 14+ | Native Swift + TypeScript · 4-Channel Hybrid · Any model / Qwen-Omni / Gemini / OpenAI Live · MCP | Native Apple Liquid Glass macOS agent (MIT, BYOK): `359 ms` deterministic fast-path & macros, `~10 ms` Chrome/Arc CDP, `2.88`-turn streaming batch DSL with `<40 ms` Swift daemon, in-place Confirm Ring, pre-capture Privacy Shield, `0600` local SQLite memory, skill packs, and optional Dynamic Island Live companion ([site](https://tony-sha.github.io/opendive/)). | ![Stars](https://img.shields.io/github/stars/tony-sha/opendive?style=flat-square) |
| [**anycua/kalino**](https://github.com/anycua/kalino) | `macOS` `Linux (X11)` (`Windows` preview) | Python + Swift · ChatGPT, model APIs or self-hosted Qwen4 | Keeps listening as it clicks and types, so you can correct a request mid-task. | ![Stars](https://img.shields.io/github/stars/anycua/kalino?style=flat-square) |
| [**nhtera/oxidive**](https://github.com/nhtera/oxidive) | `macOS` 14+ (Apple silicon) | Rust + Swift · Gemini Live / OpenAI-compatible API / Claude Code or Codex · MCP | Beta menu-bar agent driven by voice or text. Finds controls by their Accessibility names first; has background, Guide and Dry run modes, undo and a one-app private mode. The planner can run locally on Ollama or LM Studio. Apache-2.0. | ![Stars](https://img.shields.io/github/stars/nhtera/oxidive?style=flat-square) |
| [**galfrevn/airflow**](https://github.com/galfrevn/airflow) | `macOS` 14+ (Apple Silicon) | Python + Swift · Ollama / LM Studio / OpenRouter · MCP | Starts acting while you speak. Finds controls through macOS Accessibility and can replay learned tasks without calling the planner again. Apache-2.0. | ![Stars](https://img.shields.io/github/stars/galfrevn/airflow?style=flat-square) |
| [**Yusuf-Yonturk/skytux**](https://github.com/Yusuf-Yonturk/skytux) | `Linux` | Python · Claude Code · MCP | Local MCP server for KDE Plasma 6 and GNOME Wayland with a permission window for each application. No voice mode. | ![Stars](https://img.shields.io/github/stars/Yusuf-Yonturk/skytux?style=flat-square) |

---

## 🧩 Companion Tools, Clients, MCP & Skills

Tools built specifically to **extend, bridge, or remotely control** official OpenAI Skydive.

| Project | Category | Platforms | Description | Stars |
|:--|:--|:--|:--|:-:|
| [**colonelpanic8/freefall**](https://github.com/colonelpanic8/freefall) | Native Client | `Linux` `Android` | Unofficial native Rust client for OpenAI Skydive on Linux (Wayland/X11) & Android with WebRTC, click-through ink overlays, floating bar, and voice input. | ![Stars](https://img.shields.io/github/stars/colonelpanic8/freefall?style=flat-square) |
| [**OttoOps/opendyv**](https://github.com/OttoOps/opendyv) | Native Client | `Linux` `Win` `macOS` | Cross-platform native Rust client for OpenAI Skydive supporting Linux (Wayland/X11), Windows, and macOS. | ![Stars](https://img.shields.io/github/stars/OttoOps/opendyv?style=flat-square) |
| [**Envious-Labs-LLC/skydive-skill**](https://github.com/Envious-Labs-LLC/skydive-skill) | Agent Skill | `macOS` | Claude Code skill that delegates GUI desktop tasks to OpenAI Skydive and returns the completion report in the same chat. | ![Stars](https://img.shields.io/github/stars/Envious-Labs-LLC/skydive-skill?style=flat-square) |
| [**zaiqltd/skydive-mcp**](https://github.com/zaiqltd/skydive-mcp) | MCP Server | `macOS` | Model Context Protocol (MCP) server letting Claude, Cursor, and other MCP clients dispatch desktop tasks to ChatGPT Skydive. | ![Stars](https://img.shields.io/github/stars/zaiqltd/skydive-mcp?style=flat-square) |
| [**Wangnov/skydive-cli**](https://github.com/Wangnov/skydive-cli) | CLI & Skill | `macOS` `Win` | Unofficial CLI and skill for submitting Skydive tasks and reading matched JSON replies on macOS and Windows x64. Optional screenshots are macOS only. | ![Stars](https://img.shields.io/github/stars/Wangnov/skydive-cli?style=flat-square) |
| [**casperamy/hey-skydive**](https://github.com/casperamy/hey-skydive) | Wake Word | `macOS` | Say *"Computer"* to wake Skydive voice hands-free — lets you mute between requests to stop burning idle listening quota. | ![Stars](https://img.shields.io/github/stars/casperamy/hey-skydive?style=flat-square) |
| [**wjayesh/skywake**](https://github.com/wjayesh/skywake) | Wake Word | `macOS` | Local *"Hey Sky"* / *"Hey Skydive"* wake-word detection using `sherpa-onnx` on Apple Silicon to save listening usage. | ![Stars](https://img.shields.io/github/stars/wjayesh/skywake?style=flat-square) |
| [**honzasanford-vangst/skydive-remote**](https://github.com/honzasanford-vangst/skydive-remote) | Mobile Remote | `iOS` + `macOS` | End-to-end encrypted iPhone remote for ChatGPT Skydive: talk by voice and watch your Mac screen live (with optional self-hosted relay). | ![Stars](https://img.shields.io/github/stars/honzasanford-vangst/skydive-remote?style=flat-square) |
| [**kisara115522/Skydive-Mobile**](https://github.com/kisara115522/Skydive-Mobile) | Mobile Remote | `Android` + `macOS` | Android companion for OpenAI Skydive: view your Mac desktop, tap to click, and hold-to-talk over Wi-Fi or Tailscale. | ![Stars](https://img.shields.io/github/stars/kisara115522/Skydive-Mobile?style=flat-square) |
| [**torreyleonard/starkmode**](https://github.com/torreyleonard/starkmode) | Mobile Remote | `iOS` + `macOS` | Streams the Mac desktop to an iPhone or connected XREAL glasses over Tailscale. Talk to Skydive through the iPhone or AirPods and mute locally. | ![Stars](https://img.shields.io/github/stars/torreyleonard/starkmode?style=flat-square) |
| [**octer-ai/skydive_worker**](https://github.com/octer-ai/skydive_worker) | Chat Bridge | `macOS` | Feishu workspace for Skydive with per-chat replies, a shared task log, scheduled work and local Self-Evolving Memory. | ![Stars](https://img.shields.io/github/stars/octer-ai/skydive_worker?style=flat-square) |
| [**MadSuleiman/wingsuit**](https://github.com/MadSuleiman/wingsuit) | Audio Bridge | `macOS` | Microphone pass-through for remote Macs over Tailscale with companion helpers to launch Skydive, verify audio input, and quit cleanly. | ![Stars](https://img.shields.io/github/stars/MadSuleiman/wingsuit?style=flat-square) |
| [**Slldyd2077/LumaDesk**](https://github.com/Slldyd2077/LumaDesk) | Remote Desktop | `Win` + `macOS` | Low-latency remote desktop built specifically so Skydive running on macOS can operate a Windows machine with native input. | ![Stars](https://img.shields.io/github/stars/Slldyd2077/LumaDesk?style=flat-square) |
| [**mu-sec/wechat-computer-use-fix**](https://github.com/mu-sec/wechat-computer-use-fix) | macOS Fix | `macOS` | Fixes macOS WeChat window screenshot visibility issues for OpenAI Skydive and Codex Computer Use. | ![Stars](https://img.shields.io/github/stars/mu-sec/wechat-computer-use-fix?style=flat-square) |

---

## 🔬 Research, Deep Dives & Benchmarks

| Resource | Type | Summary |
|:--|:--|:--|
| [**leezhuuuuu/Skydive-Research**](https://github.com/leezhuuuuu/Skydive-Research) `[ZH/EN]` | Architecture Dissection | Deep technical breakdown of Skydive's client & inference stack: LiveKitWebRTC + 6 Chromium Field Trials, dual H.264 Annex-B SEI NALU sync, dynamic `32×32` visual token budgets (`≤768` cruising / `≤2048` inspect), unidirectional 48kHz uplink audio bypassing `VoiceProcessingIO`, 33-primitive streaming DSL, and inverted `CGEventTap` focus routing. |
| [**LambdaHumanoid/Awesome-skydive-robotics**](https://github.com/LambdaHumanoid/Awesome-skydive-robotics) `[EN/ZH]` | Curated Robotics Repo | 75+ robotics & embodied AI experiments testing whether Skydive can teleoperate simulated and physical robot arms via GUI, with failure analyses and task taxonomy. |
| [**Liang-ZX/SkyDive-RUA-DexJoCo**](https://github.com/Liang-ZX/SkyDive-RUA-DexJoCo) | Robotics Playground | Real-time dexterous robotic hand playground for Skydive across 11 DexJoCo visual-observation + keyboard-control tasks. |
| [**OSWorld 2.1 Benchmark**](https://osworld-v2.xlang.ai/) | Benchmark | Desktop software evaluation suite used by OpenAI to benchmark Skydive (~2 min/task vs ~11 min legacy computer use vs 1.6 hr median human time). |
| [**TickCUA**](https://arxiv.org/abs/2612.44286) `[EN]` | Research Paper | A 0.2M-parameter visual policy remembers a brief status alert and clicks the corresponding report after the rows move. [Browser demo](https://sunggukcha.github.io/tickcua/) |
| [**OpenAI Skydive 凭什么快 26 倍？拆解全双工实时视频流 CUA 的底层真相**](https://www.bilibili.com/video/BV1jfUTzdE4N) `[ZH]` | Video Analysis (Bilibili) | Concise technical breakdown by Folkbench explaining why continuous full-duplex video streaming unlocks 26× speedup over screenshot loops. |
| [**OpenAI's Skydive reverse-engineers itself to create a free, open-source rival**](https://www.neowin.net/news/openais-skydive-reverse-engineers-itself-to-create-a-free-open-source-alternative/) `[EN]` | Case Study (Neowin) | Story of how developers used Skydive / AI coding agents to dissect Skydive's own behavior and ship open-source alternatives within hours. |
| [**OpenAI Skydive 发布即遭逆向拆解，GitHub 上线火速斩获 6.3k 星**](https://eu.36kr.com/zh/p/4114212328785665) `[ZH]` | Deep Dive (36氪) | Coverage of the rapid open-source reverse-engineering wave (Freefall) and the architectural & security debates around full-desktop agents. |

---

## 🎬 Featured Showcases & Use Cases

### 📺 Official & Featured Video Gallery

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://www.youtube.com/watch?v=PTuBIC_1tmc">
    <img src="https://i.ytimg.com/vi/PTuBIC_1tmc/hqdefault.jpg" alt="Meet Skydive in ChatGPT" width="100%" />
  </a><br/>
  <b><a href="https://www.youtube.com/watch?v=PTuBIC_1tmc">▶ Meet Skydive in ChatGPT</a></b> · <code>OpenAI Official</code> (2:20)<br/>
  <sub>Official launch trailer showcasing voice-to-action speed, Photoshop edits, and live on-screen annotations.</sub>
</td>
<td width="50%" valign="top">
  <a href="https://www.youtube.com/watch?v=suIHOhNhgao">
    <img src="https://i.ytimg.com/vi/suIHOhNhgao/hqdefault.jpg" alt="Introducing Skydive in ChatGPT Livestream" width="100%" />
  </a><br/>
  <b><a href="https://www.youtube.com/watch?v=suIHOhNhgao">▶ Introducing Skydive: Speed of Thought</a></b> · <code>OpenAI Livestream</code> (23:14)<br/>
  <sub>Full launch livestream with live demos across apps, OSWorld evals, and team Q&A. (<a href="https://www.bilibili.com/video/BV19qUwzvEiV">Bilibili 中英双语版</a>)</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://www.youtube.com/watch?v=HyCI00V-rDA">
    <img src="https://i.ytimg.com/vi/HyCI00V-rDA/hqdefault.jpg" alt="Steve Way and Danny Kurtzman React to Skydive" width="100%" />
  </a><br/>
  <b><a href="https://www.youtube.com/watch?v=HyCI00V-rDA">▶ Steve Way + Danny Kurtzman: Editing by Voice</a></b> · <code>Accessibility</code> (4:06)<br/>
  <sub>Comedian Steve Way—who lost keyboard mobility—edits, cuts, and exports video in Adobe Premiere using only his voice. (<a href="https://x.com/TheRundownAI/status/2132580211518771412">X Clip</a>)</sub>
</td>
<td width="50%" valign="top">
  <a href="https://www.youtube.com/watch?v=2YJkQ2wXHXE">
    <img src="https://i.ytimg.com/vi/2YJkQ2wXHXE/hqdefault.jpg" alt="Every - OpenAI Skydive Is So Fast We Asked It to Slow Down" width="100%" />
  </a><br/>
  <b><a href="https://www.youtube.com/watch?v=2YJkQ2wXHXE">▶ So Fast We Asked It to Slow Down</a></b> · <code>Every</code> (4:26)<br/>
  <sub>Hands-on first impressions testing Skydive's real-time pace, interruption feel, and practical daily workflows. (<a href="https://every.to/let-skydive-operate-your-mac-at-the-speed-of-conversation">Written Review</a>)</sub>
</td>
</tr>
</table>

### 💼 Productivity, Creative & Everyday Workflows

| Showcase | Platform | Category | What's Demonstrated |
|:--|:--|:--|:--|
| [**Used Photoshop Without Touching My Keyboard**](https://www.techradar.com/ai-platforms-assistants/chatgpt/i-gave-chatgpt-skydive-control-of-my-mac-and-used-photoshop-without-touching-my-keyboard-it-was-as-wild-as-it-sounds) `[EN]` | TechRadar | Photo Editing | Lance Ulanoff drives complex Photoshop layer & tool edits entirely hands-free via Skydive voice commands. |
| [**OpenAI Skydive Just Changed Video Editing Forever**](https://www.youtube.com/watch?v=ZuI45aYixOE) `[EN]` | YouTube | Video Editing | Real-time timeline scrubbing, cuts, and edits driven by voice instructions. |
| [**全程不碰键鼠 23 分钟语音粗剪 1080p 成片**](https://paooo.com/ai-tool/45648/) `[ZH]` | Blog Guide | Video Editing + Quota Tips | Hands-free 23-minute voice rough-cut workflow plus physical pause/mute tricks to avoid idle quota burn. |
| [**OpenAI Skydive Live Demo & Use Cases**](https://www.youtube.com/watch?v=nZ7w6HxRoNU) `[EN]` | YouTube | Multi-App Workflows | Varun Mayya's 19-minute live walkthrough testing everyday productivity, design, and browser tasks. |
| [**OpenAI Skydive Is INSANE – 16 Things People Are Already Doing**](https://www.youtube.com/watch?v=Tma-E96vDJE) `[EN]` | YouTube | Roundup (16 Cases) | Rapid compilation of 16 real community workflows ranging from spreadsheets and slides to creative software. |
| [**ChatGPT Skydive Is Truly Insane (How I'm Using It)**](https://www.youtube.com/watch?v=LWGo6K3vrM0) `[EN]` | YouTube | Daily Workflow | Practical business, research, and repetitive desktop automation demos. |
| [**I Tested ChatGPT's Skydive. What You Need to Know.**](https://www.youtube.com/watch?v=eDxivJuAP6k) `[EN]` | YouTube | Automation Test | Nate Herk tests Skydive's speed, edge cases, and where it beats or complements traditional automation tools. |
| [**Robin Ebers: Unedited Real-Time Skydive Workflow**](https://x.com/robinebers/status/2132653978244751533) `[EN]` | X (Twitter) | Live Unedited Demo | Raw, unedited real-time screen recording showing day-to-day Mac control via voice. |
| [**只动嘴，不动手！OpenAI Skydive 新功能初体验**](https://www.bilibili.com/video/BV1NEUPz4EK9) `[ZH]` | Bilibili / [YouTube](https://www.youtube.com/watch?v=oEFYaSpTrNk) | Hands-On Review | First-hand Chinese walkthrough testing voice responsiveness and real-time Mac app navigation. |
| [**OpenAI Skydive 实测：这就是锤子 TNT 梦想中的自己！**](https://www.youtube.com/watch?v=w_qSAdzX8Xw) `[ZH]` | YouTube | Hands-On Review | 16-minute Chinese hands-on test comparing Skydive's voice-driven OS interaction to past voice-desktop visions. |
| [**11 分钟看懂 OpenAI Skydive：8 大官方演示 Demo 拆解**](https://www.bilibili.com/video/BV1PjUPzZESY/) `[ZH]` | Bilibili / [YouTube](https://www.youtube.com/watch?v=MVLjt9zuL4k) | Official Demo Breakdown | Detailed breakdown of all 8 official launch demos and how each interaction pattern works. |
| [**OpenAI Skydive 深度实测：话没说完鼠标就已开始行动**](https://www.youtube.com/watch?v=xnoo6TJWm2Q) `[ZH]` | YouTube | Hands-On Review | Deep dive testing mid-sentence execution and live voice interruption across macOS apps. |
| [**晓辉博士：语音指挥 Mac 订票、装软件与规划 CES 行程**](https://www.youtube.com/watch?v=YLgachxBf2Q) `[ZH]` | YouTube | Travel & Setup | Booking tickets, installing software, and planning a trip end-to-end by voice. |

### 🎮 Gaming & High-Speed Stress Tests

| Showcase | Platform | Game / Stress Test | Highlights |
|:--|:--|:--|:--|
| [**Building the Millennium Falcon in Minecraft in Minutes**](https://www.pcworld.com/article/3314025/i-asked-skydive-to-build-the-millenium-falcon-in-minecraft-it-was-done-in-minutes.html) `[EN]` | PCWorld | Minecraft | Ben Patterson tasks Skydive with constructing the Millennium Falcon live in Minecraft. |
| [**ChatGPT Skydive Is Blowing My Mind (It Can Play Video Games)**](https://www.youtube.com/watch?v=2lDQHLyMngI) `[EN]` | YouTube | Live Gaming | Peter Yang tests Skydive's real-time reaction speed and decision-making in video games. |
| [**Skydive Won a Game of League. It Also Died 11 Times**](https://www.youtube.com/watch?v=rIApDtPT3dM) `[EN]` | YouTube | League of Legends | Hilarious real-time MOBA stress test demonstrating both fast continuous perception and current micro-control limits. |
| [**OpenAI 新出的 Skydive 好离谱！动嘴就能打游戏、剪视频**](https://www.bilibili.com/video/BV1yAUTzPEvY) `[ZH]` | Bilibili | Gaming & Editing | Live Chinese test spanning video editing and real-time game interaction. |
| [**Skydive 玩绝区零 / 拍卖大亨完成每日**](https://www.bilibili.com/video/BV1vjUNz2EoD) · [**玩原神完成每日**](https://www.bilibili.com/video/BV1qVUNzUEhP) `[ZH]` | Bilibili | Zenless Zone Zero / Genshin Impact | Testing whether Skydive can autonomously navigate game UIs to clear daily quests. |

### 🤖 Embodied AI & Robotics (X & Xiaohongshu)

One of the most surprising viral trends on **X** and **Xiaohongshu** is robotics researchers pointing Skydive at multi-camera teleoperation dashboards and MuJoCo/RoboDojo simulators to control physical and simulated robot arms zero-shot! *(See [Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics) for 75+ entries.)*

| Showcase | Platform | Setup | Highlights |
|:--|:--|:--|:--|
| [**ARXbot Dual-Arm Fruit Manipulation**](https://x.com/ARXrobotics/status/2132931639974273124) `[EN]` | X (Twitter) | Physical Dual Arm | ARX Robotics tests Skydive on bimanual fruit manipulation through a visual control UI. |
| [**Voice-Guided Pick and Place**](https://x.com/joshgruenstein/status/2132690652102037679) `[EN]` | X (Twitter) | Physical Dual Arm | Real-time voice-initiated pick-and-place using a multi-camera hardware control interface. |
| [**Assemble a Gift Box (Self-Correcting Errors)**](https://x.com/nikhilabm/status/2132725993974743377) `[EN]` | X (Twitter) | Physical Dual Arm | Skydive clicks browser teleop controls to assemble a gift box and recovers from a mid-task mistake. |
| [**Switch from Red to Yellow Mid-Stack**](https://x.com/aravindr93/status/2132662449820336511) `[EN]` | X (Twitter) | Simulation · Single Arm | Operator redirects the target block color mid-tower via live steering ([author notes](https://x.com/aravindr93/status/2132674345583739225)). |
| [**Assemble a Server (RAM into Slot B2)**](https://www.xiaohongshu.com/explore/6b20c01f000000001203d729) `[ZH/EN]` | Xiaohongshu / [X](https://x.com/YusenTheBot/status/2132692381476753865) | Simulation · Single Arm | Guided server RAM installation while tracking an on-screen checklist. |
| [**Mobile Dual-Arm Bottle Handoff**](https://www.xiaohongshu.com/explore/6b21523a0000000009015eb0) `[ZH]` | Xiaohongshu | Physical Dual Arm | Real hardware dual-arm grasp attempt around a bottle at a table edge. |
| [**Drive a Mobile Base While Moving Both Arms**](https://www.xiaohongshu.com/explore/6b215b53000000000401aeea) `[ZH]` | Xiaohongshu | Physical Mobile + Dual Arm | Coordinating wheeled base, torso, and two arms in a home setting; notes network latency & IK constraints. |
| [**Grasping Recovery with Wrist View (THU)**](https://www.xiaohongshu.com/explore/6b212a42000000000f02bc48) `[ZH]` | Xiaohongshu | Simulation | Comparing paused vs. real-time simulation: Skydive switches to wrist camera to recover a missed grasp. |
| [**Put a Block in a Drawer and Close It**](https://www.xiaohongshu.com/explore/6b210103000000002503bf82) `[ZH]` | Xiaohongshu | Simulation · Dual Arm | Bimanual coordination: one arm opens the drawer while the other inserts a red cube and closes it. |
| [**Skydive on a Real JAKA Robotic Arm**](https://www.xiaohongshu.com/explore/6b20e0ee000000000901e750) `[ZH]` | Xiaohongshu | Physical Single Arm | Three camera views following a physical JAKA arm moving a bowl onto a plate. |
| [**OpenAI Skydive 真正吓坏的，其实是具身智能**](https://www.bilibili.com/video/BV1v8UuzWEwo) `[ZH]` | Bilibili | Commentary | Analysis of why real-time streaming GUI agents triggered huge debate in the embodied AI community. |

### 💬 Community Discussions (HN, Reddit, X, V2EX)

- **Hacker News (1,669+ pts · 1,441+ comments):** [Skydive Launch Discussion](https://news.ycombinator.com/item?id=50895017) — Deep engineering debates on streaming inference, macOS permissions, latency, and privacy.
- **X (Twitter) Threads:** [Federico Viticci early hands-on with `@AriX` & `@thsottiaux`](https://x.com/viticci/status/2132551268878975349) · [Livestream Best Demos Thread (`@amjustadam`)](https://x.com/amjustadam/status/2132580367550783709)
- **Reddit (`r/LocalLLaMA`):** [Why Skydive convinced users that local inference is essential](https://www.reddit.com/r/LocalLLaMA/comments/1yl3npa/skydive_is_amazing_enough_to_convince_me_once_and/) · [Open-source Skydive builders megathread](https://www.reddit.com/r/LocalLLaMA/comments/1yl1xyt/let_us_know_if_youre_building_an_open_source/)
- **V2EX `[ZH]`:** [有人试用 OpenAI Skydive 吗？言出法随！贾维斯时代！就是太太太费额度了](https://www.v2ex.com/t/1264742) — Candid Chinese developer feedback on UX vs. quota burn.

---

## 📰 Reviews, Guides & Media

### English `[EN]`

| Publication / Author | Title | Focus |
|:--|:--|:--|
| **MacStories** *(Federico Viticci)* | [OpenAI's Skydive Redefines Computer Use, Again](https://www.macstories.net/stories/openais-skydive-redefines-computer-use-again/) | Pre-launch briefing & hands-on impressions with OpenAI's Ari Weinstein (Workflow/Shortcuts co-creator) & Thibault Sottiaux. |
| **Platformer** *(Casey Newton)* | [OpenAI's Skydive feels like the future](https://www.platformer.news/openais-skydive-feels-like-the-future/) | Product analysis of voice-first computing and what changes when software becomes steerable in real time. |
| **Every** | [Let Skydive Operate Your Mac at the Speed of Conversation](https://every.to/let-skydive-operate-your-mac-at-the-speed-of-conversation) | In-depth Vibe Check review covering strengths, quirks, and real workflow fit. |
| **The Verge** *(Emma Roth)* | [OpenAI claims ChatGPT will use your computer faster than you can with Skydive](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use) | Launch coverage, availability constraints, and macOS integration details. |
| **TechCrunch** *(Tim Fernholz)* | [OpenAI's Skydive offers high-speed voice-controlled computer use](https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/) | Overview of technology, business tiers, and competitive positioning. |
| **Fast Company** *(Mark Sullivan)* | [Skydive AI model release](https://www.fastcompany.com/91658001/openai-skydive-ai-model-release) · [Did OpenAI just eat Apple's lunch?](https://www.fastcompany.com/91658591/did-openai-just-eat-apples-lunch) | Behind-the-scenes on OpenAI's Frontier Interfaces team and strategic tension with Apple on macOS. |
| **Axios** *(Ina Fried)* | [Could transform how we use computers](https://www.axios.com/2026/12/14/openai-skydive-speech-computing) · [My first day with Skydive](https://www.axios.com/2026/12/15/openai-skydive-review-future-computing) | Launch report + day-one real-world test drive. |
| **9to5Mac** *(Zac Hall)* | [OpenAI launches Skydive, a new way to control your Mac by voice](https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/) | Mac-focused walkthrough of permissions, UI placement, and system requirements. |
| **THE DECODER** | [OpenAI launches Skydive to let ChatGPT control computers via live video](https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/) | Technical summary of live video streaming, OSWorld 2.1 numbers, and pricing tiers. |
| **DataCamp** *(Matt Crabtree)* | [What Is OpenAI Skydive? ChatGPT's Computer-Use Agent Explained](https://www.datacamp.com/blog/openai-skydive) | Beginner-friendly explainer comparing Skydive against competing desktop agents. |
| **Flavio Copes** | [How to use ChatGPT Skydive to control your Mac](https://flaviocopes.com/skydive/) | Practical step-by-step Mac setup & daily usage guide. |
| **Eddie AI** | [How to Use Skydive in ChatGPT for Video Editing: Setup, Prompts and Limits](https://www.heyeddie.ai/learn/eddie/chatgpt-skydive-video-editing) | Prompting patterns and workflow limits specifically for NLE video editors. |
| **Ahmet Balaman** | [ChatGPT Skydive Tested: What Worked in 14 Tasks](https://ahmetbalaman.com/en/blog/chatgpt-skydive-hands-on-what-it-can-do-en/) | Structured 14-task benchmark detailing successes and failure modes. |
| **LLM Threats** | [How to let ChatGPT Skydive or Claude use your computer safely](https://llmthreats.com/guides/chatgpt-computer-use-agent-safety) | Practical OpSec guide covering OS isolation, approvals, and kill-switches. |

### Chinese `[ZH]`

| Publication / Author | Title | Focus |
|:--|:--|:--|
| **机器之心** | [刚刚，OpenAI Skydive 颠覆 AI 操控电脑！随时叫停，速度狂飙 26 倍](https://www.jiqizhixin.com/articles/2026-12-15-2) | Comprehensive launch breakdown, benchmarks, and technical highlights. |
| **凤凰网科技 / 差评** | [实测 Skydive 之后，我宣布 GPT 永远是我哥们](https://tech.ifeng.com/c/8yt2wwb21PQ) | Entertaining hands-on stress test across Password Game, cross-app tasks, and creative apps. |
| **什么值得买** | [Skydive 能替你做哪些电脑工作？哪些场景现在还不好用](https://post.smzdm.com/p/a5r0rvmk/) | Balanced evaluation of where Skydive shines vs. where it still struggles. |
| **Frank Chiu** | [OpenAI Skydive 是什麼？用法與額度完整解析](https://frankchiu.io/ai-chatgpt-skydive/) | Clear Traditional Chinese overview of features, setup, and quota math. |

---

## 🧠 Best Practices & Safety Playbook

Distilled from OpenAI's official docs, the GPT-6.1 Terra System Card, and early power-user testing:

### 1. Quota & Credit Hygiene (Don't Burn Usage on Silence!)
- **Always mute or quit when idle:** Background listening **counts toward your weekly allowance even when you aren't speaking**. Click the **waveform** (or mute mic) between tasks, and remember clicking `X` only minimizes Skydive — right-click the Dock icon → **Quit** when done.
- **Pair with a local wake word:** Tools like [`hey-skydive`](https://github.com/casperamy/hey-skydive) or [`skywake`](https://github.com/wjayesh/skywake) let you keep Skydive disconnected between requests and resume hands-free without burning background minutes.
- **Reserve `Fastest` (Pro 500) for high-tempo sessions:** `Fastest` consumes shared allowance ~9× quicker (`2.7 hrs/week` vs `25 hrs/week`, or `500 credits/min` vs `50 credits/min`). Stay on **Default** for everyday tasks and toggle **Fastest** only for rapid interactive editing.
- **Watch the 50% pause & auto-reload:** Skydive automatically pauses once at 50% of your 5-hour or weekly limit. On ChatGPT Business, configure a monthly cap on **Automatic reload** in Workspace Billing so runaway sessions don't trigger unexpected credit top-ups.

### 2. High-Leverage Interaction & Steering Patterns
- **"Guide first, act second" for unfamiliar apps:** Ask *"Show me where to turn on layer masks"* first — Skydive will draw on-screen circles/annotations without touching your files. Once confirmed, follow up with *"Go ahead and apply it for me."*
- **Switch seamlessly between voice & text (`Command + D`):** Speak for fast high-level steering, and press `Command + D` to type exact file paths, URLs, code snippets, or proper nouns accurately (or when in an open-plan office).
- **Tune Action Speed independently of Model Speed:** In `Settings → Integrations → Skydive`, set **Action Speed** to **Deliberate** when working in delicate apps (finance, email, design) so you can watch every click and steer before mistakes happen, even while keeping Model Speed high.
- **Write durable Custom Instructions:** Add rules in `Settings → Integrations → Skydive → Custom instructions` such as:
  - *"Use Apple Mail instead of Gmail; always ask before clicking Send."*
  - *"Never delete files permanently or run destructive terminal commands without verbal confirmation."*
  - *"Prefer dark-background overlays with large font when annotating."*
- **Think of Skydive as a live co-pilot, not a fire-and-forget daemon:** Stay present to steer mid-sentence; move your physical mouse anytime to take over instantaneously, or double-tap `Esc` to abort.

### 3. Security, Privacy & Isolation (OpSec)
- **Use a dedicated macOS user account or clean browser profile:** Many security-conscious users create a separate macOS user account for desktop-agent work so Skydive never sees personal banking tabs, password managers (1Password/Bitwarden), SSH keys, or production cloud consoles.
- **Beware visual prompt injection:** Malicious text hidden on untrusted webpages, emails, or chats could attempt to hijack an agent reading your screen. Keep sensitive apps minimized or closed when browsing untrusted sites with Skydive active.
- **Audit macOS privacy permissions:** Periodically review **System Settings → Privacy & Security** (`Screen Recording`, `Accessibility`, `Microphone`) and disable permissions when you aren't actively using desktop automation.
- **Understand data retention:** OpenAI states it does **not** retain or train on raw screen video or microphone audio from Skydive, though transcripts, text summaries, and action logs may be retained if safety checks flag a concern. Avoid displaying secrets, recovery phrases, or private API keys on screen while connected.

---

## 🤝 Contributing

Contributions are warmly welcome! Whether you found a great open-source project, a creative use case on X / YouTube / Xiaohongshu / Bilibili, a benchmark, or a battle-tested workflow tip:

1. Fork this repository (`Ruiqi-Yan/Awesome-Skydive`).
2. Add your verified resource to the appropriate section in `README.md` with a concise, factual description and working link.
3. Open a Pull Request!

<div align="center">
  <sub>If this list helped you explore OpenAI Skydive, consider giving it a ⭐!</sub>
</div>
