# Data Model

This document specifies the schema of every table in the silver and gold layers, the dimensional model, and the ERD.

## Conventions

- All tables are **Delta** in the lakehouse, **Snowflake-managed** in the warehouse.
- Naming: `snake_case`. Surrogate keys end in `_sk`. Natural keys end in `_id` or `_nk`.
- All timestamps in **UTC**. Columns named `*_at` are timestamps; `*_date` are dates.
- Every table has `_ingested_at` (when row landed in bronze) and `_updated_at` (when row was last touched).
- Dimensional model: **star schema**. SCD Type 2 only on `dim_vehicle`.

## Source schemas (bronze)

### nhtsa_recalls (REST API)
```
nhtsa_campaign_id   string    Primary identifier from NHTSA
report_received_date date
make                string
model               string
model_year          int
component           string
summary             string
consequence         string
remedy              string
notes               string
_ingested_at        timestamp
_source_file        string
_source_system      string  = "nhtsa_recalls"
```

### auction_bids (Kafka stream)
```
event_id            string    UUID
vehicle_id          string    Synthetic VIN
bid_amount_cad      decimal(12,2)
bidder_id           string
auction_house       string    enum: "manheim_synth", "copart_synth", "adesa_synth"
event_at            timestamp
_ingested_at        timestamp
_source_system      string  = "auction_stream"
```

### listings (SFTP CSV daily)
```
listing_id          string
vehicle_id          string    VIN
list_price_cad      decimal(12,2)
mileage_km          int
listing_status      string   enum: "active", "sold", "delisted"
dealer_id           string
location_city       string
location_province   string
location_postal     string
listed_at           timestamp
_ingested_at        timestamp
_source_file        string
_source_system      string  = "listings_marketplace"
```

### registration_events (API hourly)
```
event_id            string
vehicle_id          string    VIN
event_type          string    enum: "new_registration", "transfer", "renewal", "cancellation"
owner_id            string    PII — synthetic owner identifier
owner_first_name    string    PII
owner_last_name     string    PII
owner_address_line1 string    PII
owner_city          string    PII (quasi)
owner_province      string    PII (quasi)
owner_postal_code   string    PII
event_at            timestamp
province_of_record  string
_ingested_at        timestamp
_source_system      string  = "registration_authority"
```

### claim_events (API hourly)
```
claim_id            string
vehicle_id          string    VIN
claim_type          string    enum: "collision", "theft", "vandalism", "weather", "other"
loss_amount_cad     decimal(12,2)
total_loss_flag     boolean
claim_date          date
status              string    enum: "open", "closed", "denied"
_ingested_at        timestamp
_source_system      string  = "insurance_provider_synth"
```

### service_records (SFTP CSV daily)
```
service_id          string
vehicle_id          string
service_date        date
service_type        string    enum: "oil_change", "brake", "transmission", "inspection", "recall_remedy", "other"
mileage_km          int
service_provider    string
cost_cad            decimal(10,2)
notes               string
_ingested_at        timestamp
_source_file        string
_source_system      string  = "service_aggregator"
```

### document_extracts (OCR output of PDFs)
```
document_id         string
document_type       string    enum: "bill_of_sale", "title_transfer", "service_invoice"
vehicle_id          string    Extracted from doc
buyer_name          string    PII (extracted)
seller_name         string    PII (extracted)
sale_price_cad      decimal(12,2)
sale_date           date
ocr_confidence      decimal(5,4)
raw_text            string
_ingested_at        timestamp
_source_file        string    Path to original PDF
_source_system      string  = "document_ocr"
```

## Silver layer

Silver tables are bronze with:
- Schema enforced (rejected rows quarantined to `silver._rejected`)
- VIN standardized (uppercase, 17-char, check-digit-validated)
- Deduplicated on natural key + event timestamp
- PII columns tagged via Unity Catalog
- `_quality_score` column (0–1) reflecting completeness/conformity

Silver tables share names with bronze plus `silver_` prefix omitted (e.g., `silver.recalls`, `silver.auction_events`).

### silver.vehicles_master
The merged unified vehicle entity. Resolution strategy: precedence by source quality (registration > listing > auction).

```
vehicle_id_nk       string PK   VIN
make                string
model               string
model_year          int
trim                string
body_type           string
fuel_type           string
first_seen_at       timestamp
last_seen_at        timestamp
sources             array<string>   List of source systems contributing data
_quality_score      decimal(5,4)
_ingested_at        timestamp
_updated_at         timestamp
```

## Gold layer (dimensional model)

### dim_vehicle (SCD Type 2)
```
vehicle_sk          bigint PK         Surrogate
vehicle_id_nk       string            Natural key (VIN)
make                string
model               string
model_year          int
trim                string
body_type           string
fuel_type           string
current_owner_id    string FK → dim_owner_masked.owner_id_nk (current at this version)
valid_from          timestamp
valid_to            timestamp NULL
is_current          boolean
_updated_at         timestamp
```

### dim_owner_masked
```
owner_sk            bigint PK
owner_id_nk         string
owner_first_initial string            PII reduction (one letter)
owner_last_initial  string
owner_city          string            quasi-identifier; retained
owner_province      string
owner_postal_fsa    string            First 3 chars only (PIPEDA-friendly aggregation)
mask_applied_at     timestamp
```

