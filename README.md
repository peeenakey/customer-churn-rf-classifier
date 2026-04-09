# Churn Classification Model

## Overview

This project implements a machine learning solution to predict customer churn using a Random Forest classifier. The model analyzes customer demographics and behavioral patterns to identify which customers are likely to exit/churn from a service.

## Project Description

Customer churn prediction is a critical business problem for service providers. This model helps identify at-risk customers, enabling proactive retention strategies. The implementation demonstrates data preprocessing, model training, hyperparameter optimization, and threshold tuning for improved performance.

## Features

- **Data Preprocessing**: Categorical encoding and feature scaling
- **Model Training**: Random Forest classifier with configurable hyperparameters
- **Performance Evaluation**: Confusion matrix analysis and accuracy metrics
- **Threshold Optimization**: Custom prediction threshold adjustment for better precision/recall tradeoff
- **Visualization**: Confusion matrix heatmap for intuitive performance insight

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

## Installation

1. Clone or download this project
2. Install required dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Data

The model requires a CSV file named `1_Churn_Modelling.csv` with the following features:
- **Target Variable**: `Exited` (1 = churned, 0 = retained)
- **Features**: Customer demographics and account information
- **Excluded Columns**: `RowNumber`, `CustomerId`, `Surname` (identifiers, not predictive)

## Usage

```bash
python churning_classification_model\ \(1\).py
```

The script will:
1. Load and preprocess the churn data
2. Split data into training (80%) and testing (20%) sets
3. Train the initial Random Forest model
4. Display accuracy and confusion matrix
5. Train an optimized model with balanced class weights (200 estimators)
6. Apply custom threshold (0.30) for improved predictions

## Model Performance

The project trains two models:

### Model 1: Baseline Random Forest
- Standard hyperparameters
- `random_state=42` for reproducibility

### Model 2: Optimized Random Forest
- `class_weight="balanced"` - Handles class imbalance
- `n_estimators=200` - Increased tree count for better generalization
- `custom_predictions` - Confidence threshold of 0.30 for refined predictions

## Output

- **Accuracy Score**: Printed to console
- **Confusion Matrix**: Saved as `confusion_matrix.png`
- Performance metrics displayed during execution

## Key Insights

- The baseline model provides baseline performance
- Class balancing improves recall (reduces false negatives)
- Threshold adjustment (0.30) optimizes the precision-recall tradeoff
- Confusion matrices show the model's trade-off between false positives and false negatives

## File Structure

```
├── churning_classification_model (1).py  # Main model training script
├── 1_Churn_Modelling.csv                 # Input data (required)
├── confusion_matrix.png                  # Output visualization
└── README.md                             # This file
```

## Future Improvements

- Implement cross-validation for robust performance estimation
- Experiment with other algorithms (Gradient Boosting, XGBoost)
- Feature engineering for enhanced model interpretability
- Hyperparameter tuning with GridSearchCV or RandomizedSearchCV
- ROC-AUC curve analysis and threshold optimization
- Model persistence (pickle/joblib) for production deployment

## Notes

- Ensure `1_Churn_Modelling.csv` is in the same directory before running
- Random seed (42) ensures reproducible results
- Adjust threshold values in `suspicions >= 0.30` for different business requirements

## License

This project is provided as-is for educational and business analytics purposes.

---

For questions or contributions, please feel free to reach out.
