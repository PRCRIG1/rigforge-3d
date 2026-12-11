# RigForge 3D

A browser-based parametric 3D CAD studio for camera rigs, trusses and curved tubing, built on three.js.

**Live app:** https://prcrig1.github.io/rigforge-3d/

## Features

- Parts: cheese plate, L-bracket, C-cage, NATO/Arca rail, cinema rod, dual rod block, magic arm, 2D and 3D trusses, mandrel elbow pipe, 3D spline pipe
- PTZ wall bracket with 1 or 3 dome cameras, adjustable branch angle and leg length, and live camera/wall clearance warnings
- Move/rotate gizmo with snapping, per-part materials, estimated mass and envelope
- Save/load the assembly as JSON, export binary STL

## Run locally

It is a single `index.html` with no build step. Serve the folder with any static server, for example:

```sh
python3 -m http.server 8000
```

then open http://localhost:8000. (three.js loads from unpkg.com, so an internet connection is needed.)

## Shortcuts

W move · E rotate · D duplicate · F fit view · Esc deselect · Del remove
