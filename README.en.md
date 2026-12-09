<div align="center">

<img src="assets/logo.png" width="64" height="64" alt="Homura Studio Logo" />

<h1>Homura Studio</h1>

<p>Your typesetting assistant for Aegisub.</p>

<p><a href="README.md">Русский</a> &nbsp;|&nbsp; <strong>English</strong></p>

<p>Text, Shapes, SVG · Multi-stroke &amp; Gradients · Auto Style &amp; Blur Match · Surface Mesh · Planar Tracking · Rotoscoping &amp; Cut · Cleaning, Content-Aware Fill, Smart Fill &amp; Paint</p>

<p>
  <a href="https://github.com/Xvlsz/HomuraStudio/releases/latest">
    <img src="assets/btn_install_en.png" width="190" alt="Install" />
  </a>
</p>

<p>
  <a href="#features">Tools</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#themes">Themes</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="https://github.com/Xvlsz/HomuraStudio/releases/latest">Releases</a> ·
  <a href="#support">Support</a>
</p>

<p><a href="https://github.com/Xvlsz/HomuraStudio/releases/latest"><img src="https://img.shields.io/badge/Release-v1.0-1E7E8C?style=flat-square" alt="Release" /></a> <a href="#requirements"><img src="https://img.shields.io/badge/Host-Aegisub_3.2%2B-3668C4?style=flat-square" alt="Host" /></a> <a href="#requirements"><img src="https://img.shields.io/badge/Platform-Windows_x64-475569?style=flat-square" alt="Platform" /></a> <a href="#installation"><img src="https://img.shields.io/badge/Installer-One--Click_Setup-2ea043?style=flat-square" alt="Installer" /></a> <a href="#themes"><img src="https://img.shields.io/badge/UI-RU_%7C_EN_%C2%B7_6_Themes-7356BD?style=flat-square" alt="UI" /></a></p>

<br/>

<img src="assets/hero_demo.webp" width="900" alt="Homura Studio Overview" />

<p><sub>Homura Studio Overview</sub></p>

</div>

---

<h2 id="features">Studio Features</h2>

### 1. Main Studio

Compose your entire scene on the main canvas with accurate Aegisub color matrix compensation. Organize layers into folders, save multi-layer scenes into a preset library, and edit quickly. Alongside text and vector shapes, direct SVG code work is supported. Any layer can have up to 7 independent outlines, multi-stop gradients, per-glyph edits, 16 Warp presets with manual mesh grids, two perspective modes (exportable as native tags or vector drawings), and bounding-box or magic-wand alignment inside dialogue bubbles.

<div align="center">
  <img src="assets/module_1_main.webp" width="900" alt="Homura Studio Main Workspace" />
</div>

### 2. Surface Mesh

A tool for complex surfaces where flat 3D tags are not enough: crumpled paper, clothing fabric, an open book, a can, or a curved sign. Using dedicated tools, you can define corners, horizontal and vertical guides, 3D height creases, and shape geometry with an adjustable Sculpt brush. A step-by-step interactive guide is also built right into the window.

<div align="center">
  <img src="assets/module_2_persp.webp" width="900" alt="Surface Mesh" />
</div>

### 3. Timeline & Graph Editor

A non-linear editor with individual property tracks for each layer. For fine-tuning motion, a Graph Editor powered by cubic Bézier curves and presets is built in. Folder animations are inherited by nested layers automatically, and from any frame on the timeline you can launch the tracker or jump straight to cutting, patches, and blur masks.

<div align="center">
  <img src="assets/module_3_timeline.webp" width="900" alt="Timeline & Graph Editor" />
</div>

### 4. Motion Tracker

The built-in tracker reliably holds onto objects through sudden camera moves, zoom, or rotation without drifting on long shots. Four motion models, an orbital pivot, and flexible stabilization are available. Like a folder, the tracker can hold text, patches, and masks, while the lossless optimizer merges static frames and counts the resulting ASS lines live.

<div align="center">
  <img src="assets/module_4_tracker.webp" width="900" alt="Motion Tracker" />
</div>

### 5. Cut Studio

The built-in mask editor lets you configure subtracting or keeping target areas using polygons, Bézier curves, a 4-corner linked rectangle, a 1:1 exact lasso, a magnetic edge-snapping lasso, and quick selection. You can box-select vertices with RMB, move with axis lock, track contours frame by frame with deformation, and compress redundant ASS lines before export under a live line counter.

<div align="center">
  <img src="assets/module_5_cut.webp" width="900" alt="Cut Studio" />
</div>

### 6. Image & Cleaning Studio

Ready-made patches can be inserted from a file or pasted straight from Photoshop's clipboard — with automatic frame placement, white-fringe removal, edge feathering, scene brightness matching, and compilation into ASS strips. To clean backgrounds directly in place, three built-in modules are included: Content-Aware Fill powered by a multi-scale Laplace solver, a tool for quickly building solid, gradient, and split color blocks, and a raster Paint studio supporting Photoshop (.abr) and Clip Studio Paint (.sut) brush import.

<div align="center">
  <img src="assets/module_6_paint.webp" width="900" alt="Image & Cleaning Studio" />
</div>

### 7. Blur Masks & Project Manager

For soft bokeh and out-of-focus scenes, there is a dedicated Blur Studio — with three compositing modes, blur strength and feather controls, and frame-range binding. Your entire workspace — layers, curves, trackers, masks, patches, timings, and retiming — saves into .homura projects with autosaves, while the Recent Projects browser with 16:9 scene cards lets you jump back into edits in one click.

<div align="center">
  <img src="assets/module_7_blur.webp" width="900" alt="Blur Masks & Project Manager" />
</div>

---

<h2 id="installation">Installation</h2>

<div align="center">
  <img src="assets/setup_installer.webp" width="900" alt="HomuraSetup Installer" />
</div>

1. Download HomuraSetup.exe from the [Releases](https://github.com/Xvlsz/HomuraStudio/releases/latest) page.
2. Run the installer and click Install — it will automatically set up everything needed to run.
3. In Aegisub, open your video and subtitles and launch Automation → Homura Studio.

> [!TIP]
> Auto-Updates: once installed, the studio checks for new versions automatically and updates with a single click on Install.

<details>
<summary>Portable Aegisub or custom autoload folder</summary>

If you use a portable Aegisub build, select its `automation\autoload` directory with the Browse button on step 2 of the installer.

</details>

---

<h2 id="themes">Themes &amp; Languages</h2>

6 interface themes (3 light and 3 dark) with Russian / English language switching.

<div align="center">
  <img src="assets/themes_en.png" width="900" alt="Homura Studio Themes" />
</div>

---

<h2 id="requirements">System Requirements</h2>

| Component | Requirement |
| :--- | :--- |
| OS | Windows 10 / 11 (64-bit) |
| Aegisub | |
| Python | 3.14 |
| Subtitle Renderer | libass / xy-VSFilter / VSFilterMod |

---

<h2 id="support">Support</h2>

If you found a bug or want to suggest an idea for an update: Telegram Support or [GitHub Issues](https://github.com/Xvlsz/HomuraStudio/issues).
