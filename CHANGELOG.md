# Changelog

All notable public release highlights for **HeyCC** are documented in this file.

---

## Android 0.0.22 (B5051)

**Release Tag**: [`android-v0.0.22`](https://github.com/Heycc-app/Heycc-community/releases/tag/android-v0.0.22)  
**Artifact**: `heycc-android-0.0.22-5051.apk` (Power Edition, signed release with `SHA256SUMS.txt`)

### Highlights
- **Landscape Tablet & Foldable Split-View**: Adaptive two-pane workspace layout for 7-inch/10-inch tablets and foldables, keeping conversation navigation and active agent threads visible side by side.
- **Material 3 Expressive Polish**: Refined typography hierarchy, surface elevation, and interactive transitions aligned with Material 3 Expressive guidelines.
- **Power Edition Automation Stability**: Improved Virtual Display lifecycle handling and Wireless ADB command reliability for background UI workflows.
- **Obtainium & Direct APK Distribution**: Standardized release asset naming (`heycc-android-<version>-<build>.apk`) with matching `SHA256SUMS.txt` and ready-to-import `obtainium-heycc-android.json`.

---

## Android 0.0.21 (B5050)

### Highlights
- **Dual-Track Android Architecture (Play Edition & Power Edition)**: Clean separation between the Google Play compliant build and the full-capability Power Edition APK (embedded Linux sandbox + Virtual Display / ADB automation).
- **Multi-Provider BYOK Engine**: Native support for Anthropic Claude, Google Gemini, OpenAI, and custom OpenAI-compatible endpoints with Android Keystore-backed credential storage.
- **Native Mobile MCP Client**: Built-in Model Context Protocol (MCP) support over Streamable HTTP and SSE, enabling tool discovery and interactive approval directly on Android.
- **Local-First Workspace & Memory**: On-device conversation storage, persistent memory notes, and local file operations with zero third-party relay servers.
