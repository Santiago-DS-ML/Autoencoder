# 🧠 Autoencoders for Cacao Disease Images

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-DeepLearning-orange?logo=tensorflow)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Autoencoders-green)
![Deep Learning](https://img.shields.io/badge/DeepLearning-NeuralNetworks-red)

A Deep Learning project exploring Autoencoders and Denoising Autoencoders for image compression, latent representation learning, reconstruction, and image denoising using cacao disease images.

---

# 📖 Project Overview

This project was developed as part of my Deep Learning learning journey to better understand representation learning and generative modeling concepts.

The objective was to build:

1. A **Convolutional Autoencoder** capable of learning compact latent representations of cacao images and reconstructing them.
2. A **Denoising Autoencoder** capable of removing noise from corrupted images and recovering cleaner versions.

Through this project, I explored how neural networks can automatically learn meaningful features without explicit labels.

---

# 🌱 Dataset

### Source

Cacao Diseases Dataset (Kaggle)

The dataset contains images of cacao pods belonging to different categories such as:

* Healthy Pods
* Black Pod Rot
* Pod Borer

Images were resized to:

```text
224 × 224 × 3
```

and normalized to:

```text
[0,1]
```

using TensorFlow ImageDataGenerator.

---

# 🏗️ Architecture

## Encoder

The encoder progressively compresses the input image into a latent representation.

```text
224x224x3
      ↓
Conv2D (128)
      ↓
Conv2D (64)
      ↓
Conv2D (32)
      ↓
Flatten
      ↓
Dense (2000)
```

### Latent Space

The bottleneck dimension was set to:

```python
latent_dim = 2000
```

This latent vector contains the compressed information necessary to reconstruct the original image.

---

## Decoder

The decoder reconstructs the image from the latent representation.

```text
Latent Vector
      ↓
Dense
      ↓
Reshape
      ↓
Conv2DTranspose (64)
      ↓
Conv2DTranspose (128)
      ↓
Conv2DTranspose (3)
      ↓
Reconstructed Image
```

Output activation:

```python
sigmoid
```

to generate pixel values between 0 and 1.

---

# 🎯 Training Objective

The model was trained using:

```python
loss = Mean Squared Error (MSE)
```

The objective is to minimize the reconstruction error between:

```text
Original Image
      vs
Reconstructed Image
```

Optimizer:

```python
Adam
```

---

# 📸 Reconstruction Results

The autoencoder successfully learned a compressed representation of cacao images and was able to reconstruct the main visual characteristics of the inputs.

### Original vs Reconstructed Images
**Latent_dim=1500**
![Reconstruction Results](results/encoder.png)
**Latent_dim=64**
![Reconstruction Results](results/autoencoder_64.png)
**Latent_dim=2000**
![Reconstruction Results](results/autoencoder_2000.png)

The reconstructed images preserve:

* Global structure
* Main disease patterns
* Pod shapes
* Color information

while using a compressed latent representation.

---

# 🔊 Denoising Autoencoder

To further explore Autoencoders, Gaussian noise was artificially added to training images.

Example:

```python
noise_factor = 0.5
```

The model then learned to map:

```text
Noisy Image
      ↓
Autoencoder
      ↓
Clean Image
```

---

# 📸 Noise Injection Example

### Original vs Noisy Images

![Noisy Images](images/noisy_images.png)

---

# 📸 Denoising Results

The Denoising Autoencoder successfully removed a significant amount of visual noise while preserving important image structures.

### Noisy vs Reconstructed Images

![Denoising Results](images/denoising_results.png)

This demonstrates the ability of Autoencoders to learn robust feature representations.

---

# 🧠 Key Concepts Explored

This project provided hands-on experience with:

### Representation Learning

Learning meaningful latent representations directly from data.

### Dimensionality Reduction

Using neural networks as a nonlinear alternative to PCA.

### Image Reconstruction

Compressing and reconstructing images using latent vectors.

### Denoising

Recovering clean images from corrupted inputs.

### Convolutional Autoencoders

Combining CNN feature extraction with latent-space learning.

---

# 📊 Why Autoencoders Matter

Autoencoders are fundamental building blocks for several advanced AI techniques:

* Variational Autoencoders (VAE)
* Generative Models
* Anomaly Detection
* Recommendation Systems
* Representation Learning
* Feature Extraction
* Image Compression
* Image Restoration

This project served as an introduction to latent-space modeling before moving toward Variational Autoencoders and Generative AI.

---

# 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Pandas
* Scikit-Learn

---

# 🚀 Future Improvements

Potential future directions include:

* Variational Autoencoders (VAE)
* Latent Space Visualization
* Image Generation from Random Latent Vectors
* Anomaly Detection on Cacao Diseases
* Comparison with PCA
* Advanced Denoising Architectures
* UMAP / t-SNE Visualization of Latent Representations

---

# 🎓 What I Learned

Through this project, I strengthened my understanding of:

* Neural Network Architectures
* Convolutional Autoencoders
* Latent Representations
* Image Reconstruction
* Denoising Techniques
* Deep Learning Workflows
* Representation Learning

Most importantly, I learned that an Autoencoder is not simply trying to copy an image:

> It learns a compressed representation of the data and uses that representation to reconstruct meaningful information.

This understanding later became the foundation for studying Variational Autoencoders (VAE) and Generative AI.

---

## Author

**APPIA ELIE**

Data Science • Machine Learning • Deep Learning • Computer Vision

Passionate about Artificial Intelligence, Representation Learning, Generative AI, and Business Applications of Data Science.
