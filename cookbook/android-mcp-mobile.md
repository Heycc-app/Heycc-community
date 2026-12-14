# Mobile MCP Client Guide for Android

**HeyCC** includes a native [Model Context Protocol (MCP)](https://modelcontextprotocol.io) client so your AI agent on Android can discover and invoke external tools — GitHub, Notion, Home Assistant, calendars, databases, or self-hosted NAS utilities — directly from mobile chat.

---

## Supported Transports

| Transport | Best For | URL Example |
| :--- | :--- | :--- |
| **Streamable HTTP** (Recommended) | Modern cloud & self-hosted MCP servers | `https://mcp.example.com/mcp` |
| **SSE (Server-Sent Events)** | Legacy HTTP MCP servers | `https://mcp.example.com/sse` |

> **Tip**: For home-lab or NAS MCP servers, expose them privately over **Tailscale / WireGuard** or protect public endpoints with **Cloudflare Access / Bearer tokens**.

---

## Adding an MCP Server in HeyCC

1. Open **Settings → MCP Servers**.
2. Tap **Add Server**.
3. Fill in the connection fields:
   - **Name**: A short label (e.g., `home-assistant`, `github`, `nas-tools`)
   - **Transport**: `Streamable HTTP` or `SSE`
   - **Endpoint URL**: Full HTTPS (or private Tailscale/LAN HTTP) URL
   - **Headers** *(optional)*: Add authentication headers such as:
     ```text
     Authorization: Bearer <your-token>
     ```
4. Tap **Save & Connect**.
5. HeyCC performs MCP `initialize` + `tools/list` and displays the discovered tool count.

---

## Practical Mobile MCP Workflows

- **Developer On-Call**: Connect a GitHub or Linear MCP server to triage issues, inspect PR diffs, and draft release notes from your phone or tablet.
- **Smart Home & Homelab**: Connect a Home Assistant or NAS MCP server over Tailscale to check container health, disk usage, or trigger scenes with natural language.
- **Personal Knowledge Base**: Connect a Notion, Obsidian bridge, or SQLite MCP server to search and append notes on the go.

---

## Safety & Tool Approval Best Practices

- **Principle of Least Privilege**: Issue scoped, read-only tokens when you only need search/query capabilities.
- **Review Destructive Tool Calls**: Keep explicit confirmation enabled for write/delete/send actions so the model never executes irreversible changes silently.
- **Disable Unused Servers**: Toggle off MCP servers you are not actively using to keep the system prompt lean and reduce token cost.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `Tools: 0` after connect | Wrong path (`/sse` vs `/mcp`) or auth rejected | Verify the exact endpoint path and `Authorization` header with `curl` from another machine. |
| Disconnects on mobile data | Carrier NAT drops long-lived idle SSE streams | Prefer **Streamable HTTP** transport when available. |
| TLS handshake error on LAN | Self-signed certificate | Use Tailscale HTTPS (`tailscale serve`) or a valid Let's Encrypt certificate. |

---

**Next**: [Power Edition: Virtual Display & Wireless ADB →](android-power-virtual-display-adb.md)
