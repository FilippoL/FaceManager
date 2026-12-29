# FaceManager

A small Python package with the face processing functionality I needed for my master thesis: face detection, landmarks, alignment, ROI processing, head pose estimation and point stabilisation.

## Status

Written in 2021 for the thesis, now old and not maintained. There is no requirements file and no pinned versions.

## Stack

Python with OpenCV, dlib, NumPy, pandas, TensorFlow and `mtcnn`.

## Usage

The modules use relative imports, so import the folder as a package:

```python
from FaceManager.FaceDetection import FaceDetectorSSD
from FaceManager.FaceProcessing import FaceProcessor
```

`FaceDetection.py` also has a `main` that takes an image path and writes `aligned.jpg` next to it (the output path uses Windows separators). Not verified on a fresh setup.

## Layout

- `FaceDetection.py` MTCNN, SSD and HOG detectors
- `FaceProcessing.py` landmarks, eye removal, alignment, ROI blocks, RGB to YUV
- `FacePoseEstimation.py` head pose from 68 landmarks; expects `models/3d_face.dat`, which is not in the repository
- `FaceStabilizer.py` Kalman filter point stabiliser
- `helpers.py` utilities; contains a hard-coded local path to adjust before use
- `config/` SSD network definition and landmark indices
- `models/` pretrained weights

## Credits and licensing

The pretrained files in `models/` (dlib 68-point landmarks, OpenCV SSD face detector, `nn4.small2.v1.t7` from OpenFace) come from their respective projects and keep their own terms. No license is granted for this repository.
