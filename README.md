<div align="center">

<!-- Animated typing header -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1000&color=00D9FF&center=true&vCenter=true&width=850&lines=FACE+%26+OBJECT+DETECTION;Powered+by+OpenCV+%7C+YuNet+%7C+YOLOv8;Real-Time+Computer+Vision+Project;Created+by+Man+Trivedi" alt="Typing SVG" />
</a>

<br/>

<h3>Intelligent Computer Vision • Real-Time Detection • Image Processing</h3>

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLOv8-Object%20Detection-00FFFF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Research%20%26%20Learning-success?style=for-the-badge" />
</p>

<p>
  <a href="https://github.com/TrivediMan/Face-Detaction">Repository</a> •
  <a href="#-features">Features</a> •
  <a href="#-installation--setup">Installation</a> •
  <a href="#-author">Author</a>
</p>

</div>

---

## 👨‍💻 About the Project

**Face & Object Detection** is a computer vision project developed by **Man Trivedi**. It explores image-processing fundamentals and combines two pretrained detection approaches:

- **YuNet** for face detection, including face bounding boxes and facial landmarks.
- **YOLOv8n** for general-purpose object detection.

The project also experiments with real-time webcam detection, face anonymization, image enhancement, morphology, histogram analysis, and performance benchmarking.

The implementation and experiments are organized in a Jupyter Notebook.

## ✨ Features

| Feature | Description |
|---|---|
| 🧑 Face Detection | Detects faces in images using OpenCV YuNet. |
| 📦 Object Detection | Detects common objects using pretrained YOLOv8n. |
| 🎥 Live Webcam | Runs face, object, and combined detection on webcam frames. |
| 🔒 Face Anonymization | Applies Gaussian blur to detected face regions. |
| 🖼️ Image Processing | Demonstrates grayscale, binary thresholding, and image transformations. |
| 🧹 Morphological Operations | Explores erosion, dilation, opening, and closing. |
| 🎨 Bitwise Operations | Demonstrates AND, OR, XOR, and NOT operations and ROI compositing. |
| 📊 Histogram Analysis | Studies grayscale and BGR histograms, brightness, and contrast. |
| ⚙️ Threshold Experiments | Compares detection confidence thresholds and YOLO confidence/IoU settings. |
| 🚀 FPS Benchmarking | Measures and compares YuNet, YOLOv8n, and combined pipeline throughput. |

## 🧠 Technologies Used

<p>
  <img src="https://skillicons.dev/icons?i=python,opencv" alt="Python and OpenCV" />
</p>

- **Python** — project programming language.
- **OpenCV** — image processing, webcam capture, YuNet inference, drawing, and face blurring.
- **YuNet** — lightweight face detector available through `cv2.FaceDetectorYN`.
- **Ultralytics YOLOv8n** — pretrained object detection model.
- **NumPy** — image arrays and numerical operations.
- **Matplotlib** — visualizations and experiment plots.
- **Pandas** — comparison tables and result organization.
- **Jupyter Notebook** — experiment and demonstration environment.

## 🔍 How It Works

### 1. Image preprocessing

The notebook explores fundamental image-processing techniques:

- Convert images from color to grayscale.
- Apply binary thresholding.
- Change brightness and contrast using alpha and beta.
- Inspect image histograms.
- Apply morphological operations to binary images.

### 2. YuNet face detection

YuNet detects faces and returns face bounding-box coordinates, confidence scores, and five facial landmarks.

The notebook uses `cv2.FaceDetectorYN` to perform detection and draws the results on images and webcam frames.

### 3. YOLOv8 object detection

The pretrained `yolov8n.pt` model identifies objects in images and video frames. YOLO predictions are visualized with bounding boxes, class labels, and confidence scores.

### 4. Combined detection pipeline

The integrated pipeline runs both detectors on the same frame:

- **Green bounding boxes:** YuNet face detections.
- **Red bounding boxes:** YOLO object detections.

This makes it possible to examine face and general object detection together.

### 5. Performance evaluation

The notebook benchmarks the detectors over 100 frames and compares their measured FPS. Actual results depend on hardware, input resolution, and runtime configuration.

## 🏗️ Project Workflow

```mermaid
flowchart TD
    A[Input Image / Webcam] --> B[Image Preprocessing]
    B --> C[YuNet Face Detection]
    B --> D[YOLOv8n Object Detection]
    C --> E[Face Bounding Boxes and Landmarks]
    D --> F[Object Boxes and Class Labels]
    E --> G[Combined Detection Output]
    F --> G
    G --> H[Display / FPS Evaluation]
    G --> I[Optional Face Anonymization]
```

