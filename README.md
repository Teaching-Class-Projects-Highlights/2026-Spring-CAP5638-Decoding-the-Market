# 2026-Spring-CAP5638-Decoding-The-Market

**Author:** Shuoqiu Li  
**Email:** sl24cs@fsu.edu  
**Institution:** Department of Computer Science, Florida State University  
**Course:** CAP5638 - Pattern Recognition

[![Course Award Target](https://img.shields.io/badge/CAP5638-Excellence_in_Innovation-gold.svg)](#)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

---

## 🌟 Project Overview
This project proposes a **Cascaded Multimodal Fusion (CMF)** framework to predict the directional trend of Apple Inc. (AAPL) stock. By integrating historical numerical price sequences with unstructured financial news headlines, we address the limitations of uni-modal time-series analysis. 

We systematically evaluate LLMs (FinBERT, Llama-3 based FinGPT) under Day-level and Instance-level alignment policies. Crucially, we identify the **"MSE Gravity Trap"** (Moving Average Trap) in regression models and demonstrate how shifting to Binary Classification significantly improves directional accuracy and strategy resilience.

---

## 📂 Repository Structure
*Note: To comply with the 30 MB repository size limit, data and model weights are not hosted in this repository.*

```text
├── CAP5638_proj.ipynb         # Main Jupyter Notebook containing all code, training, and evaluation
├── ProjectFinal.pptx          # Final presentation slides
├── CAP5638_projReport.pdf     # Final ACM formatted project report
└── README.md                  # This documentation
```

---

## ⚙️ Setup and Installation

**Clone the repository:**
```bash
git clone [https://github.com/Teaching-Class-Projects-Highlights/2026-Spring-CAP5638-Decoding-the-Market.git](https://github.com/Teaching-Class-Projects-Highlights/2026-Spring-CAP5638-Decoding-the-Market.git)
cd 2026-Spring-CAP5638-Decoding-The-Market
```

**Launch Jupyter Notebook or JupyterLab:**
   ```bash
   jupyter notebook
   ```

**Run First Block to install requirements, then restart kernel to apply.**

---

## 📦 Data & Models Policy

⚠️ **Data and Model Weights are NOT hosted in this repository.**

- **Dataset:** The historical AAPL prices and financial news datasets are hosted on Kaggle. The Jupyter Notebook uses the `kaggle` Python API to automatically download and extract the data during runtime. Ensure your `kaggle.json` API token is configured on your machine.
- **Models:** The NLP models (FinBERT and FinGPT) are hosted on Hugging Face. The notebook utilizes the `transformers` library to seamlessly download the necessary pre-trained weights directly into cache.

---

The notebook is structurally divided into:
- **Environment Setup & Data Fetching (via Kaggle)**
- **Data Preprocessing & Alignment (Day-level & Instance-level)**
- **Baseline Training (LSTM & RF)**
- **Multimodal Training (FinBERT & FinGPT via Hugging Face)**
- **Evaluation & Backtesting Visualization**

---
*Created for CAP5638 Spring 2026. For any questions, please contact Shuoqiu Li.*