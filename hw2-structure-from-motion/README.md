# 3D Reconstruction with Structure from Motion (COLMAP)

This project rebuilds a **3D point cloud** and the **position of every camera** from 22
ordinary phone photos of a hand-built robot car. It uses incremental Structure-from-Motion
through PyCOLMAP.

## How it works
1. **Capture**: 22 photos with an iPhone main (1×) camera at a fixed zoom, taken while
   walking a full circle around the robot so that each photo overlaps the next. The images
   are downscaled to 1280 px (`data/personal/`).
2. **Feature extraction**: up to 4096 SIFT keypoints and descriptors per image. All images
   share one camera (`CameraMode.SINGLE`) with a `SIMPLE_RADIAL` model: focal length,
   principal point, and one radial distortion term.
3. **Pair selection**: exhaustive pairing, so every unordered pair of images,
   N(N-1)/2 = 231 pairs.
4. **Matching**: nearest-neighbour descriptor matching for each pair.
5. **Geometric verification**: RANSAC fits a two-view geometry (fundamental, essential, or
   homography matrix) and keeps only the inlier matches. This removes matches between
   features that look alike but are wrong.
6. **Incremental mapping**: COLMAP starts from a strong image pair, then repeatedly
   registers new images (PnP), triangulates new 3D points, and refines everything with
   bundle adjustment. It keeps the largest model and filters points with error above 4 px.

## Results
| Camera model | Registered images | 3D points | Mean track length | Mean reprojection error |
|---|---|---|---|---|
| SIMPLE_RADIAL | **22 / 22** | 4323 | 3.62 | 0.53 px |

![Inlier matches](figures/inlier_matches.png)
![Point cloud and cameras](figures/point_cloud.png)

**Takeaways**
- **Why `SIMPLE_RADIAL`:** a phone's main lens has only mild distortion, which one radial
  term captures. `PINHOLE` would ignore it, and `OPENCV` adds parameters this data doesn't need.
- It worked well because the robot has lots of texture (wheels, circuit board, wires, a can)
  and consecutive photos overlap heavily.
- Many matches land on the carpet and background furniture rather than the robot itself,
  because its thin wires and sticks take up few pixels.
- Weak spots: plain walls and dim lighting gave few features, and reflections on the shiny
  soda can change between views and can cause false matches.

## Files
- `structure_from_motion.ipynb`: full pipeline with saved outputs
- `data/personal/`: my input photos (1280 px)
- `results/personal/model/`: the COLMAP sparse model (`cameras.bin`, `images.bin`,
  `points3D.bin`, …) and `points.ply`, which opens in MeshLab or CloudCompare
- `figures/`: plots taken from the notebook

## Run
```bash
pip install pycolmap==4.2.1 numpy matplotlib plotly pillow jupyter
jupyter notebook structure_from_motion.ipynb   # run from this folder
```
A fresh run gives nearly the same numbers. Point counts can vary slightly because the
photos are re-encoded during preparation.
