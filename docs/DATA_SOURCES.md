# Data Sources

This document catalogs every source ingested into VINtel and specifies how synthetic data is generated where real data is unavailable, regulated, or impractical for a portfolio project.

## Source catalog

| Source | Real or Synthetic | Cadence | Trust tier | Bronze table |
|--------|------------------|---------|-----------|---------------|
| NHTSA Recall API | Real | Daily | 1 | `bronze.nhtsa_recalls` |
| NHTSA VIN Decoder | Real (called per-VIN) | On-demand | 1 | `bronze.vin_decoded` |
| Auction feed | Synthetic | Continuous (Kafka) | 3 | `bronze.auction_bids` |
| Marketplace listings | Synthetic | Daily SFTP | 3 | `bronze.listings` |
| Provincial registrations | Synthetic | Hourly API | 1 | `bronze.registration_events` |
| Insurance claims | Synthetic | Hourly API | 2 | `bronze.claim_events` |
| Service records aggregator | Synthetic | Daily SFTP | 3 | `bronze.service_records` |
| Bill-of-sale PDFs | Synthetic | Daily blob | 3 | `bronze.documents_raw` |
| Damage report images | Synthetic | Daily blob | 3 | `bronze.images_raw` |
| Dealer inventory CSV (legacy) | Synthetic | Daily file share | 3 | `bronze.dealer_inventory` |

## Real sources

### NHTSA Recall API

- **URL**: `https://api.nhtsa.gov/recalls/recallsByVehicle`
- **Auth**: none
- **Rate limit**: ~1 req/sec is safe
- **Format**: JSON
- **Notes**: Use this for real recall data. NHTSA covers US-market vehicles; we'll join on make/model/year, accepting that Canadian-only models won't match. Document this caveat in the README.

### NHTSA VIN Decoder API

- **URL**: `https://vpic.nhtsa.dot.gov/api/vehicles/decodevin/{vin}?format=json`
- **Used for**: enriching synthetic VINs with realistic make/model/year/trim
- **Strategy**: don't call per-VIN at runtime; pre-decode a sample of ~10K real VINs and use the result as a lookup library when generating synthetic events

## Synthetic data generation

All generators live in `ingestion/synthetic_data/generators/`. The orchestrator `generate_all.py` calls them in dependency order.

### Vehicle population (`generators/vehicles.py`)

**Goal**: produce N vehicles with valid VINs, realistic make/model/year/trim distribution, and characteristics that drive event generation.

**Approach**:
1. Pre-fetch ~10K real VIN decodes from NHTSA. Sample with replacement to get the desired N.
2. For each vehicle, generate a fresh synthetic VIN with valid check digit:
   - WMI: pick from a curated set of real manufacturers
   - VDS: random alphanumeric (excluding I, O, Q)
   - Year code per ISO standard
   - Plant code: random
   - Serial: sequential
   - Check digit: computed per the NHTSA spec
3. Assign attributes: market segment, original MSRP, expected depreciation curve, expected annual mileage.

**Output**: `output/vehicles.parquet` with columns matching `silver.vehicles_master`.

**Sample size guidance**:
- Dev: 5K vehicles
- Demo: 50K vehicles
- Stress test: 500K vehicles

### Owners (`generators/owners.py`)

**Goal**: produce a synthetic owner population with realistic Canadian demographics.

**Approach**:
- Use the `faker` library with `en_CA` locale
- Generate names, addresses, postal codes following real Canadian patterns
- Distribute geographically by population (more in ON, QC, BC; fewer in territories)
- **No PII overlap with any real person** — this is essential. Add a comment in the generator confirming `faker` is the only source.

**Cycle of ownership**:
- Each vehicle gets 1–4 owners over its lifetime (sampled from a power-law distribution)
- Ownership transitions are spaced 2–6 years apart (exponential distribution)

**Output**: `output/owners.parquet`

### Registration events (`generators/registrations.py`)

**Goal**: produce a stream of registration events that reflects each vehicle's ownership cycle.

**Approach**:
For each vehicle:
1. Generate `new_registration` event at vehicle's manufacture date + random 1–6 month delay
2. For each ownership transition: generate `transfer` event
3. Annual `renewal` events between transfers (with realistic delays)
4. Final `cancellation` if vehicle is salvaged or exported

**Spread**: distributed over the past 10 years to give a realistic historical depth.

**Output**: `output/registration_events.jsonl`

### Auction bids (`generators/auction_bids.py`)

**Goal**: produce a continuous stream of bid events for ~5–10% of the vehicle population at any time.

**Approach**:
- Sample a subset of vehicles to be "in auction" each day
- For each, generate 5–50 bids over a 24-hour window
- Bid amounts increase monotonically toward a realistic final price
- Include some abandoned auctions (no winning bid)

**Stream rate**: configurable, default 100 events/sec for stress, 5/sec for demo.

