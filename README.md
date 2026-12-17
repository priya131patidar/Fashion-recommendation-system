<h1 align="center">👗 Fashion Recommendation System 🤖</h1>

<p align="center">
  <i>AI-powered fashion recommender using deep learning and visual similarity.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20With-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Deep%20Learning-ResNet50-FF6F61?style=for-the-badge" />
  <img src="https://img.shields.io/badge/UI-Streamlit%20%2F%20Flask-FF4B4B?style=for-the-badge" />
</p>

---

## 🚀 Overview

**Fashion Recommendation System** is a deep learning-based web app that suggests visually similar fashion items using **ResNet50** for feature extraction. It compares image embeddings using **cosine similarity** or **FAISS** for fast and accurate recommendations.

> Upload a clothing image → Get 5 visually similar suggestions 💡

---

## ✨ Features

- 🧠 **ResNet50** (pretrained on ImageNet) for feature extraction
- 📸 Upload an image and get similar fashion items
- 🔍 Cosine similarity / FAISS for fast image matching
- 🌐 Web UI using **Streamlit** (or Flask)
- 🧩 Plug-and-play with custom datasets

---

## 🖼️ Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/1f59262f-c8a3-4665-acc1-57fe298ba112" width="400"/>
  &nbsp;
  <img src="https://github.com/user-attachments/assets/dd95da2c-7ab0-48b5-bcfc-cc2ec06f75df" width="400"/>
</p>

---

## 🧠 Tech Stack

| Technology       | Purpose                                      |
|------------------|----------------------------------------------|
| **Python**       | Core programming language                    |
| **TensorFlow / Keras** | Deep learning & ResNet50 model             |
| **Streamlit / Flask** | Frontend for user interaction             |
| **scikit-learn** | Cosine similarity, model utils               |
| **NumPy & Pandas** | Data handling and preprocessing             |

---

## 📦 Dataset

Dataset used: [Kaggle - Fashion Dataset](https://www.kaggle.com/paramaggarwal/datasets)  
You can replace it with your own fashion image dataset easily.

---

## 🧩 How It Works

1. **Image Feature Extraction**  
   → Input image is passed through **ResNet50** (excluding top layers) to generate a **2048-dim feature vector**.

2. **Similarity Matching**  
   → The feature vector is compared against stored vectors using **cosine similarity** or **FAISS**.

3. **Recommendations**  
   → Top 5 similar clothing items are retrieved based on similarity scores.

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/Anvesha137/fashion_recommendation.git
cd fashion_recommendation

# (Optional) Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the app (Streamlit example)
streamlit run app.py
