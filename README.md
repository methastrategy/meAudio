<p align="center">
  <img src="./.github/assets/banner.webp" alt="meAudio Studio Banner" width="100%" />
</p>
<div align="center">
  <img src="./.github/assets/icon.png" alt="meAudio Studio Icon" width="84" height="84" />
  <h1>meAudio Studio</h1>
  <p><strong>Speech Master, Spectral Denoise & Multi-Track Podcast Audio Studio</strong></p>
  <p>มาสเตอร์เสียงพูด, ตัดเสียงรบกวน Spectral และตัดต่อพอดแคสต์หลายไมค์</p>
  <p>
    [![Status](https://img.shields.io/badge/Status-Preview%20Shell%20v1.0.0-f59e0b?style=for-the-badge)](https://mecrafts.vercel.app/meaudio/)
    <a href="https://mecrafts.vercel.app/meaudio/"><img src="https://img.shields.io/badge/Web%20Studio-Open%20App-6366f1?style=for-the-badge&logo=vercel&logoColor=white" alt="Web Studio" /></a>
    <a href="https://github.com/methastrategy/meCraft"><img src="https://img.shields.io/badge/Portal-methastrategy%2FmeCraft-0f172a?style=for-the-badge&logo=github" alt="Portal" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-eab308?style=for-the-badge" alt="MIT License" /></a>
  </p>
</div>

> [!NOTE]
> **Preview Shell:** Currently a UI/UX workbench built on `@mecraft/studio-shell` and `@mecraft/ui-tokens`. Standalone Windows installers are not yet published for this preview studio.

---

## 📌 Overview

Voice track mastering, spectral noise reduction, podcast multi-mic editing, and lossy/lossless audio export.

Master เสียงพูด, ลด Noise แบบ Spectral, ตัดต่อ Podcast หลายไมค์ และส่งออกเสียงแบบ Lossy/Lossless

### ✨ Capabilities

| English | ภาษาไทย |
| :--- | :--- |
| Multi-Track Digital Audio Workstation Engine | ห้องบันทึกและมิกซ์เสียงดิจิทัลหลายแทร็ก |
| AI Spectral Noise Reduction & Hum Eradication | ลบเสียงฮัมและเสียงรบกวนด้วย Spectral De-Noise |
| Multi-Band Parametric EQ & Dynamics Comp | ปรับแต่งเสียงด้วย Parametric EQ และ Compressor |
| Podcast Multi-Mic Auto-Leveling Cockpit | บาลานซ์เสียงไมค์ Podcast หลายตัวอัตโนมัติ |
| Lossless 32-Bit Float WAV & FLAC Mastering | ส่งออกไฟล์เสียงคุณภาพสูง 32-Bit Float WAV/FLAC |

- **Supported Formats:** `WAV` · `FLAC` · `MP3` · `AAC` · `OGG` · `AIFF`
- **Privacy Standard:** 100% In-Device RAM Execution — zero cloud uploads, zero telemetry.
- **Source repository:** [meAudio](https://github.com/methastrategy/meAudio).

---

## 🛠️ Build & Development

This repository includes the shared workspace packages. Install dependencies from the repository root:

```bash
git clone https://github.com/methastrategy/meAudio.git
cd meAudio
npm install

# Run Web Dev Server
npm run dev

# Typecheck
npm run typecheck
```

---

## 📄 License

Licensed under the **[MIT License](LICENSE)** — Copyright (c) 2026 Metha / methastrategy.
