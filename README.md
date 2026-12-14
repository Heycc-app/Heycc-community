<p align="center">
  <img src="assets/heycc-feature-en.png" alt="HeyCC — Local-First Personal AI Agent for Android" width="100%" />
</p>

<h1 align="center">HeyCC Community &amp; Releases</h1>

<p align="center">
  <strong>Local-First Personal AI Agent for Android &amp; iOS — BYOK · Multi-Model · MCP · Material 3 Expressive</strong>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.zerolong.heycc&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dheycc_community">
    <img src="https://img.shields.io/badge/Google%20Play-HeyCC%20Play%20Edition-34A853?style=for-the-badge&logo=google-play&logoColor=white" alt="Get it on Google Play" />
  </a>
  <a href="https://github.com/Heycc-app/Heycc-community/releases/tag/android-v0.0.22">
    <img src="https://img.shields.io/badge/Android%20Power-v0.0.22-6750A4?style=for-the-badge&logo=android&logoColor=white" alt="Android Power Release v0.0.22" />
  </a>
  <a href="https://heycc.fun">
    <img src="https://img.shields.io/badge/Website-heycc.fun-0F172A?style=for-the-badge&logo=safari&logoColor=white" alt="Website heycc.fun" />
  </a>
  <a href="#obtainium-auto-updates">
    <img src="https://img.shields.io/badge/Obtainium-Auto--Update-1D4ED8?style=for-the-badge&logo=github&logoColor=white" alt="Obtainium Auto-Update" />
  </a>
</p>

<p align="center">
  <a href="#see-what-heycc-can-do">Gallery</a> ·
  <a href="#english">English</a> ·
  <a href="#简体中文">简体中文</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="cookbook/android-byok-60s-setup.md">Cookbook</a> ·
  <a href="https://github.com/Heycc-app/Heycc-community/releases">Releases</a>
</p>

---

<a id="see-what-heycc-can-do"></a>

## See What HeyCC Can Do · 核心能力一览

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/showcase-01-byok-assistants.jpg" alt="BYOK Multi-Model & Custom Assistants" width="100%" />
      <br />
      <strong>BYOK Multi-Model &amp; Assistants</strong><br />
      <sub>Direct Claude, Gemini, OpenAI &amp; Ollama · Zero middleman relay</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/showcase-02-power-virtual-display.jpg" alt="Power Edition Virtual Display & Wireless ADB Automation" width="100%" />
      <br />
      <strong>Power Edition: Virtual Display &amp; ADB</strong><br />
      <sub>Background UI automation in an isolated display without taking over your screen</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/showcase-03-linux-mcp.jpg" alt="Embedded Linux Sandbox & Native Mobile MCP Client" width="100%" />
      <br />
      <strong>Embedded Linux Sandbox &amp; Native MCP</strong><br />
      <sub>Run local shell workflows &amp; connect Streamable HTTP / SSE MCP servers</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/showcase-04-library-ai-keyboard.jpg" alt="Local Knowledge Library & AI Keyboard" width="100%" />
      <br />
      <strong>Local Library &amp; AI Keyboard</strong><br />
      <sub>On-device memory, files &amp; AI writing assistance across any app</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/heycc-tablet-en.png" alt="HeyCC Landscape Tablet & Foldable Split-View" width="92%" />
  <br />
  <strong>Landscape Tablet &amp; Foldable Split-View</strong> — <em>Adaptive Material 3 Expressive two-pane workspace for wide screens</em>
</p>

---

<a id="english"></a>

## Why HeyCC?

**HeyCC** is a native, local-first personal AI agent designed for power users who want full control over their models, tools, and privacy:

- **Bring Your Own Key (BYOK)** — Connect directly to **Anthropic Claude**, **Google Gemini**, **OpenAI**, or any OpenAI-compatible endpoint (DeepSeek, OpenRouter, Ollama, self-hosted gateways). Zero middleman relay servers.
- **Native MCP Client on Mobile** — Connect remote or LAN [Model Context Protocol (MCP)](cookbook/android-mcp-mobile.md) servers and invoke real tools directly from your phone or tablet.
- **Local-First Privacy** — API keys stay encrypted on-device (Android Keystore); conversations, memory, and workspace files remain local.
- **Material 3 Expressive + Adaptive Split-View** — Built natively with Jetpack Compose for phones, foldables, and landscape tablets.

