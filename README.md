# CSCI1851_Final_Project
Team members: Jonathan Xu, Ronit Das, Marygrace Trousdell

-- Kaggle:
https://www.kaggle.com/competitions/csci-1851-final-project

-- Requirements:
Python=3.11
pip install -r requirements.txt

-- About:
Our model uses intermediate fusion to combine dermoscopic image data and structured clinical features. Images are flattened, normalized, and compressed to 100 components via PCA. The 3 clinical features are independently scaled. Both representations are then concatenated into a single feature vector before being passed to an XGBoost classifier. ADASYN oversampling is applied during training to address class imbalance across the 7 lesion categories.

-- Run:
Download dataset and locate it at data/csci-1851-final-project/
Run model.ipynb top to bottom.