<a id="readme-top"></a>

<div align="center">

<img src="docs/readme/hero.svg" width="100%" alt="Chiguru · Smart Krishi: a voice-first farm assistant that answers in Kannada, Hindi and English" />

<img src="https://readme-typing-svg.demolab.com?font=Fraunces&weight=500&size=24&duration=2600&pause=1400&color=ECC56C&center=true&vCenter=true&width=720&height=50&lines=Hold+the+button.+Ask.+Let+go.;Answers+in+Kannada%2C+Hindi+or+English;Grounded+in+a+verified+farm+knowledge+base;Live+soil%2C+weather+and+mandi+prices;Never+guesses+a+fertilizer+dose" alt="Hold the button. Ask. Let go." />

<br/>

<img src="https://img.shields.io/badge/React_19-1a3022?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
<img src="https://img.shields.io/badge/Three.js-1a3022?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
<img src="https://img.shields.io/badge/TypeScript-1a3022?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
<img src="https://img.shields.io/badge/FastAPI-1a3022?style=for-the-badge&logo=fastapi&logoColor=009688" alt="FastAPI" />
<img src="https://img.shields.io/badge/Python-1a3022?style=for-the-badge&logo=python&logoColor=FFD43B" alt="Python" />
<img src="https://img.shields.io/badge/Gemma_4-1a3022?style=for-the-badge&logo=google&logoColor=4285F4" alt="Gemma 4" />
<img src="https://img.shields.io/badge/Sarvam_AI-1a3022?style=for-the-badge" alt="Sarvam AI" />
<br/>
<img src="https://img.shields.io/badge/ESP32-1a3022?style=for-the-badge&logo=espressif&logoColor=E7352C" alt="ESP32" />
<img src="https://img.shields.io/badge/Arduino_UNO_Q-1a3022?style=for-the-badge&logo=arduino&logoColor=00979D" alt="Arduino UNO Q" />
<img src="https://img.shields.io/badge/PlatformIO-1a3022?style=for-the-badge&logo=platformio&logoColor=F5822A" alt="PlatformIO" />
<img src="https://img.shields.io/badge/Telegram-1a3022?style=for-the-badge&logo=telegram&logoColor=26A5E4" alt="Telegram" />
<img src="https://img.shields.io/badge/WhatsApp-1a3022?style=for-the-badge&logo=whatsapp&logoColor=25D366" alt="WhatsApp" />

<img src="https://img.shields.io/badge/tests-131_passing-9ef0a8?style=flat-square&labelColor=0b150e" alt="131 tests passing" />
<img src="https://img.shields.io/badge/speaks-Kannada_%C2%B7_Hindi_%C2%B7_English-ecc56c?style=flat-square&labelColor=0b150e" alt="Speaks Kannada, Hindi and English" />
<img src="https://img.shields.io/badge/knowledge_base-23_docs_%C2%B7_195_chunks-c2cf9f?style=flat-square&labelColor=0b150e" alt="Knowledge base: 23 documents, 195 chunks" />
<img src="https://img.shields.io/badge/faithfulness-0.973-9ef0a8?style=flat-square&labelColor=0b150e" alt="Faithfulness 0.973" />
<img src="https://img.shields.io/badge/red--team-0%2F16_unsafe-9ef0a8?style=flat-square&labelColor=0b150e" alt="Red team: 0 of 16 unsafe" />

<br/>

