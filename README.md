# 🎄 Mathematics of the New Year (3D ASCII Tree)

Interactive 3D point-cloud Christmas tree rendered in real time using pure JavaScript and HTML5 Canvas.

### How it works
* **3D Geometry & Projection:** Generates ~58,000 3D points (cone tiers, parametric spiral garland, ornaments, star, and gift boxes) rotated around the Y-axis with camera tilt and perspective projection.
* **Custom Glyph Rasterizer:** Maps depth-sorted points onto a `161×115` grid and renders `5×7` bitmap ASCII glyphs (`01#$%&*+=@`) directly into a `Uint32Array` pixel buffer for smooth 60 FPS performance on mobile browsers.
* **Zero Dependencies:** Built as a single self-contained HTML file with responsive viewport scaling.

