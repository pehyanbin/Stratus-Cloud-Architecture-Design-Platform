<div align="center">

# ☁️ Stratus — Cloud Architecture Studio

**A draw.io-style diagram editor for Zabbix × AWS architectures, built with vanilla HTML, CSS & JavaScript.**

macOS glassmorphism · GNOME-inspired layout · dark theme · zero dependencies · single file  

Built using <b>Qwen 4 Max</b>  

![HTML](https://img.shields.io/badge/HTML5-single_file-FF9900?style=flat-square)
![CSS](https://img.shields.io/badge/CSS3-glassmorphism-38BDF8?style=flat-square)
![JS](https://img.shields.io/badge/JavaScript-vanilla_ES6+-FBBF24?style=flat-square)
![Dependencies](https://img.shields.io/badge/dependencies-0-34D399?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8C5CF6?style=flat-square)

</div>

---

## Overview

**Stratus** is a browser-based architecture diagramming platform tailored for designing **Zabbix monitoring topologies on AWS**. It ships as one self-contained `stratus.html` file — no build step, no frameworks, no backend. Open it and a fully-populated example architecture (VPC, subnets, ALB, EC2 agents, Zabbix Server/Proxy/DB/Web, Grafana, SNS alerting) is already on the canvas.

Everything renders on a single HTML5 `<canvas>`: pan/zoom viewport, smart alignment guides, animated data-flow connections, a live minimap, and a context-aware inspector — wrapped in a frosted-glass dark UI with macOS traffic lights and a GNOME-style header/status bar.

## Features

### 🎨 Editor
- **Drag & drop library** — 70+ components across Compute, Storage, Database, Network, Security, Management, Zabbix, General, Basic shapes and Containers, with live search and category chips.
- **Basic shapes** — rectangle, rounded rectangle, circle (aspect-locked), ellipse, diamond, triangle, hexagon, parallelogram; each with centered labels.
- **Full shape styling** — fill color, outline color, outline style (**solid / dashed / dotted**), border width **0–12 px**, plus a dedicated **transparent / no-color** swatch for fill, outline and text.
- **Containers** — AWS Region, VPC, Subnet, Availability Zone, Zabbix Zone, Group. Dragging a container moves everything inside it; optional "delete with contents".
- **Connections** — pull from cyan ports or use the Connect tool; **curve / elbow / straight** routing, arrowheads (→ ↔ —), labels, dashed lines, and animated **flow** dashes for live data paths.
- **True z-ordering** — bring to front, bring forward, send backward, send to back (buttons, context menu, shortcuts).
- **Precision tools** — grid snap (dots/lines/off, 12–48 px), magenta smart-alignment guides, marquee multi-select, resize handles, arrow-key nudging, align (6 ways) & distribute, one-click **auto-layout** (layered graph layout).
- **Editing** — double-click inline rename for nodes/shapes/containers/connections/text, duplicate, copy/paste, undo/redo (90 steps), destructive actions always offer **Undo** via toast.
- **Navigation** — scroll to pan, ⌘/Ctrl+scroll to zoom at cursor, pinch-zoom on touch, fit-to-view, live **minimap** with click-to-jump viewport.

### 💾 Export & persistence
| Format | Purpose | Options |
|---|---|---|
| **PNG** | Docs, wikis, runbooks | 1×/2×/3× scale, padding, transparent background, optional grid, **copy to clipboard** |
| **JPG** | Compact sharing | 1×/2×/3× scale, padding, solid background, optional grid |
| **`.stratus`** | **Editable project file** | Full JSON snapshot — re-import anytime to continue editing |

- **Round-trip editing**: `Save` (⌘S) downloads a `.stratus` project; `Import` (⌘O) or **drag-and-drop the file anywhere onto the app** restores nodes, connections, styles, canvas settings and even the exact viewport.
- **Autosave** to `localStorage` with a live status indicator — refresh the page and your work is still there.
- Export modal includes a **live preview** (checkerboard for transparency) and final pixel dimensions.

### 🖥 Interface
- Frosted-glass panels (`backdrop-filter`) over a drifting aurora background with film grain.
- macOS **traffic lights**: 🔴 new diagram · 🟡 focus mode (hide panels) · 🟢 fullscreen.
- GNOME-style centered document title, segmented tool switcher, and a monospace status bar (counts, selection, hints, cursor coords, zoom, save state).
- Context menus, glass toasts with action buttons, modals, custom scrollbars.
- Responsive: side panels become overlays under 1080 px; touch drag, pinch zoom and tap-to-add work on mobile.
- Typography: **Inter** (UI), **Space Grotesk** (display), **JetBrains Mono** (data) via Fontsource CDN — falls back to system fonts offline.

## Quick start

```bash
# Option 1 — just open it
open stratus.html            # macOS
start stratus.html           # Windows
xdg-open stratus.html        # Linux

# Option 2 — serve locally (recommended for clipboard export)
python3 -m http.server 8080
# → http://localhost:8080/stratus.html
```

> Requires a modern evergreen browser (Chrome, Edge, Firefox, Safari). No internet needed except for web fonts; the app is fully functional offline.

**First run:** the Zabbix-on-AWS example loads automatically. Press <kbd>?</kbd> for the shortcut sheet, or use the red traffic light to start blank.

## Keyboard shortcuts

| Action | Shortcut | Action | Shortcut |
|---|---|---|---|
| Select / Pan / Connect tool | <kbd>V</kbd> <kbd>H</kbd> <kbd>C</kbd> | Undo / Redo | <kbd>⌘Z</kbd> / <kbd>⌘⇧Z</kbd> |
| Pan canvas | scroll · drag · <kbd>Space</kbd>+drag | Duplicate | <kbd>⌘D</kbd> |
| Zoom at cursor | <kbd>⌘</kbd>+scroll | Copy / Cut / Paste | <kbd>⌘C</kbd> <kbd>⌘X</kbd> <kbd>⌘V</kbd> |
| Fit view / 100 % | <kbd>F</kbd> or <kbd>0</kbd> / <kbd>1</kbd> | Select all | <kbd>⌘A</kbd> |
| Zoom in / out | <kbd>+</kbd> / <kbd>−</kbd> | Delete | <kbd>⌫</kbd> |
| Rename | double-click | Nudge (×grid with ⇧) | arrow keys |
| Bring to front / back | <kbd>⌘]</kbd> / <kbd>⌘[</kbd> | Save project | <kbd>⌘S</kbd> |
| Bring forward / backward | <kbd>⌘⌥]</kbd> / <kbd>⌘⌥[</kbd> | Export / Import | <kbd>⌘E</kbd> / <kbd>⌘O</kbd> |
| Auto-layout | <kbd>L</kbd> | Cycle grid style | <kbd>G</kbd> |
| Shortcuts & help | <kbd>?</kbd> | Cancel / deselect | <kbd>Esc</kbd> |

*On Windows/Linux use <kbd>Ctrl</kbd> / <kbd>Alt</kbd> in place of <kbd>⌘</kbd> / <kbd>⌥</kbd>.*

## The `.stratus` project format

A `.stratus` file is plain JSON — versioned, human-readable, and safe to diff or generate programmatically:

```jsonc
{
  "app": "stratus",
  "version": 1,
  "name": "Zabbix observability on AWS",
  "savedAt": "2026-12-06T12:00:00.000Z",
  "settings": { "bg": "nebula", "grid": "dots", "gridSize": 24, "snap": true, "...": "..." },
  "view": { "px": 120, "py": 40, "z": 0.72 },
  "nodes": [
    { "id": "zs", "kind": "service", "icon": "zserver", "label": "Zabbix Server",
      "sub": "v7.0 LTS", "x": 970, "y": 300, "w": 182, "h": 66, "color": "#F0333A" },
    { "id": "shBadge", "kind": "shape", "shape": "circle", "x": 1330, "y": 84,
      "w": 88, "h": 88, "fill": "#F0333A", "stroke": "transparent",
      "strokeStyle": "solid", "strokeWidth": 0, "label": "24×7", "textColor": "#FFFFFF" }
    // kinds: service | container | shape | text
  ],
  "edges": [
    { "id": "e1", "from": "zproxy", "to": "zs", "label": "10051",
      "style": "curve", "color": "#F0333A", "width": 2,
      "dashed": false, "flow": true, "arrows": "end" }
  ]
}
```

Import validates and sanitizes the document (unknown fields tolerated, dangling edges dropped, geometry clamped), so hand-edited files load safely. `"transparent"` is a first-class value for `fill`, `stroke` and `textColor`.

## Architecture

```
stratus.html
├── <style>    Design system: glass surfaces, aurora bg, controls, responsive rules
├── <body>     Top bar · Library · Canvas stage (+minimap, editor layer) · Inspector · Status bar
└── <script>   ~1,900 lines of dependency-free ES6
    ├── utils / icon + glyph vector library (drawn on canvas, no image assets)
    ├── catalog & state (S = document, V = viewport, sel, hist)
    ├── geometry (anchors, bézier/elbow routing, hit-testing, bounds)
    ├── renderer (single rAF loop, dirty-flag, DPR-capped, flow animation)
    ├── interaction (pointer events: drag/resize/marquee/connect/pinch)
    ├── operations (z-order, align/distribute, auto-layout, clipboard)
    ├── inspector (declarative HTML + event delegation, live bindings)
    └── persistence (autosave, undo stack, PNG/JPG/.stratus export & import)
```

**Performance notes:** rendering is demand-driven (dirty flag) unless flow animation is active; device-pixel-ratio is capped at 2; exports are pixel-budgeted (~18 MP) with automatic scale-down.

## Browser support

| Capability | Chrome / Edge | Firefox | Safari |
|---|---|---|---|
| Editor, export PNG/JPG, `.stratus` round-trip | ✅ | ✅ | ✅ |
| Copy PNG to clipboard | ✅ | ⚠️ falls back to download | ✅ (14+) |
| Glass blur / aurora backdrop | ✅ | ✅ | ✅ (with `-webkit-` prefix, included) |

## Roadmap ideas

- SVG export · multi-page diagrams · swimlane auto-containment
- Custom icon import · edge waypoint editing · grouping/locking
- Real-time collaboration (WebSocket CRDT) · Zabbix template-aware annotations

## License

MIT — use it, fork it, ship it. AWS and Zabbix names/marks belong to their respective owners; icons here are original simplified glyphs.

---

<div align="center">
<sub>Built with a single canvas, three fonts, and no dependencies. Drop a <code>.stratus</code> file on the window and keep building. ☁️</sub>
</div>
