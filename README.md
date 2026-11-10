# 🧠 Brain MRI Style Transfer with GAN

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A capstone project that leverages **Style GAN** (Generative Adversarial Network) with a modified **U-Net / CycleGAN** architecture to generate artificial Brain MRI images of different contrast levels from existing MRI scans.

## 🎯 Problem Statement

Build a Generative Adversarial Model that can generate artificial MRI images of different contrast levels (T1 → T2 and T2 → T1) from existing MRI scans — enabling data augmentation for medical imaging datasets.

## 🏗️ Architecture

- **Style GAN** — Generator + Discriminator with style injection
- **CycleGAN** — Unpaired image-to-image translation
- **Modified U-Net** — Skip connections for preserving spatial features

## ✨ Features

- 🧠 T1 ↔ T2 MRI contrast translation
- 🔄 CycleGAN unpaired image-to-image translation
- 📊 Perceptual loss + adversarial loss
- 🏥 Medical imaging data augmentation
- 📓 Jupyter Notebook implementation

---

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee) · [Profile](https://github.com/mrchandrayee/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
