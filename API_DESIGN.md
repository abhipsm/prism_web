# API design (draft)

Proposed JSON REST API under `/api/v1`. Endpoints are specifications only; they do not exist yet.

| Method and path | Access | Intended behaviour |
| --- | --- | --- |
| POST /batches | Manufacturer | Register original product and batch dates. |
| POST /batches/{id}/units | Owning manufacturer | Create units and return signed QR identities. |
| POST /verify | Public, rate-limited | Validate token and retrieve identity/lifecycle result. |
| POST /scans/{id}/expiry | Scoped scan session | Upload a label image and compare OCR date. |
| POST /units/{id}/custody | Authorized organizations | Record a validated custody event. |
| POST /checkout/validate | Authenticated retailer | Return POS decision for scanned unit. |
| GET /alerts | Authorized manufacturer | List scoped fraud alerts for review. |
| PATCH /alerts/{id} | Authorized reviewer | Record disposition and reasoning. |

## Register batch

Illustrative request body:

```json
{
  "product_name": "Sample packaged snack",
  "batch_code": "DEMO-B001",
  "manufactured_on": "2026-10-15",
  "original_expiry": "2026-11-15"
}
```

The authenticated organization determines the manufacturer. The server returns a batch ID; production issuance requires an authorized signing service.

## Verification example

```json
{
  "token": "DEMO_TOKEN_NOT_A_REAL_SIGNATURE"
}
```

Illustrative result for a registered product on 24 December 2026 after the printed label has been checked:

```json
{
  "scan_id": "example-scan-001",
  "identity_status": "valid",
  "lifecycle_status": "expired",
  "original_expiry": "2026-11-15",
  "printed_expiry": "2027-02-15",
  "printed_date_status": "mismatch",
  "anomaly_status": "not_evaluated",
  "checkout_decision": "block",
  "reason_codes": ["ORIGINAL_EXPIRY_PASSED", "PRINTED_DATE_MISMATCH"]
}
```

This is mock response data, not the result of submitting the illustrative token. The status endpoint would initially set the printed-date state to `not_checked`. Image upload returns the updated result; a low-confidence OCR result sets `review_required`.

## Failure handling

- 400 malformed input; 401 authentication required; 403 role or organization mismatch.
- 404 authorized resource not found; 409 conflicts such as duplicate unit issuance.
- 413 oversized images; 429 rate-limited request; 503 verification unavailable.
- A completed verification may return HTTP 200 with a negative domain decision, such as expired or invalid identity. Do not confuse HTTP success with product verification.
- Enforce access to a scan via an expiring session-bound reference, not simply a guessable ID.

Use HTTPS, schema validation, bounded uploads, idempotency for issuance and checkout writes where appropriate, and generic errors for untrusted public inputs.
