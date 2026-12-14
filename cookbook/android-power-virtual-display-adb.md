# Power Edition: Virtual Display & Wireless ADB Guide

> **Edition Requirement**: This feature is exclusive to **HeyCC Power Edition** (available via [GitHub Releases](https://github.com/Heycc-app/Heycc-community/releases) and Obtainium).

**HeyCC Power Edition** can automate Android apps inside an isolated **Virtual Display** over local **Wireless ADB**, letting your AI agent tap, type, scroll, and inspect UI trees in the background **without hijacking your main screen**.

---

## Prerequisites

- **HeyCC Power Edition** (`0.0.21+`, recommended `0.0.22 / B5051`)
- **Android 11+** (Wireless Debugging built into Developer Options)
- Connected to Wi-Fi during initial Wireless Debugging pairing

---

## Step 1: Enable Developer Options & Wireless Debugging

1. Open Android **Settings → About phone** and tap **Build number** 7 times to enable **Developer options**.
2. Go to **Settings → System → Developer options**.
3. Enable **Wireless debugging**.
4. *(Recommended for some OEM ROMs such as Xiaomi/HyperOS, vivo/OriginOS, OPPO/ColorOS)*:
   - Enable **USB debugging (Security settings)** or **Disable permission monitoring** if your ROM restricts simulated input over ADB.

---

## Step 2: Pair HeyCC with Local Wireless ADB

1. Open **HeyCC → Settings → Power Tools → Wireless ADB**.
2. Tap **Pair Device**.
3. Use split-screen (or the pairing notification) to open **Settings → Developer options → Wireless debugging → Pair device with pairing code**.
4. Enter the 6-digit **Pairing Code** and **Pairing Port** into HeyCC.
5. Once paired, HeyCC connects to the local ADB daemon and reports **Connected**.

---

## Step 3: Run Automation in a Virtual Display

1. In **Settings → Power Tools → Virtual Display**, toggle **Enable Virtual Display**.
2. Choose a resolution preset (default `1080×1920` or tablet-friendly landscape if needed).
3. Start a chat in HeyCC and ask the agent to perform an app workflow (e.g., open an app, check a status page, or extract structured info).
4. HeyCC launches the target app on the off-screen virtual display while you continue using your phone normally. You can open the live mini-preview card anytime to watch or take over.

---

## Safety Checklist

- **Sensitive Apps**: Avoid running automated agents on banking, authenticator, or payment confirmation screens.
- **Stop Anytime**: Tap **Stop** in the active agent banner or notification shade to immediately cancel execution and tear down the virtual display.
- **Battery & Thermal**: Close idle virtual displays when finished so background apps do not keep waking the GPU.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Pairing succeeds, connection drops after reboot | Android resets Wireless Debugging on reboot | Re-enable **Wireless debugging** in Developer Options and tap **Reconnect** in HeyCC. |
| Tap/input commands ignored (`INJECT_EVENTS` denied) | OEM security restriction | Enable OEM-specific input permission (e.g., *USB debugging (Security settings)* or *Disable permission monitoring*) in Developer Options. |
| Black screen inside Virtual Display | Target app sets `FLAG_SECURE` | Apps with `FLAG_SECURE` (DRM / banking) intentionally block off-screen capture and cannot be automated. |
| App opens on main screen instead of Virtual Display | Target app already running in foreground | Close or background the app first so HeyCC can launch it cleanly on the virtual display ID. |

---

**See also**: [Android BYOK 60-Second Setup](android-byok-60s-setup.md) · [Mobile MCP Client Guide](android-mcp-mobile.md)
