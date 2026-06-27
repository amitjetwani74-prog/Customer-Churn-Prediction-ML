# Customer Churn Prediction Analysis

## Project Objective
This project predicts customer churn for a telecom company using machine learning and identifies high-risk customers for targeted retention strategies.

## Dataset
Telco Customer Churn Dataset  
Rows: 7,043  
Columns: 21

## Techniques Used
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- One-Hot Encoding
- Standard Scaling
- Model Training and Comparison
- Hyperparameter Tuning
- Customer Risk Segmentation
- Interactive Visualizations

## Models Trained
1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

## Best Model
Gradient Boosting Classifier

### Performance
- ROC-AUC: 0.841
- Accuracy: ~0.79

## Key Churn Drivers
- Contract Type
- Tenure
- Monthly Charges
- Total Charges
- Payment Method

## Risk Segmentation
Customers were categorized into:
- High Risk
- Medium Risk
- Low Risk

## Business Recommendations
1. Offer discounts to high-risk customers during their first 6–12 months.
2. Encourage customers to switch to long-term contracts.
3. Promote automatic payment methods.

## Project Structure
ChurnAnalysis_Kamal_Jetwani/
├── analysis.ipynb
├── README.md
├── requirements.txt
├── charts/
├── data/

## How to Run
1. Install dependencies:
   pip install -r requirements.txt

2. Open analysis.ipynb

3. Run all cells

## Author
Kamal Jetwani