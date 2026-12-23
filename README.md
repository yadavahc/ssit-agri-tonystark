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

</div>

<br/>

> **Chiguru** (ಚಿಗುರು) means *a new sprout* in Kannada. **Smart Krishi** (ಕೃಷಿ, *farming*) is the voice kiosk inside it.
> A farmer holds a button, asks about their crop in Kannada, Hindi or English, and hears a grounded answer in the same
> language, using live readings from their own field. This repository holds the whole system: the 3D landing page, the
> ESP32 kiosk firmware, the PC bridge, the Arduino UNO Q sensor app and the AI server.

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
