# Hi, I'm 杨棋皓

I'm an Optoelectronic Information Science and Engineering undergraduate at Beijing Institute of Technology. I focus on robotics perception, embodied intelligence, computer vision, and vision-guided robotic manipulation.

My background connects optics, imaging hardware, machine learning, and robotics systems. I have worked on LIBS spectral data classification, fluorescence microscopy image enhancement, CMOS camera acquisition, ROS 2 SLAM simulation, frontier detection, and 6D object pose estimation for robotic grasping.

I am especially interested in how perception algorithms move from papers and datasets into real robotic systems: how images are captured, how data is processed, how models estimate pose or grasp information, and how the whole system can be debugged, visualized, and improved.

## What I'm Working On

- Learning ROS 2 Humble, SLAM, TF, RViz2, frontier detection, and robot navigation workflows
- Studying 6D object pose estimation and vision-guided robotic grasping
- Building practical computer vision projects with Python, C++, OpenCV, Qt, Tesseract, and ZBar
- Strengthening PyTorch, image preprocessing, model training, and experiment evaluation skills
- Organizing papers, project reports, and learning notes with Markdown and Obsidian

## Experience

### Undergraduate Research Assistant · 6D Object Pose Estimation for Robotic Grasping

I am participating in research training related to robotic grasping and 6D object pose estimation. My current work focuses on understanding camera imaging models, coordinate transformations, 3D rotation and translation, pose representation, and the basic pipeline of vision-guided robot grasping.

I have been reading and organizing papers around robotic grasping, with particular attention to object detection, grasp detection, and object manipulation relationship reasoning. I am also surveying datasets, evaluation metrics, open-source code, and baseline models to understand how research ideas can be reproduced and tested.

### Project Lead · Self-supervised U-Net for Fluorescence Microscopy Enhancement

I led a project on enhancing low-SNR fluorescence microscopy images based on a U-Net-style framework. The work involved data preprocessing, model training, result evaluation, and visualization.

Through this project, I learned how encoder-decoder structures, skip connections, image noise, local texture, annotation quality, and physical imaging conditions affect reconstruction quality. I used Python, PyTorch, MATLAB, and Blender to build a workflow from raw microscopy images to enhanced visual results and 3D presentation.

### Embedded Debugging Member · OV7670 CMOS Camera Acquisition System

I worked on the software-hardware debugging of an OV7670 CMOS camera acquisition system. The task involved camera register configuration, image acquisition, TF card storage, and debugging key timing signals such as pixel clock, frame sync, and line-valid signals.

During development, I helped investigate issues such as corrupted images, frame misalignment, and data loss. These problems required analysis from hardware timing, image format, buffering, and storage stability. This experience made me realize that front-end image acquisition stability directly affects the performance of upper-level vision algorithms.

### Data Processing & Model Experiment Member · LIBS Spectral Classification

I participated in a machine learning classification experiment based on LIBS spectral data. My work included abnormal data checking, feature preprocessing, data cleaning, normalization, train/test splitting, SVM classification, and result evaluation.

This project helped me understand the relationship between data quality, feature representation, preprocessing strategy, and model evaluation. It was also one of my first experiences building a complete machine learning data pipeline.

### Technical Support & Failure Review Member · RoboMaster Robot System

I participated in technical support and post-match failure review for RoboMaster robot systems. I helped analyze typical issues including joint feedback anomalies, chassis power limitations, and limit switch failures.

By reviewing problems from mechanical structure, electronics, sensor feedback, and control logic, I developed a more system-level understanding of robotics. A robot's performance is rarely determined by a single algorithm; it depends on the collaboration of mechanical design, electrical systems, perception, control, and debugging discipline.

## Projects & Research

### SLAM Mapping and Frontier Detection · ROS 2 Practice

I built a ROS 2 Humble simulation environment with Ubuntu 22.04, Gazebo Classic, SLAM Toolbox, and RViz2. The project connected laser scan data, TF transforms, and occupancy grid maps to generate a 2D map.

I implemented and debugged a `frontier_detector` node that subscribes to `/map`, extracts the boundary between free space and unknown space, and publishes candidate frontier points to `/frontier_markers` for RViz visualization.

This project helped me build a layered debugging workflow around nodes, topics, and TF. I learned to check `/scan`, `/map`, and transforms such as `map -> odom -> base_link`, and to understand why map update frequency and visualization timing matter in robot exploration tasks.

### 2A Barcode Reader System · Computer Vision Practice

[github.com/yqh234/2A-barcode-reader](https://github.com/yqh234/2A-barcode-reader)

I built a complete barcode and QR code recognition system for a computer vision practice task. The project supports QR code, Code128, EAN13, and mixed-code image testing.

The system includes a Python prototype, a C++ command-line version, and a Windows native Qt interface. It uses OpenCV and ZBar for image reading, code detection, result annotation, and CSV export. I also prepared test images, annotated output images, logs, reports, and README documentation.

### 2B OCR Recognition System · Computer Vision Practice

[github.com/yqh234/2B-OCR-Recognition-System](https://github.com/yqh234/2B-OCR-Recognition-System)

I built an OCR recognition system for Chinese, English, numbers, and simple document-like images. The project uses OpenCV preprocessing and Tesseract OCR to extract text and confidence scores from images.

The system includes a Python prototype, C++ CLI implementation, and Windows native Qt GUI. I prepared 26 test cases covering Chinese text, English text, mixed text, receipts, tables, low contrast, rotation, blur, and small fonts. The project also exports preprocessed images, CSV results, logs, and a full report.

## Technical Interests

- Robotics perception and embodied intelligence
- 6D object pose estimation and visual grasping
- SLAM, frontier exploration, mapping, and robot navigation
- Image enhancement, OCR, barcode recognition, and visual preprocessing
- Camera imaging, embedded acquisition, and sensor-system debugging
- Paper reproduction, experiment documentation, and AI-assisted development workflows

## Tech Stack

| Category | Skills |
|---|---|
| Robotics | ROS 2 Humble, Gazebo Classic, RViz2, SLAM Toolbox, TF2, frontier detection |
| Vision & Perception | OpenCV, OCR, barcode recognition, image preprocessing, microscopy image enhancement |
| Deep Learning | PyTorch, U-Net, self-supervised learning basics, Transformer basics |
| Embedded Imaging | OV7670 CMOS camera, sync signal debugging, image acquisition, TF card storage |
| Programming | Python, C, C++, MATLAB, Bash |
| Engineering | Qt, CMake, Ninja, MSYS2 MinGW64, Linux/WSL |
| Documentation | Markdown, Obsidian, project reports, structured paper notes |

## 中文简介

我是杨棋皓，北京理工大学光电信息科学与工程专业本科生，关注机器人感知、具身智能、计算机视觉和视觉引导机械臂抓取。

我的经历从光电成像和图像采集开始，逐渐延伸到机器学习、深度学习视觉任务和机器人系统。我做过 LIBS 光谱数据分类实验，参与过自监督 U-Net 荧光显微图像增强与三维可视化，也做过 OV7670 CMOS 相机采集系统的软硬件联调。

最近我把更多精力放在机器人方向，包括 ROS 2 Humble、SLAM 建图、Frontier 前沿检测、TF 坐标变换、RViz 可视化，以及面向机器人抓取的 6D 物体位姿估计。我希望自己不只是会跑模型，而是能理解从相机、数据、感知算法到机器人执行平台之间的完整链路。

我喜欢把学习任务整理成完整的小项目：有环境配置、有源码、有测试数据、有输出结果、有项目报告，也有 README。对我来说，能运行只是第一步，能复现、能解释、能持续改进，才是真正掌握一个题目。
