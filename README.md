
# DCGAN on MNIST

This project implements a **Deep Convolutional Generative Adversarial Network (DCGAN)** in PyTorch to generate MNIST-like handwritten digit images.

---

## 📌 Project Structure

* **DCGAN.ipynb** → main notebook with the full training pipeline
* **/data** → MNIST dataset (downloaded automatically by PyTorch)
* **/output** → saved generator samples during training and final model checkpoints

---

## ⚙️ Requirements

* Python 3.8+
* PyTorch
* torchvision
* matplotlib
* tqdm
* numpy
* Pillow

Install dependencies with:

```bash
pip install torch torchvision matplotlib tqdm pillow
```

---

## 🚀 How to Run

1. Open the notebook:

   ```bash
   jupyter notebook DCGAN.ipynb
   ```
2. Run all cells:

   * Loads MNIST dataset
   * Defines Generator & Discriminator
   * Trains for the specified epochs
   * Saves generated images every few iterations

---

## 📊 Training

* The Discriminator is trained to classify **real MNIST digits vs. generated digits**.
* The Generator is trained to fool the Discriminator into thinking fake images are real.
* Losses for both networks are tracked and plotted during training.

---


## 📚 References

* [Training a DCGAN in PyTorch - pyimagesearch](https://pyimagesearch.com/2021/10/25/training-a-dcgan-in-pytorch/)
