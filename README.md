# Handwritten Digit Classifier using KNN

## Project Overview
A beginner machine-learning classification project that recognizes handwritten digits (0–9) using the K-Nearest Neighbors (KNN) algorithm and Scikit-learn.

## Dataset
- **Dataset:** Scikit-learn Digits dataset (`sklearn.datasets.load_digits`)
- **Samples:** 1,797
- **Image size:** 8 × 8 pixels
- **Features:** 64 pixel values per image
- **Classes:** Digits 0 through 9
- **External dataset file required:** No

## Tools
- Python
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Workflow
1. Load the built-in Digits dataset.
2. Visualize the first ten images.
3. Split the data into training and testing sets (80/20).
4. Train an initial KNN model with K=3.
5. Generate predictions and visualize predicted vs actual labels.
6. Measure accuracy.
7. Compare K values 1, 3, 5 and 9.
8. Select the highest-scoring K from this experiment.
9. Train and visualize a final model.

## Model
- **Algorithm:** K-Nearest Neighbors (KNN)
- **K values tested:** 1, 3, 5, 9
- **Train/test split:** 80% / 20%
- **Split seed:** 42

## Results
- **Best K:** Fill in after running the notebook.
- **Test accuracy:** Fill in after running the notebook.

## Run the notebook
Open `Week1_Image_Classifier.ipynb` in Google Colab or Jupyter Notebook and run the cells from top to bottom.

## Note
For this beginner exercise, K is selected by comparing test-set accuracy. A more rigorous approach would use a validation set or cross-validation to select hyperparameters, then evaluate once on a separate test set.
