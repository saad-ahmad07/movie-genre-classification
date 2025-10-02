# Movie Genre Classification (Image Part)

<hr>

## Overview

This project classifies movie genres based on images using various deep learning models, including **ResNet-101**, **ResNet-50**, **EfficientNet-B0**, and **Vision Transformer (ViT)**. The dataset consists of movie posters, and preprocessing pipelines are designed to address class imbalance and improve model generalization.

<hr>

## Preprocessing Pipelines

### **ResNet-101**
- **Dataset Filtering:** Retains the top 13 most frequent movie genres.  
- **Class Balancing:** Undersampling each class to a max of 15,000 samples to mitigate imbalance.  
- **Image Transformation:** Convert to RGB, resize to 224x224 pixels, normalize with ImageNet statistics, and convert to tensors.  
- **Loss Function:** Label-smoothing cross-entropy loss with class weights to handle class imbalance.

### **ResNet-50**
- **Dataset Filtering:** Similar to ResNet-101, filtering top 13 genres and undersampling each class.  
- **Image Transformation:** Same image preprocessing as ResNet-101.  
- **Loss Function:** Label-smoothing without class weights, addressing imbalance with a simpler setup.

### **EfficientNet-B0**
- **Dataset Filtering:** Top 13 genres with undersampling to 15,000 samples per class.  
- **Image Augmentation:** Includes random resized cropping, horizontal flipping, color jittering, and random rotation.  
- **Normalization:** Images normalized using ImageNet statistics for better convergence.  
- **Loss Function:** Weighted cross-entropy loss, with weights based on class frequencies.

### **ViT (Vision Transformer)**
- **Image Augmentation:** Random resized cropping (224x224), horizontal flipping, color jitter, and affine transformations.  
- **Normalization:** Images normalized with ImageNet statistics.  
- **Generalization:** Augmentations help ViT learn robust representations.

<hr>

## Model Training

- **Input:** Images of movie posters, resized and transformed for each model.  
- **Output:** Movie genre predictions, enhanced by class balancing and augmentations for better generalization.

<hr>

## Tech Stack

- **Deep Learning Framework:** PyTorch  
- **Model Architectures:** ResNet-101, ResNet-50, EfficientNet-B0, Vision Transformer (ViT)  
- **Data Augmentation:** Hugging Face datasets, OpenCV  
- **Loss Functions:** Label-smoothing, weighted cross-entropy  
