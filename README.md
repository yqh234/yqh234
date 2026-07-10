# Hi there, I'm Yang Qihao

I'm an undergraduate student at **Beijing Institute of Technology**, majoring in **Optoelectronic Information Science and Engineering**. My current direction is robotics perception and embodied intelligence, with a focus on computer vision, robot sensing, 6D object pose estimation, SLAM, and vision-guided manipulation.

I like building projects from the bottom up: data processing, model experiments, camera acquisition, ROS 2 simulation, visualization, GUI tools, testing, documentation, and GitHub delivery. My background sits between optics, embedded imaging, machine learning, and robotics systems.

## Current Focus

- Robotics perception and embodied intelligence
- 6D object pose estimation for robotic grasping
- ROS 2 Humble, SLAM, frontier detection, TF, RViz visualization, and Nav2 workflow understanding
- Computer vision projects based on OpenCV, Tesseract OCR, ZBar, Python, C++, and Qt
- Building reproducible engineering deliverables: source code, test data, reports, README files, and experiment records

## Currently Learning

- Camera imaging models, coordinate transforms, 3D rotation/translation, and pose representation
- Robot grasping pipelines: image acquisition, object perception, pose estimation, grasp planning, and robot execution
- ROS 2 nodes, topics, TF, occupancy grid maps, SLAM Toolbox, Gazebo Classic, and RViz2
- C++ engineering: header/source separation, CMake, CLI tools, and Qt desktop interfaces
- Deep learning for visual tasks: U-Net, Transformer basics, self-supervised image enhancement, and PyTorch training/evaluation
- Technical documentation and long-term knowledge management with Markdown and Obsidian

## Research & Project Experience

### 6D Object Pose Estimation for Robotic Grasping

Undergraduate research assistant · 2026.06 - present

- Studying camera imaging, coordinate systems, pose representation, and the basic workflow of vision-guided robotic grasping
- Reading and organizing papers related to robotic grasping, with attention to detection, grasp prediction, and object manipulation relationships
- Surveying datasets, evaluation metrics, open-source implementations, and baseline models for 6D pose estimation and grasping

### SLAM Mapping and Frontier Detection

Independent project · 2026.07 - 2026.08

- Built a ROS 2 Humble simulation environment with Ubuntu 22.04, Gazebo Classic, SLAM Toolbox, and RViz2
- Ran the laser scan, TF, and occupancy grid map pipeline to generate a 2D map
- Implemented and debugged a `frontier_detector` node subscribing to `/map`
- Published detected frontier candidates to `/frontier_markers` and visualized exploration targets in RViz2
- Practiced a layered debugging workflow around nodes, topics, and TF transforms such as `map -> odom -> base_link`

### Self-supervised U-Net for Fluorescence Microscopy Enhancement

Project lead · 2024.05 - 2025.05

- Worked on low-SNR fluorescence microscopy image enhancement based on a U-Net-style framework
- Participated in data preprocessing, model training, result evaluation, and visualization
- Used Python, PyTorch, MATLAB, and Blender to build an experimental flow from raw images to 3D visual presentation
- Developed a stronger understanding of pixel-level vision tasks, self-supervised learning, noisy data, and imperfect annotations

### OV7670 CMOS Camera Acquisition System

Project member / embedded debugging · 2025.09 - 2026.12

- Worked on software-hardware debugging for an OV7670 camera and microcontroller-based image acquisition system
- Configured camera registers and debugged pixel clock, frame sync, line-valid signals, TF card storage, and image buffers
- Investigated issues such as corrupted images, frame shifts, and data loss from timing, format, and buffering perspectives
- Used Petit FatFs for TF card read/write and improved image acquisition stability through repeated hardware-software iterations

### LIBS Spectral Data Machine Learning Classification

Data processing and model experiment member · 2023.11 - 2024.11

- Processed LIBS spectral data, checked abnormal samples, and performed feature preprocessing
- Used Python for data cleaning, normalization, train/test splitting, SVM classification, and evaluation
- Compared how different preprocessing choices affect classification results
- Built a basic machine learning data pipeline and learned the relationship between data quality, feature representation, and model evaluation

### RoboMaster Robot System Support and Failure Review

