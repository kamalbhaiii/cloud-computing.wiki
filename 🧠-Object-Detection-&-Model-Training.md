This section describes the full workflow for obtaining images, annotating them, training an object detection model using Roboflow, and preparing it for deployment on the Raspberry Pi sensor node.

## 1. Species Selection

Identify at least three target animal species for monitoring. Examples include:

- 🐈 Cats
- 🐕 Dogs
- 🐦 Birds
- 🦔 Hedgehogs
- 🐁 Mice
- 🐀 Rats

Ensure the selected classes are distinct in visual features and relevant to your target habitat.


## 2. Data Collection (Kaggle & Pexels)

Instead of collecting data with hardware, use high-quality public image datasets.

### 📦 Sources:

- 🧠 Kaggle Datasets  
  - Visit https://www.kaggle.com/datasets and search for species-specific datasets (e.g., “cat and dog dataset”, “bird detection”)
  - Download relevant image datasets as .zip files

- 📸 Pexels API / Website  
  - Visit https://www.pexels.com/search/cat/ (replace “cat” with your species)
  - You can use the Pexels API to download copyright-free, labeled images:
    - https://www.pexels.com/api/

Organize the collected data into directories by class:

📁 dataset/  
├── cat/  
├── dog/  
└── bird/

> Note: Ensure all images are clear, high-resolution, and representative of real-world conditions.

## 3. Image Annotation

Upload your images to Roboflow for annotation:

- Sign up at https://roboflow.com/
- Create a new project as Object Detection
- Upload images class-wise or batch-wise
- Manually label each species using bounding boxes
- Maintain consistency in class naming (e.g., lowercase: "cat", "dog")



## 4. Dataset Organization

Use Roboflow to split the dataset:

- 70% Training Set
- 20% Validation Set
- 10% Test Set

Roboflow handles augmentation and labeling format conversions automatically.

## 5. Model Training (Using Roboflow)

Choose a suitable model architecture (e.g., YOLOv8) in Roboflow.

Training includes:

- Data preprocessing and augmentation
- Iterative learning with validation feedback
- Metric monitoring (mAP, Precision, Recall)

No local GPU required — training is cloud-hosted.



## 6. Model Export

After training, export the model using Roboflow:

- Format: YOLOv8 PyTorch (for CPU inference)
- Optional: RoboFlow Lite for Edge TPU (Coral USB Accelerator)

Roboflow provides:
- Weight file (.pt or .tflite)
- Inference script
- Class names and label map


## 7. Model Testing (Local Inference)

Install the Roboflow SDK:

```bash
pip install roboflow
