# Halflight 2.0 for Apple Silicon

Halflight is a native Metal renderer for architectural stills and films. Open a scene, check the light in a live viewport, then export a path-traced still up to 4K or a camera walkthrough.

## Download

| Package | Format |
| --- | --- |
| [Download the DMG](https://github.com/preslife/halflight/releases/download/v2.0.0/Halflight-2.0.0-AppleSilicon.dmg) | Standard drag-to-Applications installer (53.5 MB) |
| [Download the portable ZIP](https://github.com/preslife/halflight/releases/download/v2.0.0/Halflight-2.0.0-AppleSilicon-Portable.zip) | App, Quick Start, and license (52.2 MB) |

[Pay what you want on Gumroad](https://genesispeak.gumroad.com/l/halflight-mac). The app is free, with £9 suggested.

**[▶ Watch the Halflight 2.0 trailer](https://preslife.github.io/halflight/watch.html)** · 38 seconds · [Download the original MP4](https://github.com/preslife/halflight/releases/download/v2.0.0/Halflight-2.0-Launch.mp4)

[![Play the Halflight 2.0 launch film for Apple Silicon](media/halflight-2.0-poster.jpg)](https://preslife.github.io/halflight/watch.html)

## What’s new in 2.0

- **Light and materials** — More targeted sampling of small lights and indirect illumination, tighter highlights, view-dependent colours and Principled sheen on supported Blender materials.
- **Reflections in motion** — Weather Film tracks reflected objects beyond the visible frame and rejects stale foreground edges as the camera passes them.
- **Atmosphere** — Falling rain, ripples, wind and directional fog lighting. The path tracer supports bounded multiple scattering.
- **Animation** — Use camera keyframes for a walkthrough or the included Terminal example to evaluate animated Blender geometry, cameras and lights for each frame.
- **Rendering** — Adaptive sampling concentrates work on noisy pixels. Large stills can resume interrupted GPU work. Open Image Denoise is included.

## Get started

Drag Halflight.app into Applications. Open a Blender, GLB or OBJ scene with **Command-O**, or start with the built-in Gothic Cathedral. Keep linked textures with your scene.

- Use **WASD + mouse** to move and **F** to switch between walking and flying.
- Press **Tab** for the inspector and **T** for progressive tracing. Choose **Render Hero** for your final still.
- Press **K** at each camera position. Set rain, wind and fog in Weather and use **Command-E** to export a walkthrough.
- For animated geometry and lights, use the Blender timeline command in **Quick Start.txt**. Camera walkthroughs use static geometry.

The live preview and final image use different sampling. Some Blender shader graphs differ, and fine reflective edges can still shimmer in motion.

## Requirements

Apple Silicon Mac with macOS 14 Sonoma or newer. We recommend 16 GB of unified memory, or 32 GB for large 4K scenes. For .blend imports, install Blender in `/Applications/Blender 5.3.app` or `/Applications/Blender.app`. We recommend Blender 5.3.

The app is Developer ID-signed by ROWSON GROUP LTD and notarized by Apple. Free for personal, educational, studio, and commercial use under the [Halflight license](LICENSE.txt). Halflight is closed-source. This repository hosts release downloads, showcase assets, and [bug reports](https://github.com/preslife/halflight/issues).
