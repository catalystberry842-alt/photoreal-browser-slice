---
name: photoreal-browser-slice
description: Plan, review, or implement a photoreal environment pass for one short playable browser-game route using Blender assets and the existing runtime.
---

# Photoreal browser slice

1. Read the approved reference and inspect the existing scene. Preserve the runtime, geography, and agreed art direction. Realistic materials and lighting do not require redesigning stylized characters. In plan or review mode, do not change files.
2. Choose one short playable route and one visual improvement. Capture the spawn view, a street-level material close-up, and the reveal from the actual gameplay camera. Keep the camera positions for the after shots.
3. Build environment assets in Blender. Use geometry for near silhouettes and textures for fine wear. Use Sculta only if it helps with repeatable static props. Keep editable source separate from optimized runtime exports; reuse repeated meshes and materials where practical. Use the project's asset pipeline before introducing a new one.
4. Preserve placeholders for assets the user owns. Document accepted format, scale, facing, origin, collider, and animation clips so models can be swapped without changing gameplay code.
5. Replay the route and check movement, collisions, missing materials, and the same three views. Report load time and frame rate only when measured; include test device, renderer, and resolution. Label renders, placeholders, and untested targets. Stop at the agreed area boundary and report the next highest-impact fix.
