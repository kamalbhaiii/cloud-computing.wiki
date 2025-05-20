The software stack is designed to provide a robust, scalable, and efficient wildlife monitoring solution, leveraging modern frameworks, machine learning libraries, and containerized deployment on Raspberry Pi devices.

1. Operating Systems
Raspberry Pi OS (64-bit)

Lightweight Debian-based OS optimized for Raspberry Pi hardware.

Used for sensor nodes and Kubernetes cluster nodes.

Ubuntu Server (Optional)

Alternative OS for Raspberry Pi cluster nodes if preferred for Kubernetes.

2. Edge Computing & Object Detection
TensorFlow / TensorFlow Lite

For training and running lightweight object detection models optimized for edge devices.

YOLO (You Only Look Once)

Real-time object detection framework for detecting animals in images/videos.

Versions: YOLOv4 or YOLOv5 adapted for Raspberry Pi and Coral USB Accelerator.

Google Coral USB Accelerator

Supports TensorFlow Lite models optimized for Edge TPU to accelerate inference.

OpenCV

Image processing library for camera input handling and pre/post-processing.

3. Backend
Python (Flask or FastAPI)

REST API development for sensor node data ingestion and management.

MQTT Broker (Eclipse Mosquitto)

Lightweight publish-subscribe messaging protocol for communication between nodes and backend.

MinIO / Ceph

Distributed object storage service compatible with S3 API to store images, logs, and data.

Docker

Containerization of backend services for easy deployment on Kubernetes.

K3s

Lightweight Kubernetes distribution for orchestration on Raspberry Pi cluster.

4. Frontend
React.js or Vue.js

Modern JavaScript frameworks for building a responsive web UI.

Features include event logs, image galleries, and interactive maps.

Leaflet.js / Mapbox

For rendering maps showing detected wildlife events geographically.

Docker

Containerization for frontend deployment on Kubernetes.

5. Notifications & Integration
Telegram Bot API

For sending real-time notifications to users when animals are detected.

6. Development Tools
Git & GitHub

Version control and collaborative code management.

Visual Studio Code

Recommended IDE with extensions for Python, Docker, and Kubernetes.