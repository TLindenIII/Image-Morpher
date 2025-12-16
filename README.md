# Image Morphing via Hungarian Algorithm

This project demonstrates image morphing by optimally rearranging image tiles using the **Hungarian algorithm** (linear sum assignment). Instead of learning-based or physics-driven deformation, the morph is produced entirely through combinatorial optimization and smooth interpolation.

The project was inspired by the [**Obamify**](https://github.com/Spu7Nix/obamify) image morphing project implemented in **Rust**. After seeing that approach, I wanted to recreate the core idea in **Python**, focusing on assignment-based morphing while intentionally omitting the physics simulation layer. The goal is to isolate how far optimal matching alone can go in producing coherent visual transformations.

![Image morphing demo](Gifs/morph.gif)

---

## Method Overview

1. Source and target images are center-cropped to a square and resized.
2. Each image is split into an \(N \times N\) grid of tiles.
3. Each tile is represented by its mean RGB color.
4. A cost matrix is constructed using:
   - Squared color distance
   - Optional spatial proximity penalty
5. The Hungarian algorithm computes the optimal tile assignment.
6. Tiles are interpolated from original to assigned positions to create a smooth morph.
7. An animated GIF is generated, optionally with source/target overlays.

---

## Configuration

Key parameters are defined near the top of the script:

- `GRID_RESOLUTION`  
  Number of tiles per image side (e.g. 16, 32, 64).

- `PROXIMITY_WEIGHT`  
  Penalizes long-distance tile movement.  
  - `0` ignores spatial constraints
  - Larger values encourage local coherence

- `GIF_FRAMES`  
  Number of interpolation frames in the animation.

- `SAVE_GIF`  
  Enable or disable GIF export.

⚠️ **Important:** Do not attempt `GRID_RESOLUTION = 128`.  
The cost matrix grows as $\(N^4\)$, and memory usage becomes prohibitive.

---

## Output

The script produces:

- An **interactive animation** (via `ipywidgets`) with:
  - Frame scrubber
  - Play-once button
  - Adjustable playback speed
- A **static comparison** plot:
  - Source image
  - Final morphed image
  - Target image
- An exported **animated GIF**, including optional source/target thumbnails for context

All outputs are generated locally; no external services are used.

---

## Performance Notes

Let $\(N = \text{GRID}\\_\text{RESOLUTION})$.

- Number of tiles: $\(N^2\)$
- Cost matrix size: $\(N^2 \times N^2 = N^4\)$

Approximate scaling:
- `32 × 32` → ~1M cost entries (fast)
- `64 × 64` → ~16.8M cost entries (tens of seconds)
- `128 × 128` → ~268M entries (~2+ GB RAM, impractical)

This implementation prioritizes clarity and correctness over raw performance.

---

## Requirements

```bash
numpy
scipy
Pillow
matplotlib
ipywidgets
