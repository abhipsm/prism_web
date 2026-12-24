# Database design (draft)

Proposed PostgreSQL schema. Types and constraints are conceptual; no database migrations or tables have been deployed.

```mermaid
erDiagram
    ORGANIZATION ||--o{ BATCH : manufactures
    ORGANIZATION ||--o{ ISSUER_KEY : owns
    BATCH ||--o{ PRODUCT_UNIT : contains
    PRODUCT_UNIT ||--o{ CUSTODY_EVENT : has
    PRODUCT_UNIT ||--o{ SCAN_EVENT : receives
    SCAN_EVENT ||--o{ FRAUD_ALERT : may_trigger
    ISSUER_KEY ||--o{ PRODUCT_UNIT : signs
```

| Entity | Key fields |
| --- | --- |
| organization | id UUID PK, name, role, status |
| issuer_key | id UUID PK, organization_id FK, public_key, status, created_at, revoked_at |
| batch | id UUID PK, manufacturer_id FK, product_name, batch_code, manufactured_on DATE, original_expiry DATE |
| product_unit | id UUID PK, batch_id FK, signing_key_id FK, serial UNIQUE, status, created_at |
| custody_event | id UUID PK, unit_id FK, from_org_id FK nullable, to_org_id FK, recorded_by, event_type, occurred_at |
| scan_event | id UUID PK, unit_id FK nullable, scanned_at, channel, retailer_id FK nullable, ocr_date DATE nullable, ocr_confidence nullable, identity_status, lifecycle_status, date_status, anomaly_status |
| fraud_alert | id UUID PK, scan_id FK, category, severity, review_status, reviewed_at |
| audit_event | id UUID PK, actor_id, entity_type, entity_id, action, occurred_at, change_summary |

## Integrity rules

- Original expiry cannot precede the manufacturing date; expiry and batch identifier are required for scoped packaged foods.
- Batch codes are unique within each manufacturer where the manufacturer's coding policy permits.
- Original expiry is preserved; corrections need review, recorded reason, previous value and an added version record (to be detailed during implementation).
- Unit serial is globally unique, and the signing key must belong to its batch manufacturer.
- Record custody changes transactionally and require authorized transfer participants.
- Use server-generated timestamps for audit records; client-supplied observations remain untrusted.
- Keep unknown-identity scan records without storing full malicious tokens or precise user locations.
- Index serial, batch manufacturer, original expiry, scan unit/time, and alert review state.

Authorization, user membership, correction-history schema and retention policy are to be implemented during the MVP.