**Output**:
- Streaming mode (Phase 2): publish to Event Hubs / Kafka
- Batch mode (development): `output/auction_bids/year=YYYY/month=MM/day=DD/...avro`

### Listings (`generators/listings.py`)

**Goal**: produce daily snapshots of marketplace listings.

**Approach**:
- A subset of vehicles (~20%) are listed for sale at any time
- Listing duration: median 30 days, exponential
- Price: depreciation curve + noise + dealer markup
- Mileage: integrated from registration date and expected annual mileage + noise
- Status transitions: `active` → `sold` or `delisted`

**Output**: `output/listings/snapshot_YYYYMMDD.csv`

### Insurance claims (`generators/claims.py`)

**Goal**: claims at realistic rates per vehicle per year.

**Approach**:
- Annual claim rate ~5% per vehicle (varies by age, region)
- Claim type distribution: 60% collision, 10% theft, 10% vandalism, 15% weather, 5% other
- Loss amounts: log-normal with mean depending on type
- Total-loss flag if loss > some fraction of vehicle value

**Output**: `output/claim_events.jsonl`

### Service records (`generators/service_records.py`)

**Goal**: ongoing maintenance records.

**Approach**:
- Each vehicle gets ~3–5 service events per year
- Mileage at each event = previous mileage + monthly_avg × elapsed_months + noise
- **Embedded fraud**: 0.5% of vehicles get an odometer rollback at a random listing or sale event — this is the ML training signal

**Output**: `output/service_records/snapshot_YYYYMMDD.csv`

### Bill-of-sale PDFs (`generators/documents.py`)

**Goal**: synthetic PDFs that exercise the OCR pipeline.

**Approach**:
- Use `reportlab` to render PDFs
- Each PDF has: title, vehicle info, buyer name, seller name, sale price, date, signature line
- Vary fonts, layouts, and add slight rotation to simulate scan artifacts

**Output**: `output/documents/bill_of_sale_*.pdf`

### Damage report images (`generators/images.py`)

**Goal**: synthetic images. Not used for real CV in scope, but exercises the unstructured-storage path.

**Approach**:
- Use `Pillow` to generate images with overlay text describing damage
- Vary sizes, JPEG quality

**Output**: `output/images/damage_*.jpg`

### Dealer inventory (`generators/dealer_inventory.py`)

**Goal**: simulate the legacy CSV that the SSIS package consumes.

**Approach**:
- Daily snapshot of vehicles in dealer lots
- Intentionally messy: occasional missing fields, inconsistent date formats, embedded commas in unquoted fields, mixed encodings
- Lets the SSIS package demonstrate derived columns, conditional splits, and error redirection

**Output**: `output/dealer_inventory/snapshot_YYYYMMDD.csv`

## Embedded fraud signals (for ML training)

To give the odometer-anomaly model a real signal to learn:

- 0.5% of vehicles are flagged as `fraud_label = true` in the generator
- For these vehicles, at one randomly chosen event after their 4th year, the odometer is rolled back by 30–60% of true mileage
- Subsequent events continue from the rolled-back baseline
- The `label_fraud` column in `ml.features_odometer` is derived from this ground truth

## Generation orchestration

`ingestion/synthetic_data/generate_all.py`:

```
Usage: python generate_all.py [OPTIONS]

Options:
  --vins INTEGER          Number of vehicles to generate [default: 50000]
  --years INTEGER         Years of historical events to generate [default: 10]
  --events INTEGER        Approximate target event count [default: 2000000]
  --fraud-rate FLOAT      Fraction of vehicles with embedded odometer fraud [default: 0.005]
  --output-dir TEXT       Output directory [default: ./output]
  --seed INTEGER          Random seed for reproducibility [default: 42]
  --skip TEXT             Skip a specific generator (repeatable)
  --only TEXT             Only run a specific generator (repeatable)
```

## Loading synthetic data into Azure

Once generated locally, upload to ADLS bronze using the `ingestion/synthetic_data/upload_to_adls.py` script:

```
python upload_to_adls.py --account vintelstorage --container bronze --output-dir ./output
```

This places data into the date-partitioned bronze paths matching what ADF would produce in real ingestion.

## Real data sources we're deliberately NOT using

| Source | Why not |
|--------|---------|
| Actual provincial registry data | PIPEDA-regulated, not publicly available |
| Real auction feeds (Manheim, Copart) | Commercial agreements required |
| Real insurance claim data | PII + commercially sensitive |
| Real CARFAX or AutoCheck data | Direct competitor data — never appropriate |
| Real dealer inventory feeds | Commercial agreements required |

If asked about this in an interview: **"I deliberately used synthetic data because the real equivalents are PII-regulated or commercially gated. The synthetic generator is parameterized to produce realistic distributions, including labeled fraud cases for ML evaluation. The schemas mirror what real sources would provide, so swapping the generator for a real ingestion connector is a one-day change."**
