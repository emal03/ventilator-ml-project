# Ventilator ML Project

This repository contains an experimental end-to-end machine learning pipeline to predict **in-hospital mortality** for mechanically ventilated patients using a small, structured ICU dataset.

The project is built and tested in **Google Colab** with data stored on **Google Drive**, then version-controlled via this GitHub repo.

---

## 🎯 Goal

Use routinely collected ICU data from ventilated patients to:

- Bring together **clinical diagnosis**, **vital signs**, **lab indicators**, and **mechanical ventilation parameters**
- Explore data patterns and basic feature engineering
- Train and evaluate **classification models** to predict `in-hospital death` (`death_label`: 0 = survived, 1 = died)

This is a **research / learning project**, not a clinical decision tool.

---

## 📂 Dataset Overview

All data files are stored as Excel sheets in the root of the repo:

- `Patient Demographic Information Table.xlsx`  
- `Clinical Diagnosis and Text Data Table.xlsx`  
- `Vital Signs and Blood Gas Analysis Table.xlsx`  
- `Laboratory Indicators Table.xlsx`  
- `Mechanical Ventilation.xlsx`  
- `P01Waveform.xlsx` … `P07Waveform.xlsx`  

Key points:

- Each patient has a unique **Patient ID** (e.g. `P01`, `P02`, …)  
- Static outcome label:  
  - `In-hospital death` / `death_label` (0/1)  
- Tables cover:
  - Demographics  
  - Clinical / diagnostic text fields  
  - Vital signs and blood gas results  
  - Lab indicators  
  - Ventilator settings and parameters  
  - Optional waveform–level information per patient (`P0XWaveform.xlsx`)

The dataset is **very small**, so this project is mainly about **pipeline design and experimentation**, not high-performance modeling.

---

## 🧠 Project Contents

- `code.ipynb`  
  Main Colab notebook that:
  - Mounts Google Drive and loads the Excel tables  
  - Merges patient-level data into a single analysis table  
  - Performs basic EDA and preprocessing  
  - Builds and evaluates ML models for mortality prediction  
  - Logs intermediate outputs for debugging and understanding the data

- Excel files  
  Raw / structured data used by the notebook.

---

## ⚙️ ML Pipeline (High Level)

Inside `code.ipynb`, the typical workflow is:

1. **Data loading & merging**
   - Read all Excel sheets with `pandas`
   - Join tables on `Patient ID`
2. **Preprocessing**
   - Handle missing values  
   - Encode categorical variables  
   - Scale / normalize numerical features (if needed)
3. **Train/test split**
   - Separate features and labels (`death_label`)
4. **Modeling**
   - Train baseline classification models (e.g. tree-based models / other classic ML classifiers)  
   - Compare metrics such as accuracy, precision, recall, F1, ROC-AUC
5. **Evaluation & interpretation**
   - Inspect misclassifications and feature importance (where applicable)
   - Discuss limitations due to tiny sample size

---

## 🚀 How to Run

You can run the notebook either in **Google Colab** or locally.

### Option 1: Google Colab

1. Open `code.ipynb` in Colab  
2. Make sure your data files are available (either by:
   - Cloning the repo into your Drive, or
   - Updating the data path in the notebook)
3. Run all cells step by step

### Option 2: Local (Jupyter)

1. Clone the repo:

   ```bash
   git clone https://github.com/emal03/ventilator-ml-project.git
   cd ventilator-ml-project

Create a virtual environment and install dependencies (example):

```bash
!pip install -r requirements.txt


If you don’t have requirements.txt yet, install the basics:
```bash
pandas, numpy, scikit-learn, matplotlib, seaborn, openpyxl.

Launch Jupyter and open code.ipynb.

### Option :🔍 Limitations

Extremely small sample size → results are not generalizable

No external validation or cross-site data

Intended for learning, prototyping and portfolio showcasing, not for use in real-world clinical settings
