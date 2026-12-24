# System design

The following diagrams show planned interactions, not deployed infrastructure.

## Verification sequence

```mermaid
sequenceDiagram
    actor User as Consumer / cashier
    participant App as Trusted PRISM interface
    participant API as Verification API
    participant DB as Product registry
    participant OCR as OCR service
    User->>App: Scan signed QR
    App->>API: Submit token
    API->>API: Validate signature and key status
    API->>DB: Get original expiry and unit status
    DB-->>API: Record or not found
    API-->>App: Identity and lifecycle result
    opt User captures printed expiry
        User->>App: Capture label image
        App->>API: Submit bounded image with scan reference
        API->>OCR: Extract expiry date
        OCR-->>API: Candidate date and confidence
        API->>API: Compare date with original record
        API-->>App: Match, mismatch or review
    end
    App-->>User: Display result and warnings
```

## Product lifecycle

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> InDistribution: Authorized transfer
    InDistribution --> AtRetail: Accepted transfer
    AtRetail --> Sold: Approved checkout
    Registered --> Retired: Expiry or withdrawal
    InDistribution --> Retired: Expiry or withdrawal
    AtRetail --> Retired: Expiry or withdrawal
    Sold --> Retired: Expiry or recall
    Retired --> [*]
```

Terminal retirement blocks further checkout, but verification and audit history remain available. Expiry checks are evaluated during each verification, not just by a scheduled status update. Returns and transfers back through the supply chain need explicit audited policies before production.

## Trust boundaries

The phone and QR payload are untrusted inputs. The verifier trusts only configured manufacturer keys and authorized registry data. Signing keys are isolated from the public API; the OCR service produces an estimate, not an authoritative expiry record. The POS simulator receives the registry's current decision without access to signing keys.
