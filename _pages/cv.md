---
layout: archive
title: "Curriculum vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

AI Research Scientist with a Ph.D. in Electrical and Computer Engineering from Rice University and expertise in deep learning, computer vision, multimodal learning, and distributional robustness. Experienced in developing novel learning methods and building scalable ML systems across medical imaging, remote sensing, and construction AI. Research contributions published at ICML and WACV, with a track record of translating research insights into robust, production-ready models.

## Education
* **Ph.D., Electrical and Computer Engineering**, Rice University, Houston, TX, Oct 2018 – May 2023
  * Advisor: Prof. [Reinhard Heckel](http://reinhardheckel.com/)
  * Research area: *Machine Learning, Image Reconstruction, Robustness*
  * Thesis: [Improving the Robustness of Deep Learning Based Image Reconstruction Models Against Natural Distribution Shifts](https://scholarship.rice.edu/handle/1911/115153)
  * GPA: 4.00/4.00
* **B.Sc., Electrical Engineering**, Sharif University of Technology, Tehran, Iran, Aug 2013 – Jun 2018
  * GPA: 3.51/4.00
* **Selected coursework:** Deep Learning, Optimization for Data Science, Machine Learning, Random Processes, Generative Models, Computer Vision

## Skills
* **Programming:** Python, MATLAB, LaTeX
* **ML/DL frameworks:** PyTorch, Hugging Face, OpenCV, Ultralytics, TensorFlow, Scikit-Image, Scikit-Learn, Pandas
* **Cloud & deployment:** AWS, GCP, Vertex AI, Modal, Docker
* **Version control:** GitLab, GitHub, Graphite
* **DL models & concepts:** CNNs, Transformers, Self/Semi/Fully supervised learning, Few-shot learning, Adversarial training, Robustness
* **Algorithms:** Optimization, Image processing, Time series analysis

## Work Experience

### Senior Machine Learning Researcher, Struction
*Feb 2026 – present · Startup, AI for construction*

* Lead the deep learning computer vision research projects at Struction, including **region identification** and **drawing takeoff** (count, lineal, area).
* Research focus: (1) **designing light-weight neural networks**; (2) **fine-tuning open-source vision-language foundation models** (e.g., SAM) and vision models (e.g., RF-DETR) with fully- or self-supervised methods, using partial (e.g., LoRA) or full-capacity optimization; (3) **creating synthetic datasets at scale**; and (4) **designing thorough evals** for model productionization.
* Alongside empirical, hypothesis-driven research, built a variety of **agentic pipelines** (e.g., based on Gemini) and **customized harnesses** (e.g., to perform 3D model synthesis) that integrate with our computer vision pipelines.

### AI Research Engineer, Ground Truth Analytics
*May 2023 – Feb 2026 · Startup, AI for remote sensing agriculture*

* Designed and implemented product-ready **spatio-temporal deep learning models** in PyTorch for remote sensing agriculture, achieving 90%+ accuracy on various **time series classification** tasks.
* Trained **self-supervised multi-modal models** on hundreds of thousands of satellite image time series.
* Conducted original research on **domain generalization and domain adaptation** to understand and improve the robustness of deep learning models for image classification, image reconstruction, and time series classification.
* Conducted spatial and temporal **stability analysis** of deep learning models for remote sensing.
* Developed transformer-based **super-resolution** models and investigated the impact of pixel-wise and perceptual loss functions (L1, SSIM, VGG, GAN) on performance.
* Built **end-to-end PyTorch pipelines** (from data processing to model training and evaluation) for satellite image segmentation, including cloud detection and field boundary detection.
* Fine-tuned **semantic segmentation** (e.g., ResUNet-a) and **instance segmentation** (e.g., YOLOv11) frameworks on satellite image segmentation tasks.

### Applied AI Research Scientist Intern, [NVIDIA Research](https://www.nvidia.com/en-us/research/)
*Jun 2022 – Sep 2022 · AI for medical imaging*

* Active developer of [Project MONAI](https://project-monai.github.io/), an open-source PyTorch library for medical imaging.
* Developed a state-of-the-art **Transformer for accelerated MRI reconstruction** and ran its distributed training on an NVIDIA GPU cluster.

## Selected Publications

1. **M. Z. Darestani**, J. Liu, R. Heckel. [Test-Time Training Can Close the Natural Distribution Shift Performance Gap in Deep Learning Based Compressed Sensing](https://arxiv.org/pdf/2204.07204). *ICML 2022*. [[PyTorch code](https://github.com/MLI-lab/ttt_for_deep_learning_cs)]
2. **M. Z. Darestani**, A. S. Chaudhari, R. Heckel. [Measuring Robustness in Deep Learning Based Compressive Sensing](http://proceedings.mlr.press/v139/darestani21a/darestani21a.pdf). *ICML 2021*, **long talk (top 3% of papers)**. [[PyTorch code](https://github.com/MLI-lab/Robustness-CS)]
3. **M. Z. Darestani**, R. Heckel. [Accelerated MRI with Un-trained Neural Networks](https://arxiv.org/pdf/2007.02471). *IEEE Transactions on Computational Imaging, 2021*; **oral presentation at ISMRM 2021**. [[PyTorch code](https://github.com/MLI-lab/ConvDecoder)]

Full list on the [Publications]({{ base_path }}/publications/) page.

## Awards & Honors

* [SIAWE](https://siawe.org/) fellowship award, 2019, 2020, 2021, 2022.
* [INEF](https://olden.bmn.ir/) (Iran’s National Elites Foundation) fellowship award, 2013.

## Services

* Reviewer of Conferences: *ICLR, ICML, NeurIPS, ISIT*
* Reviewer of Journals: *IEEE-TSP*
