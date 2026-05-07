# Governance, Privacy & Compliance

This document covers the governance layer of VINtel: PII classification, access control, masking, retention, right-to-erasure, and audit. The design is informed by **PIPEDA** (Canada), **GDPR** (EU), and **CCPA** (US-California). Educational implementation only — not legally vetted.

## Why this layer matters

Vehicle data is privacy-regulated by accident: a VIN by itself isn't PII, but vehicle-to-owner linkage is. Registration, insurance, and bill-of-sale records all carry direct identifiers (names, addresses) and quasi-identifiers (postal codes, locations). A platform that ingests this data without governance is a privacy incident waiting to happen.

For the portfolio, this layer demonstrates that the engineer:
- Understands what data is regulated
- Can architect access controls that enforce least-privilege
- Knows how to operationalize retention and erasure
- Can document compliance to a non-engineer reviewer

## Regulatory framing

| Framework | Jurisdiction | Key obligations relevant here |
|-----------|-------------|------------------------------|
| **PIPEDA** | Canada | Consent, limited collection, accountability, individual access, retention limits |
| **GDPR** | EU | Lawful basis, data minimization, right to access, right to erasure, data portability, DPO accountability |
| **CCPA / CPRA** | California | Right to know, right to delete, right to opt-out, sensitive PI categories |

**Common ground we operationalize**:
- Tag what is PII and what is sensitive
- Restrict access to those who need it
- Retain only as long as necessary
- Delete on demonstrated request

## PII classification taxonomy

Defined in `governance/pii_classification.yaml`. Every column in silver and gold is mapped to one class:

| Class | Definition | Example columns |
|-------|------------|-----------------|
| `none` | Not personal | `make`, `model`, `model_year` |
| `quasi_identifier` | Could re-identify in combination | `owner_postal_fsa`, `owner_city`, `owner_province` |
| `direct_identifier` | Identifies an individual on its own | `owner_first_name`, `owner_last_name`, `owner_address_line1`, `owner_postal_code`, `owner_phone`, `owner_email` |
| `sensitive` | Heightened protection categories | `claim_loss_amount` (financial), `service_invoice_payment_method`, `health_related_claim_codes` |

Tags are applied via Unity Catalog column tags on every silver and gold table at notebook publish time. The `governance/apply_tags.py` notebook reads the YAML and idempotently re-applies tags after any DDL change.

## Access model

Three groups in Unity Catalog:

| Group | Members | What they can see |
|-------|---------|-------------------|
| `engineers` | DE team | Unmasked data, all catalogs |
| `analysts` | BI / data science consumers | Masked views only, gold catalog |
| `service_apps` | API service principals | Masked views, restricted to specific tables |

`engineers` can grant temporary unmasked access to a specific analyst for a specific table for a documented purpose, with an audit-logged justification (this models a "break-glass" workflow).

## Column masking

Implemented as **dynamic views** in Unity Catalog.

Pattern: for every silver/gold table containing PII, create a `_masked` companion view. The view applies a SQL function:

```sql
CREATE OR REPLACE FUNCTION vintel.mask_pii(input STRING, pii_class STRING) RETURNS STRING
RETURN CASE
  WHEN is_member('engineers') THEN input
  WHEN pii_class = 'direct_identifier' THEN '***REDACTED***'
  WHEN pii_class = 'quasi_identifier' THEN substring(input, 1, 3) || '***'
  WHEN pii_class = 'sensitive' THEN '***REDACTED***'
  ELSE input
END;
```

Masked view:

```sql
CREATE OR REPLACE VIEW silver.registration_events_masked AS
SELECT
  event_id,
  vehicle_id,
  event_type,
  vintel.mask_pii(owner_first_name, 'direct_identifier') AS owner_first_name,
  vintel.mask_pii(owner_last_name, 'direct_identifier') AS owner_last_name,
  vintel.mask_pii(owner_address_line1, 'direct_identifier') AS owner_address_line1,
  vintel.mask_pii(owner_city, 'quasi_identifier') AS owner_city,
  vintel.mask_pii(owner_province, 'quasi_identifier') AS owner_province,
  vintel.mask_pii(owner_postal_code, 'direct_identifier') AS owner_postal_code,
  event_at,
  province_of_record
FROM silver.registration_events;
```

Grants:
```sql
GRANT SELECT ON VIEW silver.registration_events_masked TO `analysts`;
GRANT SELECT ON VIEW silver.registration_events_masked TO `service_apps`;
GRANT SELECT ON TABLE silver.registration_events TO `engineers`;
REVOKE SELECT ON TABLE silver.registration_events FROM `analysts`, `service_apps`;
```

## Retention policy

Defined in `governance/retention_policies.yaml`:

```yaml
bronze:
  default_retention_days: 90
  storage_tiering:
    hot: 0-7 days
    cool: 7-30 days
    archive: 30-90 days
  enforcement:
    - adls_lifecycle_management_rules
    - delta_vacuum_weekly

silver:
  default_retention_days: 365
  enforcement:
    - timestamped_predicate_delete_monthly

gold:
  default_retention_days: indefinite
  exceptions:
    - table: dim_owner_masked
      retention_days: 365
      reason: PII rotation policy

ml:
  features_tables:
    retention_days: 365
  predictions_log:
    retention_days: 90

observability:
  audit_log:
    retention_days: 2555  # 7 years
  run_logs:
    retention_days: 90
```

