<div align="center">

# 🎙️ The Podium

**Spin a topic. Research it. Speak on it.**  
*A zero-dependency, single-file web studio for practicing impromptu and researched public speaking.*

[![Live Demo](https://img.shields.io/badge/demo-live_on_GitHub_Pages-e2925a?logo=githubpages&logoColor=white)](https://ahmed-itsme.github.io/the-podium.html/)
![HTML5](https://img.shields.io/badge/Single_File-HTML5_%2F_CSS3_%2F_JS-E34F26?logo=html5&logoColor=white)
![Gemini API](https://img.shields.io/badge/AI_Topics-Gemini_2.0_Flash-4285F4?logo=googlegemini&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-68cdbd)
[![License: MIT](https://img.shields.io/badge/license-MIT-10b981)](LICENSE)

[**🚀 Launch Live App**](https://ahmed-itsme.github.io/the-podium.html/) · [**How It Works**](#-speaking-flow) · [**Setup Guide**](#-quick-start--api-key-setup) · [**Report an Issue**](https://github.com/AHMED-itsme/the-podium.html/issues)

</div>

---

## Overview

**The Podium** is a distraction-free speaking gym packaged inside a single self-contained `index.html` file. Pick from **18 curated subject categories**, spin an AI-generated thought-provoking prompt (like *"Costly Signaling"* or *"The Ostrich Effect"*), dive into a timed **Research** sprint, catch your breath during the **Transition** stage, and deliver a timed **Speech** with live browser microphone recording so you can download and review your delivery.

---

## 🔄 Speaking Flow

```mermaid
flowchart LR
    A["1. Spin Topic\n(18 Categories + AI Roulette)"] --> B["2. Research Sprint\n(1–60 min SVG Ring Timer)"]
    B --> C["3. Stage Transition\n(Prepare to Take the Mic)"]
    C --> D["4. Speaking Round\n(1–10 min Timer + Mic Recording)"]
    D --> E["Save Favorite Topic\n& Download .webm Audio"]
```

---

## ✨ Key Features

| Feature | Details |
| :--- | :--- |
| **AI Topic Roulette** | Generates concise, concrete 2–6 word speaking prompts using **Google Gemini 2.0 Flash** (in-browser) or **Groq Llama 3.3 70B** (via proxy), automatically avoiding your 8 most recent topics. |
| **18 Practice Categories** | General, Personal Finance, Entrepreneurship, Startups, Tech & AI, Fitness, Nutrition, Productivity, History, Literature, Philosophy, Psychology, Science, Pop Culture, Relationships, Environment, Ethics, and Travel. |
| **Tactile Slot-Machine UX** | Animated word-flicker draw paired with procedural **Web Audio API** sound synthesis (clicks, roulette ticks, and timer chimes — zero external audio files, with a one-click mute option). |
| **Configurable Ring Timers** | Smooth animated SVG progress rings for both the **Research** phase (`1–60 min`) and **Speaking** phase (`1–10 min`). |
| **Built-In Voice Recorder** | Uses the browser `MediaRecorder` API during your speaking round with a live recording indicator and one-click `.webm` audio export (`<topic-slug>.webm`). |
| **Local History & Favorites** | Save memorable topics to the slide-over **History** drawer, star favorites to pin them at the top, and click any saved prompt to jump straight back on stage. |
| **100% Client-Side Privacy** | Zero build step, zero npm packages, and zero backend tracking — your settings, history, and API key stay exclusively in your browser's `localStorage`. |

---

## 🚀 Quick Start & API Key Setup

### Option 1 — Use Live in Your Browser
1. Open [**https://ahmed-itsme.github.io/the-podium.html/**](https://ahmed-itsme.github.io/the-podium.html/).
2. Click the **Settings (⚙️)** button in the top-right corner.
3. Under **Topic generation**, select **Gemini** and paste a free API key from [**Google AI Studio**](https://aistudio.google.com/apikey).
4. Adjust your preferred **Speech** (`1–10 min`) and **Research** (`1–60 min`) durations, click **Done**, and hit **Spin**!

### Option 2 — Run Locally (Offline / Zero Server)
Because the entire app lives in a single HTML file with zero build tooling:

```bash
git clone https://github.com/AHMED-itsme/the-podium.html.git
cd the-podium.html
```

Open `index.html` directly in any modern browser (or serve via `npx serve .` so `navigator.mediaDevices.getUserMedia` has a `localhost` secure context for microphone recording).

---

## 🛠️ Tech Highlights

- **Typography & Editorial Aesthetic**: Warm dark-forest & amber palette (`Fraunces` display serif, `Inter` UI sans, `Space Mono` timers).
- **Native Web APIs**:
  - `Web Audio API` (`AudioContext` oscillators for UI clicks, spin ticks & completion tones)
  - `MediaStream Recording API` (`MediaRecorder` → downloadable `audio/webm` blobs)
  - `Web Storage API` (`localStorage` persistence for timers, API provider, and starred history)
  - Responsive mobile & desktop layout with inline SVG icons and animated `stroke-dashoffset` progress rings.

---

## 📄 License

Created by [**AHMED-itsme**](https://github.com/AHMED-itsme) · Distributed under the [MIT License](LICENSE).
