<p align="center">
  <img src="assets/hero-banner.webp" alt="Glyphdraft" width="100%">
</p>

<h1 align="center">Glyphdraft (v0.1.1 Alpha)</h1>

<p align="center"><b>Translate comics and manga with your own API keys — no credits, no extra fees, and a workspace built around how you work.</b></p>

<p align="center">
  <a href="https://github.com/aleksejsgx/glyphdraft/releases/tag/v0.1.1-alpha"><img src="https://img.shields.io/badge/Download-v0.1.1--alpha-2ea44f?style=for-the-badge" alt="Download v0.1.1-alpha"></a>
  <img src="https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge" alt="Windows 64-bit">
  <img src="https://img.shields.io/badge/Free-Alpha-orange?style=for-the-badge" alt="Free Alpha">
</p>

**Glyphdraft** is a free desktop app for translating and typesetting comics and manga (CBZ, CBR, PDF and image folders). Import your pages, detect speech bubbles, clean them, translate, and place the text — all in one place.

This is an **early Alpha release**: some areas are still rough around the edges, but the core workflow is already up and running.

---

## ⬇️ Download (Windows 64-bit)

Get the latest build from the **[v0.1.1-alpha release page](https://github.com/aleksejsgx/glyphdraft/releases/tag/v0.1.1-alpha)**:

| Option | Direct Download | Size | VirusTotal | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Windows Installer** (recommended) | [**Glyphdraft-0.1.1-alpha-Setup.exe**](https://github.com/aleksejsgx/glyphdraft/releases/download/v0.1.1-alpha/Glyphdraft-0.1.1-alpha-Setup.exe) | ~86.0 MB | [**0/52 clean**](https://www.virustotal.com/gui/file/c92e8a3f1068ae84218bc95a3006c55c2db21136847cc0b630929299165c8ef1) | Installs per-user without admin rights, with Start Menu shortcut and a clean uninstaller. |
| **Portable Zip** | [**Glyphdraft-0.1.1-alpha-win64.zip**](https://github.com/aleksejsgx/glyphdraft/releases/download/v0.1.1-alpha/Glyphdraft-0.1.1-alpha-win64.zip) | ~126.0 MB | [**0/61 clean**](https://www.virustotal.com/gui/file/7f86c6ff9608c055860d17e08a534fd0fd3b166e1064b1fa0b1c97a45f4eb715) | Extract anywhere and run `Glyphdraft.exe`. |

> [!NOTE]
> **First launch:** Glyphdraft automatically downloads its local vision models (~280 MB) once, from this repository's `models-v1` release.
>
> **API keys & OCR:** Supports 7 models across Google Gemini, Anthropic Claude, and OpenAI (with automatic rotation across extra/free keys). OCR currently uses Gemini, so a Gemini API key (free tier works) is required even when translating with Claude or OpenAI.
>
> **Unsigned Alpha (freeware):** This early Alpha is distributed as free closed-source binaries on GitHub Releases and is not yet code-signed, so Windows SmartScreen may show an *"Unknown publisher"* prompt on first run. Click **More info → Run anyway**. You can verify your download with the VirusTotal reports above and the SHA-256 checksums below.
>
> **Network & privacy:** Zero telemetry and no custom backend — API keys stay locally on your PC. The app connects only to the official AI endpoints (`generativelanguage.googleapis.com`, `api.anthropic.com`, `api.openai.com`) and GitHub (`github.com`, `api.github.com`, `raw.githubusercontent.com` for the one-time ONNX model download and update checks).

```text
c92e8a3f1068ae84218bc95a3006c55c2db21136847cc0b630929299165c8ef1  Glyphdraft-0.1.1-alpha-Setup.exe
7f86c6ff9608c055860d17e08a534fd0fd3b166e1064b1fa0b1c97a45f4eb715  Glyphdraft-0.1.1-alpha-win64.zip
```

---

## ✨ What makes Glyphdraft different

### 🧩 Design your own workspace
No rigid, locked-down layout: every panel can be freely moved, resized and docked. Whether you work on a single laptop screen or a multi-monitor setup, shape the workspace around your workflow.

<p align="center"><img src="assets/ui-workspace.webp" alt="Customizable workspace" width="90%"></p>

### 🔑 Multiple AI models & API keys together — free with no extra fees
Plug in and combine **API keys from different providers** in the same app. This version is **completely free**: no built-in credits, no tokens, and no extra fees on top of your API usage. You bring your own keys and only pay your chosen AI provider directly.

<p align="center"><img src="assets/ui-api-keys.webp" alt="API keys from multiple providers" width="90%"></p>

### 🎨 Clean interface, customizable skins & 40+ translation languages
No cluttered menus or buried tools: a clean, easy-to-learn English interface with **customizable skins and themes** (Modern Dark, Windows Classic 98/2000, and importable community skins) and **40+ translation languages** (plus Auto-detect and custom language inputs).

| Skins & themes | Language selector |
| :---: | :---: |
| ![Skins](assets/ui-skins.webp) | ![Language selector](assets/ui-language-selector.webp) |

### 🚀 Active development & regular updates
Glyphdraft is an early Alpha (now with built-in automatic updates): expect some rough edges, which are being actively polished. Full font management, new editing tools and many more features are on the way.

---

## 🖼️ Showcase — Before & After

### Manga Demo (Japanese → English)

| Original (JP) | Translated (EN) |
| :---: | :---: |
| ![JP Original](assets/demo-manga-01-original.webp) | ![EN Translated](assets/demo-manga-01-translated.webp) |

| Original (JP) | Translated (EN) |
| :---: | :---: |
| ![JP Original](assets/demo-manga-02-original.webp) | ![EN Translated](assets/demo-manga-02-translated.webp) |

### Western Comic Demo (English → Italian)

| Original (EN) | Translated (IT) |
| :---: | :---: |
| ![EN Original](assets/demo-comic-01-original.webp) | ![IT Translated](assets/demo-comic-01-translated.webp) |

| Original (EN) | Translated (IT) |
| :---: | :---: |
| ![EN Original](assets/demo-comic-02-original.webp) | ![IT Translated](assets/demo-comic-02-translated.webp) |

### Manual Cleaning, Brush Tools & Texture Reconstruction

Fine-tune bubbles and artwork directly on the page with **Brush**, **Restore**, and **Eraser** tools (adjustable size, softness, and opacity).

<p align="center"><img src="assets/cleaning-auto-01.webp" alt="Manual cleaning with the Brush tool" width="95%"></p>

<p align="center"><img src="assets/cleaning-auto-02.webp" alt="Manual touch-up and restore example" width="95%"></p>

| Touch-up tools | Brush & text settings |
| :---: | :---: |
| ![Touch-up tools](assets/cleaning-manual-01.webp) | ![Brush and text settings](assets/cleaning-manual-02.webp) |

| Texture reconstruction — Original | Texture reconstruction — Translated |
| :---: | :---: |
| ![Texture reconstruction original](assets/texture-reconstruction-01.webp) | ![Texture reconstruction translated](assets/texture-reconstruction-02.webp) |
| ![Texture reconstruction zoom original](assets/texture-reconstruction-04.webp) | ![Texture reconstruction zoom translated](assets/texture-reconstruction-03.webp) |

---

## 📚 Supported Formats & Feedback

- **Input:** CBZ, CBR, PDF, and image files/folders
- **Platform:** Windows 10/11 (64-bit)

Found a bug or have an idea? Open an issue on **[GitHub Issues](https://github.com/aleksejsgx/glyphdraft/issues)** — early feedback directly shapes where Glyphdraft goes next.
