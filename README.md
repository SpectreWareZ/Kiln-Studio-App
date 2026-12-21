# KILN Studio — App Download

Public download repository for the KILN Studio Android app. The app source code is kept in a separate **private** repository; this repository only publishes the installable APK.

## Download & install

- **[Kiln-Studio.apk](Kiln-Studio.apk)**
- Or open the [latest release](https://github.com/SpectreWareZ/Forma-Studio-App/releases/latest) and install `Kiln-Studio.apk`.

APK details:
- Package: `com.kiln.studio`
- Version: `0.3.1` (versionCode `6`)
- Min Android: 7.0 (API 24)
- Signing certificate: `CN=FORMA Build`

Install: allow "Install unknown apps" for the browser/file manager if Android asks, then open the APK.

## What is included

- Free mode — no login screen
- English UI with readable Inter text
- 3D building, mesh tools, parts, export/import, connectors/MCP
- Works offline; cloud features are optional

## Notes

- This repository contains **no source code**.
- Source access is restricted to the repository owner.

## In-app updates

KILN Studio checks the public GitHub release feed on launch. When a newer release exists it shows the
release notes and an Update button; the app downloads the APK and opens Android's installer directly.
Android still requires the final Install tap and may ask once to allow installing unknown apps.

## Built-in AI Chat

The app now has an AI button in the top bar and **More → AI Chat**. It chats directly with a free
AI Horde endpoint by default (no API key, anonymous queue), and can execute one scene action per
message via the in-app `run_code` API. AI Settings lets you switch to an OpenAI-compatible endpoint
(Pollinations/OpenRouter/custom URL + key).

### OpenCode Zen provider

AI Settings now includes **OpenCode Zen** in the provider dropdown. Press **Login with OpenCode**
to open `https://opencode.ai/auth`, sign in, create/copy an API key, paste it into the API key field
and Save. The app uses `https://opencode.ai/zen/v1/chat/completions` with model `big-pickle` by
default; you can choose another OpenCode Zen model.

### OpenCode account login (no API key)

AI Settings now has **OpenCode account — login (no API key)**. Press **Login with OpenCode** to get
an OpenCode device code, complete sign-in in the browser, and the app stores the OpenCode OAuth
tokens. It then uses the OpenCode Zen endpoint without asking for an API key. The app also includes a
native HTTP bridge so OpenCode's CORS-restricted endpoints and login work inside the WebView.

### AI chat UX

The AI chat has quick-action buttons (red block, simple house, scene info), a live activity line while
the AI is thinking/running a scene action, and a "What AI did" expandable step list showing the exact
code and result/logs for every action.

### Free AI Horde token cap

Anonymous AI Horde requests now use `max_length: 512`, the free-tier output ceiling, so the default
no-key chat no longer fails with `403 KUDOS` for requests over 512 tokens.

### AI panel

AI Chat is no longer in the menu. Use the labeled **AI** button in the top bar to open a persistent
non-modal side panel; it stays open while you edit the scene, remembers whether it was open, and
focuses the input so you can type immediately.

### Premium AI assistant panel

The AI assistant is now a professional docked/resizable KILN AI panel: purple-to-cyan accents, model
selector, status indicator, minimize/close, copy response, stop generation, clear conversation,
image attachment, six quick actions, live activity and a "What AI did" action log. Complex scene changes
show a review/preview card with Apply/Cancel before they run.

## Own MCP server endpoint

Connectors now has an **Own MCP server** field. It accepts an HTTPS URL (for example a Deno Deploy
deployment of the KILN Studio MCP server) and uses that same server for both scene relay and MCP
tools. The live endpoint is the Cloudflare Workers deployment above.

## Live MCP endpoint

The app now defaults to the KILN-owned MCP server:

- Endpoint: `https://kiln-studio-mcp.projectxz.workers.dev/?key=<key>`
- Health: https://kiln-studio-mcp.projectxz.workers.dev/health
- Source: https://github.com/SpectreWareZ/Kiln-Studio-MCP
- 61 tools, Cloudflare Workers + D1

Connectors -> Own MCP server remains available for a custom endpoint.
