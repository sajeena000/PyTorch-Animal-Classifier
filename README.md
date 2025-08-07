# 🦓 Animal Image Classification using PyTorch

![MIT License](https://img.shields.io/badge/License-MIT-green.svg)
![Python Version](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Framework](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat&logo=pytorch&logoColor=white)

An end-to-end deep learning project for classifying images of animals. This repository explores two powerful computer vision techniques: building a **MobileNetV2** model from scratch and fine-tuning a pre-trained **EfficientNetV2** model for high-accuracy classification.

---

## 📋 Table of Contents
*   [Overview](#-overview)
*   [Model Architectures](#-model-architectures)
*   [Project Structure](#-project-structure)
*   [Getting Started](#-getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Dataset Setup](#dataset-setup)
*   [Usage](#-usage)
*   [Results & Performance](#-results--performance)
*   [License](#-license)

---

## 📖 Overview

The goal of this project is to accurately classify images into one of 10 animal categories: `dog`, `horse`, `elephant`, `butterfly`, `chicken`, `cat`, `cow`, `sheep`, `spider`, and `squirrel`.

### ✨ Key Features:
- **🧹 Data Cleaning & EDA:** In-depth exploratory data analysis and handling of corrupted images.
- **🎨 Data Augmentation:** Utilizes `torchvision.transforms` to create a robust training pipeline resistant to variations in image orientation, size, and lighting.
- **✍️ Custom Model from Scratch:** A complete implementation of the **MobileNetV2** architecture to showcase a fundamental understanding of modern CNNs.
- **🚀 High-Performance Transfer Learning:** Fine-tuning a state-of-the-art **EfficientNetV2** model to achieve near-perfect accuracy.
- **📊 Detailed Evaluation:** Performance analysis with classification reports, confusion matrices, and validation curves.
- **🐈‍⬛ Live Prediction:** A simple interface to test the final model on your own animal images.

---

## 🧠 Model Architectures

This repository contains two distinct models to compare different approaches to image classification:

1. **`AnimalClassifierMobileNetV2`**: A custom-built MobileNetV2 model. This notebook is perfect for understanding the inner workings of an efficient, modern CNN architecture, including its bottleneck residual blocks.
2. **`AnimalClassifierEffNetV2FineTuned`**: A fine-tuned EfficientNetV2 model that leverages the power of transfer learning. This approach uses weights pre-trained on the large-scale ImageNet dataset and adapts them to our specific task, resulting in superior performance.

---

## 📁 Project Structure

The repository is organized to be clean and easy to navigate:

```
ANIMAL-IMAGE-CLASSIFICATION/
│
├── 📁 notebooks/                        # Jupyter notebooks for the project
│   ├── 📄 DataManipulation.ipynb         # EDA, cleaning, and preprocessing
│   ├── 📄 AnimalClassifierMobileNetV2.ipynb  # Custom model from scratch
│   └── 📄 AnimalClassifierEffNetV2FineTuned.ipynb # Fine-tuning model
│
├── 📄 .gitignore                        # Specifies files for Git to ignore
├── 📄 LICENSE                          # Project license (MIT)
├── 📄 README.md                        # You are here!
└── 📄 requirements.txt                 # Python dependencies
│
# Additional directories created during execution:
├── 📁 raw-img/                          # (User-provided) Original, unsorted dataset
├── 📁 train/                            # Training images (created by DataManipulation.ipynb)
├── 📁 val/                              # Validation images (created by DataManipulation.ipynb)
├── 📁 test/                             # Testing images (created by DataManipulation.ipynb)
├── 📁 models/                           # Saved model weights (.pth files)
└── 📁 customImg/                        # Sample images for prediction
```

---

## 🚀 Getting Started

Follow these steps to set up the project locally.

### Prerequisites
* Python 3.8+
* Pip package manager
* An environment with CUDA is recommended for GPU acceleration.

### Installation

1. **Clone the repository:**
   ```sh
   git clone https://github.com/YOUR_USERNAME/ANIMAL-IMAGE-CLASSIFICATION.git
   cd ANIMAL-IMAGE-CLASSIFICATION
   ```

2. **Create and activate a virtual environment:**
   ```sh
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install the dependencies:**
   ```sh
   pip install -r requirements.txt
   ```

### Dataset Setup
The dataset used for training is **not included** in this repository due to its size. You must download it separately from Kaggle. [https://www.kaggle.com/datasets/alessiocorrado99/animals10]
The project expects the dataset to be in a folder named `raw-img/` in the root directory, with the following structure:

```
raw-img/
├── 📁 cane/         # (Dog images)
├── 📁 cavallo/      # (Horse images)
├── 📁 elefante/     # (Elephant images)
├── 📁 farfalla/     # (Butterfly images)
├── 📁 gallina/      # (Chicken images)
├── 📁 gatto/        # (Cat images)
├── 📁 mucca/        # (Cow images)
├── 📁 pecora/       # (Sheep images)
├── 📁 ragno/        # (Spider images)
└── 📁 scoiattolo/   # (Squirrel images)
```

## 💻 Usage

The project is divided into Jupyter notebooks located in the `notebooks/` directory. For the best experience, run them in the following order:

1. **`DataManipulation.ipynb`**: Start here. This notebook loads the data from `raw-img/`, performs cleaning and exploratory data analysis, and creates the final `train/`, `val/`, and `test/` directories required by the other notebooks.

2. **`AnimalClassifierMobileNetV2.ipynb`** or **`AnimalClassifierEffNetV2FineTuned.ipynb`**: You can run either of these notebooks to train and evaluate a model. The fine-tuned EffNetV2 notebook will yield much better results.

Each notebook is self-contained and includes all steps from data loading to final evaluation.

---

## 📈 Results & Performance

The performance of the two models highlights the power of transfer learning.

| Model | Architecture | Training Method | Validation Accuracy |
| :---------------- | :------------------ | :---------------- | :-------------------: |
| **Model 1** | `MobileNetV2` | From Scratch | ~79% |
| **Model 2** | `EfficientNetV2-M` | Fine-Tuning | **~97%** |

The fine-tuned **EfficientNetV2** model demonstrates a significant improvement in accuracy, showcasing its ability to generalize from the ImageNet dataset to our specific animal classification task.

---

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