> Engineering role can join to a separate, restricted `dim_owner_unmasked` view. Analysts only see this masked dim.

### dim_location
```
location_sk         bigint PK
city                string
province            string
postal_fsa          string
country             string
latitude            decimal(9,6)
longitude           decimal(9,6)
```

### dim_source
```
source_sk           bigint PK
source_system       string            "nhtsa_recalls", "auction_stream", etc
source_category     string            "regulatory", "marketplace", "telematics"
trust_tier          int               1 = high, 5 = low
description         string
```

### dim_date
```
date_sk             int PK            yyyymmdd
full_date           date
year                int
quarter             int
month               int
month_name          string
day_of_month        int
day_of_week         int
day_name            string
is_weekend          boolean
fiscal_year         int
fiscal_quarter      int
```

### fact_vehicle_event (the main fact table)
```
event_sk            bigint PK
vehicle_sk          bigint FK → dim_vehicle
location_sk         bigint FK → dim_location NULL
source_sk           bigint FK → dim_source
date_sk             int FK → dim_date
owner_sk            bigint FK → dim_owner_masked NULL
event_type          string            "registration", "claim", "service", "auction_bid", "listing", "recall"
event_subtype       string            More specific within event_type
event_at            timestamp
mileage_km          int NULL
amount_cad          decimal(12,2) NULL
event_payload       string            JSON of source-specific fields
_quality_score      decimal(5,4)
_ingested_at        timestamp
```

### fact_market_price_daily
```
price_sk            bigint PK
date_sk             int FK → dim_date
make                string
model               string
model_year          int
location_sk         bigint FK → dim_location
listing_count       int
avg_price_cad       decimal(12,2)
median_price_cad    decimal(12,2)
min_price_cad       decimal(12,2)
max_price_cad       decimal(12,2)
avg_mileage_km      int
```

### fact_recall_exposure
```
exposure_sk         bigint PK
vehicle_sk          bigint FK → dim_vehicle
recall_id           string            NHTSA campaign id
exposure_status     string            "open", "remedied", "irrelevant"
remedied_date       date NULL
days_open           int
```

## ERD (Mermaid)

```mermaid
erDiagram
    DIM_VEHICLE ||--o{ FACT_VEHICLE_EVENT : has
    DIM_LOCATION ||--o{ FACT_VEHICLE_EVENT : at
    DIM_SOURCE ||--o{ FACT_VEHICLE_EVENT : from
    DIM_DATE ||--o{ FACT_VEHICLE_EVENT : on
    DIM_OWNER_MASKED ||--o{ FACT_VEHICLE_EVENT : involves
    DIM_VEHICLE ||--o{ FACT_RECALL_EXPOSURE : exposed_to
    DIM_DATE ||--o{ FACT_MARKET_PRICE_DAILY : on
    DIM_LOCATION ||--o{ FACT_MARKET_PRICE_DAILY : in
    DIM_VEHICLE ||--o{ DIM_OWNER_MASKED : current_owner

    DIM_VEHICLE {
        bigint vehicle_sk PK
        string vehicle_id_nk
        string make
        string model
        int model_year
        timestamp valid_from
        timestamp valid_to
        boolean is_current
    }

    FACT_VEHICLE_EVENT {
        bigint event_sk PK
        bigint vehicle_sk FK
        bigint location_sk FK
        bigint source_sk FK
        int date_sk FK
        bigint owner_sk FK
        string event_type
        timestamp event_at
        int mileage_km
        decimal amount_cad
    }

    DIM_OWNER_MASKED {
        bigint owner_sk PK
        string owner_id_nk
        string owner_first_initial
        string owner_postal_fsa
    }
```

## Snowflake → dbt mapping

dbt reproduces this dimensional model in Snowflake. The convention:

- `models/staging/stg_<source>.sql` — 1:1 with bronze (after light cleaning)
- `models/intermediate/int_<entity>.sql` — multi-source joins
- `models/marts/core/dim_*.sql`, `fact_*.sql` — published

dbt sources (`models/staging/_sources.yml`) point to Snowflake external tables on ADLS gold Parquet exports.

## ML feature view

Built off `fact_vehicle_event` filtered to events with `mileage_km IS NOT NULL`:

```
ml.features_odometer
─────────────────────
vehicle_sk              bigint
event_sk                bigint     The "current" event for this row
prev_event_sk           bigint     Previous odometer event for same vehicle
mileage_km              int
prev_mileage_km         int
delta_km                int        mileage_km - prev_mileage_km
days_since_prev_event   int
delta_per_day           decimal(8,2)
n_events_so_far         int        Running count
source_diversity        int        Distinct sources seen so far
is_decreasing           boolean    delta_km < 0  (rollback signal)
label_fraud             boolean    Ground truth (synthetic only)
event_at                timestamp
```

## Testing expectations

Every dim/fact table has dbt tests:
- `not_null` on all SK columns
- `unique` on PK
- `relationships` for every FK
- For `dim_vehicle`: a custom test asserting at most one `is_current = true` per `vehicle_id_nk`
- For `fact_vehicle_event`: `accepted_values` on `event_type`
- For odometer events: a singular test asserting that for any VIN, `delta_km` is monotonically increasing **except** for the labeled fraud rows (which we expect to violate it)