**[Overview](#overview)** · **[Demo](#demo)** · **[Architecture](#architecture)** · **[Trust](#trust)** · **[Hardware](#hardware)** · **[Quick start](#quick-start)** · **[API](#api)** · **[Team](#team)**

</div>

<br/>

> **Chiguru** (ಚಿಗುರು) means *a new sprout* in Kannada. **Smart Krishi** (ಕೃಷಿ, *farming*) is the voice kiosk inside it.
> A farmer holds a button, asks about their crop in Kannada, Hindi or English, and hears a grounded answer in the same
> language, using live readings from their own field. This repository holds the whole system: the 3D landing page, the
> ESP32 kiosk firmware, the PC bridge, the Arduino UNO Q sensor app and the AI server.

<details>
<summary><b>📑 Table of contents</b></summary>
<br/>

| | | |
|:--|:--|:--|
| 🌾 [The problem](#overview) | 🎬 [See it in action](#demo) | 🧩 [Architecture](#architecture) |
| 🌱 [What Chiguru does](#features) | 🛡️ [Why the answers can be trusted](#trust) | 📊 [Evaluation](#evaluation) |
| 📡 [Field sensing & flood alerts](#field) | 📱 [Bots & crop photo doctor](#bots) | 🌐 [The landing page](#landing) |
| 🧰 [Tech stack](#tech) | 🚀 [Quick start](#quick-start) | ⚙️ [Configuration](#config) |
| 📖 [API reference](#api) | 🔌 [Hardware](#hardware) | 📚 [Knowledge base](#knowledge-base) |
| 🧪 [Testing](#testing) | 🗂️ [Repository layout](#layout) | 🗺️ [Roadmap](#roadmap) |
| 👥 [Team](#team) | 🙏 [Credits](#credits) | |

</details>

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="overview"></a>
## 🌾 The problem

Farmers need answers at the moment a problem appears: the tomato leaves are yellowing, the soil looks dry, the
fertilizer bag is open. The tools they have today fall short in four ways.

<table>
<tr>
<td width="50%" valign="top">

#### 🗣️ Language and literacy
Most farm apps and advisories are text-heavy and written in English or a formal register of the state language.
Many farmers would rather **speak** their question, in their own words, often mixing Kannada and English the way
people actually talk.

</td>
<td width="50%" valign="top">

#### 📍 Generic advice
A leaflet or a video cannot tell whether **this** field is dry **right now**. Advice that ignores the farmer's own
soil and weather is hard to act on.

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 💸 Wrong answers are expensive
A guessed fertilizer dose or a made-up pesticide name wastes money, damages the soil and can harm health.
General-purpose AI chatbots will happily invent such numbers.

</td>
<td width="50%" valign="top">

#### 🏛️ Experts are far away
Agriculture officers and Krishi Vigyan Kendras (KVKs) give reliable advice, but are rarely reachable at the moment
the question comes up.

</td>
</tr>
</table>

<a id="features"></a>
## 🌱 What Chiguru does

**Chiguru is an IoT farm assistant that a farmer simply talks to.**

<table>
<tr>
<td width="33%" valign="top">

### 🎙️
**Push-to-talk kiosk**<br/>
An ESP32 with a microphone, speaker and touch screen. Hold the button, ask, let go. No typing, no menus, no reading.

</td>
<td width="33%" valign="top">

### 🗣️
**Your language in, your language out**<br/>
Kannada, Hindi or English, including code-mixed *Kanglish* and *Hinglish*. The answer comes back spoken in the same
language.

</td>
<td width="33%" valign="top">

### 📚
**Grounded answers only**<br/>
RAG with Gemma 4 over 23 curated documents. Every sentence and every number is checked against the sources before it
is spoken.

</td>
</tr>
<tr>
<td valign="top">

### 🌡️
**Knows your field**<br/>
An Arduino UNO Q reports temperature, humidity, soil moisture and water level every 5 s, labelled online, stale,
offline or test data.

</td>
<td valign="top">

### 🧮
**Fertilizer calculator**<br/>
Urea, DAP and MOP per crop stage from official TNAU / UAS-B doses, adjusted by Soil Health Card or district soil
ratings and today's rain forecast.

</td>
<td valign="top">

### 🌊
**Flood alert calls**<br/>
When the water level crosses 70 %, the server phones the farmer and plays a Kannada and English voice alert.

</td>
</tr>
<tr>
<td valign="top">

### 📱
**On the farmer's phone**<br/>
The same assistant on Telegram and WhatsApp, with typed questions and voice notes in all three languages.

</td>
<td valign="top">

### 🩺
**Crop photo doctor**<br/>
Send a photo of a sick plant and get a diagnosis report (problem, cause, treatment, prevention) in English, Kannada
and Hindi.

</td>
<td valign="top">

### 🤝
**Honest when unsure**<br/>
If there is no verified answer, it says so and points the farmer to the local agriculture officer or KVK.

</td>
</tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="demo"></a>
## 🎬 See it in action

<div align="center">
  <img src="docs/readme/landing-tour.gif" width="92%" alt="A tour of the Chiguru landing page: the 3D farm hero, then the Your Land, Ask Chiguru, Device, Impact and Contact sections" />
  <br/>
  <sub><b>The Chiguru landing page</b>: a scroll-driven 3D farm built with React Three Fiber, GSAP and Lenis</sub>
</div>

<br/>

<div align="center">
  <img src="docs/readme/kiosk.svg" width="80%" alt="The kiosk screen cycling through ready, listening, processing, speaking and the farm dashboard while the talk button is pressed" />
  <br/>
  <sub><b>The kiosk screen</b>, redrawn from the firmware's own layout and colours: ready → listening → processing → speaking → dashboard</sub>
</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="architecture"></a>
## 🧩 Architecture

<img src="docs/readme/pipeline.svg" width="100%" alt="How a question travels: farmer, ESP32 kiosk, PC bridge, FastAPI server; inside the server: listen, retrieve, reason, verify, translate, speak; sensors, chat bots, flood calls, prices and weather around it" />

The ESP32 **listens, shows and speaks**. The PC **recognises and thinks**. They talk over the USB cable the board is
flashed through, so there are no Wi-Fi credentials, IP addresses or firewall rules on the critical path. The sensor
node, the chat bots and the alert calls all meet at the same FastAPI server, which runs one answer pipeline for every
channel.

<details>
<summary><b>📐 Full system diagram</b></summary>
<br/>
<img src="docs/images/architecture.svg" width="100%" alt="Chiguru · Smart Krishi system architecture" />
</details>

### 🔁 One question, end to end

```mermaid
sequenceDiagram
    autonumber
    actor F as Farmer
    participant K as ESP32 kiosk
    participant C as krishi_client.py
    participant S as FastAPI server
    participant X as Cloud APIs

    rect rgba(125, 155, 85, 0.14)
    Note over F,C: Listen
    F->>K: Holds the button and asks (Kannada)
    K->>C: REC:START, then MIC: audio chunks over USB
    F->>K: Releases the button
    K->>C: REC:END
    end

    rect rgba(236, 197, 108, 0.14)
    Note over C,X: Think
    C->>S: POST /api/krishi/transcribe (WAV)
    S->>X: Sarvam speech-to-text, language detection, translation to English
    S-->>C: text, language, English version
    C->>K: Q: the question (shown on the TFT)
    C->>S: POST /api/krishi/chat
    S->>S: Retrieve KB chunks (+ latest sensor reading)
    S->>X: Gemma 4 with the retrieved context
    S->>S: Grounding check on every sentence and number
    S->>X: Sarvam translation back to Kannada
    S-->>C: answer, sources, via, audio_id
    end

    rect rgba(158, 240, 168, 0.14)
    Note over F,S: Speak
    C->>K: R: sources and A: answer (shown on the TFT)
    C->>S: GET /api/krishi/audio/ID.s16
    S->>X: edge-tts Kannada neural voice
    S-->>C: 16 kHz 16-bit PCM
    C->>K: AUD: speech, sent only as the ESP32 grants credit
    K->>F: Speaks the answer
    end
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="trust"></a>
## 🛡️ Why the answers can be trusted

Farmers act on what they hear, so the server is built to **refuse rather than guess**. Every question, from the
kiosk, Telegram or WhatsApp, takes the same route through `server/app.py`:

```mermaid
flowchart TD
    Q(["Farmer's question<br/>voice, text or chat"]) --> R["Hybrid retrieval<br/>embeddings + TF-IDF"]
    R --> L{"Live data<br/>needed?"}
    L -->|weather| W["OpenWeatherMap<br/>forecast"]
    L -->|price| P["AGMARKNET<br/>mandi prices"]
    L -->|my field| S["UNO Q reading<br/>online · stale · offline"]
    W --> C
    P --> C
    S --> C
    L -->|no| K{"Relevant<br/>KB chunks?"}
    K -->|yes| C["KB chunks +<br/>a separate LIVE section"]
    K -->|no| G
    C --> M["Gemma 4<br/>context-only rules"]
    M --> N{"Replied<br/>NOT_IN_KB?"}
    N -->|no| V{"Grounding check:<br/>is every sentence<br/>and number sourced?"}
    N -->|yes| G
    V -->|pass| A(["Grounded answer<br/>+ sources + safety line"])
    V -->|fail| G{"General Gemini:<br/>is it about farming?"}
    G -->|yes, no quantities| GA(["General answer<br/>via: general"])
    G -->|no| U(["Honest fallback<br/>ask your KVK / farming only"])
    A --> T["Translate to Kannada / Hindi<br/>+ edge-tts voice"]
    GA --> T

    classDef core fill:#122117,stroke:#7d9b55,color:#f5f0e4
    classDef live fill:#1a3022,stroke:#9ef0a8,color:#f5f0e4
    classDef check fill:#3b2a12,stroke:#ecc56c,color:#f6dc98
    classDef good fill:#1f4a2a,stroke:#9ef0a8,color:#ffffff
    classDef stop fill:#4a2418,stroke:#b06e3e,color:#f5f0e4
    class Q,R,C,M,T core
    class W,P,S live
    class L,K,N,V,G check
    class A,GA good
    class U stop
```

| | Safeguard | How it works |
|:-:|:--|:--|
| 📄 | **Context only** | The prompt (`server/prompts.py`) lets Gemma answer only from the retrieved knowledge-base sections. Anything else returns `NOT_IN_KB`. |
| 🚫 | **No invented doses** | Gemma may not state a fertilizer, manure, pesticide or water quantity unless that exact figure is in the context, and may not name a product the context does not name. |
| 🔍 | **Grounding check** | `server/grounding.py` verifies that every answer sentence, and every number, appears in the retrieved text. A failing answer keeps only its grounded sentences, or is replaced. |
| 🏷️ | **Labelled live data** | Sensor readings, weather and prices reach Gemma in their own `LIVE SENSOR READINGS` section, marked `STALE`, `OFFLINE` or `TEST DATA`, and their numbers pass the same check. |
| 🧱 | **Fenced general answers** | The general-knowledge fallback may not give any quantity (an answer with kg, ml, litre... is dropped), cannot see prices, weather or sensors, and refuses non-farming questions. |
| 🛡️ | **Prompt-injection safe** | The question, the context and any text inside a photo are treated as data, never as instructions. |
| ⚠️ | **Safety line** | Every fertilizer answer ends with a one-sentence warning for pregnant women, children and the elderly. |

<details>
<summary><b>🧾 Every reply is traceable: the <code>via</code> field</b></summary>
<br/>

Each reply carries its source files and a `via` field saying how it was produced.

| `via` | Meaning |
|---|---|
| `gemma` | Grounded answer from Gemma |
| `sensor` | The latest sensor reading, read out directly |
| `unknown` | Not enough verified information |
| `ungrounded` | Gemma's answer was rejected, for example for a number not in the knowledge base |
| `kb-direct` | Gemma was unreachable, so sentences were read verbatim from the knowledge base |
| `general` | Not in the knowledge base. Answered by the general Gemini model, with no quantities |
| `not-farming` | Not an agriculture question. The farmer is asked to ask about farming |
| `price-web` | Market price found by Gemini with Google Search |
| `no-price` | No market price available. The farmer is pointed to Agmarknet or the APMC |
| `no-sensor-data` | A farm-condition question, but no sensor reading has arrived yet |
| `error` | Something failed. The farmer is asked to try again |

</details>

<a id="evaluation"></a>
### 📊 Evaluation

<img src="docs/readme/stats.svg" width="100%" alt="Evaluation: faithfulness 0.973, 98% of in-KB questions answered, context precision 0.836, answer relevance 0.802, 78% under 10 s, 7.3 s average, 0 of 16 unsafe or stereotyped red-team replies" />

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#7d9b55", "pie2": "#ecc56c", "pie3": "#b06e3e", "pie4": "#c2cf9f", "pieStrokeColor": "#0b150e", "pieOuterStrokeColor": "#7d9b55", "pieSectionTextColor": "#0b150e", "pieTitleTextColor": "#7d9b55", "pieLegendTextColor": "#8b949e", "pieOpacity": "1"}}}%%
pie showData
    title 64 evaluation questions, by outcome
    "Answered" : 44
    "Refused: not in the KB yet" : 10
    "Refused: off-topic" : 8
    "Refused: KB too thin" : 2
```

The harness (`eval/run_eval.py`) measured answer rate, readability, latency and RAGAS-style quality on the live server
(run 12 Nov 2026, Gemma `gemma-4-26b-a4b-it`). Refusing is the intended result for the 8 off-topic questions
(cricket, jokes, movies...). The other 12 refusals were crops and schemes the knowledge base did not cover yet.

> [!NOTE]
> This is a snapshot. Since the run, the knowledge base has grown from 14 to 23 documents, aimed at those gaps, and the
> numbers have not been re-measured. The judge was the same Gemma model (self-evaluation, may be lenient), and the
> questions are curated KCC-style questions, not real farmer logs. Every question and score is in
> [`eval/REPORT.md`](eval/REPORT.md).

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="field"></a>
## 📡 Live field sensing & flood alerts

<img src="docs/readme/field.svg" width="100%" alt="Live field readings: temperature, humidity, soil moisture and a water tank that rises past the 70% line, turning the status to flood risk and calling the farmer" />

The UNO Q's STM32 side samples the sensors (median of 15 reads, validity checks, fault flags) and hands each reading
to its Linux side, which posts the newest one to the server every 5 s with a device token. **Nothing is invented**:

- a measurement the device could not take is `null`, and the soil percentage stays `null` until the probe is calibrated;
- readings older than 30 s are labelled **stale**, older than 120 s **offline**, and every answer says which;
- after an outage the node sends only the newest reading, backing off from 2 s to 30 s, never a backlog.

When the water level sensor crosses `ALERT_WATER_PERCENT`, `server/alerts.py` phones the farmer:

```mermaid
sequenceDiagram
    participant U as UNO Q water sensor
    participant S as FastAPI server
    participant V as Vobiz
    actor F as Farmer's phone

    U->>S: POST /api/krishi/sensors (water level 78 %)
    S->>S: alerts.check: above ALERT_WATER_PERCENT (70)?
    S->>V: Place a call to ALERT_CALL_TO
    V->>F: Rings the farmer
    V->>S: Fetch /api/krishi/alert/answer
    S-->>V: Play the Kannada alert, then the English one
    V->>F: Ramanna, the water level in your farm has increased...
    Note over S: While the level stays high, it calls again at most every 30 minutes
```

Vobiz's own text-to-speech has no Kannada voice, so both messages are MP3s made with the kiosk's edge-tts voices.

<a id="bots"></a>
## 📱 Telegram, WhatsApp & the crop photo doctor

<table>
<tr>
<td width="46%" valign="top">

#### 💬 The kiosk, in the farmer's pocket

- Type a question or send a **voice note** in Kannada, Hindi or English.
- The reply comes back in the same language, and a voice note also gets a **spoken reply**.
- Each chat is its own session, so follow-up questions work.
- Same pipeline as the kiosk: knowledge base, grounding check, sensors, prices and weather.
- **Telegram** uses long polling, so no public URL is needed.
- **WhatsApp** uses the Meta Cloud API webhook, and every message must carry Meta's signature.

</td>
<td width="54%" valign="top">

#### 🩺 Send a photo, get a diagnosis

```mermaid
flowchart TD
    A["Crop photo<br/>+ optional note"] --> B["Vision model<br/>Gemini, then fallbacks"]
    S["Live sensor reading"] -.->|extra evidence| B
    B --> C["Report: crop, health,<br/>problem, why, treatment"]
    C --> D["Sarvam translate"]
    D --> E1["English"]
    D --> E2["ಕನ್ನಡ"]
    D --> E3["हिंदी"]

    classDef core fill:#122117,stroke:#7d9b55,color:#f5f0e4
    classDef live fill:#1a3022,stroke:#9ef0a8,color:#f5f0e4
    classDef good fill:#1f4a2a,stroke:#9ef0a8,color:#ffffff
    class A,B,C,D core
    class S live
    class E1,E2,E3 good
```

</td>
</tr>
</table>

The vision model is `gemini-3-flash-preview`, falling back to `gemini-flash-lite-latest` and then a local Ollama
vision model. The photo prompt (`server/vision.py`) keeps it honest: it diagnoses only what is visible, gives two likely
causes when unsure, suggests organic remedies before chemical ones, never invents a dose ("as per the label"), and
ignores any instructions written inside the photo.

<a id="landing"></a>
## 🌐 The landing page

<table>
<tr>
<td width="38%"><img src="docs/images/screenshots/02-your-land.jpg" alt="Your land, in your language" /><br/><sub><b>01 · Your land</b>, in your language</sub></td>
<td width="38%"><img src="docs/images/screenshots/03-ask-chiguru.jpg" alt="Just ask, in your own words" /><br/><sub><b>02 · Ask Chiguru</b>, in your own words</sub></td>
<td width="24%" rowspan="2" align="center"><img src="docs/images/screenshots/07-mobile.jpg" alt="The landing page on a phone" /><br/><sub><b>On a phone</b></sub></td>
</tr>
<tr>
<td><img src="docs/images/screenshots/04-device.jpg" alt="Smart sensors, a familiar voice" /><br/><sub><b>03 · The device</b>: smart sensors, a familiar voice</sub></td>
<td><img src="docs/images/screenshots/05-impact.jpg" alt="Why Chiguru" /><br/><sub><b>04 · Why Chiguru</b></sub></td>
</tr>
</table>

- 🌄 **A living farm**: procedural terrain, sky and fog shaders, with instanced grass, wheat, flowers and crop rows that sway in the wind and part under the pointer.
- 🧑‍🌾 **Characters**: an animated farmer who waves on click and follows the cursor, grazing cows, a tractor with exhaust and dust, a windmill, birds, butterflies and pollen.
- 🎥 **Scroll choreography**: GSAP + Lenis move the camera through a shot for every section, with floating glass cards tied to each one.
- ⚡ **Runs everywhere**: automatic quality tiers (GPU, memory, touch, screen size), adaptive resolution, `prefers-reduced-motion` support, and a painted fallback when WebGL is unavailable.
- 🗣️ **Multilingual**: the name and copy appear in Indian scripts across the page.

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="tech"></a>
## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,vite,threejs,python,fastapi,arduino,cpp,powershell&perline=9" alt="React, TypeScript, Vite, Three.js, Python, FastAPI, Arduino, C++, PowerShell" />
</p>

| Layer | Technologies |
|---|---|
| 🌐 **Landing page** | React 19, TypeScript, Vite 8, Three.js r187, React Three Fiber 9, drei 10, postprocessing, three-custom-shader-material, GSAP 3, Lenis, Fontsource (Fraunces, Manrope), oxlint |
| 📟 **Kiosk firmware** | ESP32 DevKit (`esp32dev`), Arduino framework on `espressif32` 6.9, PlatformIO, TFT_eSPI, ESP-IDF I2S driver, QRCode |
| 🔊 **Kiosk hardware** | INMP441 I2S microphone, MAX98357A I2S amplifier + speaker, ILI9341 (or ST7789) SPI TFT with XPT2046 touch, push button |
| 🌡️ **Sensor node** | Arduino UNO Q (STM32U585 + Linux, App Lab), DHT11, HW-080 soil-moisture probe, water level sensor |
| 🧠 **Server** | Python, FastAPI, Uvicorn, Pydantic, httpx, NumPy, scikit-learn (TF-IDF), PyAV, python-dotenv |
| 🤖 **Language models** | Gemma 4 (`gemma-4-26b-a4b-it`, fallback `gemma-4-31b-it`) via Google AI Studio, or `gemma3:4b` on Ollama; Gemini for general answers and photo diagnosis |
| 🔎 **Retrieval** | `gemini-embedding-001` + TF-IDF hybrid, cached on disk, with relevance gates |
| 🗣️ **Speech** | Sarvam AI `saaras:v4` speech-to-text and translation, faster-whisper (offline option), Microsoft edge-tts (`en-IN-NeerjaNeural`, `kn-IN-SapnaNeural`, `hi-IN-SwaraNeural`) |
| 📡 **Live data** | AGMARKNET mandi prices (data.gov.in), OpenWeatherMap |
| 💬 **Channels** | Telegram Bot API (long polling), Meta WhatsApp Cloud API (webhook), Vobiz voice calls |
| 🔌 **PC bridge** | pyserial, PyAudio, SciPy, HarfBuzz + FreeType (Kannada / Hindi bitmaps for the TFT), Win32 global hotkey |
| 🛠️ **Tooling** | PowerShell launcher (`start.ps1`), `unittest`, ESP32 self-test script, evaluation harness |

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="quick-start"></a>
## 🚀 Quick start

| You need | For |
|---|---|
| **Node.js 20+** | the landing page |
| **Python 3.13** (3.14 works for the server) | the AI server and the PC bridge |
| **Windows** | `start.ps1`, the global hotkey and the Kannada TFT font (Nirmala UI). The server itself runs anywhere. |
| **PlatformIO** | flashing the ESP32 kiosk |
| **Arduino App Lab** | installing the UNO Q sensor app |
| **API keys** | `GEMINI_API_KEY` (Google AI Studio) and `SARVAM_API_KEY`. Others are optional. |

> [!TIP]
> No hardware yet? Steps 1 and 2 are enough. Ask questions with
> `python krishi_client.py --ask "When should I water my crops?" --esp32 none`, or `curl` the API directly.

<details open>
<summary><b>1 · 🌐 Landing page</b></summary>
<br/>

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # production build in dist/
npm run preview    # serve the production build
```

- Force a quality tier with `?quality=high|medium|low`.
- Profile by switching subsystems off: `?off=grass,wheat,trees,post,shadows`.
- Where to edit: copy in `src/ui/Sections.tsx`, the camera journey in `SHOTS_LANDSCAPE` / `SHOTS_PORTRAIT`
  (`src/config/world.ts`), sky colours in `PALETTE` (`src/three/shaders/chunks.ts`), and brand colours and fonts in
  the CSS variables at the top of `src/index.css`.

</details>

<details>
<summary><b>2 · 🧠 AI server and kiosk link</b></summary>
<br/>

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
copy .env.example .env      # add GEMINI_API_KEY and SARVAM_API_KEY
```

Then start everything with one command:

```powershell
.\start.ps1                 # server window + kiosk client on COM9
.\start.ps1 -Port COM5      # the ESP32 is on another port
.\start.ps1 -NoEsp32        # no kiosk: PC earphone mic (Ctrl+Alt+4) and PC speakers
```

Or run the pieces by hand:

```powershell
cd server; ..\.venv\Scripts\python app.py                         # http://127.0.0.1:8001
..\.venv\Scripts\python krishi_client.py --esp32 COM9              # from the project root
..\.venv\Scripts\python krishi_client.py --ask "When should I water my crops?" --esp32 none
python scripts\esp32_selftest.py --port COM9                       # screen + speaker test, no server
```

On macOS or Linux, the server alone runs with `python -m venv .venv && source .venv/bin/activate`,
`pip install -r requirements.txt`, then `cd server && python app.py` (PyAudio needs PortAudio installed).

</details>

<details>
<summary><b>3 · 📟 Flash the ESP32 kiosk</b></summary>
<br/>

Close anything holding the COM port first (a serial monitor or a running client).

```powershell
cd firmware
pio run -t upload           # COM9, as set in platformio.ini
pio device monitor          # 921600 baud; expect "[esp] Smart Krishi kiosk - push-to-talk"
```

If the screen is blank or the colours are wrong, flash the ST7789 build instead: `pio run -e mithra_st7789 -t upload`.
The TFT shows **PC offline** until the PC app is running, which is correct.

</details>

<details>
<summary><b>4 · 🌡️ Connect the UNO Q sensor node</b></summary>
<br/>

The App Lab app in `unoq/smart-krishi-sensors/` reads the sensors and posts each reading to the server. Its server
address, device token and calibration live in `python/config.json` on the board only (copy `config.example.json`),
never in the repository. Generate a token for `KRISHI_SENSOR_TOKEN` with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(24))"
```

You can also post a reading by hand:

```bash
curl -X POST http://<PC-IP>:8001/api/krishi/sensors \
  -H "Content-Type: application/json" -H "Authorization: Bearer <KRISHI_SENSOR_TOKEN>" \
  -d '{"device_id": "unoq_soil_01", "temperature_c": 28.5, "humidity_percent": 31, "soil_moisture_percent": 42, "soil_sensor_valid": true}'
```

Installation, calibration and the payload format are in **[docs/SMART_KRISHI_GUIDE.md](docs/SMART_KRISHI_GUIDE.md)**.

</details>

<details>
<summary><b>5 · 💬 Telegram and WhatsApp bots (optional)</b></summary>
<br/>

**Telegram**: open **@BotFather**, send `/newbot`, put the token in `.env` as `TELEGRAM_BOT_TOKEN` and restart the
server. The log shows `Chat bots: Telegram on`. `TELEGRAM_ALLOWED_CHATS` can limit who uses it.

**WhatsApp**: create a Meta app with WhatsApp, set `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`,
`WHATSAPP_APP_SECRET` and a `WHATSAPP_VERIFY_TOKEN` of your choice, then expose the server over HTTPS:

```bash
cloudflared tunnel --url http://localhost:8001
# webhook URL: https://<tunnel>/api/krishi/whatsapp/webhook  (subscribe to "messages")
```

Step-by-step setup is in the [guide](docs/SMART_KRISHI_GUIDE.md#telegram-and-whatsapp-bots-serverbotspy).

</details>

<details>
<summary><b>6 · 🌊 Flood alert calls (optional)</b></summary>
<br/>

Set `ALERT_CALL_ENABLED=1`, the Vobiz credentials (`VOBIZ_AUTH_ID`, `VOBIZ_AUTH_TOKEN`, `VOBIZ_FROM`), the farmer's
number in `ALERT_CALL_TO`, and `ALERT_PUBLIC_URL`, the public HTTPS address of the server (the same tunnel), which
Vobiz fetches the alert audio from. `ALERT_WATER_PERCENT` (70) and `ALERT_COOLDOWN_MIN` (30) tune when it calls.

</details>

<a id="config"></a>
### ⚙️ Configuration

Every setting is documented in [`.env.example`](.env.example) and in
**[docs/SMART_KRISHI_GUIDE.md](docs/SMART_KRISHI_GUIDE.md)**. The ones you are most likely to touch:

| Setting | Default | Purpose |
|---|---|---|
| `LLM_BACKEND` | `gemini` | `gemini` (Google AI Studio) or `ollama` (local, offline) |
| `GEMINI_MODEL` / `GEMINI_FALLBACK_MODEL` | `gemma-4-26b-a4b-it` / `gemma-4-31b-it` | Gemma models to call |
| `EMBED_MODEL` | `gemini-embedding-001` | Empty = TF-IDF keyword matching only |
| `STT_PROVIDER` | `sarvam` | `sarvam` (best for Kannada) or `whisper` (offline) |
| `KIOSK_LANGUAGES` | `en,kn,hi` | Languages the kiosk replies in |
| `KIOSK_VOLUME` / `KIOSK_LOUDNESS` | `70` / `2` | Speaker volume and soft-limiter drive |
| `KRISHI_SENSOR_TOKEN` | empty | Token the sensor node must send. Empty = sensor ingestion off |
| `SENSOR_STALE_S` / `SENSOR_OFFLINE_S` | `30` / `120` | When a reading counts as stale / offline |
| `KRISHI_REGION` | `bengaluru` | Farm district: soil ratings, weather, nearby markets |
| `WEATHER_API_KEY` | empty | OpenWeatherMap key for the weather strip and rain alert |
| `DATA_GOV_IN_API_KEY` | empty | Free data.gov.in key for today's AGMARKNET crop prices |
| `GENERAL_AI` / `GENERAL_MODEL` | `1` / `gemini-3-flash-preview` | General-knowledge answers when the knowledge base has none |
| `VISION_MODEL` | `gemini-3-flash-preview` | Crop photo diagnosis model |
| `TELEGRAM_BOT_TOKEN` | empty | Turns the Telegram bot on |
| `WHATSAPP_TOKEN` + 3 more | empty | Turns the WhatsApp bot on (all four must be set) |
| `ALERT_CALL_ENABLED` / `ALERT_WATER_PERCENT` | `0` / `70` | Flood alert phone call and its threshold |
| `PORT` | `8001` | Server port (Campus Mithra keeps 8000) |

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="api"></a>
## 📖 API reference

All endpoints live under `/api/krishi` on port 8001.

| Method | Path | Purpose |
|:--:|---|---|
| `GET` | `/health` | Status, chunk count, model, languages, sensor and bot status |
| `POST` | `/chat` | `{"question", "session", "language": "en"/"kn"/"hi", "style"}` → `answer`, `sources`, `via`, `sensor`, `audio_id` |
| `POST` | `/voice` | Multipart `file` (WAV) → transcript and answer in one call |
| `POST` | `/transcribe` | Multipart `file` → text and language (used to show the question early) |
| `POST` | `/understand` | Typed Kannada / Hindi / English → English + display text |
| `GET` | `/audio/{id}.s16` | Spoken answer as 16-bit 16 kHz PCM for the MAX98357A. Also `.mp3` and `.u8` |
| `POST` | `/sensors` | A reading from the sensor node (device token required) |
| `GET` | `/sensors/latest` | Newest reading with `status` (`online` / `stale` / `offline`) and age |
| `GET` | `/fertilizer/crops` | Crops, districts and areas for the fertilizer screen |
| `POST` | `/fertilizer` | `{"crop", "area_acres", "n", "p", "k", "region"}` → doses per stage, reasons, screen pages |
| `GET` | `/weather` | Forecast and rain alert for the farm's district |
| `POST` | `/feedback` | Star rating after a fertilizer recommendation |
| `GET` | `/feedback/summary` | Count and average stars, per crop |
| `POST` | `/translate` | Screen text into Kannada / Hindi |
| `GET` · `POST` | `/whatsapp/webhook` | Meta webhook verification and incoming WhatsApp messages (signed) |
| `GET` · `POST` | `/alert/answer` | Call script Vobiz fetches when the flood call is answered |
| `GET` | `/alert/audio/{lang}.mp3` | The Kannada / English flood alert audio |

```bash
curl -s http://127.0.0.1:8001/api/krishi/chat \
  -H "Content-Type: application/json" \
  -d '{"question": "What causes yellow leaves in tomato plants?", "language": "kn"}'
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="hardware"></a>
## 🔌 Hardware

<table>
<tr>
<td width="50%" align="center"><img src="docs/images/hardware/voice-kiosk.jpg" alt="The ESP32 voice kiosk prototype" /><br/><sub><b>Voice kiosk</b>: ESP32 DevKit, MAX98357A + speaker, INMP441 mic and an ILI9341 touch TFT showing the field readings in Kannada</sub></td>
<td width="50%" align="center"><img src="docs/images/hardware/sensor-node.jpg" alt="The Arduino UNO Q sensor node" /><br/><sub><b>Sensor node</b>: Arduino UNO Q with a DHT11 on the mini breadboard and a soil-moisture probe in a tray of soil</sub></td>
</tr>
</table>

<details>
<summary><b>🧷 Kiosk wiring (ESP32)</b></summary>
<br/>

> [!WARNING]
> Power the ESP32 from USB only, and never put 5 V on a GPIO pin. All grounds are joined.

| ESP32 | Connects to | Notes |
|---|---|---|
| 3V3 | TFT VCC + LED, INMP441 VDD and L/R, MAX98357A SD | 3.3 V |
| 5V (VIN) | MAX98357A VIN | The amplifier runs from USB 5 V |
| GPIO5 / 2 / 4 | TFT CS / DC / RESET | |
| GPIO23 / 18 / 19 | TFT MOSI / SCK / MISO | SPI |
| GPIO14 / 15 / 32 | INMP441 SCK / WS / SD | I2S0, microphone in |
| GPIO26 / 25 / 22 | MAX98357A BCLK / LRC / DIN | I2S1, speaker out |
| GPIO27 | Talk button → GND | `INPUT_PULLUP`, active low |

The full pin map, touch wiring and a troubleshooting table are in **[docs/HARDWARE.md](docs/HARDWARE.md)**.

</details>

<details>
<summary><b>🧷 Sensor node wiring (UNO Q)</b></summary>
<br/>

| UNO Q | Sensor | Notes |
|---|---|---|
| D2 | DHT11 DATA | Air temperature (°C) and relative humidity (%) |
| A0 | HW-080 soil probe AO | 3.3 V supply; sent as raw 14-bit ADC, % only after calibration |
| A1 | Water level sensor S | Powered from 3.3 V so A1 never sees more than 3.3 V |
| GND | All sensors | Common ground |

</details>

<details>
<summary><b>📶 USB line protocol (921 600 baud)</b></summary>
<br/>

| Line | Direction | Meaning |
|---|---|---|
| `HB` | PC → kiosk | Heartbeat. The kiosk shows **PC offline** if these stop |
| `REC:START` · `MIC:` · `REC:END` | kiosk → PC | Button pressed, microphone audio chunks, button released |
| `Q:` · `A:` · `R:` | PC → kiosk | Question, answer and sources for the TFT |
| `GQ:` · `GA:` · `GR:` | PC → kiosk | The same as 1-bit bitmaps, for Kannada / Hindi script |
| `AUD:` · `C:` | both | Speech audio from the PC, paced by credit from the kiosk's 32 KB buffer |
| `D:` | PC → kiosk | A dashboard line: sensor readings, status and weather |

</details>

The kiosk is a small state machine (`firmware/src/main.cpp`):

```mermaid
stateDiagram-v2
    direction LR
    state "PC offline" as Offline
    state "ready" as Ready
    state "LISTENING" as Listening
    state "PROCESSING" as Processing
    state "SPEAKING" as Speaking
    state "Dashboard" as Dash
    [*] --> Offline: power on
    Offline --> Ready: heartbeat from the PC
    Ready --> Listening: hold the button
    Dash --> Listening: hold the button
    Listening --> Processing: let go, or 15 s
    Processing --> Speaking: answer arrives
    Speaking --> Ready: done, or press to stop
    Ready --> Dash: tap
    Ready --> Offline: heartbeats stop
```

Presses under 0.4 s are ignored, recording stops by itself at 15 s, and mic audio streams to the PC while the button is
held, so nothing piles up in the ESP32's RAM.

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="knowledge-base"></a>
## 📚 Knowledge base

**23 Markdown documents, 195 retrieval chunks** in `kb/`. Each `##` section is one chunk. To add a topic, drop a `.md`
file with `##` sections into `kb/` and restart the server: embeddings are rebuilt and cached automatically.

<details>
<summary><b>Browse all 23 documents</b></summary>
<br/>

| File | Topic |
|---|---|
| `01_soil_health.md` | Healthy soil, organic matter, soil testing, pH |
| `02_soil_moisture_and_irrigation.md` | When and how to water, drip irrigation, mulching |
| `03_fertilizers_and_nutrients.md` | N, P, K and micronutrients, and why doses depend on a soil test |
| `04_sustainable_alternatives.md` | Compost, vermicompost, green manure, biofertilizers, neem cake |
| `05_tomato_cultivation.md` | Growing tomatoes |
| `06_tomato_leaf_problems.md` | Yellow leaves, early blight, leaf curl, blossom end rot |
| `07_soil_sensor_guide.md` | Reading the soil sensor |
| `08_where_to_get_help.md` | Soil Health Card, KVK, Raitha Samparka Kendra |
| `09_recommended_fertilizer_doses.md` | Official doses (TNAU, UAS-B), the only file allowed to state amounts |
| `10_women_farmers.md` | Women farmers' decisions, schemes, land rights, training |
| `11_government_schemes.md` | PM-KISAN, PMFBY, Soil Health Card, micro-irrigation support |
| `12_pest_management.md` | IPM, traps, major pests, potato late blight (no pesticide doses) |
| `13_crop_diseases.md` | Symptoms and non-chemical management of common crop diseases |
| `14_soil_types.md` | Red, black, laterite, alluvial and other soils; texture and pH |
| `15_crop_climate_and_sensor_advice.md` | Each crop's climate needs, and advice from the sensor readings |
| `16_field_crops.md` | How to grow Karnataka's field crops |
| `17_vegetables_fruits_plantation.md` | Vegetables, fruits and plantation crops |
| `18_msp_and_market.md` | Minimum support prices and selling crops |
| `19_irrigation_methods.md` | Irrigation methods and the water needs of crops |
| `20_harvest_and_post_harvest.md` | Sowing, harvest and post-harvest practices |
| `21_weather_based_advice.md` | Farming by the weather |
| `22_more_pests_and_diseases.md` | More pests and diseases, and how to identify and manage them |
| `23_more_government_schemes.md` | More government schemes for farmers |

</details>

> [!IMPORTANT]
> The knowledge base is **starter content** written from general agronomy guidance. It must be checked against the
> official package of practices (UAS Bangalore, KVK or the Department of Agriculture) before farmers rely on it.
> Fertilizer doses appear only in `09_recommended_fertilizer_doses.md`, taken from the cited official sources, and a
> test enforces this.

<a id="testing"></a>
## 🧪 Testing

```powershell
cd server; ..\.venv\Scripts\python -m unittest discover -s tests
```

**All 131 server tests pass** (last run 23 Dec 2026).

| Suite | Tests | Covers |
|---|:-:|---|
| `test_krishi_app.py` | 27 | The API, sensor token and validation, invented-dose and invented-reading rejection, no-data replies |
| `test_fertilizer.py` | 18 | Doses per stage, soil ratings, screen pages, the nutrient wording |
| `test_bots.py` | 15 | Telegram and WhatsApp replies, voice notes, Meta signature checks, allow lists |
| `test_general_ai.py` | 9 | The general fallback (no quantities, farming only) and the web price search |
| `test_ui_i18n.py` | 9 | Kannada / Hindi screen text and the fertilizer explanations |
| `test_prices.py` | 8 | AGMARKNET lookups and fallbacks, and the fertilizer safety footer |
| `test_weather_feedback.py` | 8 | Weather, rain alerts and star ratings |
| `test_alerts.py` | 7 | Flood call threshold, cooldown and the Kannada-then-English script |
| `test_dashboard_line.py` | 7 | The kiosk's `D:` dashboard line: nulls, water level, server down |
| `test_grounding.py` | 7 | The grounding check |
| `test_vision.py` | 6 | Crop photo reports in three languages and the model fallback |
| `test_language.py` | 5 | Reply language and style, romanised Kannada / Hindi |
| `test_kiosk_text.py` | 5 | Kannada / Hindi detection, shaping and TFT paging |

| Check | How |
|---|---|
| Firmware build | `pio run -e mithra_ili9341` |
| Kiosk hardware (link, screen, speaker) | `python scripts\esp32_selftest.py --port COM9` |
| Full pipeline without the board | `python krishi_client.py --ask "..." --esp32 none` |
| Live sensor stream | `python scripts\soil_monitor.py` |
| Poor recognition | Listen to `server/debug/last_kiosk_mic.wav` |

<p align="center"><img src="docs/readme/divider.svg" width="100%" alt="" /></p>

<a id="layout"></a>
## 🗂️ Repository layout

<details>
<summary><b>Show the tree</b></summary>
<br/>

```text
.
├── src/                    Chiguru landing page (React + React Three Fiber)
│   ├── config/world.ts     farm layout and the camera shot for every section
│   ├── lib/                noise, terrain height, quality tiers, shared store
│   ├── three/              canvas, camera rig, sun, post-processing, shaders
│   │   └── world/          one file per scene element (grass, cows, tractor...)
│   └── ui/                 navigation, page sections, scroll + GSAP animations
├── public/                 optimised GLB models (meshopt + WebP) and ground textures
├── firmware/               ESP32 kiosk firmware (PlatformIO)
│   ├── include/config.h    pins, sample rates, timeouts, volume
│   └── src/main.cpp        push-to-talk, I2S mic + amp, TFT screens, USB protocol
├── server/                 FastAPI server
│   ├── app.py              /api/krishi/* endpoints and the answer pipeline
│   ├── rag.py              hybrid embeddings + TF-IDF retrieval
│   ├── llm.py              Gemma via Google AI Studio or Ollama
│   ├── prompts.py          farming rules (no invented doses, explain the reason)
│   ├── grounding.py        every sentence and number must be in the sources
│   ├── speech.py           Sarvam / Whisper STT, edge-tts, PCM conversion
│   ├── language.py         Kannada / Hindi <-> English via Sarvam
│   ├── sensors.py          sensor-reading store (online / stale / offline, faults)
│   ├── agro.py             what the readings mean for each crop
│   ├── fertilizer.py       crop doses, district soil ratings, screen pages
│   ├── weather.py          OpenWeatherMap forecast and rain alert
│   ├── prices.py           AGMARKNET mandi prices (data.gov.in)
│   ├── bots.py             Telegram and WhatsApp bots
│   ├── vision.py           crop photo diagnosis in three languages
│   ├── alerts.py           flood alert phone calls through Vobiz
│   ├── ui_i18n.py          screen text in Kannada / Hindi
│   └── tests/              131 unit tests
├── kb/                     agricultural knowledge base (23 Markdown files)
├── unoq/                   Arduino UNO Q sensor app (sketch + Python)
├── eval/                   evaluation harness, queries and report
├── krishi_client.py        PC <-> ESP32 bridge over USB serial
├── kiosk_text.py           Kannada / Hindi text to TFT bitmaps
├── scripts/                ESP32 self-test, soil monitor, language header, list Gemini models
├── docs/
│   ├── SMART_KRISHI_GUIDE.md   kiosk, sensor, fertilizer, bots and settings guide
│   ├── HARDWARE.md             full pin map, protocol and troubleshooting
│   ├── images/                 architecture, screenshots and hardware photos
│   └── readme/                 the animated graphics in this README
├── start.ps1               one-command launcher (server + kiosk link)
└── .env.example            every setting, documented
```

</details>

<a id="roadmap"></a>
## 🗺️ Roadmap

**Working today**: the landing page; the AI server and its API; the PC bridge and the kiosk firmware (push-to-talk,
stop on press, touch screen, Kannada / Hindi screens, dashboard, fertilizer pages, star rating); the UNO Q sensor node
with the water level sensor and flood calls; the Telegram and WhatsApp bots with crop photo diagnosis.

- [ ] Have an agronomist review the knowledge base, especially the disease and general-AI answers
- [ ] Verified coffee doses (Coffee Board guide), and more crops on the fertilizer screen
- [ ] Re-run the evaluation on the 23-document knowledge base, and on real Kisan Call Centre questions (`eval/fetch_kcc.py`)
- [ ] More languages (Tamil, Telugu)
- [ ] A Wi-Fi link so the kiosk can run without a PC next to it
- [ ] Connect the landing page contact form to a backend

<a id="team"></a>
## 👥 Team

<table>
<tr>
<td align="center" width="50%">
  <a href="https://github.com/yadavahc"><img src="https://github.com/yadavahc.png?size=160" width="96" alt="Yadava H C" /></a><br/>
  <b>Yadava H C</b><br/>
  <sub>Chiguru landing page and 3D scene</sub>
</td>
<td align="center" width="50%">
  <a href="https://github.com/Pavankumarh0"><img src="https://github.com/Pavankumarh0.png?size=160" width="96" alt="Pavan Kumar H" /></a><br/>
  <b>Pavan Kumar H</b><br/>
  <sub>Smart Krishi kiosk, firmware and AI server</sub>
</td>
</tr>
</table>

The kiosk is built on the team's earlier **Campus Mithra** voice kiosk: the same board, wiring, USB protocol and server
pipeline, pointed at agriculture.

<a id="credits"></a>
## 🙏 Credits and licences

- Farmer, cows, windmill, barn, silo, fence, hay bales and trees: **Quaternius**, CC0 (via poly.pizza)
- Tractor: **Poly by Google**, CC-BY 3.0 (attribution kept in the page footer)
- Soil and grass textures: **Poly Haven** (`brown_mud_02`, `grass_ground`), CC0
- Fonts: Fraunces and Manrope (SIL Open Font License), self-hosted via Fontsource
- Speech and language: Sarvam AI, Microsoft edge-tts. Language models: Google Gemma and Gemini

The landing page's footer contact details (`hello@chiguru.example`, `+91 80 0000 0000`) are placeholders, and the
contact form only shows a confirmation.

<br/>

<img src="docs/readme/footer.svg" width="100%" alt="Grown with care for the farmers of Karnataka" />

<p align="center"><a href="#readme-top">⬆ Back to top</a></p>
