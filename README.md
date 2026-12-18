# 3D Reconstruction from Photographs

**Dr Sneha Verma | Newcastle University**

[Explore the Philip Robinson Library model](https://svsnehaverma.github.io/Sneha_3D_Reconstruction/philip-robinson-library.html) · [Explore the interactive COLMAP viewer](https://svsnehaverma.github.io/Sneha_3D_Reconstruction/colmap.html) · [Original image-based preview](https://svsnehaverma.github.io/Sneha_3D_Reconstruction/)

I wanted to make the different stages of 3D reconstruction easier to understand and explore. Rather than showing only the final model, this viewer lets you move between the sparse point cloud, dense point cloud and surface mesh. The intended case study is Newcastle University Library, using COLMAP outputs generated from overlapping photographs.

The viewer currently includes a clearly labelled synthetic architectural example. The actual Newcastle University Library reconstruction files have not yet been published here. You can open your own COLMAP outputs directly in the browser without uploading them to a server.

## Philip Robinson Library — interactive architectural study

I created this new browser-based building model using my phone photographs of the Philip Robinson Library as references. It explores the main brick volumes, repeated window bays and entrance, and lets visitors rotate, zoom, inspect the surfaces and export the illustrative geometry.

[Open the interactive model](https://svsnehaverma.github.io/Sneha_3D_Reconstruction/philip-robinson-library.html)

The viewer includes a solid model, a triangle wireframe and a sampled point view. These are generated from manually constructed geometry, **not a new COLMAP reconstruction**. The dimensions and unseen surfaces are approximate, and the model is not suitable for surveying or quantitative evaluation. The existing COLMAP viewer remains available separately.

## How the reconstruction works

- **Sparse reconstruction (Structure-from-Motion):** identify and match features across photographs, estimate camera poses and recover a sparse set of 3D points.
- **Dense reconstruction (Multi-View Stereo):** use the recovered camera poses to estimate depth and fuse observations into a denser representation.
- **Surface mesh:** reconstruct connected surfaces from the dense geometry to inspect the building form and the quality of coverage.

The reconstruction is performed in COLMAP. The web viewer is a separate visualisation tool; it does not run photogrammetry itself.

## Use the viewer

1. Open the interactive viewer from the link above.
2. Select your sparse cloud (exported PLY or COLMAP points3D.txt).
3. Load the dense fused.ply and a meshed-poisson.ply or meshed-delaunay.ply file.
4. Switch between the three stages, rotate and zoom the model, adjust point size, or display the mesh wireframe.

Each imported stage is centred and scaled independently for viewing. The viewer is not intended for surveying, metric measurement or quantitative comparison of reconstruction error.

## Run locally

Clone this repository and start a static file server:

```bash
git clone https://github.com/svsnehaverma/Sneha_3D_Reconstruction.git
cd Sneha_3D_Reconstruction
python -m http.server 8000
```

Open http://localhost:8000/colmap.html in a WebGL-capable browser. Internet access is needed for the pinned Three.js modules loaded from the CDN. For very large reconstructions, prepare downsampled point clouds and simplified meshes before loading them.

## Repository files

| File | Purpose |
| --- | --- |
| philip-robinson-library.html | Interactive photo-referenced architectural study with PLY and OBJ export. |
| colmap.html | Interactive viewer for COLMAP sparse, dense and mesh outputs, with an explicitly synthetic built-in example. |
| index.html | Original educational image-brightness point-cloud preview; not a true SfM reconstruction. |
| README.md | Project description, usage and limitations. |

## Further reading

- [COLMAP reconstruction tutorial](https://colmap.github.io/tutorial.html)
- [COLMAP output formats](https://colmap.github.io/format.html)

Please contact the author about code or dataset reuse. No explicit software licence or Newcastle library dataset release has been added yet.
