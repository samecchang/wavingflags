# Interactive Space & Flag Visualizers

**WavingFlag.html** – a drag-and-drop flag maker that renders imported images as animated fabric with realistic lighting, adjustable shadows, and multi-flag management.

## WavingFlag.html

### Features
- Multi-flag canvas: drag in or select multiple images; each becomes its own waving mesh.
- Drag-and-drop & file picker support, plus a context menu (larger/smaller/bring-to-front/remove).
- Background drag tilts the camera in true 3D with perspective.
- Soft shadow pass with adjustable X/Y offset, scale, and opacity via the **Shadow controls** toolbox.
- Built-in wind label, touch support, and z-order management so flags never block one another permanently.
- WebGL shaders simulate fabric ripples, per-pixel shading, and floating height above the ground plane.

### Controls
| Action | Result |
| --- | --- |
| Drag/drop image or click **Add Image** | Adds a new flag |
| Drag a flag | Reposition it |
| Background drag | Tilt the whole scene (3D camera) |
| Click a flag | Opens context menu (resize, bring to front, remove) |
| Shadow toolbox sliders | Adjust shadow offset X/Y, size %, opacity |
| Touch press/drag | Mirrors mouse interactions on touch screens |

## Development Notes

- Everything is client-side; no build step required.