---

## Play Edition vs Power Edition

HeyCC ships in two Android tracks so you can choose between Google Play convenience and full-power local automation:

| Capability | Play Edition (Google Play) | Power Edition (GitHub APK / Obtainium) |
| :--- | :---: | :---: |
| **Distribution** | [Google Play Store](https://play.google.com/store/apps/details?id=com.zerolong.heycc&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dheycc_community) | [GitHub Releases](https://github.com/Heycc-app/Heycc-community/releases) / [Obtainium](#obtainium-auto-updates) |
| **BYOK Multi-Model (Claude / Gemini / OpenAI / Custom)** | Included | Included |
| **Native Mobile MCP Client (Streamable HTTP / SSE)** | Included | Included |
| **Material 3 Expressive UI & Tablet Split-View** | Included | Included |
| **Local Workspace, Memory & File Tools** | Included | Included |
| **Embedded Linux Sandbox & Extended Shell Tools** | — | **Included** |
| **Virtual Display + Wireless ADB UI Automation** | — | **Included** |
| **Direct Signed APK + SHA-256 Verification** | Managed by Play | **Included** |

---

## Quick Start

1. **Install HeyCC**
   - **Play Edition**: Install from [Google Play](https://play.google.com/store/apps/details?id=com.zerolong.heycc&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dheycc_community).
   - **Power Edition**: Download `heycc-android-0.0.22-5051.apk` from the [latest GitHub Release](https://github.com/Heycc-app/Heycc-community/releases/tag/android-v0.0.22) and verify with `SHA256SUMS.txt`.
2. **Add Your API Key in 60 Seconds**
   - Follow [Android BYOK 60-Second Setup](cookbook/android-byok-60s-setup.md) to configure Claude, Gemini, OpenAI, or any OpenAI-compatible provider.
3. **Connect Your Tools**
   - Add remote or local MCP servers with [Mobile MCP Setup Guide](cookbook/android-mcp-mobile.md).
   - Unlock background UI automation on Power Edition with [Virtual Display & Wireless ADB Guide](cookbook/android-power-virtual-display-adb.md).

---

<a id="obtainium-auto-updates"></a>

## Obtainium Auto-Updates (Power Edition)

Keep **HeyCC Power Edition** automatically up to date directly from GitHub Releases using [Obtainium](https://github.com/ImranR98/Obtainium):

1. Download or copy [`obtainium-heycc-android.json`](obtainium-heycc-android.json).
2. In Obtainium, open **Import/Export → Import Obtainium JSON** and select `obtainium-heycc-android.json`.
3. Alternatively, add the app manually:
   - **App Source URL**: `https://github.com/Heycc-app/Heycc-community`
   - **APK Filter RegEx**: `heycc-android-.*\.apk`

---

## Android Cookbook

Practical, copy-pasteable guides for getting the most out of HeyCC:

- [Android BYOK 60-Second Setup](cookbook/android-byok-60s-setup.md) — Configure Claude, Gemini, OpenAI, DeepSeek, OpenRouter, or self-hosted Ollama endpoints.
- [Mobile MCP Client Guide](cookbook/android-mcp-mobile.md) — Connect Streamable HTTP / SSE MCP servers, configure auth headers, and run real tools safely from Android.
- [Power Edition: Virtual Display & Wireless ADB](cookbook/android-power-virtual-display-adb.md) — Run background UI automation in an isolated virtual display without taking over your main screen.

---

## Community & Issues

This repository is the official public home for **HeyCC** releases, cookbooks, feature requests, and community discussion (no proprietary app source code is hosted here).

- **Bug Reports**: Open a [GitHub Issue](https://github.com/Heycc-app/Heycc-community/issues) with your app version (e.g., `Android 0.0.22 / B5051`), edition (`Play` or `Power`), Android version, device model, and clear reproduction steps.
- **Feature Requests & Workflows**: Share ideas, MCP server setups, and prompt/tool workflows via Issues or Discussions.
- **Security & Privacy**: Never post API keys, tokens, or personal logs in public issues. Redact credentials before attaching screenshots or diagnostics.
- **Release Notes**: See [`CHANGELOG.md`](CHANGELOG.md).

---

<a id="简体中文"></a>

## 简体中文

<p align="center">
  <img src="assets/heycc-feature-zh.png" alt="HeyCC — 本地优先的 Android 个人 AI Agent" width="100%" />
</p>

**HeyCC** 是一款原生、本地优先（Local-First）的个人 AI Agent，支持自带 API Key（BYOK）、多模型切换、原生 MCP 工具调用与 Material 3 Expressive 设计语言。

### 核心能力一览

- **BYOK 多模型与自定义助手**：直连 **Claude、Gemini、OpenAI** 及任意 OpenAI 兼容接口（DeepSeek、OpenRouter、Ollama、自建网关等），无中间转发服务器。
- **Power 版虚拟屏幕与无线 ADB**：在独立虚拟屏幕中运行后台 UI 自动化，不打断你的主屏幕操作。
- **内置 Linux 沙箱与原生 MCP 客户端**：在移动端运行本地 Shell 工具链，并通过 Streamable HTTP / SSE 直连远程或局域网 MCP 服务器。
- **本地知识库与 AI 输入法**：API Key 使用 Android Keystore 本地加密存储，对话历史、记忆、工作区文件全部留在本机，并可在任意应用中随时呼出 AI 辅助写作。
- **横屏平板与折叠屏分栏体验**：基于 Jetpack Compose 与 Material 3 Expressive 原生构建，自动适配手机、折叠屏与横屏平板。

<p align="center">
  <img src="assets/heycc-tablet-zh.png" alt="HeyCC 横屏平板分栏体验展示" width="92%" />
</p>

### Play 版 vs Power 版对比

| 功能特性 | Play 版（Google Play） | Power 版（GitHub APK / Obtainium） |
| :--- | :---: | :---: |
| **获取渠道** | [Google Play 商店](https://play.google.com/store/apps/details?id=com.zerolong.heycc&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dheycc_community) | [GitHub Releases](https://github.com/Heycc-app/Heycc-community/releases) / Obtainium |
| **BYOK 多模型（Claude / Gemini / OpenAI / 自定义）** | 支持 | 支持 |
| **原生移动端 MCP 客户端** | 支持 | 支持 |
| **Material 3 Expressive 与平板分栏视图** | 支持 | 支持 |
| **内置 Linux 沙箱与扩展 Shell 工具** | — | **支持** |
| **虚拟屏幕（Virtual Display）+ 无线 ADB 自动化** | — | **支持** |
| **官方签名 APK + SHA-256 校验文件** | Play 托管 | **支持** |

### 快速上手与 Obtainium 自动更新

1. **安装应用**：
   - **Play 版**：前往 [Google Play](https://play.google.com/store/apps/details?id=com.zerolong.heycc&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme%26utm_campaign%3Dheycc_community) 安装。
   - **Power 版**：在 [GitHub Releases (`android-v0.0.22`)](https://github.com/Heycc-app/Heycc-community/releases/tag/android-v0.0.22) 下载 `heycc-android-0.0.22-5051.apk`，并通过 `SHA256SUMS.txt` 校验完整性。
2. **使用 Obtainium 自动更新**：导入仓库根目录的 [`obtainium-heycc-android.json`](obtainium-heycc-android.json)，或手动填写源地址 `https://github.com/Heycc-app/Heycc-community` 与过滤正则 `heycc-android-.*\.apk`。
3. **实战指南（Cookbook）**：
   - [60 秒完成 Android BYOK 配置](cookbook/android-byok-60s-setup.md)
   - [移动端 MCP 服务器连接指南](cookbook/android-mcp-mobile.md)
   - [Power 版虚拟屏幕与无线 ADB 指南](cookbook/android-power-virtual-display-adb.md)

### 社区反馈规范

- **反馈 Bug**：请在 [Issues](https://github.com/Heycc-app/Heycc-community/issues) 中注明版本号（如 `Android 0.0.22 / B5051`）、版本分支（Play / Power）、机型、Android 系统版本与复现步骤。
- **隐私安全**：提交截图或日志前请务必隐藏 API Key、Token 及个人敏感信息。
- **更新日志**：查看 [`CHANGELOG.md`](CHANGELOG.md) · 官网：[heycc.fun](https://heycc.fun)
