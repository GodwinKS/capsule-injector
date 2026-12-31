# 💊 Gemini Capsule Injector

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Chrome%20%7C%20Brave-blue)
![Manifest](https://img.shields.io/badge/Manifest-V3-orange)
![API](https://img.shields.io/badge/API-Gemini%202.5%20Pro-4285F4)

A lightweight Chrome/Brave extension (Manifest V3) that condenses large codebase files, documents, and long AI conversations into a compact, structured **"context capsule"** via the Gemini 2.5 Pro API—then injects it directly into Claude's chat interface without manual copy-paste friction.

## 🎥 Demo

![Capsule Injector Demo](demo.gif)

---

## 🧠 Why I Built This & How It Works

Context windows and API/message token limits are major bottlenecks during AI-assisted coding. Feeding raw codebases or moving a long debugging thread from one AI tool to another quickly hits message caps and wastes tokens.

**Gemini Capsule Injector** automates context transfer in three stages:
1. **Ingest & Encode:** Reads selected files or conversation context using Base64 and MIME-type handling.
2. **Compress with Resilience:** Sends payloads to the **Gemini 2.5 Pro API** through a multi-tier retry queue to condense noisy text into a dense, structured context capsule.
3. **Inject Reliably:** Uses DOM `MutationObserver` hooks to watch Claude's dynamically rendered web interface and inject the capsule directly into the prompt box once the DOM is ready.

```mermaid
flowchart LR
    Input["Files / Codebase / Chat Context"] --> Ingest["File Ingestion (Base64 & MIME Handling)"]
    Ingest --> Queue["Multi-Tier Retry Queue"]
    Queue --> Gemini["Gemini 2.5 Pro API (Context Compression)"]
    Gemini --> Capsule["Structured Context Capsule"]
    Capsule --> Observer["DOM MutationObserver"]
    Observer --> Claude["Claude Chat Interface Injection"]
```

### Key Engineering Decisions
- **DOM `MutationObserver` Over Fragile Timers:** Modern AI web apps re-render chat inputs dynamically. Observing DOM mutations ensures the extension detects and populates Claude's input elements reliably instead of breaking on hardcoded delays.
- **Multi-Tier Retry Queue:** Handles transient API failures and rate limits gracefully so large file-compression jobs don't fail silently mid-transfer.
- **Base64 & MIME File Ingestion:** Standardizes multi-format file inputs cleanly before sending them to the Gemini API.
- **Manifest V3 Native:** Runs as a lightweight browser extension with zero external backend server required.

---

## ⚡ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Extension Standard** | Chrome Extension (Manifest V3) — Compatible with Chrome & Brave |
| **Core Language** | JavaScript, HTML, CSS |
| **AI Compression Engine** | Google Gemini 2.5 Pro API |
| **DOM Automation** | Native `MutationObserver` API |
| **File Processing** | Base64 Encoding & MIME-Type Detection |

---

## 🚀 Installation & Setup (Load Unpacked)

### Prerequisites
- Google Chrome or Brave Browser
- A Google Gemini API key ([Google AI Studio](https://aistudio.google.com/))

### 1. Clone the Repository
```bash
git clone [https://github.com/GodwinKS/capsule-injector.git](https://github.com/GodwinKS/capsule-injector.git)
cd capsule-injector
```

### 2. Load into Chrome / Brave
1. Open `chrome://extensions` (or `brave://extensions`).
2. Toggle **Developer mode** ON in the top-right corner.
3. Click **Load unpacked** and select the cloned `capsule-injector` folder.

### 3. Configure Your API Key & Run
1. Pin **Gemini Capsule Injector** to your browser toolbar.
2. Open the extension popup and enter your **Gemini API key** *(update this line if your key is configured in a local config file instead)*.
3. Open Claude, attach your codebase files or context inside the extension, and click **Inject Capsule**.

---

## 👨‍💻 Developer

**Godwin K S** — B.Tech Computer Science & Engineering  
[LinkedIn](https://www.linkedin.com/in/godwinks) · [GitHub](https://github.com/GodwinKS)
