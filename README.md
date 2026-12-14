# NEXUS · Customer 360 and Churn Prediction

A runnable Streamlit starter for customer exploration, rule-based segmentation, churn prediction, a retention campaign simulator, and privacy governance. Uses IBM's public historical Telco Customer Churn dataset, bundled in `data/telco.csv` (7,043 records). Source: https://github.com/IBM/telco-customer-churn-on-icp4d. Review the upstream source and license before production use.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Optional MongoDB connection (never commit credentials):

```bash
export MONGODB_URI='mongodb://localhost:27017/'
export MONGODB_DATABASE='customer360'
streamlit run app.py
```

Use Data operations → Test connection → Sync. Sync upserts profiles and predictions by unique `customerID` and records a sync audit event. It does not delete stale records. Mongo is a write target, not a live read feed. The local application works without MongoDB.

## Data and model

Upload a labeled CSV with the same columns as the bundled CSV, unique customerIDs, and both `Yes` and `No` churn labels (at least 100 rows, 10 per class). Loading triggers a new stratified 75/25 split and XGBoost training. Missing numeric values are median-imputed; categories are imputed and one-hot encoded. ROC AUC, average precision, precision, recall, and global permutation importance use the held-out test set. Overview scores include training rows and should not be used to assess generalization. Churn labels in this retrospective sample mean it is not a list of current customers.

Estimated 12-month CLV is a simple proxy: monthly charges × 35% assumed margin × 12 × (1 − predicted churn probability). Churn horizon and calibration are not validated. It is not a full CLV model. Campaign expected gross revenue saved is the sum of score × assumed relative churn reduction × monthly charge × horizon; net contribution subtracts campaign cost after applying margin. Scenario assumptions are not measured causal uplift.

## Production roadmap and safety

This is a starter prototype, not an enterprise-ready system. Personas are UI-only, not secure RBAC. The sample is static, not real-time; customer consent and active status are unavailable; no campaigns are sent. Uploads live in a Streamlit session. Add authenticated SSO and authorization, consent management, audit coverage and deletion workflows before processing personal data. Add real-time ingestion and freshness monitoring, production model validation/calibration, local SHAP explanations, MLflow registry, automated tests and deployment infrastructure. S3, Glue, Athena, EventBridge and Metabase are architecture targets, not implemented services. Never treat scenario outputs as actual saved revenue. Ensure legal and fairness review before use.
"# customer-360-churn-prediction" 
