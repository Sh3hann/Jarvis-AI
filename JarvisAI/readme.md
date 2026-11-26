<div align="center">

# JARVIS AI
### The Autonomous Multimodal Personal AI Desktop Operating Layer

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12+" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY--NC%204.0-orange?style=for-the-badge" alt="License: CC BY-NC 4.0" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Commercial%20Sale-Prohibited-red?style=for-the-badge" alt="Commercial Sale Prohibited" /></a>
  <a href="https://github.com/Sh3hann/Jarvis-AI"><img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-blue?style=for-the-badge&logo=linux&logoColor=white" alt="Cross-Platform" /></a>
  <a href="https://ai.google.dev/"><img src="https://img.shields.io/badge/Core%20AI-Gemini%20Live%20API-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini Live API" /></a>
</p>

> **"Hear. See. Speak. Think. Act."**
>
> *Jarvis AI is an autonomous, cross-platform personal AI operating layer that runs natively on your machine — combining low-latency voice streaming, real-time vision understanding, persistent memory, desktop automation, developer tooling, and phone communication in a single companion.*

**Zero Subscriptions • 100% Local Configuration • Zero Cloud Telemetry • Local-First Privacy**

---

</div>

> [!CAUTION]
> ### STRICT LEGAL & OWNERSHIP NOTICE: NON-COMMERCIAL USE ONLY
> **This software is licensed under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).**
> - **CANNOT BE SOLD**: You **CANNOT** sell, resell, lease, sublicense, commercialize, or charge any fees for this software, its source code, compiled binaries, or derivative works under any circumstances.
> - **NO COMMERCIAL PACKAGING OR BUNDLING**: You cannot bundle Jarvis AI into paid commercial hardware units, software packages, or paid courses.
> - **NO PAID SAAS OR CLOUD HOSTING**: You cannot host this project as a paid cloud platform or paid API service.
> - **FULL SOLE OWNERSHIP**: All architectural rights, codebases, and intellectual property belong exclusively to **[Sh3hann](https://github.com/Sh3hann)**. Any permitted personal or educational redistribution must prominently retain all copyright notices, license terms, and attribution to **Sh3hann**.

---

## Table of Contents

- [What is Jarvis AI?](#what-is-jarvis-ai)
- [Desktop HUD & Dynamic Island Experience](#desktop-hud--dynamic-island-experience)
- [System Architecture](#system-architecture)
- [Core Capabilities](#core-capabilities)
  - [Real-Time Voice & Speech Engine](#real-time-voice--speech-engine)
  - [Vision & Screen Intelligence](#vision--screen-intelligence)
  - [Autonomous Computer Automation](#autonomous-computer-automation)
  - [Persistent Hierarchical Memory](#persistent-hierarchical-memory)
  - [Developer Agent & Sandbox](#developer-agent--sandbox)
  - [Extensible Plugin Ecosystem](#extensible-plugin-ecosystem)
  - [Zero-Trust Security Gate](#zero-trust-security-gate)
- [Installation & Setup Guide](#installation--setup-guide)
- [Configuration & Safe Credential Setup](#configuration--safe-credential-setup)
- [Limitations & Boundaries](#limitations--boundaries)
- [Showcasing & Attribution](#showcasing--attribution)
- [Feedback & Support](#feedback--support)
- [License & Ownership](#license--ownership)

---

## What is Jarvis AI?

Most AI tools are confined to browser tabs or stateless chat boxes. **Jarvis AI** operates as an **autonomous layer directly on your desktop**:

1. **Native OS Presence**: Runs locally on Windows, macOS, or Linux with a responsive desktop HUD interface.
2. **Multimodal Sensory Awareness**: Streams microphone audio in real time, inspects active desktop screens, and accesses webcam feeds on demand.
3. **Hands-On Execution**: Controls applications, automates keyboard and mouse input, runs sandboxed scripts, manages files, and navigates websites.
4. **Persistent Long-Term Memory**: Stores facts, habits, preferences, and session reflections in a local SQLite database across sessions.
5. **Privacy First**: API credentials, personal memories, and local files remain isolated on your own machine.

---

## Desktop HUD & Dynamic Island Experience

JARVIS combines a native **Neural Orb desktop HUD** (with live controls, mission transcript, and local audit status) with an OLED **Dynamic Island** floating top pill:

<div align="center">

### 1. Neural Orb HUD, Controls & Live Telemetry
<img src="docs/images/jarvis-neural-orb-hud.png" alt="JARVIS AI Neural Orb HUD and Dynamic Island" width="900" />

*Full desktop interface featuring the Neural Orb visualization, quick controls drawer, live mission transcript, and floating Dynamic Island pill.*

<br />

### 2. Minimalist JARVIS Core & Command Interface
<img src="docs/images/jarvis-logo-hud.png" alt="JARVIS AI Core Logo Interface" width="900" />

*Clean core interface with live microphone status, sleep/interrupt controls, and direct natural-language command bar.*

</div>

---

## System Architecture

```mermaid
graph TD
    User(["User: Voice / Typing / Screen / Commands"]) <--> HUD["Jarvis Native Desktop Interface (PyQt / QML)"]
    HUD <--> AudioEngine["Real-Time Audio Engine & Gemini Live WebSockets"]
    HUD <--> VisionEngine["Screen Capture & Vision Analysis"]
    HUD <--> SecGate{"Security Gate & Sandbox\n(Confirmation + Voice ID + Path Guard)"}

    SecGate --> Automation["Desktop Automation\n(Mouse/Keyboard, File I/O, App Launching)"]
    SecGate --> DevAgent["Developer Agent\n(Sandboxed Execution, Test Runner, Shell)"]
    SecGate --> Plugins["Plugins\n(Gmail, Calendar, Phone Handoff, Smart Home)"]
    SecGate --> LLMClient["Multi-Model Router\n(Gemini Live / GPT / Claude)"]

    Automation <--> Memory["Persistent Memory Engine\n(Local SQLite + HMAC Audit + Vector Search)"]
    DevAgent <--> Memory
    Plugins <--> Memory
    LLMClient <--> Memory
```

---

## Core Capabilities

### Real-Time Voice & Speech Engine
- **Low-Latency Gemini Live Streaming**: Connects directly to Google's Gemini Live API over bi-directional WebSockets for responsive spoken dialogue.
- **Offline Wake-Word Detection**: Listens locally for `"Hey Jarvis"` without streaming idle background audio to cloud servers.
- **Live Spoken Interruption**: Speak over Jarvis while answering to halt output and issue a new command.
- **Biometric Voice ID**: Gates sensitive commands behind your voice signature using native OS credential storage (Windows DPAPI, macOS Keychain, Linux Secret Service).
- **Customizable Voices & Personalities**: Switch between Gemini voice profiles (Puck, Charon, Aoede, Fenrir, Kore) and response styles.

### Vision & Screen Intelligence
- **Live Desktop Window Inspection**: Inspect open code, error dialogs, spreadsheets, or documents on your screen.
- **Document & Image Analysis**: Summarize and extract key details from PDFs, screenshots, and charts.
- **Webcam Support**: Point physical objects or handwritten notes to your webcam for visual assistance.

### Autonomous Computer Automation
- **Application Control**: Launch, focus, switch, and close desktop apps (VS Code, Chrome, Spotify, etc.).
- **Mouse & Keyboard Automation**: Trigger shortcuts, fill forms, and interact with UI controls.
- **File System Management**: Search files, organize folders, and inspect workspace contents within guarded directories.
- **Web Browsing**: Automate web lookups and article extraction via Playwright.
- **Media Controls**: Control Spotify, YouTube, and Netflix playback with voice commands.

### Persistent Hierarchical Memory
- **Episodic, Semantic & Autobiographical Store**: Remembers coding conventions, preferences, and project context across sessions.
- **Local SQLite Engine**: Persists memory locally (`memory/long_term.db`) with audit verification.
- **Memory Reflection & Consolidation**: Distills daily interactions into structured long-term entries.

### Developer Agent & Sandbox
- **Coding & Debugging**: Generates scripts, writes tests, and diagnoses syntax or runtime issues.
- **Process-Containment Sandbox**: Runs generated code in an isolated temporary environment with memory limits, timeouts, and stripped environment variables.
- **Self-Healing Diagnostics**: Inspects runtime health and dependency checks with approval gating.

### Extensible Plugin Ecosystem
- **Google Workspace**: Search and draft Gmail messages and manage Google Calendar events.
- **Phone Handoff & Voicemail**: Integrates with Twilio to handle calls and transcribe voicemails.
- **Smart Home & IoT**: Control smart lighting and appliances via Tuya and MQTT.
- **Interactive Quizzer**: Voice-driven topic quizzes for study and practice.

### Zero-Trust Security Gate
- **Approval-Gated Sensitive Operations**: File deletion, system changes, outbound emails/messages, and arbitrary shell execution require explicit confirmation.
- **Tamper-Evident HMAC Audit Ledger**: Logs tool calls and approvals into an HMAC-authenticated ledger (`security/audit_log.jsonl`).
- **Path Guard**: Prevents AI tool calls from reading sensitive paths (`.ssh`, `config/api_keys.json`).

---

## Installation & Setup Guide

### 1. System Prerequisites
- **OS**: Windows 10/11, macOS 12+, or Linux (Ubuntu 20.04+, Debian, Fedora)
- **Python**: `3.11` – `3.13` (**Python 3.12** recommended)
- **Hardware**: Microphone and speakers/headphones (webcam optional)
- **Git**: Installed and available in `PATH`

### 2. Clone the Repository
```powershell
git clone https://github.com/Sh3hann/Jarvis-AI.git
cd Jarvis-AI\JarvisAI
```

### 3. Create a Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```
*(If PowerShell blocks script execution, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first.)*

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install Dependencies
```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

*(Optional, for browser automation)*
```powershell
python -m playwright install
```

### 5. Run Jarvis
```powershell
python main.py
```

On Windows, you can also launch Jarvis using [`run_jarvis.bat`](run_jarvis.bat) from the repository root (or inside `JarvisAI/`).

---

## Configuration & Safe Credential Setup

Jarvis uses local config files excluded by `.gitignore` so secrets are never committed.

### 1. Core API Keys
Copy the template file:
```powershell
Copy-Item config\api_keys.example.json config\api_keys.json
```
*(macOS/Linux: `cp config/api_keys.example.json config/api_keys.json`)*

Add your Gemini API key (get one from [Google AI Studio](https://aistudio.google.com/)):
```json
{
    "gemini_api_key": "YOUR_GEMINI_API_KEY_HERE",
    "os_system": "windows",
    "ai_provider": "gemini",
    "assistant_name": "JARVIS"
}
```

Or configure environment variables using `.env.example` as a reference.

### 2. Optional Integrations
- **Google Workspace (Gmail & Calendar)**: Copy `config/google_credentials.example.json` to `config/google_credentials.json` and add your OAuth Client ID and Secret.
- **Telephony & Twilio**: Configure Twilio credentials in `config/api_keys.json` or `.env`.

---

## Limitations & Boundaries

1. **Internet Access**: Real-time Gemini Live streaming and web search require network connectivity (wake-word detection runs offline).
2. **Process Sandbox**: Uses process-level isolation (timeouts, memory limits, stripped env), not hardware virtualization/Docker.
3. **API Quotas**: Subject to third-party provider rate limits.
4. **Audio Quality**: Mic hardware quality and acoustic echo cancellation affect interruption sensitivity.
5. **User Privileges**: Always run under a standard user account rather than Administrator / root.

---

## Showcasing & Attribution

If you demo, showcase, or share a setup built with Jarvis AI, please attribute:
- **GitHub**: [@Sh3hann](https://github.com/Sh3hann)
- **Repository**: [github.com/Sh3hann/Jarvis-AI](https://github.com/Sh3hann/Jarvis-AI)

---

## Feedback & Support

- **Bug Reports & Feature Requests**: Open an issue on [GitHub Issues](https://github.com/Sh3hann/Jarvis-AI/issues).
- **Security Issues**: Please review [SECURITY.md](SECURITY.md) before reporting vulnerabilities.
- **Direct Contact**: `akilshehan760@gmail.com`

---

## License & Ownership

- **Created & Maintained by**: **[Sh3hann](https://github.com/Sh3hann)**
- **Copyright**: © 2026 **Sh3hann**. All rights reserved.

Licensed under the **Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)**.

> [!CAUTION]
> **Strictly Non-Commercial & Educational Use Only:** Selling, sublicensing, paid bundling, or deploying as a commercial SaaS/hosted service is strictly prohibited. Any permitted personal or educational redistribution must retain all copyright notices, license terms, and attribution to **Sh3hann**. See [LICENSE](LICENSE) for full legal terms.

---

<div align="center">

Crafted by **[Sh3hann](https://github.com/Sh3hann)**

</div>
