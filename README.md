<p align="center">
  <img src="cover_v1.png" alt="win_subtitle cover" width="820" />
</p>

# win_subtitle

[中文文档](README.zh-CN.md)

**win_subtitle** is a Windows desktop application for real-time system-audio subtitles. It captures audio playing on the computer, performs local speech recognition, translates the recognized text through an OpenAI-compatible API, and displays both the original text and the translation in an always-on-top overlay.

The application is built with **Rust**, **Tauri 2**, **Vue 3**, and **Element Plus**.

## Features

- **System audio capture** through WASAPI loopback; no microphone input is required.
- **Local speech recognition** with SenseVoice ONNX and Silero VAD.
- **Selectable recognition language**: automatic detection, Mandarin Chinese, English, Japanese, Korean, or Cantonese.
- **Configurable translation target** through any OpenAI-compatible chat-completions endpoint.
- **Realtime subtitle overlay** with a frameless always-on-top window.
- **Subtitle export** to a plain text file.
- **Portable configuration** stored as `config.json` next to `win_subtitle.exe`.

## Preview

![Source language settings](docs/images/source-language-settings.png)

## Installation

Download the latest installer from the [Releases](https://github.com/fangzny1/win_subtitle/releases) page.

Two installer formats are normally provided:

- `win_subtitle_x.x.x_x64-setup.exe` — NSIS installer
- `win_subtitle_x.x.x_x64_en-US.msi` — MSI installer

Release builds bundle the required speech models and runtime libraries, so no manual model download is required for normal installation.

> Windows WebView2 Runtime is required. It is already included with most Windows 10/11 installations.

## Translation provider

Speech recognition runs locally, but translation requires an OpenAI-compatible API endpoint. The application does not provide a translation API key.

You can use either:

- a local OpenAI-compatible server, or
- a hosted OpenAI-compatible service.

Open the settings panel and configure:

- `ai_api_base`: API base URL or full `/chat/completions` endpoint
- `ai_model`: model name accepted by the endpoint
- `ai_api_key`: API key, if required by the endpoint
- `target_lang`: target language for translation

## Quick start

1. Start `win_subtitle.exe`.
2. Click the ⚙ button.
3. Configure the translation endpoint and model.
4. Select the recognition language in **源语言**.
5. Save the settings.
6. Click **start** and play audio or video on the computer.
7. Click **stop** when finished.

The recognition language and VAD parameters are read when recognition starts. After changing them, click **stop**, then click **start** again.

## Settings

| Field | Description |
|---|---|
| `ai_api_base` | OpenAI-compatible API base URL or full chat-completions endpoint. |
| `ai_model` | Model name sent to the translation API. |
| `ai_api_key` | Bearer token used by the translation API. Leave empty if the endpoint does not need one. |
| `target_lang` | Target language for translated subtitles, such as `zh`, `en`, or `ja`. |
| `source_lang` | Speech recognition language: `auto`, `zh`, `en`, `ja`, `ko`, or `yue`. |
| `vad_slience_ms` | Silence duration before the current sentence is finalized, in milliseconds. |
| `vad_max_speech_ms` | Maximum duration of one subtitle segment, in milliseconds. Longer speech is force-cut. |

Notes:

- Translation settings are re-read for each new sentence.
- `source_lang` and VAD settings take effect on the next recognition session.
- `vad_slience_ms` keeps the original spelling for backward compatibility with existing configuration files.
- `config.json` may contain your API key. Do not commit or share it.

## Privacy

- Microphone input is not used.
- System audio is processed locally for speech recognition.
- Recognized text is sent to the configured translation endpoint.
- Translation privacy therefore depends on the API provider you configure.

## Building from source

### Prerequisites

- Windows 10/11 x64
- Node.js and npm
- Rust toolchain
- Tauri system prerequisites and WebView2 Runtime

### Model files

Release builds bundle the models, but source builds expect these files in `src-tauri/model/`:

- `model.int8.onnx` and `tokens.txt` from [sherpa-onnx-sense-voice-zh-en-ja-ko-yue](https://huggingface.co/csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17/tree/main)
- `silero_vad.onnx` from the [sherpa-onnx release assets](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/silero_vad.onnx)

### Commands

```powershell
npm install
npm run tauri dev
```

Build release artifacts:

```powershell
npm run tauri build
```

The generated installers are under `src-tauri/target/release/bundle/`.

## Project structure

```text
src/                 Vue 3 frontend
src-tauri/           Rust backend and Tauri configuration
src-tauri/model/     Local ONNX models, not committed to git
docs/images/         Documentation images
```

## Acknowledgements

- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and SenseVoice
- [Silero VAD](https://github.com/snakers4/silero-vad)
- [Tauri](https://tauri.app/)
- [Vue](https://vuejs.org/)
- [Element Plus](https://element-plus.org/)
