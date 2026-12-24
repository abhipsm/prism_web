# Technical architecture (proposed)

## Components and responsibilities

| Component | Responsibility |
| --- | --- |
| Manufacturer portal | Authenticate staff, register batches and units, issue QR identities. |
| Consumer scanner | Scan QR, capture expiry image, show original and printed dates with accessible status. |
| Retail POS simulator | Validate unit and expiry before approving a simulated cart line. |
| Distributor / retailer portal | Record authorized custody changes and inventory events. |
| Express API | Authorization, input validation and verification orchestration. |
| Signing service | Sign unique unit identities and verify signatures using trusted public keys. |
| OCR service | Crop and normalize images, extract date candidates and return a confidence score. |
| Fraud service | Evaluate scan history and mismatches; create reviewable alerts. |
| PostgreSQL | Authoritative expiry, unit lifecycle, scan history and audit records. |

## Verification logic

1. Parse the signed QR identity; only use the configured trusted verifier, never a URL supplied by an untrusted QR.
2. Check signature, key status, schema version and registered unit.
3. Retrieve authoritative original expiry and current lifecycle status.
4. Reject expired, recalled or retired units; unavailable records are not marked valid.
5. If an expiry image is provided, OCR extracts a candidate date and confidence. Review ambiguous formats, unreadable images and low-confidence output; absence of OCR is recorded as not checked.
6. Normalize an unambiguous date to ISO 8601 calendar format and compare to the original.
7. Return separate identity, lifecycle, printed-date and anomaly signals, plus a human-readable summary.
8. Record minimal scan metadata and enqueue anomaly evaluation.

## Date semantics

For the proposed demo, an explicit expiry date is valid through the end of that calendar date in the configured market timezone (Asia/Kolkata). Real product-specific labelling semantics, month-only dates and local rules must be confirmed before deployment. If interpretation is uncertain, prompt for review rather than silently choosing a format.

## Proposed checkout policy

| Result | POS simulator decision |
| --- | --- |
| Known expired, recalled or retired | Block sale. |
| Invalid identity or missing record | Hold for review. |
| Printed-date mismatch or suspected clone | Hold for review. |
| Service unavailable | Hold for review; do not silently approve. |
| Valid current identity, no warning | Eligible to proceed under the configured checkout policy. |

An OCR photo at every checkout is not required for the initial POS simulator; the authoritative date is checked on every unit. Real integration requires retailer cooperation and an agreed exception policy.

## Tech stack decisions

- Next.js and React, with Tailwind CSS for interface development.
- Node.js / Express handles business logic and APIs. Python / OpenCV handles OCR preprocessing with an existing OCR engine selected after testing Indian product labels.
- PostgreSQL / Supabase stores authoritative records; role-based access and service-only mutation are required.
- Ed25519 is the proposed signature algorithm. SHA-256 may be used for integrity digests but is not a substitute for a digital signature.
- The presentation's custom LLM, blockchain, Gemini, maps, notifications and additional cloud platforms are deferred. The centralized MVP does not require a blockchain.

## Non-functional requirements

- Protect private signing keys; audit privileged writes.
- Verify authorization per organization, unit and action.
- Measure OCR accuracy by label condition and date format; low confidence must never become a definitive mismatch.
- Minimize personal data and do not collect exact shopper location by default.
- Measure end-to-end verification latency and checkout failure rate during the pilot.
- Use rate limiting, bounded image sizes and safe image decoding.

All technologies and policies here are design proposals. No services have been built or benchmarked.

See [system diagrams](../architecture/SYSTEM_DESIGN.md), [security](SECURITY_MODEL.md) and [API design](API_DESIGN.md).
