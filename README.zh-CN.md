# win_subtitle 中文说明

[English README](README.md)

**win_subtitle** 是一个 Windows 实时字幕工具。它会捕获电脑正在播放的系统声音，在本地完成语音识别，再通过兼容 OpenAI 格式的接口进行翻译，最后把原文和译文显示在置顶字幕窗口里。

项目使用 **Rust + Tauri 2 + Vue 3 + Element Plus** 编写。

## 功能特点

- 通过 WASAPI Loopback 捕获系统音频，不使用麦克风
- 使用 SenseVoice ONNX 在本地识别语音
- 使用 Silero VAD 自动切分句子
- 源语言可选：自动识别、中文普通话、英语、日语、韩语、粤语
- 翻译目标语言可配置
- 支持无边框置顶字幕窗口
- 支持导出字幕为文本文件
- 配置文件保存在 `win_subtitle.exe` 同目录，方便备份和迁移

## 界面预览

![源语言设置](docs/images/source-language-settings.png)

## 安装

前往 [Releases](https://github.com/fangzny1/win_subtitle/releases) 页面下载最新版本。

一般会提供两种安装包：

- `win_subtitle_x.x.x_x64-setup.exe`：NSIS 安装包
- `win_subtitle_x.x.x_x64_en-US.msi`：MSI 安装包

发布版已经打包语音识别模型和运行所需的 DLL，正常安装后不需要再手动下载模型。

> 程序依赖 Windows WebView2 Runtime。大多数 Windows 10/11 系统已经自带。

## 翻译接口说明

语音识别是在本地完成的，但翻译需要你自己配置一个兼容 OpenAI Chat Completions 格式的接口。

可以使用：

- 本地运行的 OpenAI 兼容服务
- 第三方 OpenAI 兼容 API

在设置面板中填写：

- `ai_api_base`：接口地址，可以填 API 根地址，也可以直接填完整的 `/chat/completions` 地址
- `ai_model`：接口支持的模型名
- `ai_api_key`：接口需要的密钥；如果本地服务不需要密钥，可以留空
- `target_lang`：翻译目标语言，例如 `zh`、`en`、`ja`

程序本身不附带翻译 API Key。

## 使用方法

1. 启动 `win_subtitle.exe`
2. 点击齿轮按钮打开设置
3. 填写翻译接口和模型
4. 在 **源语言** 中选择语音识别语言
5. 保存设置
6. 点击 **start**，然后播放视频或音频
7. 使用结束后点击 **stop**

源语言和 VAD 参数只会在识别启动时读取。修改后需要先点 **stop**，再重新点 **start**。

## 设置项说明

| 字段 | 说明 |
|---|---|
| `ai_api_base` | OpenAI 兼容接口地址或完整的 chat-completions 地址 |
| `ai_model` | 发送给翻译接口的模型名 |
| `ai_api_key` | 翻译接口的 Bearer Token；不需要时可留空 |
| `target_lang` | 翻译目标语言，例如 `zh`、`en`、`ja` |
| `source_lang` | 语音识别源语言：`auto`、`zh`、`en`、`ja`、`ko`、`yue` |
| `vad_slience_ms` | 静音多少毫秒后结束当前句子 |
| `vad_max_speech_ms` | 单句最长时长，超过后强制切分 |

注意：

- 翻译相关设置会在下一句生效
- `source_lang` 和 VAD 设置需要停止后重新开始才生效
- `vad_slience_ms` 是为了兼容旧配置而保留的原始拼写
- `config.json` 可能包含你的 API Key，不要提交或分享这个文件

## 隐私说明

- 程序不使用麦克风
- 系统音频只在本地用于语音识别
- 识别出来的文字会发送给你配置的翻译接口
- 翻译内容的隐私取决于你自己选择的翻译服务

## 从源码构建

### 环境要求

- Windows 10/11 x64
- Node.js 和 npm
- Rust 工具链
- Tauri 依赖环境和 WebView2 Runtime

### 模型文件

从源码运行时需要把下面三个文件放到 `src-tauri/model/`：

- `model.int8.onnx` 和 `tokens.txt`：来自 [sherpa-onnx-sense-voice-zh-en-ja-ko-yue](https://huggingface.co/csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17/tree/main)
- `silero_vad.onnx`：来自 [sherpa-onnx release assets](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/silero_vad.onnx)

### 运行和打包

```powershell
npm install
npm run tauri dev
```

打包发布版：

```powershell
npm run tauri build
```

生成的安装包位于：

```text
src-tauri/target/release/bundle/
```

## 项目结构

```text
src/                 Vue 3 前端
src-tauri/           Rust 后端和 Tauri 配置
src-tauri/model/     本地 ONNX 模型，不会提交到 git
docs/images/         文档图片
```

## 致谢

- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) / SenseVoice
- [Silero VAD](https://github.com/snakers4/silero-vad)
- [Tauri](https://tauri.app/)
- [Vue](https://vuejs.org/)
- [Element Plus](https://element-plus.org/)