## 📂 Project Structure

```text
Face-Detaction/
│
├── Asssets/
│   └── plots/
│       ├── face_detection_comparison.png
│       ├── fps_comparison.png
│       ├── histogram_comparison.png
│       ├── morphology_grid.png
│       ├── morphology_kernel_grid.png
│       ├── results_table.png
│       ├── yolo_detections.png
│       └── yolo_webcam.mp4
│
├── Data/
│   ├── baboon.jpg
│   ├── Bottle.png
│   ├── Dog.jpg
│   ├── fruits.jpg
│   ├── group.png
│   ├── lena.jpg
│   ├── messi5.jpg
│   ├── objects.jpg
│   ├── room.jpg
│   ├── side_face.png
│   └── ...
│
├── Model/
│   └── face_detection_yunet_2023mar.onnx
│
├── Notebook/
│   ├── Face Detataction.ipynb
│   └── yolov8n.pt
│
└── requirements.txt
```

> **Note:** The folder is named `Asssets` in the supplied project. Keep this spelling in GitHub image paths unless you rename the folder.

## 🖥️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/TrivediMan/Face-Detaction.git
cd Face-Detaction
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

```bash
jupyter notebook
```

Open:

```text
Notebook/Face Detataction.ipynb
```

Run the notebook cells in order. The notebook uses relative paths for image assets and model files, so check the working directory and configured paths if a file is not found.

### 5. Webcam access

For live detection:

- Connect a webcam.
- Allow camera access to Python/Jupyter.
- Run the relevant webcam cell.
- Press **Q** in the OpenCV display window to exit the webcam loop.

> The webcam cells require access to a local camera and may not work in hosted notebook environments without camera support.

## 📸 Project Results

The following visualizations are included in the repository.

### Face Detection Comparison

![YuNet Face Detection Comparison](Asssets/plots/face_detection_comparison.png)

### YOLOv8 Object Detection

![YOLOv8 Object Detection](Asssets/plots/yolo_detections.png)

### FPS Benchmark

![FPS Comparison](Asssets/plots/fps_comparison.png)

### Morphological Operations

![Morphological Operations](Asssets/plots/morphology_grid.png)

### Histogram Analysis

![Histogram Comparison](Asssets/plots/histogram_comparison.png)

### YOLO Webcam Demonstration

[▶ View the YOLO webcam demonstration](Asssets/plots/yolo_webcam.mp4)

## 📚 Important Concepts Explained

| Concept | Simple explanation |
|---|---|
| Grayscale | Converts a color image into intensity values. |
| Thresholding | Separates pixels based on a selected intensity threshold. |
| Erosion | Shrinks bright foreground regions. |
| Dilation | Expands bright foreground regions. |
| Opening | Erosion followed by dilation; helps remove small bright noise. |
| Closing | Dilation followed by erosion; helps fill small gaps. |
| Histogram | Shows the distribution of pixel intensity values. |
| YuNet | Lightweight face-detection model. |
| YOLO | Object detector that predicts boxes and classes in a single model pass. |
| Confidence Threshold | Controls the minimum prediction confidence accepted. |
| IoU / NMS | Helps filter overlapping object predictions. |
| FPS | Frames processed per second. |

## 🎯 Learning Outcomes

Through this project, I explored:

- Practical computer vision with OpenCV.
- Image enhancement and preprocessing.
- Face detection using YuNet.
- Object detection using YOLOv8n.
- Real-time webcam processing.
- Facial landmark visualization and face anonymization.
- Detection threshold tuning.
- Performance comparison using FPS.
- Combining multiple detection models in one pipeline.

## 🚀 Future Improvements

- Build a Streamlit interface for image and webcam detection.
- Add face recognition with an appropriate consent-based workflow.
- Add object tracking across video frames.
- Improve detection under low-light and occlusion conditions.
- Export detection results and performance reports.
- Add configurable model and confidence settings.

## 👨‍💻 Author

<div align="center">

### **Man Trivedi**

Computer Vision & Data Analytics Enthusiast

📍 Surat, Gujarat, India

<a href="https://github.com/TrivediMan">
  <img src="https://img.shields.io/badge/GitHub-TrivediMan-181717?style=for-the-badge&logo=github" />
</a>

</div>

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

**Built with Python, OpenCV, YuNet & YOLOv8**

© 2026 Man Trivedi. All Rights Reserved.

</div>
'''
path="/mnt/data/README.md"
with open(path,"w",encoding="utf-8") as f:
    f.write(readme)
print(path, len(readme))
