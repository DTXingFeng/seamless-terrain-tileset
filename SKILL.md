---
name: seamless-terrain-tileset
description: Generate seamless, non-repetitive 2D game terrain textures and Dual-Grid 16-tile tilesets from single AI-generated images without blurry edge feathering. Use when the user wants to make seamless game maps, tileable textures (grass, gravel, water, brick walls, stone slabs), Dual-Grid auto-tiling for Godot or Unity, Image Quilting seam carving, or cross-seam AI inpainting masks.
---

# Seamless Terrain & Dual-Grid Tileset

Turn a single AI-generated terrain image into lightweight, seamless, non-repetitive 2D game tilesets (around 350 KB for a full 4-layer map instead of a 60 MB+ 8K static image).

## Decision Routing

1. Structured / Geometric Surfaces (brick walls, stone slabs): Use Cross-Seam Inpainting (`cross-prepare`) with 50% X/Y offset and magenta `#FF00FF` cross mask.
2. Organic / Natural Surfaces (grass, gravel, water, sand, snow): Generate once with AI, NEVER use blurry edge feathering, and run Image Quilting (`quilt`, 20% to 25% overlap + DP minimum-error seam carving) followed by 16-tile Dual-Grid slicing (`dual-grid`) with `(-0.5, -0.5)` visual layer offset in Godot/Unity.
