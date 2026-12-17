# Flux — Cubic Bézier Curve Editor for After Effects

A free, lightweight Adobe After Effects CEP extension for creating, previewing, managing, and applying custom cubic Bézier easing curves. Inspired by [Flow](https://aescripts.com/flow/) — free to use, fast, and customizable.

---

## Features

### Curve Editor & Canvas
- **Interactive cubic Bézier canvas** with tight framing and **auto-scaling Y axis** for overshoot and bounce curves.
- **Ghost curve comparison** with adjustable opacity and one-click swap.
- **Handle locking** — click `P1` or `P2` to lock a handle while adjusting the other.
- **Precision drag modifiers**:
  - `Shift`-drag: lock Y (or snap to `0`/`1` edge when enabled in Settings).
  - `Ctrl`-drag (Windows) / `Cmd`-drag (macOS): lock handle distance.
  - `Alt`-drag: lock handle direction.
  - `Ctrl+Alt`-drag: mirror the opposite handle.
- **Grid snapping** with configurable snap step and snap distance threshold.
- **Live on-canvas preview** animation with configurable duration.
- **Undo / Redo** history (`Ctrl+Z`, `Ctrl+Shift+Z`, `Ctrl+Y`), **Flip** (reverse), and **Reset to ease**.
- Optional **CSS `cubic-bezier(...)` string row** with one-click copy.

### After Effects Integration
- **Apply as Keyframe Ease (Speed / Influence)** — supports `1D`, `2D`, `3D`, `2D Spatial`, `3D Spatial`, `Color`, `Custom Value`, and `Shape` properties for both single keyframes and keyframe pairs.
- **Apply as Expression** — applies a self-contained cubic Bézier expression with your choice of solver:
  - **Safeguarded Newton-Raphson** (default, fast and numerically stable)
  - **Exact closed-form cubic solver** (toggle in Settings)
- **Read from AE** — reads selected keyframes and dimensions (including negative slopes) and loads any curve back into the editor.

### Preset Libraries & Views
- **Multiple libraries** — keep a `Default` library and create custom libraries with optional default presets.
- **Cards & List view modes** — switch between visual grid **Cards** (default) and compact **List** rows (always shows preset name) in Settings.
- **One-click or `Shift+Click` apply** — enable **Click preset to apply to AE** in Settings, or hold `Shift+Click` on any preset anytime to load and apply immediately.
- **Direct manipulation** — drag presets to reorder, drag onto the delete button to remove, or use **Select Mode** for bulk actions (`Esc` to cancel).
- **Flexible Import & Export**:
  - Copy/paste JSON via clipboard or import/export `.json` files via native After Effects dialogs.
  - Accepts both **Flux preset JSON** (`name`, `p1x`, `p1y`, `p2x`, `p2y`) and **legacy `graphs.json`** (`label`, `bezier`) formats directly.
  - Prompts on import to either **create a new library** or **add to the current library**.

### Layout, Theme & Customization
- **Vertical, Horizontal, and Auto layouts** — with **Left / Right** panel side selection for Horizontal and Auto modes.
- **Resizable canvas** with persistent sizing across After Effects restarts and a configurable **Resizer snap (%)** threshold (`0%`–`40%`, `0%` = off).
- **Full-page vertical scroll toggle** *(Vertical mode only)* — keep only the preset list scrollable (default), or scroll the whole panel with the canvas height capped to 1:1.
- **Dockable coordinate inputs** (`Canvas`, `Presets`, or `Auto`).
- **Dark, Light, and System themes** (System tracks After Effects' panel brightness) plus custom accent colors.
- **Auto-hide top bar** and **collapsible, drag-reorderable action toolbar** (never clips the toggle button on narrow panels).
- **Draggable Settings popup** (drag by header, edges, or `Ctrl`/`Cmd`) with backdrop opacity, UI scaling (default min scale `0.75`), decimal precision, tooltips, quick guide, and toast notifications with **Copy session log**.

---

## Requirements

- Windows or macOS
- Adobe After Effects CC 2017 (14.0) or later (tested on AE 2025)
- [aescripts ZXP Installer](https://aescripts.com/learn/zxp-installer) (for `.zxp` installation)

---

## Video Guide

- YouTube Walkthrough (earlier version): [Watch here](https://youtu.be/V19eBzCciJU?si=yBVhxdyaBgPsWJ44)

---

## Installation

### Recommended (ZXP Installer)
1. Download the latest `Flux.zxp` (or `BezierCurveEditor.zxp`) from the [GitHub Releases](https://github.com/Vergil1000x/Bezier_Curve_Editor/releases) page.
2. Install and open [aescripts ZXP Installer](https://aescripts.com/learn/zxp-installer).
3. Drag the `.zxp` file into the ZXP Installer window and install it for After Effects.
4. In After Effects, go to `Edit > Preferences > Scripting & Expressions` (Windows) or `After Effects > Preferences > Scripting & Expressions` (macOS) and enable **Allow Scripts to Write Files and Access Network**. *(On older versions, check under `Preferences > General`.)*
5. Restart After Effects.
6. Open the panel via **`Window > Extensions > Flux`**.

### Manual Installation (Development / Fallback)
1. Extract the extension folder (or rename `.zxp` to `.zip` and extract it).
2. Copy the folder into:
   - **Windows**: `C:\Users\<YourUsername>\AppData\Roaming\Adobe\CEP\extensions\`
   - **macOS**: `~/Library/Application Support/Adobe/CEP/extensions/`
3. Enable unsigned CEP extensions (`PlayerDebugMode`) for your CSXS version (commonly `11` or `12`):
   - **Windows** (Command Prompt):
     ```cmd
     reg add HKCU\Software\Adobe\CSXS.12 /v PlayerDebugMode /t REG_SZ /d 1 /f
     ```
   - **macOS** (Terminal):
     ```bash
     defaults write com.adobe.CSXS.12 PlayerDebugMode 1
     ```
4. Restart After Effects and open **`Window > Extensions > Flux`**.

---

## Usage

1. Open **Flux** from `Window > Extensions > Flux`.
2. **Shape a curve**:
   - Drag `P1` and `P2` handles on the canvas, or type exact values into the coordinate inputs.
   - Click a preset (or `Shift+Click` to immediately apply it to selected keyframes).
   - Click **`P1` / `P2`** labels to lock/unlock a handle.
   - Expand the action toolbar (`<`) for **Reset**, **Flip**, **Swap with ghost**, **Read from AE**, **Snap**, **Expression mode**, and **Play preview**.
3. **Apply to After Effects**:
   - Select one or more properties or keyframes in your active composition.
   - Click the **Apply** button (`publish` icon).
   - Toggle the **Functions (`ƒx`)** icon to apply the curve as an expression instead of keyframe easing.
4. **Read from After Effects**:
   - Select keyframes in AE and click the **Read** icon to inspect and load easing curves per property, keyframe pair, and dimension.
5. **Import presets (including `graphs.json`)**:
   - Use the **Paste JSON** or **Open `.json` file** buttons in the preset bar.
   - Choose **OK** to import into a **new library**, or **Cancel** to add to the currently selected library.

### Preset JSON Formats
**Flux format (recommended):**
```json
[
  { "name": "ease", "p1x": 0.25, "p1y": 0.1, "p2x": 0.25, "p2y": 1.0 },
  { "name": "overshoot", "p1x": 0.0, "p1y": 0.6, "p2x": 0.2, "p2y": 1.4 }
]
```

**Legacy `graphs.json` format (also supported on import):**
```json
[
  { "label": "Ease", "bezier": "0.25,0.1,0.25,1" }
]
```

### Keyboard Shortcuts
| Shortcut | Action |
| --- | --- |
| `Ctrl+Z` / `Cmd+Z` | Undo curve change |
| `Ctrl+Shift+Z` or `Ctrl+Y` | Redo curve change |
| `Ctrl+,` / `Cmd+,` | Open / close Settings |
| `Shift+Click` *(preset)* | Load preset and immediately apply to selected AE keyframes |
| `Esc` | Close popup or cancel multi-select |

---

## Troubleshooting

- **Extension does not appear in `Window > Extensions`**:
  - Confirm the folder is inside the CEP `extensions` directory and contains `CSXS/manifest.xml`.
  - Confirm `PlayerDebugMode` matches your After Effects CSXS version (`CSXS.11` for AE 2022–2023, `CSXS.12` for AE 2024+).
  - Restart After Effects.
- **Apply to AE shows an error**:
  - Make sure an active composition is open and at least one animated property or keyframe is selected.
  - Expression mode requires at least two selected keyframes on a property that supports expressions.
- **Icons appear as text (e.g., `publish`, `settings`)**:
  - Ensure `fonts/MaterialSymbolsOutlined.woff2` and `.ttf` exist at `../fonts/` relative to `css/styles.css` (or that `fontConv.py` embedded the base64 `@font-face` rule in `css/styles.css`).
- **Reporting bugs**:
  - Open **Settings > Notifications > Copy session log** and attach the copied log to your report.

---

## Uninstall

### Using ZXP Installer
1. Open **aescripts ZXP Installer**.
2. Locate **Flux** (or **Bezier Curve Editor**) and click **Uninstall**.
3. Restart After Effects.

### Manual Uninstall
1. Delete the extension folder from:
   - **Windows**: `C:\Users\<YourUsername>\AppData\Roaming\Adobe\CEP\extensions\`
   - **macOS**: `~/Library/Application Support/Adobe/CEP/extensions/`
2. *(Optional)* Remove `PlayerDebugMode`:
   - **Windows**: `reg delete HKCU\Software\Adobe\CSXS.12 /v PlayerDebugMode /f`
   - **macOS**: `defaults delete com.adobe.CSXS.12 PlayerDebugMode`
3. Restart After Effects.

---

## Support & Feedback

- **Discord**: [Join the community](https://www.discord.gg/kMdnrGGf3p)
- **YouTube**: [Vergil1000](https://www.youtube.com/@Vergil1000)
- **Email**: [koushikmallick2002@gmail.com](mailto:koushikmallick2002@gmail.com)
- **Feedback Form**: [Submit bugs or suggestions](https://docs.google.com/forms/d/e/1FAIpQLSfymHk5ygvyQy5AHubEUOJSiPmvneQtD9l3aKD0JqJ7VcTisg/viewform?usp=sharing)

---

## Notes

- Packaged with a self-signed certificate; no Adobe Marketplace subscription required.
- Updates and releases are published on [GitHub Releases](https://github.com/Vergil1000x/Bezier_Curve_Editor/releases).

## Acknowledgements

- **[After Effects Scripting Guide](https://ae-scripting.docsforadobe.dev/)** — ExtendScript API reference for `KeyframeEase` and temporal easing.
- **[grishka/AE CubicBezier.jsx](https://gist.github.com/grishka/83755b852a1968b8a98e2153eb5c060f)** — reference for converting cubic Bézier curves to speed and influence.
- **[zepha (CodePen)](https://codepen.io/zepha/pen/gapMVW)** — inspiration for cubic Bézier graph rendering.
- **[Vergil1000](https://www.youtube.com/@Vergil1000)** — creator, maintainer, packaging, and documentation.
- Built with assistance from **ChatGPT**, **Grok** and **Gemini**.

## License

- Free for personal use only.
- Do not resell or redistribute as your own work.
- You may share the `.zxp` package and preset `.json` files for personal use with credit to **Vergil1000x**.