Technical support and failure analysis member · 2024.04 - 2026.09

- Participated in technical support and post-match failure review for robot competition systems
- Helped analyze joint feedback anomalies, chassis power limits, and limit switch failures
- Reviewed problems across mechanical structure, electronics, sensor feedback, and control logic
- Learned that robot performance depends on system-level collaboration, not a single algorithm alone

## Key Engineering Projects

### 2A Barcode Reader System

A complete barcode and QR code recognition project for a computer vision practice task.

- Supports QR code, Code128, EAN13, and mixed-code image testing
- Includes Python prototype, C++ CLI version, and Windows native Qt GUI
- Uses OpenCV and ZBar for image reading, code detection, result annotation, and CSV export
- Provides 15 test images, annotated outputs, logs, reports, and source code

Repository: [2A-barcode-reader](https://github.com/yqh234/2A-barcode-reader)

### 2B OCR Recognition System

A complete OCR text recognition project for Chinese, English, numbers, and simple document-like images.

- Uses OpenCV preprocessing and Tesseract OCR
- Includes Python prototype, C++ CLI version, and Windows native Qt GUI
- Provides 26 test images covering Chinese text, English text, mixed text, receipts, tables, low contrast, rotation, blur, and small font scenes
- Exports preprocessed images, CSV recognition results, logs, reports, and source code

Repository: [2B-OCR-Recognition-System](https://github.com/yqh234/2B-OCR-Recognition-System)

## Tech Stack

| Category | Tools / Skills |
|---|---|
| Robotics | ROS 2 Humble, Gazebo Classic, RViz2, SLAM Toolbox, TF2, frontier detection |
| Robot Perception | 6D object pose estimation, robotic grasping, object detection basics |
| Computer Vision | OpenCV, image preprocessing, OCR, barcode recognition, microscopy image enhancement |
| Deep Learning | PyTorch, U-Net, self-supervised learning basics, Transformer basics |
| Embedded Imaging | OV7670 CMOS camera, synchronization signals, image acquisition, TF card storage |
| Data & ML | Python, SVM, data cleaning, normalization, train/test split, model evaluation |
| Languages | Python, C, C++, MATLAB, Markdown |
| GUI & Engineering | Qt, CMake, Ninja, MSYS2 MinGW64, Linux/WSL, Bash |
| Documentation | Project reports, experiment records, Obsidian notes, structured paper reading |
| AI-assisted Development | AI Coding workflows for debugging, refactoring, documentation, and learning support |

## Learning Style

I prefer learning by building complete small systems instead of only reading concepts. For each task, I try to keep a full trail:

```text
problem -> environment -> prototype -> implementation -> visualization / GUI -> test data -> report -> GitHub README
```

This makes the work easier to review, reproduce, and improve later.

## Direction

I'm especially interested in:

- Vision world models
- Robot perception and reasoning
- 6D object pose estimation
- Vision-guided grasping
- Imitation learning and reinforcement learning for embodied agents

## Contact

- GitHub: [github.com/yqh234](https://github.com/yqh234)
- Location: China

---

## 中文简介

我是杨棋皓，北京理工大学光电信息科学与工程本科生，目前主要关注机器人感知、具身智能、6D 物体位姿估计、视觉引导抓取和 ROS 2 机器人系统。

我的经历横跨光电成像、嵌入式图像采集、机器学习数据处理、显微图像增强、SLAM 建图、Frontier 前沿检测和机器人系统故障复盘。相比只停留在算法层面，我更希望理解一个机器人视觉系统从相机、数据、模型到真实平台联调的完整链路。

近期我完成了两个计算机视觉实践项目：

- [2A 读码识别系统](https://github.com/yqh234/2A-barcode-reader)：二维码 / 条形码识别，包含 Python、C++、Qt 界面、测试数据和报告。
- [2B OCR 识别系统](https://github.com/yqh234/2B-OCR-Recognition-System)：中文 / 英文 OCR 识别，包含 OpenCV 预处理、Tesseract、C++/Qt 实现和 26 组测试。

我现在正在继续补强 ROS 2、机器人抓取、6D 位姿估计、C++ 工程能力和论文复现能力。目标是把每个学习任务都做成可运行、可解释、可复现、可展示的小项目。
