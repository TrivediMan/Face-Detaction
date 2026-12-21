<p align="center"><img src="readme_assets/banner.svg" alt="Face and Object Detection" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/OpenCV-5.0-5C3EE8?logo=opencv&logoColor=white">
<img src="https://img.shields.io/badge/YOLOv8-nano-111F68">
<img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white">
</p>

A computer vision notebook that starts with **classical image processing** and ends with a **live pipeline** that finds faces with **YuNet** and everyday objects with **YOLOv8n**.

<p align="center">
<img src="readme_assets/webcam_demo.gif" alt="YOLOv8n detecting a person on a webcam" width="480"><br>
<sub>YOLOv8n running on a live webcam</sub>
</p>

## 📚 Contents
[Pipeline](#-pipeline) · [What's inside](#-whats-inside) · [Results](#-results) · [Performance](#-performance) · [Quick start](#-quick-start) · [Structure](#-project-structure) · [Limits](#-limitations-and-next-steps)

<p align="center"><img src="readme_assets/divider.svg" alt="" width="100%"></p>

## 🔀 Pipeline
<p align="center"><img src="readme_assets/pipeline.svg" alt="Frame goes through optional opening, then YuNet and YOLOv8n, then is annotated" width="85%"></p>

Each frame is read by both models. **Green** boxes are faces (YuNet) and **red** boxes are objects (YOLOv8n). Opening can be switched on to remove small bright noise first; it is off in the live loop.

<p align="center"><img src="readme_assets/divider.svg" alt="" width="100%"></p>

## 🧠 What's inside

<p align="center"><img src="readme_assets/roadmap.svg" alt="Five parts: morphology, bitwise and histograms, YuNet, YOLOv8n, live pipeline" width="100%"></p>

| Part | Topic | What you learn |
|:---:|---|---|
| 1 | Images and morphology | Grayscale, binary, erosion, dilation, opening, closing, kernel shape and size |
| 2 | Bitwise ops and histograms | ROI masking, badge compositing, brightness and contrast |
| 3 | YuNet face detection | Boxes, 5 landmarks, score thresholds, face blurring |
| 4 | YOLOv8n object detection | 80 COCO classes, confidence and IoU tuning, class counts |
| 5 | Integrated pipeline | Both models together, FPS benchmark, comparison table |

<details>
<summary><b>🔍 Morphology in plain words</b></summary>

| Operation | What it does | Use it to |
|---|---|---|
| Erosion | Shrinks bright areas | Remove specks |
| Dilation | Grows bright areas | Bridge small gaps |
| Opening | Erosion, then dilation | Remove bright noise, keeping size |
| Closing | Dilation, then erosion | Fill small holes |
</details>

<details>
<summary><b>🎚️ Brightness and contrast</b></summary>

`new_pixel = α × pixel + β`, clipped to 0–255. **α** controls contrast and **β** controls brightness.
</details>

<details>
<summary><b>🙂 Why YuNet?</b></summary>

It is a small CNN, built into OpenCV as `cv2.FaceDetectorYN`, that returns boxes, confidence scores and five landmarks in one pass. A lower `score_threshold` catches more faces but allows more false alarms.
</details>

<details>
<summary><b>📦 Why YOLO?</b></summary>

It predicts all boxes and classes in one pass, then uses Non-Maximum Suppression (NMS) to drop duplicates. The nano model trades some accuracy for speed.
</details>

<p align="center"><img src="readme_assets/divider.svg" alt="" width="100%"></p>

## 🖼️ Results

### Face detection
![YuNet results](Asssets/plots/face_detection_comparison.png)

The group photo gives 5 detections at thresholds 0.5, 0.7 and 0.9. The side-face image gives 2 detections for one person, one of them a false positive on the ear.

### Object detection
![YOLOv8n results](Asssets/plots/yolo_detections.png)

<details>
<summary><b>🧪 Morphology and histogram plots</b></summary>

![Morphology](Asssets/plots/morphology_grid.png)
![Kernel grid](Asssets/plots/morphology_kernel_grid.png)
![Histograms](Asssets/plots/histogram_comparison.png)
</details>

<p align="center"><img src="readme_assets/divider.svg" alt="" width="100%"></p>

## ⚡ Performance

100-frame benchmark from the saved notebook run:

| Setup | FPS |
|---|---:|
| YuNet only | 12.05 |
| YOLOv8n only | 5.29 |
| Both together | 2.70 |

<p align="center"><img src="readme_assets/fps.svg" alt="YuNet 12.05 FPS, YOLOv8n 5.29 FPS, both 2.70 FPS" width="100%"></p>

FPS depends on hardware, resolution and system load. Separate live webcam loops measured 18.1 (YuNet) and 7.1 (YOLOv8n).

<p align="center"><img src="readme_assets/divider.svg" alt="" width="100%"></p>

## 🚀 Quick start

```bash
git clone <your-repo-url>
cd <your-repo-folder>
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook "Notebook/Face Detataction.ipynb"
```

Run the cells in order. Webcam cells open a window; press **`q`** to close it.

## 🗂️ Project structure

```text
├── Asssets/plots/     # saved charts, detections, webcam video
├── Data/              # test images
├── Model/             # YuNet ONNX model
├── Notebook/          # notebook and YOLOv8n weights
├── readme_assets/     # animations used on this page
└── requirements.txt
```

## 🚧 Limitations and next steps

- Running both models on every frame is slow on this setup. Try skipping frames, a smaller input size or a GPU.
- Opening did not change the counts in the noisy-image test (5 faces and 5 objects either way).
- Detection counts are not accuracy. A labelled test set is needed for precision and recall.
- Next: try `yolov8s`, add tracking and export annotated video from the combined pipeline.
