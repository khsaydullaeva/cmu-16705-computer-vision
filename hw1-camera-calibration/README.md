# Camera Calibration of My Own Camera

This project calibrates my laptop's front camera. It works out the camera's **intrinsic
matrix** K and its **lens distortion** from photos of a printed checkerboard, then uses
them to remove the distortion from images.

## How it works
1. **Capture**: 21 hand-held photos (1440 × 960) of a printed checkerboard with 9 × 6
   inner corners, at different distances, tilts, and positions in the frame
   (`data/personal/`).
2. **Corner detection**: each image is converted to grayscale. `cv2.findChessboardCorners`
   finds the 54 inner corners, and `cv2.cornerSubPix` refines them to sub-pixel accuracy.
3. **Calibration**: the known planar board coordinates (Z = 0, in square units) and the
   detected 2D corners go into `cv2.calibrateCamera`. It estimates:
   - K: the focal lengths (fx, fy) and principal point (cx, cy), in pixels
   - distortion coefficients [k1, k2, p1, p2, k3]: radial and tangential
   - one rotation and translation of the board for each view
4. **Reprojection error**: `cv2.projectPoints` projects the board corners back into every
   image. The per-view and overall RMS distance to the detected corners is computed by hand
   and checked against OpenCV's own RMS.
5. **Undistortion**: `cv2.getOptimalNewCameraMatrix` + `cv2.undistort` straighten the image,
   compared at `alpha=0` (cropped to valid pixels only) and `alpha=1` (full field of view,
   with black borders).

## Results
| Parameter | Value |
|---|---|
| fx, fy | 909.4 px, 908.1 px |
| cx, cy | 703.4 px, 494.5 px |
| k1, k2, p1, p2, k3 | -0.117, 0.266, 0.0037, -0.0031, -0.659 |
| Overall RMS reprojection error | **0.62 px** (manual computation = OpenCV) |
| Detections | 21 / 21 images |

![Detected corners](figures/corner_detections.png)
![Per-view reprojection error](figures/reprojection_error_per_view.png)
![Worst view residuals](figures/worst_view_residuals.png)
![Undistortion comparison](figures/undistortion_comparison.png)

**Takeaways**
- The worst view (RMS 1.15 px) had the sheet held unevenly and slightly bent. Its largest
  residual (~3 px) is at a corner near the image edge.
- The error is higher than for low-resolution sample images (~0.4 px). Higher resolution
  makes the same physical error span more pixels. Corners also reach the high-distortion
  image edges, and a hand-held paper board is never perfectly flat.
- Adding close-up views that push the board toward the edges gave the distortion model
  better data to fit.

## Files
- `camera_calibration.ipynb`: full pipeline with saved outputs
- `data/personal/`: my checkerboard photos
- `results/personal_calibration.npz`: K, distortion, poses, and per-view RMS
- `results/personal_errors.csv`: RMS error for each image
- `figures/`: plots taken from the notebook

## Run
```bash
pip install opencv-python-headless numpy matplotlib jupyter
jupyter notebook camera_calibration.ipynb   # run from this folder
```
