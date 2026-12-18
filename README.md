# 3D Reconstruction — Interactive Point-Cloud Preview

An interactive browser-based demonstration of image-derived 3D point clouds, developed by Dr Sneha Verma at Newcastle University. It illustrates how RGB image pixels can be positioned and visualised in three dimensions using Three.js.

## What the demo does

- Accepts two images through drag-and-drop or file selection.
- Creates a coloured point cloud from the first image using pixel intensity as a depth proxy.
- Displays the second image beside the 3D viewer and on a reference plane in the scene.
- Provides interactive camera controls for rotating, zooming and inspecting the preview.

## How to use

1. Open the deployed GitHub Pages site from the repository's **Deployments** section, or serve the repository locally.
2. Choose a source image in the first upload area.
3. Choose a reference photograph in the second upload area.
4. Select **Build 3D Preview** to generate the point cloud.
5. Use the camera controls to explore the scene. Select **Reset** to start again.

### Local setup

Clone the repository, then run a local static server from the repository root:

```bash
git clone https://github.com/svsnehaverma/Sneha_3D_Reconstruction.git
cd Sneha_3D_Reconstruction
python -m http.server 8000
```

Open http://localhost:8000 in a WebGL-capable browser. The page loads Three.js and orbit controls from a CDN, so an internet connection is needed for those dependencies.

## Repository layout

| File | Description |
| --- | --- |
| `index.html` | Self-contained HTML, styling, image-processing logic and interactive 3D viewer. Entry point for GitHub Pages. |
| `README.md` | Project overview, usage instructions and technical limitations. |

## Technical approach

The source image is resized to a maximum dimension of 960 pixels, sampled on a regular grid, and converted to coloured 3D points. The x and y coordinates come from pixel positions; the z coordinate is proportional to weighted RGB luminance. Three.js displays the resulting point cloud alongside a textured reference plane.

## Limitations

This is a visual educational prototype, not a calibrated Structure-from-Motion (SfM) or photogrammetry pipeline. It does not estimate camera poses, match features between multiple views, triangulate geometry or recover metric depth. Brightness-based depth is illustrative rather than physically measured. Browser compatibility and CDN availability may affect the demo.

## Author

**Dr Sneha Verma** — Newcastle University

The repository has no explicit software licence at present. Contact the author regarding reuse.
