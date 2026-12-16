# Seamless Terrain & Dual-Grid Tileset Toolkit

Turn a single AI-generated 2D terrain image into lightweight, seamless, non-repetitive game textures and 16-tile Dual-Grid tilesets for Godot / Unity — without blurry edge feathering or repeated AI image-generation calls.

## 核心特性

- **零额外生图无缝化（Image Quilting 绕石弯曲裁切）**：使用 20%–25% 重叠带 + 动态规划（DP）最小色差缝合路径，绕开石块与草簇轮廓，避免边缘羽化导致的像素发糊。
- **多变体破重复**：从单张 AI 原图本地快速生成多个无接缝随机变体（实测 4 组 256px 变体仅需 0.36s，边缘色差 MAE 降低 63.0%）。
- **16 格双网格瓦片集（Dual-Grid）**：一键切分 4×4（2^4 = 16）标准角点位掩码图集，单套仅约 45.9 KB；在 Godot/Unity 中将视觉层偏移 (-0.5, -0.5) 格即可自动绘制圆角弯道与水岸。
- **十字重绘预处理（Cross-Seam Inpainting）**：针对规整砖墙/石板提供 50% 横竖错位 + 纯品红十字遮罩输出，方便丢给 AI 改图补齐。
- **内置交互演示页**：打开 demo/index.html 即可在浏览器中体验双网格实时涂鸦画板、无缝对比实验室与 16 格位掩码检视器。

## 快速开始

```bash
pip install -r requirements.txt
python3 scripts/terrain_tools.py self-test
python3 scripts/terrain_tools.py quilt --input assets/raw_source_512.png --output out_seamless.png --tile-size 256 --overlap-ratio 0.22 --variants 4
python3 scripts/terrain_tools.py dual-grid --input out_seamless_v1.png --output out_dual_grid.png --cell-size 64 --pixel-art
```
