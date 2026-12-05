# Fundamentals of Computer Vision (CMU 16-705)

My hands-on computer-vision projects from CMU's *Fundamentals of Computer Vision*,
each applied to **my own photos**. Only my own project work is included here: no course
handouts, slides, provided datasets, or theory solutions.

| Project | What it does | Tools |
|---|---|---|
| [Camera calibration](hw1-camera-calibration/) | Estimates my laptop camera's intrinsics and lens distortion from 21 checkerboard photos, measures reprojection error, and undistorts images | OpenCV, NumPy |
| [Structure from Motion](hw2-structure-from-motion/) | Rebuilds a 3D point cloud and the camera poses from 22 phone photos of a robot car | PyCOLMAP |

## Running
Each folder has a self-contained Jupyter notebook. Open it from its own folder
(paths are relative to the notebook) and run all cells; it installs missing packages.
