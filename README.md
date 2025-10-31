# Brain Tumor Detection using YOLOv9

This repository contains an implementation of **brain tumor detection** using the **YOLOv9 (You Only Look Once, version 9)** deep learning architecture. The project aims to detect and localize brain tumors in MRI images, leveraging YOLOv9’s real-time object detection capabilities for medical imaging research.

---

## 🧠 Overview

Brain tumor detection is a critical task in medical image analysis. Traditional diagnostic methods are time-consuming and require expert interpretation. With the power of deep learning, particularly **YOLOv9**, this project provides an efficient way to:
- Automatically identify and localize tumors in MRI images.
- Support early diagnosis and assist radiologists.
- Demonstrate the feasibility of deploying lightweight deep learning models in medical imaging research.

---

## 📊 Dataset

- **Source**: [Kaggle Brain MRI Dataset](https://www.kaggle.com/datasets/davidbroberts/brain-tumor-object-detection-datasets)
- **Description**: The dataset contains MRI images categorized into two classes:
  - `yes`: Images containing a brain tumor.
  - `no`: Images without a tumor.
- The dataset is preprocessed to ensure compatibility with YOLOv9 format.

---

## ⚙️ Environment Setup

To run the notebook locally, install the required dependencies.

```bash
# Clone the repository
git clone https://github.com/<your-username>/brain-tumor-detection-using-yolov9.git
cd brain-tumor-detection-using-yolov9

# Create a virtual environment (optional but recommended)
python -m venv yolov9-env
source yolov9-env/bin/activate  # For Windows: yolov9-env\Scripts\activate

# Install dependencies
pip install torch torchvision torchaudio
pip install ultralytics opencv-python matplotlib numpy pandas

