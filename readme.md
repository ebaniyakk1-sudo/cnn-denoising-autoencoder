# CNN Denoising Autoencoder

A Deep Learning project demonstrating how to build a highly efficient Convolutional Neural Network (CNN) to remove severe Gaussian noise from images. 

Unlike standard dense neural networks (MLPs) which require millions of parameters and flatten spatial dimensions, this project utilizes a fully convolutional architecture. By employing `Conv2D`, `MaxPooling2D`, and `UpSampling2D`, the model achieves superior visual reconstruction with a highly optimized parameter count of **~44,000 parameters**.

## 🧠 Model Architecture Sizing
The objective of this project was to perform **Model Sizing**—finding the sweet spot between computational efficiency and output quality. 

Instead of a 1,000,000+ parameter MLP, this network uses precisely **40 filters per convolutional layer**, resulting in exactly **44,081 parameters**. This makes the model lightweight enough to run on edge devices while maintaining sharp, high-quality image restoration.

## 🛠️ Project Structure
* `main.py`: The main script containing data loading, model architecture, training loop, and visualization logic.
* `requirements.txt`: List of dependencies required to run the project.
* `project.tex`: An academic LaTeX report detailing the methodology and mathematics behind the model.

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/cnn-denoising-autoencoder.git
   cd cnn-denoising-autoencoder