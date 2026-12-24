# Development roadmap

## Current stage

Concept presentation exists. This repository documents a proposed technical design. No application, OCR model, database, signing integration or production deployment exists yet.

| Phase | Planned deliverable | Acceptance criterion |
| --- | --- | --- |
| 1. Concept | Problem, six features, business hypotheses and architecture | Design reviewed with team; documented status. |
| 2. Core MVP | Manufacturer registry, signed QR, trusted scanner | Valid registered unit is recognized; invalid token is rejected; expiry determined from original record. |
| 3. OCR | Printed-date capture, parsing and comparison | Known sample labels produce correct dates or review; mismatches flagged. |
| 4. Checkout | POS simulator and fraud alerts | Expired units blocked; unknown or anomalous units held for review. |
| 5. Lifecycle | Authorized custody recording and manufacturer dashboard | Unit transfer history is auditable; retirement prevents further sales. |
| 6. Pilot | Accessibility, security, packaging and retailer evaluation | Measured performance, documented limitations and feedback determine readiness. |

## Minimum verification test plan

| Test | Expected behaviour |
| --- | --- |
| Registered unit with valid signature | Identity valid. |
| Tampered signed payload | Identity invalid. |
| Revoked signing key | Cannot verify identity. |
| Expired registered unit with matching print | Expired; checkout blocked. |
| Expired unit with future printed date | Mismatch and expired; checkout blocked. |
| Ambiguous or unreadable printed date | Review rather than definitive match. |
| Suspicious duplicate scans | Reviewable anomaly, not conclusive fraud. |
| Unauthorized custody mutation | Permission denied. |
| Registry unreachable | Unavailable; hold checkout. |
| Retired or recalled unit | Checkout blocked. |

All tests are proposed acceptance criteria, not executed tests.

## First implementation priority

Build the smallest working flow: manufacturer registration → signed QR → consumer verification → original expiry decision → simulated POS rejection. Add OCR next and defer blockchain, custom LLMs and external integrations until the basic workflow is reliable.
