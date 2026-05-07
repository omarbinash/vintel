# MLOps

This document specifies the ML lifecycle for the odometer anomaly detection model.

## Use case

**Problem**: Detect odometer rollback / mileage tampering on used vehicles.

**Why this**: It's a real CARFAX-class problem. Odometer fraud is a recurring story in vehicle data: a seller turns back the clock on the dashboard or in records to inflate resale value. A platform like CARFAX exists in part to surface these signals.

**Why this is good for a portfolio**:
- Bounded ML problem — clean binary classification or anomaly detection
- Clear business metric — precision at low flag rate (we want few false accusations)
- Doesn't require huge models or huge data
- Has a real ML angle (time-series per-VIN) without being trivial

## Labels

The synthetic data generator embeds **ground truth labels**: 0.5% of vehicles are "fraud cases" with rollback events. The `label_fraud` column in `ml.features_odometer` reflects this.

In a real production scenario, labels would come from confirmed fraud cases (e.g., title brand "Odometer Rollback Recorded" from state DMVs). For the portfolio, synthetic labels give us a clean training signal.

## Feature engineering

Features computed in `ml/training/01_features.ipynb`. Materialized to `ml.features_odometer` Delta table.

### Per-event features (one row per odometer reading per vehicle)

| Feature | Description |
|---------|-------------|
| `vehicle_sk` | FK to dim_vehicle |
| `event_sk` | FK to fact_vehicle_event |
| `mileage_km` | Odometer reading at this event |
| `prev_mileage_km` | Previous reading for same vehicle (NULL if first) |
| `delta_km` | mileage_km − prev_mileage_km |
| `days_since_prev_event` | Time gap |
| `delta_per_day` | delta_km / days_since_prev_event |
| `is_decreasing` | delta_km < 0 (strong signal) |
| `n_events_so_far` | Running count for this vehicle |
| `source_diversity` | Distinct event sources seen so far |
| `vehicle_age_years` | At time of event |
| `make_model_class_avg_km_per_year` | From peer cohort |
| `delta_per_day_vs_peer_avg` | Ratio |
| `event_type` | Categorical (registration, service, listing, auction) |
| `event_at` | Timestamp |
| `label_fraud` | Ground truth (synthetic) |

### Per-vehicle features (aggregations for vehicle-level scoring)

| Feature | Description |
|---------|-------------|
| `vehicle_sk` | PK |
| `n_events_total` | Total events |
| `n_decreases` | Number of decreasing-odometer events |
| `n_outlier_jumps` | Events with delta > 3 SD above peer average |
| `n_distinct_sources` | Source diversity |
| `range_min_km` | Lifetime min mileage seen |
| `range_max_km` | Lifetime max |
| `vehicle_age_years` | Current |
| `label_fraud` | Inherited from labels |

## Model selection

Train two models, pick the better one by precision at flag rate of 1%.

### XGBoost classifier (primary)

- Binary classification on `label_fraud`
- Per-event features
- Hyperparameter tuning via `hyperopt` with MLflow logging
- Search space:
  - `max_depth`: 3, 4, 5, 6, 7
  - `learning_rate`: 0.01, 0.03, 0.1, 0.3
  - `n_estimators`: 50, 100, 200, 500
  - `min_child_weight`: 1, 3, 5
  - `subsample`: 0.6, 0.8, 1.0
  - `scale_pos_weight`: derived from class imbalance

### Isolation Forest (baseline)

- Unsupervised; uses per-event features without label
- Treat anomaly score as fraud score
- Threshold tuned to match XGBoost flag rate

### Train/eval split

- Time-based split (NOT random):
  - Train: events before T-180 days
  - Validation: events in T-180 to T-30
  - Test (holdout): events in T-30 to T
- Within each fraud-flagged vehicle, hold out the rollback event itself for the test set (forces the model to detect novel rollbacks)

### Evaluation metrics (logged to MLflow)

- AUC
- Precision @ 1% flag rate (primary metric)
- Precision @ 5% flag rate
- Recall @ 1% flag rate
- F1
- Confusion matrix at chosen threshold
- Calibration plot

## MLflow setup

### Tracking

- MLflow server: managed by Databricks (free, no setup)
- Experiment: `/Shared/vintel/odometer_anomaly`
- Each `hyperopt` trial logs a run

### Registry

- Model name: `vintel.odometer_anomaly`
- Aliases:
  - `dev` — latest experiment, no gating
  - `staging` — passed eval gate but not yet shipped
  - `production` — currently serving

### Promotion gates

A model promotes from `staging` → `production` only if:
- Precision @ 1% ≥ current `production` model − 0.5%
- Recall @ 5% ≥ current `production` model − 1%
- Inference latency P95 < 100ms on test data
- Calibration error (ECE) < 0.05

If gates fail, the workflow stops and notifies via Slack.

## Training pipeline

Notebook: `ml/training/02_train_xgboost.ipynb`

Pseudocode:

