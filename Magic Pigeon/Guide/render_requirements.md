# render_requirements.md
**Asset Type:** Image Sequence (Flipbook style).
**Frame Count:** 24 frames total.
**Naming Convention:** 0001.png through 0064.png.
**File Specs:** Transparent PNGs.
**Scroll Mapping:**
- 0% Scroll = Frame 01
- 100% Scroll = Frame 24
**Logic:** Preload all images on DOMContentLoaded to prevent flickering.