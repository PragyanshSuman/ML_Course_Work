# ML Housing Analysis - Course Work

Complete machine learning implementation for housing price prediction and classification.

## 🏠 Project Overview
This project implements four key machine learning tasks:
1. **Data Import & Exploration** - Load, view, and explore housing dataset
2. **Statistical Summary** - Comprehensive data analysis and visualization
3. **Linear Regression** - Multiple regression models (Linear, Ridge, Lasso)
4. **Classification Models** - Bayesian Logistic Regression and SVM

## 📊 Dataset
- **Source**: Housing Prices Dataset (Kaggle-style)
- **Features**: 79+ housing characteristics
- **Target**: Sale prices (regression) and price categories (classification)
- **Size**: 1000+ samples

## 🚀 Quick Start

### Installation
```bash
# Clone the repository
git clone https://github.com/PragyanshSuman/ML_Course_Work.git
cd ML_Course_Work

# Create virtual environment
python -m venv ml_course_work_venv
ml_course_work_venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
Usage
Run the notebooks in sequence:

01_data_import_and_exploration.ipynb - Data loading and initial exploration

02_data_summary_and_statistics.ipynb - Statistical analysis and visualization

03_linear_regression.ipynb - Regression modeling and evaluation

04_classification_models.ipynb - Classification with Bayesian LR and SVM

📈 Key Results
Best Regression Model: Ridge Regression with optimized hyperparameters

Best Classification Model: SVM with RBF kernel

Feature Importance: OverallQual, GrLivArea, GarageCars identified as top predictors

Model Performance: Comprehensive evaluation with cross-validation

🛠️ Technologies Used
Python 3.9+

pandas, numpy - Data manipulation and numerical computing

scikit-learn - Machine learning algorithms and evaluation

matplotlib, seaborn - Data visualization and statistical plotting

jupyter - Interactive development environment

📁 Project Structure
ML_Course_Work/
├── .gitignore                 # Git ignore rules
├── README.md                  # Project documentation
├── requirements.txt           # Python dependencies
├── data/
│   ├── raw/                  # Original datasets
│   ├── processed/            # Cleaned and processed data
│   └── external/             # External data sources
├── notebooks/
│   ├── 01_data_import_and_exploration.ipynb
│   ├── 02_data_summary_and_statistics.ipynb
│   ├── 03_linear_regression.ipynb
│   └── 04_classification_models.ipynb
├── src/                      # Source code modules
├── models/                   # Trained model artifacts
├── reports/
│   └── figures/              # Generated plots and visualizations
└── results/                  # Analysis results and metrics
🎯 Learning Objectives Achieved
✅ Data import, loading, and viewing techniques

✅ Statistical summary and descriptive analytics

✅ Linear regression implementation and evaluation

✅ Bayesian logistic regression with regularization

✅ Support Vector Machine classification

✅ Model comparison and performance evaluation

✅ Professional data science workflow

👨‍💻 Author
Pragyansh Suman

GitHub: @PragyanshSuman

Course: BTech Computer Science with AI/ML Specialization

Institution: ML Course Work Project

📄 License
This project is developed for educational purposes as part of Machine Learning coursework.

🤝 Contributing
This is an academic project. For suggestions or improvements, please open an issue.

📞 Contact
For questions about this project, please reach out through GitHub issues or repository discussions.