```python
import mlflow
import xgboost as xgb
from hyperopt import fmin, hp, tpe, Trials, STATUS_OK
from sklearn.metrics import precision_score, recall_score, roc_auc_score

mlflow.set_experiment("/Shared/vintel/odometer_anomaly")

X_train, y_train, X_val, y_val, X_test, y_test = load_features()

def objective(params):
    with mlflow.start_run(nested=True):
        mlflow.log_params(params)
        model = xgb.XGBClassifier(**params, eval_metric='logloss')
        model.fit(X_train, y_train, eval_set=[(X_val, y_val)], verbose=False)
        val_pred = model.predict_proba(X_val)[:, 1]
        threshold = compute_threshold_at_flag_rate(val_pred, 0.01)
        precision_at_1pct = precision_score(y_val, val_pred >= threshold)
        recall_at_1pct = recall_score(y_val, val_pred >= threshold)
        auc = roc_auc_score(y_val, val_pred)
        mlflow.log_metrics({
            "precision_at_1pct": precision_at_1pct,
            "recall_at_1pct": recall_at_1pct,
            "auc": auc,
        })
        return {'loss': -precision_at_1pct, 'status': STATUS_OK, 'model': model}

space = {
    'max_depth': hp.choice('max_depth', [3, 4, 5, 6, 7]),
    'learning_rate': hp.choice('learning_rate', [0.01, 0.03, 0.1, 0.3]),
    'n_estimators': hp.choice('n_estimators', [50, 100, 200, 500]),
    'min_child_weight': hp.choice('min_child_weight', [1, 3, 5]),
    'subsample': hp.choice('subsample', [0.6, 0.8, 1.0]),
}

with mlflow.start_run(run_name="hyperopt_search"):
    trials = Trials()
    best = fmin(objective, space, algo=tpe.suggest, max_evals=50, trials=trials)
    best_model = trials.best_trial['result']['model']
    test_pred = best_model.predict_proba(X_test)[:, 1]
    final_metrics = compute_all_metrics(y_test, test_pred)
    mlflow.log_metrics({f"test_{k}": v for k, v in final_metrics.items()})
    mlflow.xgboost.log_model(best_model, "model",
                             registered_model_name="vintel.odometer_anomaly")
```

## Serving

### Container

`ml/serving/Dockerfile`:

```dockerfile
# Multi-stage build
FROM python:3.11-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-slim
RUN groupadd -r vintel && useradd -r -g vintel vintel
WORKDIR /app
COPY --from=builder /root/.local /home/vintel/.local
COPY app/ ./app/
ENV PATH=/home/vintel/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1
USER vintel
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8000/healthz || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### FastAPI app

`ml/serving/app/main.py`:

Endpoints:
- `POST /predict` — single-event prediction. Body: feature dict. Returns score, threshold, flag.
- `POST /predict/batch` — batched prediction.
- `GET /healthz` — liveness; returns 200 if process is up.
- `GET /readyz` — readiness; returns 200 only after model loaded successfully.
- `GET /info` — current model version, training date, key metrics.

Model loading: fetch from MLflow Registry by alias `production` at startup. Reload on SIGHUP.

### AKS deployment

`infrastructure/kubernetes/model-deployment.yaml` — deployment + HPA on CPU, 2 replicas baseline.
`infrastructure/kubernetes/model-service.yaml` — ClusterIP service, port 8000.

### Latency expectation

Target: P95 < 50ms per single prediction. XGBoost models are fast; this is achievable on `Standard_B2s`.

## Monitoring

### Operational

- Prometheus metrics from FastAPI:
  - `vintel_predict_requests_total`
  - `vintel_predict_latency_seconds` (histogram)
  - `vintel_predict_errors_total`
- Grafana dashboard or Azure Monitor.

### Model quality

- Weekly job (`ml/monitoring/feature_drift.py`):
  - Pulls last 7 days of predictions from `_observability.predictions`
  - Computes feature distributions; compares to training baseline using Kolmogorov–Smirnov
  - Logs drift metrics to MLflow
  - Alerts if drift exceeds threshold

- Monthly job (`ml/monitoring/label_quality.py`):
  - For predictions made 30+ days ago, check if label is now known (via downstream signals)
  - Compute realized precision and recall
  - Alert if either drops below configured floor

## Retraining cadence

- **Weekly**: scheduled retrain workflow in GitHub Actions (`.github/workflows/ml-train.yml`)
- **Triggered**: manual workflow dispatch when drift is detected
- **Manual**: any engineer can run the training notebook in Databricks

## Inference logging

Every prediction served by the API is logged to a Delta table:

```
_observability.predictions
─────────────────────────
prediction_id      string PK
vin                string
score              decimal(5,4)
threshold          decimal(5,4)
flagged            boolean
model_version      string         MLflow run_id
features_payload   string         JSON
predicted_at       timestamp
```

Used for:
- Drift monitoring
- Auditability
- Post-hoc accuracy evaluation

## End-to-end example

1. **Producer**: an auction event arrives via Event Hubs
2. **Streaming**: Databricks Structured Streaming computes features incrementally, updates `ml.features_odometer`
3. **API**: when a user calls `GET /vin/{vin}/risk`, the FastAPI service:
   a. Queries Snowflake for the latest features for this VIN
   b. Calls the model service (`POST /predict`) on the cluster's internal DNS
   c. Returns a risk score
4. **Logging**: prediction is logged to `_observability.predictions`
5. **Monitoring**: drift jobs and accuracy jobs run on a schedule

## Out of scope (intentionally)

- Real-time online learning — overkill for this domain
- Custom DL architectures — XGBoost is the right tool here
- Model explainability dashboards — would be nice; not required for the demo
- A/B testing infrastructure — out of scope for portfolio
