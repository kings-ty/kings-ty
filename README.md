# Hi, I'm Leo

![Leo’s research profile in machine learning and computer vision](assets/profile-banner.svg)

My work focuses on **computer vision, machine learning research engineering, and robotic perception**. I build reproducible PyTorch experiments to investigate how training data and learning rules affect model behaviour. My background includes four years of professional full-stack development and studies at King's College London.

## Current research

| Data efficiency and representation | Learning dynamics and compute |
| :---: | :---: |
| [![Open Images validation mAP across cohort sizes and epoch budgets](https://raw.githubusercontent.com/kings-ty/Data-Centric-Machine-Learning---Neural-Representation-Analysis/main/figures/03-efficiency.svg)](https://github.com/kings-ty/Data-Centric-Machine-Learning---Neural-Representation-Analysis) | [![Prospective configuration and backpropagation accuracy and runtime comparison](https://raw.githubusercontent.com/kings-ty/prospective-configuration-study/HEAD/results/final_summary/overview.png)](https://github.com/kings-ty/prospective-configuration-study) |

### Data efficiency and feature representation in Open Images V7

I built and audited a 150,000-image training pool for 18-class multi-label classification, then compared training cohorts of 1,000–50,000 images. The study covers label-aware selection, supervision-density ablation, ResNet-18 fine-tuning, and layer-wise analysis using cosine similarity, CKA, PCA, and Grad-CAM.

At 10,000 images, label-aware selection raised mean official validation mAP from **82.03% to 83.35%** across three training seeds. At 1,000 images, validation mAP decreased slightly. The repository includes the configurations, cohort fingerprints, result tables, and code used to generate the figures.

[Open Images research and reproducibility guide](https://github.com/kings-ty/Data-Centric-Machine-Learning---Neural-Representation-Analysis)

### Prospective configuration on CIFAR-10

An independent PyTorch reproduction studying how prospective configuration and backpropagation respond to changes in the output activation and the number of inner updates. I compared paired learning curves and measured the accuracy–training-time trade-off across configurations.

[Prospective configuration study](https://github.com/kings-ty/prospective-configuration-study)

## Selected engineering projects

| Project | What I built |
| --- | --- |
| [FeatureVerity](https://github.com/kings-ty/FeatureVerity-in-Multimodal-Features) | A Python library for checking the units, distributions, missingness, and alignment of measured multimodal features before downstream use. |
| [Edge AV Fusion](https://github.com/kings-ty/edge-av-fusion) | An audio-first perception pipeline for vehicle detection near a robot blind spot, spanning ESP32 capture, Jetson ingestion, stereo direction estimation, a TensorRT classifier, and ROS 2 interfaces. |
| [Robotics gRPC SDK Demo](https://github.com/kings-ty/Taeyeong-robot-grpc-demo-test) | A C++ gRPC server and Python client for simulated robot control and telemetry, with a separate optional Drake arm example. |

![Python](https://img.shields.io/badge/Python-173454?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-087e78?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-2566ad?style=flat-square&logo=opencv&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-7351a2?style=flat-square&logo=ros&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-173454?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-2566ad?style=flat-square&logo=typescript&logoColor=white)

Earlier applications include [TY Land](https://ty-land-front-ekf9aje8are6ege0.norwayeast-01.azurewebsites.net/), [Submarine Monitor](https://submarine-monitor-c2gagef0fvffa4c7.norwayeast-01.azurewebsites.net), and [Word Recording](https://wordrecording-85020.web.app/).
