# Smart-Flood-Risk-Prediction-for-Kerala
Machine learning web app that predicts flood risk across Kerala districts from rainfall, river level, soil and dam release data, built with Python, Scikit-learn and Gradio.
# 🌧️ Smart Flood Risk Prediction for Kerala

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

A machine learning project that predicts **flood risk across Kerala districts** from rainfall, river level, soil, dam release and weather conditions, delivered through an interactive Gradio web app.

📌 **LinkedIn Post:** [Paste your LinkedIn post URL here](PASTE_LINKEDIN_POST_URL)

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Objectives](#-objectives)
- [Tools & Technologies](#-tools--technologies)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Key Features](#-key-features)
- [Results & Outcomes](#-results--outcomes)
- [Screenshots](#-screenshots)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📖 Project Overview

Kerala is highly vulnerable to floods because of heavy monsoon rainfall, a dense network of rivers and multiple dams. Early warning can help authorities and communities prepare and reduce damage.

This project builds a data-driven flood risk predictor. It takes district- and month-level conditions as input, compares several machine learning models, and serves the best one through a user-friendly web interface.

## 🎯 Objectives

- Analyze the factors that contribute to flood risk in Kerala
- Build and compare multiple machine learning models for flood risk prediction
- Select the best-performing model and save it for reuse
- Deploy the model in an interactive Gradio app anyone can use without coding
- Present the work clearly for technical and non-technical audiences

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| Language | Python |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Persistence | Pickle |
| Web Interface | Gradio |
| Environment | Jupyter Notebook |
| Version Control | Git & GitHub |

## 📂 Dataset

- **File:** `Kerala_Flood_Risk.csv`
- **Input features:** district, month, rainfall, river level, soil condition, dam release and weather conditions
- **Target:** flood risk
- **Source:** *(Add the dataset source, or note if it is a sample/synthetic dataset)*

## 🔄 Project Workflow

1. **Data Loading:** Imported the Kerala flood dataset into Pandas
2. **Data Cleaning:** Checked for missing values, duplicates and inconsistent entries
3. **Exploratory Data Analysis:** Studied how rainfall, river level, soil, dam release and weather relate to flood risk
4. **Preprocessing:** Encoded categorical variables, scaled features where needed and split the data into training and test sets
5. **Model Training:** Trained several machine learning models on the same data
6. **Model Evaluation:** Compared models using standard classification metrics
7. **Model Saving:** Saved the best model as a pickle file
8. **App Development:** Built a Gradio app that loads the saved model and predicts flood risk from user inputs

## ✨ Key Features

- 🌍 **District- and month-wise prediction** tailored to Kerala
- 🤖 **Multiple models compared** to pick the most reliable one
- 💾 **Pickled model** for fast reuse without retraining
- 🖥️ **Interactive Gradio web app** with simple input controls and instant results
- 📓 **Step-by-step Jupyter notebook** that is easy to follow and reproduce

## 📈 Results & Outcomes

- Best model: **[Model name]** with **[accuracy / F1-score]** on the test set
- Most influential features: **[add your top features from the notebook]**
- Delivered a working web app that turns raw environmental inputs into an easy-to-read flood risk prediction

> 💡 Replace the bracketed values with your actual results from the notebook.

## 🖼️ Screenshots

### Gradio App Interface
![Gradio App](screenshots/gradio-app.png)

### Prediction Result
![Prediction Result](screenshots/prediction-result.png)

### Model Comparison
![Model Comparison](screenshots/model-comparison.png)

### Exploratory Data Analysis
![EDA](screenshots/eda.png)

> 💡 Add your images to the `screenshots/` folder and update the file names to match.

## 📁 Repository Structure

```
smart-flood-risk-prediction-kerala/
│
├── data/
│   └── Kerala_Flood_Risk.csv
├── notebook/
│   └── Flood_Risk_Prediction.ipynb
├── model/
│   └── flood_model.pkl
├── app/
│   └── app.py
├── screenshots/
│   ├── gradio-app.png
│   ├── prediction-result.png
│   ├── model-comparison.png
│   └── eda.png
├── requirements.txt
└── README.md
```

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/sidharth-s8/smart-flood-risk-prediction-kerala.git
   cd smart-flood-risk-prediction-kerala
   ```
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Launch the app
   ```bash
   python app/app.py
   ```
4. Open the local URL shown in the terminal and enter the inputs to get a prediction

## 🔮 Future Improvements

- Integrate live rainfall and river-level data from public APIs
- Add map-based visualization of district-wise risk
- Extend the model with historical multi-year flood records
- Deploy the app online on Hugging Face Spaces

## 👤 Author

**Sidharth S**
Data Analyst | Excel • Power BI • Python • SQL

- 🔗 LinkedIn: [linkedin.com/in/sidharth-s8](https://linkedin.com/in/sidharth-s8)
- 📧 Email: sidharthkalathumpadikkal@gmail.com
- 💻 GitHub: [github.com/sidharth-s8](https://github.com/sidharth-s8)

---

⭐ If you found this project useful, consider giving the repo a star!
