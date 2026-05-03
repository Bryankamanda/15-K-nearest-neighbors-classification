#  K-Nearest Neighbors (KNN) Classification – Iris Dataset

##  Project Overview

This project demonstrates the implementation of the **K-Nearest Neighbors (KNN)** algorithm for classification using the famous **Iris dataset** from `sklearn`.

The objective is to classify iris flowers into three species based on their features:

* Setosa
* Versicolor
* Virginica

KNN is a simple yet powerful **supervised learning algorithm** that classifies data points based on the majority class among their nearest neighbors.

---

##  Dataset

* **Source:** Built-in dataset from `sklearn.datasets`
* **Features:**

  * Sepal Length
  * Sepal Width
  * Petal Length
  * Petal Width
* **Target Classes:**

  * 0 → Setosa
  * 1 → Versicolor
  * 2 → Virginica

---

##  Project Workflow

### 1. Data Loading

* Loaded dataset using `sklearn.datasets.load_iris()`
* Converted into a Pandas DataFrame for easier analysis

---

### 2. Exploratory Data Analysis (EDA)

* Checked dataset structure and summary statistics
* Visualized relationships between features
* Identified patterns between different flower classes

---

### 3. Data Preprocessing

* Split dataset into:

  * Training set
  * Test set
* Applied **feature scaling** (important for KNN distance calculations)

---

### 4. Model Building

####  K-Nearest Neighbors (KNN)

* Selected optimal number of neighbors (**K value**)
* Used distance-based classification
* Implemented using `sklearn.neighbors.KNeighborsClassifier`

---

### 5. Model Evaluation

* Evaluated performance using:

  * Accuracy score
  * Confusion matrix
* Compared predictions on test data

---

##  Key Concepts

###  How KNN Works

* Calculates distance between data points (commonly Euclidean distance)
* Finds the **K closest neighbors**
* Assigns the class based on **majority voting**

###  Important Considerations

* Choice of **K value** affects performance:

  * Small K → Noise-sensitive
  * Large K → May underfit
* Feature scaling is critical
* Computationally expensive for large datasets

---

##  Results

* Achieved high classification accuracy on the Iris dataset
* Model successfully distinguishes between flower species
* Demonstrates effectiveness of KNN for simple classification tasks

---

##  Technologies Used

* Python 
* Pandas
* NumPy
* Matplotlib 
* Scikit-learn

---

##  How to Run

```bash
# Clone the repository
git clone https://github.com/Bryankamanda/15-K-nearest-neighbors-classification.git

# Navigate into the folder
cd 15-K-nearest-neighbors-classification

# Open the notebook
jupyter notebook
```

---


##  Author

**Bryan Kamanda**
