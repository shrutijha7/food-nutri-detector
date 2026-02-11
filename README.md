# food-nutri-detector


Food Nutri Detector is a Deep Learning-based computer vision system that identifies Indian food items from images and estimates their nutritional values.

The project integrates PyTorch, Computer Vision, and Machine Learning techniques to build a predictive model capable of classifying food images and mapping them to corresponding nutritional information.

This project demonstrates practical implementation of:

Image Classification using Transfer Learning

Data Preprocessing & Feature Engineering

Model Training & Evaluation

Nutrition Data Mapping

Basic Deployment using Gradio

🎯 Objective

The goal of this project is to:

Detect Indian food items from uploaded images

Predict the food category using a trained CNN model

Display estimated nutritional values (Calories, Protein, Carbohydrates, Fats, etc.)

Provide a foundation for AI-powered dietary tracking systems

🧠 Technologies Used

Python

PyTorch

Torchvision

NumPy

Pandas

Matplotlib

Scikit-learn

Gradio (for deployment interface)

🏗️ Project Structure
food-nutri-detector/
│
├── food_nutri_detector.ipynb      # Model training notebook
├── deployement.ipynb              # Gradio deployment notebook
├── nutrition_template.csv         # Nutrition mapping dataset
├── model.pth                      # Saved trained model (if included)
├── requirements.txt               # Project dependencies
└── README.md                      # Project documentation

🔄 Project Workflow
1️⃣ Data Collection

Indian food dataset loaded from HuggingFace

Nutrition values mapped using nutrition_template.csv

2️⃣ Data Preprocessing

Image resizing and normalization

Label encoding

Dataset splitting (Train/Test)

DataLoader creation

3️⃣ Model Training

Transfer Learning using a pretrained CNN (e.g., ResNet)

Loss Function: CrossEntropyLoss

Optimizer: Adam

Performance Evaluation on test dataset

4️⃣ Model Evaluation

Accuracy measurement

Confusion Matrix

Loss vs Epoch analysis

5️⃣ Deployment

Gradio interface for image upload

Real-time prediction and nutrition display

📊 Model Architecture

The model uses Transfer Learning with a pretrained convolutional neural network (ResNet-based architecture).

Key components:

Convolutional layers for feature extraction

Fully connected layer for classification

Softmax activation for probability output
