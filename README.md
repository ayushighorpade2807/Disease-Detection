# Disease Predictor using Machine Learning

A machine learning system that predicts likely diseases based on user-selected symptoms, using multiple classification algorithms and a desktop GUI built with Tkinter.

## What it does

- Takes up to 5 symptoms selected by the user via a dropdown interface
- Predicts the most likely disease using **six different ML models**, run side by side for comparison
- Displays predictions from each model simultaneously in a desktop GUI
- Trained on a labeled symptom-disease dataset covering 41 diseases and 95 unique symptoms

## Models used

- **Decision Tree**
- **Random Forest**
- **K-Nearest Neighbours (KNN)**
- **Naive Bayes**
- **Support Vector Machine (SVM)**
- **Ensemble (Voting Classifier)** — combines predictions from multiple models for a more robust final result

Running several models side by side allows direct comparison of how different algorithms perform on the same classification task.

## Tech stack

- **Python**
- **scikit-learn** (`DecisionTreeClassifier`, `RandomForestClassifier`, `KNeighborsClassifier`, `GaussianNB`, `SVC`, `VotingClassifier`)
- **pandas** / **NumPy** — data handling and preprocessing
- **Matplotlib** — visualization
- **Tkinter** — desktop GUI for symptom input and displaying predictions

## How it works

1. **Data preparation** — Symptom and disease data is loaded from a CSV file (`Training.csv`). Disease labels are encoded into numeric values for model training.
2. **Feature encoding** — Each of the 95 symptoms is treated as a binary feature (present/absent).
3. **Train/test split** — Data is split (80/20) for training and evaluation.
4. **Model training** — Each of the six models is trained independently on the symptom data.
5. **GUI interaction** — The user selects their name and up to 5 symptoms through dropdown menus in a Tkinter desktop window.
6. **Prediction** — On clicking "Prediction," all six models run and display their predicted disease side by side, letting the user compare outputs across algorithms.

## Project structure

```
├── Disease_Predictor_using_Machine_Learning.ipynb   # Main notebook — models + GUI
├── Training.csv                                      # Symptom-disease training dataset
└── README.md
```

## Setup

Install dependencies:

```bash
pip install scikit-learn pandas numpy matplotlib
```

`tkinter` is included with most standard Python installations. If missing (common on Linux), install it via your package manager, e.g.:

```bash
sudo apt-get install python3-tk
```

## Run

1. Make sure `Training.csv` is in the same folder as the notebook.
2. Open `Disease_Predictor_using_Machine_Learning.ipynb` in Jupyter.
3. Run all cells in order — this launches a Tkinter desktop window.
4. Enter the patient's name and select at least 2 symptoms (up to 5).
5. Click **Prediction** to see the predicted disease from each of the six models.
6. Use **Clear Inputs** to reset the form, or **Close** to exit.

## What's next

- Add model accuracy/evaluation metrics (confusion matrix, precision/recall) directly in the notebook output
- Replace the desktop GUI with a web interface (Streamlit/Gradio) for easier sharing and deployment
- Expand the symptom-disease dataset for broader coverage
- Add input validation and better error handling in the GUI

## About

Built as a hands-on project applying classical machine learning classification algorithms to a real-world healthcare use case, comparing model performance across multiple approaches on the same dataset.

**Disclaimer:** This project is for educational purposes only and is not intended for real medical diagnosis. Always consult a qualified healthcare professional for medical concerns.
