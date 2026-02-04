# 👕 Fashion MNIST: Vanilla vs. Deep Autoencoders 🧠

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-PyTorch%20%2F%20TensorFlow-orange.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A comparative study exploring the power of depth in representation learning. This project implements and visualizes the performance difference between a shallow **Vanilla Autoencoder** and a **Stacked Deep Autoencoder** using the Fashion MNIST dataset.

---

## 📌 Overview
Autoencoders are unsupervised neural networks that aim to copy their input to their output. In this repo, we investigate how adding hidden layers (depth) improves the model's ability to reconstruct complex clothing textures and shapes.

* **Vanilla AE:** 1 Hidden Layer (The Baseline) 📉
* **Deep AE:** Multiple Hidden Layers (The Deep Dive) 📈

---

## 🛠️ Tech Stack
* **Language:** Python 🐍
* **DL Framework:** [PyTorch/TensorFlow] 🛠️
* **Visualization:** Matplotlib, Seaborn 📊
* **Dataset:** Fashion MNIST 👗 (70k images, 10 categories)

---

## 📐 Architectures

### 🔹 Vanilla Autoencoder
A simple bottleneck design to capture primary features.
> **Input (784)** → **Encoder (128)** → **Latent (64)** → **Decoder (128)** → **Output (784)**

### 🔹 Deep Autoencoder
A hierarchical approach to learn abstract representations.
> **Input (784)** → **256** → **128** → **Latent (64)** → **128** → **256** → **Output (784)**

---

## 🚀 Key Results
| Model | Training Loss | Reconstruction Quality |
| :--- | :--- | :--- |
| **Vanilla** | 0.0XX | Blurry details 🌫️ |
| **Deep** | **0.0XX** | Sharp textures ✨ |

### 🖼️ Visual Comparison
*(Tip: Add a screenshot of your reconstruction results here!)*

---
Developed with ❤️ by Haben Eyasu

