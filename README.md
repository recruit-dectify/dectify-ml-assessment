# DECTIFY Machine Learning Intern Assessment

## ⏰ Submission Deadline

📅 10th June 2026 (Friday) — 11:59 PM IST

⚠️ You have until the stated deadline to complete and submit your solution.

---

## 📚 Quick Links

- [Overview](#overview)
- [Business Context](#business-context)
- [General Instructions](#general-instructions)
- [Approved Technologies](#approved-technologies)
- [Assignment](#assignment)
- [Dataset](#dataset)
- [Required Tasks](#required-tasks)
- [Evaluation Metrics](#evaluation-metrics)
- [Design Requirements](#design-requirements)
- [Deliverables](#deliverables)
- [Bonus Tasks](#bonus-tasks)
- [Evaluation Criteria](#evaluation-criteria)
- [Submission Instructions](#submission-instructions)

---

# Machine Learning Intern Technical Assessment

Build, train, evaluate, and document a computer vision system capable of detecting PPE (Personal Protective Equipment) compliance in surveillance footage.

---

## Overview

At DECTIFY, machine learning systems power critical surveillance and workplace safety applications.

This assessment evaluates your ability to:

- Understand a computer vision problem
- Train and evaluate object detection models
- Apply transfer learning effectively
- Analyze model performance
- Document engineering decisions clearly

You will build a PPE Compliance Detection System capable of identifying whether individuals are following workplace safety requirements.

---

## Business Context

In industrial environments, construction sites, manufacturing plants, warehouses, and restricted operational zones, ensuring compliance with safety protocols is essential.

Organizations rely on AI-powered surveillance systems to automatically detect safety violations and reduce manual monitoring effort.

Your task is to develop a machine learning pipeline capable of detecting:

- Face Masks
- Safety Helmets
- Safety Vests
- Other PPE categories available in the chosen dataset

### Example Use Cases

- Workplace Safety Monitoring
- Construction Site Surveillance
- Factory Compliance Systems
- Automated Incident Reporting
- Smart Industrial Operations

---

## General Instructions

- All code must be submitted via a GitHub repository link
- Repository should be public or shared with access
- Include a README.md with setup and run instructions
- You may use pretrained models and open-source tools
- Cite any major libraries, datasets, or pretrained weights used
- Do not copy code without understanding it
- Code quality and documentation matter as much as model performance

---

## Approved Technologies

You may use any modern machine learning framework.

### Frameworks

- PyTorch
- TensorFlow
- Ultralytics YOLOv8
- Detectron2

### Object Detection Models

- YOLOv8
- Faster R-CNN
- SSD
- RetinaNet

### Supporting Libraries

- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn

Transfer learning and pretrained models are encouraged.

---

## Assignment

### Assignment 01: Face Mask & PPE Compliance Detection

Build an object detection system that verifies whether individuals in surveillance footage are compliant with workplace safety requirements.

### Focus Areas

| Area | Description |
|--------|--------|
| Object Detection | Detect PPE equipment accurately |
| Transfer Learning | Fine-tune pretrained models |
| Model Evaluation | Analyze performance and failure cases |
| Model Optimization | Improve inference speed |

---

## Dataset

You may use:

- Face Mask Detection Dataset (Kaggle)
- PPE Detection Dataset
- Any equivalent public dataset

Document your chosen dataset clearly.

### Expected Classes

Examples:

- Mask
- No Mask
- Helmet
- No Helmet
- Vest
- No Vest

Depending on dataset selection.

---

## Required Tasks

### 1. Model Training

Train and fine-tune an object detection model.

Recommended:

- YOLOv8
- Faster R-CNN

You may choose another architecture if justified.

---

### 2. Performance Target

Target Metric:

**mAP@0.5**

Preferred target:

- 70%+ mAP@0.5

Important:

Candidates who deeply analyze model failures and limitations may score higher than candidates who achieve higher scores through poor methodology or data leakage.

---

### 3. Inference Demonstration

Run inference on:

- At least 10 unseen test images

OR

- One surveillance-style video

Demonstrate generalization capability.

---

### 4. Training Documentation

Document:

- Epochs
- Batch Size
- Learning Rate
- Image Resolution
- Data Augmentations
- Hardware Used

Example:

- Google Colab T4 GPU
- RTX 4060
- RTX 3080

---

### 5. Model Evaluation

Report:

- mAP@0.5
- Precision
- Recall

Also discuss:

- Failure Cases
- False Positives
- False Negatives
- Dataset Limitations

---

## Evaluation Metrics

### Precision

Percentage of predicted detections that are correct.

### Recall

Percentage of actual objects successfully detected.

### mAP@0.5

Primary evaluation metric.

### Recommended Analysis

- Confusion Matrix
- Error Analysis
- Class-wise Performance

Understanding failures is often more valuable than reporting metrics alone.

---

## Design Requirements

### Reproducibility

Another engineer should be able to reproduce your results.

### Clean Structure

Maintain:

- Organized folder structure
- Modular code
- Reusable functions

### Documentation

Explain:

- Dataset preparation
- Model selection
- Hyperparameter choices
- Evaluation methodology

---

## Deliverables

Your submission must include:

- Public GitHub Repository
- Complete Source Code
- Trained Model Weights
- README.md
- Evaluation Report

---

### Repository Contents

#### Training Script

Code used for training.

#### Inference Script

Code used for prediction.

#### Configuration Files

Any configuration used during training.

#### Requirements File

requirements.txt

or equivalent.

---

### Evaluation Artifacts

Include:

#### Metrics

- mAP@0.5
- Precision
- Recall

#### Visual Results

Provide:

- 5–10 output images
- Bounding boxes
- Predicted labels

#### Curves

Include:

- Precision-Recall Curve
- Training Loss Curve (if available)

---

### Report Requirements

Provide a short report (300–500 words) covering:

#### Dataset Strategy

- Dataset source
- Dataset split
- Preprocessing

#### Model Selection

Why the architecture was chosen.

#### Training Decisions

- Hyperparameters
- Augmentations
- Optimization strategies

#### Results

- Final metrics
- Strengths
- Weaknesses

#### Future Improvements

Potential next steps and enhancements.

---

## Bonus Tasks

Optional but encouraged:

- ONNX Export
- TensorRT Optimization
- Quantization
- Real-Time Webcam Inference
- Streamlit Demo
- Docker Deployment
- Multi-Class PPE Detection
- Model Comparison (YOLO vs Faster R-CNN)
- Hyperparameter Tuning
- Edge Device Deployment

---

## Evaluation Criteria

| Area | What We Evaluate |
|--------|--------|
| Technical Correctness | Does the solution work end-to-end? |
| Code Quality | Readability, modularity, maintainability |
| Results & Metrics | Evaluation quality and reporting |
| Problem Understanding | Engineering reasoning |
| Creativity | Additional improvements and experimentation |

---

## Submission Instructions

1. Complete the assessment.
2. Push your code to a public GitHub repository.
3. Include all required deliverables.
4. Ensure your README is complete and accurate.
5. Submit the repository link before the deadline.

### Submission Package

- GitHub Repository Link
- Trained Model Weights (if hosted separately)
- Evaluation Report

---

## Good Luck

We look forward to seeing how you think, experiment, and build.

This is your opportunity to demonstrate both machine learning expertise and engineering discipline.

**— DECTIFY Recruitment Team**
