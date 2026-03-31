# 🎨 WGAN Implementation - Wasserstein GAN

<div align="center">

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)

**Advanced Generative Adversarial Network with Wasserstein Distance**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Architecture](#-architecture) • [Results](#-results)

</div>

---

## 📋 Overview

This repository contains a complete implementation of **Wasserstein GAN (WGAN)**, an improved version of traditional GANs that uses Wasserstein distance (Earth Mover's distance) for more stable training and better convergence.

### 🎯 Key Highlights

- ✅ Stable training with Wasserstein loss
- ✅ No mode collapse issues
- ✅ Meaningful loss metrics
- ✅ High-quality image generation
- ✅ Trained on CelebA-HQ dataset (256x256)

---

## 🚀 Features

- **Wasserstein Distance**: Uses Earth Mover's distance for better gradient flow
- **Critic Network**: Replaces discriminator with a critic for improved stability
- **Weight Clipping**: Enforces Lipschitz constraint
- **Progressive Training**: Gradual improvement in image quality
- **TensorFlow/Keras**: Built with modern deep learning frameworks

---

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/keshav-077/WGAN-GAN-Implementation.git
cd WGAN-GAN-Implementation

# Install dependencies
pip install tensorflow numpy matplotlib opencv-python
```

---

## 💻 Usage

```python
# Open the Jupyter notebook
jupyter notebook "3-WGAN By Neuralearn.ai-.ipynb"

# Or run directly
python train_wgan.py
```

---

## 🏗️ Architecture

### Generator Network
- Input: Random noise vector (latent space)
- Architecture: Transposed convolutions with batch normalization
- Output: 256x256 RGB images

### Critic Network
- Input: Real/Generated images
- Architecture: Convolutional layers with LeakyReLU
- Output: Wasserstein distance estimate

---

## 📊 Results

The model generates high-quality face images after training on the CelebA-HQ dataset. The Wasserstein loss provides meaningful training metrics throughout the process.

---

## 🎓 Learning Resources

- [WGAN Paper](https://arxiv.org/abs/1701.07875)
- [Wasserstein Distance Explained](https://en.wikipedia.org/wiki/Wasserstein_metric)
- [GAN Training Tips](https://github.com/soumith/ganhacks)

---

## 📝 License

This project is open source and available under the MIT License.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

## 👨‍💻 Author

**Keshav**
- GitHub: [@keshav-077](https://github.com/keshav-077)

---

<div align="center">

**⭐ Star this repo if you find it helpful!**

Made with ❤️ and TensorFlow

</div>
