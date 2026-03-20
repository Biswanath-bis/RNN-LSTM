# 🧠 IMDB Sentiment Analysis using RNN (PyTorch)

## 📌 Overview
This project performs **Sentiment Analysis** on movie reviews using an **RNN (Recurrent Neural Network)** built with PyTorch. The model classifies reviews as **positive (1)** or **negative (0)** and achieves **~85.15% accuracy**.

## 📂 Dataset
- IMDB Dataset (50,000 reviews)
- Features: review (text), sentiment (positive/negative)
- After preprocessing: 49,582 records

## ⚙️ Tech Stack
- Python  
- Pandas  
- NLTK  
- Scikit-learn  
- PyTorch  

## 🔄 Preprocessing Steps
- Converted text to lowercase  
- Removed URLs  
- Removed punctuations  
- Removed HTML tags  
- Removed stopwords using NLTK  
- Applied stemming (PorterStemmer)  
- Encoded labels (positive → 1, negative → 0)  
- TF-IDF vectorization (max_features = 5000)  

## 📊 Data Split
- Train: 39,665 samples  
- Test: 9,917 samples  

## 🏗️ Model Architecture
- RNN Layer (input_size → hidden_size=128)  
- Fully Connected Layer (128 → 1)  
- Sigmoid Activation (for probability output)  

## 🚀 Training
- Loss: BCELoss  
- Optimizer: Adam  
- Batch Size: 64  
- Epochs: 10  

## 📉 Training Loss
Epoch 1: 0.149  
Epoch 2: 0.155  
Epoch 3: 0.264  
Epoch 4: 0.269  
Epoch 5: 0.355  
Epoch 6: 0.136  
Epoch 7: 0.133  
Epoch 8: 0.130  
Epoch 9: 0.330  
Epoch 10: 0.318  

## 📊 Results
- Test Accuracy: **85.15%**

