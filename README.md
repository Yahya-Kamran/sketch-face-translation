# 🎨 Sketch-to-Face Translation (GANs)

[![Framework](https://img.shields.io/badge/Framework-PyTorch-red.svg)](#)
[![Architecture](https://img.shields.io/badge/Architecture-cGAN_%7C_Pix2Pix-purple.svg)](#)

> Deep image-to-image translation leveraging Generative Adversarial Networks to convert hand-drawn sketches into realistic human portraits.

## 📖 Overview
Generative AI excels at bridging the gap between abstraction and realism. This project implements a conditional Generative Adversarial Network (cGAN) based on the Pix2Pix architecture. The model learns a mapping from input sketch lines to highly detailed, photorealistic facial textures.

## ✨ Key Features
- **I2I Translation Pipeline**: End-to-end data loading, augmentation, and paired training loop.
- **Custom Discriminator & Generator**: Implemented from scratch in PyTorch, emphasizing U-Net styled skip connections for the Generator and a PatchGAN architecture for the Discriminator.
- **Loss Optimization**: Balancing L1 loss (for structural similarity) with Adversarial loss (for realism).
- **Facial Symmetry Focus**: Specialized training techniques to handle complex facial geometries and skin tones.

## 📁 Repository Structure
```text
.
├── sketch_face_translation.ipynb   # Model definition, training loop, and visualizer
├── requirements.txt                # Python dependencies
└── README.md                       # Project documentation
```

## 🚀 Setup & Usage
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Jupyter notebook to see the Generator gradually improve its sketches over epochs:
   ```bash
   jupyter notebook sketch_face_translation.ipynb
   ```
