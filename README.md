# RACHIT JAIN (BITSOM_BA_2511718)

## Part 1: Neural Network Fundamentals and Training Behavior Analysis

### Objective
The objective of this project is to build and analyze a feed-forward neural network for a supervised learning problem using a structured customer churn dataset.
The project demonstrates:
    Data preprocessing
    Neural network model building
    Model training and evaluation
    Hyperparameter experimentation
    Neural network learning concepts

### Dataset
Dataset used:
customer_churn_nn.csv
The dataset contains customer-related features and a target variable representing customer churn.
Note:
The dataset file has not been uploaded to this repository as per assignment instructions.

### Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
TensorFlow/Keras

### Project Workflow
1. Dataset Understanding
    Dataset exploration
    Missing value analysis
    Statistical summary
    Target variable distribution
2. Data Preprocessing
    Encoding categorical variables
    Feature scaling using StandardScaler
    Train-test split
3. Neural Network Model Building
    Feed-forward neural network
    Hidden layer with ReLU activation
    Output layer with Sigmoid activation
    Binary Crossentropy loss
    Adam optimizer
4. Training and Evaluation
    Model training
    Accuracy and loss evaluation
    Confusion matrix
    Classification report
5. Hyperparameter Experimentation
Three experiments were performed by changing:
    Number of neurons
    Activation function
    Number of epochs
Performance comparison was analyzed using a comparison table.

### Results
The neural network achieved high testing accuracy on the dataset.
However, the dataset was highly imbalanced, therefore accuracy alone was not sufficient to evaluate complete model performance.
Additional metrics such as confusion matrix, precision, recall, and F1-score were also analyzed.