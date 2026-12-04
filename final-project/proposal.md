# CSC173 Deep Computer Vision Project Proposal
**Student:** Sheldon Ed T. Enario, 2023-1838  
**Date:** December 4, 2026

## 1. Project Title
AI-Generated Image Detection Using Deep Learning

## 2. Problem Statement
The increasing availability of generative artificial intelligence tools makes it easier to create realistic images that may be difficult to distinguish from genuine photographs. This creates a computer vision challenge because users may not easily recognize whether an image is real or AI-generated. This project will develop a deep learning model that classifies uploaded images into two categories: REAL and AI-GENERATED. The project will also demonstrate the model through a simple web application where users can test images.

## 3. Objectives
- Develop and train a Convolutional Neural Network (CNN) to classify images as REAL or AI-GENERATED.
- Implement a complete training pipeline, including dataset preparation, preprocessing, model training, validation, and evaluation.
- Evaluate the model using accuracy, precision, recall, F1-score, and a confusion matrix.
- Integrate the trained model into a Streamlit application that allows users to upload images and view predictions.
- Conduct separate exploratory tests using personal images that are not included in the official training or test datasets.

## 4. Dataset Plan
- **Source:** CIFAKE – Real and AI-Generated Synthetic Images  
  Hugging Face: https://huggingface.co/datasets/dragonintelligence/CIFAKE-image-dataset  
  Kaggle: https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images
- **Expected size:** 120,000 images (60,000 REAL and 60,000 AI-GENERATED/FAKE).
- **Classes:** REAL; AI-GENERATED (FAKE).
- **Acquisition:** Download the publicly available CIFAKE dataset from Hugging Face or Kaggle. Use its designated training and testing partitions, keeping the official test set separate from model training. Personal images will be reserved for additional demonstration and exploratory testing.

## 5. Technical Approach
- **Architecture sketch:**

 ```text
  CIFAKE Dataset
        |
        v
  Image Preprocessing
        |
        v
  CNN Model
        |
        v
  Training and Validation
        |
        v
  Official Test Evaluation
        |
        v
  Save Trained Model
        |
        v
  Streamlit Application
        |
        v
  REAL / AI-GENERATED
  ```


- **Model:** A custom Convolutional Neural Network (CNN) suitable for image classification. The model will be trained and adjusted based on validation results.
- **Framework:** Python with PyTorch and Torchvision. Scikit-learn will be used for evaluation metrics, and Streamlit will be used for the web application.
- **Hardware:** Google Colab for dataset preparation, model training, and evaluation; a local computer or supported hosting environment for running the Streamlit application.

## 6. Expected Challenges & Mitigations
- **Challenge:** CIFAKE images are low-resolution (32 × 32 pixels) and may not represent all real-world photographs or images produced by newer AI generators.  
  **Solution:** Clearly define the project's scope and acknowledge this limitation. Test additional personal images separately and report those results as exploratory rather than as the main evaluation.
- **Challenge:** The model may overfit to patterns specific to the training dataset.  
  **Solution:** Use a separate validation set, monitor training and validation performance, and apply suitable data augmentation to training images when appropriate.
- **Challenge:** The model may incorrectly classify images that differ from the dataset.  
  **Solution:** Display predictions as model estimates rather than proof of authenticity, and explain that the system may make mistakes.
- **Challenge:** The trained model and application may use different image preprocessing steps.  
  **Solution:** Reuse the same preprocessing procedure during evaluation and Streamlit inference.
