# KILN Studio — App Download

Public download repository for the KILN Studio Android app. The app source code is kept in a separate **private** repository; this repository only publishes the installable APK.

## Download & install

- **[Kiln-Studio.apk](Kiln-Studio.apk)**
- Or open the [latest release](https://github.com/SpectreWareZ/Kiln-Studio-App/releases/latest) and install `Kiln-Studio.apk`.

APK details:
- Package: `com.kiln.studio`
- Version: `0.3.1` (versionCode `6`)
- Min Android: 7.0 (API 24)
- Signing certificate: existing FORMA Build release key (`CN=FORMA Build`)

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

The app has an AI button in the top bar that opens a persistent glass/panel assistant. It chats directly with a free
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

Anonymous AI Horde requests use a compact prompt and `max_length: 300` / context 512, so the default
no-key chat stays within the free-tier kudos/context limit.

### AI panel

AI Chat is not in the menu. Use the labeled **AI** button in the top bar to open a persistent
non-modal side panel; it stays open while you edit the scene and remembers whether it was open.

### Premium AI assistant panel

The AI assistant is a professional docked/resizable KILN AI panel that follows the app theme, with a model
selector, status indicator, minimize/close, copy response, stop generation, clear conversation,
image attachment, six quick actions, live activity and a "What AI did" action log. Complex scene changes
show a review/preview card with Apply/Cancel before they run.

## Own MCP server endpoint

Connectors has an **Own MCP server** field. This build defaults to the KILN-owned Cloudflare Workers
endpoint for both scene relay and MCP tools. The field can override it with another HTTPS server.

## Live MCP endpoint

The app now defaults to the KILN-owned MCP server:

- Endpoint: `https://kiln-studio-mcp.projectxz.workers.dev/?key=<key>`
- Health: https://kiln-studio-mcp.projectxz.workers.dev/health
- Source: https://github.com/SpectreWareZ/Kiln-Studio-MCP
- 79 tools, Cloudflare Workers + D1

Connectors -> Own MCP server remains available for a custom endpoint.

### Selection, snapshots and editor history

MCP now has 79 tools. Added studio tools include `select_parts`, `get_selection`,
`clear_selection`, `get_scene_summary`, `get_part`, `find_parts`, `delete_selected`,
`duplicate_selected`, `list_materials`, `list_animation_presets`, `list_export_formats`,
`snapshot_scene`, `restore_snapshot`, `clear_snapshot`, `undo` and `redo`. The app syncs
selection through the scene and exposes editor undo/redo to the MCP queue.

Export tools added: `export_model` and `export_rbxm` (app downloads the file to Downloads).

## Blender-style tool window on mobile

The top bar has a **Command Search** button that opens a touch-friendly window listing all KILN
tools and panels: shapes, mesh tools, PBR, material, paint, rig, render, screenshot, export/import,
view presets, undo/redo, theme, connectors and AI Chat. Search and tap — no keyboard shortcuts.

Right-click a part or long-press on touch to open the part context menu: Duplicate, Delete,
Material, Focus, Drop to ground, Mirror X/Z, Add joint, Hide and Lock. The touch dock
(Select/Move/Rotate/Size/Add/Paint/Copy/Delete) stays available.

### New project isolation

Pressing New resets the scene, joints, selection, RIG, animations, render mode, undo history and
last-session autosave. It also pushes an empty scene immediately to MCP and temporarily ignores
incoming MCP scene versions, so an old AI-edited scene cannot pull itself back in.

### Performance mode for large scenes

Performance mode activates automatically at 200+ parts, or manually from Command Search →
Performance mode. It lowers the WebGL pixel ratio to 1, disables shadows/PBR environment, skips
particle/spawn effects, throttles panel/history/MCP updates, and skips unchanged part updates.
Use the same command to force it on or off.

### Rust core (first migration unit)

The HTML/CSS UI is unchanged. Primitive geometry for block, ball, cylinder, wedge and corner is now
generated by a Rust `wasm32-unknown-unknown` core embedded in the app (`tools/build-rust-core.mjs`).
The Three.js renderer and existing UI shell remain; this is the first unit of the staged
Rust migration, not yet a full rewrite.

### Rust mesh signature

The Rust WASM core now also computes the mesh signature (`msig`) used by scene sync, via
`KilnRustMsig`. Primitive geometry (`block`, `ball`, `cyl`, `wedge`, `corner`) and mesh signatures
are Rust; the UI, Three.js renderer and remaining logic are still the existing WebView/JS.

### Rust transform math

The Rust WASM core now also computes `worldVerts` (Euler XYZ rotation, scale, translation) used by
export and mesh tools, via `KilnRustWorldVerts`. It matches the JS result within floating-point
tolerance and falls back to JS when WASM is unavailable.

### Rust animation sampling

The Rust WASM core now evaluates rig animation keyframes (`sample`): quaternion slerp, linear/smooth/
constant easing, and Euler XYZ conversion. It falls back to JS if WASM is unavailable and matches
the JS result within floating-point tolerance.

### Rust editable primitive meshes

The Rust WASM core now also generates the editable primitive meshes (`primMesh`) for
block, ball, cylinder, wedge and corner used by the mesh engine/tools, with a JS fallback.

### Rust mesh normal repair

`fixNormals` (face adjacency orientation repair + outward volume correction) is now handled by the
Rust WASM core (`KilnRustFixNormals`) with JS fallback.

### Rust boolean CSG

Boolean operations (union / difference / intersect) now use the Rust WASM core backed by
`manifold3d` (`KilnRustBoolean`), with the old JS BSP fallback. Volume checks match the old result.

### Rust UV unwrap

Planar, cylinder and sphere UV unwrap modes now run in the Rust WASM core
(`KilnRustUnwrapBase`), matching the JS UV layout within tolerance; smart/box/lightmap
remain JS for now with fallback.

### Rust UV smart/box charts

UV smart/auto charting, cube/box charts and shelf packing now run in the Rust WASM core
(`KilnRustUnwrapBase` also handles auto/box), with JS fallback. Planar/cylinder/sphere layouts
match the old JS output exactly; smart/box/lightmap are valid 0..1 UV with chart metadata.

### Rust OBJ export

The `toObj` OBJ writer (scene export) now runs in the Rust WASM core (`KilnRustToObj`),
with JS fallback. Primitive + mesh parts are exported with the same text format.

### Performance mode draw-call batching

In Performance Mode, non-selected visible parts are merged into one vertex-colored
BufferGeometry (`__perfBatch`) and their individual meshes are hidden. Selected parts stay
individual so the selection outline and Properties editing still work. Disabling Performance Mode
restores individual meshes and removes the batch. This cuts WebGL draw calls for large scenes.

### Rust STL import

Binary and ASCII STL parsing now runs in the Rust WASM core (`MESH_IO.parseSTL` via
`KilnRustParseSTL`), with JS fallback. Vertex welding and degenerate triangle filtering match the
old parser.
