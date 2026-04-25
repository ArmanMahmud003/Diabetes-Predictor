Copy🩺 Diabetes Risk Predictor
A machine learning web application that predicts diabetes risk from clinical measurements using a tuned Random Forest classifier, deployed via an interactive Gradio interface.

Overview
This project trains a binary classifier on the Pima Indians Diabetes Dataset to predict whether a patient is diabetic or not based on 8 clinical features. The trained model is served through a clean Gradio UI with real-time probability output.
Prediction output:

Diabetic 🔴 — probability ≥ 0.5
Not Diabetic 🟢 — probability < 0.5


Project Structure
Diabetes-Predictor/
├── train.py                  # Data preprocessing, model training, hyperparameter tuning
├── app.py                    # Gradio web app for inference
├── diabetes.csv              # Pima Indians Diabetes Dataset
├── best_diabetes_model.pkl   # Serialized best model (Random Forest pipeline)
├── feature_columns.json      # Feature column order for inference consistency
├── requirements.txt          # Python dependencies
└── .gitignore

ML Pipeline
1. Data Preprocessing (train.py)

Zero-value imputation: Biologically invalid zeros in Glucose, BloodPressure, SkinThickness, Insulin, and BMI are replaced with NaN and then filled using median imputation via SimpleImputer.
Outlier clipping: IQR-based clipping (Q1 - 1.5×IQR, Q3 + 1.5×IQR) applied per feature to reduce the effect of extreme values.
Train/test split: 80/20 stratified split (random_state=42) to preserve class balance.

2. Model Training
A sklearn.Pipeline is used combining:

StandardScaler — feature normalization
RandomForestClassifier — with class_weight='balanced' to handle class imbalance

3. Cross-Validation
10-fold StratifiedKFold cross-validation on the training set, evaluating: accuracy, f1, roc_auc, precision, recall.
4. Hyperparameter Tuning
GridSearchCV with 5-fold CV, optimizing for ROC-AUC over 72 parameter combinations:
ParameterValues Searchedn_estimators100, 200, 300max_depthNone, 5, 10, 15min_samples_split2, 5, 10max_featuressqrt, log2
The best model is saved as best_diabetes_model.pkl.

Input Features
FeatureRangeUnitPregnancies0 – 17countGlucose44 – 199mg/dLBlood Pressure24 – 122mm HgSkin Thickness7 – 63mmInsulin14 – 846μU/mLBMI18.2 – 67.1kg/m²Diabetes Pedigree Function0.08 – 2.42—Age21 – 81years
Input values in the app are clipped to valid physiological bounds before inference.

Dataset
Pima Indians Diabetes Dataset
768 samples, 8 features, binary outcome (0 = Non-diabetic, 1 = Diabetic).
Originally from the National Institute of Diabetes and Digestive and Kidney Diseases. Widely available on Kaggle.

Installation & Usage
1. Clone the repository
bashgit clone https://github.com/ArmanMahmud003/Diabetes-Predictor.git
cd Diabetes-Predictor
2. Install dependencies
bashpip install -r requirements.txt
3. (Optional) Retrain the model
Only needed if you want to retrain from scratch. The pre-trained model (best_diabetes_model.pkl) is already included.
bashpython train.py
4. Launch the app
bashpython app.py
Open your browser at http://localhost:7860 to use the interface.

Dependencies
Key libraries used:
LibraryPurposescikit-learnModel training, preprocessing, evaluationgradioInteractive web UIpandas / numpyData manipulationjoblibModel serialization
Full pinned dependency list is in requirements.txt.

Disclaimer
This tool is for educational and research purposes only. It is not a medical device and should not be used for clinical diagnosis or medical decision-making. Always consult a qualified healthcare professional.

Author
Arman Mahmud
Research Assistant, Innovation Lab — East Delta University
GitHub
