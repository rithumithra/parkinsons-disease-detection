#  Parkinson's Disease Detection using BiLSTM, Attention & InceptionV3

A multimodal deep learning framework for Parkinson's disease detection by integrating longitudinal clinical records with DaTSCAN neuroimaging.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-red?logo=keras)
![Deep Learning](https://img.shields.io/badge/Deep-Learning-success)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab)

---

##  Overview

This project presents a multimodal deep learning framework for Parkinson's disease detection by combining longitudinal clinical records with DaTSCAN neuroimaging. Clinical sequences are modeled using a Bidirectional LSTM with an Attention mechanism, while DaTSCAN images are processed using a transfer-learned InceptionV3 network. The extracted feature representations are fused to perform binary Parkinson's disease classification.

---

##  Features

-  BiLSTM + Attention for temporal clinical modeling
-  Transfer learning using InceptionV3
-  Feature-level multimodal fusion
-  Patient-level data preprocessing
-  Leakage-free train-only preprocessing
-  Comprehensive evaluation metrics

---

##  Results

| Metric | Value |
|--------|-------:|
| Test Accuracy | **94.23%** |
| Test ROC-AUC | **97.76%** |

---

##  Tech Stack

- Python
- TensorFlow / Keras
- InceptionV3
- Bidirectional LSTM
- Attention Mechanism
- NumPy
- Pandas
- Scikit-learn
- OpenCV
- Google Colab

---

##  Repository Structure

```text
README.md
Parkinsons_Detection.ipynb
```

---

##  Future Improvements

- Improve repository structure
- Add architecture diagrams
- Include training and evaluation scripts
- Expand to multimodal Parkinson's progression prediction

---

> **Note:** The dataset is not included due to licensing restrictions.
