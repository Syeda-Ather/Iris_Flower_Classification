## Task Title
 Iris Flower Classification 

## Objective
The objective of this project is to build a classification model that can accurately identify the species of iris flowers.

## Dataset
The dataset used in this project is iris dataset, taken from Kaggle.
- Features include:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
- Target:
  - Species (Setosa, Versicolor, Virginica)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Data Preprocessing
- Checked for missing values (no missing values were found, so no handling was required)
- handeled duplicate values from the dataset
- Split the dataset into training and testing sets
- Applied feature scaling using StandardScaler to normalize feature values

## Data Visualization
The following visualizations were used:
- Class Distribution Graph
- Feature Importance Graph
- Confusion Matrix

These graphs help in understanding data distribution, relationships between features, and model behavior.

## Model Used
- Random Forest Classifier
- Chosen for its high accuracy and robustness

## Model Evaluation
- Accuracy Score used for evaluation
- Classification Report (Precision, Recall, F1-score)
- Achieved high accuracy

## Prediction
The model is used to predict the species of a new iris flower based on input features.

## Model Saving & Loading
- Model saved using `joblib`
- Can be loaded later without retraining

## Project Files:

This project folder contains:

1. iris_flower_classificaion.ipynb  -> Jupyter notebook containing full implementation
2. iris.csv  -> Dataset used for training the model
3. iris_model.pkl  -> saved trained model
4. scaler.pkl  -> saved scaler
5. README.md  -> contains project information   

## Conclusion
The Iris Flower Classification model was successfully developed using the Random Forest algorithm.  
The model achieved high accuracy.
Overall, the project shows how machine learning can be effectively applied to solve classification problems.
