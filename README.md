# Sketchboard ✏️

**A lightweight, zero-build, Excalidraw-inspired whiteboard in a single HTML file.**

Sketchboard is a fast, open-source virtual whiteboard app designed for wireframing, flowcharts, architecture diagrams, and quick sketches. It features a signature hand-drawn aesthetic powered by `rough.js` and requires no installation, no backend, and no build step. Just open the HTML file and start drawing!

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Vanilla JS](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)

---

## ✨ Features

### 🎨 Drawing & Styling
* **Shapes & Lines:** Rectangles (with adjustable rounded corners), Ellipses, Diamonds, Triangles, Lines, and Arrows.
* **Freehand & Text:** Pencil tool for sketching, and a robust Text tool with live inline editing.
* **Fill Styles:** Choose between hachure, solid, cross-hatch, zigzag, and dots.
* **Properties Panel:** Live-edit stroke color, background color, stroke width, opacity, roughness (sketchiness), and font sizes.

### 🗺️ Infinite Canvas
* **Pan & Zoom:** Scroll to pan, `Ctrl/Cmd + Scroll` (or pinch) to zoom. 
* **Hand Tool:** Hold `Space` or use the Hand tool (`H`) to navigate the canvas.
* **Grid:** Adaptive dot grid that scales with your zoom level.

### 🛠️ Object Manipulation
* **Resize & Rotate:** Drag corner handles to scale. Drag the top circular handle to rotate (hold `Shift` to snap to 15° increments).
* **Multi-Select:** Drag a marquee box or `Shift+Click` to select multiple objects and move/delete them as a group.
* **Z-Ordering:** Right-click to bring objects to the front or send them to the back.
* **Labels:** Double-click any shape to add a centered text label.

### 💾 File Management & Export
* **Custom File Format:** Save and open boards using the `.skbd` format (a structured JSON file).
* **Image Support:** Paste images directly from your clipboard (`Ctrl/Cmd+V`), drag and drop files onto the canvas, or use the Image tool.
* **PNG Export:** Download your canvas as a high-resolution transparent/white-background PNG.
* **Autosave:** Work is silently saved to your browser's `localStorage` so you never lose progress on refresh.

### 🔒 Security & UX
* **Canvas Lock:** Lock the board into a view-only mode to prevent accidental edits while presenting.
* **Right-Click Menus:** Context-aware menus for quick actions on objects and the canvas.
* **Undo/Redo:** Full history stack for all actions, including text edits and property changes.

---

## 🚀 Getting Started

Because Sketchboard is a single-file application, there is **no build process** required.

1. Clone the repository or download the `index.html` file.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Firefox, Safari, Edge).
3. *(Optional)* Host it on GitHub Pages, Netlify, or Vercel for instant online access.

*Note: An active internet connection is required on the first load to fetch `rough.js` and the `Caveat` web font via CDN.*

---

## ⌨️ Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| **Select Tool** | `V` |
| **Hand (Pan)** | `H` or hold `Space` |
| **Rectangle** | `R` |
| **Ellipse** | `O` |
| **Diamond** | `D` |
| **Triangle** | `G` |
| **Line** | `L` |
| **Arrow** | `A` |
| **Pencil** | `P` |
| **Eraser** | `E` |
| **Text** | `T` |
| **Image** | `I` |
| **Lock/Unlock Canvas**| `K` |
| **Undo / Redo** | `Ctrl/Cmd + Z` / `Ctrl/Cmd + Y` |
| **Save Board (.skbd)**| `Ctrl/Cmd + S` |
| **Duplicate** | `Ctrl/Cmd + D` |
| **Select All** | `Ctrl/Cmd + A` |
| **Delete** | `Delete` or `Backspace` |
| **Finish Text Edit** | `Enter` (Use `Shift+Enter` for newline) |

---

## 📂 The `.skbd` File Format

Sketchboard uses `.skbd` files to save your work. Under the hood, this is a standard JSON file containing metadata (version, timestamp) and an array of element objects (coordinates, styles, and base64 encoded image data). You can easily open `.skbd` files in any text editor to inspect the data, or write scripts to programmatically generate boards!

---

## 🤝 Support & Contributing

This project is actively maintained. For support, feature requests, changes, or upgrades, please reach out:

* **Creator:** Phillip De Suze
* **Email:** [pdesuze@outlook.com](mailto:pdesuze@outlook.com?subject=Sketchboard%20Support)

If you find a bug or want to contribute, feel
