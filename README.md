# YOLO + BoTSORT Local Tracker

Python implementation of a real-time multi-object tracking pipeline running locally on video files. Built as the development and validation environment before deploying the optimized C++ version to the Kendryte K230 edge device.

Uses a custom lightweight DeepOcSort variant (`MyLightDeepOcSort`) with YOLO detection, Kalman filtering, and Camera Motion Compensation (CMC).

---

## Pipeline

```
Input Video
    │
    ▼
YOLO Detection (.pt model)
    │  detections per frame (bounding boxes + class + confidence)
    ▼
MyLightDeepOcSort Tracker
    ├── KalmanFilterXYSR  — state estimation (position + scale + aspect ratio)
    ├── BaseCMC           — camera motion compensation (affine/homography warp)
    └── Hungarian matching (IoU + appearance)
    │
    ▼
Track IDs + Bounding Boxes
    │
    ▼
bbox_visualizer → annotated output video / display
```

---

## Key Components

| Component | Description |
|---|---|
| `MyLightDeepOcSort` | Custom lightweight tracker based on DeepOcSort — optimized for production textile monitoring |
| `KalmanFilterXYSR` | Kalman filter in (x, y, scale, aspect ratio) space for smooth bounding box prediction |
| `BaseCMC` | Abstract base for camera motion compensation — corrects for camera shake between frames |
| YOLO inference | Ultralytics YOLO for per-frame object detection |

---

## Usage

1. Place your YOLO model weights as `model.pt` in the same directory
2. Place your input video as `input_video.mp4` in the same directory
3. Open `tracker_local.ipynb` in Jupyter and run all cells

```bash
pip install ultralytics opencv-python bbox-visualizer numpy torch loguru
jupyter notebook tracker_local.ipynb
```

---

## Context

This notebook was developed for real-time textile production monitoring at Marwa Group. The tracker was later ported to C++ and compiled as a native ELF binary for deployment on the K230 embedded AI chip under RTOS.

- C++ K230 runtime: [k230-botsort-tracker](https://github.com/AchrafLamia/-k230-botsort-tracker)
- Full KD pipeline (training → K230): [yolo-kd-k230-pipeline](https://github.com/AchrafLamia/yolo-kd-k230-pipeline)

---

## Stack

`Python` · `PyTorch` · `Ultralytics YOLO` · `OpenCV` · `Kalman Filter` · `DeepOcSort` · `bbox-visualizer` · `Loguru`
