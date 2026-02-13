<div align="center">

# 🐄 Explainable Machine Learning Framework for Detecting Lumpy Skin Disease with Environmental and Climate Factors

[![Conference](https://img.shields.io/badge/Conference-IEEE%20COMPAS%202025-blue?style=for-the-badge&logo=ieee)](https://ieeexplore.ieee.org)
[![Published](https://img.shields.io/badge/Status-Published-success?style=for-the-badge)](https://ieeexplore.ieee.org)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FCOMPAS67506.2025.11381718-blue?style=for-the-badge)](https://doi.org/10.1109/COMPAS67506.2025.11381718)

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![CatBoost](https://img.shields.io/badge/CatBoost-Best%20Model-FFCC00?style=flat)](https://catboost.ai/)
[![SHAP](https://img.shields.io/badge/SHAP-Explainable%20AI-red?style=flat)](https://github.com/slundberg/shap)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat)](LICENSE)

**🏆 98% Accuracy Achieved | 🔬 11 ML Models Compared | 🌡️ Climate-Based Detection | 🔍 Explainable AI**

</div>

---

## 📑 Table of Contents

- [📋 Overview](#-overview)
- [🎯 Key Achievements](#-key-achievements)
- [📊 Model Performance](#-model-performance)
- [🔬 Methodology](#-methodology)
- [📦 Dataset Details](#-dataset-details)
- [🛠️ Technology Stack](#️-technology-stack)
- [📁 Project Structure](#-project-structure)
- [⚙️ Installation](#️-installation)
- [🚀 Usage](#-usage)
- [📈 Results](#-results)
- [👥 Authors](#-authors)
- [📝 Citation](#-citation)
- [🔗 Links](#-links)
- [📄 License](#-license)
- [💬 Contact](#-contact)

---

## 📋 Overview

Lumpy Skin Disease (LSD) is a viral illness affecting cattle, marked by rapid transmission and significant economic losses. Management challenges and diagnosis issues make LSD a major health and financial risk for the livestock sector. However, this study presents a comprehensive comparative analysis of eleven machine learning algorithms specifically aimed at binary classification within an environmental context. The evaluated algorithms comprise traditional classifiers, ensemble techniques, and advanced boosting methods, including support vector machine, k-nearest neighbors, random forest, decision tree, CatBoost, XGBoost, AdaBoost, linear classification, as well as stacking and voting classifiers. Evaluation was based on performance metrics like accuracy, precision, recall, and F1-score, with CatBoost achieving the highest results (98% accuracy, 91% precision, 91% recall, and 91% F1-score). Typically, ensemble methods surpassed standalone models in effectiveness. An assessment of feature importance, using CatBoost and SHAP (SHapley Additive exPlanations), identified cloud cover, diurnal temperature range, and frost days as vital predictors, corroborated by historical climate data from 2010 that demonstrated notable predictive relevance. The application of interpretability tools ensured that top-performing models remained transparent and actionable. This research offers a robust, interpretable, and flexible classification framework appropriate for environmental modeling and wider machine learning applications, underscoring the value of algorithm comparison and varied feature utilization for effective predictive modeling.

### 🎓 Publication Details

- **Conference**: 2025 IEEE 2nd International Conference on Computing, Applications and Systems (COMPAS)
- **Date**: 23-24 October 2025
- **Location**: Kushtia, Bangladesh
- **Publisher**: IEEE
- **Date Added to IEEE Xplore**: 12 February 2026
- **DOI**: [10.1109/COMPAS67506.2025.11381718](https://doi.org/10.1109/COMPAS67506.2025.11381718)
- **Pages**: 1-6

---

## 🎯 Key Achievements

| Achievement | Details |
|------------|---------|
| 🏆 **Best Accuracy** | **98%** using CatBoost Classifier |
| 📊 **Best F1-Score** | **91%** with balanced precision and recall |
| 🤖 **Models Evaluated** | 11 machine learning algorithms (traditional, ensemble, and boosting) |
| 🌍 **Novel Approach** | First climate-based LSD detection using tabular environmental data |
| 🔍 **Explainability** | Integrated SHAP and LIME for model interpretability |
| 🌡️ **Key Predictors** | Cloud cover, diurnal temperature range, and frost days |
| ✅ **XAI Integration** | First LSD study with comprehensive explainable AI methods |

---

## 📊 Model Performance

### Complete Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| **CatBoost Classification** 🏆 | **0.98** | **0.91** | **0.91** | **0.91** |
| Random Forest Classification | 0.97 | 0.84 | 0.91 | 0.87 |
| Decision Tree Classification | 0.97 | 0.84 | 0.92 | 0.88 |
| GBoost Classification | 0.97 | 0.91 | 0.85 | 0.88 |
| XGBoost Classification | 0.97 | 0.85 | 0.91 | 0.88 |
| Stacking Classification | 0.97 | 0.88 | 0.89 | 0.88 |
| Voting Classification | 0.97 | 0.87 | 0.89 | 0.88 |
| KNN Classification | 0.96 | 0.83 | 0.89 | 0.86 |
| SVM Classification | 0.96 | 0.85 | 0.80 | 0.82 |
| AdaBoost Classification | 0.96 | 0.84 | 0.82 | 0.83 |
| Linear Classification | 0.95 | 0.78 | 0.77 | 0.78 |

### 📈 Key Insights

- ✅ **CatBoost** outperformed all other models with 98% accuracy
- ✅ Ensemble methods consistently outperformed standalone models
- ✅ Boosting algorithms (CatBoost, XGBoost, GBoost) showed superior performance
- ✅ Decision tree-based models achieved F1-scores above 0.87

### 🆚 Comparison with Previous Studies

| Reference | Models Used | Dataset | Accuracy | XAI |
|-----------|------------|---------|----------|-----|
| [10] | Xception, VGG19, ResNet50, MobileNetV2 | 6000 img (3 classes) | 91.82% | ❌ No |
| [11] | RF, Extra Trees, CNN, ResNet50 | 700 img (2 classes) | 96.85% | ❌ No |
| [12] | GB, KNN, DT, RF, SVM, NB, CNN | 18603 rows (tabular) | RF best | ❌ No |
| [13] | MobileRMSNET+RMSprop | 793 img (329+464) | 95% | ❌ No |
| **Our Study** 🏆 | **11 ML Models** | **Climate (tabular)** | **98% (CatBoost)** | **✅ Yes (SHAP, LIME)** |

---

## 🔬 Methodology

### 1️⃣ Data Collection & Preprocessing
- Collected historical climate data from 2010
- Features: temperature, cloud cover, diurnal temperature range, frost days, precipitation, etc.
- Data cleaning, normalization, and feature engineering
- Handled missing values and outliers

### 2️⃣ Model Development
- Implemented 11 machine learning algorithms:
  - **Traditional**: Linear Classification, KNN, SVM
  - **Tree-based**: Decision Tree, Random Forest
  - **Boosting**: AdaBoost, GBoost, XGBoost, CatBoost
  - **Ensemble**: Stacking, Voting Classifiers

### 3️⃣ Model Training & Evaluation
- Binary classification for LSD detection
- Train-test split with cross-validation
- Evaluation metrics: Accuracy, Precision, Recall, F1-Score
- Hyperparameter tuning for optimal performance

### 4️⃣ Explainability Analysis
- **SHAP (SHapley Additive exPlanations)**: Global and local feature importance
- **LIME (Local Interpretable Model-agnostic Explanations)**: Instance-level explanations
- Feature importance ranking and visualization

### 5️⃣ Validation & Interpretation
- Identified key climate predictors
- Validated findings with domain experts
- Ensured model transparency and actionability

---

## 📦 Dataset Details

| Attribute | Details |
|-----------|---------|
| **Type** | Tabular climate and environmental data |
| **Source** | Historical climate records (2010) |
| **Task** | Binary classification (LSD present/absent) |
| **Key Features** | Cloud cover, diurnal temperature range, frost days, temperature, precipitation |
| **Target Variable** | LSD occurrence (Binary: 0/1) |
| **Data Format** | CSV |

### 🌡️ Most Important Features (by SHAP)

1. **Cloud Cover** - Strong correlation with disease transmission
2. **Diurnal Temperature Range** - Temperature variation affects viral activity
3. **Frost Days** - Environmental stress factor for cattle

---

## 🛠️ Technology Stack

### Programming & Core Libraries
- ![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat&logo=python&logoColor=white) **Python 3.8+**
- ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white) **Jupyter Notebook**

### Machine Learning Frameworks
- ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?style=flat&logo=scikit-learn&logoColor=white) **Scikit-learn** - Traditional ML models
- ![CatBoost](https://img.shields.io/badge/CatBoost-Latest-FFCC00?style=flat) **CatBoost** - Best performing model
- ![XGBoost](https://img.shields.io/badge/XGBoost-Latest-00758F?style=flat) **XGBoost** - Gradient boosting
- **AdaBoost, GBoost** - Ensemble methods

### Explainability & Visualization
- ![SHAP](https://img.shields.io/badge/SHAP-Latest-red?style=flat) **SHAP** - Model interpretability
- **LIME** - Local explanations
- ![Matplotlib](https://img.shields.io/badge/Matplotlib-Latest-11557c?style=flat) **Matplotlib** - Visualization
- ![Seaborn](https://img.shields.io/badge/Seaborn-Latest-3776AB?style=flat) **Seaborn** - Statistical plots

### Data Processing
- ![Pandas](https://img.shields.io/badge/Pandas-Latest-150458?style=flat&logo=pandas&logoColor=white) **Pandas** - Data manipulation
- ![NumPy](https://img.shields.io/badge/NumPy-Latest-013243?style=flat&logo=numpy&logoColor=white) **NumPy** - Numerical computing

### Domain
- 🐄 **Animal Health & Veterinary Science**
- 🌍 **Climate & Environmental Modeling**
- 🤖 **Machine Learning & Explainable AI**

---

## 📁 Project Structure

```
Lumpy-Skin-Disease-Detection/
│
├── Code/
│   └── Lumpyskin.ipynb          # Main Jupyter notebook with all ML models
│
├── Data/
│   └── Lumpy skin disease data.csv  # Climate and environmental dataset
│
├── Paper/
│   └── Explainable_Machine_Learning_Framework_for_Detecting_Lumpy_Skin_Disease.pdf
│
└── README.md                     # This file
```

---

## ⚙️ Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Jupyter Notebook

### Step 1: Clone the Repository
```bash
git clone https://github.com/uzzal2200/lumpy-skin-disease-detection.git
cd lumpy-skin-disease-detection
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install pandas numpy scikit-learn catboost xgboost matplotlib seaborn shap lime jupyter
```

Or use a requirements file:
```bash
pip install -r requirements.txt
```

### requirements.txt
```txt
pandas>=1.5.0
numpy>=1.23.0
scikit-learn>=1.3.0
catboost>=1.2
xgboost>=1.7.0
matplotlib>=3.6.0
seaborn>=0.12.0
shap>=0.42.0
lime>=0.2.0
jupyter>=1.0.0
```

---

## 🚀 Usage

### Quick Start

1. **Launch Jupyter Notebook**
```bash
jupyter notebook
```

2. **Open the Main Notebook**
   - Navigate to `Code/Lumpyskin.ipynb`
   - Run all cells sequentially

### Example: Running CatBoost Model

```python
import pandas as pd
from catboost import CatBoostClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score

# Load dataset
data = pd.read_csv('Data/Lumpy skin disease data.csv')

# Prepare features and target
X = data.drop('target', axis=1)  # Replace 'target' with actual column name
y = data['target']

# Split data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Initialize and train CatBoost
model = CatBoostClassifier(iterations=1000, learning_rate=0.1, depth=6, verbose=False)
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate
print(f"Accuracy: {accuracy_score(y_test, y_pred):.2f}")
print(f"Precision: {precision_score(y_test, y_pred):.2f}")
print(f"Recall: {recall_score(y_test, y_pred):.2f}")
print(f"F1-Score: {f1_score(y_test, y_pred):.2f}")
```

### Example: SHAP Explainability

```python
import shap

# Create SHAP explainer
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)

# Visualize feature importance
shap.summary_plot(shap_values, X_test, plot_type="bar")

# Individual prediction explanation
shap.force_plot(explainer.expected_value, shap_values[0], X_test.iloc[0])
```

---

## 📈 Results

### 🏆 Key Findings

1. **CatBoost Supremacy**: Achieved 98% accuracy, outperforming 10 other models
2. **Ensemble Power**: Ensemble methods consistently outperformed standalone models
3. **Climate Correlation**: Strong relationship between specific climate factors and LSD occurrence
4. **Explainable Predictions**: SHAP and LIME provided actionable insights for veterinary decisions

### 🌟 Novel Contributions

- ✅ First study to use climate/environmental data for LSD detection
- ✅ Comprehensive comparison of 11 ML algorithms
- ✅ Integration of explainable AI (SHAP, LIME)
- ✅ Identification of key environmental predictors
- ✅ Robust and interpretable classification framework

### 🌍 Real-World Impact

- Early warning system for LSD outbreaks based on climate patterns
- Cost-effective monitoring without requiring image data
- Actionable insights for farmers and veterinarians
- Scalable to different geographical regions

---

## 👥 Authors

<table>
  <tr>
    <td align="center">
      <img src="https://img.shields.io/badge/Primary-Researcher-blue?style=for-the-badge" alt="Primary Researcher"/>
      <br/>
      <b>M. R. Hossen</b>
      <br/>
      <i>Department of Computer Science</i>
    </td>
    <td align="center">
      <img src="https://img.shields.io/badge/Primary-Researcher-blue?style=for-the-badge" alt="Co-Researcher"/>
      <br/>
      <b>M. U. Mia</b>
      <br/>
      <i>Department of Computer Science</i>
      <br/>
      <a href="mailto:uzzal.220605@s.pust.ac.bd">📧 Email</a> | 
      <a href="https://www.linkedin.com/in/md-uzzal-mia-87a3032a1">💼 LinkedIn</a> | 
      <a href="https://github.com/uzzal2200">🐙 GitHub</a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://img.shields.io/badge/Co-Researcher-green?style=for-the-badge" alt="Co-Researcher"/>
      <br/>
      <b>M. N. Bhuiyan</b>
      <br/>
      <i>Department of Computer Science</i>
    </td>
    <td align="center">
      <img src="https://img.shields.io/badge/Co-Researcher-green?style=for-the-badge" alt="Co-Researcher"/>
      <br/>
      <b>M. K. Saha</b>
      <br/>
      <i>Department of Computer Science</i>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://img.shields.io/badge/Co-Researcher-green?style=for-the-badge" alt="Co-Researcher"/>
      <br/>
      <b>R. Islam</b>
      <br/>
      <i>Department of Computer Science</i>
    </td>
    <td align="center">
      <img src="https://img.shields.io/badge/Supervisor-orange?style=for-the-badge" alt="Supervisor"/>
      <br/>
      <b>M. S. Hosain</b>
      <br/>
      <i>Department of Computer Science</i>
    </td>
  </tr>
</table>

**Institution**: Pabna University of Science and Technology, Bangladesh

---

## 📝 Citation

### IEEE Format

```bibtex
@INPROCEEDINGS{11381718,
  author={Hossen, M. R. and Mia, M. U. and Bhuiyan, M. N. and Saha, M. K. and Islam, R. and Hosain, M. S.},
  booktitle={2025 IEEE 2nd International Conference on Computing, Applications and Systems (COMPAS)}, 
  title={Explainable Machine Learning Framework for Detecting Lumpy Skin Disease with Environmental and Climate Factors}, 
  year={2025},
  pages={1-6},
  doi={10.1109/COMPAS67506.2025.11381718},
  location={Kushtia, Bangladesh},
  publisher={IEEE}
}
```

### Plain Text

M. R. Hossen, M. U. Mia, M. N. Bhuiyan, M. K. Saha, R. Islam and M. S. Hosain, "Explainable Machine Learning Framework for Detecting Lumpy Skin Disease with Environmental and Climate Factors," *2025 IEEE 2nd International Conference on Computing, Applications and Systems (COMPAS)*, Kushtia, Bangladesh, 2025, pp. 1-6, doi: 10.1109/COMPAS67506.2025.11381718.

---

## 🔗 Links

<div align="center">

[![IEEE Xplore](https://img.shields.io/badge/IEEE_Xplore-Read_Paper-00629B?style=for-the-badge&logo=ieee&logoColor=white)](https://doi.org/10.1109/COMPAS67506.2025.11381718)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FCOMPAS67506.2025.11381718-blue?style=for-the-badge)](https://doi.org/10.1109/COMPAS67506.2025.11381718)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-Follow-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Md-Mia-143/research)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=for-the-badge&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?hl=en&user=YsXbn0QAAAAJ)

</div>

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 💬 Contact

<div align="center">

### 📬 Get in Touch

For questions, collaborations, or research inquiries:

📧 **Email**: [uzzal.220605@s.pust.ac.bd](mailto:uzzal.220605@s.pust.ac.bd)  
🔗 **LinkedIn**: [Md Uzzal Mia](https://www.linkedin.com/in/md-uzzal-mia-87a3032a1/)  
🐙 **GitHub**: [@uzzal2200](https://github.com/uzzal2200)  
🏛️ **Institution**: Pabna University of Science and Technology

</div>

---

<div align="center">

### 🌟 If you find this research helpful, please consider citing our work! 🌟

[![IEEE](https://img.shields.io/badge/Published_in-IEEE_COMPAS_2025-00629B?style=for-the-badge&logo=ieee)](https://doi.org/10.1109/COMPAS67506.2025.11381718)

**Keywords**: Machine Learning • Binary Classification • CatBoost • Ensemble Methods • Explainable AI • Lumpy Skin Disease • Climate Modeling • SHAP • LIME • Environmental Factors

---

Made with ❤️ by the Research Team | © 2025 All Rights Reserved

[![Star this repo](https://img.shields.io/github/stars/uzzal2200/lumpy-skin-disease-detection?style=social)](https://github.com/uzzal2200/lumpy-skin-disease-detection)
[![Follow on GitHub](https://img.shields.io/github/followers/uzzal2200?style=social)](https://github.com/uzzal2200)

</div>
