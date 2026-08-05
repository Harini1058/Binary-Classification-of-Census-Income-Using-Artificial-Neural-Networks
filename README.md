## Binary-Classification-of-Census-Income-Using-Artificial-Neural-Networks

## Aim
To develop a binary classification model using PyTorch that predicts whether an individual's annual income is greater than $50,000 or less than or equal to $50,000 based on demographic and employment-related features from the Census Income dataset.

---

## Requirements

### Software
- Python 3.10+
- Jupyter Notebook / VS Code / Anaconda

### Python Libraries
- NumPy
- Pandas
- PyTorch
- Scikit-learn
- Matplotlib

Install the required libraries using:

```bash
pip install numpy pandas torch scikit-learn matplotlib
```

---

## Dataset

**Dataset:** Census Income Dataset (income.csv)

**Number of Records:** 30,000

### Features Used

### Categorical Features
- Sex
- Education
- Marital Status
- Workclass
- Occupation

### Continuous Features
- Age
- Hours-per-week

### Target Variable
- Label
  - 0 → Income ≤ $50K
  - 1 → Income > $50K

---

## Procedure

### Step 1: Import Libraries
Import all necessary libraries including NumPy, Pandas, PyTorch, and Scikit-learn.

### Step 2: Load the Dataset
Read the Census Income dataset using Pandas.

### Step 3: Data Preparation
- Identify categorical columns.
- Identify continuous columns.
- Identify the target column.
- Shuffle the dataset.

### Step 4: Data Encoding
- Convert categorical features into category codes.
- Create embedding sizes for categorical variables.
- Convert categorical, continuous, and target values into PyTorch tensors.

### Step 5: Split Dataset
Split the dataset into:
- Training Set: 25,000 records
- Testing Set: 5,000 records

### Step 6: Build the Neural Network
Create a Feedforward Neural Network consisting of:
- Embedding layers for categorical features
- Batch Normalization
- Dropout layer
- Hidden layer with ReLU activation
- Output layer with 2 neurons

### Step 7: Train the Model
- Loss Function: CrossEntropyLoss
- Optimizer: Adam
- Learning Rate: 0.001
- Number of Epochs: 300

### Step 8: Plot Training Loss
Visualize Cross Entropy Loss against Epochs.

### Step 9: Evaluate the Model
Calculate:
- Cross Entropy Loss
- Classification Accuracy

### Step 10: Predict New Data
Accept user inputs and predict whether the person's annual income is:
- Income > $50K
- Income ≤ $50K

---

## Model Architecture

| Layer | Description |
|--------|-------------|
| Embedding Layers | Converts categorical features into dense vectors |
| Batch Normalization | Normalizes continuous features |
| Hidden Layer | 50 neurons with ReLU activation |
| Dropout | 0.4 |
| Output Layer | 2 neurons (Binary Classification) |

---

## Training Details

| Parameter | Value |
|-----------|-------|
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | CrossEntropyLoss |
| Epochs | 300 |
| Hidden Layers | 1 |
| Hidden Neurons | 50 |
| Dropout | 0.4 |

---

## Results

### Training Loss

- Initial Loss: **0.8138**
- Final Loss: **0.3162**

### Test Loss

- Cross Entropy Loss: **0.2921**

### Accuracy

- Correct Predictions: **4363**
- Total Test Samples: **5000**

**Test Accuracy: 87.26%**

---

## Sample Prediction

### Input

Age: 37

Sex: Female

Education: Prof-school

Marital Status: Married

Workclass: State-gov

Occupation: Prof-specialty

Hours per Week: 39

### Output

```
Prediction: Income > $50K
```

---

## Conclusion

A Feedforward Neural Network using embedding layers for categorical features was successfully implemented using PyTorch. The model effectively classified annual income into two categories (> $50K and ≤ $50K) and achieved a testing accuracy of **87.26%**, demonstrating good predictive performance on the Census Income dataset.

---

## Future Enhancements

- Hyperparameter tuning
- Feature scaling for continuous variables
- Early stopping
- Learning rate scheduling
- K-Fold Cross Validation
- Model saving and loading
- Deployment using Flask or Streamlit

---

## Author

Harini G

B.Tech Artificial Intelligence and Data Science