Enforcement:
- ADLS lifecycle policies (terraform-managed) handle bronze tiering and deletion
- Delta `VACUUM` jobs run weekly (`databricks/notebooks/governance/vacuum_runner.py`) with retention 7 days for time travel cleanup
- Timestamped deletes run monthly (`databricks/notebooks/governance/retention_enforcer.py`)

## Right-to-erasure workflow

The headline governance feature. Lets a data subject's record be deleted across the entire platform, with audit.

### Workflow

`governance/erasure_workflow/erase_owner.py`:

```
Input: owner_id_nk (the natural key)
Step 1: Validate the owner_id exists; refuse if it does not
Step 2: Resolve all related entities:
        - All registration_events with this owner
        - All claim_events linked to vehicles owned by this owner during ownership window
        - All document_extracts with this buyer/seller name (fuzzy match)
        - dim_owner_masked entry for this owner
Step 3: Cascading delete (Delta supports DML):
        - silver.registration_events: DELETE WHERE owner_id = ?
        - silver.claim_events: redact owner-attributable fields
        - silver.document_extracts: redact buyer/seller fields
        - gold.dim_owner_masked: replace with tombstone row (preserves SK referential integrity for facts)
        - gold.fact_vehicle_event: scrub owner_sk → tombstone owner_sk
Step 4: VACUUM to prune time-travel history (otherwise the data is still recoverable)
Step 5: Write audit row to governance.erasure_audit
Step 6: Optionally generate certificate of erasure (signed JSON receipt) for the data subject
```

### Tombstone owner

Rather than null out FKs, we keep referential integrity by creating a special "tombstone" row in `dim_owner_masked`:

```
owner_sk             = -1
owner_id_nk          = '__erased__'
owner_first_initial  = '_'
owner_last_initial   = '_'
owner_city           = NULL
owner_province       = NULL
owner_postal_fsa     = NULL
mask_applied_at      = (insert time)
```

All erased fact rows now point to `owner_sk = -1`. Joins continue to work; the tombstone surfaces clearly in dashboards.

### CLI

`governance/erasure_workflow/cli.py`:

```bash
python cli.py erase --owner-id OWNER_12345 \
    --requestor "Privacy Officer Jane Doe" \
    --reason "PIPEDA right of access request, ticket #4567" \
    --confirm
```

Without `--confirm`, the CLI runs in dry-run mode and reports what would be deleted.

### REST API (optional)

The same workflow is exposable via the FastAPI service at `POST /governance/erase` with:
- Auth: requires `governance_officer` role
- Body: `{ owner_id, requestor, reason }`
- Returns: 202 Accepted with workflow run id; status pollable

### Integration test

`tests/governance/test_erasure_end_to_end.py`:

```
1. Generate a synthetic owner with 5 registration events and 2 claims
2. Run the erasure workflow for that owner
3. Assert: no rows in any silver or gold table reference the original owner_id
4. Assert: dim_owner_masked has a tombstone, not the original
5. Assert: an audit row exists in governance.erasure_audit
6. Assert: time-travel queries to before the erasure also return no original PII
```

## Audit log

`governance.audit_log` Delta table:

```
audit_id           bigint PK
actor              string         User or service principal
actor_role         string
action             string         enum: erasure, mask_change, tag_change, privileged_access, retention_run
target_type        string         enum: owner, vehicle, table, view
target_id          string
metadata           string         JSON details
occurred_at        timestamp
```

Sources writing to audit log:
- Erasure workflow (every run)
- Tag application notebook (every run)
- Mask policy changes (manually invoked)
- Retention enforcer (every run)
- Privileged data access — sampled, not exhaustive (Unity Catalog table audits handle the exhaustive case at the platform level)

A Power BI page on this table provides a governance officer dashboard.

## Data minimization at ingest

Done by deliberately reducing PII fidelity during the silver-layer transformation:

- `owner_postal_code` (full 6 chars) → `owner_postal_fsa` (first 3 chars)
- `owner_first_name`, `owner_last_name` (full) → `owner_first_initial`, `owner_last_initial` (1 char each)
- `owner_phone`, `owner_email` (if present) → not propagated past silver
- `owner_address_line1` (full) → not propagated past silver

The unmasked silver layer remains for the engineering role under strict access controls; gold is permanently reduced.

## Cross-region considerations

- All compute and storage in `canadacentral` region
- Snowflake account in `Canada (Central)` region
- No data egress to non-Canadian regions in this build (production version would document specific transfer mechanisms)

## Documentation deliverables

Aside from this file, the governance layer ships with:
- `docs/governance/PIPEDA_alignment.md` — section-by-section mapping of design choices to PIPEDA fair information principles
- `docs/governance/GDPR_alignment.md` — same for GDPR articles 5, 6, 17, 25, 32
- `docs/governance/CCPA_alignment.md` — same for CCPA sections 1798.105 and 1798.110
- `docs/governance/data_flow_diagram.md` — privacy-focused data flow showing PII checkpoints

These exist to look real to a hiring manager. Each is one page. Don't pretend they're substitutes for legal review.

## Talking points for an interview

If asked "what's the most interesting thing about this project?", lead with this layer.

> "Most portfolio data engineering projects skip governance. I built a working PII classification, dynamic-view masking, retention automation, and right-to-erasure workflow on this one. It's not legally vetted, but it demonstrates how I'd architect the controls in a real role. Want me to walk you through the erasure workflow on a sample owner?"

If asked "have you done GDPR work?": **Be honest.** Say "I've designed controls aligned with GDPR principles in a portfolio project, and I understand the obligations. I haven't been the primary owner of GDPR compliance in production." Hiring managers respect this; bluffing GDPR experience will burn you the first time you meet someone who actually has it.
