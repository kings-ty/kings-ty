# Hi, I'm Leo

My work focuses on **computer vision, machine learning research engineering, and robotic perception**. I build reproducible PyTorch experiments to investigate how training data and learning rules affect model behaviour. My background includes four years of professional full-stack development and studies at King's College London.

## Current research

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

**Tools I use** · Python, PyTorch, OpenCV, SQL, Slurm, C++, ROS 2, TensorRT, and TypeScript.

Earlier applications include [TY Land](https://ty-land-front-ekf9aje8are6ege0.norwayeast-01.azurewebsites.net/), [Submarine Monitor](https://submarine-monitor-c2gagef0fvffa4c7.norwayeast-01.azurewebsites.net), and [Word Recording](https://wordrecording-85020.web.app/).
