# 🎓 Student Placement Prediction Using K-Nearest Neighbors (KNN)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-KNN-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Classification-yellow?logo=scikitlearn)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Project Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

Student Placement Prediction is a Machine Learning classification project that uses the **K-Nearest Neighbors (KNN)** algorithm to predict student placement outcomes.

The project applies supervised machine learning techniques to student-related data and builds a classification model to predict placement status.

The main objective is to understand how KNN works, prepare the dataset, train a classification model, and use the trained model to make predictions.

## 🎯 Project Objectives

- Load and explore the student placement dataset.
- Perform data preprocessing and preparation.
- Identify input features and the target variable.
- Encode categorical data where required.
- Scale numerical features using StandardScaler.
- Split the dataset into training and testing sets.
- Build a KNN classification model.
- Evaluate the model's classification performance.
- Save the trained model and preprocessing objects for reuse.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Scikit-learn | Machine learning and preprocessing |
| StandardScaler | Feature scaling |
| LabelEncoder | Label encoding |
| Joblib / Pickle | Saving trained model files |
| Jupyter Notebook | Model development |

## 🤖 Algorithm: K-Nearest Neighbors (KNN)

K-Nearest Neighbors is a supervised machine learning algorithm used for classification and regression tasks.

For classification, KNN predicts the class of a new data point by identifying its nearest neighboring data points and selecting the most common class among them.

### How KNN Works

1. Select the value of K.
2. Calculate the distance between the new data point and training data points.
3. Identify the K nearest neighbors.
4. Count the class labels of those neighbors.
5. Assign the majority class as the prediction.

## ⚙️ Project Workflow

### 1. Data Loading
- Import the required Python libraries.
- Load the student placement dataset.
- Inspect the dataset structure and information.

### 2. Exploratory Data Analysis
- Examine dataset dimensions.
- Understand feature types.
- Explore the data distribution.
- Check data quality.

### 3. Data Preprocessing
- Prepare input features and target variable.
- Encode categorical values where necessary.
- Apply feature scaling using StandardScaler.
- Prepare the data for machine learning.

### 4. Train-Test Split

Divide the dataset into training and testing subsets to train the model and evaluate its performance on unseen data.

### 5. Model Building

- Import `KNeighborsClassifier` from Scikit-learn.
- Configure the KNN classifier.
- Train the model using the training dataset.
- Generate predictions using the testing dataset.

### 6. Model Evaluation

Evaluate the classification model using suitable classification metrics, including:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score
- Classification Report

### 7. Model Saving

The repository includes saved model and preprocessing files:

- `student_placement_knn.pkl`
- `student_placement_scaler.pkl`
- `student_placement_label_encoder.pkl`
- `student_placement_columns.pkl`

These files support reuse of the trained model and its associated preprocessing information.

## 📁 Project Structure

```text
Student-Placement-Prediction-Using-KNN-Classification/
│
├── Student Placement Prediction using KNN Classification project.ipynb
│
├── student_placement.csv.csv
├── student_placement.csv.xls
│
├── student_placement_knn.pkl
├── student_placement_scaler.pkl
├── student_placement_label_encoder.pkl
├── student_placement_columns.pkl
│
└── README.md
```

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/kommusony/Student-Placement-Prediction-Using-KNN-Classification.git
```

### 2. Navigate to the Project Folder

```bash
cd Student-Placement-Prediction-Using-KNN-Classification
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib openpyxl xlrd
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Open:

`Student Placement Prediction using KNN Classification project.ipynb`

Run the notebook cells in sequence to understand the complete machine learning workflow.

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding supervised machine learning.
- Implementing K-Nearest Neighbors classification.
- Working with structured datasets.
- Performing data preprocessing.
- Encoding categorical variables.
- Applying feature scaling.
- Training and testing classification models.
- Evaluating model performance.
- Saving trained machine learning models.

## 🔮 Future Enhancements

- Experiment with different K values.
- Apply cross-validation for selecting the optimal K.
- Compare KNN with other classification algorithms.
- Improve model performance through hyperparameter tuning.
- Develop an interactive web application for placement prediction.

## 👩‍💻 Author

**Sony Kommu**

Artificial Intelligence and Machine Learning

- GitHub: https://github.com/kommusony
- LinkedIn: https://www.linkedin.com/in/kommu-sony-b02544335/

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!**
